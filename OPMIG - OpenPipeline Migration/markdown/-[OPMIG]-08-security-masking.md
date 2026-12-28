# OPMIG-08: Security, Masking & Compliance

> **Series:** OPMIG — OpenPipeline Migration | **Notebook:** 8 of 10 | **Created:** December 2025 | **Last Updated:** 12/28/2026

---

## Table of Contents

1. [Understanding Masking](#understanding-masking)
2. [Built-in Masking Patterns](#built-in-masking-patterns)
3. [Custom Masking with replacePattern](#custom-masking-with-replacepattern)
4. [Compliance Patterns](#compliance-patterns)
5. [Field Removal for Security](#field-removal-for-security)
6. [Validating Masking](#validating-masking)
7. [Testing Masking in DPL Architect](#testing-masking-in-dpl-architect)
8. [Best Practices](#best-practices)
9. [Complete Security Pipeline Example](#complete-security-pipeline-example)

---

## Learning Objectives

By completing this notebook, you will:

1. Configure masking processors for PII protection
2. Use built-in and custom masking patterns
3. ⭐ **NEW:** Implement GDPR compliance checklist
4. ⭐ **NEW:** Implement HIPAA compliance checklist
5. ⭐ **NEW:** Implement PCI-DSS compliance checklist
6. ⭐ **NEW:** Implement SOC 2 compliance checklist
7. Validate masking effectiveness
8. Design complete security pipelines

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail and OpenPipeline access — Managed is not covered by this series |
| **Permissions** | `settings:objects:read` and `settings:objects:write` (OpenPipeline configuration) |
| **API Access** | `storage:logs:read`, with `storage:buckets:read`, for the DQL queries |
| **DPL Architect** | Access to `https://{env}.apps.dynatrace.com/ui/apps/dynatrace.dpl.architect` |
| **Knowledge** | OPMIG-01 through OPMIG-07; understanding of compliance requirements (PCI, HIPAA, GDPR) |

> <sub>**Sources:** [Permissions in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup/assign-permissions-in-grail) — *"Besides granting access to buckets, you also need to configure table permissions."*; table row *"logs storage:logs:read fetch"*.</sub>

---

## Security Stage Overview

Place masking processors **first within the Processing stage**, before any processor that copies or parses the sensitive field. Masking is not automatic: a processor listed ahead of the masking processor sees the raw value.

**Routing runs before any pipeline processor**, so routing matchers see the value as ingested — keep PII out of routing conditions, or mask at capture (OneAgent-side masking) when the value must never reach Dynatrace. Pre-processing is the only stage that runs earlier (it *"runs after primary Grail tag rules and after data is ingested, but before routing"*). Pre-processing you configure yourself is available on custom ingest sources only, and *"Custom ingest sources are available for the generic events, SDLC events, and security events configuration scopes"*. For those events, a processor there can mask a value before routing sees it. For logs, keep the value out of routing conditions or mask at capture.

Masking at capture is not limited to OneAgent. *"If you send logs to Dynatrace using Fluent Bit, OpenTelemetry, or the Log Ingest API and need to mask sensitive data at capture"*, the masking page says to *"mask your data by configuring a log producer"* or *"set up a log shipper or forwarder that masks sensitive data before it's sent to Dynatrace."* SaaS 1.352 and ActiveGate 1.351 (staged rollouts from 12/01/2026) add Edge Processing: *"You can now process logs that Dynatrace collects from OneAgent, extensions, and the REST API before they leave your environment."* Edge Processing on host-based or Kubernetes ActiveGates *"sends logs through a Bindplane gateway that you run"*, and one of its uses is to *"mask sensitive attributes to support your compliance and data residency requirements."* Verify it has reached your tenant and your ActiveGates before relying on it. Until then, OneAgent-side or shipper masking remains the working path.

> <sub>**Sources:** [Mask sensitive data in logs (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-use-cases/methods-of-masking-sensitive-data) — *"Set up a log shipper or forwarder that masks sensitive data before it's sent to Dynatrace."*; [What's new in SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"You can now process logs that Dynatrace collects from OneAgent, extensions, and the REST API before they leave your environment."*; [What's new in ActiveGate 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/activegate/sprint-351) — *"Edge Processing on host-based or Kubernetes ActiveGates sends logs through a Bindplane Gateway that you run"*</sub>

![Place masking first in the Processing stage](images/masking-order.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Stage | Contents | PII Status |
|-------|----------|------------|
| Incoming | card: 4111-..., email: user@... | ⚠️ Contains PII |
| After Masking | card: [CC_REDACTED], email: [EMAIL_REDACTED] | ✅ PII Protected |
| Remaining Stages | Drop, Process, Extract, Store | ✅ Safe (no PII) |
-->

### Why Masking First?

| Order | Reason |
|-------|--------|
| **Before parsing** | Sensitive data never extracted to fields |
| **Not before routing** | Routing precedes every pipeline processor — keep PII out of routing conditions |
| **Before storage** | Compliance-safe from the start |
| **Before extraction** | Metrics/events don't contain PII |

> <sub>**Sources:** [Routing in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/routing) — *"After data is ingested (and optionally pre-processed), it's routed to pipelines."*; [Data flow (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow) — *"Fields that you extract or restructure during pre-processing are available for routing matching conditions"*, *"Custom ingest sources are available for the generic events, SDLC events, and security events configuration scopes."*; [Pipelines in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/pipelines) — *"The processor order in the stage; each processor output becomes the input for the next one."* **Derived:** masking in pre-processing combines *"You add processors and they run in the order you list them"* (Data flow) with the routing-conditions quote.</sub>

---

<a id="understanding-masking"></a>
## Understanding Masking
### What Masking Does

Masking replaces sensitive patterns with redacted values:

**Before:**
```text
User email: john.doe@example.com, card: 4111-1111-1111-1111
```

**After:**
```text
User email: [EMAIL_REDACTED], card: [CC_REDACTED]
```

### Masking with a DQL processor

Masking is done with a **DQL** processor (`replacePattern`, or `fieldsRemove` for whole fields); there is no dedicated masking processor type. A masking processor is configured as:

| Field | Description |
|-------|-------------|
| **Processor type** | DQL |
| **Name** | Descriptive name for the mask |
| **Matching condition** | When to apply masking (`true` for all records) |
| **Definition** | One `fieldsAdd <field> = replacePattern(<field>, "<DPL pattern>", replacement: "<text>")` per field to mask, joined with `\|` |

> <sub>**Sources:** [Stages and processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"The following table lists alphabetically all available processors in a pipeline."* **Derived:** none of the processors in that table is a masking type; DQL is the one that runs `replacePattern`.</sub>

### Masking vs. Dropping

| Action | Use When |
|--------|----------|
| **Mask** | Need the record, just hide sensitive parts |
| **Drop** | Entire record is not needed |

---

<a id="built-in-masking-patterns"></a>
## Built-in Masking Patterns
OpenPipeline includes pre-built matchers for common sensitive data.

### Credit Card Numbers

**DPL Pattern:**
```text
!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]
<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]
```

**Matches:**
- `4111111111111111`
- `4111-1111-1111-1111`
- `4111 1111 1111 1111`
- `card%3D4111111111111111` (second pattern: a number after a URL-encoded character)

**Masking Processor (DQL):**
```dql
// Name: Mask Credit Cards · Matching condition: true
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd message = replacePattern(message, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd message = replacePattern(message, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
```

> **Bound `CREDITCARD`.** On its own, the matcher finds a Luhn-valid digit run wherever it sits, including inside a UUID: `req 9cbcb510-8833-4981-87ab-1234567890ab ok` becomes `req 9cbcb[CC_REDACTED]ab-1234567890ab ok`. On a validation tenant, 1,366 of the 1,541 log records a bare `CREDITCARD` changed in 15 minutes were IDs, not card numbers (10/12/2026), and an ingest processor would have corrupted every one of them, forward-only. The negative lookbehind `!<<` and lookahead `!>>` reject a match that touches a letter, digit or hyphen. The UUID is then left intact, and the three formats above, plus `x=4111111111111111,y`, are still masked (verified 10/12/2026).
>
> **Cover URL-encoded text.** Percent-encoding ends in a letter or digit (`%3D`, `%20`), so the bounded pattern alone rejects `card%3D4111111111111111` and the number is **stored in clear**. The second statement matches a value directly after `%XX`. The same gap affects the SSN and IP masks, which carry the same second statement. With both statements, `card%3D4111111111111111`, `ssn%3D123-45-6789` and `ip%3D10.1.2.3` are masked, and a UUID, a `%2F` followed by a UUID, and an ARN stay intact (verified 12/23/2026 with `data record(...)` in a query; test it in your processor before relying on it).

### Email Addresses

> **There is no built-in `EMAIL` matcher in DPL.** A pattern of `EMAIL` is rejected with
> `Named pattern element 'EMAIL' is not valid`, so a masking processor built on it never
> redacts anything. Use the hand-rolled character-class pattern below.

**DPL Pattern:**
```text
[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*
```

**Matches:**
- `user@example.com`
- `first.last@company.org`
- `a-b_c%d+e@sub.domain.co.uk`

**Masking Processor (DQL):**
```dql
// Name: Mask Emails · Matching condition: true
fieldsAdd content = replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[EMAIL_REDACTED]")
| fieldsAdd message = replacePattern(message, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[EMAIL_REDACTED]")
```

> **Note:** the domain class includes `.`, so a sentence-final period is absorbed into the
> match (`mail x@y.io.` → `mail [EMAIL_REDACTED]`). That over-masks by one character rather
> than under-masking — the safe direction for PII.
>
> The domain must contain a dot followed by a letter, so `name@version` package strings (`lodash@4.17.21`) and `Class@hash` object identities (`com.foo.Bar@1a2b3c`) are left intact. The trade-off: an address at a bare host (`root@localhost`) is not masked. If your logs carry those, keep a looser domain class such as `'@' [a-zA-Z0-9.-]+` and accept that it also rewrites version and hash tokens (verified 12/15/2026 with `data record(...)`).

### IP Addresses

**DPL Pattern:**
```text
IPADDR
IPV4ADDR
IPV6ADDR
```

**Masking Processor (DQL):**
```dql
// Name: Mask IP Addresses · Matching condition: true
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd client_ip = replacePattern(client_ip, "IPADDR", replacement: "[IP_REDACTED]")
| fieldsAdd remote_addr = replacePattern(remote_addr, "IPADDR", replacement: "[IP_REDACTED]")
```

> **Note:** the lookbehind leaves `:` out on purpose, so an address after a colon is masked
> (`client:10.0.0.1` → `client:[IP_REDACTED]`, `inet addr:192.168.1.20` → `inet addr:[IP_REDACTED]`).
> ARNs (`arn:aws:s3:us-east-1::bucket`), MAC addresses and timestamps stay intact. A dotted version after a
> colon, such as `rv:1.9.2.20` in a Firefox user agent, is masked too: over-masking, the safe direction for PII.

### Phone Numbers (Custom Pattern)

**DPL Pattern:**
```text
'(' [0-9]{3} ')' SPACE? [0-9]{3} '-' [0-9]{4}
```

> **`INT` does not accept a `{n}` quantifier** — it supports only `*` and `+`, and
> `INT{3}` fails with `INT only supports '*' (nullable) and '+' (not nullable) quantifiers`.
> Use a `[0-9]{n}` character class for fixed-width digit runs.

**Matches:**
- `(555) 123-4567`
- `(555)123-4567`

---

<a id="custom-masking-with-replacepattern"></a>
## Custom Masking with replacePattern
The `replacePattern` function enables custom masking using DPL patterns.

### Syntax

```dql
fieldsAdd content = replacePattern(content, "PATTERN", replacement: "REPLACEMENT")
```

### Example: Mask SSN

**Pattern:** SSN format `123-45-6789`

```dql
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", replacement: "[SSN_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", replacement: "[SSN_REDACTED]")
```

### Example: Mask API Keys

**Pattern:** Keys starting with `key_`, masked through to the next whitespace

```dql
fieldsAdd content = replacePattern(content, "'key_' NSPACE", replacement: "[API_KEY_REDACTED]")
```

> **Why not `'key_' WORD`?** `WORD` matches a greedy run of alphanumerics and underscores,
> but stops at `-`. Against `key_XY-99` it yields `[API_KEY_REDACTED]-99`, leaving part of
> the secret in the log. `NSPACE` consumes to the next whitespace and masks the whole token.

### Example: Mask Bearer Tokens

**Pattern:** Bearer tokens in Authorization headers

```dql
fieldsAdd content = replacePattern(content, "'Bearer ' NSPACE", replacement: "Bearer [TOKEN_REDACTED]")
```

### Example: Mask Passwords in URLs

**Pattern:** Password parameter in query strings

```dql
fieldsAdd content = replacePattern(content, "'password=' [^& \\t\\r\\n]+", replacement: "password=[REDACTED]")
```

> **Why not `'password=' LD:pwd ('&'|EOL)`?** It only masks when another parameter follows. On `…?user=bob&password=hunter2`, with the password last, it matched nothing and the password was **stored in clear** (verified 10/02/2026). The DPL character class `[^& \t\r\n]+` (written `\\t\\r\\n` inside the DQL string) stops at the next `&`, space, tab or line break and masks both cases. Do not write `\s` in the class: on a live tenant it matched a literal `s`, so `[^&\s]+` cut `hunter2 user=x` to `[REDACTED]ser=x` and left `password=secret123` unmasked (verified 11/21/2026).

### Chaining Multiple Masks

```dql
// Apply multiple masks in sequence
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd content = replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[EMAIL_REDACTED]")
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
```

This chain is shown in one block for reading. In a pipeline, put each data family in its own DQL processor, as in the Complete Security Pipeline Example.

**Check that the processor stays active.** *"OpenPipeline automatically disables DQL processors that are too complex,"* and the docs advise: *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups."* These masks use lookbehind and lookahead bounds, and some use a `?` or a group of alternatives. After you deploy a processor, run the leak check in this notebook on newly ingested data. A non-zero count means records are reaching storage unmasked, whatever the cause.

> <sub>**Sources:** [Processing stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/processing-stage) — *"OpenPipeline automatically disables DQL processors that are too complex."*, *"Avoid lookahead, lookbehind, optional markers (`?`), and large alternative groups"*; [Credit card (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-credit-card) — *"encodings (when submitted in the URL)"*</sub>

---

<a id="compliance-patterns"></a>
## Compliance Patterns
> **End a key=value mask with `NSPACE`, not `LD`.** A trailing `LD` runs to the end of the line, so `'userId=' LD:uid` turns `userId=u-77 action=view status=OK` into `userId=[USER_REDACTED]` — everything after the key is destroyed, including fields you parse later. `NSPACE` stops at the next space (verified 10/02/2026). If a value can contain spaces, close the pattern with its delimiter instead.

### PCI-DSS Compliance

**Requirements:**
- Mask all Primary Account Numbers (PANs)
- Mask CVV/CVC codes
- Mask cardholder names when combined with PANs

**Pipeline Configuration:**

```dql
// Mask credit card numbers
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[PAN_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[PAN_REDACTED]")
// Mask CVV/CVC digits after the key in key=, key: and JSON forms; the key name is kept
| fieldsAdd content = replacePattern(content, "<<(('cvv' | 'CVV' | 'Cvv' | 'cvc' | 'CVC') '2'? [^0-9A-Za-z]{1,5}) [0-9]+", replacement: "[REDACTED]")
```

### GDPR Compliance

**Requirements:**
- Mask personal identifiers (emails, phone numbers)
- Mask IP addresses (considered PII in EU)
- Mask names when identifiable

**Pipeline Configuration:**

```dql
// Mask emails
fieldsAdd content = replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[PII_REDACTED]")
// Mask IP addresses
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
// Mask user IDs
| fieldsAdd content = replacePattern(content, "'userId=' NSPACE", replacement: "userId=[USER_REDACTED]")
```

### HIPAA Compliance

**Requirements:**
- Mask Protected Health Information (PHI)
- Mask patient identifiers
- Mask medical record numbers

**Pipeline Configuration:**

```dql
// Mask patient IDs
fieldsAdd content = replacePattern(content, "'patientId=' NSPACE", replacement: "patientId=[PHI_REDACTED]")
// Mask MRNs
| fieldsAdd content = replacePattern(content, "'mrn=' NSPACE", replacement: "mrn=[PHI_REDACTED]")
// Mask SSNs
| fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", replacement: "[SSN_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", replacement: "[SSN_REDACTED]")
```

### SOC 2 Compliance

**Requirements:**
- Mask credentials and secrets
- Mask authentication tokens
- Audit access to sensitive data

**Pipeline Configuration:**

```dql
// Mask passwords. DPL literals are case-sensitive, so list each casing; <<(…) keeps the key name
fieldsAdd content = replacePattern(content, "<<(('password' | 'PASSWORD' | 'Password' | 'passwd' | 'pwd') ' '{0,2} [:=] ' '{0,2}) NSPACE", replacement: "[REDACTED]")
// Mask API keys and tokens (token= also covers access_token=)
| fieldsAdd content = replacePattern(content, "<<(('api_key' | 'API_KEY' | 'apiKey' | 'apikey' | 'APIKEY' | 'token' | 'TOKEN') ' '{0,2} [:=] ' '{0,2}) NSPACE", replacement: "[REDACTED]")
// Mask JSON-quoted secrets: "password":"…", "api_key": "…"
| fieldsAdd content = replacePattern(content, "<<('\"' ('password' | 'passwd' | 'api_key' | 'apiKey' | 'apikey' | 'token' | 'secret') '\"' ' '* ':' ' '* '\"') [^\"]+", replacement: "[REDACTED]")
// Mask tokens
| fieldsAdd content = replacePattern(content, "'Bearer ' NSPACE", replacement: "Bearer [REDACTED]")
```

> **DPL literals are case-sensitive.** The SOC 2 key list used to cover `api_key=`, `apiKey=` and `API_KEY=` only, so `apikey=`, `token=`, `PASSWORD=` and JSON-quoted keys such as `{"password":"hunter2"}` were stored in clear. The statements above mask all of them and keep each key name; `monkey=banana` is left alone (verified 10/12/2026 with `data record(...)`). List every casing your applications emit, or match a key in any casing with an `ENUM` matcher and `cis=true` ([ENUM (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-pattern-language/log-processing-enum) — *"Matches string values case-insensitively, so `error`, `Error`, and `ERROR` all match the same enum key."*): `<<(ENUM{'password'=1, 'passwd'=2, 'pwd'=3}(cis=true) '=') NSPACE` masked `PassWord=` and `Pwd=`, which the password statement above left in clear (verified 12/14/2026 with `replacePattern` in a query; test it in your processor before relying on it). Keep a separate statement for JSON-quoted keys. A sequence inside an alternation needs its own parentheses: `<<(('token' | 'TOKEN') '=')`, not `<<('token' '=' | …)`.

---

<a id="field-removal-for-security"></a>
## Field Removal for Security
Sometimes it's better to remove entire fields rather than mask values.

### Using fieldsRemove

```dql
// Remove sensitive fields entirely
fieldsRemove password, secret, api_key, token, authorization
```

### When to Remove vs. Mask

| Scenario | Action |
|----------|--------|
| Field always contains sensitive data | Remove |
| Only some values are sensitive | Mask |
| Need to know field existed | Mask with placeholder |
| Compliance requires no trace | Remove |

### Conditional Field Removal

Apply removal only when field contains sensitive patterns:

```dql
// Remove field only if it contains a pattern
fieldsAdd authorization = if(contains(authorization, "Bearer"), null, else: authorization)
```

---

<a id="validating-masking"></a>
## Validating Masking
After configuring masking, verify it's working correctly.

> ⚠️ **Important:** Test with sample data before deploying to production.

```dql
// Check for any remaining card numbers in stored logs — if masking works, this returns 0 rows.
// replacePattern() finds a CREDITCARD match anywhere; matchesPhrase(content, "4111") would not,
// because an unbroken 16-digit number is a single token that "4111" never equals.
// The !<< / !>> bounds keep digit runs inside UUIDs from counting as cards.
// The second pattern catches a card number right after a URL-encoded character (card%3D4111…).
fetch logs, from: now() - 24h
| filter replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content
    or replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "") != content
| fields timestamp, log.source, dt.openpipeline.pipelines
| limit 10
```

```dql
// Check for any remaining email addresses — if masking works, this returns 0 rows.
// Uses the same DPL pattern as the masking processor, so it finds any address, not a fixed domain list.
fetch logs, from: now() - 24h
| filter replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "") != content
| fields timestamp, log.source, dt.openpipeline.pipelines
| limit 10
```

```dql
// Verify redaction placeholders are present
// This confirms masking is actively working
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| filter contains(content, "_REDACTED]") or contains(content, "[REDACTED]")
| summarize {masked_count = count()}, by: {dt.openpipeline.pipelines}
| sort masked_count desc
```

```dql
// Sample masked logs to verify format
fetch logs, from: now() - 24h
| filter contains(content, "REDACTED")
| fields timestamp, content
| limit 20
```

```dql
// Audit: Count masked records by pipeline and type
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before summarize (a record then counts once per pipeline).
fetch logs, from: now() - 24h
| fieldsAdd has_cc_mask = contains(content, "[CC_REDACTED]"),
           has_email_mask = contains(content, "[EMAIL_REDACTED]"),
           has_ip_mask = contains(content, "[IP_REDACTED]"),
           has_pii_mask = contains(content, "[PII_REDACTED]"),
           has_pan_mask = contains(content, "[PAN_REDACTED]"),
           has_ssn_mask = contains(content, "[SSN_REDACTED]"),
           has_phi_mask = contains(content, "[PHI_REDACTED]"),
           has_token_mask = contains(content, "[TOKEN_REDACTED]"),
           has_apikey_mask = contains(content, "[API_KEY_REDACTED]"),
           has_user_mask = contains(content, "[USER_REDACTED]"),
           // [REDACTED] alone: the SOC 2 password, API-key and Bearer masks and the CVV mask
           has_generic_mask = contains(content, "[REDACTED]")
| summarize {
    total = count(),
    cc_masked = countIf(has_cc_mask),
    email_masked = countIf(has_email_mask),
    ip_masked = countIf(has_ip_mask),
    pii_masked = countIf(has_pii_mask),
    pan_masked = countIf(has_pan_mask),
    ssn_masked = countIf(has_ssn_mask),
    phi_masked = countIf(has_phi_mask),
    token_masked = countIf(has_token_mask),
    apikey_masked = countIf(has_apikey_mask),
    user_masked = countIf(has_user_mask),
    generic_masked = countIf(has_generic_mask)
  }, by: {dt.openpipeline.pipelines}
```

```dql
// Check for SSN-shaped values (###-##-####) that masking missed — should return 0 rows
fetch logs, from: now() - 24h
| filter replacePattern(content, "!<<[0-9A-Za-z-] [0-9]{3} '-' [0-9]{2} '-' [0-9]{4} !>>[0-9A-Za-z-]", replacement: "") != content
| fields timestamp, log.source, dt.openpipeline.pipelines
| limit 50
```

---

<a id="testing-masking-in-dpl-architect"></a>
## Testing Masking in DPL Architect
Before deploying masking rules, test them:

1. Open **DPL Architect** in Dynatrace
2. Paste sample log with sensitive data
3. Test your DPL pattern matches correctly
4. Verify replacement produces expected output

### Test Cases to Include

| Test Case | Input | Expected Output |
|-----------|-------|------------------|
| Credit card | `4111-1111-1111-1111` | `[CC_REDACTED]` |
| Credit card no dashes | `4111111111111111` | `[CC_REDACTED]` |
| Email | `user@example.com` | `[EMAIL_REDACTED]` |
| IPv4 | `192.168.1.1` | `[IP_REDACTED]` |
| IPv6 | `2001:db8::1` | `[IP_REDACTED]` |
| Mixed content | Multiple patterns | All redacted |

---

<a id="best-practices"></a>
## Best Practices
### Masking Configuration

| Practice | Reason |
|----------|--------|
| Keep PII out of routing conditions | Routing runs before any pipeline processor, so routing matchers see the value as ingested (only pre-processing runs earlier; you can configure it only on custom ingest sources, which cover generic, SDLC and security events, not logs) |
| Use descriptive placeholders | Aids troubleshooting |
| Test patterns thoroughly | Avoid over/under masking |
| Document masking rules | Compliance audits |

### Pattern Design

| Practice | Reason |
|----------|--------|
| Be specific | Avoid false positives |
| Handle variations | Same data, different formats |
| Use built-in matchers | Pre-tested, reliable |
| Chain patterns | Cover all sensitive data |

### Compliance

| Practice | Reason |
|----------|--------|
| Document all masking | Audit trail |
| Regular pattern review | New data sources |
| Test with real samples | Ensure effectiveness |
| Monitor for leaks | Continuous validation |

### Performance

| Practice | Reason |
|----------|--------|
| Apply to specific fields | Faster than all fields |
| Use matching conditions | Skip unneeded records |

---

<a id="complete-security-pipeline-example"></a>
## Complete Security Pipeline Example
### Pipeline: `payment-logs-secure`

**Masking Processor 1: Credit Cards** (DQL processor, matching condition `true`)
```dql
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z-] CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) CREDITCARD !>>[0-9A-Za-z-]", replacement: "[CC_REDACTED]")
| fieldsAdd card_number = replacePattern(card_number, "CREDITCARD", replacement: "[CC_REDACTED]")
```

**Masking Processor 2: CVV Codes**
```dql
fieldsAdd content = replacePattern(content, "<<(('cvv' | 'CVV' | 'Cvv' | 'cvc' | 'CVC') '2'? [^0-9A-Za-z]{1,5}) [0-9]+", replacement: "[REDACTED]")
```

**Masking Processor 3: Emails** (DQL processor, matching condition `true`)
```dql
fieldsAdd content = replacePattern(content, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[EMAIL_REDACTED]")
| fieldsAdd customer_email = replacePattern(customer_email, "[a-zA-Z0-9._%+-]+ '@' [a-zA-Z0-9-]+ '.' [a-zA-Z] [a-zA-Z0-9.-]*", replacement: "[EMAIL_REDACTED]")
```

**Masking Processor 4: IP Addresses** (DQL processor, matching condition `true`)
```dql
fieldsAdd content = replacePattern(content, "!<<[0-9A-Za-z.-] IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd content = replacePattern(content, "<<('%' [0-9A-Fa-f]{2}) IPADDR !>>[0-9A-Za-z-]", replacement: "[IP_REDACTED]")
| fieldsAdd client_ip = replacePattern(client_ip, "IPADDR", replacement: "[IP_REDACTED]")
| fieldsAdd remote_addr = replacePattern(remote_addr, "IPADDR", replacement: "[IP_REDACTED]")
```

**Masking Processor 5: Auth Tokens**
```dql
fieldsAdd content = replacePattern(content, "'Bearer ' NSPACE", replacement: "Bearer [TOKEN_REDACTED]")
| fieldsRemove authorization, auth_token
```

### Pipeline Verification Query

```dql
// Verify complete masking for payment-logs pipeline
fetch logs, from: now() - 1h
// dt.openpipeline.pipelines is an array of "<scope>:<pipeline id>" strings, so == never matches
| filter matchesValue(dt.openpipeline.pipelines, "*payment-logs-secure*")
| summarize {
    total = count(),
    with_cc = countIf(contains(content, "[CC_REDACTED]")),
    with_email = countIf(contains(content, "[EMAIL_REDACTED]")),
    with_ip = countIf(contains(content, "[IP_REDACTED]")),
    with_token = countIf(contains(content, "[TOKEN_REDACTED]")),
    with_cvv = countIf(contains(content, "[REDACTED]"))
  }
```

---

## Next Steps

Now that security is configured, complete your migration:

| Notebook | Focus Area |
|----------|------------|
| **OPMIG-09** | Troubleshooting & Validation |

---

## References

- [processing-examples, masking (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/use-cases/processing-examples#mask-data)
- [string-functions, replacePattern (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/string-functions)
- [methods-of-masking-sensitive-data (DT docs)](https://docs.dynatrace.com/latest/ingest/logs/lma-use-cases/methods-of-masking-sensitive-data)
- [data-privacy-and-security (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy)
- [data-privacy (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
