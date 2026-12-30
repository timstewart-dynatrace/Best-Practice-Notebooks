# OPMIG-09: Troubleshooting & Validation

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 9 of 10 | **Created:** December 2025 | **Last Updated:** 12/30/2026
> **Level:** Intermediate  
> **Prerequisites:** OPMIG-01 through OPMIG-08  
> **Estimated Time:** 45 minutes  

---

## Table of Contents

1. [Migration Validation Checklist](#migration-validation-checklist)
2. [Troubleshooting Decision Trees](#troubleshooting-decision-trees)
3. [Pipeline Health Monitoring](#pipeline-health-monitoring)
4. [Emergency Rollback Procedures ⭐ EXPANDED](#emergency-rollback-procedures-expanded)
5. [Performance Troubleshooting ⭐ NEW](#performance-troubleshooting-new)
6. [Common Issues & Solutions](#common-issues-solutions)
7. [Parsing Validation](#parsing-validation)
8. [Volume & Cost Validation](#volume-cost-validation)
9. [Performance Optimization](#performance-optimization)
10. [Rollback Procedures](#rollback-procedures)
11. [Ongoing Maintenance](#ongoing-maintenance)
12. [Migration Complete Checklist](#migration-complete-checklist)
13. [🎉 Congratulations!](#congratulations)

---

## Learning Objectives

By the end of this notebook, you will be able to:

- ⭐ **Navigate decision trees** to diagnose common OpenPipeline issues
- **Validate pipeline processing** using DQL verification queries
- **Troubleshoot parsing failures** and identify root causes
- **Debug masking and security processing** to ensure PII/PHI protection
- ⭐ **Execute emergency rollback procedures** when issues occur
- ⭐ **Resolve performance problems** in high-volume environments
- **Identify bucket and routing issues** with systematic diagnosis
- **Test end-to-end pipeline flows** before production deployment

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail and active OpenPipeline pipelines — Managed is not covered by this series |
| **Permissions** | `settings:objects:read` and `settings:objects:write` (OpenPipeline configuration; write is needed to disable a processor or route and to restore a version), `storage:bucket-definitions:read` and `storage:bucket-definitions:write` (Scenario 4 creates a bucket), `storage:logs:read`, `storage:system:read` (Log Module events), `storage:buckets:read`, plus `storage:metrics:read` for the `timeseries` query |
| **API Access** | `settings.read` and `settings.write` token scopes (Settings API calls in Emergency Rollback Procedures) |
| **Pipeline access** | Pipelines and ingest sources use owner-based access control, so the permissions above alone don't grant access to a pipeline: whoever runs a rollback must own it, have edit access shared by its owner (view access is not enough to change it), or be an administrator (`settings:objects:admin`). Check this before an incident. Routing has no owner-based control. |
| **Knowledge** | OPMIG-01 through OPMIG-08; at least one active pipeline configured |

> <sub>**Sources:** [Owner-based access control in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/access-control) — *"If owner-based control is available for a settings object, permissions alone won't grant access to the settings object. The owner (or administrator) needs to share access for each object with the users or user groups."*; *"Owner-based control is available for pipelines and ingest sources, and not routing."*; *"Because the user group lacks write permissions, the user group can't create or edit custom pipelines, even if owners share edit access."* [What's new in SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — restore from change history is *"Available on all new-generation settings pages with history for users with settings:objects:write permissions"*. [Organize data in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — *"To manage your buckets, ensure that you have configured the following permissions"*: `storage:bucket-definitions:read`, `storage:bucket-definitions:write`.</sub>

---

<a id="migration-validation-checklist"></a>
## Migration Validation Checklist
Use this checklist to validate your migration:

### Data Flow Validation

- [ ] All log sources are flowing to OpenPipeline
- [ ] Data volumes match expectations
- [ ] No data loss detected
- [ ] Timestamps are correct

### Parsing Validation

- [ ] Log levels extracted correctly
- [ ] Custom fields parsed as expected
- [ ] JSON payloads properly flattened
- [ ] No parsing errors in logs

### Routing Validation

- [ ] Logs routed to correct pipelines
- [ ] Bucket assignments are correct
- [ ] No unrouted data accumulating
- [ ] Nothing still processed by the classic pipeline — see *Verify nothing still takes the classic pipeline* below

### Security Validation

- [ ] Sensitive data masked properly
- [ ] No PII visible in stored logs
- [ ] Compliance requirements met

### Extraction Validation

- [ ] Metrics being generated
- [ ] Events appearing correctly
- [ ] Business events available

### Verify source-level coverage

> **Coverage vs. volume — the log-module self-monitoring events.** For the *All log sources are flowing* check above, verify coverage at the source level — a source OneAgent detects but does not ingest won't appear as volume at all, so a volume query alone can't distinguish it from a source that was never discovered. The log module emits a `log_source.status` event per discovered source into `dt.system.events`, carrying `log.source.file_status` and `log.source.ingest_status` — so it reveals sources OneAgent **detected but is not ingesting**, which a `fetch logs` count cannot show (no stored records means nothing to count). It scans events, not raw logs, and needs `storage:system:read` (with `storage:buckets:read` on the `dt_system_events` bucket) rather than logs-table read.
>
> This event stream is **generally available and on by default** for Grail environments (OneAgent 1.339+, SaaS 1.340+) and **opt-in** only for Log Monitoring Classic (the OneAgent log module must be enabled to send self-monitoring events; its content folds into the built-in *Log ingest Overview* dashboard for Dynatrace **1.339+** — verify it is flowing in your tenant before relying on it). See **FAQ-08** (Recommended Approach) for the full file-status × ingest-status coverage matrix and the `fetch logs` fallback for tenants where it is not flowing.
>
> <sub>**Sources:** [Monitor log source health with SFM events (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/lma-log-ingestion-via-oa/lma-log-agent-sfm) — *"The functionality is generally available and turned on by default in OneAgent version 1.339+ and SaaS version 1.340+."*; [OneAgent 1.339 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-339) — *"Enabled by default for Grail; available as opt-in for Log Monitoring Classic (LMv2)."*</sub>

```dql
// Log-source coverage from the OneAgent log-module self-monitoring events.
// Unlike `fetch logs` (which sees only sources that produced records), this
// surfaces sources OneAgent DETECTED but is NOT ingesting. Scans events, not raw logs.
fetch dt.system.events, from: now() - 24h
| filter event.provider == "Log Module" and event.type == "log_source.status"
| dedup event.id, sort:{ timestamp desc }
| filter event.status == "Active"
| fieldsAdd coverage =
    if(log.source.file_status == "FILE_STATUS_OK" and log.source.ingest_status == "Ingested", "Available | Ingesting", else:
    if(log.source.file_status == "FILE_STATUS_OK" and log.source.ingest_status == "Not ingested", "Available | NOT ingesting", else:
    if(log.source.ingest_status == "Partially ingested", "Partial ingestion",
    else: "Unsupported or issue")))
| summarize sources = count(), by:{coverage}
| sort sources desc
```

### Verify nothing still takes the classic pipeline

The classic pipeline does not go away when you create your first OpenPipeline route. It stays as the **default route**, and every record that no route matches keeps going through it:

> *"Data that doesn't match is processed by the default route and continues to be processed by the classic pipeline until you turn off the rules."*
>
> <sub>**Source:** [Upgrade from classic pipeline to OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline)</sub>

The classic pipeline is not permanent, though. The pipelines page says *"Processing with the classic pipeline will be deactivated in a future release."* ([Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines))

That makes "how much still takes the classic pipeline" the most direct measure of whether this migration is finished. The classic pipeline is also what the ready-made **Check your upgrade readiness** dashboard reports under *OpenPipeline adoption*. Records it processed carry the pipeline id `logs:default` (or `bizevents:default`) in `dt.openpipeline.pipelines`. That field is populated for classic records too, which is why the *Final migration validation summary* at the end of this notebook counts them separately. A plain `isNotNull(dt.openpipeline.pipelines)` check reads as fully routed even when nothing has been migrated. The migration guide's own check uses the ready-made **OpenPipeline usage overview** dashboard: *"Go to Dashboards > OpenPipeline usage overview and verify that the percentage in Ingest via OpenPipeline vs. classic pipeline is 0%."*

**Record-level check, the method the migration guide documents.** This scans raw records, so keep the window short:

```dql
// Records still processed by the classic pipeline, last 24 hours.
// For business events: fetch bizevents and "bizevents:default".
fetch logs, from: now() - 24h
| summarize total = count(), classic = countIf(in(dt.openpipeline.pipelines, "logs:default"))
| fieldsAdd classic_pct = round(100.0 * classic / total, decimals: 2)
```

**Trend across both data types, from self-monitoring.** OpenPipeline records how many records each pipeline received in the `dt.sfm.openpipeline.routing.records` metric, so you can follow the classic share over weeks without scanning a single log line. `pipeline_id == "default"` is the classic pipeline, the same identifier as `logs:default` above:

```dql
// Classic vs OpenPipeline record volume over 30 days, logs and business events.
// Reads a self-monitoring metric: no raw records are scanned.
timeseries records = sum(dt.sfm.openpipeline.routing.records, default: 0), from: now() - 30d,
  filter: { in(configuration, {"logs", "bizevents"}) },
  by: { configuration, pipeline_id }
| fieldsAdd path = if(pipeline_id == "default", "classic pipeline", else: "OpenPipeline")
| fieldsAdd total = arraySum(records)
| summarize records = sum(total), by:{ configuration, path }
| sort configuration asc, records desc
```

On the validation tenant (09/29/2026) the two methods agreed. Logs showed **0** classic records in 24 hours out of 24.7 million, and the metric showed no classic log volume over 30 days. Business events, which had never been migrated, showed **993,927** classic records over 30 days in the metric and **993,375** by record count. The small gap is the difference between metric and record-scan timing at the window edges. **Check business events explicitly.** They migrate separately from logs, so a tenant that has finished logs can still be sending all its business events through the classic pipeline.

**Zero is necessary, not sufficient.** The migration guide is explicit about what the number does not prove:

> *"Zero classic pipeline usage does not guarantee that all data is fully converted, only that it was not routed via the Classic route."*

Data that arrives rarely, such as a monthly batch job or an audit source that only logs on failure, may simply not have arrived in your window. Before you turn off a classic processing rule, account for every source the rule handled, not just the ones that showed up this week.

> <sub>**Sources:** [Upgrade from classic pipeline to OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline) — the `in(dt.openpipeline.pipelines, "logs:default")` filter, the *OpenPipeline usage overview* dashboard check, and the quotes above. **Dictionary:** `dt.openpipeline.pipelines` (`experimental`), read 09/29/2026. The metric's `pipeline_id` / `configuration` dimensions were read from the `metrics` command, and both queries were executed against a Dynatrace tenant on 09/29/2026 with the counts shown. **Derived:** reading `pipeline_id == "default"` as the classic pipeline rests on the two methods agreeing on that tenant, not on a docs statement about the metric.</sub>

---

<a id="troubleshooting-decision-trees"></a>
## Troubleshooting Decision Trees
Visual decision trees for diagnosing and resolving common OpenPipeline issues.

### Decision Tree 1: Logs Not Appearing

![Troubleshooting Decision Tree](images/troubleshooting-decision-tree.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Step | Question | If No | If Yes |
|------|----------|-------|--------|
| 1 | Are logs being ingested? | Check OneAgent, API token, endpoint | Go to step 2 |
| 2 | Being dropped by pipeline? | Go to step 3 | Adjust drop rules |
| 3 | Routed to right pipeline? | Fix route conditions | Go to step 4 |
| 4 | In correct bucket? | Fix storage settings | Success! |
-->

---

### Decision Tree 2: Parsing Failures

![Parsing Failures Decision Tree](images/decision-tree-parsing.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Step | Question | If Yes (✓) | If No (✗) |
|------|----------|------------|-----------|
| 1 | Is parse processor running? | Go to Step 2 | Enable processor, fix condition, reorder |
| 2 | Does DPL pattern match format? | Go to Step 3 | Update DPL pattern to match format |
| 3 | Are field names valid? | Go to Step 4 | Rename fields (use underscores, avoid reserved) |
| 4 | Values in expected format? | Success! | Add type conversion (toLong, etc.) |
-->

---

### Decision Tree 3: Masking Not Working

![Masking Decision Tree](images/decision-tree-masking.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Step | Question | If Found/No | If Not Found/Yes |
|------|----------|-------------|------------------|
| 1 | Query for unmasked data: `filter replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content`, then the same filter with `"<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]"` for URL-encoded text | Masking broken → Step 2 | May be working, verify |
| 2 | Processor order correct? | Move masking earlier | Go to Step 3 |
| 3 | DPL pattern matches? Test: `replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[REDACTED]")` | Update DPL pattern | Go to Step 4 |
| 4 | All fields masked? | Add field masking, fieldsRemove | Complete! |
-->

---

### Decision Tree 4: Performance Problems

![Performance Decision Tree](images/decision-tree-performance.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Issue Type | Symptoms | Solutions | Expected Improvement |
|------------|----------|-----------|---------------------|
| High Volume | Delayed logs, unexpected volume | Drop DEBUG early, narrow processors with matching conditions | Measure first — depends on your volume mix |
| Cardinality | Millions of time series, high metric cost | Bucket fields, remove user_id dimensions | Bounded series count (<10K per metric as a working target) |
| Cost | High storage costs | Drop low-value logs, reduce retention, extract metrics + No storage assignment | Measure first |
| Pattern efficiency | — | Match first, then parse; keep groups of DPL alternatives small | Measure first |

Note: OpenPipeline exposes no per-record processing-time field — diagnose by volume, not by timing.
-->

---

---

<a id="pipeline-health-monitoring"></a>
## Pipeline Health Monitoring
Monitor the overall health of your OpenPipeline configuration.

```dql
// Overview: Log volume by pipeline (last 24 hours)
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {dt.openpipeline.pipelines}
| sort log_count desc
```

```dql
// Pipeline volume trend over time
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before makeTimeseries (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| makeTimeseries {log_count = count(default: 0)}, by: {dt.openpipeline.pipelines}, interval: 1h
```

```dql
// Check for logs still on the classic pipeline (potential routing issues).
// isNull() never fires: classic records carry dt.openpipeline.pipelines too
fetch logs, from: now() - 1h
| filter in(dt.openpipeline.pipelines, "logs:default")
| summarize {unrouted_count = count()}, by: {log.source}
| sort unrouted_count desc
```

```dql
// Bucket distribution check
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| summarize {
    log_count = count()
  }, by: {dt.system.bucket, dt.openpipeline.pipelines}
| sort log_count desc
```

```dql
// Log source health - are all expected sources sending data?
fetch logs, from: now() - 24h
| summarize {
    log_count = count(),
    last_seen = max(timestamp)
  }, by: {log.source}
| fieldsAdd minutes_since_last = (now() - last_seen) / 1m
| sort minutes_since_last desc
```

---

<a id="emergency-rollback-procedures-expanded"></a>
## Emergency Rollback Procedures ⭐ EXPANDED
When OpenPipeline issues occur in production, follow these emergency procedures.

### Scenario 1: Critical Logs Being Dropped

**Symptoms:**
- Production error logs missing
- Security events not visible
- Business-critical logs vanished

**Immediate Actions:**

1. **Disable Drop Processor (UI)**

   In **Settings**, go to **Process and contextualize > OpenPipeline > Logs > Pipelines**, select the pipeline,
   open the **Processing** stage, find the drop processor, toggle it off, and save the pipeline.

   Effect: usually within minutes (no documented propagation time); confirm with step 3

2. **Disable Drop Processor (Settings API)**

   Pipelines, routes and ingest sources are **Settings objects** (schemas `builtin:openpipeline.logs.pipelines`, `builtin:openpipeline.logs.routing`, `builtin:openpipeline.logs.ingest-sources`); there is no separate `/api/v2/openpipeline/...` endpoint. Each processor in a pipeline object carries an `enabled` flag.
```bash
   # Get the pipeline objects (token scope settings.read) — keep this file as your backup
   curl -X GET "https://{tenant}.live.dynatrace.com/api/v2/settings/objects?schemaIds=builtin:openpipeline.logs.pipelines" \
     -H "Authorization: Api-Token {token}" > pipelines-backup-YYYYMMDD.json
   
   # Edit the pipeline's value: set the drop processor's "enabled" to false
   # (Processing-stage processors are under value.processing.processors[])
   
   # Write the whole object back (token scope settings.write); body = {"value": { ...edited value... }}
   # Add ?validateOnly=true first to check the object without saving it
   curl -X PUT "https://{tenant}.live.dynatrace.com/api/v2/settings/objects/{objectId}" \
     -H "Authorization: Api-Token {token}" \
     -H "Content-Type: application/json" \
     -d @updated-pipeline.json
```

3. **Verify Logs Reappear**
```dql
   fetch logs, from: now() - 5m
   | filter log.source == "critical-service"
   | summarize count()
```

**Post-Incident:**
- Review drop condition logic
- Add safeguards (never drop ERROR/FATAL)
- Test in staging before re-enabling

---

### Scenario 2: Parsing Breaking Log Ingestion

**Symptoms:**
- Logs delayed or not appearing
- A rise in `dt.sfm.openpipeline.not_stored.records` for the pipeline's `pipeline_id`. The `reason` dimension tells you what went wrong:

| `reason` | What happened |
|----------|---------------|
| `processing_time_exceeded` | Processing took longer than allowed |
| `buffer_overflow` | Field changes used up the processing memory |
| `nesting_level_too_deep` | A DQL transformation nested fields too deeply |
| `timestamp_missing`, `timestamp_wrong_type`, `timestamp_too_old` | The timestamp is absent, has the wrong type, or is too old |
| `not_valid` | Schema validation failed for another reason |
| `intentionally_dropped`, `not_persisted` | Your own Drop record or No storage assignment processor: not an error |

> <sub>**Sources:** [OpenPipeline self-monitoring metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/self-monitoring-metrics) — *"Records that were not stored—dropped, not persisted, or invalid."*; *"Check pipeline_id to determine where: present means a pipeline, absent means an ingest source."*; *"The record was dropped because processing exceeded the allowed time limit."*; the other reasons are on the same page (finer-grained values added 12/09/2026). [OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *"Once the available processing memory is exhausted, the record is dropped. This is reported in metric dt.sfm.openpipeline.not_stored.records with dimension reason set to buffer_overflow"*.</sub>

**Immediate Actions:**

1. **Disable Parse Processor**

   In **Settings**, go to **Process and contextualize > OpenPipeline**, select the pipeline, disable the DQL parse
   processor, and save.

   Result: Logs stored unparsed (content field only)
   Impact: Fields not extracted, but logs visible

2. **Check Processing Metrics**
```text
   OpenPipeline records no per-record processing time or status:
   dt.openpipeline.processing_time_ms and dt.openpipeline.status are not
   Grail fields (no row in dt.semantic_dictionary.fields, 10/02/2026).
   Use the volume query below and the dt.sfm.openpipeline.* metrics in
   Performance Troubleshooting instead.
```

   **Alternative Query:**
```dql
// Monitor pipeline log volume and sources instead
// dt.openpipeline.pipelines is an array of "<scope>:<pipeline id>" strings, so == never matches
fetch logs, from: now() - 1h
| filter matchesValue(dt.openpipeline.pipelines, "*my-pipeline*")
| summarize
    log_count = count(),
    sources = collectDistinct(dt.openpipeline.source)
```

3. **Test Parse Pattern Offline**
```dql
   // Use makeTimeseries or static data to test pattern
   data record(
     content = "192.168.1.1 - GET /api/users HTTP/1.1 200 1024"
   )
   | parse content, """
       IPADDR:client_ip SPACE '-' SPACE
       LD:method SPACE LD:path SPACE LD:protocol SPACE
       INT:status_code SPACE INT:bytes
     """
   | fields client_ip, method, status_code
```

**Post-Incident:**
- Fix parse pattern
- Test with production log samples
- Re-enable processor

---

### Scenario 3: Masking Failure (PII/PHI Exposed)

**Symptoms:**
- Credit card numbers visible in queries
- SSNs, patient IDs, or emails not redacted
- Compliance violation alerts

**CRITICAL - Immediate Actions:**

1. **STOP STORING THE EXPOSED RECORDS (if actively leaking)**
```text
   A pipeline object has no single on/off switch. Fastest options, in the UI or via the
   Settings API PUT shown in Scenario 1:
   - Fix the masking processor (see step 5), or
   - Add a Drop record processor at the top of the pipeline's Processing stage whose
     matching condition selects the affected records, until masking is fixed.
   
   Do NOT just disable the route: the records then leave through the Default route
   without this pipeline's masking.
```

2. **Identify Exposure Window**
```dql
   // Widen from: until first_exposure stops moving. replacePattern finds a card number
   // anywhere in the line; matchesPhrase on a fixed number would miss every other card.
   // The !<< / !>> bounds stop digit runs inside UUIDs being counted as exposed cards.
   // The second pattern finds a card number right after a URL-encoded character (card%3D4111…).
   fetch logs, from: now() - 7d
   | filter log.source == "payment-service"
   | filter replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content
       or replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content
   | summarize 
       first_exposure = min(timestamp),
       last_exposure = max(timestamp),
       affected_count = count()
```

3. **Delete the Exposed Records**
```text
   Use the Grail record deletion API (POST /delete:execute, "Grail - Storage Record Deletion"
   in the Dynatrace API definitions) — or Sensitive Data Center, which is built on it — with a
   DQL filter scoped to the exposure window from step 2.
   
   One request covers at most 24 hours, and its end must be at least 4 hours in the past:
   submit one request per day of the exposure window (they queue; one runs at a time), and
   delete the most recent 4 hours once they have aged past that limit.
   
   The deletion query accepts only the commands fetch, fields, fieldsAdd, fieldsRemove,
   filter and parse, and a fixed list of functions (including contains, matchesPhrase,
   matchesValue and matchesPattern). replacePattern is not on the list, so step 2's
   filter can't be reused as is. An unbounded matchesPattern(content, "DATA CREDITCARD DATA")
   also matches digit runs inside IDs: on a validation tenant it matched 10,276 log records
   in 2 hours, 8,955 of them without a bounded card number (11/30/2026). Scope the deletion
   query to the affected source and window, and compare its count with step 2's
   affected_count before you run it.
   
   Deletion is final and can't be undone: export the evidence the incident record needs first.
   Requires a custom policy with storage:records:delete plus the matching storage:*:read and
   storage:buckets:read permissions.
```

4. **Restrict Read Access While Investigating**
```text
   Bucket read access is granted through IAM policies (storage:buckets:read plus table
   permissions such as storage:logs:read), and record-level access through dt.security_context —
   there is no per-bucket "Access Control" screen. Tighten the policies bound to the groups that
   can read the affected bucket until the exposed records are deleted.
```

> <sub>**Sources:** [Record deletion in Grail via API (DT docs)](https://docs.dynatrace.com/latest/operate/record-deletion-in-grail) — *"The record deletion API is primarily designed to help users remove selected records containing sensitive data."*; *"Record deletion is final and can't be undone."*; *"To delete your records, you need to use the /delete:execute endpoint and a DQL query which can contain the following commands and functions."*; *"The maximum timeframe for a record deletion request is 24 hours. If you need to delete data spanning multiple days, you must submit separate requests for each day."*; *"The end of the timeframe must be at least 4 hours prior to the time of record deletion."*; *"Only one deletion request can be in progress per tenant at any given time. Additional requests will be accepted and queued for execution."*</sub>

5. **Fix Masking and Re-Enable**
```dql
   // Test masking pattern before deploying, then again on your own sample lines.
   // Same bounded CREDITCARD mask as OPMIG-08: masks dashed, spaced and unbroken card
   // numbers; a DIGIT{4} '-' ... pattern misses every card written without dashes.
   data record(
     content = "Payment processed: card=4111-1111-1111-1111, cvv=123"
   )
   | fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[PAN_REDACTED]")
   | fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[PAN_REDACTED]")
   | fieldsAdd content = replacePattern(content, "<<(('cvv' | 'CVV' | 'Cvv' | 'cvc' | 'CVC') '2'? [^0-9A-Za-z]{1,5}) [0-9]+", replacement: "[REDACTED]")
   | fields content
   
   // Expected: "Payment processed: card=[PAN_REDACTED], cvv=[REDACTED]"
```

**Post-Incident (MANDATORY):**
- [ ] Document exposure timeline
- [ ] Notify compliance/security team
- [ ] File incident report (PCI-DSS, HIPAA, GDPR)
- [ ] Review all masking patterns
- [ ] Implement automated compliance checks
- [ ] Add pre-production masking tests

---

### Scenario 4: Routing to Wrong Bucket

**Symptoms:**
- Production logs in dev bucket (7-day retention)
- Audit logs in default bucket (missing compliance)
- High-value logs being dropped prematurely

**Immediate Actions:**

1. **Verify Current Routing**
```dql
   fetch logs, from: now() - 1h
   | filter log.source == "production-api"
   | summarize {count = count()}, by: {dt.system.bucket}
| sort count desc
```

2. **Create Temporary High-Retention Bucket**

   In **Storage Management**, create a custom bucket:
```text
   Unique bucket name: emergency_recovery_logs
   Table: logs
   Retention period: 90 days
   (Access is granted by IAM policy, not on the bucket — restrict it there)
```

3. **Point the Pipeline's Bucket Assignment at the Safe Bucket**
```text
   Pipeline → Bucket assignment stage
   Add a Bucket assignment processor as the FIRST processor in the stage:
     Matching condition: true
     Bucket: emergency_recovery_logs
   Save
   
   Effect: new records from this pipeline land in the safe bucket
   (the stage is first-match-only, so the first matching processor wins)
```

4. **Fix Routing and Bucket Assignment**
```text
   A route selects a PIPELINE; the bucket is chosen by the pipeline's Bucket assignment
   processors. Fix each in its own place:
   
   Dynamic routing:
     Route: log.source == "production-api"  →  pipeline: production-api
   
   Pipeline production-api → Bucket assignment stage (first match only):
     Processor 1: status == "ERROR"    →  bucket prod_error_logs (90 days)
     Processor 2: true                 →  bucket prod_logs (35 days)
   
   Then remove the temporary emergency_recovery_logs processor.
```

**Post-Incident:**
- Review all routing rules for correctness
- Document expected bucket for each log source
- Add monitoring alerts for unexpected bucket usage

---

### Scenario 5: Complete Pipeline Rollback

**When to Use:**
- Multiple critical issues
- Unknown root cause
- Need time to investigate safely

**Full Rollback Procedure:**

1. **Stop Routing to the Pipeline**
```bash
   # Routes live in one settings object per scope (schema builtin:openpipeline.logs.routing);
   # each entry in value.routingEntries[] has its own "enabled" flag
   curl -X GET "https://{tenant}.live.dynatrace.com/api/v2/settings/objects?schemaIds=builtin:openpipeline.logs.routing" \
     -H "Authorization: Api-Token {token}" > routing-backup-YYYYMMDD.json
   
   # Set "enabled": false on the route(s) whose pipelineId is the problem pipeline,
   # then PUT the object back ({"value": { ... }})
   curl -X PUT "https://{tenant}.live.dynatrace.com/api/v2/settings/objects/{routingObjectId}" \
     -H "Authorization: Api-Token {token}" \
     -H "Content-Type: application/json" \
     -d @routing-updated.json
   
   # Records that no longer match a route leave through the Default route
```

2. **Restore Previous Version (if available)**
```bash
   # Restore the pipeline from the settings-object backup taken before the change:
   # PUT its saved "value" back to the same objectId
   curl -X PUT "https://{tenant}.live.dynatrace.com/api/v2/settings/objects/{objectId}" \
     -H "Authorization: Api-Token {token}" \
     -H "Content-Type: application/json" \
     -d @pipeline-backup-YYYYMMDD.json
```

3. **Verify Rollback Success**
```dql
   fetch logs, from: now() - 5m
   | summarize 
       count(),
       pipelines = collectDistinct(dt.openpipeline.pipelines),
       buckets = collectDistinct(dt.system.bucket)
```

4. **Communicate Status**
```text
   Template:
   
   Subject: OpenPipeline Rollback - [Pipeline Name]
   
   Timeline:
   - [HH:MM] Issue detected: [description]
   - [HH:MM] Rollback initiated
   - [HH:MM] Rollback complete
   
   Impact:
   - Logs affected: [time window]
   - Data loss: [yes/no]
   - Service affected: [list]
   
   Next Steps:
   - Root cause analysis in progress
   - Fix ETA: [estimate]
   - Testing in staging before re-deploy
```

---

### Emergency Rollback Checklist

> <sub>**Sources:** [Settings API - GET objects (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-objects-get) — *"To execute this request, you need an access token with settings.read scope."*; [Settings API - PUT an object (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-objects-object-id-put) — *"If true, the request runs only validation of the submitted settings object, without saving it."*; [OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *"We recommend to migrate your legacy configurations to the Settings API."*; [Routing in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/routing) — *"If no route matches the record, the record is routed via the Default route."*</sub>

The schema IDs (`builtin:openpipeline.logs.pipelines`, `builtin:openpipeline.logs.routing`, `builtin:openpipeline.logs.ingest-sources`) and the per-processor and per-route `enabled` flags used above were read from a validation tenant's settings objects on 09/28/2026 — confirm them in your own tenant with the GET before you edit anything.

**Before ANY pipeline changes:**
- [ ] Backup current pipeline configuration (Settings API GET of the pipeline and routing objects)
- [ ] Test in staging environment first
- [ ] Document expected behavior
- [ ] Have rollback plan ready
- [ ] Notify team of change window

**During incident:**
- [ ] Identify affected time window
- [ ] Disable problematic processor/pipeline
- [ ] Verify logs flowing again
- [ ] Document all actions taken
- [ ] Communicate to stakeholders

**After rollback:**
- [ ] Root cause analysis
- [ ] Fix and test in staging
- [ ] Peer review changes
- [ ] Document lessons learned
- [ ] Update runbooks

---

---

<a id="performance-troubleshooting-new"></a>
## Performance Troubleshooting ⭐ NEW
Diagnose and resolve performance issues in high-volume OpenPipeline environments.

### Performance Issue 1: Slow Processing / High Latency

**Symptoms:**
- Logs arriving later than expected
- One pipeline carrying far more volume than planned
- Queries timing out or slow to return

**Diagnosis Queries:**

OpenPipeline does not record processing time per record or per processor — there is no `dt.openpipeline.processing_time_ms`, `dt.openpipeline.processor_*` or `dt.system.ingestion_time` field (none has a row in `dt.semantic_dictionary.fields`, while `dt.openpipeline.source` and `dt.openpipeline.pipelines` do; checked 10/02/2026). Diagnose by **volume**, by **ingest warnings**, and by **records not stored**: the drop query at the end of this section splits `dt.sfm.openpipeline.not_stored.records` by `reason`, where `processing_time_exceeded` points to a processor that is too slow.

```dql
// 1. Records out of each pipeline, from OpenPipeline self-monitoring — no log scan
timeseries records_out = sum(dt.sfm.openpipeline.pipelines_out.records, default: 0),
  from: now() - 6h, interval: 15m, by: { configuration, pipeline_id }
| fieldsAdd total = arraySum(records_out)
| sort total desc
```

```dql
// 2. Records Dynatrace changed or truncated on ingest, by source
fetch logs, from: now() - 1h
| filter isNotNull(dt.ingest.warnings)
| summarize n = count(), by: {dt.ingest.warnings, dt.openpipeline.source}
| sort n desc
```

To find an expensive processor, there is no timing to read: narrow its matching condition, or disable processors one at a time in a staging copy of the pipeline and compare.

> <sub>**Dictionary:** `dt.openpipeline.pipelines` (`experimental`), `dt.openpipeline.source` (`experimental`), `dt.ingest.warnings` (`experimental`); no row for `dt.openpipeline.processing_time_ms`, `dt.openpipeline.status` or `dt.system.ingestion_time` under `filter startsWith(name, "dt.openpipeline") OR startsWith(name, "dt.ingest")`, read 10/02/2026 (control: the same filter returned 10 rows). Metric keys `dt.sfm.openpipeline.pipelines_out.records` and `dt.sfm.openpipeline.not_stored.records` read from the `metrics` command the same day.</sub>

**Common Causes & Solutions:**

| Cause | Solution |
|-------|----------|
| Complex DPL patterns in parse/mask | Simplify patterns; narrow the processor's matching condition |
| Too many processors | Remove unused ones; give the rest narrow matching conditions |
| One large DQL processor | Split it into several narrow ones: Dynatrace turns off DQL processors that are too complex |
| High-volume debug logs | Add a drop processor early |
| Expensive fieldsAdd logic | Pre-compute values, use Inline lookup |
| Large log messages | Remove or truncate fields you do not need |

In community practice these are the usual levers; the gain from each depends on your data — measure before and after with query 1.

> <sub>**Sources:** [Processing stage in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"split complex logic across multiple processors with narrow definitions rather than combining it into one"*, *"OpenPipeline automatically disables DQL processors that are too complex."*, *"these force the parser to try multiple paths"* (on optional markers and large alternative groups)</sub>

**Optimization Example:**

```dql
// Three passes over the content
| fieldsAdd content = replacePattern(content, "'pattern1'", replacement: "[REDACTED]")
| fieldsAdd content = replacePattern(content, "'pattern2'", replacement: "[REDACTED]")
| fieldsAdd content = replacePattern(content, "'pattern3'", replacement: "[REDACTED]")

// One pass with alternatives (replacePattern takes DPL, not regex). Keep the group small:
// the docs advise against large alternative groups. Neither form is documented as faster, so measure.
| fieldsAdd content = replacePattern(content, "('pattern1'|'pattern2'|'pattern3')", replacement: "[REDACTED]")
```

```dql
// ❌ SLOW: one processor that parses every record
// Matching condition: true
parse content, """complex pattern"""

// ✅ FAST: narrow with the processor's MATCHING CONDITION, not a filter command
// (`filter` is not enabled in a DQL processor definition)
// Matching condition: matchesPhrase(content, "ERROR")
parse content, """complex pattern"""
```

---

### Performance Issue 2: High Volume / Rate Limiting

**Symptoms:**
- HTTP 429 (Too Many Requests) errors
- Logs missing during peak traffic
- OneAgent warnings about rate limits

**Diagnosis Queries:**

```dql
// 1. Identify high-volume sources (by record count — dt.system.log_size_bytes is not a Grail field)
fetch logs, from: now() - 1h
| summarize {
    log_count = count(),
    logs_per_second = toDouble(count()) / 3600
}, by: {log.source}
| sort log_count desc
| limit 20
```

```dql
// 2. Check for volume spikes (record counts)
fetch logs, from: now() - 6h
| makeTimeseries
    log_count = count(default: 0),
    by: {log.source},
    interval: 5m
```

```dql
// 3. Analyze droppable logs
// toDouble() matters: long / long is integer division in DQL, so without it the percentage is 0
fetch logs, from: now() - 1h
| summarize {
    total = count(),
    debug = countIf(loglevel == "DEBUG"),
    trace = countIf(loglevel == "TRACE"),
    health = countIf(contains(content, "/health")),
    // one countIf, so a record matching two conditions is counted once
    droppable = countIf(loglevel == "DEBUG" OR loglevel == "TRACE" OR contains(content, "/health"))
}, by: {log.source}
| fieldsAdd droppable_pct = toDouble(droppable) / toDouble(total) * 100
| filter droppable_pct > 30
| sort droppable_pct desc
```

**Volume Reduction Strategies:**

| Strategy | Use Case | Illustrative reduction (unmeasured; query 3 measures the DEBUG/TRACE and health-check rows) |
|----------|----------|-------------------|
| Drop DEBUG/TRACE | Development, verbose apps | 40-70% |
| Drop health checks | Microservices, K8s | 20-40% |
| Sampling | High-volume, low-value | 80-90% (with 10-20% sample) |
| Metric extraction | SLI metrics, counts | 99%+ (logs → metrics) |
| Aggregation | Repeated messages | 50-80% |

**Example: Aggressive Volume Reduction**

```dql
// Drop low-value logs (matching condition of a Drop record processor); never drop error-level records
(loglevel == "DEBUG" OR
loglevel == "TRACE" OR
matchesValue(content, "*/health*") OR
matchesValue(content, "*/metrics*") OR
matchesPhrase(content, "/ping") OR
(loglevel == "INFO" AND matchesPhrase(log.source, "chatty-service")))
AND NOT (status == "ERROR")

// Reduction depends on your volume mix: query 3 above measures the DEBUG/TRACE and /health share; add this condition's other terms to its droppable countIf to measure the rest
```

**Sampling Strategy:**

```dql
// Sample 10% of INFO logs, keep all ERROR/WARN
// status == "ERROR" also keeps SEVERE, CRITICAL, FATAL and the rest of the error group
| filter 
    status == "ERROR" OR
    status == "WARN" OR
    (loglevel == "INFO" AND random() < 0.1)

// Result: ~70% reduction (if 80% are INFO)
```

---

### Performance Issue 3: Cardinality Explosion

**Symptoms:**
- Metric extraction creating millions of time series
- High DPS/DDU costs for metric storage
- Queries slow due to high cardinality

**Diagnosis Queries:**

```dql
// 1. Count unique dimension combinations
// user_id is an example name: replace it with an attribute your logs actually carry,
// or every count reads 0
fetch logs, from: now() - 1h
| filter isNotNull(user_id)  // Example high-cardinality field
| summarize 
    unique_users = countDistinct(user_id),
    unique_services = countDistinct(service.name),
    potential_series = countDistinct(concat(user_id, "_", service.name))
```

```dql
// 2. Estimate metric cardinality
// dimension1, dimension2 and dimension3 are placeholders: replace them with the
// dimensions of your metric extraction, or every count reads 0
fetch logs, from: now() - 24h
| summarize 
    dim1_count = countDistinct(dimension1),
    dim2_count = countDistinct(dimension2),
    dim3_count = countDistinct(dimension3)
| fieldsAdd estimated_series = dim1_count * dim2_count * dim3_count

// ⚠️ WARNING: If estimated_series > 10,000 → over the cardinality budget below
```

```dql
// 3. Find high-cardinality fields
// user_id, request_id, session_id and request_path are example names: replace them with
// attributes your logs actually carry, or every count reads 0
fetch logs, from: now() - 1h
| summarize {
    user_ids = countDistinct(user_id),
    request_ids = countDistinct(request_id),
    session_ids = countDistinct(session_id),
    paths = countDistinct(request_path)
}, by: {service.name}
| sort user_ids desc
```

**Cardinality Reduction Techniques:**

| Problem | ❌ High Cardinality | ✅ Low Cardinality | Reduction |
|---------|-------------------|------------------|----------|
| User tracking | `user_id` (1M unique) | `user_segment` (5 values) | 99.9995% |
| API paths | `/api/users/12345` | `/api/users/{id}` | 99% |
| Durations | `duration_ms` (infinite) | `duration_bucket` (10 buckets) | 99.9%+ |
| Timestamps | `timestamp` (infinite) | `hour_of_day` (24 values) | 99.9%+ |
| IP addresses | `client_ip` (100K unique) | `client_country` (200 values) | 99.8% |

**Example: Bucketing Strategy**

```dql
// ❌ BAD: Infinite cardinality
| fieldsAdd duration_ms = response_time
// Metric extraction: log.api.response_time (dimensions: service, endpoint, duration_ms)
// Result: 5 services × 100 endpoints × 10,000 durations = 5,000,000 time series ❌

// ✅ GOOD: Bucketed cardinality
| fieldsAdd duration_bucket = 
    if(response_time < 100, "fast",
    else: if(response_time < 500, "normal",
    else: if(response_time < 2000, "slow",
    else: if(response_time >= 2000, "very_slow"))))
// Metric extraction: log.api.response_time (dimensions: service, endpoint, duration_bucket)
// Result: 5 services × 100 endpoints × 4 buckets = 2,000 time series ✅
// Reduction: 99.96%
```

**Example: Path Normalization**

```dql
// ❌ BAD: /api/users/12345, /api/users/67890, ... (infinite paths)
| fieldsAdd api_path = request_path

// ✅ GOOD: Normalize to /api/users/{id}
// replacePattern takes a DPL pattern: literals in single quotes, INT for the numeric ID
| fieldsAdd api_path = replacePattern(request_path, "'/api/users/' INT", replacement: "/api/users/{id}")
| fieldsAdd api_path = replacePattern(api_path, "'/api/orders/' INT", replacement: "/api/orders/{id}")
| fieldsAdd api_path = replacePattern(api_path, "'/api/products/' [a-f0-9-]+", replacement: "/api/products/{uuid}")
// Result: 20 normalized paths instead of 100,000+ unique paths
```

**Cardinality Budget:**

```text
Target: < 10,000 time series per metric

Good Examples:
- 5 services × 20 endpoints × 3 status_categories = 300 series ✅
- 10 services × 5 environments × 4 duration_buckets = 200 series ✅

Bad Examples:
- 5 services × 100K user_ids = 500,000 series ❌
- 10 services × 10K request_ids × 5 methods = 500,000 series ❌

Rule of Thumb:
If dimension has > 1,000 unique values: BUCKET IT or REMOVE IT
```

---

---

<a id="common-issues-solutions"></a>
## Common Issues & Solutions
### Issue 1: Logs Not Appearing

**Symptoms:**
- Expected logs missing from queries
- Volume lower than expected

**Diagnosis:** a dropped record is never stored, so `fetch logs` cannot show it. OpenPipeline self-monitoring counts it instead.

> <sub>**Sources:** [self-monitoring-metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/self-monitoring-metrics) — *"Records that were not stored—dropped, not persisted, or invalid."*</sub>

```dql
// Check if logs are being dropped: OpenPipeline self-monitoring counts records it did not store
// (dropped records never reach fetch logs), by pipeline and reason
timeseries n = sum(dt.sfm.openpipeline.not_stored.records, default: 0),
  from: now() - 24h, filter: { configuration == "logs" }, by: { pipeline_id, reason }
| fieldsAdd total = arraySum(n)
| fields pipeline_id, reason, total
| sort total desc
```

**Solution:**
1. Check drop processor conditions in pipeline configuration
2. Verify routing conditions aren't too restrictive
3. Confirm log source is sending data to Dynatrace
4. Check for OneAgent or log forwarder issues

### Issue 2: Parsing Not Working

**Symptoms:**
- `loglevel` is `NONE`
- Expected parsed fields missing

**Diagnosis:**

```dql
// Find logs with no detected level (loglevel is NONE): candidates for a parse rule
fetch logs, from: now() - 1h
| filter loglevel == "NONE"
| fields timestamp, log.source, dt.openpipeline.pipelines, content
| limit 20
```

**Solution:**
1. Test DPL pattern in DPL Architect with failing log samples
2. Check for variations in log format
3. Verify processor matching condition includes these logs
4. Order processors correctly (parse before fieldsAdd that uses parsed fields)

### Issue 3: Wrong Pipeline Assignment

**Symptoms:**
- Logs in unexpected pipelines
- Routing not working as expected

**Diagnosis:**

```dql
// Check routing - are logs going to expected pipelines?
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {log_count = count()}, by: {log.source, dt.openpipeline.pipelines}
| sort log.source asc
```

**Solution:**
1. Review dynamic routing table configuration
2. Check routing condition order (first match wins)
3. Verify matching conditions use correct fields
4. Test conditions with sample logs

### Issue 4: Masking Not Applied

**Symptoms:**
- Sensitive data visible in logs
- Redaction placeholders missing

**Diagnosis:**

```dql
// Check if masking is working: lines the email masking pattern would still change.
// Uses the same DPL pattern as the masking processor (OPMIG-08), so it returns 0 rows when masking is applied.
fetch logs, from: now() - 1h
| filter replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "") != content
| fields timestamp, log.source, dt.openpipeline.pipelines, content
| limit 20
```

**Solution:**
1. Verify the masking DQL processor (`replacePattern`) is in the pipeline
2. Check masking processor order (first within the Processing stage)
3. Test DPL pattern matches the sensitive data format
4. Ensure masking applies to correct fields

### Issue 5: Metrics Not Generated

**Symptoms:**
- Expected metrics missing
- Metric queries return no data

**Diagnosis:**

**List log-extracted metrics:** browse them in the Dynatrace UI (**Observe > Metrics**), or query a specific metric with `timeseries avg_value = avg(log.your_metric_name), from: now() - 24h`.

**Solution:**
1. Verify extraction processor configuration
2. Check matching condition selects correct logs
3. Ensure value field exists and is numeric (for value metrics)
4. Check for dimension cardinality issues

---

<a id="parsing-validation"></a>
## Parsing Validation

> 🔍 **Reference queries moved to OPMIG-99.** See **OPMIG-99 § 11.1 Parsing Validation** for diagnostic queries that check level-detection rates, log-level distribution, and unparsed-source identification. Run them after configuring or modifying parse processors.

---

<a id="volume-cost-validation"></a>
## Volume & Cost Validation

> 📊 **Reference queries moved to OPMIG-99.** See **OPMIG-99 § 11.2 Volume & Cost Validation** for queries that check daily log volume by bucket, drop-processor effectiveness, log-level distribution, and top-volume sources. Useful in the first week after cutover.

---

<a id="performance-optimization"></a>
## Performance Optimization
Tips for optimizing OpenPipeline performance.

### Processor Ordering

1. **Masking** - Always first within the Processing stage (security)
2. **Drop** - Second (reduce volume early)
3. **Technology Parsers** - Before custom parsing
4. **Custom Parse** - Before fieldsAdd that uses parsed fields
5. **fieldsAdd** - After parsing, for computed fields
6. **fieldsRemove** - Last, to clean up temporary fields

Bucket assignment and metric/event extraction are not part of this list — they are later stages whose order is fixed.

### Matching Condition Optimization

| Do | Don't |
|----|-------|
| Use indexed fields | Complex regex on content |
| Check field existence first | Expensive operations always |
| Simple equality checks | Multiple OR conditions |

### Pattern Efficiency

| Efficient | Less Efficient |
|-----------|----------------|
| `LD? 'prefix=' NSPACE:val` — finds the key anywhere, stops at the next space. This row is about correctness, not speed: the docs list optional markers (`?`) among the constructs that cost performance | `'prefix=' LD:val` — matches only lines that *start* with `prefix=`, then runs to end of line |
| Specific literals | Greedy matchers |
| Short patterns | Long complex patterns |

> <sub>**Sources:** [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"Avoid lookahead, lookbehind, optional markers (?), and large alternative groups"*.</sub>

```dql
// Identify pipelines with high volume (candidates for optimization)
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {hourly_volume = count()}, by: {dt.openpipeline.pipelines}
| sort hourly_volume desc
```

---

<a id="rollback-procedures"></a>
## Rollback Procedures
If issues are detected, here's how to rollback.

### Rollback Options

| Level | Action |
|-------|--------|
| **Pipeline** | Disable the route to it; records then take the Default route |
| **Processor** | Disable individual processor |
| **Routing** | Reset dynamic routing to defaults |
| **Full** | Disable the routes to your custom pipelines so records leave through the Default route. Whether a Classic pipeline still exists behind it depends on the environment — it is not available for accounts created from September 2026 |

### Quick Disable Steps

1. Navigate to **Settings > Process and contextualize > OpenPipeline > Logs**
2. Open the dynamic routing table
3. Disable the route that targets the pipeline (a pipeline object has no single on/off switch)
4. Records take the Default route, without this pipeline's masking or parsing

### Version History

SaaS 1.353 (staged rollout from 12/14/2026) lets you restore a settings object from its history view, on new-generation settings pages that have history. The release note does not name OpenPipeline, so check that 1.353 has reached your tenant and that your pipeline page shows a history. Until you have confirmed both, the dependable path is the Settings API backup described in *Scenario 5* above: take a `GET` of the pipeline and routing objects before every change and `PUT` the saved value back to roll back.

> <sub>**Sources:** [What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"You can now restore a settings object to a previous state directly from the history view."*; [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"For new accounts created from September 2026, classic pipeline is not available."*</sub>

---

<a id="ongoing-maintenance"></a>
## Ongoing Maintenance
After migration, establish these maintenance practices.

### Daily Checks

- [ ] Log volume within expected range
- [ ] No spike in unparsed logs
- [ ] Error log levels visible

### Weekly Checks

- [ ] Level-detection rates stable, and each parse processor's output field non-null
- [ ] Bucket distribution as expected
- [ ] New log sources properly routed

### Monthly Checks

- [ ] Review masking effectiveness
- [ ] Optimize high-volume pipelines
- [ ] Clean up unused pipelines
- [ ] Document any changes

```dql
// Weekly health report query
// error_logs uses the normalized `status` field: status == "ERROR" also covers SEVERE, CRITICAL,
// ALERT, FATAL and EMERGENCY, which loglevel == "ERROR" alone misses
// dt.openpipeline.pipelines is an array: countDistinct counts distinct pipeline paths, not pipelines.
// For a per-pipeline count, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
// level_detected_logs: loglevel is set from status/severity/level keys at ingest, before your processors run — it is not a parse-success check
fetch logs, from: now() - 7d
| summarize {
    total_logs = count(),
    level_detected_logs = countIf(loglevel != "NONE"),
    error_logs = countIf(status == "ERROR"),
    pipeline_paths_used = countDistinct(dt.openpipeline.pipelines),
    sources_active = countDistinct(log.source)
  }
| fieldsAdd level_detected_rate = round((toDouble(level_detected_logs) / toDouble(total_logs)) * 100, decimals: 1)
| fieldsAdd error_rate = round((toDouble(error_logs) / toDouble(total_logs)) * 100, decimals: 2)
```

```dql
// Find new log sources that may need pipeline configuration
// (records on the default route: the classic pipeline, id "logs:default").
// dt.openpipeline.pipelines is an array, so compare with in(), never ==.
fetch logs, from: now() - 24h
| filter in(dt.openpipeline.pipelines, "logs:default")
| summarize {
    log_count = count(),
    first_seen = min(timestamp)
  }, by: {log.source}
| filter log_count > 100
| sort log_count desc
```

---

<a id="migration-complete-checklist"></a>
## Migration Complete Checklist
Final validation before declaring migration complete.

### Data Quality ✅

- [ ] All log sources flowing
- [ ] Level detection > 90% (the `level_detection_health` threshold in the final validation query below)
- [ ] Each parse processor's output field is non-null on the records it should match
- [ ] Log levels correctly extracted
- [ ] Custom fields available
- [ ] Timestamps accurate

### Routing ✅

- [ ] All sources routed to correct pipelines
- [ ] Bucket assignments verified
- [ ] Dynamic routing working
- [ ] No orphaned data
- [ ] Classic pipeline share at zero for logs **and** business events, sustained over a full business cycle

### Security ✅

- [ ] All PII masked
- [ ] Compliance requirements met
- [ ] No sensitive data in stored logs
- [ ] Masking verified with queries

### Cost ✅

- [ ] Debug/trace logs dropped
- [ ] Volumes as expected
- [ ] Bucket retention configured
- [ ] Cost projections met

### Extraction ✅

- [ ] Metrics generating
- [ ] Events appearing
- [ ] Business events available
- [ ] Dynatrace Intelligence integration working

### Documentation ✅

- [ ] Pipeline configuration documented
- [ ] Routing rules documented
- [ ] Masking patterns documented
- [ ] Runbooks updated

### Team ✅

- [ ] Team trained on OpenPipeline
- [ ] Support procedures updated
- [ ] Escalation paths defined
- [ ] Monitoring dashboards created

```dql
// Final migration validation summary
// dt.openpipeline.pipelines is an array: countDistinct counts distinct pipeline paths, not pipelines.
// For a per-pipeline count, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
// with_loglevel: loglevel is set from status/severity/level keys at ingest, before your processors run — it is not a parse-success check
fetch logs, from: now() - 24h
| summarize {
    total_logs = count(),
    with_pipeline = countIf(isNotNull(dt.openpipeline.pipelines)),
    // The classic pipeline also sets dt.openpipeline.pipelines ("logs:default"),
    // so with_pipeline alone cannot tell migrated from unmigrated records.
    classic_pipeline = countIf(in(dt.openpipeline.pipelines, "logs:default")),
    with_loglevel = countIf(loglevel != "NONE"),
    with_masking = countIf(contains(content, "REDACTED")),
    unique_sources = countDistinct(log.source),
    unique_pipeline_paths = countDistinct(dt.openpipeline.pipelines)
  }
| fieldsAdd 
    // Routed = on a custom pipeline, not the classic one
    routing_health = if(total_logs - classic_pipeline > total_logs * 0.95, "✅ Good", else: "⚠️ Check routing"),
    classic_health = if(classic_pipeline == 0, "✅ None on classic", else: "⚠️ Still on classic pipeline"),
    level_detection_health = if(with_loglevel > total_logs * 0.90, "✅ Good", else: "⚠️ Check level detection")
```

---

<a id="congratulations"></a>
## 🎉 Congratulations!
You've completed the OpenPipeline migration notebook series!

### What You've Learned

| Notebook | Topic |
|----------|-------|
| **OPMIG-01** | Introduction & Why Migrate |
| **OPMIG-02** | Architecture & Key Concepts |
| **OPMIG-03** | Migration Assessment & Planning |
| **OPMIG-04** | Pipeline Configuration |
| **OPMIG-05** | Routing & Buckets |
| **OPMIG-06** | Processing & Parsing |
| **OPMIG-07** | Metric & Event Extraction |
| **OPMIG-08** | Security & Masking |
| **OPMIG-09** | Troubleshooting & Validation |

### Next Steps

1. **Share knowledge** - Train your team
2. **Create dashboards** - Monitor pipeline health
3. **Iterate** - Add pipelines for new use cases
4. **Optimize** - Continuously improve performance

Migration complete? Move to **OPLOGS-01: OpenPipeline Fundamentals** for day-to-day log operations, or **OPIPE-01: OpenPipeline as a Multi-Scope Platform** for spans and metrics.

---

## References

- [OpenPipeline overview (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline)
- [processing-stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage)
- [dynatrace-query-language (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language)
- [openpipeline-limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — Concrete numeric limits
- [Dynatrace Community](https://community.dynatrace.com/)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
