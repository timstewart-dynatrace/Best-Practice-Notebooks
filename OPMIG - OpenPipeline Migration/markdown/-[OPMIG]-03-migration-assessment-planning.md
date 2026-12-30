# OPMIG-03: OpenPipeline Migration Guide: Part 3

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 3 of 10 | **Created:** December 2025 | **Last Updated:** 12/30/2026

## Migration Assessment & Planning
---

## Table of Contents

1. [Discovery: Current Data Landscape](#discovery-current-data-landscape)
2. [Using the Dynatrace MCP Server for Discovery](#using-davis-copilot-for-discovery)
3. [Volume Analysis](#volume-analysis)
4. [Source Inventory](#source-inventory)
5. [Parsing Requirements Analysis](#parsing-requirements-analysis)
6. [Cost Optimization Opportunities](#cost-optimization-opportunities)
7. [Migration Priority Scoring Matrix](#migration-priority-scoring-matrix)
8. [Defining Migration Waves](#defining-migration-waves)
9. [Security & Compliance Assessment](#security-compliance-assessment)
10. [Migration Priority Matrix](#migration-priority-matrix)
11. [Planning Your Migration](#planning-your-migration)
12. [Assessment Summary Export](#assessment-summary-export)

---

## Learning Objectives

By the end of this notebook, you will:

- ✅ Discover and analyze your current data landscape
- ✅ **Use the Dynatrace MCP server (or Dynatrace Assist) for discovery**
- ✅ Assess parsing requirements and coverage
- ✅ Identify cost optimization opportunities
- ✅ Detect sensitive data requiring masking
- ✅ **Prioritize sources using scoring matrix**
- ✅ **Create data-driven migration waves**
- ✅ Generate comprehensive source inventory

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail and existing log ingestion — OpenPipeline runs in the SaaS environment; Managed is not covered by this series |
| **API Access** | `storage:logs:read`, `storage:spans:read` and `storage:metrics:read`, with `storage:buckets:read`, for the DQL queries |
| **Existing Logs** | At least 7 days of classic log data for assessment queries |
| **Knowledge** | OPMIG-01 and OPMIG-02 concepts |

> <sub>**Sources:** [Permissions in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup/assign-permissions-in-grail) — *"Besides granting access to buckets, you also need to configure table permissions."*; table rows *"logs storage:logs:read fetch"*, *"spans storage:spans:read fetch"* and *"metrics storage:metrics:read timeseries"*.</sub>

---

<a id="discovery-current-data-landscape"></a>
## Discovery: Current Data Landscape
Start by understanding what data you're currently ingesting and how it's being processed.

> **Scan limit on 7-day `fetch logs` queries.** `fetch` stops reading at a scan limit on uncompressed data: *"The optional scanLimitGBytes parameter controls the amount of uncompressed data to be read by the fetch stage."* and *"The default value is 500GB unless specified otherwise."* ([Data source commands (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/data-source-commands)). Scanned bytes are not ingested bytes: on the validation tenant (12/08/2026) one 7-day `fetch logs` cell scanned about 377 GB, and the same query over 24 hours about 54 GB. To check your tenant, run a cell over `from: now() - 24h` and read its scanned bytes. Above roughly 70 GB (500 GB ÷ 7), the 7-day cells in this notebook (and their `daily_avg` figures) undercount. There, run each cell over `from: now() - 24h` and drop any `/ 7` divisor (the 24-hour count is already the daily figure). For total volume, read the OpenPipeline routing metric (`dt.sfm.openpipeline.routing.records`), which scans no raw logs but has no `log.source`, host or log-level dimension.

---

<a id="using-davis-copilot-for-discovery"></a>
## Using the Dynatrace MCP Server for Discovery
The Dynatrace MCP server lets an AI agent you already use, such as an IDE assistant, call Dynatrace tools. You can use it to explore your log sources in natural language. **Dynatrace Assist** is a different product: the chat inside Dynatrace. You can ask it the same questions, without setting up a server.

### MCP Server Tools

Tool names differ between Dynatrace MCP server versions. The names below are the ones the tenant-hosted Dynatrace MCP server exposed on 09/28/2026 — check your own server's tool list.

| Tool | Purpose | Example Use Case |
|------|---------|------------------|
| **ask-dynatrace-docs** | Ask a Dynatrace documentation question | "How does OpenPipeline dynamic routing work?" |
| **create-dql** | Natural language → DQL | "Show me error logs from the last week" |
| **explain-dql** | Explain complex queries | Understand existing queries |
| **execute-dql** | Run queries against tenant (a syntax error is reported in the response) | Get real data |

### Example: Discovery with an AI Agent

**Question to your agent:**
```text
"What are the top 10 log sources by volume in the last 7 days?"
```

**Generated DQL:**
```dql
fetch logs, from: now() - 7d
| summarize {log_count = count()}, by: {log.source}
| sort log_count desc
| limit 10
```

**Question to your agent:**
```text
"Show me logs that might contain credit card numbers"
```

**Generated DQL:**
```dql
// Security pattern detection - look for potential credit card or payment data
fetch logs, from: now() - 1h
| filter contains(toString(content), "card") OR contains(toString(content), "payment") OR contains(toString(content), "credit")
| summarize {count = count()}, by: {log.source}
| sort count desc
```

### Benefits of MCP-Assisted Discovery

| Benefit | Description |
|---------|-------------|
| **Natural Language** | No need to know DQL syntax |
| **Real Data** | Execute against live tenant — a syntax error comes back in the response, so read it before reading the row count |
| **Explanation** | Understand complex patterns |
| **Faster Discovery** | Iterate quickly on queries |

> 💡 **Tip:** Work iteratively. Ask initial questions, review results, then refine your questions based on what you discover.

### Discovery Workflow with MCP

1. **Ask** in natural language — *"What log sources exist?"*
2. **Generate DQL** with `create-dql` — e.g. `fetch logs | summarize …`
3. **Execute** with `execute-dql` — read the whole response: a syntax error comes back as an error, not as zero rows
4. **Analyze results** — identify patterns and volumes
5. **Refine** — ask follow-up questions and repeat

> <sub>**Sources:** [Dynatrace MCP server (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-mcp) — *"can then make use of the MCP server and its tools to execute a series of calls when fulfilling a user request"*; [Dynatrace Assist (DT docs)](https://docs.dynatrace.com/latest/intelligence/chat-with-dynatrace-assist) — *"Dynatrace Assist allows you to chat with Dynatrace Intelligence"*</sub>

---

```dql
// Overall data volume summary by data type
// Understand the scale of your migration
fetch logs, from: now() - 7d
| summarize {log_count = count()}
| fieldsAdd data_type = "logs", daily_avg = log_count / 7
```

```dql
// Compare logs still processed by the classic pipeline vs OpenPipeline
// Identifies migration progress. Classic records carry the pipeline id "logs:default";
// dt.openpipeline.source and dt.openpipeline.pipelines are populated for BOTH paths,
// so isNotNull() on either field cannot tell them apart.
fetch logs, from: now() - 7d
| fieldsAdd processing_type = if(in(dt.openpipeline.pipelines, "logs:default"), "Classic pipeline", else: "OpenPipeline")
| summarize {record_count = count()}, by: {processing_type}
| fieldsAdd daily_avg = record_count / 7
| sort record_count desc
```

```dql
// Breakdown by OpenPipeline source type
// Shows which ingestion methods are being used
fetch logs, from: now() - 7d
| summarize {record_count = count()}, by: {dt.openpipeline.source}
| fieldsAdd daily_avg = round(record_count / 7, decimals: 0)
| sort record_count desc
```

```dql
// Check span ingestion landscape (OpenPipeline handles spans too!)
fetch spans, from: now() - 7d
| summarize {span_count = count()}, by: {dt.openpipeline.source}
| fieldsAdd daily_avg = round(span_count / 7, decimals: 0)
| sort span_count desc
```

---

<a id="volume-analysis"></a>
## Volume Analysis
Understanding volume patterns helps you prioritize migration and plan for cost optimization.

```dql
// Daily log volume trend
// Identify growth patterns and peak days
// Reads OpenPipeline self-monitoring (log records routed per day), so no raw logs are scanned.
// fetch logs over 30 days stops at the default 500 GB scan limit and leaves the oldest days empty.
timeseries daily_records = sum(dt.sfm.openpipeline.routing.records, default: 0), from: now() - 30d, interval: 24h,
  filter: { configuration == "logs" }
```

```dql
// Hourly volume pattern (typical day)
// Understand when peak ingestion occurs.
// getHour() uses the query timezone (UTC when run through the API) unless you pass one —
// set timezone: to the zone your operations team works in.
fetch logs, from: now() - 7d
| fieldsAdd hour_of_day = getHour(timestamp, timezone: "UTC")
| summarize {avg_hourly = count() / 7}, by: {hour_of_day}
| sort hour_of_day asc
```

```dql
// Volume by log source - TOP 25
// Identify highest volume sources for prioritization
fetch logs, from: now() - 7d
| summarize {record_count = count()}, by: {log.source}
| sort record_count desc
| limit 25
| fieldsAdd daily_avg = round(record_count / 7, decimals: 0)
```

```dql
// Volume by host entity
// Identify which hosts generate the most logs
fetch logs, from: now() - 7d
| filter isNotNull(dt.entity.host)
| summarize {record_count = count()}, by: {dt.entity.host}
| sort record_count desc
| limit 20
| fieldsAdd daily_avg = round(record_count / 7, decimals: 0)
```

```dql
// Volume by Kubernetes namespace (if applicable)
fetch logs, from: now() - 7d
| filter isNotNull(k8s.namespace.name)
| summarize {record_count = count()}, by: {k8s.namespace.name}
| sort record_count desc
| limit 20
| fieldsAdd daily_avg = round(record_count / 7, decimals: 0)
```

---

<a id="source-inventory"></a>
## Source Inventory
Create a comprehensive inventory of log sources for migration planning.

```dql
// Complete log source inventory with characteristics
fetch logs, from: now() - 7d
| summarize {
    total_records = count(),
    unique_hosts = countDistinct(dt.entity.host),
    has_loglevel = countIf(loglevel != "NONE"),
    error_count = countIf(loglevel == "ERROR" OR status == "ERROR")
  }, by: {log.source}
| fieldsAdd parsing_coverage = round((toDouble(has_loglevel) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd error_rate = round((toDouble(error_count) / toDouble(total_records)) * 100, decimals: 2)
| sort total_records desc
| limit 30
```

```dql
// Log sources by ingestion method
// Map sources to their OpenPipeline ingestion type
fetch logs, from: now() - 7d
| summarize {record_count = count()}, by: {log.source, dt.openpipeline.source}
| sort record_count desc
| limit 50
```

```dql
// Log sources by current pipeline assignment
// Identify which sources already have custom pipelines
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 7d
| summarize {record_count = count()}, by: {log.source, dt.openpipeline.pipelines}
| sort record_count desc
| limit 50
```

```dql
// Log sources by bucket
// Shows current storage distribution
fetch logs, from: now() - 7d
| summarize {record_count = count()}, by: {log.source, dt.system.bucket}
| sort record_count desc
| limit 50
```

---

<a id="parsing-requirements-analysis"></a>
## Parsing Requirements Analysis
Identify which log sources need parsing pipelines to extract structured data.

```dql
// Overall parsing coverage assessment
// What percentage of logs have a detected log level?
// loglevel and status are never null: a record with no detected level reads NONE
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    with_loglevel = countIf(loglevel != "NONE")
  }
| fieldsAdd loglevel_coverage = round((toDouble(with_loglevel) / toDouble(total)) * 100, decimals: 1)
```

```dql
// Sources with low parsing coverage (need custom parsing)
// These sources should be prioritized for parsing pipelines
fetch logs, from: now() - 7d
| summarize {
    total_records = count(),
    parsed = countIf(loglevel != "NONE")
  }, by: {log.source}
| filter total_records > 1000
| fieldsAdd parsing_pct = round((toDouble(parsed) / toDouble(total_records)) * 100, decimals: 1)
| filter parsing_pct < 50
| sort total_records desc
| limit 25
```

```dql
// Sample unparsed log content for pattern analysis
// Review these to design parsing rules
fetch logs, from: now() - 1h
| filter loglevel == "NONE"
| fields timestamp, log.source, content
| limit 50
```

```dql
// Identify JSON logs that could benefit from JSON parsing
// JSON logs can be automatically parsed in OpenPipeline
fetch logs, from: now() - 1h
| filter startsWith(toString(content), "{")
| summarize {json_logs = count()}, by: {log.source}
| sort json_logs desc
| limit 20
```

```dql
// Sample JSON logs for structure analysis
fetch logs, from: now() - 1h
| filter startsWith(toString(content), "{")
| fields timestamp, log.source, content
| limit 20
```

---

<a id="cost-optimization-opportunities"></a>
## Cost Optimization Opportunities
Identify logs that can be dropped or routed to shorter retention buckets to reduce costs.

```dql
// Debug log volume - prime candidates for dropping
fetch logs, from: now() - 7d
| summarize {
    total = count(),
    debug_logs = countIf(loglevel == "DEBUG"),
    trace_logs = countIf(loglevel == "TRACE")
  }
| fieldsAdd debug_pct = round((toDouble(debug_logs) / toDouble(total)) * 100, decimals: 2)
| fieldsAdd trace_pct = round((toDouble(trace_logs) / toDouble(total)) * 100, decimals: 2)
| fieldsAdd droppable_pct = round((toDouble(debug_logs + trace_logs) / toDouble(total)) * 100, decimals: 2)
```

```dql
// Health check and metrics endpoint logs - often droppable
// Match probe words, not fragments: bare "ready" and "alive" also match "already"
// and "keep-alive". Inspect sample lines before turning any term into a drop rule.
// "liveness" also matches OneAgent log-analytics debug lines that name a container's
// /liveness-probe/ log path, which are not probe traffic (27,113 of 44,389 "liveness"
// lines in 24 h on the validation tenant, 12/03/2026); real probes hit paths like /_healthz.
fetch logs, from: now() - 7d
| summarize {
    total = count(),
    health_checks = countIf(contains(toString(content), "health") OR contains(toString(content), "healthz")),
    readiness = countIf(contains(toString(content), "readiness")),
    liveness = countIf(contains(toString(content), "liveness")),
    metrics = countIf(contains(toString(content), "/metrics") OR contains(toString(content), "/prometheus")),
    // one countIf, so a record matching two conditions is counted once
    droppable = countIf(contains(toString(content), "health") OR contains(toString(content), "readiness") OR contains(toString(content), "liveness") OR contains(toString(content), "/metrics") OR contains(toString(content), "/prometheus"))
  }
| fieldsAdd droppable_pct = round((toDouble(droppable) / toDouble(total)) * 100, decimals: 2)
```

```dql
// Log level distribution by source
// Identify sources with high debug/trace output
fetch logs, from: now() - 7d
| filter loglevel != "NONE"
| summarize {record_count = count()}, by: {log.source, loglevel}
| sort log.source asc, record_count desc
```

```dql
// Highly repetitive log patterns (noise candidates)
// Find logs with same content appearing many times
fetch logs, from: now() - 1h
| summarize {occurrences = count()}, by: {content}
| filter occurrences > 100
| sort occurrences desc
| limit 25
```

```dql
// Estimate how many records you could stop storing by dropping debug/noise
// Dropped logs still count for Ingest & Process on DPS; they generate no Retain consumption
fetch logs, from: now() - 7d
| summarize {
    total = count(),
    droppable_debug = countIf(loglevel == "DEBUG" OR loglevel == "TRACE"),
    droppable_health = countIf(contains(toString(content), "health") OR contains(toString(content), "/metrics")),
    info_logs = countIf(loglevel == "INFO"),
    // one countIf, so a record matching two conditions is counted once
    potential_drops = countIf(loglevel == "DEBUG" OR loglevel == "TRACE" OR contains(toString(content), "health") OR contains(toString(content), "/metrics"))
  }, by: {log.source}
| fieldsAdd drop_pct = round((toDouble(potential_drops) / toDouble(total)) * 100, decimals: 1)
| filter potential_drops > 100
| sort potential_drops desc
| limit 25
```

<a id="migration-priority-scoring-matrix"></a>
## Migration Priority Scoring Matrix
Use this data-driven approach to prioritize which log sources to migrate first.

> **Droppable volume is not the same as cost saved.** On DPS, dropped logs still count for Ingest & Process. They aren't stored, so they generate no Retain or Retain with Included Queries consumption.
>
> <sub>**Sources:** [Log Analytics DPS consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"Ingest & Process is billed on the raw volume sent to Dynatrace, before enrichment and transformation, so logs you filter out or drop during processing still count."*, *"Dropped logs are not stored, so they don't generate Retain or Retain with Included Queries consumption."*</sub>

### Scoring Factors

| Factor | Weight | High Score (5) | Low Score (1) |
|--------|--------|----------------|---------------|
| **Volume** | 25% | >1M logs/day | <10K logs/day |
| **Droppable Volume** | 25% | >50% droppable | <5% droppable |
| **Security Risk** | 25% | Contains PII/PHI | No sensitive data |
| **Parsing Complexity** | 10% | JSON/simple format | Complex multi-format |
| **Business Criticality** | 15% | Production core services | Dev/test environments |

### Calculating Priority Score

```text
Priority Score = 
  (Volume Score × 0.25) +
  (Droppable Volume Score × 0.25) +
  (Security Risk Score × 0.25) +
  (Parsing Complexity Score × 0.10) +
  (Business Criticality Score × 0.15)
  
Range: 1.0 (lowest) to 5.0 (highest)
```

### Priority Tiers

| Score Range | Tier | Action |
|-------------|------|--------|
| **≥ 4.0** | 🔴 Critical | Wave 1 - Migrate immediately |
| **≥ 3.0 and < 4.0** | 🟠 High | Wave 2 - Migrate within 2 weeks |
| **≥ 2.0 and < 3.0** | 🟡 Medium | Wave 3 - Migrate within 1 month |
| **< 2.0** | 🟢 Low | Wave 4 - Migrate when convenient |

### Example: E-Commerce Logs

**Source:** `payment-service`

| Factor | Score | Justification |
|--------|-------|---------------|
| Volume | 5 | 2M logs/day |
| Droppable Volume | 4 | 60% debug logs droppable |
| Security Risk | 5 | Contains credit card numbers |
| Parsing | 4 | JSON format (easy) |
| Criticality | 5 | Core payment processing |

**Priority Score:** 
```text
(5 × 0.25) + (4 × 0.25) + (5 × 0.25) + (4 × 0.10) + (5 × 0.15) = 4.65
```

**Result:** 🔴 **Wave 1 - Critical Priority**

### Example: Development Logs

**Source:** `dev-test-service`

| Factor | Score | Justification |
|--------|-------|---------------|
| Volume | 2 | 50K logs/day |
| Droppable Volume | 3 | 30% debug logs |
| Security Risk | 1 | No sensitive data |
| Parsing | 3 | Moderate complexity |
| Criticality | 1 | Non-production |

**Priority Score:**
```text
(2 × 0.25) + (3 × 0.25) + (1 × 0.25) + (3 × 0.10) + (1 × 0.15) = 1.95
```

**Result:** 🟢 **Wave 4 - Low Priority**

---

<a id="defining-migration-waves"></a>
## Defining Migration Waves
Organize your migration into manageable waves based on priority scores.

![OpenPipeline Migration Phases](images/migration-phases.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Phase | Focus | Activities | Notebooks |
|-------|-------|------------|-----------|
| Phase 1 | Assessment | Audit sources, identify PII, map requirements | OPMIG-01 → 03 |
| Phase 2 | Design | Pipeline structure, routing, masking patterns | OPMIG-01 → 03 |
| Phase 3 | Build | Create pipelines, add processors, configure buckets | OPMIG-04 → 08 |
| Phase 4 | Validate | Test parsing, verify masking, check routing | OPMIG-09 |
| Phase 5 | Operate | Monitor health, optimize costs, continuous tuning | OPMIG-09 |
-->

### Wave 1: Critical (Weeks 1-2)

**Criteria:**
- Priority score ≥ 4.0
- High security risk OR high business criticality
- Quick wins with significant impact

**Typical Sources:**
- Payment/financial transaction logs
- Authentication/authorization logs
- Production API gateways
- Customer-facing services

**Migration Activities:**
1. Configure masking for sensitive data
2. Set up high-retention buckets (90+ days)
3. Extract critical business metrics
4. Implement drop rules for noise
5. Validate thoroughly before cutover

### Wave 2: High Priority (Weeks 3-4)

**Criteria:**
- Priority score ≥ 3.0 and < 4.0
- High volume sources
- Large droppable volume

**Typical Sources:**
- High-volume application logs
- Microservices with debug logs
- Infrastructure logs (K8s, cloud)
- Database audit logs

**Migration Activities:**
1. Implement tiered bucket strategy
2. Configure aggressive drop rules
3. Extract SLI/SLO metrics
4. Parse for standard fields

### Wave 3: Medium Priority (Weeks 5-6)

**Criteria:**
- Priority score ≥ 2.0 and < 3.0
- Moderate volume
- Standard processing requirements

**Typical Sources:**
- Supporting microservices
- Batch processing logs
- Background workers
- Scheduled jobs

**Migration Activities:**
1. Use default bucket with standard retention
2. Basic parsing and enrichment
3. Standard drop rules

### Wave 4: Low Priority (Weeks 7+)

**Criteria:**
- Priority score < 2.0
- Low volume or non-critical
- Development/test environments

**Typical Sources:**
- Development environment logs
- Test automation logs
- Experimental services
- Legacy systems (soon to be retired)

**Migration Activities:**
1. Short retention buckets (7 days)
2. Minimal processing
3. May consider NOT migrating if retiring soon

### Wave Planning Template

The timelines and source counts below are an illustrative starting point, not a benchmark — size each wave from your own scoring results.

| Wave | Timeline | Sources | Expected Outcome |
|------|----------|---------|------------------|
| **Wave 1** | Week 1-2 | 5-10 critical sources | Security compliance, audit logs |
| **Wave 2** | Week 3-4 | 10-20 high-volume sources | Largest volume reductions (size them with the droppable-volume queries above) |
| **Wave 3** | Week 5-6 | 20-30 standard sources | Complete production migration |
| **Wave 4** | Week 7+ | Remaining sources | 100% migration complete |

### Risk Mitigation Per Wave

| Wave | Mitigation Strategy |
|------|---------------------|
| **Wave 1** | Extra validation, staged rollout, 24/7 monitoring |
| **Wave 2** | Standard validation, rollout groups, business hours monitoring |
| **Wave 3** | Standard process, batch rollout |
| **Wave 4** | Minimal ceremony, quick rollout |

---

```dql
// Generate priority scoring data for your log sources
// Use this data to calculate priority scores manually

fetch logs, from: now() - 7d
| summarize {
    // VOLUME FACTOR
    total_records = count(),
    daily_avg = count() / 7,
    
    // DROPPABLE VOLUME FACTOR
    debug_count = countIf(loglevel == "DEBUG"),
    trace_count = countIf(loglevel == "TRACE"),
    health_checks = countIf(contains(toString(content), "health") or contains(toString(content), "/ready")),
    // one countIf, so a record matching two conditions is counted once
    droppable = countIf(loglevel == "DEBUG" or loglevel == "TRACE" or contains(toString(content), "health") or contains(toString(content), "/ready")),
    
    // SECURITY FACTOR (indicators)
    potential_pii = countIf(
        contains(toString(content), "@") OR
        contains(toString(content), "card") OR
        contains(toString(content), "ssn") OR
        contains(toString(content), "password")
    ),
    
    // PARSING FACTOR
    parsed_records = countIf(loglevel != "NONE"),
    
    // ERROR RATE (criticality indicator)
    error_count = countIf(loglevel == "ERROR" or status == "ERROR"),
    
    unique_hosts = countDistinct(dt.entity.host)
  }, by: {log.source}
| filter total_records > 1000  // Only sources with meaningful volume
| fieldsAdd drop_pct = round((toDouble(droppable) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd parsing_pct = round((toDouble(parsed_records) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd error_rate = round((toDouble(error_count) / toDouble(total_records)) * 100, decimals: 2)
| fieldsAdd pii_pct = round((toDouble(potential_pii) / toDouble(total_records)) * 100, decimals: 2)
| sort total_records desc
| limit 50
```

---

<a id="security-compliance-assessment"></a>
## Security & Compliance Assessment
Identify logs containing sensitive data that needs masking before storage.

```dql
// Search for potential PII patterns
// CAUTION: Review results carefully for actual sensitive data
fetch logs, from: now() - 1h
| filter contains(toString(content), "email")
    OR contains(toString(content), "password")
    OR contains(toString(content), "credit")
    OR contains(toString(content), "ssn")
    OR contains(toString(content), "social security")
| summarize {potential_pii = count()}, by: {log.source}
| sort potential_pii desc
| limit 20
```

```dql
// Look for email patterns in logs
fetch logs, from: now() - 1h
| filter contains(toString(content), "@")
| summarize {email_patterns = count()}, by: {log.source}
| sort email_patterns desc
| limit 20
```

```dql
// Sample logs with potential sensitive data for review
// Review these to design masking rules
fetch logs, from: now() - 1h
| filter contains(toString(content), "email") OR contains(toString(content), "password")
| fields timestamp, log.source, content
| limit 25
```

```dql
// Look for IP addresses in logs (may need masking for GDPR)
// DPL IPADDR matches IPv4 and IPv6 addresses anywhere in the content, including at the end of a line
// Rough indicator: IPADDR also matches version strings such as 10.2.3.4 and a bare "::"
fetch logs, from: now() - 1h
| filter matchesPattern(content, "DATA? IPADDR DATA? EOS")
| summarize {logs_with_ip = count()}, by: {log.source}
| sort logs_with_ip desc
| limit 20
```

```dql
// Audit log sources - may need longer retention
fetch logs, from: now() - 7d
| filter contains(toString(log.source), "audit")
    OR contains(toString(content), "audit")
    OR contains(toString(content), "login")
    OR contains(toString(content), "authentication")
| summarize {audit_logs = count()}, by: {log.source}
| sort audit_logs desc
| limit 20
```

---

<a id="migration-priority-matrix"></a>
## Migration Priority Matrix
Based on your assessment, prioritize sources for migration using this framework:

Score each source with the weights and tiers in [Migration Priority Scoring Matrix](#migration-priority-scoring-matrix) (Volume 25%, Droppable Volume 25%, Security Risk 25%, Parsing Complexity 10%, Business Criticality 15%), then place it in a wave:

### Recommended Migration Waves

| Wave | Priority | Criteria | Examples |
|------|----------|----------|----------|
| **Wave 1** | 🔴 Critical | High volume + security risk | Payment logs, auth logs |
| **Wave 2** | 🟠 High | High volume + large droppable share | Debug-heavy apps, health checks |
| **Wave 3** | 🟡 Medium | Medium volume, standard processing | Application logs |
| **Wave 4** | 🟢 Low | Low volume, minimal processing | Development, test environments |

```dql
// Generate migration priority assessment by source
fetch logs, from: now() - 7d
| summarize {
    total_records = count(),
    debug_count = countIf(loglevel == "DEBUG"),
    error_count = countIf(loglevel == "ERROR" OR status == "ERROR"),
    has_parsing = countIf(loglevel != "NONE"),
    unique_hosts = countDistinct(dt.entity.host)
  }, by: {log.source}
| filter total_records > 1000
| fieldsAdd daily_avg = round(total_records / 7, decimals: 0)
| fieldsAdd drop_opportunity = round((toDouble(debug_count) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd parsing_coverage = round((toDouble(has_parsing) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd error_rate = round((toDouble(error_count) / toDouble(total_records)) * 100, decimals: 2)
| sort total_records desc
| limit 30
```

---

<a id="planning-your-migration"></a>
## Planning Your Migration
### Migration Checklist

Use this checklist to track your migration planning:

#### Discovery Phase ✓
- [ ] Inventoried all log sources
- [ ] Documented volume by source
- [ ] Identified OpenPipeline sources vs classic
- [ ] Analyzed current bucket distribution

#### Assessment Phase ✓
- [ ] Identified parsing requirements
- [ ] Measured droppable volume
- [ ] Found sources with sensitive data
- [ ] Assigned migration priorities

#### Planning Phase
- [ ] Defined migration waves
- [ ] Designed pipeline structure
- [ ] Planned routing rules
- [ ] Documented parsing patterns (DPL)
- [ ] Defined masking requirements
- [ ] Planned bucket strategy

#### Pre-Migration Testing
- [ ] Tested parsing patterns in DPL Architect
- [ ] Validated masking rules
- [ ] Tested routing conditions
- [ ] Verified metric extraction

### Pipeline Design Template

For each source being migrated, document:

| Aspect | Details |
|--------|----------|
| **Source Name** | (e.g., `nginx-access`) |
| **Volume** | (e.g., `500K/day`) |
| **Pipeline Name** | (e.g., `nginx-logs`) |
| **Routing Condition** | (e.g., `log.source == "nginx"`) |
| **Parsing Required?** | Yes/No |
| **Parse Pattern** | (DPL pattern) |
| **Masking Required?** | Yes/No |
| **Masking Rules** | (fields to mask) |
| **Drop Rules** | (conditions to drop) |
| **Metric Extraction** | (metrics to create) |
| **Target Bucket** | (bucket name) |
| **Retention** | (days) |

---

<a id="assessment-summary-export"></a>
## Assessment Summary Export
Run these queries to create a summary you can export and share with your team.

```dql
// Complete source inventory with all metrics
// Export this for migration planning documentation
fetch logs, from: now() - 7d
| summarize {
    total_records = count(),
    daily_avg = count() / 7,
    unique_hosts = countDistinct(dt.entity.host),
    debug_count = countIf(loglevel == "DEBUG"),
    error_count = countIf(loglevel == "ERROR" OR status == "ERROR"),
    parsed_count = countIf(loglevel != "NONE")
  }, by: {log.source, dt.openpipeline.source, dt.system.bucket}
| fieldsAdd parsing_pct = round((toDouble(parsed_count) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd drop_opportunity_pct = round((toDouble(debug_count) / toDouble(total_records)) * 100, decimals: 1)
| fieldsAdd error_rate_pct = round((toDouble(error_count) / toDouble(total_records)) * 100, decimals: 2)
| sort total_records desc
| limit 100
```

---

## Next Steps

With your assessment complete, continue with:

| Notebook | Focus Area |
|----------|------------|
| **OPMIG-04** | Pipeline Configuration Fundamentals |
| **OPMIG-05** | Routing & Bucket Management |
| **OPMIG-06** | Processing, Parsing & Transformation |
| **OPMIG-07** | Metric & Event Extraction |
| **OPMIG-08** | Security, Masking & Compliance |

---

## References

- [OpenPipeline Configuration Tutorial](https://docs.dynatrace.com/latest/ingest/openpipeline/get-started/configure-pipeline)
- [Log Management Limits](https://docs.dynatrace.com/latest/ingest/logs/lma-limits)
- [organize-data (DT docs)](https://docs.dynatrace.com/latest/operate/setup)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
