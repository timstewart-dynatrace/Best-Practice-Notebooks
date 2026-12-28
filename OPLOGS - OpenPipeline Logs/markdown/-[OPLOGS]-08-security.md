# OPLOGS-08: Security & Data Protection

> **Series:** OPLOGS — OpenPipeline Logs | **Notebook:** 8 of 8 | **Created:** December 2025 | **Last Updated:** 12/28/2026

## Sensitive Data Discovery, Masking, and Compliance
This notebook covers sensitive data discovery, OpenPipeline masking configuration, security event monitoring, and compliance reporting.

---

## Table of Contents

1. [Sensitive Data Discovery](#sensitive-data-discovery)
2. [OpenPipeline Masking Configuration](#openpipeline-masking-configuration)
3. [IP Address Analysis](#ip-address-analysis)
4. [Security Event Monitoring](#security-event-monitoring)
5. [Audit Log Queries](#audit-log-queries)
6. [Compliance Reporting](#compliance-reporting)
7. [Masking Best Practices](#masking-best-practices)
8. [📝 Summary](#summary)
9. [➡️ Next Steps](#next-steps)
10. [📚 References](#references)

---


## Prerequisites

- ✅ Access to a Dynatrace environment with log data
- ✅ Permissions to run the DQL cells: `storage:logs:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements))
- ✅ Completed OPLOGS-01 through OPLOGS-07
- ✅ Understanding of data privacy requirements

<a id="sensitive-data-discovery"></a>
## 1. Sensitive Data Discovery
Before implementing masking, discover what sensitive data exists in your logs.

![Sensitive Data Classification](images/08-sensitive-data-classification.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
Sensitive Data Classification:

Critical Risk (Immediate Action Required):
- Credit cards: 4111-1111-1111-1111
- Social Security: 123-45-6789
- API keys: sk_live_abc123...

High Risk (Masking Required):
- JWT tokens: eyJhbG...
- Passwords: Any password field

Medium Risk (Consider Masking):
- Email addresses: user@domain.com
- Phone numbers: +1-555-123-4567

Low-Medium Risk (Context Dependent):
- IP addresses: 192.168.1.100

Mask sensitive data at capture (with OneAgent, or before Fluent Bit, OpenTelemetry or the log ingest API sends the data) so it never leaves your environment, and at ingest with OpenPipeline as an additional layer.
-->

### Common Sensitive Data Patterns

| Data Type | Pattern Example | Risk Level |
|-----------|-----------------|------------|
| Email addresses | `user@domain.com` | Medium |
| Credit cards | `4111-1111-1111-1111` | **Critical** |
| Social Security | `123-45-6789` | **Critical** |
| API keys | `sk_live_abc123...` | **Critical** |
| IP addresses | `192.168.1.100` | Low-Medium |
| Phone numbers | `+1-555-123-4567` | Medium |
| JWT tokens | `eyJhbG...` | High |

```dql
// Search for potential email addresses in logs
fetch logs, from: now() - 1h
| filter contains(content, "@")
| filter NOT contains(content, "@dynatrace")
| filter NOT contains(content, "@example")
| fieldsAdd content_preview = substring(content, from: 0, to: 150)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Search for potential API keys or tokens
fetch logs, from: now() - 1h
| filter contains(content, "key=", caseSensitive: false) 
        OR contains(content, "token=", caseSensitive: false)
        OR contains(content, "api_key", caseSensitive: false)
        OR contains(content, "apikey", caseSensitive: false)
        OR contains(content, "secret", caseSensitive: false)
| fieldsAdd content_preview = substring(content, from: 0, to: 120)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Search for potential JWT tokens
fetch logs, from: now() - 1h
| filter contains(content, "eyJ")  // JWT typically starts with eyJ
| fieldsAdd content_preview = substring(content, from: 0, to: 100)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 15
```

```dql
// Lines carrying a Luhn-valid card number (CREDITCARD), bounded so digit runs inside UUIDs do not count
// The second pattern finds a card number right after a URL-encoded character (card%3D4111…)
// Grouped by source, not by content, so the card numbers are not echoed into the result table
fetch logs, from: now() - 1h
| filter replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", "") != content
    or replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", "") != content
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {k8s.namespace.name, log.source}
| sort count desc
| limit 15
```

```dql
// Search for password-related entries (should never be logged!)
fetch logs, from: now() - 1h
| filter contains(content, "password", caseSensitive: false)
        OR contains(content, "passwd", caseSensitive: false)
        OR contains(content, "pwd=", caseSensitive: false)
| fieldsAdd content_preview = substring(content, from: 0, to: 100)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 20
```

<a id="openpipeline-masking-configuration"></a>
## 2. OpenPipeline Masking Configuration
OpenPipeline masks sensitive data at ingestion time with a **DQL processor** in the **Processing** stage — there is no dedicated masking processor.

**Masking before logs leave your environment.** The masking page describes *"two complementary ways to mask sensitive data in logs"*; masking at capture *"allows masking sensitive data in your environment, hosts, or processes before it's transferred to the Dynatrace SaaS environment."* SaaS 1.352 and ActiveGate 1.351 (staged rollouts from 12/01/2026) add Edge Processing: *"You can now process logs that Dynatrace collects from OneAgent, extensions, and the REST API before they leave your environment."* Edge Processing on host-based or Kubernetes ActiveGates *"sends logs through a Bindplane Gateway that you run"*, and one of its uses is to *"Mask sensitive attributes to support your compliance and data residency requirements."* Verify it has reached your tenant and your ActiveGates before relying on it. Until then, masking at capture, or OpenPipeline masking at ingest (below), remains the working path.

> <sub>**Sources:** [Mask sensitive data in logs (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-use-cases/methods-of-masking-sensitive-data) — *"This approach allows masking sensitive data in your environment, hosts, or processes before it's transferred to the Dynatrace SaaS environment."*; [What's new in SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"You can now process logs that Dynatrace collects from OneAgent, extensions, and the REST API before they leave your environment."*; [What's new in ActiveGate 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/activegate/sprint-351) — *"Edge Processing on host-based or Kubernetes ActiveGates sends logs through a Bindplane Gateway that you run"*</sub>

![Masking Pipeline Flow](images/08-masking-pipeline.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
OpenPipeline Masking Flow:

Step 1: Identify Sensitive Data
- Discover PII, credentials, tokens in logs
- Define patterns and risk levels

Place masking processors first, so sensitive data is redacted before parsing, extraction and storage.

| Raw log input (contains PII) | Masking processors (first in Processing) | Safe for storage |
|---|---|---|
| email: user@test.com | email pattern → [EMAIL-MASKED] | email: [EMAIL-MASKED] |
| card: 4111111111111111 | CREDITCARD → [CC-MASKED] | card: [CC-MASKED] |
| ssn: 123-45-6789 | SSN pattern → [SSN-MASKED] | ssn: [SSN-MASKED] |
| ip: 192.168.1.100 | bounded IPADDR → xxx.xxx.xxx.xxx | ip: xxx.xxx.xxx.xxx |

Key benefits: masked at ingest · before any copy · before storage · while the masking processor stays active (verify with the leak check below).
-->

### Masking Options

| Processor | Use Case |
|-----------|----------|
| **DQL processor** — `replacePattern` / `replaceString` / `ipMask` | Replace a value or part of it (e.g. `[EMAIL-MASKED]`, last octet → 0) |
| **DQL processor** — `hashSha256()` | One-way hash when you need to correlate on a value without exposing it |
| **Remove fields** | Drop a whole field |

**Partial masking.** `replacePattern` has no back-references, but a `>>` lookahead keeps the trailing digits without one: `replacePattern(content, "!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' >>([0-9]{4} !>>[0-9A-Za-z-])", "***-**-")` turns `ssn 123-45-6789 rest` into `ssn ***-**-6789 rest`, and `"!<<[0-9A-Za-z-] [0-9]{12} >>([0-9]{4} !>>[0-9A-Za-z-])"` with `"XXXXXXXXXXXX"` turns `4111111111111234` into `XXXXXXXXXXXX1234`. The `!<<[0-9A-Za-z-]` / `!>>[0-9A-Za-z-]` bounds stop the pattern firing inside a longer number or an alphanumeric ID (digit-only bounds still masked inside `3f2b9c1e4111111111111111aa`) — without them, `order 99999999999999999999` becomes `order XXXXXXXXXXXX99999999` (verified with `data record`, 10/12/2026). These bounds also skip a number right after a URL-encoded character; run the full `%XX` statement below as well.

### Configuration Path

1. Settings → Process and contextualize → OpenPipeline
2. Select or create pipeline
3. Add a **DQL** processor to the **Processing** stage (masking has no dedicated processor)
4. Configure field and pattern

### DPL masking statements (DQL processor, Processing stage)

```text
fieldsAdd content = replacePattern(content, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "[EMAIL-MASKED]")
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", "[CC-MASKED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", "[CC-MASKED]")
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", "[SSN-MASKED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", "[SSN-MASKED]")
| fieldsAdd content = replacePattern(content, "<<(('api_key' | 'API_KEY' | 'apikey' | 'APIKEY' | 'key' | 'KEY' | 'token' | 'TOKEN') '=') [A-Za-z0-9_-]{20,}", "[KEY-MASKED]")
| fieldsAdd content = replacePattern(content, "<<('\"' ('api_key' | 'API_KEY' | 'apikey' | 'APIKEY' | 'key' | 'KEY' | 'token' | 'TOKEN') '\"' ' '* ':' ' '* '\"') [A-Za-z0-9_-]{20,}", "[KEY-MASKED]")
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]", "xxx.xxx.xxx.xxx")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]", "xxx.xxx.xxx.xxx")
```

> DPL, not regex — see FAQ-15 §3. `CREDITCARD` validates the Luhn checksum. There is no `EMAIL` matcher; the character-class pattern above is the working form. Its domain must contain a dot followed by a letter, so `name@version` package strings (`lodash@4.17.21`) and `Class@hash` object identities (`com.foo.Bar@1a2b3c`) are left intact; the trade-off is that an address at a bare host (`root@localhost`) is not masked. If your logs carry those, keep the looser `'@' [A-Za-z0-9.-]+` and accept that it also rewrites version and hash tokens (verified 12/15/2026 with `data record`). Regex syntax doesn't carry over. A bare `\d` or `\b` fails to parse, but `[\d]` parses and matches the letter `d`, and `$1` in the replacement is inserted literally, with no error. Test every statement with `data record(content="…") | fieldsAdd x = replacePattern(…)` before you save the processor — including against your real key formats. The key class includes `_` and `-`: with `[A-Za-z0-9]{20,}`, a key like `sk_live_51Hx…` (underscores) or a dash-separated key matched nothing and was **stored in clear** (verified 10/02/2026). Keys shorter than 20 characters are not matched by design; lower the bound if yours are shorter. DPL literals are case-sensitive — list each casing your applications emit (`Token=` is not covered above), or match a key in any casing with an `ENUM` matcher and `cis=true`: `<<(ENUM{'key'=1, 'token'=2}(cis=true) '=') [A-Za-z0-9_-]{20,}` masked `Token=…` and `ApiKey=…`, which the key statement above left in clear (verified 12/14/2026 with `replacePattern` in a query; test it in your processor before relying on it), and keep the separate statement for JSON-quoted keys (`"api_key": "…"`). Bound `CREDITCARD` with negative lookarounds: unbounded, it matches Luhn-valid digit runs inside UUIDs (`9cbcb510-8833-4981-87ab-…` → `9cbcb[CC-MASKED]ab-…`) and corrupts the IDs at ingest — on the validation tenant 1,525 lines in 15 minutes matched unbounded and 169 bounded (10/12/2026).
>
> Bound `IPADDR` too: unbounded, it rewrites part of an ARN at ingest (`arn:aws:lambda:us-east-1::runtime` → `us-east-xxx.xxx.xxx.xxxruntime`, `arn:aws:iam::123456789012` → `iamxxx.xxx.xxx.xxx56789012`). The bound leaves `:` out of the lookbehind so `ip:10.1.2.3` is still masked. IPv4-shaped versions such as `rv:1.9.2.20` and `Chrome/133.0.0.0` are still masked, the safe direction (verified with `data record`, 12/15/2026).
>
> **Cover URL-encoded text.** Percent-encoding ends in a letter or digit (`%3D`, `%20`), so the bounded pattern alone rejects `card%3D4111111111111111` and the number is **stored in clear**. Each bounded mask above is therefore followed by a second statement, which matches a value directly after `%XX`. With both statements, `card%3D4111111111111111`, `ssn%3D123-45-6789` and `ip%3D10.1.2.3` are masked, and a UUID, a `%2F` followed by a UUID, and an ARN stay intact (verified 12/23/2026 with `data record(...)` in a query; test it in your processor before relying on it).
>
> <sub>**Sources:** [OpenPipeline processing examples (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples#mask-data) — *"You can mask parts of an attribute by leveraging replacePattern in combination with other DQL functions."*, [ENUM (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-enum) — *"Matches string values case-insensitively, so `error`, `Error`, and `ERROR` all match the same enum key."*</sub>

**Check that the processor stays active.** *"OpenPipeline automatically disables DQL processors that are too complex,"* and the docs advise: *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups."* The statements above use lookbehind (`replacePattern` has no back-references, so a lookbehind keeps the key name), lookahead bounds and, for the key list, a large alternative group. After you deploy the processor, run the leak check below on newly ingested data. A non-zero count means records are reaching storage unmasked, whatever the cause.

> <sub>**Sources:** [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"OpenPipeline automatically disables DQL processors that are too complex."*, *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups"*</sub>

```dql
// Verify masking is working
// 1) Leak check — unmasked values that the masking patterns would still catch (should be 0)
fetch logs, from: now() - 1h
| summarize {
    total = count(),
    unmasked_email = countIf(replacePattern(content, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "") != content),
    unmasked_card = countIf(replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", "") != content
        or replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", "") != content),
    masked_markers = countIf(contains(content, "MASKED"))
  }
```

```dql
// Check which pipelines are processing logs
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 1h
| summarize {count = count()}, by: {dt.openpipeline.pipelines}
| sort count desc
```

<a id="ip-address-analysis"></a>
## 3. IP Address Analysis
IP addresses may require masking depending on your compliance requirements.

```dql
// Find logs containing IP addresses
// parseAll finds every IP anywhere in the line; parse would only match one at the very start
// IPADDR also matches IPv4-shaped version strings (rv:1.9.2.20) and IPv6 fragments (::0000); the next cell bounds it
fetch logs, from: now() - 1h
| fieldsAdd ip_found = parseAll(content, "IPADDR:ip")
| filter arraySize(ip_found) > 0
| expand ip_found
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {ip_found, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Classify IP addresses (internal vs external)
// IPv4 only (the ipIn ranges are IPv4). The !<< / !>> bounds skip IPv6 fragments (::0000) and
// IPv4 shapes glued to letters, digits or dots (v1.9.2.20). Version tokens after "/" or ":" still match
// (Chrome/133.0.0.0, rv:1.9.7.20), so list the top EXTERNAL values before trusting that count.
fetch logs, from: now() - 1h
| fieldsAdd ip_found = parseAll(content, "!<<[A-Za-z0-9.] IPV4ADDR:ip !>>[A-Za-z0-9.]")
| filter arraySize(ip_found) > 0
| expand ip_found
| fieldsAdd ip_type = if(ipIn(ip_found, {"10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"}), "RFC1918",
                     else: if(ipIn(ip_found, "127.0.0.0/8"), "LOOPBACK",
                     else: "EXTERNAL"))
| summarize {count = count()}, by: {ip_type}
| sort count desc
```

<a id="security-event-monitoring"></a>
## 4. Security Event Monitoring
Monitor logs for security-relevant events.

```dql
// Authentication-related logs
fetch logs, from: now() - 1h
| filter contains(content, "login", caseSensitive: false)
        OR contains(content, "auth", caseSensitive: false)
        OR contains(content, "signin", caseSensitive: false)
        OR contains(content, "logout", caseSensitive: false)
// Group on a normalized signature (UUIDs, IP addresses, then digits collapsed); the raw prefix starts with a timestamp
| fieldsAdd msg_sig = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 100)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count(), sample = takeAny(substring(content, from: 0, to: 100))}, by: {msg_sig, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Failed authentication attempts
fetch logs, from: now() - 1h
| filter (contains(content, "failed", caseSensitive: false) OR contains(content, "denied", caseSensitive: false) OR contains(content, "unauthorized", caseSensitive: false))
        AND (contains(content, "login", caseSensitive: false) OR contains(content, "auth", caseSensitive: false) OR contains(content, "access", caseSensitive: false))
| fieldsAdd content_preview = substring(content, from: 0, to: 120)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Security-related errors over time
// status == "ERROR" covers every error-class level (ERROR, SEVERE, CRITICAL, FATAL, …);
// loglevel == "ERROR" alone misses SEVERE and the rest
fetch logs, from: now() - 24h
| filter status == "ERROR"
| filter contains(content, "security", caseSensitive: false)
        OR contains(content, "unauthorized", caseSensitive: false)
        OR contains(content, "forbidden", caseSensitive: false)
        OR contains(content, "denied", caseSensitive: false)
| makeTimeseries {security_errors = count(default: 0)}, interval: 30m
```

```dql
// Access pattern anomalies - hourly access distribution
// Whole hours only: a rolling now() - 24h window gives a partial first hour and a partial current hour
fetch logs, from: bin(now(), 1h) - 24h, to: bin(now(), 1h)
| filter contains(content, "access") OR contains(content, "request")
| fieldsAdd hour_bucket = bin(timestamp, 1h)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {access_count = count()}, by: {hour_bucket, k8s.namespace.name}
| sort hour_bucket asc
```

<a id="audit-log-queries"></a>
## 5. Audit Log Queries
Track administrative and configuration changes.

```dql
// Administrative action logs
fetch logs, from: now() - 24h
| filter contains(content, "created")
        OR contains(content, "deleted")
        OR contains(content, "updated")
        OR contains(content, "modified")
| filter contains(content, "user") 
        OR contains(content, "admin")
        OR contains(content, "config")
// Group on a normalized signature (UUIDs, IP addresses, then digits collapsed); the raw prefix starts with a timestamp
| fieldsAdd msg_sig = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 100)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    count = count(),
    first_seen = min(timestamp),
    last_seen = max(timestamp),
    sample = takeAny(substring(content, from: 0, to: 100))
  }, by: {msg_sig, k8s.namespace.name}
| sort count desc
| limit 20
```

```dql
// Configuration change events
fetch logs, from: now() - 24h
| filter contains(content, "config")
        OR contains(content, "setting")
        OR contains(content, "environment")
| filter contains(content, "change")
        OR contains(content, "update")
        OR contains(content, "reload")
// Group on a normalized signature (UUIDs, IP addresses, then digits collapsed); the raw prefix starts with a timestamp
| fieldsAdd msg_sig = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 120)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count(), sample = takeAny(substring(content, from: 0, to: 120))}, by: {msg_sig, k8s.namespace.name}
| sort count desc
| limit 15
```

```dql
// Permission-related events
fetch logs, from: now() - 24h
| filter contains(content, "permission", caseSensitive: false)
        OR contains(content, "role", caseSensitive: false)
        OR contains(content, "privilege", caseSensitive: false)
        OR contains(content, "rbac", caseSensitive: false)
| fieldsAdd content_preview = substring(content, from: 0, to: 100)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {count = count()}, by: {content_preview, k8s.namespace.name}
| sort count desc
| limit 15
```

<a id="compliance-reporting"></a>
## 6. Compliance Reporting

```dql
// Data access summary
fetch logs, from: now() - 24h
| filter contains(content, "access") OR contains(content, "read") OR contains(content, "view")
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    total_accesses = count(),
    unique_sources = countDistinct(dt.openpipeline.source)
  }, by: {k8s.namespace.name}
| sort total_accesses desc
| limit 15
```

```dql
// Configured retention per log bucket
// (min/max timestamp over a query window cannot verify retention — the window bounds the answer)
fetch dt.system.buckets
| filter dt.system.table == "logs"
| fields name, retention_days, included_query_days, records
| sort name asc
```

```dql
// Sensitive field exposure audit
fetch logs, from: now() - 1h
| summarize {
    total = count(),
    with_email_pattern = countIf(contains(content, "@")),
    with_key_pattern = countIf(contains(content, "key=", caseSensitive: false) OR contains(content, "token=", caseSensitive: false)),
    with_password_ref = countIf(contains(content, "password", caseSensitive: false) OR contains(content, "passwd", caseSensitive: false))
  }
| fieldsAdd email_exposure_pct = round((with_email_pattern * 100.0) / total, decimals: 2)
| fieldsAdd key_exposure_pct = round((with_key_pattern * 100.0) / total, decimals: 2)
| fieldsAdd password_exposure_pct = round((with_password_ref * 100.0) / total, decimals: 2)
```

<a id="masking-best-practices"></a>
## 7. Masking Best Practices
### Do's ✅

1. **Mask at capture and at ingest** - Mask at capture (with OneAgent, or before Fluent Bit, OpenTelemetry or the log ingest API sends the data) so sensitive values never leave your environment, and use OpenPipeline processors to mask at ingest, before storage (§2)
2. **Use hashing** - For fields that need correlation but not visibility
3. **Audit regularly** - Run discovery queries to find new sensitive data patterns
4. **Document patterns** - Keep a registry of masked data types and patterns
5. **Test in staging** - Verify masking works before production deployment

### Don'ts ❌

1. **Don't log passwords** - Ever, even "for debugging"
2. **Don't log full credit cards** - Maximum last 4 digits
3. **Don't rely on application masking alone** - OpenPipeline is your safety net
4. **Don't skip internal data** - Internal IP/usernames may still be sensitive
5. **Don't forget API keys** - Rotate if accidentally logged

### OpenPipeline Masking Configuration Example

One **DQL** processor in the **Processing** stage (matcher `true`, or a narrower one), placed before any processor that copies or parses `content`:

```text
fieldsAdd content = replacePattern(content, "[A-Za-z0-9._%+-]+ '@' [A-Za-z0-9-]+ '.' [A-Za-z] [A-Za-z0-9.-]*", "[EMAIL-MASKED]")
| fieldsAdd content = replacePattern(content, "<<(('api_key' | 'API_KEY' | 'apikey' | 'APIKEY' | 'key' | 'KEY' | 'token' | 'TOKEN') '=') [A-Za-z0-9_-]{20,}", "[KEY-MASKED]")
| fieldsAdd content = replacePattern(content, "<<('\"' ('api_key' | 'API_KEY' | 'apikey' | 'APIKEY' | 'key' | 'KEY' | 'token' | 'TOKEN') '\"' ' '* ':' ' '* '\"') [A-Za-z0-9_-]{20,}", "[KEY-MASKED]")
```

The patterns are DPL, not regex; `<<(…)` is a lookbehind, so the key name stays and only the value is replaced — no `$1` back-reference is needed (or supported).

```dql
// Security health summary
fetch logs, from: now() - 1h
| summarize {
    total_logs = count(),
    security_events = countIf(contains(content, "security", caseSensitive: false) OR contains(content, "auth", caseSensitive: false)),
    failed_events = countIf(contains(content, "failed", caseSensitive: false) OR contains(content, "denied", caseSensitive: false)),
    potential_pii = countIf(contains(content, "@") OR contains(content, "password", caseSensitive: false))
  }
| fieldsAdd security_event_rate = round((security_events * 100.0) / total_logs, decimals: 2)
| fieldsAdd failure_rate = round((failed_events * 100.0) / total_logs, decimals: 2)
| fieldsAdd pii_risk_rate = round((potential_pii * 100.0) / total_logs, decimals: 2)
```

---

<a id="summary"></a>
## 📝 Summary
In this notebook, you learned:

✅ **Sensitive data discovery** - Finding PII, tokens, and credentials  
✅ **OpenPipeline masking** - Configuration and patterns  
✅ **IP address analysis** - Classification and masking needs  
✅ **Security monitoring** - Auth events, failures, anomalies  
✅ **Audit logging** - Admin actions, config changes  
✅ **Compliance reporting** - Data access and exposure audits  

---

<a id="next-steps"></a>
## ➡️ Next Steps
Continue to **OPLOGS-99: Best Practice Summary** for the consolidated settings.

OpenPipeline processes more than logs. To extend these concepts to spans, metrics, and events, continue to **OPIPE-01: OpenPipeline as a Multi-Scope Platform**.

---

<a id="references"></a>
## 📚 References
- [OpenPipeline processing examples (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples#mask-data)
- [Set up Grail permissions for logs (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-security-context)
- [Data privacy and security (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
