# NRLC-07: Logs, Tags & Drop Rules

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 7 of 9 | **Created:** April 2026 | **Last Updated:** 12/31/2026

## Overview

The cost-optimization layer of the migration. NR's flat retention and ingest-time drop rules become DT's tiered Grail buckets, OpenPipeline filters, and entity tags. This deep dive covers log forwarding patterns, drop rule conversion, log parsing rule (Grok→DPL) translation, and tag taxonomy migration.

The data layer is wider than drop, parsing and tag rules. Plan these New Relic capabilities alongside it, and set each one up on the Dynatrace side as you reach it:

| New Relic capability | Where to rebuild it in Dynatrace |
|-----------|-------------|
| Log obfuscation rules (PII / PAN) | Mask at capture, or at ingest with an OpenPipeline DQL processor |
| Custom events | Business events through the `/bizevents/ingest` endpoint |
| Log Live Archives | A Grail bucket with the retention you need, filled by an OpenPipeline **Bucket assignment** processor |
| Metric normalization rules (rename / drop) | OpenPipeline **Rename fields**, **Remove fields** and **Drop record** processors, which support metrics |
| Database monitoring | The **Databases** app, connected through an ActiveGate |
| On-host integrations (NGINX, Kafka, RabbitMQ and others) | The matching extension from Dynatrace Hub |
| Custom entities | OpenPipeline **Smartscape node** and **Smartscape edge** processors, or an extension that models topology |
| Cloud integrations, including CloudWatch Metric Streams | An AWS, Azure or Google Cloud connection |
| Kubernetes integration | Dynatrace Operator with a DynaKube |
| Prometheus | The OpenTelemetry Collector, or the Prometheus extension |
| OpenTelemetry data | OTLP ingest, directly or through a Collector |
| StatsD | The OneAgent listener, an ActiveGate as remote listener, or the OpenTelemetry Collector |
| AI monitoring | AI observability |
| Network monitoring (SNMP, NetFlow) | SNMP extensions, and the Collector's NetFlow receiver |
| Vulnerabilities, including muted ones | The **Vulnerabilities** app; set the mute status again there |

