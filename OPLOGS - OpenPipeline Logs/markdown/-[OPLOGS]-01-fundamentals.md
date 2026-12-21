# OPLOGS-01: OpenPipeline Fundamentals

> **Series:** OPLOGS — OpenPipeline Logs | **Notebook:** 1 of 8 | **Created:** December 2025 | **Last Updated:** 12/21/2026

## Understanding the Unified Data Ingestion Framework
This notebook introduces OpenPipeline, Dynatrace's unified data processing framework for logs, traces, metrics, and events.

> **Companion Series**
> - **OPMIG** — Migrating from classic logs to OpenPipeline? Start with **OPMIG-01: Why Migrate**
> - **OPIPE** — Ready to process spans, metrics, and events? Continue to **OPIPE-01: OpenPipeline as a Multi-Scope Platform**
> - **SPANS** — Need to query and analyze distributed traces? See **SPANS-01: Fundamentals**

---

## Table of Contents

1. [What is OpenPipeline?](#what-is-openpipeline)
2. [OpenPipeline Architecture](#openpipeline-architecture)
3. [Exploring Your OpenPipeline Data](#exploring-your-openpipeline-data)
4. [Key OpenPipeline Fields](#key-openpipeline-fields)
5. [Data Sources Explained](#data-sources-explained)
6. [Pipeline Stages](#pipeline-stages-overview)
7. [Environment Summary](#environment-summary)
8. [📝 Summary](#summary)
9. [➡️ Next Steps](#next-steps)
10. [📚 References](#references)

---


## Prerequisites

- ✅ Access to a Dynatrace environment with log data
- ✅ Permissions to run the DQL cells: `storage:logs:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements))
- ✅ DQL query permissions (viewer role minimum)
- ✅ Basic understanding of log management concepts

<a id="what-is-openpipeline"></a>
## 1. What is OpenPipeline?
**OpenPipeline** is Dynatrace's unified data ingestion and processing framework that replaces the classic log processing pipeline. It provides:

- **Unified Processing**: Single framework for logs, metrics, traces, and business events
- **Real-time Transformation**: Parse, enrich, mask, and route data at ingestion
- **Grail Storage**: Direct integration with Dynatrace's data lakehouse
- **Flexible Routing**: Send data to different buckets with custom retention
- **Cost Control**: Drop unnecessary data before storage

### OpenPipeline vs the Classic Log Pipeline

On Grail, OpenPipeline replaces the **classic log pipeline** — log processing rules under *Settings > Log Monitoring*. Both process records **before** they are stored; the differences are scope, language and structure:

| Feature | Classic log pipeline | OpenPipeline |
|---------|----------------------|--------------|
| Data Processing | Processing rules at ingest, before storage | Pipelines at ingest, before storage |
| Signal types | Logs and business events | Logs, spans, metrics, events, business events, and more |
| Rule language | Processing-rule commands with DPL | DQL processors with DPL, plus no-code processors |
| Routing | One ordered list of rules | Dynamic routing to many pipelines, pipeline groups |
| Data Masking | Mask / drop attributes in a rule | DQL processor with DPL (`replacePattern`), `replaceString`, `ipMask` |
| Extraction | Log metrics | Metric, Davis event, business event, SDLC event, Smartscape stages |
| Retention | Bucket per record | Bucket assignment stage, or No storage assignment |

> <sub>**Sources:** [Log processing with classic pipeline (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-classic-log-processing) — *"Log processing occurs as log data arrives in the Dynatrace SaaS environment and before it is written to disk (stored)."*</sub>

<a id="openpipeline-architecture"></a>
## 2. OpenPipeline Architecture
![OpenPipeline Architecture](images/01-openpipeline-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Component | Function |
|------|-----------|----------|
| **Data sources** | OneAgent, Log ingest API, OTLP, other ingest sources | Ingestion entry points; source recorded as `dt.openpipeline.source` |
| **Routing** | Picks the pipeline | Dynamic (DQL matcher) or static route |
| **Stage 1 — Processing** | DQL, Add/Remove/Rename fields, Drop record, GeoIP lookup (Early Access), Inline lookup | Parse, mask, drop, transform; processors run in the order you place them |
| **Stage 2 — Smartscape node** | Smartscape node | Extract nodes |
| **Stage 3 — Smartscape edge** | Smartscape edge | Extract edges |
| **Stage 4 — Permission** *(first match only)* | Set security context | Security context used by permissions |
| **Stage 5 — Product allocation** *(first match only)* | DPS Cost Allocation - Product | Product or application usage |
| **Stage 6 — Cost allocation** *(first match only)* | DPS Cost Allocation - Cost Center | Cost-center usage |
| **Stage 7 — Bucket assignment** *(first match only)* | Bucket assignment, No storage assignment | Picks the bucket (and so the retention), or no storage |
| **Stage 8 — Metric extraction** | Counter, Histogram, Value metric | Metrics from records |
| **Stage 9 — Alerts** (Davis before SaaS 1.351) | Alerts (Davis event before SaaS 1.351) | Davis events |
| **Stage 10 — Data extraction** | Business event, Software development lifecycle event | Business and SDLC events |
| **Storage** | Grail bucket chosen in stage 7 | Records with No storage assignment still reach stages 8–10, then are not stored |

| Key point | What the diagram says |
|-----------|-----------------------|
| Masking | A DQL processor in stage 1; place it before any processor that copies or parses the field |
| Volume | Drop record (stage 1) removes records you never need; No storage assignment (stage 7) skips storage but the record still reaches stages 8–10 |
| Extraction | Stages 8–10 create metrics, Davis events, business events and SDLC events, and can read fields stage 1 parsed |
| Buckets and access | Stage 7 picks one bucket (first match); stage 4 sets the security context |
-->

> **Stage model (verified 09/24/2026):** data flows Ingest → Routing → pipeline → Storage. Inside a pipeline, per *Pipelines in OpenPipeline*, "The sequence of stages is fixed for all pipelines and cannot be modified." Masking, dropping, parsing and transformation are processors in the first stage, **Processing**; **Bucket assignment** comes seventh, and **Metric extraction**, **Alerts** (Davis before SaaS 1.351) and **Data extraction** run after it. The diagram shows all ten stages in that order; stages 4–7 run only the first matching processor.
>
> <sub>**Sources:** [Processing in OpenPipeline (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline/concepts/processing), [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"The sequence of stages is fixed for all pipelines and cannot be modified."*, [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only."*</sub>

<a id="exploring-your-openpipeline-data"></a>
## 3. Exploring Your OpenPipeline Data
Let's start by discovering what data sources and pipelines are active in your environment.

```dql
// Discover data sources feeding OpenPipeline
fetch logs, from: now() - 1h
| summarize {log_count = count()}, by: {dt.openpipeline.source}
| sort log_count desc
```

```dql
// See which pipelines are processing your logs
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {log_count = count()}, by: {dt.openpipeline.pipelines}
| sort log_count desc
```

```dql
// Check storage bucket distribution
fetch logs, from: now() - 1h
| summarize {log_count = count()}, by: {dt.system.bucket}
| sort log_count desc
```

<a id="key-openpipeline-fields"></a>
## 4. Key OpenPipeline Fields
OpenPipeline adds metadata fields to every log record:

### Pipeline Metadata

| Field | Description | Example |
|-------|-------------|----------|
| `dt.openpipeline.source` | How the log was ingested | `oneagent`, `/api/v2/logs/ingest`, `/api/v2/otlp/v1/logs` |
| `dt.openpipeline.pipelines` | Pipeline(s) that processed the log | `["logs:pipeline_Default_Pipeline_2798"]` |
| `dt.system.bucket` | Storage bucket name | `default_logs`, `custom_logs` |

### Core Log Fields

| Field | Description |
|-------|-------------|
| `timestamp` | When the log was generated |
| `content` | The log message body |
| `loglevel` | Log severity as ingested — e.g. ERROR, SEVERE, WARN, INFO, DEBUG, NONE (the `status` row below lists every value and its group) |
| `status` | Severity group derived from `loglevel`: ERROR (SEVERE, ERROR, CRITICAL, ALERT, FATAL, EMERGENCY), WARN, INFO (INFO, TRACE, DEBUG, NOTICE), NONE — use it for error-class counts |
| `log.source` | Source identifier (e.g., "Container Output") |
| `log.iostream` | Stream type (stdout, stderr) |

```dql
// View a sample log record with all key fields
fetch logs, from: now() - 1h
| fields timestamp, content, loglevel, status, log.source, log.iostream,
         dt.openpipeline.source, dt.openpipeline.pipelines, dt.system.bucket
| limit 5
```

```dql
// Analyze log levels in your environment
fetch logs, from: now() - 1h
| summarize {count = count()}, by: {loglevel}
| sort count desc
```

<a id="data-sources-explained"></a>
## 5. Data Sources Explained
### OneAgent (`oneagent`)
Logs collected automatically by Dynatrace OneAgent from:
- Container stdout/stderr
- Process log files
- System logs

### Log Ingest API (`/api/v2/logs/ingest`)
Logs sent directly via the Dynatrace API:
- Custom application logs
- Third-party integrations
- Cloud provider logs (AWS, Azure, GCP)

#### Delivery reliability
The Log Ingest API acknowledges accepted data with **HTTP 204 No Content** (empty body). When a request fails on a *retryable* response code (each endpoint documents which codes are retryable), the **client is responsible for retrying with exponential backoff** — Dynatrace does not retry on the sender's behalf. When you send through an Environment ActiveGate endpoint, the ActiveGate buffers ingested data to an on-disk queue (default **300 MB**, configured by `disk_queue_max_size_mb`; location by `disk_queue_path`) and forwards it to Dynatrace in batches; when that queue fills, the API returns **`503 Usable space limit reached`** as a back-pressure signal — increase `disk_queue_max_size_mb` if this recurs under normal load. Cloud forwarders retry on their own side. Amazon Data Firehose, for example, retries a failing HTTP endpoint destination: *"It keeps retrying until the retry duration expires. After that, Amazon Data Firehose considers it a data delivery failure and backs up the data to your Amazon S3 bucket."*

> <sub>**Sources:** [Handle data delivery failures (AWS docs)](https://docs.aws.amazon.com/firehose/latest/dev/retry.html)</sub>

### OTLP (`/api/v2/otlp/v1/logs`)
OpenTelemetry Protocol logs:
- OpenTelemetry Collector
- Fluent Bit with OTLP output
- Custom OTLP exporters

```dql
// Compare volume by data source
fetch logs, from: now() - 24h
| summarize {
    log_count = count(),
    unique_hosts = countDistinct(dt.entity.host)
  }, by: {dt.openpipeline.source}
| sort log_count desc
```

```dql
// Logs per hour by source (trend analysis)
// Whole hours only: a rolling now() - 24h window gives a partial first hour and a partial current hour
fetch logs, from: bin(now(), 1h) - 24h, to: bin(now(), 1h)
| makeTimeseries {log_count = count(default: 0)}, by: {dt.openpipeline.source}, interval: 1h
```

<a id="pipeline-stages-overview"></a>
## 6. Pipeline Stages Overview

A record first passes **Routing**, which picks the pipeline (a dynamic DQL matcher, or a static route for custom ingest sources). Inside the pipeline it then runs through a **fixed** sequence of ten stages — the order cannot be changed:

| # | Stage | What it does in a log pipeline | Processors | Executed |
|---|-------|--------------------------------|------------|----------|
| 1 | **Processing** | Parse values into fields, transform the schema, filter records, mask sensitive data | DQL, Add fields, Remove fields, Rename fields, Drop record, GeoIP lookup (Early Access), Inline lookup | All matches |
| 2 | Smartscape node | Extract Smartscape nodes from matching records | Smartscape node | All matches |
| 3 | Smartscape edge | Extract Smartscape edges from matching records | Smartscape edge | All matches |
| 4 | Permission | Apply a security context to matching records | Set security context | First match only |
| 5 | Product allocation | Assign product or application usage | DPS Cost Allocation - Product | First match only |
| 6 | Cost allocation | Assign cost-center usage | DPS Cost Allocation - Cost Center | First match only |
| 7 | **Bucket assignment** | Choose the Grail bucket — or not to store the record | Bucket assignment, No storage assignment | First match only |
| 8 | Metric extraction | Extract metrics from matching records | Counter metric, Histogram metric, Value metric | All matches |
| 9 | Alerts (Davis before SaaS 1.351) | Extract a Davis event and re-ingest it into another pipeline | Alerts (Davis event before SaaS 1.351) | All matches |
| 10 | Data extraction | Extract a business event or SDLC event and re-ingest it | Business event, Software development lifecycle event | All matches |

SaaS 1.351 renamed stage 9 and its processor in the UI only (staged rollout from 11/11/2026): tenants not yet upgraded still show the **Davis** stage and the **Davis event** processor.

Masking, dropping and parsing are not separate stages: they are processors in stage 1, and within a stage they run in the order you place them. Storage in the chosen Grail bucket happens after the pipeline, so a record's retention is set by stage 7 — which is also why the extraction stages (8–10) still see records assigned to **No storage assignment**.

> <sub>**Sources:** [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"each processor output becomes the input for the next one"*, [OpenPipeline processing examples (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline/use-cases/processing-examples) — *"The record continues through all pipeline stages, including metric extraction, and is not stored only at the end."*, [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only."*</sub>

<a id="environment-summary"></a>
## 7. Environment Summary
Let's get a complete picture of your OpenPipeline environment:

```dql
// Complete environment summary
fetch logs, from: now() - 1h
| summarize {
    total_logs = count(),
    unique_sources = countDistinct(dt.openpipeline.source),
    unique_buckets = countDistinct(dt.system.bucket),
    unique_hosts = countDistinct(dt.entity.host),
    error_count = countIf(loglevel == "ERROR" OR status == "ERROR"),
    warn_count = countIf(loglevel == "WARN" OR status == "WARN")
  }
```

```dql
// Top log sources by entity
fetch logs, from: now() - 1h
| filter isNotNull(dt.entity.host)
| summarize {log_count = count()}, by: {host.name, log.source}
| sort log_count desc
| limit 15
```

---

<a id="summary"></a>
## 📝 Summary
In this notebook, you learned:

✅ **What OpenPipeline is** - Dynatrace's unified data processing framework  
✅ **Architecture** - Data flow from sources through processing to Grail  
✅ **Key fields** - `dt.openpipeline.source`, `dt.openpipeline.pipelines`, `dt.system.bucket`  
✅ **Data sources** - OneAgent, Log Ingest API, OTLP  
✅ **Pipeline stages** - a fixed sequence: Processing (mask, drop, parse, transform) → … → Bucket assignment → Metric / Alerts / Data extraction  

---

<a id="next-steps"></a>
## ➡️ Next Steps
Continue to **OPLOGS-02: Migration to OpenPipeline** to learn how to migrate from the classic log pipeline to OpenPipeline.

---

<a id="references"></a>
## 📚 References
- [OpenPipeline (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline)
- [Processing in OpenPipeline (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline/concepts/processing)
- [Grail (DT docs)](https://docs.dynatrace.com/docs/platform/grail)
- [Dynatrace Query Language (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language)
- [Automatic log enrichment (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-log-ingestion/lma-log-ingestion-via-api/lma-log-data-transformation) — *"a status attribute is created with a value that is a sum of loglevel values based on the following grouping"*
- [Log ingestion API (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-log-ingestion/lma-log-ingestion-via-api) — client retries with exponential backoff, ActiveGate disk-queue buffering, `503 Usable space limit reached`
- [Log Monitoring API v2 - POST ingest logs (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api/environment-api/log-monitoring-v2/post-ingest-logs) — HTTP 204 success (no body); each response code marked retryable or not

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
