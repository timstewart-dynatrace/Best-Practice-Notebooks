# OPLOGS-03: OpenPipeline Processing

> **Series:** OPLOGS — OpenPipeline Logs | **Notebook:** 3 of 8 | **Created:** December 2025 | **Last Updated:** 12/30/2026

## Configuring Pipeline Stages for Log Transformation
This notebook covers OpenPipeline processing stages: parsing, enrichment, metric extraction, event generation, bucket routing, and filtering.

---

## Table of Contents

1. [Enrichment at the Source](#enrichment-at-the-source)
2. [Parsing & Field Extraction](#parsing-field-extraction)
3. [Metric Extraction from Logs](#metric-extraction-from-logs)
4. [Attribute Creation & Enrichment](#attribute-creation-enrichment)
5. [Event Generation from Logs](#event-generation-from-logs)
6. [Bucket Routing](#bucket-routing)
7. [Filtering (Drop Record)](#filtering-sampling)
8. [Complete Pipeline Example](#complete-pipeline-example)
9. [📝 Summary](#summary)
10. [➡️ Next Steps](#next-steps)
11. [📚 References](#references)

---


## Prerequisites

- ✅ Access to a Dynatrace environment with log data
- ✅ Permissions to run the DQL cells: `storage:logs:read`, `storage:bizevents:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements))
- ✅ OpenPipeline configuration permissions
- ✅ Completed OPLOGS-01 and OPLOGS-02



<a id="enrichment-at-the-source"></a>
## 1. Enrichment at the Source

> **OneAgent Attribute Enrichment (OneAgent 1.333+):** OneAgent can enrich all telemetry (metrics, spans, logs, events) with primary fields (`dt.security_context`, `dt.cost.costcenter`) and primary tags (`primary_tags.environment`, `primary_tags.team`) at the source — feeding directly into OpenPipeline routing, bucket assignment, and Grail permissions. Set them at install time with `--set-host-tag`, on existing hosts with `oneagentctl --set-host-tag`, or per process with `DT_TAGS`. See [Primary Grail fields and tags enrichment through OneAgent (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-attribute-enrichment).

<a id="parsing-field-extraction"></a>
## 2. Parsing & Field Extraction
Parsing extracts structured fields from unstructured log content **at ingestion time**.

### DPL (Dynatrace Pattern Language) Matchers

![DPL Matchers](images/03-dpl-matchers.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
DPL Pattern Matchers Quick Reference:

Text Matchers:
- LD: Line data (minimal - stops at the next delimiter) - "error in module"
- WORD: Single word - "ERROR"
- DATA: Any text, across lines - "any content"
- NSPACE: Non-whitespace - "user@host.com"
- SPACE: Whitespace characters - spaces, tabs and line breaks

Number Matchers:
- INT: Integer - -1, 42, 1000
- LONG: Long integer - 9223372036854775807
- DOUBLE: Decimal number - 3.14, -0.5
- BOOLEAN: true/false
- HEXINT: Hex integer - 0x1F, 0xFF

Network / Structured:
- IPADDR: IPv4/IPv6 address - 10.0.0.1, ::1
- IPV4: IPv4 only - 192.168.1.100
- IPV6: IPv6 only - 2001:db8::1
- DQS: Double-quoted string - "quoted str"
- JSON: JSON object - {"k": "v"}

Time / Date:
- TIMESTAMP: Date/time (default yyyy-MM-dd HH:mm:ss) - 2024-01-15 14:30:00
- ISO8601: ISO 8601 timestamp - 2024-01-15T14:30:00Z
- TIME: Time, e.g. TIME('HH:mm:ss') - 14:30:00
- DURATION: Time duration (takes no unit argument — `2h30m` is NOT parsed as two and a half hours; test with `data record(...)`)

Syntax: MATCHER:fieldname (e.g., INT:status_code) or MATCHER (no capture). Full catalog: FAQ-15 section 4.
-->

| Matcher | Description | Example Match |
|---------|-------------|---------------|
| `LD` | Line data (to delimiter) | Any text |
| `INT` | Integer | `42`, `-17` |
| `DOUBLE` | Decimal number | `3.14`, `-0.5` |
| `IPADDR` | IP address | `192.168.1.1` |
| `WORD` | Word characters | `hello123` |
| `TIMESTAMP` | Date/time | Various formats |
| `JSON` | JSON object (use `JSON_ARRAY` for arrays, `JSON_VALUE` for either) | `{"key": "value"}` |

### OpenPipeline Parse Processor

A parse is a **DQL** processor in the pipeline's **Processing** stage. OpenPipeline has no processor configuration file; you add the processor in **Settings > Process and contextualize > OpenPipeline > Logs > Pipelines**:

| Field | Value |
|---|---|
| Processor | DQL |
| Name | `parse-http-logs` |
| Matching condition | `matchesValue(content, "*HTTP/1.1*")` |
| DQL processor definition | see below |

```dql
// Apache/Nginx common log format, e.g.
// 10.1.1.1 - frank [12/Dec/2024:10:30:45 +0000] "GET /api/users HTTP/1.1" 200 1234
parse content, "IPADDR:client_ip SPACE LD SPACE LD SPACE '[' TIMESTAMP('dd/MMM/yyyy:HH:mm:ss Z'):request_time ']' SPACE '\"' LD:method SPACE LD:path SPACE LD '\"' SPACE INT:status_code SPACE INT:bytes"
```

`TIMESTAMP` needs the format string when the log is not `yyyy-MM-dd HH:mm:ss`, and identity and user are two separate `LD` fields — without either, the whole parse returns null (verified with `data record(...)`, 10/02/2026).

```dql
// Discover log patterns for parsing design
fetch logs, from: now() - 1h
| fieldsAdd content_preview = substring(content, from: 0, to: 100)
| summarize {count = count()}, by: {content_preview}
| sort count desc
| limit 20
```

```dql
// Test parse pattern before configuring in OpenPipeline
// Expects lines that START with the method, single-spaced, e.g. "GET /api/users 200 45ms" — parse anchors at the start of the field
// Returns rows only for lines of this exact shape; the range filter drops counters that land in the status position
// (multi-space stats tables parsed with SPACE/INT returned "status codes" like 211653; validation tenant, 10/12/2026)
fetch logs, from: now() - 1h
| filter contains(content, "GET") OR contains(content, "POST")
| parse content, "[A-Z]+:method ' ' NSPACE:path ' ' INT:status_code ' '"
| filter status_code >= 100 and status_code <= 599
| summarize {count = count()}, by: {method, status_code}
| sort count desc
| limit 15
```

```dql
// Verify fields already extracted by OpenPipeline
fetch logs, from: now() - 1h
| summarize {
    has_loglevel = countIf(loglevel != "NONE"),
    has_trace_id = countIf(isNotNull(trace_id)),
    has_span_id = countIf(isNotNull(span_id))
  }
```

<a id="metric-extraction-from-logs"></a>
## 3. Metric Extraction from Logs
**Extract metrics with dimensions** from log data at ingestion time. This is powerful for:
- Creating SLIs from log patterns
- Building dashboards without log queries
- Enabling metric-based alerting

### OpenPipeline Metric Extraction

A **Value metric** processor in the **Metric extraction** stage. The fields it reads (`duration_ms`, `http.method`, `http.status_code`) must already exist — parse them in the Processing stage first.

| Field | Value |
|---|---|
| Processor | Value metric |
| Name | `extract-request-metric` |
| Matching condition | `isNotNull(duration_ms)` |
| Metric key | `log.request.duration` |
| Value | field `duration_ms` |
| Dimensions | `k8s.namespace.name`, `http.method`, `http.status_code` |

> **Write matching conditions without `contains()`.** OpenPipeline matchers accept only a subset of DQL, and `contains()` and `in()` are rejected there (the verifier error `The function contains() isn't enabled.`). Use `matchesValue(field, "*text*")` (case-insensitive substring) or `matchesPhrase(field, "text")` (whole words). The conditions in this notebook's configuration sketches are written that way. `contains()` is still fine inside a DQL processor statement and in queries.

### Common Metric Extraction Patterns

| Log Pattern | Metric | Dimensions |
|-------------|--------|------------|
| Request completed | `log.request.count` | service, method, status |
| Response time | `log.response.duration` | endpoint, status_code |
| Error occurred | `log.error.count` | error_type, service |
| Queue depth | `log.queue.size` | queue_name |

### SaaS 1.337 (April 2026): Recommended Fields for Extraction Processors

When you configure an extraction processor (metric, Davis event, business event or SDLC event), OpenPipeline suggests the fields to extract. Per the SaaS 1.337 release note: *"Recommendations automatically cover all permission- and cost-relevant fields or dimensions, with support for all Smartscape identifiers and Grail primary tags."* — so dimensions such as `dt.security_context`, `dt.cost.costcenter`, `dt.smartscape.*` and `primary_tags.*` are offered by default. Existing processors are unchanged.

> <sub>**Sources:** [SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337)</sub>

---

```dql
// Identify logs with numeric values for metric extraction
// (no bare "ms" term: as a substring it matches words such as "items" and "systems")
fetch logs, from: now() - 1h
| filter contains(content, "duration") 
        OR contains(content, "latency") 
        OR contains(content, "time=")
| fieldsAdd content_preview = substring(content, from: 0, to: 120)
| summarize {count = count()}, by: {content_preview}
| sort count desc
| limit 15
```

```dql
// Simulate metric extraction: count by dimensions
// status == "ERROR" covers every error-class level (ERROR, SEVERE, CRITICAL, FATAL, …);
// loglevel == "ERROR" alone misses SEVERE and the rest
// k8s.workload.name is not set on every log; a row with an empty workload counts the logs without it, so check its share
fetch logs, from: now() - 1h
| filter isNotNull(k8s.namespace.name)
| summarize {
    request_count = count(),
    error_count = countIf(status == "ERROR")
  }, by: {k8s.namespace.name, k8s.workload.name}
| fieldsAdd error_rate = round((error_count * 100.0) / request_count, decimals: 2)
| sort error_count desc
| limit 15
```

```dql
// Preview: What dimensions would be valuable?
fetch logs, from: now() - 1h
| summarize {
    unique_namespaces = countDistinct(k8s.namespace.name),
    unique_workloads = countDistinct(k8s.workload.name),
    unique_pods = countDistinct(k8s.pod.name),
    unique_hosts = countDistinct(dt.entity.host),
    unique_sources = countDistinct(dt.openpipeline.source)
  }
```

<a id="attribute-creation-enrichment"></a>
## 4. Attribute Creation & Enrichment

### Sprint 1.345 (August 2026): Inline Lookup Processor

Enrichment that previously needed a DQL `if()` ladder — or an external system — can now be expressed as a **lookup table defined inside the processor**. The **Inline lookup** processor maps an existing attribute to a new or updated value with no external connection.

| Fits | Example |
|---|---|
| Code → description | HTTP or application error code to a human-readable meaning |
| Identifier → ownership | App ID to business unit or cost centre |
| Attribute → security context | Existing attribute to a `dt.security_context` value |

It is available in the **Processing** stage of the logs, generic events, SDLC events, security events, business events, spans, metrics, user events and user sessions scopes — not Davis events or system events (Stages and processors in OpenPipeline, processor table). SaaS 1.345 released 08/11/2026 with a **staged tenant rollout**; verify the processor is present in your pipeline editor before designing against it. The `if()`-ladder pattern shown below remains correct and keeps working, and is still the better fit when the mapping is computed rather than enumerated.

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors), [What's new in SaaS 1.345 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-345)</sub>

Add **computed attributes** to logs for enhanced analysis and filtering.

### OpenPipeline Field Processor

Computed attributes are a **DQL** processor in the Processing stage. Matching condition `true`; processor definition:

```dql
fieldsAdd environment = if(contains(k8s.namespace.name, "prod"), "production",
                        else: if(contains(k8s.namespace.name, "staging"), "staging",
                        else: "development"))
| fieldsAdd severity_score = if(status == "ERROR", 3,
                             else: if(status == "WARN", 2,
                             else: 1))
| fieldsAdd team_owner = if(contains(k8s.namespace.name, "payment"), "platform-team",
                         else: if(contains(k8s.namespace.name, "frontend"), "web-team",
                         else: "unknown"))
```

`contains()` is fine **inside** a DQL processor definition; it is only the matching condition that rejects it.

### Common Attribute Patterns

| Attribute | Source | Use Case |
|-----------|--------|----------|
| `environment` | namespace name | Filter prod vs dev |
| `team_owner` | namespace/labels | Route alerts |
| `severity_score` | status | Prioritization |
| `log_category` | content patterns | Classification |

```dql
// Preview attribute creation logic (same expressions as the processor above)
// severity_score keys on status, so SEVERE, CRITICAL and FATAL score 3 like ERROR
fetch logs, from: now() - 1h
| filter isNotNull(k8s.namespace.name)
| fieldsAdd environment = if(contains(k8s.namespace.name, "prod"), "production",
                          else: if(contains(k8s.namespace.name, "staging"), "staging",
                          else: "development"))
| fieldsAdd severity_score = if(status == "ERROR", 3,
                             else: if(status == "WARN", 2,
                             else: 1))
| summarize {count = count()}, by: {environment, severity_score, status, loglevel}
| sort environment asc, severity_score desc
```

```dql
// Categorize logs by content patterns
fetch logs, from: now() - 1h
| fieldsAdd log_category = if(contains(content, "exception", caseSensitive: false) OR contains(content, "error", caseSensitive: false), "exception",
                           else: if(contains(content, "request") OR contains(content, "response"), "http",
                           else: if(contains(content, "database") OR contains(content, "query"), "database",
                           else: if(contains(content, "auth") OR contains(content, "login"), "security",
                           else: "general"))))
| summarize {count = count()}, by: {log_category, loglevel}
| sort count desc
```

```dql
// Identify namespaces for team ownership mapping
fetch logs, from: now() - 1h
| filter isNotNull(k8s.namespace.name)
| summarize {log_count = count()}, by: {k8s.namespace.name}
| sort log_count desc
| limit 20
```

<a id="event-generation-from-logs"></a>
## 5. Event Generation from Logs
Create **business events** from specific log patterns. Events flow to Grail and can trigger workflows.

### Business event processor (Data extraction stage)

Event generation is a **Business event** processor in the pipeline's **Data extraction** stage — there is no configuration file to write. In **Settings > Process and contextualize > OpenPipeline > Logs > Pipelines**, open the pipeline, go to **Data extraction**, and add one processor per event. Each takes a *Name*, a *Matching condition*, an *Event type* and an *Event provider* (each either a record field or a static string), and a *Field extraction* choice (all fields, only listed fields, or all except listed fields):

| Name | Matching condition | Event type (static) | Event provider (static) | Field extraction |
|------|--------------------|---------------------|-------------------------|------------------|
| `payment-completed` | `matchesValue(content, "*payment*") AND matchesValue(content, "*completed*")` | `com.example.payment.completed` | `payment-service` | Fields to extract: `payment_id`, `amount`, `currency`, `customer_id` |
| `critical-error` | `status == "ERROR" AND matchesValue(content, "*critical*")` | `com.example.critical.error` | `app-logs` | Fields to extract: `error_type`, `k8s.namespace.name` |

The fields you extract must already exist on the record when the Data extraction stage runs — parse `payment_id`, `amount` and the others in the **Processing** stage first (§2). Matching conditions accept only a subset of DQL: `contains()` and `in()` are rejected (the verifier error `The function contains() isn't enabled.`), so substring tests use `matchesValue(field, "*text*")`, which is case-insensitive. Both conditions above verify as valid logs matchers; the error condition uses `status == "ERROR"` so SEVERE, CRITICAL and FATAL records are included (see the error-count query in §3).

### Event Use Cases

| Log Pattern | Event Type | Processor | Purpose |
|-------------|------------|-----------|----------|
| Order completed | `order.completed` | Business event | Business analytics |
| User signup | `user.registered` | Business event | Funnel tracking |
| Deployment | `deployment` | **Software development lifecycle event** (same stage) | Change tracking — SDLC events, not business events, are the documented path for deployments, builds and releases |
| Critical error | `error.critical` | Business event | Workflow trigger — **not** a problem; see below |

### Business events do not open problems

Both processors above are **Business event** processors, and that determines what the output can do. A business event lands in Grail, is queryable, and can trigger a workflow — but it **never raises a Davis problem** and never enters problem correlation. The `error.critical` row above is the one to watch: a critical-error business event is a perfectly good workflow trigger, and it is not an incident. Nothing in the Problems app will show it, and no on-call escalation built on problem triggers will see it.

That distinction decides which processor you want:

| You want | Extract as | Opens a problem? | Correlation key applies? |
|---|---|---|---|
| Analytics, funnels, KPIs, a workflow hook | **Business event** (`bizevents`) | No | No — not part of this path |
| An alert that participates in incident response | **Davis event** | Yes, for a problem-raising `event.type`; info and warning events (such as `CUSTOM_INFO`, `WARNING`) don't open problems | **Yes** — set `dt.smartscape_source.id` to a real entity |

If you need the second, bind the event to a Smartscape entity. The Davis stage docs list `dt.smartscape_source.id` as recommended, not required (*"Events that aren't bound to an entity are still stored and can open a problem."*), and binding is what gives the problem context: *"ensuring sufficient context to the problem, including topology, impact analysis, and correlation"*. Events sharing a `dt.smartscape_source.id` merge into a single problem, and the docs ask for the field to be set to an existing Smartscape entity ID. They do not document where a Davis event lands when it is left unset — the one documented environment-entity fallback belongs to the Events API v2, for events posted without an `entitySelector`. On a validation tenant, most events without a `dt.smartscape_source.id` named the **environment** entity instead (re-checked 09/28/2026 over 1 day: 3,940 named the environment; 691 named no entity at all). Extractions that land on that one entity collapse into one problem — which, for a per-record processor firing at log volume, produces a permanently-open problem that names nothing you can act on. Since extraction can only read fields already on the record, that means the source stream must be entity-enriched first (§4 above, and the OneAgent attribute-enrichment note in §1). OPMIG-07 covers the Davis-event extraction configuration and carries a coverage query for checking the source stream; AIOPS-03 §1 covers the correlation rules.

> <sub>**Sources:** [Avoid overalerting (DT docs)](https://docs.dynatrace.com/latest/best-practices/intelligence/avoid-overalerting) — *"make sure to set the dt.smartscape_source.id field to an existing Smartscape entity ID, like a host or service entity ID rather than an arbitrary string"* and *"While CUSTOM_INFO and WARNING events don’t open problems"*, [Event analysis and correlation (DT docs)](https://docs.dynatrace.com/latest/intelligence/event-analysis-and-correlation) — *"Like info events, warnings don’t result in the creation of a new problem."*, [Davis stage in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/davis-stage) — *"In the Davis stage, you can extract Davis events from incoming records that match a condition and send them to root cause analysis."*, [Data extraction stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/data-extraction) — *"The Business event processor extracts a business event and re-ingests it."* and, for SDLC events, *"used to track deployments, builds, and releases from CI/CD logs or generic events"*, [DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline). **Derived:** the two-row processor-choice table maps that documented entity-ID guidance onto the bizevents-vs-Davis-event split this section configures; the environment-entity outcome above is a dated tenant observation, not a documented contract.</sub>

```dql
// Discover patterns suitable for event generation
fetch logs, from: now() - 1h
| filter contains(content, "completed") 
        OR contains(content, "success")
        OR contains(content, "failed")
        OR contains(content, "created")
| fieldsAdd content_preview = substring(content, from: 0, to: 100)
| summarize {count = count()}, by: {content_preview}
| sort count desc
| limit 20
```

```dql
// Check existing bizevents (if any generated)
fetch bizevents, from: now() - 24h
| summarize {count = count()}, by: {event.type}
| sort count desc
| limit 15
```

```dql
// Preview: what the `critical-error` business event processor (§5 table) would extract
// Same condition as the processor: status == "ERROR" AND matchesValue(content, "*critical*")
// matchesValue() is case-insensitive, so CRITICAL, Critical and critical all match.
// would_become_events = 0 means none of your error logs contain the word; change the keyword to one your logs use.
fetch logs, from: now() - 1h
| filter status == "ERROR"
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {error_records = count(), would_become_events = countIf(matchesValue(content, "*critical*"))}, by: {k8s.namespace.name}
| sort would_become_events desc, error_records desc
| limit 20
```

<a id="bucket-routing"></a>
## 6. Bucket Routing
Route logs to **appropriate buckets** based on content, source, or computed attributes.

### Why Bucket Routing Matters

| Bucket | Logs | Retention | Cost Impact |
|--------|------|-----------|-------------|
| `default_logs` | Standard | 35 days | Baseline |
| `debug_logs` | DEBUG/TRACE | 7 days | Storage for that data ~80% lower (7 of 35 days) |
| `audit_logs` | Security/compliance | 365 days | Compliance |
| `error_logs` | Errors only | 90 days | Investigation |

### Bucket Assignment Processors

Buckets are chosen by **Bucket assignment** processors in the pipeline's **Bucket assignment** stage — *first match only*, so the order of the rows matters. (A *route* picks the pipeline; it does not pick the bucket.)

| # | Matching condition | Bucket |
|---|---|---|
| 1 | `loglevel == "DEBUG" OR loglevel == "TRACE"` | `debug_logs` |
| 2 | `matchesValue(content, "*audit*") OR matchesValue(content, "*security*")` | `audit_logs` |
| 3 | `status == "ERROR"` | `error_logs` |

`status == "ERROR"` covers SEVERE, CRITICAL, FATAL and the other error-class levels; `loglevel == "ERROR" OR loglevel == "FATAL"` would miss SEVERE. Records matching none of the rows are stored in the default bucket (`default_logs`) — confirm with the bucket query below.

> <sub>**Sources:** [Bucket assignment stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/bucket-assignment-stage) — *"Records that don't match any processor are stored in the default bucket of the configuration scope, for example, `default_logs`."*</sub>

```dql
// Current bucket distribution
fetch logs, from: now() - 1h
| summarize {count = count()}, by: {dt.system.bucket}
| sort count desc
```

```dql
// Preview routing decisions
fetch logs, from: now() - 1h
| fieldsAdd target_bucket = if(loglevel == "DEBUG" OR loglevel == "TRACE", "debug_logs",
                            else: if(contains(content, "audit") OR contains(content, "security"), "audit_logs",
                            else: if(status == "ERROR", "error_logs",
                            else: "default_logs")))
| summarize {count = count()}, by: {target_bucket, loglevel}
| sort count desc
```

```dql
// Estimate the retained volume that routing DEBUG/TRACE to a 7-day bucket avoids
// Log Retain is billed per GiB-day stored; Log Ingest & Process is billed per GiB ingested,
// so a shorter retention lowers Retain only. The records are still ingested.
// stringLength(content) is content length, not billed or stored volume: on a test tenant it was about a third
// of billed Ingest & Process. Scale by your own ratio from the billing usage events before pricing Retain.
fetch logs, from: now() - 24h
| fieldsAdd content_bytes = stringLength(content)
| summarize {
    total_logs = count(),
    content_mb = sum(content_bytes) / 1048576.0,
    debug_logs = countIf(loglevel == "DEBUG" OR loglevel == "TRACE"),
    debug_content_mb = sum(if(loglevel == "DEBUG" OR loglevel == "TRACE", content_bytes, else: 0)) / 1048576.0
  }
| fieldsAdd debug_pct = round((debug_logs * 100.0) / total_logs, decimals: 1)
| fieldsAdd debug_content_gib_35d = round(debug_content_mb * 35 / 1024.0, decimals: 2)
| fieldsAdd debug_content_gib_7d = round(debug_content_mb * 7 / 1024.0, decimals: 2)
| fieldsAdd content_gib_days_avoided_per_day = round(debug_content_mb * (35 - 7) / 1024.0, decimals: 2)
```

<a id="filtering-sampling"></a>
## 7. Filtering (Drop Record)
Reduce log volume by **dropping** low-value records at ingestion.

### Drop Record Processors

Two **Drop record** processors in the Processing stage (the processor has a name and a matching condition — nothing else):

| Name | Matching condition |
|---|---|
| `drop-health-checks` | `matchesValue(content, "*health*") AND loglevel == "INFO"` |
| `drop-heartbeats` | `matchesValue(content, "*heartbeat*") OR matchesValue(content, "*keepalive*")` |

> **There is no log-sampling processor.** None appears in the complete processor list in *Stages and processors in OpenPipeline*, and a matcher cannot sample — `random()` is rejected in OpenPipeline matchers. To drop DEBUG records outright, use a **Drop record** processor (`loglevel == "DEBUG"`) in the Processing stage. To keep metric extraction from DEBUG records while not storing them, use a **No storage assignment** processor in the Bucket assignment stage instead: *"The record continues through all pipeline stages, including metric extraction, and is not stored only at the end."*
>
> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"The following table lists alphabetically all available processors in a pipeline."*, [OpenPipeline processing examples (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples)</sub>

```dql
// Identify candidates for filtering (high volume, low value)
fetch logs, from: now() - 1h
| filter contains(content, "health")
        OR contains(content, "heartbeat")
        OR contains(content, "alive")
        OR matchesPhrase(content, "ready")
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {k8s.namespace.name, loglevel}
| sort count desc
| limit 15
```

```dql
// Calculate potential savings from filtering health checks
fetch logs, from: now() - 24h
| summarize {
    total_logs = count(),
    health_logs = countIf(contains(content, "health") OR contains(content, "heartbeat")),
    debug_logs = countIf(loglevel == "DEBUG")
  }
| fieldsAdd health_pct = round((health_logs * 100.0) / total_logs, decimals: 1)
| fieldsAdd debug_pct = round((debug_logs * 100.0) / total_logs, decimals: 1)
| fieldsAdd potential_reduction = round(((health_logs + debug_logs) * 100.0) / total_logs, decimals: 1)   // upper bound: a record can be both
```

<a id="complete-pipeline-example"></a>
## 8. Complete Pipeline Example
Here is one complete log pipeline, written as the processors you add in **Settings > Process and contextualize > OpenPipeline > Logs > Pipelines**. OpenPipeline has no importable pipeline file format of its own; each row is a processor, grouped by the stage it belongs to. Rows are listed in execution order, because *"The sequence of stages is fixed for all pipelines and cannot be modified."* Within a stage, processors run in the order you add them.

| # | Stage | Processor | Matching condition | Configuration |
|---|-------|-----------|--------------------|---------------|
| 1 | Processing | **Drop record** | `matchesValue(content, "*health*") AND loglevel == "INFO"` | — |
| 2 | Processing | **DQL** | `matchesValue(content, "GET *") OR matchesValue(content, "POST *")` | `parse content, "[A-Z]+:method ' ' NSPACE:path ' ' INT:http.status_code ' ' INT:duration_ms"` — for single-spaced lines that start with the method (`GET /api/users 200 45`); parse into `http.status_code`, not `status`, which is the log record's own status field. Check the 100–599 range at query time first (§2): `INT` takes any integer, so a counter in that position parses as a "status code" |
| 3 | Processing | **DQL** | `true` | `fieldsAdd environment = if(contains(k8s.namespace.name, "prod"), "production", else: "non-prod")` |
| 4 | Processing | **DQL** (masking — the pattern is DPL, not regex) | `true` | `fieldsAdd content = replacePattern(content, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "[EMAIL-MASKED]")` |
| 5 | Bucket assignment | **Bucket assignment** | `loglevel == "DEBUG"` | Bucket: `debug_logs` |
| 6 | Metric extraction | **Counter metric** | `isNotNull(http.status_code)` | Metric key `log.http.requests`; dimensions `k8s.namespace.name`, `http.status_code` |
| 7 | Data extraction | **Business event** | `status == "ERROR"` | Event type `com.app.error` (static); event provider `app-logs` (static) |

What the stage order means for this pipeline:

- **Drop record (1) removes the record for good.** *"Drops a record. The record isn't processed further and isn't stored."* Health checks it drops are not counted by the metric in row 6. To count them but not store them, drop nothing and use a **No storage assignment** processor in the Bucket assignment stage instead (§7).
- **Bucket assignment (5) runs before extraction (6, 7).** Records are extracted whichever bucket they go to.
- **`contains()` is fine inside a DQL processor (row 3) and rejected in a matching condition.** The processor statement verifies as valid, while the same function in a matcher fails with the verifier error `The function contains() isn't enabled.` Every matching condition above uses `matchesValue` / `isNotNull` / `==` and verifies as a valid logs matcher.
- **Routing is not bucket assignment.** A *route* sends records to a **pipeline**. The bucket is chosen inside that pipeline, by row 5.

> <sub>**Sources:**</sub>
> - <sub>[Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"The sequence of stages is fixed for all pipelines and cannot be modified."*</sub>
> - <sub>[Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"Drops a record. The record isn't processed further and isn't stored."*</sub>
> - <sub>[Metric extraction stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/metric-extraction) — *"The Counter metric processor increments a counter by 1 for each matching record."*</sub>
> - <sub>[Data extraction stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/data-extraction)</sub>
> - <sub>[DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline)</sub>

```dql
// Verify current pipeline processing — and how much is still on the classic pipeline
// dt.openpipeline.pipelines is set on classic records too ("logs:default"), so isNotNull() proves nothing
// dt.openpipeline.pipelines is an array: countDistinct counts distinct pipeline paths, not pipelines.
// For a per-pipeline count, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {
    total_logs = count(),
    classic = countIf(in(dt.openpipeline.pipelines, "logs:default")),
    unique_pipeline_paths = countDistinct(dt.openpipeline.pipelines)
  }, by: {dt.openpipeline.source}
| sort total_logs desc
```

```dql
// Pipeline processing summary
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {count = count()}, by: {dt.openpipeline.pipelines, dt.system.bucket}
| sort count desc
```

---

<a id="summary"></a>
## 📝 Summary
In this notebook, you learned:

✅ **Parsing** - Extract structured fields at ingestion  
✅ **Metrics** - Create dimensional metrics from logs  
✅ **Attributes** - Add computed fields for analysis  
✅ **Events** - Generate business events from patterns  
✅ **Routing** - Direct logs to appropriate buckets  
✅ **Filtering** - Drop low-value logs (or skip storage with No storage assignment)  

### Key Takeaway

> **Process at ingestion, not at query time.** OpenPipeline processing is fundamental to cost optimization, data quality, and operational efficiency.

---

<a id="next-steps"></a>
## ➡️ Next Steps
Continue to **OPLOGS-04: Buckets & Data Governance** to learn about storage management and retention policies.

---

<a id="references"></a>
## 📚 References
- [OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow)
- [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors)
- [Parse log lines and extract a metric (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/tutorial-log-processing-pipeline)
- [Get business events from logs and spans (DT docs)](https://docs.dynatrace.com/latest/observe/business-events/bo-events-capturing/bo-events-capturing-logs-and-spans)
- [Dynatrace Pattern Language (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language)
- [OpenPipeline processing examples (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
