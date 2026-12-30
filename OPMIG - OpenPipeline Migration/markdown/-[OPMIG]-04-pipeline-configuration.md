# OPMIG-04: OpenPipeline Migration Guide: Part 4

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 4 of 10 | **Created:** December 2025 | **Last Updated:** 12/30/2026

## Pipeline Configuration Fundamentals
---

## Table of Contents

1. [Accessing OpenPipeline Settings - Detailed Guide](#accessing-openpipeline-settings-detailed-guide)
2. [Step-by-Step: Creating Your First Pipeline](#step-by-step-creating-your-first-pipeline)
3. [Complete Pipeline Examples](#complete-pipeline-examples)
4. [Understanding the Interface](#understanding-the-interface)
5. [Creating Your First Pipeline](#creating-your-first-pipeline)
6. [Configuring Processors](#configuring-processors)
7. [Setting Up Dynamic Routing](#setting-up-dynamic-routing)
8. [Testing Your Configuration](#testing-your-configuration)
9. [Configuration Best Practices](#configuration-best-practices)
10. [Verifying Pipeline Processing](#verifying-pipeline-processing)
11. [Complete Pipeline Example](#complete-pipeline-example)

---

## Learning Objectives

By the end of this notebook, you will:

- ✅ Navigate the OpenPipeline UI confidently
- ✅ **Follow step-by-step UI walkthrough**
- ✅ Create custom pipelines from scratch
- ✅ Configure processors with best practices
- ✅ Test configurations with sample data
- ✅ **Build complete end-to-end pipeline examples**
- ✅ Verify pipeline processing with DQL

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail and OpenPipeline access — Managed is not covered by this series |
| **Permissions** | `settings:objects:read` and `settings:objects:write` (custom pipelines; built-in and ready-made pipelines are view-only with `settings:objects:read`). For the DQL cells: `storage:logs:read` and `storage:buckets:read` (*"Required additionally to a table permission"*, [IAM policy reference (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |
| **API Access** | `logs.read` and `logs.ingest` token scopes |
| **Knowledge** | OPMIG-01 through OPMIG-03; basic understanding of log ingestion |

> <sub>**Sources:** [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — pipeline *Types* table, *Permissions* row.</sub>

### SaaS 1.337: Certain Configuration API endpoints are deprecated

SaaS 1.337 deprecated certain Configuration API endpoints: *"Many Configuration API endpoints are now covered by the Settings endpoints in the Environment API v2."* The affected endpoints *"remain fully active"* and have no sunset date, but *"these endpoints may be removed in a future release"* — so point new automation at the Settings endpoints rather than the deprecated paths.

> <sub>**Sources:** [What's new in SaaS 1.337 (DT docs)](https://docs.dynatrace.com/classic/news/saas/sprint-337) — *"Affected endpoints remain fully active. While we haven't set a sunset date, these endpoints may be removed in a future release."*</sub>

**Migration impact for OpenPipeline / log-monitoring config:**

| Legacy area | Settings v2 schema | Status in Latest Dynatrace |
|---|---|---|
| Log custom attributes | `builtin:logmonitoring.log-custom-attributes` | **Removed** |
| Log storage configuration | `builtin:logmonitoring.log-storage-settings` | Not on the removed-schemas list |
| Log dpp rules | `builtin:logmonitoring.log-dpp-rules` | **Replaced by OpenPipeline** |
| Log timestamp configuration | `builtin:logmonitoring.timestamp-configuration` | Not on the removed-schemas list |

These are four of the log-monitoring schemas. The removed-schemas list also covers `builtin:logmonitoring.log-events` (*Log events*, **Removed**), `builtin:logmonitoring.schemaless-log-metric` (*Log metrics*, **Replaced by OpenPipeline**), `builtin:logmonitoring.log-security-context-rules` (*Log Security Context*, **Replaced by OpenPipeline**) and `builtin:logmonitoring.log-buckets-rules` (*Log buckets*, **Replaced by Grail bucket assignment**). Check automation that touches log events, log metrics, security context or bucket rules against that list too.

> **Settings v2 is the right destination for the API move, but not the end of the journey for two of these four schemas.** The sprint-1.337 guidance above is about *which API surface* to call — and on that axis it stands. On the separate upgrade axis, Dynatrace's list of Settings schemas removed in Latest Dynatrace marks log processing (`log-dpp-rules`) *Replaced by OpenPipeline* and log custom attributes *Removed*, and *"None of the schemas on this page are visible in Latest Dynatrace."* The other two schemas are not on that list.
>
> So: if you are moving automation off the Configuration API *today*, Settings v2 is the correct target and this table is the mapping. If you are planning the Gen3 migration, do not stop here — retarget log processing onto OpenPipeline rather than rebuilding it as Settings v2 objects you will migrate again; the list names no replacement for log custom attributes. See **OPMIG-05** to **OPMIG-07** for the pipeline equivalents.
>
> <sub>**Sources:** [Settings 2.0 schemas that are removed in Latest Dynatrace (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/removed-schemas) — *"None of the schemas on this page are visible in Latest Dynatrace."*; Log Monitoring table rows *"builtin:logmonitoring.log-events Log events Removed"*, *"builtin:logmonitoring.schemaless-log-metric Log metrics Replaced by OpenPipeline"*, *"builtin:logmonitoring.log-security-context-rules Log Security Context Replaced by OpenPipeline"* and *"builtin:logmonitoring.log-buckets-rules Log buckets Replaced by Grail bucket assignment"* (re-read 12/08/2026).</sub>

If your migration tooling reaches into the Configuration API for any of these, switch to the Settings v2 endpoints in Environment API v2 (see **AUTOM-02 § Sprint 1.337** for general patterns and **AUTOM-04 (Terraform)** for managing settings with the provider's per-schema resources, such as `dynatrace_openpipeline_v2_logs_pipelines`).

### Starting from Your Classic Rules: Translate a Classic Pipeline (Early Access)

The OpenPipeline API has an **Early Access** endpoint that translates your classic processing rules into an OpenPipeline pipeline configuration. Call `GET /platform/openpipeline/v1/classic-pipelines/translate` with `configuration=logs` or `configuration=bizevents`. Optional flags skip disabled rules (`skipDisabledRules`), skip built-in processing rules (`skipBuiltinProcessingRules`) or include sample data (`includeSampleData`). The token needs the `settings:objects:read` scope.

```bash
curl -s -H "Authorization: Bearer $DT_PLATFORM_TOKEN" \
  "https://<your-environment-id>.apps.dynatrace.com/platform/openpipeline/v1/classic-pipelines/translate?configuration=logs&skipDisabledRules=true&skipBuiltinProcessingRules=true"
```

Treat the result as a draft for the pipeline you build in the sections below, not as a finished pipeline:

- `value` holds the pipeline in the `builtin:openpipeline.logs.pipelines` (or `bizevents`) settings structure, but it may not pass Settings API validation as returned.
- `withWarning: true` means at least one rule could not be translated and needs manual review. Rebuild those rules by hand with the processors covered in OPMIG-06 to OPMIG-08.
- Early Access operations can change in incompatible ways, so do not build long-lived automation on this endpoint yet.

If the endpoint is not available in your environment, the manual rebuild described in this series remains the working path.

> <sub>**Sources:**</sub>
> - <sub>[Translate a classic pipeline (DT docs)](https://docs.dynatrace.com/latest/reference/platform-openpipeline-v1/classic-pipeline-translate-get) — *"You provide the configuration scope to translate, either logs or bizevents, and can optionally include sample data or skip disabled and built-in processing rules."*; *"Note: the raw result may not fully pass validation against the Settings API."*; `withWarning` — *"Indicates whether at least one processor couldn't be translated automatically and needs manual review."*</sub>
> - <sub>[OpenPipeline API (DT docs)](https://docs.dynatrace.com/latest/reference/platform-openpipeline-v1) — *"Operations marked as early adopter or preview may be changed in non-compatible ways, although we try to avoid this."*</sub>

---

---

<a id="accessing-openpipeline-settings-detailed-guide"></a>
## Accessing OpenPipeline Settings - Detailed Guide
### Navigation Path

Go to **Settings > Process and contextualize > OpenPipeline** and select a configuration scope (for example, **Logs**).

**Direct URL:**
```text
https://{your-environment}.apps.dynatrace.com/ui/settings/openpipeline
```

### OpenPipeline UI Overview

![OpenPipeline UI Overview](images/openpipeline-ui-overview.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| UI Element | Purpose |
|------------|---------|
| Configuration scope dropdown | Select data type (Logs, Spans, Metrics, etc.) |
| Pipelines tab | View/create/edit pipelines |
| Dynamic routing tab | Configure routing rules |
| Ingest sources tab | View and configure ingest sources |
| + Pipeline button | Create new custom pipeline |
| Pipeline list | All pipelines for selected scope |
-->

### Configuration Scopes

The dropdown at the top lets you switch between data types:

| Scope | Icon | What It Handles |
|-------|------|----------------|
| **Logs** | 📋 | Log records from all sources |
| **Spans** | 🔗 | Distributed trace spans |
| **Metrics** | 📊 | Metric data ingestion |
| **Events** | ⚡ | Platform events |
| **Business Events** | 💼 | Business analytics events |
| **Security Events** | 🔐 | Security data |

> 💡 **Tip:** Each scope has its own separate set of pipelines. Start with **Logs** for your migration.

### Three Main Tabs

#### 1. Pipelines Tab
- View all pipelines for selected scope
- Create new pipelines
- Edit pipeline configuration
- Configure processing, extraction, storage

#### 2. Dynamic Routing Tab
- Create routing rules
- Map data to pipelines
- Set matching conditions
- Control route order

#### 3. Ingest Sources Tab
- View built-in and custom ingest sources
- Add a custom ingest source, for example an API endpoint for one team
- Route a source to a pipeline, statically or dynamically
- For record counts per source, use the data flow view (SaaS 1.352, below)

> **SaaS 1.352 (staged rollout from 12/01/2026): data flow view.** *"A new Sankey diagram on each configuration scope page (for example, Logs, Traces, and Events) traces records from the ingest source through routing and the pipeline to the destination"*, and you can *"Hover over any node or edge to see the exact record count"*. Verify the release has reached your tenant; until then, the tabs above remain the working path.
>
> <sub>**Sources:** [tutorial-configure-processing (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/get-started/configure-pipeline) — *"Go to Settings > Process and contextualize > OpenPipeline and select a configuration scope."*, *"lists built-in and custom ingest sources for a configuration scope in your environment"*; [What's new in Dynatrace SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"A new Sankey diagram on each configuration scope page"*</sub>

---

<a id="step-by-step-creating-your-first-pipeline"></a>
## Step-by-Step: Creating Your First Pipeline
Let's walk through creating a complete pipeline for nginx access logs.

### Step 1: Create the Pipeline

**Actions:**
1. Go to OpenPipeline → Logs scope
2. Click **[+ Pipeline]** button (top-left)
3. Enter name: `nginx-access-logs`
4. Add description: `Process nginx access logs with parsing and metric extraction`
5. Click **Create**

**Result:** New empty pipeline appears in list

---

### Step 2: Configure Processing Stage

#### 2a. Add DQL Processor for Parsing

**Actions:**
1. Click on your `nginx-access-logs` pipeline
2. Go to the **Processing** stage
3. Click **[+ Processor]** button
4. Select **DQL** from processor types

**Configuration:**
```text
Name: Parse nginx access log

Matching condition:
log.source == "nginx" OR matchesPhrase(content, "GET") OR matchesPhrase(content, "POST")

Processor definition:
parse content, "IPADDR:client_ip SPACE '-' SPACE LD:user SPACE '[' LD:log_time ']' SPACE '\"' LD:method SPACE LD:path SPACE LD:protocol '\"' SPACE INT:status_code SPACE INT:bytes"
```

**Test with Sample Data:**
```json
{
  "content": "192.168.1.100 - - [12/Dec/2024:10:30:45 +0000] \"GET /api/users HTTP/1.1\" 200 1234",
  "log.source": "nginx"
}
```

5. Click **[Run sample data]**
6. Verify fields extracted: `client_ip`, `log_time`, `method`, `path`, `status_code`, `bytes` (the bracketed time goes into `log_time`, not `timestamp` — overwriting the record's `timestamp` with a string risks the record failing log schema validation)
7. Click **[Save]**

#### 2b. Add Enrichment Processor

**Actions:**
1. Click **[+ Processor]** again
2. Select **DQL**

**Configuration:**
```text
Name: Add environment tags

Matching condition:
(leave empty to apply to all)

Processor definition:
fieldsAdd environment = "production"
| fieldsAdd service_type = "web-server"
| fieldsAdd response_category = if(status_code < 400, "success", 
                                else: if(status_code < 500, "client_error", 
                                else: if(status_code >= 500, "server_error")))
| fieldsAdd endpoint = replacePattern(path, "'/' INT", replacement: "/{id}")
```

The last branch tests `status_code` again, so a line the parse did not match gets no `response_category` instead of `server_error`.

3. Click **[Save]**

---

### Step 3: Configure Metric Extraction

**Actions:**
1. Go to the **Metric extraction** stage
2. Click **[+ Metric]**

**Configuration for Request Count:**
```text
Metric type: Counter
Metric key: log.nginx.request_count

Dimensions:
  - method
  - status_code
  - environment

Matching condition:
isNotNull(status_code)
```

3. Click **[Save]**
4. Click **[+ Metric]** again for bytes metric

**Configuration for Response Size:**
```text
Metric type: Value
Metric key: log.nginx.response_bytes
Value field: bytes

Dimensions:
  - method
  - endpoint

Matching condition:
isNotNull(bytes)
```

5. Click **[Save]**

---

### Step 4: Configure Storage

**Actions:**
1. Go to the **Bucket assignment** stage
2. Add a **Bucket assignment** processor, give it a name and a matching condition (for example `true`)
3. In the **Storage** list, choose the bucket — for example a custom `web_logs` bucket with 14-day retention
4. Click **[Save]**

> 💡 **Tip:** Bucket assignment is *first match only* — the first processor whose condition matches decides the bucket. Records that match no bucket-assignment processor are stored in the scope's default bucket (`default_logs`); confirm where yours land with the bucket query in [Verifying Pipeline Processing](#verifying-pipeline-processing). To keep a record out of storage entirely (for example after extracting a metric), use **No storage assignment** instead.

> <sub>**Sources:** [Bucket assignment stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/bucket-assignment-stage) — *"Records that don't match any processor are stored in the default bucket of the configuration scope, for example, `default_logs`."*</sub>

---

### Step 5: Create Dynamic Routing

**Actions:**
1. Go to **Dynamic routing** tab (top of OpenPipeline page)
2. Click **[+ Dynamic route]**

**Configuration:**
```text
Name: Route nginx logs

Matching condition:
log.source == "nginx" OR matchesValue(content, "*nginx*")

Pipeline: nginx-access-logs
```

3. Click **[Save]**

---

### Step 6: Test End-to-End

**Option 1: Send Test Log via API**
```bash
curl -i -X POST \
  "https://{your-environment}.live.dynatrace.com/api/v2/logs/ingest" \
  -H "Content-Type: application/json" \
  -H "Authorization: Api-Token {your-token}" \
  -d '{
    "content": "192.168.1.100 - - [12/Dec/2024:10:30:45 +0000] \"GET /api/users HTTP/1.1\" 200 1234",
    "log.source": "nginx"
  }'
```

**Option 2: Check with Existing Logs**

Wait 2-3 minutes for processing, then run verification query (see next section).

---

### Step 7: Verify Processing

See the validation queries in the next section to confirm:
- Logs are routed to your pipeline ✓
- Fields are parsed correctly ✓
- Metrics are being generated ✓

---

<a id="complete-pipeline-examples"></a>
## Complete Pipeline Examples
### Example 1: Application Logs with Error Tracking

**Use Case:** Java application logs with structured format

#### Pipeline: `java-app-logs`

**Processing Stage:**

**Processor 1: Parse Log Structure**
```dql
parse content, "'[' TIMESTAMP('yyyy-MM-dd HH:mm:ss'):log_time ']' SPACE '[' LD:level ']' SPACE '[' LD:thread ']' SPACE LD:class ' - ' DATA:message"
```

**Processor 2: Extract Request ID**
```dql
parse content, "LD? 'requestId=' NSPACE:request_id"
```

`parse` matches from the **start** of the field. A pattern that opens with `'requestId='` returns null on every line that does not *begin* with that text, and a trailing `LD` runs to the end of the line. `LD?` skips any prefix (or none); `NSPACE` stops at the next space.

**Processor 3: Classify Errors**
```dql
fieldsAdd error_type = if(contains(message, "NullPointerException"), "NPE",
                       else: if(contains(message, "SQLException"), "DB",
                       else: if(contains(message, "TimeoutException"), "Timeout",
                       else: "Other")))
| fieldsAdd severity = if(level == "ERROR", "critical",
                       else: if(level == "WARN", "warning",
                       else: "info"))
```

**Metric Extraction:**
- **Counter:** `log.java.error_count` (dimensions: error_type, class)
- **Counter:** `log.java.request_count` (dimensions: level, thread)

**Event Extraction:**
Alerts stage → **Alerts** processor (named Davis stage → Davis event processor before SaaS 1.351; staged rollout from 11/11/2026, so tenants not yet upgraded still show the old names):
- **Event name:** `Error in {class}: {error_type}`
- **Event properties:** `event.type = CUSTOM_ALERT` (the Davis stage docs list `event.type` as recommended)
- **Matching:** `level == "ERROR"`

> <sub>**Sources:** [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only."*</sub>

**Storage:** `default_logs` (35 days)

---

### Example 2: Payment Service with PCI-DSS Compliance

**Use Case:** Financial logs requiring credit card masking

#### Pipeline: `payment-service-secure`

**Processing Stage (in order):**

**Processor 1: Mask Credit Cards (FIRST!)**
```dql
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
```

The second statement masks a number right after a URL-encoded character (`card%3D4111…`), which the first leaves in clear (OPMIG-08).

**Processor 2: Mask CVV**
```dql
fieldsAdd content = replacePattern(content, "<<(('cvv' | 'CVV' | 'Cvv' | 'cvc' | 'CVC') '2'? [^0-9A-Za-z]{1,5}) [0-9]+", replacement: "[REDACTED]")
```

**Processor 3: Parse Payment Data**
```dql
parse content, "LD? 'orderId=' INT:order_id"
| parse content, "LD? 'amount=' DOUBLE:amount"
| parse content, "LD? 'currency=' NSPACE:currency"
| parse content, "LD? 'status=' NSPACE:payment_status"
```

**Processor 4: Add Tags**
```dql
fieldsAdd service = "payment"
| fieldsAdd compliance = "pci-dss"
| fieldsAdd audit_required = true
```

**Metric Extraction:**
- **Value:** `log.payment.amount` (value: amount, dimensions: currency, payment_status)
- **Counter:** `log.payment.transaction_count` (dimensions: payment_status, currency)

**Business Event Extraction:**
- **Type:** `com.company.payment.processed`
- **Provider:** `payment-service`
- **Fields:** order_id, amount, currency, payment_status

**Check that the processor stays active.** *"OpenPipeline automatically disables DQL processors that are too complex,"* and the docs advise: *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups."* These masks use lookbehind and lookahead bounds, and some use a `?` or a group of alternatives. After you deploy a processor, run the leak check in **OPMIG-08** on newly ingested data. A non-zero count means records are reaching storage unmasked, whatever the cause.

> <sub>**Sources:** [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"OpenPipeline automatically disables DQL processors that are too complex."*, *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups"*</sub>

**Storage:** `financial_logs` (365+ days — PCI DSS Requirement 10.5.1: at least 12 months of audit log history)

---

### Example 3: Kubernetes Logs with Pod Context

**Use Case:** Container logs with K8s metadata

#### Pipeline: `kubernetes-app-logs`

**Processing Stage:**

**Processor 1: Drop System Logs**
```text
Processor type: Drop record
Matching condition: k8s.namespace.name == "kube-system" AND loglevel == "DEBUG"
```

**Processor 2: Parse JSON Logs**
```dql
parse content, "JSON:json_payload"
```

**Processor 3: Enrich with K8s Context**
```dql
fieldsAdd app = k8s.deployment.name
| fieldsAdd namespace = k8s.namespace.name
| fieldsAdd pod_name = k8s.pod.name
| fieldsAdd container = k8s.container.name
```

**Metric Extraction:**
- **Counter:** `log.k8s.pod_log_count` (dimensions: namespace, app, loglevel)

**Storage:** Route based on namespace:
- production namespace → `prod_logs` (35 days)
- staging namespace → `staging_logs` (14 days)
- dev namespace → `dev_logs` (7 days)

---

---

<a id="understanding-the-interface"></a>
## Understanding the Interface
### Pipeline Stages

Each pipeline has these configuration sections:

| Stage | Purpose | Processors |
|-------|---------|------------|
| **Processing** | Transform, mask, drop and enrich records | DQL, Add/Remove/Rename fields, Drop record, Technology bundle, Inline lookup |
| **Smartscape node / edge** | Create topology from records | Smartscape node, Smartscape edge |
| **Permission** | Set `dt.security_context` | Set security context (first match only) |
| **Product / Cost allocation** | DPS cost allocation | First match only |
| **Bucket assignment** | Choose the Grail bucket | Bucket assignment, No storage assignment (first match only) |
| **Metric extraction** | Create metrics from records | Counter, Value, Histogram metric |
| **Alerts** (Davis before SaaS 1.351) | Raise Davis events | Alerts (Davis event before SaaS 1.351) |
| **Data extraction** | Create new records | Business event, SDLC event |

The stage order is fixed; only the processor order *within* a stage is yours (see OPMIG-02 § Understanding Processing Order).

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — stage and processor table. [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*; *"The Davis events processor is now called Alerts processor"*; *"The change affects names in the UI only"*. [What's new in SaaS 1.345 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-345) — *"Accordion-based vertical pipeline UX with clear stage configuration status."*</sub>

> **Two additions in SaaS 1.345 (August 2026 — staged tenant rollout).** The **Inline lookup** processor maps an attribute to a new value from a lookup table defined inside the processor, with no external system — useful for error-code descriptions, app-ID-to-cost-centre mapping, and deriving `dt.security_context`. Separately, any field named with the **`dt.temp.`** prefix (for example `dt.temp.total`) is available throughout processing but is **not persisted to Grail**, so intermediate values feeding metric/event/bizevent extraction no longer have to be stored on the record. Inline lookup is listed for logs, generic and SDLC events, security events, business events, spans, metrics, user events and user sessions, not for Davis events or Davis problems. Temporary fields are available to later processors in the same pipeline. Verify each has reached your tenant before designing against it.

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — Inline lookup: *"Maps a source field value to a new or updated value using an inline key-value table and writes the result to a target field. Logs, Events—Generic, Events—SDLC events, Security events (new) 1 , Business events, Spans 1 , Metrics, User events, User sessions"*; [Temporary fields in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/temporary-fields) — *"Prefix a field name with `dt.temp.` to create a temporary field."*; *"Temporary fields are available to the subsequent processors within the same pipeline, starting from the processor that defines them."*</sub>

### Processor Configuration Panel

When adding a processor, you configure:

1. **Name**: Descriptive name for the processor
2. **Matching condition**: When this processor runs
3. **Processor definition**: What the processor does
4. **Sample data**: Test data to validate

![Processor Configuration Panel](images/processor-config-panel.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Field | Purpose | Example |
|-------|---------|---------|
| Name | Identify the processor | "Parse nginx access log" |
| Matching condition | When to apply | `log.source == "nginx"` |
| Processor definition | DQL/DPL code | `parse content, "IPADDR:client_ip ..."` |
| Sample data | Test input | `{"content": "192.168.1.1 - - ..."}` |
| Run sample data | Execute test | Validate parsing |
-->

---

<a id="creating-your-first-pipeline"></a>
## Creating Your First Pipeline
### Step-by-Step: Create a Log Processing Pipeline

**Example**: Create a pipeline for nginx access logs

#### Step 1: Navigate to OpenPipeline
In **Settings**, go to **Process and contextualize > OpenPipeline** and select the **Logs** configuration scope.

#### Step 2: Create Pipeline
1. Click **+ Pipeline**
2. Enter name: `nginx-access-logs`
3. Click **Create**

#### Step 3: Add Processing (Parsing)
1. Go to the **Processing** stage
2. Click **+ Processor** → **DQL**
3. Configure:
   - **Name**: `Parse nginx access log`
   - **Matching condition**: `matchesValue(content, "*HTTP*")`
   - **Processor definition**:
   ```text
   parse content, "IPADDR:client_ip SPACE '-' SPACE LD:user SPACE '[' LD:log_time ']' SPACE '\"' LD:method SPACE LD:path SPACE LD:protocol '\"' SPACE INT:status_code SPACE INT:bytes"
   ```

#### Step 4: Test with Sample Data
1. Enter sample log:
   ```json
   {"content": "192.168.1.100 - - [12/Dec/2024:10:30:45 +0000] \"GET /api/users HTTP/1.1\" 200 1234"}
   ```
2. Click **Run sample data**
3. Verify extracted fields

#### Step 5: Save Pipeline
Click **Save** to store the configuration.

---

<a id="configuring-processors"></a>
## Configuring Processors
### DQL Processor Examples

The DQL processor is the most flexible. Here are common patterns:

#### Add Static Fields
```text
fieldsAdd environment = "production"
| fieldsAdd application = "web-frontend"
```

#### Add Conditional Fields
```text
fieldsAdd severity = if(in(loglevel, {"ERROR", "SEVERE", "CRITICAL", "ALERT", "FATAL", "EMERGENCY"}), "critical", 
                     else: if(loglevel == "WARN", "warning", 
                     else: "normal"))
```

#### Parse with DPL Pattern
```text
parse content, "LD? 'userId=' LD:user_id ','"
```

Start the pattern with `LD?` unless the field always begins with your literal — `parse` anchors at the start of the field and returns null otherwise.

#### Remove Sensitive Fields
```text
fieldsRemove password, secret_key, api_token
```

#### Rename Fields for Standardization
```text
fieldsRename standardized_name = old_field_name
```

### Drop Processor Examples

Drop processors remove records matching conditions:

| Matching Condition | Effect |
|---------------------|--------|
| `loglevel == "DEBUG"` | Drop all debug logs |
| `matchesValue(content, "*healthz*") AND NOT (status == "ERROR")` | Drop health check logs |
| `matchesValue(content, "*/metrics*") AND NOT (status == "ERROR")` | Drop Prometheus scrapes |
| `loglevel == "TRACE"` | Drop trace-level logs |

> Matchers accept `matchesValue` (with `*` wildcards, any substring) and `matchesPhrase` (whole tokens); `contains()` is not enabled in a matching condition.

### Technology Bundle Processor

For common formats, add a **Technology bundle** processor instead of writing the pattern yourself. It *"matches records for the selected technology and processes them according to predefined context-sensitive processing statements."* The fields each bundle adds are defined by the bundle — run its preview on a sample record before you depend on them downstream.

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — processor table, *Technology bundle*.</sub>

---

<a id="setting-up-dynamic-routing"></a>
## Setting Up Dynamic Routing
Dynamic routing sends data to specific pipelines based on matching conditions.

### Routing Configuration Steps

1. Go to **Dynamic routing** tab
2. Click **+ Dynamic route**
3. Configure:
   - **Name**: Descriptive route name
   - **Matching condition**: When to use this route
   - **Pipeline**: Target pipeline

### Matching Condition Examples

| Condition | Routes To |
|-----------|----------|
| `log.source == "nginx"` | nginx-logs pipeline |
| `k8s.namespace.name == "production"` | prod-logs pipeline |
| `matchesPhrase(content, "payment")` | payment-logs pipeline |
| `dt.openpipeline.source == "/api/v2/logs/ingest"` | api-ingested pipeline |
| `host.name == "web-server-01"` | specific host pipeline |

### Route Evaluation Order

![Dynamic Routing Flow](images/dynamic-routing.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Condition | Result |
|------|-----------|--------|
| 1 | Route 1 matches? | → Pipeline A (if yes) |
| 2 | Route 2 matches? | → Pipeline B (if yes) |
| 3 | No match | → Default route (the Classic pipeline for logs and business events where it is available; otherwise the default pipeline) |

Key: Routes are evaluated in order. First match wins.
-->

> 💡 **Tip:** Routes are evaluated in order. Place more specific routes first, general routes last.

---

<a id="testing-your-configuration"></a>
## Testing Your Configuration
### Using Sample Data in UI

Every processor supports sample data testing:

1. Enter JSON sample in **Sample data** field
2. Click **Run sample data**
3. Review output in preview panel
4. Adjust processor definition as needed

### Sample Data Format

```json
{
  "content": "Your log message here",
  "log.source": "your-source",
  "timestamp": "2024-12-12T10:30:00Z",
  "k8s.namespace.name": "production"
}
```

### Testing via API

Send test logs to validate end-to-end:

```bash
curl -i -X POST \
  "https://{your-environment}.live.dynatrace.com/api/v2/logs/ingest" \
  -H "Content-Type: application/json" \
  -H "Authorization: Api-Token {your-token}" \
  -d '{"content":"Test log message","log.source":"test-source"}'
```

Response `204` indicates successful ingestion.

---

<a id="configuration-best-practices"></a>
## Configuration Best Practices
### Pipeline Design Principles

| Principle | Recommendation |
|-----------|----------------|
| **Single Purpose** | One pipeline per use case (not one mega-pipeline) |
| **Specific Routing** | Use precise matching conditions |
| **Security First** | Add masking processors early in the chain |
| **Drop Early** | Remove unwanted data before processing |
| **Test Thoroughly** | Validate every processor with sample data |

### Processor Ordering

Within the **Processing stage**, order processors logically:

```text
1. Masking      → Protect sensitive data first
2. Drop         → Remove unwanted records
3. Parse        → Extract structured fields
4. Enrich       → Add context fields
5. Transform    → Compute derived values
```

Everything else — Smartscape, permission, cost allocation, bucket assignment, and metric/event extraction — runs in later stages whose order is fixed by the platform (see OPMIG-02 § Understanding Processing Order).

### Naming Conventions

| Type | Convention | Example |
|------|------------|----------|
| Pipeline | `{source}-{purpose}` | `nginx-access-logs` |
| Processor | `{action}-{target}` | `parse-request-line` |
| Route | `route-to-{pipeline}` | `route-to-nginx-logs` |

### Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| Overly broad routing | Too many logs hit pipeline | Use specific conditions |
| No masking | Sensitive data stored | Add masking before processing |
| Complex conditions | Hard to maintain | Break into multiple pipelines |
| Untested patterns | Parsing fails on real data | Always test with samples |
| Assuming unmatched data is lost | It is not — the default route still stores it: through the classic pipeline with your classic processing rules applied (logs and business events, some environments created before September 2026), otherwise through the default pipeline | Watch default-route volume with the query below and add routes for what lands there |

---

<a id="verifying-pipeline-processing"></a>
## Verifying Pipeline Processing
After configuring pipelines, verify they're working correctly with these queries.

```dql
// Verify logs are being processed by your new pipeline
// dt.openpipeline.pipelines holds pipeline IDs (logs:pipeline_<name>_<n>), not display names.
// Replace 'your-pipeline-id' with your pipeline's ID; the routing-distribution query below lists them.
fetch logs, from: now() - 1h
| filter contains(toString(dt.openpipeline.pipelines), "your-pipeline-id")
| summarize {processed_count = count()}
| fieldsAdd status = if(processed_count > 0, "✅ Pipeline is processing logs", else: "⚠️ No logs processed yet")
```

```dql
// Check routing distribution across all pipelines
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {record_count = count()}, by: {dt.openpipeline.pipelines}
| sort record_count desc
```

```dql
// Level detection rate: loglevel is set from status/severity/level keys at ingest, before your processors run — it is not a parse-success check
// Check for a specific field that should be parsed: replace your_parsed_field with a field your parse processor writes
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| filter isNotNull(dt.openpipeline.pipelines)
| summarize {
    total = count(),
    with_loglevel = countIf(loglevel != "NONE"),
    parsed_field = countIf(isNotNull(your_parsed_field))
  }, by: {dt.openpipeline.pipelines}
| fieldsAdd level_detected_rate = round((toDouble(with_loglevel) / toDouble(total)) * 100, decimals: 1)
```

```dql
// Sample recent logs from your pipeline to inspect parsed fields
// Replace 'your-pipeline-id' with the pipeline ID (logs:pipeline_<name>_<n>), not its display name
fetch logs, from: now() - 1h
| filter contains(toString(dt.openpipeline.pipelines), "your-pipeline-id")
| limit 10
```

```dql
// Check logs taking the default route (may need routing)
// For logs, the default route is the classic pipeline (pipeline id "logs:default") where it exists — not on accounts created from September 2026.
// dt.openpipeline.pipelines is an array, so use in(), never ==.
fetch logs, from: now() - 1h
| filter in(dt.openpipeline.pipelines, "logs:default")
| summarize {unrouted = count()}, by: {log.source}
| sort unrouted desc
| limit 20
```

```dql
// Monitor pipeline processing over time
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before makeTimeseries (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter isNotNull(dt.openpipeline.pipelines)
| makeTimeseries {record_count = count(default: 0)}, by: {dt.openpipeline.pipelines}, interval: 1h
```

```dql
// Verify bucket routing is working
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| filter isNotNull(dt.openpipeline.pipelines)
| summarize {record_count = count()}, by: {dt.openpipeline.pipelines, dt.system.bucket}
| sort record_count desc
```

---

<a id="complete-pipeline-example"></a>
## Complete Pipeline Example
Here's a complete example of a production pipeline configuration:

### Pipeline: `payment-service-logs`

**Routing Condition:**
```text
k8s.namespace.name == "payments" OR log.source == "payment-service"
```

**Processors (in order):**

1. **Mask Credit Cards** (DQL)
   - Matching: `true` — run the mask on every record. A `matchesPhrase(content, "card")` matcher skips `cardNumber=…` and `creditcard: …` lines, because *"If the query ends with a word character, the succeeding character must be a non-word character."* ([DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline))
   - Definition: `fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "****-****-****-****") | fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "****-****-****-****")` — `replacePattern` takes a DPL pattern, not a regular expression. The `!<<` / `!>>` bounds stop `CREDITCARD` matching digit runs inside UUIDs, which it otherwise rewrites. The second statement masks a number right after a URL-encoded character (`card%3D4111…`), which the bounds alone leave in clear (OPMIG-08)

2. **Drop Health Checks** (Drop)
   - Matching: `(matchesValue(content, "*/health*") OR matchesValue(content, "*/ready*")) AND NOT (status == "ERROR")`

3. **Parse Payment Logs** (DQL)
   - Matching: `matchesValue(content, "*transaction*")`
   - Definition: `parse content, "LD? 'transaction_id=' LD:transaction_id ',' SPACE? 'amount=' DOUBLE:amount ',' SPACE? 'status=' NSPACE:payment_status"`

4. **Add Environment Tag** (DQL)
   - Matching: (none - applies to all)
   - Definition: `fieldsAdd service = "payment-service", criticality = "high"`

**Metric Extraction:**
- Name: `payment_amount_by_status`
- Field: `amount`
- Dimensions: `payment_status`

**Storage:**
- Bucket: `financial_logs` (365+ days retention — PCI DSS Requirement 10.5.1: at least 12 months)

---

## Next Steps

Now that you can create and configure pipelines, continue with:

| Notebook | Focus Area |
|----------|------------|
| **OPMIG-05** | Routing & Bucket Management |
| **OPMIG-06** | Processing, Parsing & Transformation |
| **OPMIG-07** | Metric & Event Extraction |
| **OPMIG-08** | Security, Masking & Compliance |

---

## References

- [Configure Processing Pipeline](https://docs.dynatrace.com/latest/ingest/openpipeline/get-started/configure-pipeline)
- [Processing Examples](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples)
- [DQL Functions in OpenPipeline](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/openpipeline-dql-functions)
- [Dynatrace Pattern Language](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
