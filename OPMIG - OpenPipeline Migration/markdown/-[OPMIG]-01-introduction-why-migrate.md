# OPMIG-01: OpenPipeline Migration Guide: Part 1

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 1 of 10 | **Created:** December 2025 | **Last Updated:** 12/30/2026

## Introduction & Why Migrate from Classic to OpenPipeline

> **Companion Series**
> - **OPLOGS** — Already migrated? Deep-dive into log processing with **OPLOGS-01: OpenPipeline Fundamentals**
> - **OPIPE** — Need spans, metrics, or event processing? See **OPIPE-01: OpenPipeline as a Multi-Scope Platform**

---

## Table of Contents

1. [What is OpenPipeline?](#what-is-openpipeline)
2. [Classic vs OpenPipeline: Key Differences](#classic-vs-openpipeline-key-differences)
3. [Benefits of Migrating](#benefits-of-migrating)
4. [OpenPipeline Configuration Scopes](#openpipeline-configuration-scopes)
5. [API Migration: Classic → OpenPipeline](#api-migration-classic-openpipeline-v20)
6. [Real-World Migration Scenarios](#real-world-migration-scenarios)
7. [Understanding Your Current State](#understanding-your-current-state)
8. [Migration Readiness Assessment](#migration-readiness-assessment)
9. [Migration Readiness Checklist](#migration-readiness-checklist)
10. [OpenPipeline Limits & Constraints](#openpipeline-limits-constraints)

---

## Learning Objectives

By the end of this notebook, you will:

- ✅ Understand what OpenPipeline is and why it replaces the Classic log pipeline
- ✅ Learn the key architectural differences between Classic and OpenPipeline
- ✅ **Understand API endpoint compatibility and migration requirements**
- ✅ **Know OpenPipeline limits and constraints**
- ✅ Identify the benefits of migrating (cost, security, performance)
- ✅ **Review real-world migration scenarios**
- ✅ Assess your readiness to migrate

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail — OpenPipeline runs in the SaaS environment; Managed is not covered by this series |
| **Classic Log Ingestion** | Existing logs flowing via `/api/v2/logs/ingest` |
| **API Access** | `storage:logs:read`, with `storage:buckets:read`, for the DQL queries; `logs.ingest` token scope for classic ingestion |
| **Knowledge** | Basic Dynatrace familiarity; no OpenPipeline experience required |

> <sub>**Sources:** [Permissions in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup/assign-permissions-in-grail) — *"Besides granting access to buckets, you also need to configure table permissions."*; table row *"logs storage:logs:read fetch"*.</sub>

---

<a id="what-is-openpipeline"></a>
## What is OpenPipeline?
**OpenPipeline** is Dynatrace's unified data handling solution that seamlessly ingests and processes data from different sources, at any scale, and in any format.

> 💡 **Key Insight:** OpenPipeline is NOT just for logs! It's a comprehensive data processing framework that handles **logs, spans, metrics, events, business events, security events, and more**.

### OpenPipeline Architecture Overview

![OpenPipeline Architecture](images/openpipeline-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Stage | Components | Description |
|-------|------------|-------------|
| **Ingest** | OneAgent, Generic API, OTLP, Custom (built-in / ready-made / custom sources) | Data entry points; source recorded in `dt.openpipeline.source` |
| **Pre-processing** *(configurable on custom sources only)* | Source-level DQL transform | Normalize raw data into a common shape before routing |
| **Routing** | Dynamic matchers (DQL) or static assignment (ready-made and custom sources) | Each record takes the first matching route; extraction in at most 5 pipelines (pipeline groups) |
| **Pipeline** | Fixed sequence of stages: **Processing** (DQL, Add/Remove/Rename fields, Drop record, GeoIP lookup (Early Access), Inline lookup) → Smartscape node → Smartscape edge → Permission → Product allocation → Cost allocation → **Bucket assignment** → **Metric extraction** → **Alerts** (Davis before SaaS 1.351) → **Data extraction** | Masking, dropping, parsing and transformation all happen in the first stage (Processing); the extraction stages run after bucket assignment |
| **Storage** | Grail bucket chosen by the Bucket assignment stage (or not stored — No storage assignment), retention per bucket | Persist to a Grail bucket, or skip retention with the No storage assignment processor |
-->

### Core Capabilities

| Capability | Description |
|------------|-------------|
| **Unified Ingestion** | Single solution for logs, spans, metrics, events, and business events |
| **Dynamic Routing** | Route data to specific pipelines based on matching conditions |
| **Real-time Processing** | Transform, enrich, and mask data at ingestion time |
| **Metric Extraction** | Create metrics from any data source for long-term analytics |
| **Event Generation** | Generate custom events and business events from incoming data |
| **Bucket Management** | Control retention and cost with targeted storage routing |
| **Security & Compliance** | Mask sensitive data before storage |

---

<a id="classic-vs-openpipeline-key-differences"></a>
## Classic vs OpenPipeline: Key Differences
Understanding the fundamental differences helps you plan your migration effectively.

### Feature Comparison

| Feature | Classic pipeline | OpenPipeline |
|---------|------------------|--------------|
| **Data Types** | Logs and business events | Logs, spans, metrics, events, business events, and more |
| **Processing Location** | At ingest, before storage | At ingest, before storage |
| **Rule language** | Processing-rule commands (`PARSE`, `FIELDS_ADD`, `FILTER_OUT`, …) with DPL | DQL processors with DPL, plus no-code processors |
| **Routing** | One ordered list of rules, each with a matcher | Dynamic routing to many pipelines, pipeline groups |
| **Extraction** | Log metrics | Metric, Alerts (Davis event before SaaS 1.351), business event, SDLC event and Smartscape stages |
| **Data Masking** | At ingest (mask, drop or rename attributes in a rule) | At ingest (Processing-stage processors) |
| **Bucket Assignment** | — | Bucket assignment stage, or No storage assignment |
| **Ownership** | Shared settings | Owner-based access per custom pipeline |
| **Configuration** | Settings → Log Monitoring → processing rules | Settings → Process and contextualize → OpenPipeline |

Both pipelines process records **before** they are written to Grail. The move to OpenPipeline is not about *when* processing happens; it is about scope (every signal type, not just logs), language (DQL instead of rule commands), structure (routed pipelines with fixed stages instead of one rule list) and what you can extract.

The upgrade guide lists several breaking changes that affect existing queries when a data set moves, including these four (*"Some behaviors differ between the classic pipeline and OpenPipeline and can break downstream consumers"*):

- **Field name casing:** case-insensitive in the classic pipeline, case-sensitive in OpenPipeline. *"Update DQL queries and downstream consumers to use OpenPipeline field casing before rerouting data."*
- **`event.type`:** *"In the classic logs pipeline, event.type was set automatically to LOG on every record. OpenPipeline does not set it and so the value is always null."* Filters on `event.type == "LOG"` stop matching.
- **Data types:** classic supports only strings; OpenPipeline supports string, number and Boolean. *"Review queries that relied on implicit string coercion."*
- **Classic-entity fields:** *"Classic entities, classic metrics, and classic-entity fields aren't applicable to Latest Dynatrace. Review and update DQL queries, dashboards, alerts, and automations based on classic entities, classic metrics, or classic-entity fields."*

> <sub>**Sources:** [Log processing with classic pipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-classic-log-processing) — *"Log processing occurs as log data arrives in the Dynatrace SaaS environment and before it is written to disk (stored)."*; [Customize incoming log data with log processing rules (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-classic-log-processing/lma-log-processing-examples) — rule examples for *Drop a log event*, *Mask attributes* and log metrics; [Upgrade from classic pipeline to OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline) — classic pipeline per configuration scope, *Logs or Business events*. [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only"*.</sub>

### Processing Stage Comparison

![Classic vs OpenPipeline Processing](images/classic-vs-openpipeline.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Model | Flow | Key Difference |
|-------|------|----------------|
| **Classic pipeline** | Ingest → processing rules (PARSE, mask, drop, log metrics) → Store | Logs and business events only; one ordered rule list; rule commands + DPL; matchers in LQL or DQL |
| **OpenPipeline** | Ingest → Route → pipeline (fixed stage sequence: Processing … Bucket assignment → Metric extraction → Alerts (Davis before SaaS 1.351) → Data extraction) → Store | All signal types; routing to many pipelines; DQL processors; extraction and bucket stages — see OPMIG-02 § Understanding Processing Order for the full stage table |
-->

> ⚠️ **Important:** With OpenPipeline, as with the classic pipeline, data processing happens **before** storage — dropping unwanted data and masking sensitive information happen before anything is written to Grail. What OpenPipeline adds is the ability to do it per pipeline, for every signal type, and to send records to buckets with different retention (or to no storage at all).

---

<a id="benefits-of-migrating"></a>
## Benefits of Migrating
### 1. 💰 Cost Optimization

**Drop unwanted data before storage:**
- Filter out debug logs, health checks, and noise
- How much you save depends on how much of your volume is noise — the assessment queries in this notebook measure that for your own data before you commit to a number
- Route high-volume, low-value data to shorter retention buckets

### 2. 🔐 Security & Compliance

**Mask sensitive data at ingestion:**
- PII (Personal Identifiable Information) never touches storage
- Credit card numbers, SSNs, emails masked before persistence
- Supports the data-protection controls in a GDPR, HIPAA or PCI-DSS program; masking alone does not make a deployment compliant, so confirm the scope with your compliance team

### 3. 📊 Enhanced Analytics

**Extract metrics with dimensions:**
- Create custom metrics from any log pattern
- Build long-term trend dashboards
- Enable business KPI tracking from technical data

### 4. ⚡ Improved Query Performance

**Parse once, query fast:**
- Structured fields extracted at ingestion
- No runtime parsing overhead
- Faster dashboards and alerts

### 5. 🎯 Unified Data Processing

**Single solution for all data types:**
- Consistent processing for logs, spans, metrics, events
- Centralized configuration management
- Simplified operations and governance

### 6. 🔄 Real-time Enrichment

**Add context at ingestion:**
- Add environment tags (prod, staging, dev)
- Enrich with business context
- Standardize field names across sources

---

<a id="openpipeline-configuration-scopes"></a>
## OpenPipeline Configuration Scopes
OpenPipeline supports multiple **configuration scopes** - each handling a different data type:

| Configuration Scope | Data Type | Use Case |
|---------------------|-----------|----------|
| **Logs** | Log records | Application logs, system logs, audit logs |
| **Spans** | Distributed traces | Span processing, trace enrichment |
| **Metrics** | Time-series data | Metric ingestion and transformation |
| **Events** | Platform events | Generic events, detected events, SDLC events |
| **Business Events** | Business analytics | User journeys, transactions, conversions |
| **Security Events** | Security data | Vulnerability findings, compliance events |
| **System Events** (limited support) | Platform events | App lifecycle notifications, workflow execution events and extension (ECC) self-monitoring events only |
| **User Events** | Real user monitoring | User events |
| **User Sessions** | Real user monitoring | User sessions |

> <sub>**Sources:** [OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline) — Availability table lists *System events* as *Limited support*, and lists *User events* and *User sessions*; *"System events supported by OpenPipeline are limited to: App Lifecycle Notifications"*, followed by Workflow Execution events and ECC self-monitoring events.</sub>

### Ingest Sources per Scope

Each scope supports different ingest sources:

**Logs:**
- OneAgent log ingestion
- Generic log API (`/api/v2/logs/ingest`)
- OTLP logs
- Fluent integrations

**Spans:**
- OneAgent distributed tracing
- OTLP spans
- OpenTelemetry collectors

**Metrics:**
- OneAgent metrics
- OTLP metrics
- Metric ingestion API

> 💡 **Tip:** Access OpenPipeline configuration at: **Settings → Process and contextualize → OpenPipeline**

---

<a id="api-migration-classic-openpipeline-v20"></a>
## API Migration: Classic → OpenPipeline
### API Endpoint Compatibility

Good news: **The API endpoint remains the same!**

| Endpoint | Classic | OpenPipeline | Notes |
|----------|---------|--------------|-------|
| **Logs** | `/api/v2/logs/ingest` | `/api/v2/logs/ingest` | ✅ No change required |
| **OTLP Logs** | `/api/v2/otlp/v1/logs` | `/api/v2/otlp/v1/logs` | ✅ No change required |
| **Spans** | `/api/v2/otlp/v1/traces` | `/api/v2/otlp/v1/traces` | ✅ No change required |

> 💡 **Migration Tip:** You don't need to update your API calls! OpenPipeline automatically receives data sent to `/api/v2/logs/ingest`. The difference is in **how** the data is processed after ingestion.

### Ingestion Methods Comparison

| Method | Classic | OpenPipeline | `dt.openpipeline.source` Value |
|--------|---------|--------------|-------------------------------|
| **OneAgent** | ✅ Supported | ✅ Supported | `oneagent` |
| **Generic Log API** | ✅ Supported | ✅ Supported | `/api/v2/logs/ingest` |
| **OTLP Protocol** | ⚠️ Limited: attribute keys are lowercased and values stringified | ✅ Full support | `/api/v2/otlp/v1/logs` |
| **Fluent Bit** | ✅ Via API | ✅ Via API | the API path it sends to (usually `/api/v2/logs/ingest`) |
| **Fluentd** | ✅ Via API | ✅ Via API | the API path it sends to (usually `/api/v2/logs/ingest`) |
| **Logstash** | ✅ Via API | ✅ Via API | the API path it sends to (usually `/api/v2/logs/ingest`) |
| **Vector** | ✅ Via API | ✅ Via API | the API path it sends to (usually `/api/v2/logs/ingest`) |

For a built-in API source, `dt.openpipeline.source` holds the endpoint **path**, not a short name — a validation tenant showed `oneagent`, `/api/v2/otlp/v1/logs` and `/api/v2/logs/ingest` over 24 hours (09/28/2026). Run the *Analyze log volume by OpenPipeline source* query below to see your own values before writing a routing condition on this field.

> <sub>**Sources:** [Ingest source types (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/ingest-sources) — ingest sources *"are defined by a name and a path (dt.openpipeline.source)"*; [Ingest OTLP logs (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/ingest-logs) — for OTLP logs routed to the classic pipeline, *"All attribute keys are lowercased and all attribute values are stringified."*, where custom OpenPipeline processing supports *"All JSON data types (string, number, boolean, null)"*.</sub>

### Required Token Permissions

| Scope | Classic | OpenPipeline | Notes |
|-------|---------|--------------|-------|
| `logs.ingest` | ✅ Required | ✅ One of these | Classic access token with `logs.ingest`, or a platform token with `openpipeline:logs:ingest` |
| `metrics.ingest` / `events.ingest` | N/A | Not needed for extraction | Metric and event extraction run as pipeline stages on records already ingested — add these scopes only if a client sends metrics or events to those APIs directly |
| `settings:objects:read` / `settings:objects:write` | N/A | ✅ Required to configure | Permissions for creating and editing custom pipelines and routes (not a token scope for the log shipper) |

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — Metric extraction: *"Extract metrics from the records that match the query."*; [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — custom pipelines: *"Permissions settings:read, settings:write"*; [Upgrade from classic pipeline to OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline) — *"ALLOW settings:objects:write WHERE settings:schemaId IN"*; [IAM policy reference (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements) — `settings:objects:write`: *"Enables writing of settings objects belonging to the"* schema. **Derived:** extraction acts on records already ingested, so it adds no client-side ingest scope; the Pipelines page's `settings:read` / `settings:write` are written in policies as `settings:objects:read` / `settings:objects:write`. See also: [Ingest source types (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/ingest-sources). Token options: [Ingest sources in OpenPipeline — reference (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/available-ingest-sources) — *"with the `openpipeline:logs:ingest` scope, or a"* Classic access token with `logs.ingest`.</sub>

### Migration Strategy for API Clients

| Scenario | Action Required | Notes |
|----------|-----------------|-------|
| **Using OneAgent** | ✅ No code changes | OpenPipeline handles automatically |
| **Using `/api/v2/logs/ingest`** | ✅ No code changes | Same endpoint works |
| **Using custom log shippers** | ⚠️ Optional | Add `log.source` field for routing |
| **Want to leverage new features** | ⚠️ Configure pipelines | Create OpenPipeline config in UI |

---

<a id="real-world-migration-scenarios"></a>
## Real-World Migration Scenarios

> These are **illustrative** scenarios, not customer case studies. Measure your own volume mix with the assessment queries below before you plan to a number.
>
> **Dropping logs lowers Retain consumption, not Ingest & Process.** On DPS, dropped logs still count for Ingest & Process, so a 70% drop is not a 70% lower bill.
>
> <sub>**Sources:** [Log Analytics DPS consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"Ingest & Process is billed on the raw volume sent to Dynatrace, before enrichment and transformation, so logs you filter out or drop during processing still count."*, *"Dropped logs are not stored, so they don't generate Retain or Retain with Included Queries consumption."*</sub>

### Scenario 1: E-Commerce Platform

**Challenge:**
- 50M logs/day (70% debug logs)
- Payment logs contain credit card numbers
- Need to track order metrics from logs

**OpenPipeline Solution:**
1. **Drop debug logs** → Reduce volume by 70%
2. **Mask credit cards** → card numbers never stored (supports PCI-DSS controls)
3. **Extract payment metrics** → `order.amount`, `order.count`
4. **Route to tiered buckets** → High-value logs = 90 days, others = 7 days

**Result:** 70% fewer log records stored, card numbers masked before storage, new business metrics

### Scenario 2: Healthcare SaaS

**Challenge:**
- HIPAA compliance required
- Logs contain patient IDs, MRNs, SSNs
- Need audit trail for 7 years

**OpenPipeline Solution:**
1. **Mask all PHI fields** → Patient IDs, SSNs, MRNs
2. **Route audit logs** → Dedicated bucket with 2555-day retention
3. **Extract security events** → Failed auth attempts, data access
4. **Drop health checks** → Reduce noise

**Result:** PHI masked before storage, 7-year audit retention, less stored noise

### Scenario 3: FinTech Startup (ELK Migration)

**Challenge:**
- Migrating from ELK stack to Dynatrace
- Custom log formats (not JSON)
- Need APM + logs correlation

**OpenPipeline Solution:**
1. **Parse custom log formats** → DPL patterns for structured extraction
2. **Extract request IDs** → Correlate with traces
3. **Create SLI metrics** → Error rate, latency percentiles
4. **Unified observability** → Logs + APM in one platform

**Result:** ELK replacement, APM correlation, unified observability

### Scenario 4: Global Retailer (Multi-Region)

**Challenge:**
- Multi-region deployment (US, EU, APAC)
- GDPR compliance for EU customers
- 100+ microservices

**OpenPipeline Solution:**
1. **Environment-based routing** → prod/staging/dev to different buckets
2. **Mask PII for EU** → Email, IP addresses for EU region logs
3. **Service-level pipelines** → Dedicated processing per critical service
4. **Metric extraction** → Service-level SLIs

**Result:** EU personal data masked before storage, per-service observability, retention matched to each environment

---

---

<a id="understanding-your-current-state"></a>
## Understanding Your Current State
Before migrating, you need to understand your current log ingestion landscape. The following queries help you assess what you're working with.

> **Scan limit on 7-day `fetch logs` queries.** `fetch` stops reading at a scan limit on uncompressed data: *"The optional scanLimitGBytes parameter controls the amount of uncompressed data to be read by the fetch stage."* and *"The default value is 500GB unless specified otherwise."* ([Data source commands (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/data-source-commands)). Scanned bytes are not ingested bytes: on the validation tenant (12/08/2026) one 7-day `fetch logs` cell scanned about 377 GB, and the same query over 24 hours about 54 GB. To check your tenant, run a cell over `from: now() - 24h` and read its scanned bytes. Above roughly 70 GB (500 GB ÷ 7), the 7-day cells below undercount. There, run each cell over `from: now() - 24h` and drop any `/ 7` divisor (the 24-hour count is already the daily figure). For total volume, read the OpenPipeline routing metric (`dt.sfm.openpipeline.routing.records`), which scans no raw logs but has no `log.source`, host or log-level dimension.

```dql
// Identify your current log sources and volume
// This shows which sources are sending the most logs
fetch logs, from: now() - 7d
| summarize {log_count = count()}, by: {log.source}
| sort log_count desc
| limit 25
```

```dql
// Check which logs are already processed by OpenPipeline vs Classic
// This helps identify migration progress
fetch logs, from: now() - 24h
| fieldsAdd pipeline_type = if(in(dt.openpipeline.pipelines, "logs:default"), "Classic pipeline", else: "OpenPipeline")
| summarize {log_count = count()}, by: {pipeline_type}
| sort log_count desc
```

```dql
// Analyze log volume by OpenPipeline source
// Identify the ingestion methods being used
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {dt.openpipeline.source}
| sort log_count desc
```

```dql
// Check current bucket distribution
// Understand where your logs are being stored
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {dt.system.bucket}
| sort log_count desc
```

```dql
// Identify which pipelines are processing your logs
// Shows every pipeline id, including the classic `logs:default`
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter isNotNull(dt.openpipeline.pipelines)
| summarize {log_count = count()}, by: {dt.openpipeline.pipelines}
| sort log_count desc
```

---

<a id="migration-readiness-assessment"></a>
## Migration Readiness Assessment
Use these queries to assess your migration readiness and identify areas that need attention.

```dql
// Check parsing coverage - how many logs have a detected log level?
// loglevel and status are never null: a record with no detected level reads NONE.
// Low coverage indicates need for parsing pipelines. Custom fields need their own check (OPMIG-06)
fetch logs, from: now() - 24h
| fieldsAdd has_structured_data = loglevel != "NONE"
| summarize {
    total = count(),
    structured = countIf(has_structured_data),
    unstructured = countIf(NOT has_structured_data)
  }
| fieldsAdd coverage_pct = round((toDouble(structured) / toDouble(total)) * 100, decimals: 1)
```

```dql
// Identify logs that could be dropped to store less
// Dropped logs still count for Ingest & Process on DPS; they generate no Retain consumption
// Debug logs and health checks are common candidates
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    debug_logs = countIf(loglevel == "DEBUG"),
    info_logs = countIf(loglevel == "INFO"),
    health_checks = countIf(contains(toString(content), "health") OR contains(toString(content), "heartbeat")),
    metrics_endpoints = countIf(contains(toString(content), "/metrics") OR contains(toString(content), "/prometheus")),
    // one countIf, so a record matching two conditions is counted once
    droppable = countIf(loglevel == "DEBUG" OR contains(toString(content), "health") OR contains(toString(content), "heartbeat") OR contains(toString(content), "/metrics") OR contains(toString(content), "/prometheus"))
  }
| fieldsAdd droppable_pct = round((toDouble(droppable) / toDouble(total)) * 100, decimals: 1)
```

```dql
// Find logs with potential PII that needs masking
// Look for common patterns that might contain sensitive data
fetch logs, from: now() - 1h
| filter contains(toString(content), "email") 
    OR contains(toString(content), "password") 
    OR contains(toString(content), "ssn")
    OR contains(toString(content), "credit")
    OR contains(toString(content), "@")
| summarize {potentially_sensitive = count()}, by: {log.source}
| sort potentially_sensitive desc
| limit 20
```

```dql
// Analyze log level distribution
// Helps identify noise reduction opportunities
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {loglevel}
| sort log_count desc
```

```dql
// Check log volume trends over time
// Understand your ingestion patterns
fetch logs, from: now() - 7d
| makeTimeseries {log_count = count(default: 0)}, interval: 1h
```

---

<a id="migration-readiness-checklist"></a>
## Migration Readiness Checklist
Based on your assessment queries, complete this checklist:

### Discovery Phase
- [ ] Identified all log sources (`log.source` values)
- [ ] Documented current log volume by source
- [ ] Identified which logs are already on OpenPipeline
- [ ] Analyzed current bucket usage

### Planning Phase
- [ ] Identified logs that can be dropped (debug, health checks)
- [ ] Identified logs requiring parsing (unstructured content)
- [ ] Identified logs with sensitive data requiring masking
- [ ] Planned bucket strategy (retention periods, cost tiers)

### Configuration Phase
- [ ] Created custom pipelines for each use case
- [ ] Configured dynamic routing rules
- [ ] Set up parsing processors (DQL/DPL)
- [ ] Configured masking for sensitive data
- [ ] Set up metric extraction where needed
- [ ] Configured bucket routing

### Validation Phase
- [ ] Tested pipelines with sample data
- [ ] Verified parsing produces expected fields
- [ ] Confirmed masking works correctly
- [ ] Validated metrics are being extracted
- [ ] Checked data appears in correct buckets

---

<a id="openpipeline-limits-constraints"></a>
## OpenPipeline Limits & Constraints
Before migrating, understand these key limits:

### Data Size Limits

| Limit | Value | What Happens if Exceeded |
|-------|-------|-------------------------|
| **Max record size (after processing)** | 16 MB | Record is **dropped** |
| **Working memory per record** | Limited — no figure published † | Record dropped once processing memory is exhausted |
| **Log attribute size** | 32 KB (4,096 characters per attribute in an event template) | Attribute is **truncated** |
| **Attribute key length (logs)** | 100 bytes | Not stated on the LMA limits page |
| **Attribute value length (logs)** | 32 kB | Not stated on the LMA limits page |

### Processing Limits

| Limit | Value | Impact |
|-------|-------|--------|
| **Max extractions per record** | 5 pipelines | Beyond 5, data extraction stops; the record is still processed and stored |
| **Max processors per pipeline** | 1,000 processors (100 in a base pipeline) | Cannot add more processors |
| **Max DQL processor script length** | 8,192 characters | Split into multiple processors |
| **Max parse operations per processor** | 100 patterns † | Create multiple parse processors |
| **Processing timeout** | 30 seconds † | Record dropped if processing exceeds |

### Timestamp Constraints

| Data Type | Earliest accepted timestamp | Timestamp more than 10 min in the future |
|-----------|----------------|----------------------|
| **Logs** | Ingest time minus the log age limit — **older records are dropped** before processing. The limit is 72 hours for environments created on or after the **SaaS 1.348** release (2026-10-15), and 24 hours for older environments unless Dynatrace Support raises it to 72 on request | **Adjusted** — to ingest time + 10 min per the OpenPipeline limits page; the log limits page says such entries *"have their timestamps set to the moment of ingestion"*. Don't rely on either exact value. |
| **Spans** | 60 minutes past (end time) † | Not adjusted (the adjustment doesn't apply to spans) |
| **Events, business events, system events** | Ingest time minus 24 hours — older records are dropped | **Adjusted** to ingest time + 10 min |
| **Davis events, security events** | Ingest time minus 1 hour — older records are dropped | **Adjusted** to ingest time + 10 min |

> ⚠️ **Important:** Always send data with recent timestamps. Historical data imports require special considerations.
>
> SaaS 1.352 adds log archive import as a preview: it imports NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps. Verify the preview is available on your tenant before relying on it; until then, plan historical imports around the limits above.

### Routing & Pipeline Limits

| Limit | Value | Notes |
|-------|-------|-------|
| **Max pipelines (all types)** | 100 | Per configuration scope; includes custom (standalone and member), built-in and base pipelines |
| **Max dynamic routes** | 100 routes | Per configuration scope (per `/reference/limits`) |
| **Processor matching condition length** | 4,096 characters | Settings API configurations; 1,500 for legacy configurations |

† Not stated on the *OpenPipeline limits* page (read 09/28/2026) — treat as community-reported and verify in your tenant before planning to it.

### Field Restrictions

**Read-Only Fields** (Cannot be modified in pipelines):
- `dt.ingest.*` - Ingestion metadata
- `dt.openpipeline.*` - Pipeline processing metadata
- `dt.retain.*` - Retention information
- `dt.system.*` - System metadata (including bucket)

**Entity Fields** (Added **after** Processing stage — examples from the documented list):
- `dt.entity.service`
- `dt.entity.kubernetes_cluster`, `dt.entity.kubernetes_node`, `dt.entity.kubernetes_service`
- `dt.entity.cloud_application`, `dt.entity.cloud_application_instance`
- `dt.source_entity`

OPMIG-02 carries the full list. `dt.entity.host` and `dt.entity.process_group` are **not** on it.

**Metric scope is stricter.** In the metric configuration scope the limits page lists `dt.entity.*` — every entity field, host included — under *"Fields excluded from dynamic route matching conditions and in the Processing stage"*. The list above applies in every configuration scope; in the metric scope, additionally keep all `dt.entity.*` out of routing conditions and Processing-stage processors.

> 💡 **Design Tip:** The listed entity fields are NOT available during routing or processing. They're added automatically by Dynatrace after the Processing stage, so they can be used in the later stages — such as Bucket assignment and the extraction stages — but not in routing conditions or Processing-stage processors.

> <sub>**Sources:**</sub>
> - <sub>[OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *"Events, Business Events, System events The ingest time minus 24 hours"*; *"Metrics, extracted metrics, Davis events and Security events The ingest time minus 1 hour"*; pipelines: *"For all pipeline types, including custom pipelines used as standalone or as member pipelines, built-in pipelines, and base pipelines."*; *"The following fields are added after the Processing stage when Dynatrace runs its entity detection."*; *Metric configuration scope*: *"Fields excluded from dynamic route matching conditions and in the Processing stage"* — `dt.entity.*`; *"If the timestamp is more than 10 minutes in the future, it's adjusted to the ingest server time plus 10 minutes."*; *"The maximum size of a record after processing is 16 MB."*; *"You can extract data on a single record in a maximum of five different pipelines"*</sub>
> - <sub>[What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"The log ingestion pipeline now accepts log records with timestamps up to 72 hours in the past, extended from the previous 24-hour limit."*</sub>
> - <sub>[Log Management and Analytics default limits (DT docs)](https://docs.dynatrace.com/docs/shortlink/lma-limits) — *"For environments created on or after the release of Dynatrace version 1.348, the default log age limit is 72 hours."* *"For environments created before that release (Dynatrace version 1.347 and earlier), the default log age limit is 24 hours. The limit can be increased to 72 hours on request."*; *"Attribute key 100 bytes The key of an attribute value"*; *"Attribute value length 32 kB The maximum length of an attribute value"* (read 11/21/2026) *"There is no ingestion limitation on log entries with future timestamps, but entries with timestamps further than 10 minutes into the future have their timestamps set to the moment of ingestion."*</sub>
> - <sub>[SaaS 1.352 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Import NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps."* *"Log archive import is available as a preview."*</sub>

---

---

## Next Steps

Now that you understand OpenPipeline and have assessed your current state, continue with the migration series:

| Notebook | Focus Area |
|----------|------------|
| **OPMIG-02** | OpenPipeline Architecture & Key Concepts |
| **OPMIG-03** | Migration Assessment & Planning |
| **OPMIG-04** | Pipeline Configuration Fundamentals |
| **OPMIG-05** | Routing & Bucket Management |
| **OPMIG-06** | Processing, Parsing & Transformation |
| **OPMIG-07** | Metric & Event Extraction |
| **OPMIG-08** | Security, Masking & Compliance |
| **OPMIG-09** | Troubleshooting & Validation |

---

## References

- [OpenPipeline overview](https://docs.dynatrace.com/latest/ingest/openpipeline)
- [OpenPipeline Limits](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits)
- [Processing Examples](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples)
- [Log Processing Tutorial](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/tutorial-log-processing-pipeline)
- [Ingest sources in OpenPipeline](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/available-ingest-sources)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