> <sub>**Sources:**</sub>
> - <sub>[methods-of-masking-sensitive-data (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-use-cases/methods-of-masking-sensitive-data), [stages-and-processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors), [smartscape-extraction (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/smartscape-extraction)</sub>
> - <sub>[bo-events-capturing-external-sources (DT docs)](https://docs.dynatrace.com/latest/observe/business-events/bo-events-capturing/bo-events-capturing-external-sources), [databases (DT docs)](https://docs.dynatrace.com/latest/observe/databases), [extensions (DT docs)](https://docs.dynatrace.com/latest/ingest/extensions)</sub>
> - <sub>[amazon-web-services (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services), [microsoft-azure-services (DT docs)](https://docs.dynatrace.com/latest/ingest/microsoft-azure-services), [google-cloud-platform (DT docs)](https://docs.dynatrace.com/latest/ingest/google-cloud-platform), [setup-on-k8s (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s)</sub>
> - <sub>[prometheus (DT docs)](https://docs.dynatrace.com/latest/ingest/extension-data-sources/prometheus), [opentelemetry (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry), [statsd (DT docs)](https://docs.dynatrace.com/latest/ingest/extend-dynatrace/extend-metrics/statsd), [netflow (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector-use-cases/netflow), [snmp-autodiscovery (DT docs)](https://docs.dynatrace.com/latest/observe/extensions/snmp-autodiscovery)</sub>
> - <sub>[ai-observability-for-generative-ai (DT docs)](https://docs.dynatrace.com/latest/observe/ai-observability-for-generative-ai), [vulnerabilities-overview (DT docs)](https://docs.dynatrace.com/latest/secure/vulnerabilities-overview)</sub>

---

## Table of Contents

1. [Log Forwarding Patterns](#forwarding)
2. [Drop Rules → OpenPipeline Filters](#drops)
3. [Log Parsing — Grok → DPL](#parsing)
4. [Tag Taxonomy Migration](#tags)
5. [Cost Optimization Patterns](#cost)
6. [Validation Queries](#validation)
7. [Working Sequence for Logs-Only Migration](#sequence)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Platform engineers, FinOps stakeholders |
| **Standalone** | This notebook is self-contained for logs/tags/drops migration. No required prerequisite reading. |
| **Optional depth** | NRLC-08 (validation), NRLC-09 (end-to-end runbook) |
| **Recommended companion** | ORGNZ-02 / ORGNZ-99 (Grail bucket strategy this maps onto) |
| **Permissions** | To run the example queries: `storage:logs:read`, `storage:entities:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="translation-ctx"></a>
## Embedded Translation Context — Log Filter & Parsing Patterns

Drop rules translate from NRQL to an OpenPipeline matching condition written in DQL; parsing rules translate from Grok to DPL.

### Drop rule (NRQL filter → OpenPipeline drop processor)
```sql
-- NRQL
DELETE FROM Log WHERE message LIKE '%health%' AND service = 'frontend'
```

```text
# OpenPipeline "Drop record" processor — matching condition (DQL)
matchesValue(content, "*health*") and k8s.workload.name == "frontend"
```

The NR `service` attribute has no fixed Dynatrace counterpart on logs — map it to whatever attribute your logs actually carry (check with the coverage query in §6). On the validation tenant `service.name` was set on about 2% of logs and `k8s.workload.name` on about 22% (10/05/2026); a rule written against an attribute your logs lack matches nothing and drops nothing. Write substring tests as `matchesValue(field, "*text*")` — OPLOGS-03 records that matching conditions reject `contains()`.

### Parsing rule (Grok → DPL)
```text
-- Grok
%{IPORHOST:client_ip} - %{NUMBER:response_ms} %{TIMESTAMP_ISO8601:ts}
```

```text
NSPACE:client_ip ' - ' DOUBLE:response_ms ' ' TIMESTAMP('yyyy-MM-ddTHH:mm:ss.SSSZ'):ts
```

Tested with `data record(content = "…") | parse content, "…"` on `10.0.0.1 - 123 2026-10-05T12:00:00.123Z`, `10.0.0.1 - 123.5 2026-10-05T12:00:00.004Z` and `api.example.com - 123 2026-10-05T12:00:00.123Z` — all three parse (10/05/2026). The literal translation `IPADDR:client_ip ' - ' INT:response_ms ' ' TIMESTAMP('yyyy-MM-dd''T''HH:mm:ss.SSS'):ts` returns null on all three: `IPADDR` rejects host names (Grok `IPORHOST` accepts them), `INT` rejects decimals (Grok `NUMBER` accepts them), and the timestamp format does not cover the trailing `Z`. The `.SSSZ` timestamp matcher in the converted pattern needs exactly three fraction digits: on `10.0.0.1 - 123 2026-10-05T12:00:00.123456Z` and `10.0.0.1 - 123 2026-10-05T12:00:00Z` every field is null (12/04/2026). The §3 table gives a pattern for mixed fractions.

### Tag rule (NR entity tag → OpenPipeline enrichment)
```yaml
# OpenPipeline enrichment that adds environment attribute to ingested logs
matcher: matchesValue(k8s.namespace.name, {"prod", "prod-*"})   # list your exact production namespaces; "*prod*" and "*-prod" also match non-prod and pre-prod
field: environment
value: prod
```

### What to Check per Pattern

| Pattern | Check before you enable it |
|---------|-------|
| Simple `WHERE` drop rule | Translates to a DQL matching condition on a Drop record processor, once the NR attribute is mapped to a field your logs carry |
| Drop rule with OR/AND/NOT | Boolean operators map directly; keep the parentheses |
| Drop rule with regex | Verify the DPL equivalent against sample lines |
| Standard Grok primitives | Use the right DPL matcher: `IPORHOST` → `NSPACE`, `NUMBER` → `DOUBLE`, `WORD` → `WORD` (see §3) |
| Custom Grok library | Expand each custom pattern first; it may need a different DPL pattern |
| Tag rule on entity attribute | Becomes OpenPipeline enrichment |

<a id="forwarding"></a>
## 1. Log Forwarding Patterns

NR's primary log ingest paths:

| Source | NR Endpoint | DT Equivalent |
|--------|-------------|---------------|
| Filebeat / Fluent Bit | NR Log API | OneAgent log ingest or Fluent Bit → OpenPipeline |
| Lambda log forwarder | NR Lambda extension | Dynatrace Lambda extension or CloudWatch → Firehose → OpenPipeline |
| K8s log integration | NR Kubernetes integration | DynaKube + log monitoring |
| Syslog | NR Syslog forwarder | Syslog ingestion on an Environment ActiveGate (Linux) — [Ingest syslog (DT docs)](https://docs.dynatrace.com/latest/ingest/extend-dynatrace/extend-logs/lma-log-ingestion-syslog) |
| HTTP/JSON | NR Log API | DT Log ingestion API |

**Migration:** reconfigure each forwarder to point at DT. Run dual-shipping (both NR and DT receive) for the dual-run period; cut NR after volume confirmation.

<a id="drops"></a>
## 2. Drop Rules → OpenPipeline Filters

NR drop rules filter at ingest. DT's equivalent is an OpenPipeline **Drop record** processor, whose matching condition is written in DQL (not DPL — DPL is the parsing language).

**NR drop rule (NRQL filter):**
```sql
DELETE FROM Log WHERE message LIKE '%health%' AND service = 'frontend'
```

**Equivalent OpenPipeline rule (Drop record processor, DQL matching condition):**
```text
# OpenPipeline "Drop record" processor — matching condition (DQL)
matchesValue(content, "*health*") and k8s.workload.name == "frontend"
```

Map NR `service` to an attribute your Dynatrace logs actually carry — `service.name` is often absent on OneAgent-collected logs (check with the coverage query in §6).

Create one Drop record processor per NR drop rule, so that you can enable, check and remove each rule on its own. For each rule:

1. Rewrite the condition as DQL: `=` becomes `==`, `LIKE '%text%'` becomes `matchesValue(field, "*text*")`, string literals take double quotes, and attribute names change to the ones your logs carry.
2. Run the condition as a `fetch logs | filter …` query over an hour of logs, and read a sample of what it matches. A dropped record is not stored, so a condition that matches too much loses data for good.
3. Add the processor, and test it with sample data before you save the pipeline.
4. Leave out NR rules that were already disabled, unless you still need them.

> <sub>**Sources:** [stages-and-processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"Drops a record. The record isn't processed further and isn't stored."*, [dql-matcher-in-openpipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline), [tutorial-log-processing-pipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/tutorial-log-processing-pipeline).</sub>

<a id="parsing"></a>
## 3. Log Parsing — Grok → DPL

NR uses Grok patterns for log parsing; DT uses DPL (Dynatrace Pattern Language).

Both are pattern languages but with different syntax. Convert each Grok rule by hand using this table:

| Grok | DPL |
|------|-----|
| `%{IPORHOST:client_ip}` | `NSPACE:client_ip` (or `IPADDR:client_ip` when only IP addresses occur — `IPADDR` rejects host names) |
| `%{NUMBER:duration_ms}` | `DOUBLE:duration_ms` (`INT` rejects decimals) |
| `%{TIMESTAMP_ISO8601:timestamp}` | `TIMESTAMP('yyyy-MM-ddTHH:mm:ss.SSSZ'):timestamp` for fractional seconds; `ISO8601:timestamp` matches `2026-10-05T12:00:00Z` but returned null on `2026-10-05T12:00:00.123Z`. `.SSSZ` in turn returns null on 6-digit fractions (`2026-10-05T12:00:00.123456Z`) and on no fraction; for sources that mix them, `(ISO8601:timestamp \| TIMESTAMP('yyyy-MM-ddTHH:mm:ss.SSSZ'):timestamp \| TIMESTAMP('yyyy-MM-ddTHH:mm:ss.SSSSSSZ'):timestamp)` parsed all three (microseconds truncated to milliseconds; 12/04/2026) |
| `%{WORD:method}` | `WORD:method` |
| `%{DATA:rest}` | `LD:rest` |
| `%{GREEDYDATA:everything}` | `LD:everything` |

**Where conversion needs the most care:**

- Patterns built from common Grok aliases convert with the table above
- Patterns with custom Grok library imports: expand the custom aliases first, then convert
- Patterns that rely on Grok's regex-anywhere capability: expect to redesign them, because DPL is more positional

DPL parses are part of OpenPipeline; once converted, they apply at ingest before data lands in the bucket.

DPL does not backtrack the way Grok's regex engine does, so a literal Grok-to-DPL substitution can parse nothing: `LD:m LD:p ' ' INT:s` returns null on `GET /api/cart 200`, while `WORD:m ' ' LD:p ' ' INT:s` parses it (10/05/2026). Test every converted pattern against a sample line with `data record(content = "<sample>") | parse content, "<pattern>"` before it goes into a pipeline. FAQ-15 covers DPL matching semantics in full.

<a id="tags"></a>
## 4. Tag Taxonomy Migration

NR has account-wide tags applied to entities. DT has both **entity tags** (applied to discovered entities) and **Grail dimensions** (applied to ingested data).

| NR Tag Type | Gen3 DT Equivalent |
|------------|---------------------|
| Entity tag (e.g., `env:prod` on a host) | OpenPipeline enrichment that adds the same attribute to incoming data (e.g., `environment = "prod"`) |
| Workload tag | OpenPipeline enrichment emitting `workload.name = "<value>"` + optional bucket routing |
| Account-level tag | OpenPipeline enrichment scoped by ingest source / bucket |

*(Note: Gen2 entity tags and auto-tagging rules still exist, but the canonical Gen3 pattern enriches data at ingest so the attribute is queryable in DQL and can drive bucket routing or `dt.security_context`, which IAM conditions can scope. The attribute itself is not an IAM condition.)*

**Recommended approach:** convert NR tags to **OpenPipeline enrichment rules**. New ingested data automatically receives the attribute as it lands in Grail, so DQL queries and IAM bucket-scoping work without depending on Gen2 entity tagging.

```yaml
# OpenPipeline enrichment example
matcher: matchesValue(k8s.namespace.name, {"prod", "prod-*"})   # list your exact production namespaces; "*prod*" and "*-prod" also match non-prod and pre-prod
field: environment
value: prod
```

Create one **Add fields** processor per tag key and value. In its matching condition, use `matchesValue` rather than `contains()`, which matching conditions reject (§ Embedded Translation Context). Pick one field name per tag key and use it in every pipeline, so that DQL filters and segments work across data types. (Gen2 auto-tagging still works on hybrid tenants but is not the recommended Gen3 approach.)

> <sub>**Sources:** [iam-policystatements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements) — *"Custom field for security context."*, [stages-and-processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"Adds fields with name and value."*</sub>

<a id="cost"></a>
## 5. Cost Optimization Patterns

Migration is a chance to reset the cost profile. Common patterns:

| Optimization | Approach |
|--------------|----------|
| Drop noisy health-check logs | OpenPipeline drop rule. Scope it to the emitting workload, as in §2, and add `and not(status == "ERROR")`: a bare `*health*` term also matches error records whose text mentions a health check. Run the condition as a query over an hour of logs before enabling it |
| Drop DEBUG in production | OpenPipeline drop rule scoped to prod namespaces |
| Tier infra logs to 14 days | Route to a 14-day bucket (vs. 35-day default) |
| Tier compliance logs to 365 days | Route to a usage-based pricing bucket |
| Extract metrics from logs | OpenPipeline metric extraction (avoids querying raw logs) |
| Reduce low-value high-volume logs | Sample at the source or forwarder; OpenPipeline has no log sampling processor. In OpenPipeline, use a Drop record condition, or No storage assignment to keep metric extraction |

Combined, these can lower DPS spend substantially compared with a default-bucket-only deployment; in community practice the saving varies by estate, so measure your own baseline before committing to a number. See **ORGNZ-02 / ORGNZ-99** for the full Grail bucket design pattern.

<a id="validation"></a>
## 6. Validation Queries

After log migration, run these DQL queries to confirm:

### Volume parity (DT vs. NR)
```dql
fetch logs, from:-1d
| summarize records = count(), by:{dt.system.bucket}
| sort records desc
```

Compare against NR's `SELECT count(*) FROM Log SINCE 1 day ago` for the same window. Run the comparison before you enable the Dynatrace-only drop rules from §5, or exclude the dropped classes from both counts: once those drops are on, Dynatrace volume is lower by design. Investigate any gap you cannot explain.

### Attribute coverage (before writing a drop rule)
```dql
fetch logs, from:-1h
| summarize {total = count(), service_name = countIf(isNotNull(service.name)), k8s_workload = countIf(isNotNull(k8s.workload.name)), process_group = countIf(isNotNull(dt.entity.process_group))}
```

Shows which attribute can stand in for NR `service`. A drop rule on an attribute that is mostly null matches nothing.

### Drop rule effectiveness
```dql
fetch logs, from:-1h
| filter matchesValue(content, "*health*") and k8s.workload.name == "frontend"
| summarize records = count()
```

Use the **same condition as the rule**. If the drop rule is working, this returns 0. A 0 is only evidence if the same query returned records over a window before the rule took effect: a wrong workload name, a missing attribute or no matching logs in the window also return 0. An unscoped check (`contains(content, "health")` alone) also counts health-check lines from sources the rule was never meant to drop, so it cannot reach 0.

### Parsing extraction
```dql
fetch logs, from:-1h
| filter isNotNull(client_ip)
| summarize n = count(), by:{client_ip}
| sort n desc
| limit 10
```

If parsing is working, parsed fields should be non-null.

### Tag application (Gen3 — DQL on enriched data)
```dql
fetch logs, from:-1h
| filter environment == "prod"
| summarize records = count(), by:{environment}
```

Should return enriched data tagged with the expected environment value. For Gen2 entity-tag verification on hybrid tenants, filter the entity's `tags` array:

```dql
fetch dt.entity.host
| filter in("env:prod", tags)
| fields id, entity.name, tags
```

The string must match the tag exactly as stored, including any `[Context]` prefix (for example `[Environment]dt.cost.product:Product1`). There is no `tag()` function in DQL.

<a id="sequence"></a>
## 7. Working Sequence for Logs-Only Migration

1. **Inventory.** List the NR log sources, drop rules, parsing rules, obfuscation rules and entity tags, with the owner of each.
2. **Create the buckets** the data will land in (§5), before any data arrives.
3. **Build the pipeline in OpenPipeline.** Add masking and parsing first, then enrichment (§4), then the drop rules (§2). Test every DPL pattern and matching condition against sample data first (§3, §6).
4. **Reconfigure the log forwarders** (Filebeat, Fluent Bit, Lambda extension) to send to Dynatrace as well as New Relic (§1).
5. **Compare volume** while the Dynatrace-only drop rules (§5) are still off (§6), then enable them one at a time and confirm each one works.
6. **Dual-ship for 1–2 weeks**, then stop sending to New Relic.

Record every pipeline, processor and bucket you create, so that you can undo a wave (**NRLC-08** §6).

## Summary

The logs/tags/drops layer is where migration pays for itself in cost terms. Drop rules translate rule by rule once each NR attribute is mapped to a field your logs carry; Grok→DPL parsing needs the right DPL matcher for each primitive and a test against sample lines; tags become OpenPipeline enrichment rules that attach attributes to ingested data (Gen3 pattern). Combined with a tiered Grail bucket strategy (see **ORGNZ-02 / ORGNZ-99**), expect a substantial cost reduction; measure your own baseline to size it.

Continue to **NRLC-08 Validation, Diff & Rollback** for the verification layer.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
