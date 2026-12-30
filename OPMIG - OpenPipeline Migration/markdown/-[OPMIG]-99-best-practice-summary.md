# OPMIG-99: Best Practice Summary

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 10 of 10 | **Created:** March 2026 | **Last Updated:** 12/30/2026

Recommended starting settings for migrating from classic logs to OpenPipeline. Each entry gives a concrete configuration to start from; adjust it to your environment.

---

## Table of Contents

1. [Migration Planning](#migration-planning)
2. [Pipeline Configuration](#pipeline-configuration)
3. [Routing Rules](#routing-rules)
4. [Bucket Strategy & Cost](#bucket-strategy-cost)
5. [Processing & Parsing](#processing-parsing)
6. [Metric Extraction (RED)](#metric-extraction-red)
7. [Security & Masking](#security-masking)
8. [Compliance](#compliance)
9. [Troubleshooting & Validation](#troubleshooting-validation)
10. [Data Limits & Constraints](#data-limits-constraints)
11. [DQL Cookbook](#dql-cookbook)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail and OpenPipeline access — Managed is not covered by this series |
| **Knowledge** | Completion of or familiarity with OPMIG-01 through OPMIG-09 |
| **Purpose** | This notebook serves as a reference card — no active environment required, except to run the DQL cells |
| **Permissions (DQL cells)** | `storage:logs:read` and `storage:buckets:read` (*"Required additionally to a table permission"*, [IAM policy reference (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="migration-planning"></a>
## 1. Migration Planning

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Inventory all log sources first | `fetch logs, from:-7d \| summarize n = count(), by:{log.source} \| sort n desc` | Critical |
| Score sources with weighted priority matrix | Volume 25%, Droppable Volume 25%, Security Risk 25%, Parsing Complexity 10%, Business Criticality 15% | Critical |
| Execute migration in 4 waves | Wave 1 (weeks 1-2): critical/security. Wave 2 (3-4): high-volume. Wave 3 (5-6): standard prod. Wave 4 (7+): dev/test | Critical |
| Keep same API endpoint | `/api/v2/logs/ingest` is unchanged — no client code changes. Field-name casing and data types differ after OpenPipeline processing, so review queries first (OPMIG-01 breaking changes): *"Update DQL queries and downstream consumers to use OpenPipeline field casing before rerouting data"* ([Upgrade from the classic pipeline (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-your-data-pipeline/migration-classic-pipeline)) | Recommended |
| Maintain `logs.ingest` token scope | Metric and event extraction run inside the pipeline and need no extra ingest scope; configuring pipelines needs `settings:objects:read` / `settings:objects:write` | Critical |
| Backup pipeline config before every change | Settings API: `GET /api/v2/settings/objects?schemaIds=builtin:openpipeline.logs.pipelines` (and `builtin:openpipeline.logs.routing`) — store timestamped JSON backups | Critical |

<a id="pipeline-configuration"></a>
## 2. Pipeline Configuration

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| One pipeline per use case | Name as `{source}-{purpose}` (e.g., `nginx-access-logs`) | Critical |
| Max 100 pipelines per scope | Consolidate with conditional processors if approaching limit | Recommended |
| Max 1,000 processors per pipeline (100 in a base pipeline) | Split into multiple pipelines if exceeded | Recommended |
| DQL processor script max 8,192 characters | Break into multiple processors if exceeded | Recommended |
| Processor order (Processing stage) | Masking → Drop → Parse → Enrich → Transform; bucket assignment and extraction are later, fixed stages | Critical |
| Name processors descriptively | `{action}-{target}` format (e.g., `mask-credit-cards`, `drop-debug-logs`) | Recommended |
| Test every processor with sample data | Use OpenPipeline UI "Sample data" field before saving | Critical |
| Watch the default route | Unmatched records take the default route — the classic pipeline (`logs:default`) for logs and business events where it exists (not on accounts created from September 2026), the view-only built-in default pipeline elsewhere. High volume there = missing routes. Classic processing *"will be deactivated in a future release"* ([Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines)) | Recommended |
| Max 5 pipelines extract per record | A record takes one route; a pipeline group adds its base pipelines. After 5, extraction stops but the record still persists | Recommended |

> <sub>**Sources:** [OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — per-configuration-scope and per-pipeline tables; *"You can extract data on a single record in a maximum of five different pipelines"*.</sub>

<a id="routing-rules"></a>
## 3. Routing Rules

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Specific routes before general routes | First match wins — compliance routes at highest priority | Critical |
| Max 100 routes per scope | Combine conditions with AND/OR to stay within limit | Recommended |
| Matching condition max 4,096 characters | Use broader patterns if exceeded | Recommended |
| Route by `log.source` for source-based routing | `log.source == "nginx"` for specific apps | Recommended |
| Route by `k8s.namespace.name` for environments | `prod` → 35-day bucket, `staging` → 14-day, `dev` → 7-day | Recommended |
| Do NOT route on post-Processing entity fields | `dt.entity.service`, the Kubernetes and cloud-application entity fields and `dt.source_entity` are added AFTER the Processing stage (full list on the limits page, OPMIG-02) | Critical |
| Monitor unrouted log volume | `filter in(dt.openpipeline.pipelines, "logs:default")` grouped by `log.source` — classic-pipeline records; `isNull()` never fires because classic records carry the field too | Critical |
| A record takes the first matching route, and Bucket assignment is first-match-only | Order routes and bucket-assignment processors most specific first, so compliance data reaches its high-retention bucket | Critical |

<a id="bucket-strategy-cost"></a>
## 4. Bucket Strategy & Cost

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| 3-tier bucket strategy (small/medium orgs) | `critical_logs` 90d (10-15%), `default_logs` 35d (60-70%), `ephemeral_logs` 7d (20-30%) | Critical |
| 5-tier bucket strategy (enterprise) | Add `compliance_logs` 365d (3-5%) and `security_logs` 180d (2-5%). HIPAA documentation needs six years: give it its own `phi_logs` bucket (2,190–2,555 days, OPMIG-05) | Critical |
| Bucket naming | `<environment>_<purpose>_logs` — 3–100 characters, starting with a letter; lowercase letters, digits, underscores and hyphens only; the name can't be changed later | Recommended |
| Drop DEBUG/TRACE before storage | Drop processor: `loglevel == "DEBUG" OR loglevel == "TRACE"` — reduction equals your DEBUG/TRACE share; measure it first (OPMIG-03) | Critical |
| Drop health check logs | `(matchesValue(content, "*/health*") OR matchesValue(content, "*/ready*") OR matchesValue(content, "*/metrics*")) AND NOT (status == "ERROR")` — measure the share first (`contains()` is not enabled in matchers) | Recommended |
| Extract metrics, then don't store the raw logs | Assign the raw logs **No storage assignment** — a Drop record processor runs before Metric extraction and would leave nothing to extract. 1M requests/day as logs = ~$140/mo; as metrics = ~$1/mo at placeholder rates (retained volume 17.5 GB → ~10 MB; the logs' Ingest & Process still applies) | Recommended |
| Staging/dev short retention | Staging: 14 days. Dev: 7 days. Storage for that data falls with retention (7 of 35 days ≈ 80% less) | Recommended |
| Review bucket strategy quarterly | Usage trends, retention validation, unused buckets, compliance audit | Recommended |

> <sub>**Sources:** [Organize data in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — *"It has to be between 3-100 characters long and has to start with a letter. The bucket name can only contain lowercase alphanumeric characters, underscores and hyphens. The bucket name can't be edited or changed at a later time."*</sub>

<a id="processing-parsing"></a>
## 5. Processing & Parsing

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Use a Technology bundle where one exists | Apache HTTP, Nginx, Syslog (RFC 3164/5424), Java (Log4j, Logback, …) bundles; there is no generic JSON bundle — use `jsonExtract` for JSON logs | Recommended |
| Apache/Nginx DPL pattern | `IPADDR:client_ip SPACE '-' SPACE LD:user SPACE '[' TIMESTAMP('dd/MMM/yyyy:HH:mm:ss Z'):log_time ']' SPACE '"' LD:method SPACE LD:request_path SPACE LD:protocol '"' SPACE INT:status_code SPACE INT:response_bytes` | Recommended |
| Java/Log4j DPL pattern | `TIMESTAMP('yyyy-MM-dd HH:mm:ss,SSS'):log_timestamp SPACE '[' LD:thread ']' SPACE LD:level SPACE LD:logger SPACE '-' SPACE DATA:message` | Recommended |
| Start key=value patterns with `LD?` | `parse` anchors at the start of the field: `LD? ('user='\|'userId='\|'user_id=') NSPACE:user_id` finds the key anywhere; without `LD?` it returns null unless the line begins with the key. `LD? IPADDR:ip` on a line beginning with the IP returns `92.168.1.100` (OPMIG-06) | Critical |
| Grok-to-DPL conversion | `%{IP}` → `IPADDR`, `%{INT}` → `INT`, `%{WORD}` → `WORD`, `%{GREEDYDATA}` → `DATA` (DATA stops at 4,096 characters by default; use `DATA{1,N}` for longer values) | Recommended |
| Test patterns in DPL Architect | `https://{env}.apps.dynatrace.com/ui/apps/dynatrace.dpl.architect` | Critical |
| Target >90% level detection rate | Query `countIf(loglevel != "NONE")/count()` per pipeline — investigate below 90%. `loglevel` is set at ingest, before your processors run, so this is not a parse-success check: confirm each parse processor's output field is non-null | Recommended |
| Normalize missing log levels | `if(contains(content, "[ERROR]"), "ERROR", else: ...)` for logs without `loglevel` | Recommended |

<a id="metric-extraction-red"></a>
## 6. Metric Extraction (RED)

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Rate metric | Counter: `log.api.request_rate` with dimensions `method`, `endpoint`, `status_category`, `service.name` | Recommended |
| Error metric | Counter: `log.api.request_errors` matching `isNotNull(path) AND (http.response.status_code >= 500 OR status == "ERROR")` — the same request records as the Rate counter, so the error rate is a share of requests, not of all log lines (log `status` is the severity group, so it also counts `SEVERE`, `CRITICAL` and `FATAL`) | Recommended |
| Duration metric | Value: `log.api.response_time_ms` with dimensions `service.name`, `endpoint`, `status_category` | Recommended |
| Metric naming convention | `<source>.<domain>.<metric>.<unit>` (e.g., `log.api.response_time_ms`) | Recommended |
| Max 5-7 dimensions per metric | Never use `user_id`, `request_id`, `session_id`, `client_ip` as dimensions | Critical |
| Keep cardinality below 10,000 series | Bucket high-cardinality fields (e.g., duration → fast/normal/slow) | Critical |
| Normalize API paths in dimensions | `/api/users/12345` → `/api/users/{id}` | Recommended |
| Data from a single record can be extracted in at most five different pipelines | Extraction stops on that record past the threshold; the record is still processed and stored | Recommended |

<a id="security-masking"></a>
## 7. Security & Masking

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Masking processors FIRST in the Processing stage | Sensitive data redacted before parsing, extraction and storage. Routing runs before any processor — keep PII out of routing conditions | Critical |
| Credit cards | Built-in `CREDITCARD` matcher, bounded: `!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]` → `[CC_REDACTED]`. Unbounded, it rewrites digit runs inside UUIDs. Add a second statement with `<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]`: the bounds alone leave `card%3D4111…` (URL-encoded) in clear | Critical |
| CVV codes | `<<(('cvv' \| 'CVV' \| 'Cvv' \| 'cvc' \| 'CVC') '2'? [^0-9A-Za-z]{1,5}) [0-9]+` → `[REDACTED]`, key kept. Matches `cvv=123`, `cvv: 123` and JSON `"credit_card_cvv":123` | Critical |
| Email addresses | `[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*` → `[EMAIL_REDACTED]` (no built-in `EMAIL` matcher exists) | Critical |
| IP addresses (GDPR) | Built-in `IPADDR` matcher, bounded: `!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]` → `[IP_REDACTED]`. Unbounded, it rewrites part of an ARN such as `us-east-1::`. Add `<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]` for URL-encoded text | Critical |
| SSNs | `!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]` → `[SSN_REDACTED]` (`INT` takes no `{n}` quantifier). Add `<<('%' [0-9A-Fa-f]{2}) [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]` for URL-encoded text | Critical |
| Bearer tokens | `'Bearer ' NSPACE` → `Bearer [TOKEN_REDACTED]` | Critical |
| API keys and tokens | `<<(('api_key' \| 'API_KEY' \| 'apiKey' \| 'apikey' \| 'APIKEY' \| 'token' \| 'TOKEN') ' '{0,2} [:=] ' '{0,2}) NSPACE` → `[REDACTED]`, plus a separate statement for JSON-quoted keys. DPL literals are case-sensitive; a trailing `LD` would erase the rest of the line | Critical |
| Passwords | `<<(('password' \| 'PASSWORD' \| 'Password' \| 'passwd' \| 'pwd') ' '{0,2} [:=] ' '{0,2}) NSPACE` → `[REDACTED]`; in URLs `'password=' [^& \t\r\n]+` (`\s` in a DPL class matches a literal `s`) | Critical |
| Remove always-sensitive fields | `fieldsRemove password, secret, api_key, token, authorization` | Recommended |
| Use descriptive placeholders | `[CC_REDACTED]`, `[EMAIL_REDACTED]`, `[PHI_REDACTED]` — enables audit counts by type | Recommended |
| Keep masking processors small and focused | One DQL processor per data family (cards + CVV, email, IP, secrets), first in the Processing stage, each with a narrow matching condition. OpenPipeline disables DQL processors that are too complex | Recommended |
| Validate masking weekly | `filter replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content` must return 0, and so must the same filter with the `%XX` card pattern — `matchesPhrase(content, "4111")` misses unbroken 16-digit numbers | Critical |
| Re-run the masking leak check after deploying | OpenPipeline disables DQL processors that are too complex; a disabled mask stores data unmasked | Critical |
| Handle masking failure as critical incident | Stop storing the exposed records, identify exposure window, restrict access via IAM, delete exposed records (Grail record deletion API) | Critical |

> <sub>**Sources:** [processing-stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"split complex logic across multiple processors with narrow definitions rather than combining it into one. OpenPipeline automatically disables DQL processors that are too complex."*</sub>

<a id="compliance"></a>
## 8. Compliance

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| PCI-DSS | Bucket `pci_payment_logs`, 365+ days (Requirement 10.5.1: at least 12 months), mask PANs/CVV, read access by IAM policy for payment team + security + auditors | Critical |
| SOC 2 | Bucket `soc2_audit_logs`, 365 days (no fixed SOC 2 period — match your audit window), security + auditors only. Buckets have no immutability setting | Critical |
| HIPAA | Bucket `hipaa_phi_logs`, 2,190–2,555 days (45 CFR §164.316(b)(2) requires 6 years for required documentation; 7 is a common rounding), mask patient IDs/SSNs/DOB/MRNs | Critical |
| GDPR | Bucket `eu_customer_logs`, the shortest retention its purpose allows (90 days is an example; set it per purpose), mask emails/IPs, support erasure requests | Critical |
| Compliance routes at highest priority | Regulatory data must never accidentally route to under-retained buckets | Critical |
| Annual compliance audit | Verify retention, masking, erasure procedures, encryption, access controls | Recommended |

<a id="troubleshooting-validation"></a>
## 9. Troubleshooting & Validation

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Post-migration validation checklist | All sources flowing, volumes match, no data loss, timestamps correct, routing correct, masking working, metrics generating | Critical |
| Monitor pipeline volume hourly | `makeTimeseries count(default: 0), by:{dt.openpipeline.pipelines}, interval:1h` — drops = routing failures | Recommended |
| Check log source health | `summarize last_seen = max(timestamp), by:{log.source}` — sources silent >30 min need investigation | Recommended |
| Split complex DQL processors | Several processors with narrow matching conditions, not one large one; keep groups of DPL alternatives small. OpenPipeline turns off DQL processors that are too complex | Recommended |
| Drop processors before parse processors | Dropped records are never parsed — the saving is your dropped share | Critical |
| Never drop ERROR/FATAL in production | Safeguard: append `AND NOT (status == "ERROR")` to every content- or source-based drop condition — e.g. `matchesValue(content, "*/health*") AND NOT (status == "ERROR")`. `status == "ERROR"` covers `ERROR`, `SEVERE`, `CRITICAL`, `ALERT`, `FATAL` and `EMERGENCY` | Critical |
| Test changes in staging first | Backup → deploy staging → validate → document → rollback plan → production | Critical |

> <sub>**Sources:** [Processing stage in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"split complex logic across multiple processors with narrow definitions rather than combining it into one"*, *"OpenPipeline automatically disables DQL processors that are too complex."*</sub>

<a id="data-limits-constraints"></a>
## 10. Data Limits & Constraints

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Max record size | Request payload max 10 MB per configuration scope; record max 16 MB after processing — exceeding = rejected/dropped | Critical |
| Timestamp window | Logs: 72h past for environments created in SaaS 1.348+, 24h for older ones (72h on request). Metrics, Davis events and security events: 1h past. Future timestamps >10 min are **adjusted**, not dropped (spans and user events excepted): to ingest time + 10 min per the OpenPipeline limits page; for logs, the log limits page says such entries *"have their timestamps set to the moment of ingestion"*. Don't rely on either exact value | Critical |
| Max fields per record | Logs: 5 levels of nested objects, 500 attributes per record, 32 KB per log attribute. 32 values per attribute | Recommended |
| Rate limits | Log Ingest API: no rate on its API page; retry a `429` with exponential backoff. OTLP: 1,000 req/min. Config API: 100 req/min (OTLP and Config API figures not on the limits page — verify) | Recommended |

> <sub>**Sources:** [Log Management and Analytics default limits (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-limits) — *Nested objects*: 5 levels; *Number of log attributes*: 500; *"Values per attribute 32 values The maximum number of individual values an attribute can contain"*; *"There is no ingestion limitation on log entries with future timestamps, but entries with timestamps further than 10 minutes into the future have their timestamps set to the moment of ingestion."*; [OpenPipeline limits (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/limits) — *"Metrics, extracted metrics, Davis events and Security events The ingest time minus 1 hour"*; *"If the timestamp is more than 10 minutes in the future, it's adjusted to the ingest server time plus 10 minutes."*; *"The request payload size maximum limit is 10 MB per configuration scope."*; [What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"The log ingestion pipeline now accepts log records with timestamps up to 72 hours in the past, extended from the previous 24-hour limit."*</sub>

---

<a id="dql-cookbook"></a>
## 11. DQL Cookbook

Reference queries consolidated from across the OPMIG series — copy / paste into your tenant for ad-hoc validation, monitoring, or troubleshooting. These were previously scattered through OPMIG-09 (Troubleshooting & Validation); they live here as a cookbook so the main notebook stays focused on teaching content.

### 11.1 Parsing Validation

Diagnostic queries for level detection and unparsed sources. Level detection happens at ingest, so to confirm a parse processor works, count its output field (**OPMIG-04** § Verifying Pipeline Processing).

```dql
// Level detection rate: loglevel is set from status/severity/level keys at ingest, before your processors run — it is not a parse-success check
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    with_loglevel = countIf(loglevel != "NONE"),
    without_loglevel = countIf(loglevel == "NONE")
  }, by: {dt.openpipeline.pipelines}
| fieldsAdd level_detected_rate = round((toDouble(with_loglevel) / toDouble(total)) * 100, decimals: 1)
| sort level_detected_rate asc
```

```dql
// Log level distribution (verify expected values)
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {loglevel}
| sort log_count desc
```

```dql
// Find log sources with low level detection rates (no level detected at ingest: a candidate for a parse rule)
// Level detection rate: loglevel is set from status/severity/level keys at ingest, before your processors run — it is not a parse-success check
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    level_detected = countIf(loglevel != "NONE")
  }, by: {log.source}
| fieldsAdd level_detected_rate = round((toDouble(level_detected) / toDouble(total)) * 100, decimals: 1)
| filter level_detected_rate < 90
| sort level_detected_rate asc
```

```dql
// Sample logs with no detected level from problematic sources
// Replace 'your-source' with source from previous query
fetch logs, from: now() - 1h
| filter log.source == "your-source"
| filter loglevel == "NONE"
| fields content
| limit 30
```

```dql
// Verify custom field extraction
// Add your expected custom fields here
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    with_request_id = countIf(isNotNull(request_id)),
    with_user_id = countIf(isNotNull(user_id)),
    with_order_id = countIf(isNotNull(order_id))
  }, by: {dt.openpipeline.pipelines}
```

### 11.2 Volume & Cost Validation

Verify post-migration data volumes match expectations and that drop processors are reducing volume as designed. Useful in the first week after cutover and as a recurring check.

```dql
// Daily log volume by bucket (cost impact)
fetch logs, from: now() - 7d
| fieldsAdd day = formatTimestamp(timestamp, format: "yyyy-MM-dd")
| summarize {log_count = count()}, by: {day, dt.system.bucket}
| sort day desc, log_count desc
```

```dql
// Volume trend - verify stable after migration
fetch logs, from: now() - 7d
| makeTimeseries {log_count = count(default: 0)}, interval: 1h
```

```dql
// Check if debug/trace logs are being dropped (cost savings)
fetch logs, from: now() - 24h
| filter loglevel == "DEBUG" OR loglevel == "TRACE"
| summarize {debug_trace_count = count()}
| fieldsAdd status = if(debug_trace_count == 0, 
    "✅ Debug/trace logs dropped as expected",
    else: "⚠️ Debug/trace logs still present - check drop processors")
```

```dql
// Volume by log level (should see mostly INFO/WARN/ERROR)
// percentage = share of all logs in the window, computed against the overall total
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {loglevel}
| summarize {total = sum(log_count), rows = collectArray(record(loglevel = loglevel, log_count = log_count))}
| expand rows
| fieldsAdd loglevel = rows[loglevel], log_count = rows[log_count]
| fieldsAdd percentage = round(toDouble(log_count) / toDouble(total) * 100, decimals: 1)
| fields loglevel, log_count, percentage
| sort log_count desc
```

```dql
// Top 10 highest volume sources
fetch logs, from: now() - 24h
| summarize {log_count = count()}, by: {log.source}
| sort log_count desc
| limit 10
```

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
