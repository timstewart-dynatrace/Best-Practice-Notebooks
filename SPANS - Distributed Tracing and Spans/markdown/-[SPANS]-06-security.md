# SPANS-06: Security Analysis with Spans

> **Series:** SPANS — Distributed Tracing and Spans | **Notebook:** 6 of 8 | **Created:** December 2025 | **Last Updated:** 12/23/2026

## Protecting Distributed Traces and Ensuring Compliance
This notebook demonstrates how to use span data for security analysis, audit for sensitive data exposure, and ensure compliance with regulations.

---

## Table of Contents

1. [Understanding Sensitive Data in Spans](#understanding-sensitive-data-in-spans)
2. [PII Audit Queries](#pii-audit-queries)
3. [HTTP Status Code Security Analysis](#http-status-code-security-analysis)
4. [Authentication Failure Detection](#authentication-failure-detection)
5. [Anomalous Traffic Patterns](#anomalous-traffic-patterns)
6. [Sensitive Endpoint Monitoring](#sensitive-endpoint-monitoring)
7. [OpenPipeline for Data Masking](#openpipeline-for-data-masking)
8. [Compliance Considerations](#compliance-considerations)
9. [Security Audit Queries](#security-audit-queries)
10. [Security Checklist](#security-checklist)

---


## Prerequisites

Before starting this notebook, ensure you have:

- ✅ Completed previous SPANS notebooks (01-05)
- ✅ Understanding of HTTP status codes and security concepts
- ✅ Access to span data containing HTTP attributes (`storage:spans:read`, plus `storage:buckets:read`)
- ✅ Familiarity with OpenPipeline basics

<a id="understanding-sensitive-data-in-spans"></a>
## 1. Understanding Sensitive Data in Spans
Distributed traces can inadvertently capture sensitive information:

![Span Security](images/06-span-security.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| PII in Spans: common exposure points (audit regularly) | OpenPipeline: data processing (configure before ingestion) | Access Control: protection layers (least privilege principle) |
|--------------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------|
| `url.path` / `url.query` / `url.full` | Mask sensitive fields | Bucket-level permissions |
| `db.query.text` with values | Drop specific attributes | Field-level restrictions (Grail fieldsets) |
| `span.name` with user IDs | Redact patterns (SSN, CC) | Data segments |
| Custom attributes | Hash identifiers | IAM policies |
| Error messages | Route to secure buckets | Audit logging |

PII audit query: fetch spans, from:-1h | filter contains(url.query, "email", caseSensitive: false) or contains(url.query, "password", caseSensitive: false) or contains(url.query, "token", caseSensitive: false)
-->

### Fields to Consider for Protection

| Field | Risk | Recommendation |
|-------|------|----------------|
| `url.path` | PII in the path | Mask, or group by `http.route` |
| `url.query` / `url.full` | Tokens and credentials in query parameters | Mask parameter values |
| `http.request.header.<name>` | Auth tokens/cookies (only headers you configured for capture) | Don't capture them; remove if captured |
| `db.query.text` (was `db.statement`) | SQL with user data | Parameterize or mask |
| `span.events` → `exception.message` / `exception.stack_trace` | Values in exception text | Mask or limit capture |
| Request attributes / custom attributes | Business data | Evaluate case by case |
| `client.ip` | The end user's IP address (personal data) | Keep *Mask end-user IP addresses and GPS coordinates* on: the option is enabled by default for new environments, so check it on older ones |

Exceptions are recorded as **span events**, not span fields: on the validation tenant 6,004 spans in an hour carried an `exception` event with `exception.message` and `exception.stack_trace` inside `span.events`, while a top-level `exception.stacktrace` field has no dictionary row and was set on none.

> <sub>**Dictionary:** `url.path`, `url.query`, `url.full`, `db.query.text`, `exception.message`, `http.request.header.__key__` (all `stable`); no row for `exception.stacktrace` or `messaging.payload`, read 10/02/2026 (control: `exception.message` returned a row); `client.ip` (`experimental`, tagged `sensitive-spans`), read 12/04/2026. [Personal data captured by Dynatrace (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/personal-data-captured-by-dynatrace) lists client IP addresses as captured and masked by default; [Configure global privacy settings (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/configure-global-privacy-settings) — *"With the Mask end-user IP addresses and GPS coordinates option turned on, Dynatrace masks end-user IP addresses and GPS coordinates captured by Real User Monitoring and server-side monitoring."*, *"The **Mask end-user IP addresses and GPS coordinates** — **Mask all IP addresses** option is enabled by default for new environments."*; [Permissions in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup/assign-permissions-in-grail) — *"You can use field permissions to hide fields that might contain sensitive data. For this purpose, we provide fieldsets."*</sub>

---

<a id="pii-audit-queries"></a>
## 2. PII Audit Queries
Regularly audit your span data for potential PII exposure. These queries help identify data that may need masking or removal.

### Step 1: Find URLs with Email Addresses

```dql
// Find URLs that might contain email addresses
// Look for @ symbol or URL-encoded %40
fetch spans, from:-1h
| filter isNotNull(url.path)
| filter contains(url.path, "@") or contains(url.path, "%40")
| fields start_time,
         dt.service.name,
         http.route,
         url.path
| dedup http.route
| limit 20
```

### Step 2: Find URLs with User Identifiers

```dql
// Find URLs with potential user identifiers
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter isNotNull(url.path)
| filter contains(url.path, "user", caseSensitive: false) or 
        contains(url.path, "email", caseSensitive: false) or
        contains(url.path, "customer", caseSensitive: false) or
        contains(url.path, "account", caseSensitive: false)
| fields dt.service.name,
         http.route,
         url.path
| dedup http.route
| limit 20
```

### Step 3: Find Sensitive Query Parameters

```dql
// Find URLs that suggest credentials or tokens.
// Query strings are carried in url.query (or url.full), NOT url.path — a path-only check
// never sees "?token=…". Check all three, case-insensitively.
fetch spans, from:-1h
| fieldsAdd url_text = concat(coalesce(url.path, ""), "?", coalesce(url.query, ""), " ", coalesce(url.full, ""))
| filter contains(url_text, "password", caseSensitive: false)
    or contains(url_text, "token", caseSensitive: false)
    or contains(url_text, "secret", caseSensitive: false)
    or contains(url_text, "apikey", caseSensitive: false)
    or contains(url_text, "auth", caseSensitive: false)
| fields dt.service.name, http.route, url.path, url.query
| dedup http.route
| limit 20
```

### Step 4: Audit Database Queries for PII

```dql
// Field names corrected 08/12/2026 — pre-1.0 OpenTelemetry database semconv names had been
// used throughout, and none of them has a row in the semantic dictionary (older OTel
// instrumentations may still emit db.statement). They fail SILENTLY: a filter on a
// non-existent field matches nothing and a summarize groups everything under null, so these cells
// returned empty or single-null-group results without ever erroring.
//   db.operation         -> db.operation.name    (stable; set on 50,379 of 57,295 db spans)
//   db.statement         -> db.query.text        (stable; 33,463)
//   db.mongodb.collection-> db.collection.name   (stable; 6,912)
//   db.name              -> db.namespace         (stable; 57,281)
// Confirm the catalog for your tenant with:
//   fetch dt.semantic_dictionary.fields | filter startsWith(name, "db.") | fields name, stability
// Find database queries that might contain sensitive data (contains() is case-sensitive by default, so match case-insensitively)
fetch spans, from:-1h
| fieldsAdd stmt = coalesce(db.query.text, db.statement)
| filter isNotNull(stmt)
| filter contains(stmt, "password", caseSensitive: false) or
        contains(stmt, "ssn", caseSensitive: false) or
        contains(stmt, "credit", caseSensitive: false) or
        contains(stmt, "email", caseSensitive: false) or
        contains(stmt, "phone", caseSensitive: false)
| fields dt.service.name,
         db.system,
         db.namespace,
         stmt
| limit 20
```

### Step 5: Check Error and Exception Messages for Data Leakage

```dql
// Audit error messages for potential data leakage
fetch spans, from:-1h
| filter span.status_code == "error"
| filter isNotNull(span.status_message)
| fields dt.service.name,
         span.name,
         span.status_message
| limit 20
```

```dql
// Exception messages are span events (exception.message), not span.status_message.
// Validation tenant, 12/10/2026, 1 h: 5,581 spans carried an exception event; 5 error spans had a status message.
fetch spans, from:-1h
| filter iAny(span.events[][span_event.name] == "exception")
| expand ev = span.events
| filter ev[span_event.name] == "exception"
| summarize {occurrences = count()}, by:{dt.service.name, message = ev[exception.message]}
| sort occurrences desc
| limit 20
```

### Summary: Which Fields Contain Potentially Sensitive Data?

```dql
// Identify which potentially sensitive fields are present
fetch spans, from:-1h
| summarize {
    total_spans = count(),
    has_url = countIf(isNotNull(url.path)),
    has_db_statement = countIf(isNotNull(db.query.text) or isNotNull(db.statement)),
    has_exception = countIf(iAny(span.events[][span_event.name] == "exception"))
  }
| fieldsAdd url_percent = (has_url * 100.0) / total_spans
| fieldsAdd db_percent = (has_db_statement * 100.0) / total_spans
| fieldsAdd exception_percent = (has_exception * 100.0) / total_spans
```

---

<a id="http-status-code-security-analysis"></a>
## 3. HTTP Status Code Security Analysis
HTTP status codes can reveal security-relevant patterns:

![HTTP Security Codes](images/06-http-security-codes.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Code | Meaning | Security Relevance |
|------|---------|-------------------|
| 401 | Unauthorized | Failed authentication |
| 403 | Forbidden | Access control violation |
| 404 | Not Found | Endpoint probing (if spiking) |
| 429 | Too Many Requests | Rate limiting triggered |
| 5xx | Server Error | Potential exploit attempts |

Query: fetch spans, from:-1h | filter in(http.response.status_code, {401, 403, 429, 500}) | summarize n = count(), by:{http.response.status_code}
-->

```dql
// Analyze HTTP status code distribution
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| summarize {count = count()}, by:{http.response.status_code}
| sort count desc
| limit 20
```

```dql
// Find security-relevant HTTP errors (401, 403, 429)
fetch spans, from:-1h
| filter in(http.response.status_code, {401, 403, 429})
| summarize {
    count = count()
  }, by:{http.response.status_code, dt.service.name, http.route}
| sort count desc
| limit 50
```

```dql
// Security status codes over time (detect spikes)
fetch spans, from:-1h
| filter in(http.response.status_code, {401, 403, 429, 500})
| fieldsAdd time_bucket = bin(start_time, 10m)
| fieldsAdd status_category = if(http.response.status_code == 401, "401_Unauthorized",
                                else: if(http.response.status_code == 403, "403_Forbidden",
                                else: if(http.response.status_code == 429, "429_RateLimited",
                                else: "500_ServerError")))
| summarize {count = count()}, by:{time_bucket, status_category}
| sort time_bucket asc, status_category
| limit 200
```

---

<a id="authentication-failure-detection"></a>
## 4. Authentication Failure Detection
Monitor authentication endpoints for potential brute force or credential stuffing attacks.

```dql
// Find 401 Unauthorized responses (failed authentication)
fetch spans, from:-1h
| filter span.kind == "server"  // requests your service answered; a 401 on a client span is a dependency refusing your call
| filter http.response.status_code == 401
| fields start_time,
         dt.service.name,
         http.request.method,
         http.route,
         url.path,
         trace.id
| sort start_time desc
| limit 100
```

```dql
// Count authentication failures by endpoint
fetch spans, from:-1h
| filter span.kind == "server"  // requests your service answered; a 401 on a client span is a dependency refusing your call
| filter http.response.status_code == 401
| summarize {
    failure_count = count(),
    unique_traces = countDistinctExact(trace.id)
  }, by:{dt.service.name, http.route}
| sort failure_count desc
| limit 30
```

```dql
// Authentication failure rate over time
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| filter contains(http.route, "auth", caseSensitive: false) or contains(http.route, "login", caseSensitive: false) or contains(span.name, "login", caseSensitive: false)
| fieldsAdd time_bucket = bin(start_time, 10m)
| summarize {
    total_attempts = count(),
    failures = countIf(http.response.status_code == 401)
  }, by:{time_bucket}
| fieldsAdd failure_rate_pct = (failures * 100.0) / total_attempts
| sort time_bucket asc
| limit 50
```

```dql
// High-frequency authentication failures by service
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter contains(span.name, "auth", caseSensitive: false) or contains(span.name, "login", caseSensitive: false)
| filter span.status_code == "error" or http.response.status_code == 401 or http.response.status_code == 403
| summarize {
    failure_count = count()
  }, by:{dt.service.name, span.name, http.response.status_code}
| filter failure_count > 10
| sort failure_count desc
```

---

<a id="anomalous-traffic-patterns"></a>
## 5. Anomalous Traffic Patterns
Detect unusual patterns that might indicate attacks or misuse.

```dql
// Find endpoints with unusually high error rates
fetch spans, from:-1h
| filter span.kind == "server"
| filter isNotNull(http.response.status_code)
| summarize {
    total_requests = count(),
    error_4xx = countIf(http.response.status_code >= 400 and http.response.status_code < 500),
    error_5xx = countIf(http.response.status_code >= 500)
  }, by:{dt.service.name, http.route}
| fieldsAdd error_rate_4xx = (error_4xx * 100.0) / total_requests
| fieldsAdd error_rate_5xx = (error_5xx * 100.0) / total_requests
| filter error_rate_4xx > 20 or error_rate_5xx > 5
| sort error_rate_4xx desc
| limit 30
```

```dql
// Detect potential enumeration attacks (high 404 rates)
fetch spans, from:-1h
| filter http.response.status_code == 404
| summarize {
    not_found_count = count(),
    unique_paths = countDistinct(url.path)
  }, by:{dt.service.name}
| filter not_found_count > 100
| sort not_found_count desc
| limit 20
```

```dql
// Find rate limiting events (429 responses)
fetch spans, from:-1h
| filter http.response.status_code == 429
| fields start_time,
         dt.service.name,
         http.route,
         trace.id
| sort start_time desc
| limit 50
```

```dql
// Unusual access patterns - services with high error rates
fetch spans, from:-1h
| filter span.kind == "server"
| summarize {
    requests = count(),
    unique_operations = countDistinct(span.name),
    error_rate = (countIf(span.status_code == "error" or http.response.status_code >= 500) * 100.0) / count()
  }, by:{dt.service.name}
| filter error_rate > 20
| sort error_rate desc
```

---

<a id="sensitive-endpoint-monitoring"></a>
## 6. Sensitive Endpoint Monitoring
Monitor access patterns to sensitive endpoints like admin panels, configuration APIs, and user data endpoints.

```dql
// Find access to admin or configuration endpoints
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter span.kind == "server"
| filter contains(url.path, "admin", caseSensitive: false) 
      or contains(url.path, "config", caseSensitive: false)
      or contains(url.path, "settings", caseSensitive: false)
      or contains(span.name, "admin", caseSensitive: false)
| fields start_time,
         dt.service.name,
         http.request.method,
         url.path,
         http.response.status_code,
         trace.id
| sort start_time desc
| limit 100
```

```dql
// Monitor data export or bulk operations
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter span.kind == "server"
| filter contains(url.path, "export", caseSensitive: false)
      or contains(url.path, "download", caseSensitive: false)
      or contains(url.path, "bulk", caseSensitive: false)
| summarize {
    access_count = count(),
    unique_traces = countDistinctExact(trace.id)
  }, by:{dt.service.name, http.route}
| sort access_count desc
| limit 20
```

```dql
// Identify services that might handle regulated data
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| filter (contains(span.name, "health", caseSensitive: false) and not(contains(span.name, "grpc.health"))) or  // not gRPC liveness probes
        contains(span.name, "patient", caseSensitive: false) or
        contains(span.name, "payment", caseSensitive: false) or
        contains(span.name, "card", caseSensitive: false) or
        contains(span.name, "billing", caseSensitive: false)
| summarize {
    span_count = count(),
    unique_operations = countDistinct(span.name)
  }, by:{dt.service.name}
| sort span_count desc
```

---

<a id="openpipeline-for-data-masking"></a>
## 7. OpenPipeline for Data Masking
Use OpenPipeline to mask sensitive data **before** it is stored in Grail.

### Masking with a DQL processor

There is no dedicated masking processor. Masking is a **DQL** processor in the **Processing** stage of the spans pipeline, using `replacePattern` with **DPL** patterns (not regex). One processor can mask several fields:

```text
fieldsAdd url.path = replacePattern(url.path, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "[EMAIL-MASKED]")
| fieldsAdd url.query = replacePattern(url.query, "<<(('token' | 'TOKEN' | 'Token' | 'key' | 'KEY' | 'Key' | 'secret' | 'SECRET' | 'Secret' | 'password' | 'PASSWORD' | 'Password') '=') [^&]+", "[REDACTED]")
| fieldsAdd url.path = replacePattern(url.path, "<<'/' CREDITCARD (>>'/' | >>'?' | EOF)", "[CARD-MASKED]")
```

Each statement was run against sample values on 10/02/2026: `/users/john.doe@example.com/orders` → `/users/[EMAIL-MASKED]/orders`; `token=abc123XYZ&page=2&password=hunter2` → `token=[REDACTED]&page=2&password=[REDACTED]`; `/pay/4111111111111111/confirm` → `/pay/[CARD-MASKED]/confirm`. The card statement is bounded to a whole path segment on purpose: a bare `CREDITCARD` matcher also hits Luhn-valid digit runs **inside** hex identifiers — on the validation tenant it rewrote `/session/c05e365fe5eee852102159234007ec45/element` to `/session/c05e365fe5eee8[CARD]7ec45/element`, and all 30 "card" hits in an hour were session hashes of that kind. `<<(…)` is a lookbehind, so the parameter name stays and only the value is replaced. DPL literals are case-sensitive, so the key list names each casing: with lowercase keys only, `API_KEY=ABCDEF&page=2`, `TOKEN=…` and `Password=…` were left in clear, and with the list above they are masked (verified 10/12/2026). A casing the list does not name (`PassWord=`, `tOkEn=`) stays in clear. To match a key in any casing, use an `ENUM` matcher with `cis=true` ([ENUM (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-enum) — *"Matches string values case-insensitively, so `error`, `Error`, and `ERROR` all match the same enum key."*): `<<(ENUM{'token'=1, 'key'=2, 'secret'=3, 'password'=4}(cis=true) '=') [^&]+` masked every casing in the same test, `PassWord=` and `tOkEn=` included (verified 12/14/2026 with `replacePattern` in a query; test it in your processor before relying on it). `key` also masks `api_key` and `token` also masks `access_token`, because the lookbehind only checks the characters before `=`. The same reason makes it over-mask `monkey=`, which is the safe direction. `replacePattern` has no back-references, but partial masking ("keep the last four digits") still works with a `>>` lookahead, which checks the trailing digits without consuming them: `replacePattern(url.path, "<<'/' [0-9]{12} >>([0-9]{4} ('/' | '?' | EOF))", "XXXXXXXXXXXX")` turns `/pay/4111111111111234/confirm` into `/pay/XXXXXXXXXXXX1234/confirm` (verified 10/12/2026). Apply the same statements to `url.full` if your spans carry it. For the DPL syntax in depth, see **OPLOGS-08** and **FAQ-15**.


**Check that the processor stays active.** *"OpenPipeline automatically disables DQL processors that are too complex,"* and the docs advise: *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups."* These statements use lookbehind (`replacePattern` has no back-references, so a lookbehind keeps the parameter name), a lookahead alternation for the card bound and, for the key list, a large alternative group. After you deploy the processor, run the leak check in *Verify Masking Is Working* below on newly ingested spans. A non-zero count means spans are reaching storage unmasked, whatever the cause.

> <sub>**Sources:** [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"OpenPipeline automatically disables DQL processors that are too complex."*, *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups"*</sub>
### Routing sensitive spans to restricted buckets

Routing chooses a **pipeline**; the pipeline's **Bucket assignment** stage chooses the bucket. Matchers accept `matchesValue` / `matchesPhrase` / comparisons, not `contains()` or `in()`:

| Route matcher (first match wins) | Target pipeline | Its Bucket assignment |
|----------------------------------|-----------------|-----------------------|
| `matchesValue(dt.service.name, "payment*") or matchesValue(dt.service.name, "auth*")` | `sensitive-spans` | `spans_sensitive` |
| `matchesValue(deployment.environment.name, "production")` | `production-spans` | `spans_production` |
| *(default route)* | default pipeline | `default_spans` |

Spans OpenPipeline configuration is covered in **SPANS-07** and **OPIPE-02**.

### Verify Masking Is Working

```dql
// Verify masking is working — leak check.
// Counts values the masking patterns would STILL change. All three should be 0 after masking.
// The secret-param check replaces with the processor's own "[REDACTED]": the key-anchored
// pattern still matches an already-masked value, so "" would count masked records as leaks.
fetch spans, from:-1h
| summarize {
    total = count(),
    unmasked_email = countIf(replacePattern(url.path, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "") != url.path),
    unmasked_secret_param = countIf(replacePattern(url.query, "<<(('token' | 'TOKEN' | 'Token' | 'key' | 'KEY' | 'Key' | 'secret' | 'SECRET' | 'Secret' | 'password' | 'PASSWORD' | 'Password') '=') [^&]+", "[REDACTED]") != url.query),
    unmasked_card = countIf(replacePattern(url.path, "<<'/' CREDITCARD (>>'/' | >>'?' | EOF)", "") != url.path)
  }
```

---

<a id="compliance-considerations"></a>
## 8. Compliance Considerations
### GDPR Compliance

- **Data minimization**: Only collect necessary data
- **Purpose limitation**: Use data only for stated purposes  
- **Storage limitation**: Define retention periods
- **Right to erasure**: Plan for data deletion requests

### PCI DSS Compliance

- **Do not let** full card numbers reach traces — PCI DSS sets requirements for protecting stored card numbers; confirm the controls that apply to you with your compliance team
- **Mask** cardholder data in all traces
- **Mask** at ingestion rather than relying on storage encryption alone
- **Audit** access to payment-related traces

### HIPAA Compliance

- **Protect** PHI (Protected Health Information)
- **Encrypt** health-related span data
- **Restrict** access based on role
- **Audit** all access to healthcare traces

### Secure Query Patterns

**Use aggregations instead of exposing individual records:**

```dql
// SECURE: Aggregate patterns without exposing individual data
fetch spans, from:-1h
| filter span.kind == "server"
| summarize {
    request_count = count(),
    unique_routes = countDistinct(http.route),
    error_count = countIf(span.status_code == "error" or http.response.status_code >= 500)
  }, by:{dt.service.name}
| sort request_count desc
```

**Use `http.route` (pattern) instead of `url.path` (full URL):**

```dql
// SECURE: Use http.route (pattern) instead of url.path (full URL)
// http.route: /users/:id (pattern; a route derived from the path can still keep literal segments)
// url.path: /users/john.doe@email.com (actual value, potential PII)

fetch spans, from:-1h
| filter isNotNull(http.route)
| summarize {
    requests = count(),
    avg_ms = avg(duration) / 1ms
  }, by:{dt.service.name, http.route, http.request.method}
| sort requests desc
| limit 20
```

**Limit exposure of trace.id - get just enough to diagnose:**

```dql
// For investigation: Get just enough trace.ids to diagnose
fetch spans, from:-1h
| filter span.status_code == "error"
| summarize {
    error_count = count(),
    sample_trace = takeFirst(trace.id)
  }, by:{dt.service.name, span.name}
| sort error_count desc
| limit 10
```

---

<a id="security-audit-queries"></a>
## 9. Security Audit Queries
Use these queries for regular security audits.

```dql
// Security summary dashboard: Overall security status
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| summarize {
    total_requests = count(),
    auth_failures_401 = countIf(http.response.status_code == 401),
    forbidden_403 = countIf(http.response.status_code == 403),
    rate_limited_429 = countIf(http.response.status_code == 429),
    server_errors_5xx = countIf(http.response.status_code >= 500)
  }
| fieldsAdd auth_failure_rate = (auth_failures_401 * 100.0) / total_requests
| fieldsAdd forbidden_rate = (forbidden_403 * 100.0) / total_requests
```

```dql
// Security events timeline
fetch spans, from:-24h
| filter in(http.response.status_code, {401, 403, 429})
| makeTimeseries {
    auth_failures = countIf(http.response.status_code == 401, default: 0),
    forbidden = countIf(http.response.status_code == 403, default: 0),
    rate_limited = countIf(http.response.status_code == 429, default: 0)
  }, interval: 10m
```

```dql
// Services with highest security event rates
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| summarize {
    total_requests = count(),
    security_events = countIf(in(http.response.status_code, {401, 403, 429}))
  }, by:{dt.service.name}
| fieldsAdd security_event_rate = (security_events * 100.0) / total_requests
| filter security_events > 0
| sort security_event_rate desc
| limit 20
```

```dql
// Final audit: Summary of potential security concerns
// contains() is case-sensitive by default, so match case-insensitively
fetch spans, from:-1h
| summarize {
    total_spans = count(),
    spans_with_url = countIf(isNotNull(url.path)),
    spans_with_db_query = countIf(isNotNull(db.query.text) or isNotNull(db.statement)),
    spans_with_errors = countIf(span.status_code == "error"),
    auth_failures = countIf(
        (contains(span.name, "auth", caseSensitive: false) or contains(span.name, "login", caseSensitive: false)) and
        (span.status_code == "error" or http.response.status_code >= 400))
  }
| fieldsAdd url_percent = (spans_with_url * 100.0) / total_spans
| fieldsAdd db_percent = (spans_with_db_query * 100.0) / total_spans
```

---

<a id="security-checklist"></a>
## 10. Security Checklist
### Data Protection

- [ ] Audit spans for PII in URLs, headers, query params
- [ ] Configure OpenPipeline to mask sensitive data
- [ ] Use `http.route` instead of `url.path` when possible
- [ ] Drop or mask database query contents
- [ ] Sanitize error messages and stack traces

### Access Control

- [ ] Route sensitive spans to restricted buckets
- [ ] Configure IAM policies for span access
- [ ] Limit who can query raw span data
- [ ] Use aggregations instead of exposing individual records

### Compliance

- [ ] Define data retention policies per bucket
- [ ] Document data processing for GDPR Article 30
- [ ] Ensure PCI DSS compliance for payment spans
- [ ] Protect PHI for HIPAA compliance

### Monitoring

- [ ] Regular audits for new PII exposure
- [ ] Monitor authentication failure patterns
- [ ] Alert on unusual access patterns
- [ ] Review masking effectiveness periodically

---

## Summary

In this notebook, you learned:

✅ **Understanding sensitive data locations** in span attributes  
✅ **PII audit queries** to find emails, tokens, and credentials in spans  
✅ **HTTP status code analysis** for security-relevant codes (401, 403, 429, 500)  
✅ **Authentication failure detection** to identify potential attacks  
✅ **Anomalous traffic pattern detection** for enumeration and abuse  
✅ **Sensitive endpoint monitoring** for admin and data access  
✅ **OpenPipeline masking** with DQL-processor `replacePattern` statements for emails, card numbers and tokens  
✅ **Compliance considerations** for GDPR, PCI DSS, and HIPAA  
✅ **Security audit queries** for compliance and reporting  
✅ **Security checklist** for ongoing protection  

---

## Next Steps

Continue to **SPANS-07: Grail Buckets & OpenPipeline** to learn:
- Understanding Grail bucket architecture
- Configuring OpenPipeline for span processing
- Data routing and retention strategies
- Access control for span data

---

## References

- [Trace semantic conventions (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/trace)
- [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage)
- [DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline)
- [Dynatrace Pattern Language (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
