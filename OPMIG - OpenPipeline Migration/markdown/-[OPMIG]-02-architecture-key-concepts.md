# OPMIG-02: OpenPipeline Migration Guide: Part 2

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 2 of 10 | **Created:** December 2025 | **Last Updated:** 12/30/2026

## Architecture & Key Concepts
---

## Table of Contents

1. [Data Flow Architecture](#data-flow-architecture)
2. [Processing Stages in Detail](#processing-stages-in-detail)
3. [Pipeline Types](#pipeline-types)
4. [Processor Types](#processor-types)
5. [Dynatrace Pattern Language (DPL)](#dynatrace-pattern-language-dpl)
6. [OpenPipeline Limits Reference](#complete-openpipeline-limits-reference)
7. [Entity Field Availability Timeline](#entity-field-availability-timeline)
8. [Key Fields & Metadata](#key-fields-metadata)
9. [Exploring Your Pipeline Configuration](#exploring-your-pipeline-configuration)
10. [Understanding Processing Order](#understanding-processing-order)
11. [Summary: Key Architecture Concepts](#summary-key-architecture-concepts)

---

## Learning Objectives

By the end of this notebook, you will:

- ✅ Understand the complete OpenPipeline data flow architecture
- ✅ Learn detailed processing stage execution order
- ✅ Master DPL (Dynatrace Pattern Language) fundamentals
- ✅ **Know the OpenPipeline limits that matter most for migration**
- ✅ Understand processor types and capabilities
- ✅ **Learn entity field availability timeline**
- ✅ Explore your pipeline configuration with DQL

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail — OpenPipeline runs in the SaaS environment; Managed is not covered by this series |
| **API Access** | `storage:logs:read` and `storage:spans:read`, with `storage:buckets:read`, for DQL validation |
| **Knowledge** | OPMIG-01 or familiarity with Classic log ingestion concepts |

> <sub>**Sources:** [Permissions in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup/assign-permissions-in-grail) — *"Besides granting access to buckets, you also need to configure table permissions."*; table rows *"logs storage:logs:read fetch"* and *"spans storage:spans:read fetch"*.</sub>

---

<a id="data-flow-architecture"></a>
## Data Flow Architecture
Understanding how data flows through OpenPipeline is essential for designing effective pipelines.

### Complete Data Flow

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

> **Stage model (verified 09/24/2026):** data flows Ingest → Routing → pipeline → Storage, with optional pre-processing on custom sources. Inside a pipeline, per *Pipelines in OpenPipeline*, *"The sequence of stages is fixed for all pipelines and cannot be modified."* Masking, dropping, parsing and transformation are processors in the first stage, **Processing**; **Bucket assignment** comes seventh, and **Metric extraction**, **Alerts** (Davis before SaaS 1.351) and **Data extraction** run after it. The diagram's Processing box stands for that whole stage sequence.
>
> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — stage table, in execution order; [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The change affects names in the UI only."*; [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"The sequence of stages is fixed for all pipelines and cannot be modified."*</sub>

### Key Principles

1. **Pre-storage Processing**: All transformations happen BEFORE data is written to Grail.
2. **Order Matters**: Processors execute in the order defined within each pipeline.
3. **One route, possibly several pipelines**: Each record takes the first matching route. Routed to a pipeline group's member pipeline, it is also processed by the group's base pipelines; data is extracted from one record in at most 5 pipelines.
4. **Entity Detection**: A documented set of entity fields — `dt.entity.service`, the Kubernetes and cloud-application entities, `dt.source_entity` and others — is added AFTER the Processing stage (full list under [Field & Matching Restrictions](#complete-openpipeline-limits-reference)).
5. **Immutable Storage**: Once stored, data cannot be modified (mask early!).

---

<a id="processing-stages-in-detail"></a>
## Processing Stages in Detail

### Stage 1: Ingest

Records enter via an ingest source. The source is recorded as `dt.openpipeline.source`.

| Source Type | Owner | Pre-processing | Routing |
|-------------|-------|----------------|---------|
| **Built-in** | OpenPipeline (view-only) | Not configurable (Dynatrace applies built-in pre-processing on some sources) | Dynamic only |
| **Ready-made** | Extensions | Not configurable (Dynatrace applies built-in pre-processing on some sources) | Dynamic or static |
| **Custom** | User-defined | Yes (optional) | Dynamic or static |

### Stage 2: Pre-processing *(optional, custom sources only)*

A DQL transform applied to records from a custom source *before* routing. Use this to normalize raw data from third-party shippers into a common shape that all downstream pipelines can consume. Custom ingest sources exist only in event configuration scopes, so this stage is not available for logs: normalize log data in the pipeline's Processing stage (Stage 4).

### Stage 3: Routing

The routing stage determines which pipeline(s) process each incoming record.

| Aspect | Description |
|--------|-------------|
| **Purpose** | Match incoming data to appropriate pipelines |
| **Timing** | Before any pipeline processing |
| **Configuration** | Dynamic routing rules with matching conditions, or static assignment for ready-made and custom sources |
| **Order** | First matching route wins — a record takes one route |
| **Fallback** | Unmatched data takes the default route (classic pipeline for logs and business events) |

**Matching Condition Examples:**
```text
k8s.namespace.name == "production"
log.source == "nginx"
matchesPhrase(content, "payment")
dt.openpipeline.source == "oneagent"
```

Matchers accept a subset of DQL — use `matchesPhrase` (whole tokens or phrases) or `matchesValue` with `*` wildcards (any substring, e.g. `matchesValue(content, "*/health*")`); `contains()` and `in()` are not enabled in matchers and the configuration will not save. Validate a matcher before saving it. (`contains()` remains valid *inside* a DQL processor definition — only matcher positions reject it.)

> <sub>**Sources:** [DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline) — *"With Dynatrace powered by Grail, you can use Dynatrace Query Language (DQL) functions and logical operators in matchers."* The page documents `matchesPhrase`, `matchesValue`, `isNull`/`isNotNull` and `duration`; `contains()` rejected by the OpenPipeline matcher validator with *The function `contains()` isn't enabled.* (09/28/2026). [Ingest source types (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/ingest-sources) — ingest-source types table, *"Routing option Dynamic Dynamic, static Dynamic, static"* (built-in, ready-made, custom), *"Pre-processing Not configurable Not configurable Configurable"* and *"Typically, a ready-made ingest source routes records to the generated pipeline via static routing, however dynamic routing is supported as well."* (re-read 11/30/2026), and *"Custom ingest sources are available only within event configuration scopes, excluding Davis problems and Davis events."* (re-read 12/08/2026). [Data flow in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow) — *"Applied by Dynatrace, on selected ingest sources. Available as read-only as follows:"*. **Derived:** Stage 2 does not apply to logs, which are not an event scope. See also: [Ingest source types (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/ingest-sources).</sub>

### Stage 4: Pipeline — the Processing stage first

A pipeline is a fixed sequence of stages (full table in [Understanding Processing Order](#understanding-processing-order)). The first stage, **Processing**, holds the processors that edit the record:

| Purpose | Processing-stage processors |
|---------|-----------|
| **Masking** | DQL with `replacePattern` (or Remove fields) |
| **Filtering** | Drop record |
| **Field & record manipulation** | DQL (incl. `parse`), Add fields, Remove fields, Rename fields, Technology bundle |
| **Enrichment** | Inline lookup, GeoIP lookup (Early Access) |

Metric extraction, Smartscape node/edge, event extraction, cost allocation, `dt.security_context` and bucket assignment are **not** part of the Processing stage — each is its own later stage in the fixed sequence.

> Recommended order *within* the Processing stage: mask → drop → parse → enrich. Everything else runs in a later, fixed stage.

### Stage 5: Storage

The storage stage routes data to Grail buckets. Use the **No storage assignment** processor to skip retention entirely (useful when a record is only needed to extract a metric or event).

| Aspect | Description |
|--------|-------------|
| **Bucket Routing** | Direct data to specific buckets |
| **Retention** | Different retention periods per bucket |
| **Cost Control** | Route high-volume data to shorter retention or to no-storage |

---

<a id="pipeline-types"></a>
## Pipeline Types

*Pipelines in OpenPipeline* defines three pipeline types, by who owns them:

| Type | Owner | Access | What it is |
|------|-------|--------|------------|
| **Custom** | User or user group | Owner-based; editable | The pipelines you build. All migrated processing lives here. |
| **Ready-made** | Extension | View-only | Created when an extension is installed, often with its own ingest source and route. To add processing, use a **pipeline group** with the ready-made pipeline as a member or base pipeline. |
| **Built-in** | OpenPipeline | View-only | Provided out of the box and *"generally cannot be modified within OpenPipeline."* |

### The default pipeline

The **default pipeline** is a built-in pipeline. It *"processes unassigned incoming data for storage"* — every record no route matches — and sends it to the configuration scope's default bucket so it is *"not unintentionally dropped."* It is view-only: you cannot add processors to it. Processing you need on unmatched data belongs in a custom pipeline behind an explicit route.

**Logs and business events are the exception.** The default pipeline, in the docs' words, is *"not available for log and business event configuration scopes where the Classic pipeline is available."* There, records that fall through to the default route are processed by the **classic pipeline** and carry the pipeline id `logs:default` (or `bizevents:default`) in `dt.openpipeline.pipelines`. The query [in the exploration section](#exploring-your-pipeline-configuration) counts them; OPMIG-09 uses the same id to measure how much traffic has not been migrated yet. For new accounts created from September 2026 the Classic pipeline is not available, and processing with the Classic pipeline will be deactivated in a future release (no date published).

Technology parsing for common formats is not a pipeline type. It is the **Technology bundle** processor, which you add to a custom pipeline (see [Processor Types](#processor-types)).

> 💡 **Best Practice:** Create focused pipelines for specific use cases rather than one large pipeline with complex conditionals.

> <sub>**Sources:** [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — pipeline-type table; *"The default pipeline is a built-in pipeline that processes unassigned incoming data for storage."*, *"not available for log and business event configuration scopes where the Classic pipeline is available."*, *"For new accounts created from September 2026, classic pipeline is not available."*, *"Processing with the classic pipeline will be deactivated in a future release."*; [Upgrade from classic pipeline to OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline) — *"Data that doesn't match is processed by the default route and continues to be processed by the classic pipeline until you turn off the rules."*</sub>

---

<a id="processor-types"></a>
## Processor Types
### DQL Processor

The DQL processor uses DQL commands to transform data. Commonly used commands (the DQL commands page lists the full set, which also includes `fields`, `fieldsKeep`, `fieldsFlatten` and `jsonExtract`):

| Command | Purpose | Example |
|---------|---------|----------|
| `fieldsAdd` | Add new fields | `fieldsAdd environment = "prod"` |
| `fieldsRemove` | Remove fields | `fieldsRemove sensitive_field` |
| `fieldsRename` | Rename fields | `fieldsRename new_name = old_name` |
| `parse` | Extract with DPL patterns | `parse content, "LD:prefix INT:count"` |

**fieldsAdd Examples:**
```dql
// Static value
| fieldsAdd environment = "production"

// Conditional value
// SEVERE, CRITICAL, ALERT, FATAL and EMERGENCY are error levels too; loglevel == "ERROR" alone misses them
| fieldsAdd severity = if(in(loglevel, {"ERROR", "SEVERE", "CRITICAL", "ALERT", "FATAL", "EMERGENCY"}), "critical", else: "normal")

// Computed value
| fieldsAdd message_length = stringLength(content)

// From existing field
| fieldsAdd short_host = substring(host.name, from: 0, to: 10)
```

### Drop Processor

Removes records matching specified conditions:

```text
Matching Condition: loglevel == "DEBUG"
Result: All DEBUG logs are dropped before storage
```

### Technology Bundle Processor

The **Technology bundle** processor *"matches records for the selected technology and processes them according to predefined context-sensitive processing statements."* Pick the technology (for example a web server, a runtime or a syslog source) and the bundle parses its records for you. The fields each bundle produces are defined by the bundle, not by you — open the processor's preview on a sample record to see exactly which fields it adds before you write anything downstream that depends on them.

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — processor table, *Technology bundle*. [DQL commands in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/openpipeline-dql-commands) — *"This page provides a list of OpenPipeline DQL commands grouped by category."*</sub>

---

<a id="dynatrace-pattern-language-dpl"></a>
## Dynatrace Pattern Language (DPL)
DPL is a powerful pattern matching language used in the `parse` command.

### Core Matchers

| Matcher | Description | Example Match |
|---------|-------------|---------------|
| `INT` | Integer number | `42`, `-17` |
| `LONG` | Long integer | `1234567890123` |
| `DOUBLE` | Decimal number | `3.14`, `-0.5` |
| `IPADDR` | IPv4 or IPv6 address | `192.168.1.1`, `::1` |
| `IPV4ADDR` | IPv4 address only | `10.0.0.1` |
| `IPV6ADDR` | IPv6 address only | `2001:db8::1` |
| `TIMESTAMP('<format>')` | Timestamp in the format you give (bare `TIMESTAMP` returned null on this example) | `TIMESTAMP('yyyy-MM-ddTHH:mm:ssZ'):t` on `2024-01-15T10:30:00Z` |
| `ISO8601` | ISO 8601 timestamp | `2024-01-15T10:30:00Z` |
| `LD` | Line data (to delimiter) | Any text until delimiter |
| `DATA` | Multi-line data (shortest match) | Any characters, line breaks included, up to the next matcher |
| `SPACE` | Whitespace | Spaces, tabs and line breaks |
| `NSPACE` | Non-whitespace | Any non-space chars |
| `WORD` | Word characters | `hello`, `user123` |
| `JSON` | JSON structure | `{"key": "value"}` |
| `EOL` | End of line | Line terminator |

### Pattern Syntax

| Element | Syntax | Description |
|---------|--------|-------------|
| Export to field | `MATCHER:fieldname` | Extract and name the field |
| Match only | `MATCHER` | Match but don't extract |
| Optional | `MATCHER?` | Matcher is optional |
| Literal | `'exact text'` | Match literal string |
| Alternatives | `('opt1'\|'opt2')` | Match either option |
| Quantifier | `MATCHER{2,5}` | Bounds the characters the matcher consumes: `WORD{1,3}` on `hello` returns `hel` |

> <sub>**Sources:** [DPL time and date (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-time-date) — `ISO8601`. [Lines and strings (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-lines-strings) — `SPACE`: *"Matches all whitespace characters: `0x20`, `0x09`, `0x0A`, `0x0B`, `0x0C`, `0x0D`"*; `DATA`: *"Matches any characters until the next non-optional matcher of pattern expression."* `data record(content="a,b,c") | parse content, "DATA:d ','"` returns `d = "a"` (run 12/14/2026). Timestamp and quantifier results run with `data record(...)` on 10/30/2026.</sub>

> **Quantifier caveat:** `{n,m}` is not universal. `INT` accepts only `*` and `+` —
> `INT{3}` is rejected. For fixed-width digit runs use a character class: `[0-9]{3}`.

### DPL Examples

```dql
// Extract IP and port from log
| parse content, "IPADDR:client_ip ':' INT:port"

// Extract user ID with flexible prefix, anywhere in the line
| parse content, "LD? ('user='|'userId='|'user_id=') NSPACE:user_id"

// Parse Apache-style log
| parse content, "IPADDR:client_ip SPACE '-' SPACE LD:user SPACE '[' LD:log_time ']'"

// Extract JSON payload
| parse content, "LD? JSON:payload"

// Parse with optional port
| parse content, "IPADDR:ip (':' INT:port)?"

// Extract error code, anywhere in the line
| parse content, "LD? 'error_code=' INT:error_code"
```

> **`parse` matches from the start of the field.** A pattern that opens with a literal such as `'error_code='` returns **null** on every line that does not begin with it — no error, just an empty field. Prefix the pattern with `LD?` to skip any leading text (or none). And a trailing `LD:x` runs to the **end of the line**, not the end of the value: use `NSPACE:x` (stops at the next space) or a closing literal. Both verified with `data record(...)` on 10/02/2026; FAQ-15 covers DPL matching semantics in depth.

### Timestamp Format Patterns

| Symbol | Meaning | Example |
|--------|---------|----------|
| `yyyy` | Year (4 digits) | 2024 |
| `MM` | Month (01-12) | 01 |
| `dd` | Day (01-31) | 15 |
| `HH` | Hour 24h (00-23) | 14 |
| `mm` | Minute (00-59) | 30 |
| `ss` | Second (00-59) | 45 |
| `SSS` | Milliseconds | 123 |

---

<a id="complete-openpipeline-limits-reference"></a>
## OpenPipeline Limits Reference
This reference collects the OpenPipeline limits that matter most for planning your migration. It is not the full list; the OpenPipeline limits page (Sources) has every limit.

### Data Size & Volume Limits

| Limit | Value | Behavior When Exceeded |
|-------|-------|------------------------|
| **Max record size (after processing)** | 16 MB | Record is **dropped** |
| **Max request payload** | 10 MB per configuration scope | Request rejected (status code not stated on the limits page) |
| **Working memory per record** | Limited — no figure published † | Record dropped once processing memory is exhausted (reported as `buffer_overflow`) |
| **Log attribute size** | 32 KB (4,096 characters per attribute in an event template) | Attribute value **truncated** |
| **Attribute key length (logs)** | 100 bytes | Not stated on the LMA limits page |
| **Attribute value length (logs)** | 32 kB | Not stated on the LMA limits page |
| **Values per attribute (logs)** | 32 values | Not stated on the LMA limits page |
| **Max nesting depth (log records)** | 5 levels | *"The maximum number of levels ingested with nested objects"* |
| **Log schema validation (after processing)** | `timestamp` must exist (string or numerical, within the ingestion range); `content` must exist (string) | Record is **dropped**: *"If the schema is not valid, the log is dropped."* A processor that removes `content` or moves `timestamp` out of range drops the record |

### Processing Limits

| Limit | Value | Impact |
|-------|-------|--------|
| **Max pipelines per record** | 5 | Data can be extracted from one record in at most 5 pipelines (a pipeline group's base + member pipelines). After 5, data extraction stops but the record is still persisted. |
| **Max processors per pipeline** | 1,000 (100 in a base pipeline) | Cannot add more processors to pipeline |
| **Max parse operations per processor** | 100 patterns † | Create additional parse processors |
| **Max attributes per log record** | 500 | *"The maximum number of attributes a log can contain"* |
| **Processing timeout per record** | 30 seconds † | Record dropped if exceeded |
| **Max processor name length** | 100 characters † | Validation error |

### Timestamp Constraints

| Data Type | Earliest accepted timestamp (older → **dropped** before processing) | Timestamp more than 10 min in the future |
|-----------|---------------|----------------------|
| **Logs** | Ingest time minus the log age limit: 72 hours for environments created on or after the **SaaS 1.348** release (2026-10-15); 24 hours for older environments unless Dynatrace Support raises it to 72 on request | **Adjusted** — to ingest time + 10 min per the OpenPipeline limits page; the log limits page says such entries *"have their timestamps set to the moment of ingestion"*. Don't rely on either exact value. |
| **Spans** | 60 minutes past (end time) † | Not adjusted (the adjustment doesn't apply to spans) |
| **Events, system events** | Ingest time minus 24 hours | **Adjusted** to ingest time + 10 min |
| **Davis events, security events** | Ingest time minus 1 hour | **Adjusted** to ingest time + 10 min |
| **Business Events** | Ingest time minus 24 hours | **Adjusted** to ingest time + 10 min |
| **Metrics** | Ingest time minus 1 hour | **Adjusted** to ingest time + 10 min |

> ⚠️ **Critical:** Historical data imports require workarounds. Contact Dynatrace support for backfilling options.
>
> SaaS 1.352 adds log archive import as a preview: it imports NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps. Verify the preview is available on your tenant before relying on it; until then, contact Dynatrace support for backfilling.

### Pipeline Group Limits *(per group)*

| Limit | Value | Notes |
|-------|-------|-------|
| **Pipeline slots per group** | 10 | Per `/reference/limits` |
| **Member pipelines per group** | 1,000 | Per `/reference/limits` |

### Pipeline & Routing Limits

| Limit | Value | Scope |
|-------|-------|-------|
| **Max pipelines (all types)** | 100 pipelines | Per configuration scope; includes custom (standalone and member), built-in and base pipelines |
| **Max pipeline groups** | 100 | Per configuration scope |
| **Max dynamic routes** | 100 routes | Per configuration scope |
| **Max ingest sources** | 100 | Per configuration scope |
| **Max pipeline name length** | 100 characters † | Validation error |
| **Max route name length** | 100 characters † | Validation error |

### Extraction Limits

| Limit | Value | Notes |
|-------|-------|-------|
| **Pipelines that extract from one record** | 5 | Extraction stops on that record past the threshold; the record is still processed and stored |
| **Max dimensions per metric** | 10 dimensions † | Keep cardinality low |
| **Metric key length** | 250 characters † | Validation error |
| **Event type name length** | 100 characters † | Validation error |

### DQL & DPL Limits

| Limit | Value | Context |
|-------|-------|------|
| **DQL processor script length** | 8,192 characters | Per `/reference/limits` |
| **Processor matching condition length** | 4,096 characters (Settings API); 1,500 for legacy Configurations API / Classic pipelines | Per `/reference/limits` (updated Jun 8, 2026) |
| **Max DPL pattern length** | 4 KB † | Per parse pattern |
| **Max captured groups per parse** | 100 groups † | Use multiple parse operations |
| **Max alternatives in pattern** | 50 alternatives † | `(opt1\|opt2\|...\|opt50)` |

### Bucket & Storage Limits

| Limit | Value | Notes |
|-------|-------|-------|
| **Max custom buckets** | 250 by default (SaaS 1.346 and later) | Per environment. The *Partition data* and *Organize data* pages and the 1.346 release note all state 250. The Dynatrace Classic upgrade page still gives the earlier default of 80 |
| **Min retention period** | 1 day | Per custom bucket |
| **Max retention period** | 10 years, with an additional week | Per custom bucket |
| **Bucket name** | 3–100 characters | Starts with a letter; lowercase letters, digits, underscores and hyphens |

> <sub>**Sources:** [Partition data (DT docs)](https://docs.dynatrace.com/latest/operate/setup/partition-data) — *"For each Dynatrace environment, you can configure up to 250 custom buckets by default."*; [Data partitioning, Dynatrace Classic page (DT docs)](https://docs.dynatrace.com/classic/best-practices/upgrade-best-practices/stage-05-partition-data/data-partitioning) — *"The default bucket limit per environment is 80 buckets, which is typically sufficient for up to 5 TB/day per table."*; [Organize data (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — *"The default limit per environment is 250 custom buckets."*, *"Unique bucket name. It has to be between 3-100 characters long and has to start with a letter. The bucket name can only contain lowercase alphanumeric characters, underscores and hyphens."*; [SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346) — *"Dynatrace now supports up to 250 custom Grail buckets by default"*. Retention: [Organize data (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — *"For custom buckets, the possible retention periods range from 1 day to 10 years, with an additional week."*</sub>

### Rate Limits

| Endpoint | Limit | Per |
|----------|-------|-----|
| **Log Ingest API** | Not stated on the API page; a `429` means *"ActiveGate is unable to process more requests at the moment"* | Retry with exponential backoff |
| **OTLP Endpoint** | 1000 requests/min † | Per token |
| **Config API** | 100 requests/min † | Per token |

> <sub>**Sources:** [Store Log (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/logs/logs-ingest-post) — *"Too Many Requests. This may happen when ActiveGate is unable to process more requests at the moment."*; *"Retryable with exponential backoff strategy."*</sub>

### Field & Matching Restrictions

**View-only fields** — *"editing via OpenPipeline is not supported"*:
```text
dt.ingest.*          - Ingestion metadata
dt.openpipeline.*    - Pipeline processing metadata
dt.retain.*          - Retention information
dt.system.*          - System metadata (bucket, etc.)
```

**Fields added after the Processing stage** — usable *"only in stages after the Processing stage, but not in pre-processing, routing, or the Processing stage"*:
```text
dt.entity.service
dt.entity.kubernetes_cluster, dt.entity.kubernetes_node, dt.entity.kubernetes_service
dt.entity.cloud_application, dt.entity.cloud_application_instance (and the cloud-application namespace field)
dt.entity.custom_device, dt.entity.aws_lambda_function, dt.entity.<genericEntityType>
dt.source_entity
dt.kubernetes.cluster.id, dt.kubernetes.cluster.name, k8s.cluster.name
dt.loadtest.custom_entity.enriched_custom_device_name
dt.env_vars.dt_tags
dt.process.name  (classic pipelines only — use dt.process_group.detected_name before Processing)
```

`k8s.cluster.name` is available before Processing when the OneAgent Log module runs in standalone mode (Dynatrace Operator 1.4.2+). `dt.entity.host`, `dt.entity.process_group` and `dt.entity.process_group_instance` are **not** on this list — the limits page does not restrict them, so do not design around them being missing; preview a processor on a real record to confirm what is present at that point.

**Metric scope is stricter.** In the metric configuration scope the limits page lists `dt.entity.*` — every entity field, host included — under *"Fields excluded from dynamic route matching conditions and in the Processing stage"*. The list above applies in every configuration scope; in the metric scope, additionally keep all `dt.entity.*` out of routing conditions and Processing-stage processors.

> 💡 **Design Pattern:** For the fields on the list above, you cannot:
> - Use them in routing conditions
> - Use them in matching conditions during processing
> - Modify them with fieldsAdd/fieldsRename
>
> You CAN use them in the stages after Processing — for example Bucket assignment and the extraction stages (metrics, events).

The limits page does not publish a general ban on creating `dt.*` fields, but that namespace belongs to the Dynatrace semantic dictionary. In community practice, custom fields use your own prefix (or none) so they never collide with a field Dynatrace adds later.

> <sub>**Sources:** [OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *Restricted fields*: *"The following fields can be viewed-only; editing via OpenPipeline is not supported."*; *"The following fields are added after the Processing stage when Dynatrace runs its entity detection."* (list read 11/21/2026); *Metric configuration scope*: *"Fields excluded from dynamic route matching conditions and in the Processing stage"* — `dt.entity.*` (read 10/14/2026); the `k8s.cluster.name` footnote names Dynatrace Operator 1.4.2+ and the Log module in standalone mode, and no OneAgent version (read 12/15/2026).</sub>

### Workarounds for Common Limit Issues

| Problem | Workaround |
|---------|------------|
| **>1,000 processors needed (>100 in a base pipeline)** | Split the processing across pipelines — for example member pipelines in a pipeline group |
| **DQL processor script over 8,192 characters** | Break into multiple processors (order matters!) |
| **>100 parse patterns** | Use multiple parse processors in sequence |
| **>16MB after processing** | Drop unnecessary fields, reduce field sizes |
| **Extraction needed in >5 pipelines for one record** | Consolidate extraction; a pipeline group holds up to 10 pipeline slots, but a single record is extracted in at most 5 pipelines |
| **>10 metric dimensions** | Reduce cardinality, use separate metrics |

† Not stated on the *OpenPipeline limits* page (read 09/28/2026) or the *Log Management and Analytics default limits* page (read 10/30/2026) — treat as community-reported and verify in your tenant before planning to it. Every unmarked number in the tables above is on one of those pages. Where a record-type limit is stricter, *"the record-type limit takes precedence"*.

> <sub>**Sources:**</sub>
> - <sub>[OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *"Events, Business Events, System events The ingest time minus 24 hours"*; *"Metrics, extracted metrics, Davis events and Security events The ingest time minus 1 hour"*; pipelines: *"For all pipeline types, including custom pipelines used as standalone or as member pipelines, built-in pipelines, and base pipelines."*; *"If the timestamp is more than 10 minutes in the future, it's adjusted to the ingest server time plus 10 minutes."*; *"A processed log record is persisted only if all the following field conditions are satisfied. If the schema is not valid, the log is dropped."*; *"The request payload size maximum limit is 10 MB per configuration scope."*; *"Once the available processing memory is exhausted, the record is dropped."*</sub>
> - <sub>[Log Management and Analytics default limits (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-limits) — *Nested objects*: 5 levels; *Number of log attributes*: 500; *"Attribute key 100 bytes The key of an attribute value"*; *"Attribute value length 32 kB The maximum length of an attribute value"*; *"Values per attribute 32 values The maximum number of individual values an attribute can contain"* (read 11/21/2026).</sub>
> - <sub>[What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"The log ingestion pipeline now accepts log records with timestamps up to 72 hours in the past, extended from the previous 24-hour limit."*</sub>
> - <sub>[Log Management and Analytics default limits (DT docs)](https://docs.dynatrace.com/docs/shortlink/lma-limits) — *"For environments created on or after the release of Dynatrace version 1.348, the default log age limit is 72 hours."* *"For environments created before that release (Dynatrace version 1.347 and earlier), the default log age limit is 24 hours. The limit can be increased to 72 hours on request."* *"There is no ingestion limitation on log entries with future timestamps, but entries with timestamps further than 10 minutes into the future have their timestamps set to the moment of ingestion."*</sub>
> - <sub>[SaaS 1.352 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Import NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps."* *"Log archive import is available as a preview."*</sub>

---

<a id="entity-field-availability-timeline"></a>
## Entity Field Availability Timeline
Understanding WHEN entity fields become available is critical for pipeline design.

### Processing Stage Timeline

![Entity Field Availability Timeline](images/entity-field-timeline.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Stage | Entity Fields | What You Can Do |
|-------|--------------|-----------------|
| 1. INGEST | ❌ Not Available | - |
| 2. ROUTING | ❌ Not Available | Cannot route by entity |
| 3. PROCESSING | ❌ Not Available | Cannot use in conditions |
| 4. ENTITY DETECTION | ⭐ Added Here | Automatic by Dynatrace |
| 5. BUCKET ASSIGNMENT | ✅ Available | Route to buckets by entity |
| 6. EXTRACTION | ✅ Available | Use as metric dimensions |
-->

### Practical Examples

#### ❌ WRONG - Cannot route based on entity
```text
Dynamic Route:
  Condition: dt.entity.service == "SERVICE-123"  ❌ FAILS
  
Why: Entity fields not available during routing
```

#### ❌ WRONG - Cannot use entity in processing
```text
DQL Processor:
  fieldsAdd service_name = dt.entity.service  ❌ FAILS
  
Why: Entity fields not available during processing
```

#### ✅ CORRECT - Use entity in metric extraction
```text
Metric Extraction:
  Key: log.request.duration
  Value: duration_ms
  Dimensions: dt.entity.service, dt.entity.host  ✅ WORKS
  
Why: Entity fields available in extraction stage
```

#### ✅ CORRECT - Use entity for bucket routing
```text
Bucket Routing (in Storage stage):
  Condition: dt.entity.service == "CRITICAL-SERVICE"
  Bucket: critical_logs  ✅ WORKS
  
Why: Entity fields available in storage stage
```

> On Latest Dynatrace, the upgrade guide says *"classic-entity fields aren't applicable"*; new pipelines should prefer the Smartscape fields (for example `dt.smartscape.service`), which arrive on the same records.
>
> <sub>**Sources:** [Upgrade from classic pipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline) — *"Classic entities, classic metrics, and classic-entity fields aren't applicable to Latest Dynatrace."*</sub>

### Design Patterns

**Pattern 1: Route by source, extract metrics by entity**
```text
Routing: log.source == "payment-service"  (uses source field)
Processing: Parse payment data
Extraction: Create metric with dt.entity.service dimension  ✅
```

**Pattern 2: Enrich with custom field, then use entity**
```text
Processing: fieldsAdd app_tier = "frontend"  (custom field)
Extraction: Dimensions: app_tier, dt.entity.service  ✅
```

**Pattern 3: Cannot mix entity with routing**

❌ Routing on an entity field fails. Use a workaround:
- Route based on source/content patterns instead
- Use service name string (not entity ID) if available

---

---

<a id="key-fields-metadata"></a>
## Key Fields & Metadata
### OpenPipeline-Specific Fields

| Field | Description | Example Value |
|-------|-------------|---------------|
| `dt.openpipeline.source` | Data source identifier — for built-in API sources, the endpoint path | `oneagent`, `/api/v2/logs/ingest`, `/api/v2/otlp/v1/logs` |
| `dt.openpipeline.pipelines` | Pipeline(s) that processed record — an **array** of `"<scope>:<pipeline id>"` strings | `["logs:<pipeline id>"]` |
| `dt.system.bucket` | Grail storage bucket | `default_logs`, `custom_logs` |

Run the first query in [Exploring Your Pipeline Configuration](#exploring-your-pipeline-configuration) to see the source values in your own tenant. Because `dt.openpipeline.pipelines` is an array, `dt.openpipeline.pipelines == "name"` is always false — filter with `matchesValue(dt.openpipeline.pipelines, "*name*")` instead.

> <sub>**Sources:** [Ingest source types (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/ingest-sources) — ingest sources *"are defined by a name and a path (dt.openpipeline.source)"*.</sub>

### Log Fields

| Field | Description |
|-------|-------------|
| `timestamp` | Log timestamp (primary time field) |
| `content` | Log message content |
| `loglevel` | Log level (ERROR, WARN, INFO, DEBUG) |
| `status` | Severity group derived from `loglevel` (ERROR, WARN, INFO, NONE). `status == "ERROR"` also counts `SEVERE` and other error-level values, so use it to count errors |
| `log.source` | Log source identifier |
| `log.iostream` | Stream type (stdout, stderr) |

> <sub>**Dictionary:** `status` on `log.general` (`experimental`), read 11/29/2026: derived from the log level; allowed values INFO, WARN, ERROR and NONE. **Derived:** on a live tenant 11/29/2026 (2 h), `status == "ERROR"` returned 257,692 records, the sum of `loglevel == "ERROR"` (126,827) and `loglevel == "SEVERE"` (130,865).</sub>

### Entity Context Fields

| Field | Description |
|-------|-------------|
| `dt.entity.host` | Host entity ID |
| `dt.entity.process_group` | Process group entity ID |
| `dt.entity.process_group_instance` | Process instance entity ID |
| `dt.entity.service` | Service entity ID |
| `host.name` | Host name (string) |
| `process.executable.name` | Process executable name. A generic resource attribute; OneAgent logs carry `dt.process_group.detected_name` (process group name) instead |

> <sub>**Dictionary:** `process.executable.name` (`experimental`, resource field) and `dt.process_group.detected_name` (`stable`), read 12/15/2026. **Derived:** on a live tenant 12/15/2026 (7 d), 102,598,052 of 103,252,478 OneAgent logs carried `dt.process_group.detected_name` and none carried `process.executable.name`.</sub>

> ⚠️ **Important:** `dt.entity.service`, the Kubernetes and cloud-application entity fields and `dt.source_entity` are added AFTER the Processing stage, so you cannot use them in routing or processing conditions. The full list is under [Field & Matching Restrictions](#complete-openpipeline-limits-reference).

---

<a id="exploring-your-pipeline-configuration"></a>
## Exploring Your Pipeline Configuration
Use these queries to understand how your environment is configured.

```dql
// View data sources currently sending to OpenPipeline
// Shows the distribution of data by ingestion source
fetch logs, from: now() - 24h
| summarize {record_count = count()}, by: {dt.openpipeline.source}
| sort record_count desc
```

```dql
// Analyze which pipelines are processing your logs
// Helps verify routing is working correctly
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter isNotNull(dt.openpipeline.pipelines)
| summarize {record_count = count()}, by: {dt.openpipeline.pipelines}
| sort record_count desc
```

```dql
// Check bucket distribution for stored logs
// Verify data is routing to expected buckets
fetch logs, from: now() - 24h
| summarize {record_count = count()}, by: {dt.system.bucket}
| sort record_count desc
```

```dql
// Analyze pipeline processing by source and pipeline
// Shows the relationship between sources and pipelines
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter isNotNull(dt.openpipeline.pipelines)
| summarize {record_count = count()}, by: {dt.openpipeline.source, dt.openpipeline.pipelines}
| sort record_count desc
| limit 25
```

```dql
// Check for span processing through OpenPipeline
// Spans also flow through OpenPipeline
fetch spans, from: now() - 24h
| summarize {span_count = count()}, by: {dt.openpipeline.source}
| sort span_count desc
```

```dql
// View pipeline processing over time
// Helps identify volume patterns and processing trends
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before makeTimeseries (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter isNotNull(dt.openpipeline.pipelines)
| makeTimeseries {record_count = count(default: 0)}, by: {dt.openpipeline.pipelines}, interval: 1h
```

```dql
// Records that fell through to the default route, last 24 hours.
// During a migration these are processed by the classic pipeline (id "logs:default").
// dt.openpipeline.pipelines is an array, so compare with in(), never ==.
fetch logs, from: now() - 24h
| filter in(dt.openpipeline.pipelines, "logs:default")
| summarize {unrouted_count = count()}, by: {log.source}
| sort unrouted_count desc
| limit 20
```

---

<a id="understanding-processing-order"></a>
## Understanding Processing Order

Two orders are in play, and only one of them is yours to choose:

1. **The stage sequence is fixed.** Per *Pipelines in OpenPipeline*, *"The sequence of stages is fixed for all pipelines and cannot be modified."* Every pipeline runs **Processing** → Smartscape node → Smartscape edge → Permission → Product allocation → Cost allocation → **Bucket assignment** → **Metric extraction** → **Alerts** (Davis before SaaS 1.351) → **Data extraction**. SaaS 1.351 renamed stage 9 and its processor in the UI only (staged rollout from 11/11/2026): tenants not yet upgraded still show the **Davis** stage and the **Davis event** processor. Masking, dropping, parsing and transformation are all processors in the first stage; there is no separate masking or filtering stage, and the extraction stages run *after* bucket assignment.
2. **Processor order within a stage is the order you configure** — *"each processor output becomes the input for the next one."*

![Processing Stage Order](images/processing-order.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Order | Stage | Processors |
|-------|-------|------------|
| 1 | Processing | DQL, Add/Remove/Rename fields, Drop record, GeoIP lookup (Early Access), Inline lookup — all matching processors, in the order you list them |
| 2 | Smartscape node | Smartscape node |
| 3 | Smartscape edge | Smartscape edge |
| 4 | Permission | Set security context (first match only) |
| 5 | Product allocation | DPS cost allocation – product (first match only) |
| 6 | Cost allocation | DPS cost allocation – cost center (first match only) |
| 7 | Bucket assignment | Bucket assignment, No storage assignment (first match only) |
| 8 | Metric extraction | Counter / value / histogram metric (sampling-aware variants on spans) |
| 9 | Alerts (Davis before SaaS 1.351) | Alerts (Davis event before SaaS 1.351) |
| 10 | Data extraction | Business event, software development lifecycle event |
-->

> 💡 **Tip:** Masking is not automatically first. Inside the Processing stage, place masking processors **before** any processor that copies, parses or extracts from the sensitive field — a processor listed ahead of the masking processor sees the raw value. Records reach Bucket assignment and storage only after the whole Processing stage has run. The platform enforces the stage sequence in the diagram; the order inside Processing is yours.
>
> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — stage table, in execution order; [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only."*; [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"The sequence of stages is fixed for all pipelines and cannot be modified."*; *"The processor order in the stage; each processor output becomes the input for the next one."*</sub>

---

<a id="summary-key-architecture-concepts"></a>
## Summary: Key Architecture Concepts

| Concept | Key Points |
|---------|------------|
| **Data Flow** | Ingest → (Pre-process) → Route → pipeline (fixed stage sequence) → Store |
| **Pre-storage** | All processing happens before data is persisted |
| **Source Types** | Built-in / Ready-made / Custom — only custom sources support configurable pre-processing; ready-made and custom sources support static routing |
| **Routing** | Dynamic (DQL matcher) or static (ready-made and custom sources) |
| **Processing Order** | Fixed stages: Processing (mask, drop, parse, transform — in the order you list them) → Smartscape node/edge → Permission → Product and cost allocation → Bucket assignment → Metric extraction → Alerts (Davis before SaaS 1.351) → Data extraction |
| **Entity Detection** | Happens AFTER processing, BEFORE most extraction processors run |
| **Multi-pipeline** | One route per record; pipeline groups add base pipelines; extraction in at most 5 pipelines (`/reference/limits`) |
| **DPL** | Powerful pattern language for parsing |
| **Buckets** | Control retention and cost at the storage assignment step; or skip with No storage assignment |

---

## Next Steps

Now that you understand OpenPipeline architecture, continue with:

| Notebook | Focus Area |
|----------|------------|
| **OPMIG-03** | Migration Assessment & Planning |
| **OPMIG-04** | Pipeline Configuration Fundamentals |
| **OPMIG-05** | Routing & Bucket Management |
| **OPMIG-06** | Processing, Parsing & Transformation |

---

## References

- [OpenPipeline Data Flow](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow)
- [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors)
- [Dynatrace Pattern Language](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language)
- [OpenPipeline Limits](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits)
- [DPL Architect Tool](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/dpl-architect)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
