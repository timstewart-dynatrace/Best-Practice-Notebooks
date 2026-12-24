# SPANS-02: Querying Spans with DQL

> **Series:** SPANS — Distributed Tracing and Spans | **Notebook:** 2 of 8 | **Created:** December 2025 | **Last Updated:** 12/24/2026

## Mastering Span Queries in Dynatrace
This notebook covers essential techniques for querying and filtering span data to find exactly what you need. You'll learn to filter by service, operation, and attributes to quickly locate relevant traces.

---

## Table of Contents

1. [DQL is NOT SQL!](#dql-is-not-sql)
2. [Filtering by Service](#filtering-by-service)
3. [Filtering by Span Kind](#filtering-by-span-kind)
4. [Filtering by Operation Name](#filtering-by-operation-name)
5. [String Matching Functions](#string-matching-functions)
6. [Finding Specific Traces](#finding-specific-traces)
7. [HTTP Span Queries](#http-span-queries)
    - [RPC and gRPC Span Queries](#rpc-and-grpc-span-queries)
8. [Database Span Queries](#database-span-queries)
9. [Working with NULL Values](#working-with-null-values)
10. [Combining Multiple Filters](#combining-multiple-filters)
11. [Request Attributes on Spans](#request-attributes-on-spans)

---


## Prerequisites

Before starting this notebook, ensure you have:

- ✅ Completed **SPANS-01: Fundamentals**
- ✅ Access to a Dynatrace environment with span data
- ✅ Permission to read spans (`storage:spans:read`, plus `storage:buckets:read`)

<a id="dql-is-not-sql"></a>
## 1. DQL is NOT SQL!
⚠️ **CRITICAL:** DQL has different syntax from SQL. Memorize these differences:

![DQL Pipeline Model](images/02-dql-pipeline-spans.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| DQL Stage | Purpose | Example |
|-----------|---------|---------|
| fetch | Retrieve data source | fetch spans |
| filter | Narrow down records | filter span.kind == "server" |
| fieldsAdd | Compute new fields | fieldsAdd duration_ms = duration / 1ms |
| summarize | Aggregate data | summarize n = count(), by:{dt.service.name} |
| sort | Order results | sort duration desc |
| limit | Restrict output | limit 100 |
-->

### Key Differences

| Concept | SQL | DQL |
|---------|-----|-----|
| **Arrays** | `('a', 'b')` parentheses | `{"a", "b"}` curly braces |
| **Comparison** | `=` single equals | `==` double equals |
| **String quotes** | `'single quotes'` | `"double quotes"` |
| **NULL checks** | `IS NULL` / `IS NOT NULL` | `isNull()` / `isNotNull()` |
| **Membership** | `IN (...)` | `in(field, {...})` |
| **Grouping** | `GROUP BY` | `by: {...}` in summarize |

---

<a id="filtering-by-service"></a>
## 2. Filtering by Service
Filter spans to focus on specific services. Use `dt.service.name` for the service name and `dt.smartscape.service` for the service ID.

> 💡 **Tip:** On the validation tenant both were set on every span in an hour (613,544 of 613,544, 12/07/2026), while `service.name` — the OpenTelemetry attribute — was set on every OpenTelemetry span but on only about 1% of OneAgent spans. `dt.entity.service` still carries the same ID but is `deprecated` in the semantic dictionary.

> <sub>**Dictionary:** `dt.service.name` (`stable`; the dictionary describes it as equal to the Smartscape service node name); `dt.smartscape.service` (`stable`); `service.name` (`stable`); `dt.entity.service` (`deprecated`), read 10/02/2026.</sub>

```dql
// Filter spans for a specific service using exact match
fetch spans, from:-1h
| filter dt.service.name == "checkout"
| fields start_time, span.name, span.kind, duration
| sort start_time desc
| limit 50
```

```dql
// Use in() with curly braces {} for multiple values (NOT parentheses!)
fetch spans, from:-1h
| filter in(dt.service.name, {"checkout", "payment", "cart"})
| fields start_time, dt.service.name, span.name, span.kind, duration
| sort start_time desc
| limit 100
```

```dql
// Count spans by service ID
fetch spans, from:-1h
| filter isNotNull(dt.smartscape.service)
| summarize {span_count = count()}, by: {dt.smartscape.service}
| sort span_count desc
| limit 20
```

---

<a id="filtering-by-span-kind"></a>
## 3. Filtering by Span Kind
Filter spans based on their role in the distributed transaction.

⚠️ **IMPORTANT:** `span.kind` values are **lowercase**!

| Kind | Description | Use Case |
|------|-------------|----------|
| `"server"` | Handles incoming request | Find inbound API calls |
| `"client"` | Makes outgoing request | Find calls to dependencies |
| `"internal"` | Internal processing | Find business logic |
| `"producer"` | Sends async message | Find message publishers |
| `"consumer"` | Receives async message | Find message consumers |

```dql
// Find all SERVER spans (inbound requests)
// Note: "server" is lowercase, not "SERVER"
fetch spans, from:-1h
| filter span.kind == "server"
| fields start_time, dt.service.name, span.name, duration
| sort duration desc
| limit 50
```

```dql
// Find CLIENT spans (outbound calls to dependencies)
fetch spans, from:-1h
| filter span.kind == "client"
| fields start_time, dt.service.name, span.name, duration
| sort duration desc
| limit 50
```

```dql
// Count spans by kind to understand your traffic patterns
fetch spans, from:-1h
| summarize {span_count = count()}, by: {span.kind}
| sort span_count desc
```

---

<a id="filtering-by-operation-name"></a>
## 4. Filtering by Operation Name
Find spans for specific operations or endpoints using the `span.name` attribute:

```dql
// Find spans for a specific operation/endpoint
fetch spans, from:-1h
| filter contains(span.name, "checkout")
| fields start_time, dt.service.name, trace.id, span.name, duration, span.status_code
| sort start_time desc
| limit 50
```

```dql
// Find all POST operations (write operations)
fetch spans, from:-1h
| filter startsWith(span.name, "POST")
| fields start_time, dt.service.name, span.name, duration, span.status_code
| sort start_time desc
| limit 50
```

### 4.1. Endpoint Names (Enhanced Endpoints)

`span.name` is whatever the instrumentation set — a templated route for some frameworks, a literal path for others — so it is a poor key for "which endpoint was slow". **Endpoints** are Dynatrace's answer: the semantic dictionary describes `endpoint.name` as derived from endpoint detection rules and detected exclusively on request root spans. **Enhanced endpoints for SDv1** brings that endpoint model, and per-endpoint `dt.service.request.*` metrics, to services detected with Service Detection v1.

| Environment created in | Enhanced endpoints available in | Default | Configurable? |
|---|---|---|---|
| Dynatrace 1.329 and earlier | 1.333+ | Off | Yes — *Settings → Process and contextualize → Services → Service detection v1* |
| Dynatrace 1.330 – 1.332 | 1.330+ | On | Yes |
| Dynatrace 1.333+ | 1.330+ | On | No — *"always on"* |

**Practical impact on DQL queries:**

| Without Enhanced Endpoints | With Enhanced Endpoints |
|---|---|
| Unmarked requests aggregated into one `NON_KEY_REQUEST` bucket | Each detected endpoint gets its own `dt.service.request.*` metrics |
| No endpoint field to group by on SDv1 services | `endpoint.name` on request root spans, named from `http.route` where the framework provides it |

**Filtering rule of thumb:**
- Group and filter by `endpoint.name` on request root spans (`isNotNull(endpoint.name)`) when you mean "endpoint". Use `span.name` for the raw operation name.
- On `span.name`, prefer `contains()` / `startsWith()` on the path stem over equality with a literal URL — span names differ by framework and instrumentation.
- For services without the `http.route` span attribute (often Nginx, Apache, IIS in front of a backend), Enhanced endpoints derives a fallback route from the URL path (SaaS 1.341+): *"For services that don't emit an http.route span attribute, Dynatrace derives a fallback route based on the URL path."* It is included out of the box only where Enhanced endpoints was first activated on SaaS 1.341+; where it was activated on 1.340 or earlier, *"automatic naming for services without http.route is not enabled by default"* and the account team turns it on. Where it is off, or the URL path's first segment looks volatile, endpoints may still collapse to `GET /*`. Use request-naming rules to recover named endpoints — see [Enhanced endpoints for SDv1 (DT docs)](https://docs.dynatrace.com/latest/observe/services/service-detection-v1/enhanced-endpoints-sdv1).

> **Changed (SaaS 1.346 — staged rollout from 08/25/2026): fewer `/*` endpoints on SDv2.** Verbatim: *"SDv2 now derives a `http.route` in cases where OneAgent sent the fallback value of `/*`."* On services detected by **SDv2**, endpoints that previously collapsed to `GET /*` may now carry a real derived route — which is the outcome you want, and also a change in the data your saved queries match against. Two things to check once it reaches your tenant: queries or dashboards that **filter for `/*`** as a proxy for "unnamed endpoint" will match fewer rows (that population is shrinking by design, not disappearing), and any **request-naming rule you added purely to work around `/*`** may now be redundant or, worse, competing with a derived route. The `isNull(http.route)` diagnostic in §9 finds routes that are missing entirely. A route that Dynatrace derived carries `supportability.is_http_route_derived == true` (the semantic dictionary: derived from `url.path` by Dynatrace rather than sent by instrumentation), so the §9 query checks both. SDv1 services are unaffected by this 1.346 change; on SDv1 the 1.341 fallback above applies where it is enabled.

> **Following on (SaaS 1.347 — staged rollout from 09/16/2026): those derived routes now participate in matching.** Calculated `http.route` values are included in URL path pattern-matching conditions, so a request-naming or service-detection rule written against a URL path can now match on a route that OneAgent never sent. Combined with the 1.346 derivation above, a rule that matched nothing while endpoints collapsed to `/*` can start matching without anyone editing it — review URL path pattern conditions for intended behaviour rather than assuming they are inert.

> **Also in SaaS 1.347 (staged rollout from 09/16/2026): derived routes keep volatile segments as typed placeholders.** For customers using URL truncation (Service Detection v2, or Service Detection v1 with enhanced endpoint naming enabled), verbatim: *"volatile segments are no longer dropped. Instead, they’re replaced with typed placeholders, and path processing continues for the full path"* — `{id}` for a numeric or ID segment, `{token}` for a hex or token segment. A route that used to be truncated at its first volatile segment now runs its full length, so a filter or dashboard written against the truncated form stops matching. The Enhanced endpoints for SDv1 page still describes the earlier truncation, including the `/*` fallback when the first segment is volatile. Verify which form your tenant produces by grouping derived routes (`supportability.is_http_route_derived == true`) by `http.route`; until 1.347 reaches your tenant, the truncating behaviour above is what you will observe.

**Services not affected:** external services, background activity, queue listeners, key-value stores — Enhanced Endpoints does not create endpoints for these.

> <sub>**Dictionary:** `endpoint.name` (`stable`), read 10/02/2026; `supportability.is_http_route_derived` (`experimental`), read 11/23/2026. **Sources:** [Enhanced endpoints for SDv1 (DT docs)](https://docs.dynatrace.com/latest/observe/services/service-detection-v1/enhanced-endpoints-sdv1), [What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346) — the derived `http.route` change quoted above; [What's new in Dynatrace SaaS 1.347 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-347) — *"URL path pattern matching conditions now also consider calculated HTTP.route values, correcting a previous inconsistency where these values were ignored."*, and the endpoint-naming change for volatile segments quoted above.</sub>

---

<a id="string-matching-functions"></a>
## 5. String Matching Functions
DQL provides several string matching functions:

| Function | Description | Example |
|----------|-------------|----------|
| `contains(field, "text")` | Substring match | `contains(span.name, "user")` |
| `startsWith(field, "text")` | Prefix match | `startsWith(span.name, "GET")` |
| `endsWith(field, "text")` | Suffix match | `endsWith(url.path, ".json")` |
| `matchesPhrase(field, "pattern")` | Wildcard pattern | `matchesPhrase(span.name, "GET /api/*")` |
| `in(field, {"a", "b"})` | Multiple values | `in(span.kind, {"server", "client"})` |

`contains`, `startsWith` and `endsWith` are case-sensitive by default: `contains(span.name, "checkout")` does not match `CheckoutService`. Add `caseSensitive: false` when you do not know the casing. `matchesPhrase` and `matchesValue` are case-insensitive by default.

> <sub>**Sources:** [String functions (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/string-functions) — *"All string matching functions are case sensitive per default."*; `contains`: *"Whether the search should be done in a case sensitive way. The default value is true."*; `matchesPhrase` / `matchesValue`: *"Whether the match should be done case sensitive (default: false)."*</sub>

```dql
// Contains - partial match anywhere in the string
fetch spans, from:-1h
| filter contains(span.name, "Get")
| fields span.name, dt.service.name
| dedup span.name
| limit 20
```

```dql
// startsWith and endsWith - prefix/suffix matching
fetch spans, from:-1h
| filter startsWith(span.name, "GET") or endsWith(span.name, "query")
| fields span.name
| dedup span.name
| limit 20
```

```dql
// matchesPhrase - wildcard pattern matching with *
fetch spans, from:-1h
| filter matchesPhrase(span.name, "GET /api/*")
| fields span.name
| dedup span.name
| limit 20
```

```dql
// Use dedup to see unique span names per service
fetch spans, from:-1h
| filter span.kind == "server"
| fields dt.service.name, span.name
| dedup dt.service.name, span.name
| sort dt.service.name asc
| limit 50
```

---

<a id="finding-specific-traces"></a>
## 6. Finding Specific Traces
Locate all spans belonging to a specific trace:

```dql
// First, find some trace IDs to work with
fetch spans, from:-1h
| filter span.kind == "server"
| fields start_time, trace.id, span.name, dt.service.name
| sort start_time desc
| limit 10
```

```dql
// Find all spans of one trace. The subquery picks the trace of the most recent root server span,
// so the cell runs as-is. To inspect a trace you chose from the cell above, use
//   | filter trace.id == toUid("<trace.id>")
// in place of the in [ ... ] filter. trace.id is a uid: keep the toUid() wrapper — a plain
// string never matches. (Executed 11/11/2026; until then this cell shipped with the filter
// commented out and returned 100 unrelated spans.)
fetch spans, from:-1h
| filter trace.id in [
    fetch spans, from:-1h
    | filter span.kind == "server" and isNull(span.parent_id)
    | sort start_time desc
    | limit 1
    | fields trace.id
  ]
| fields start_time, span.id, span.parent_id, span.name, dt.service.name, duration
| sort start_time asc
| limit 100
```

```dql
// Find root spans (entry points) - spans without a parent
fetch spans, from:-1h
| filter isNull(span.parent_id)
| fields start_time, trace.id, span.name, dt.service.name, duration, span.status_code
| sort start_time desc
| limit 50
```

---

<a id="http-span-queries"></a>
## 7. HTTP Span Queries
Query HTTP-specific span attributes for API troubleshooting:

| Attribute | Description |
|-----------|-------------|
| `http.request.method` | HTTP method (GET, POST, etc.) |
| `http.response.status_code` | HTTP status code (200, 404, 500) |
| `http.route` | URL route pattern (use this, not url.path for aggregation) |
| `url.path` | Full URL path (may contain PII) |

```dql
// Query HTTP spans with response status codes
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| fields start_time, 
         dt.service.name, 
         http.request.method, 
         http.route,
         http.response.status_code,
         duration
| sort start_time desc
| limit 100
```

```dql
// Find HTTP 5xx errors (server errors)
fetch spans, from:-1h
| filter http.response.status_code >= 500 
      and http.response.status_code < 600
| fields start_time, 
         dt.service.name, 
         http.request.method, 
         http.route,
         http.response.status_code,
         span.status_message,
         duration
| sort start_time desc
| limit 50
```

```dql
// Summarize HTTP status codes
fetch spans, from:-1h
| filter isNotNull(http.response.status_code)
| summarize {status_count = count()}, by: {http.response.status_code}
| sort http.response.status_code asc
```

---

<a id="rpc-and-grpc-span-queries"></a>
## 7a. RPC and gRPC Span Queries

Not every service-to-service call is an HTTP request. RPC frameworks — gRPC above all, plus Java RMI, WCF and JAX-WS (for example Apache CXF) — carry their own span attributes, modelled in the semantic dictionary as the **`rpc`** model on the `spans` data object.

### Core `rpc.*` Attributes

| Attribute | Description |
|-----------|-------------|
| `rpc.system` | RPC framework. **Values are not a fixed enum** — see the warning below |
| `rpc.service` | Fully-qualified service name (e.g. `checkout.v1.CheckoutService`) |
| `rpc.method` | Method invoked on that service (e.g. `PlaceOrder`) |
| `rpc.namespace` | Namespace the service is registered under |
| `rpc.grpc.status_code` | gRPC-specific numeric status code (`0` = `OK`) |
| `server.address` / `server.port` | Callee address, same as for HTTP spans |

`span.kind` still tells you which side of the call you are looking at — `server` for the callee, `client` for the caller — so pair it with `rpc.service` / `rpc.method` the same way you pair it with `http.route`.

> **Read `rpc.service` as the interface, not the Dynatrace service.** `rpc.service` is the gRPC service definition from the `.proto` file. It is not `service.name`, and one Dynatrace service commonly exposes several `rpc.service` values.

> ⚠️ **`rpc.system` is instrumentation-supplied, so never filter it with `==`.** The value is whatever the instrumenting library wrote, not a value the platform normalizes. A single tenant surveyed on 07/30/2026 carried **`grpc` and `gRPC` simultaneously** — 110,097 and 8,391 spans in the same hour — alongside `adk`, `apache_axis`, `jersey`, and even bare `1` and `2`. Filtering `rpc.system == "grpc"` there returns a confidently wrong number, quietly missing 7% of gRPC traffic.
>
> Use **`matchesValue(rpc.system, "grpc")`** instead: it is an exact match but **case-insensitive**, so it catches every capitalization without also matching unrelated frameworks the way `contains()` could. Before trusting any `rpc.system` filter in your own tenant, look at what is actually there:
>
> ```dql
> fetch spans, from:-1h
> | filter isNotNull(rpc.system)
> | summarize spans = count(), by:{rpc.system}
> | sort spans desc
> ```

```dql
// Summarize gRPC calls by service and method.
//
// Use matchesValue() rather than == on rpc.system. matchesValue() is an exact but
// CASE-INSENSITIVE match, and real tenants carry more than one spelling: on the
// validation tenant both `grpc` (110,097 spans/hr) and `gRPC` (8,391 spans/hr) are
// present, because the value is whatever the instrumentation set. So
// `rpc.system == "grpc"` silently drops ~7% of gRPC traffic — a wrong number, not an
// error. Live-verified 07/30/2026: matchesValue returns 118,393 spans across both.
fetch spans, from:-1h
| filter matchesValue(rpc.system, "grpc")
| summarize {
    call_count = count(),
    error_count = countIf(span.status_code == "error"),
    avg_duration_ms = avg(duration) / 1ms
  }, by: {span.kind, rpc.service, rpc.method}
| fieldsAdd error_rate_pct = (error_count * 100.0) / call_count
| sort call_count desc
| limit 50
```

### gRPC status codes and the OneAgent version

**OneAgent 1.343+.** OneAgent 1.343 (released 07/28/2026) adds **gRPC status-code support for .NET**. Rollout is **per fleet, not per tenant** — the tenant version is not the agent version, and agent fleets routinely lag a sprint or more. **Confirm the OneAgent version on the hosts concerned** before you build alerting on `rpc.grpc.status_code` for .NET services.

Until 1.343 reaches those hosts, .NET gRPC spans are **still captured** — you filter on `span.status_code` and the `rpc.*` attributes above, exactly as this section shows. What is missing is only the gRPC-specific status code. So treat a null `rpc.grpc.status_code` as "not captured", not as a healthy call: `0` means `OK`, and null means you do not know. On .NET, a null can mean OneAgent 1.343 has not reached the host. The release note names .NET only, so on other runtimes a current OneAgent may not set the field at all: on the validation tenant, Go OneAgent 1.347 set it on none of 2,487,881 gRPC spans in 24 hours (12/14/2026), while OTLP-ingested gRPC spans on the same tenant carried it during the preceding 7 days.

The query below separates those two populations so you can see which is which.

> <sub>**Sources:** [OneAgent 1.343 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-343) — *"Rollout start: July 28, 2026"*; *"Support for .NET applications now includes the gRPC status code in traces."*</sub>

```dql
// gRPC status-code coverage: populated vs. not captured.
// A null rpc.grpc.status_code is NOT a healthy call — it means the gRPC-specific code
// was not populated. On .NET, check the OneAgent version on the reporting host
// (1.343+); other runtimes may not set it at all.
//
// Case-insensitive rpc.system match for the reason given in the previous cell.
// Live-verified 07/30/2026: of 118,380 gRPC spans in one hour, only 11 carried
// rpc.grpc.status_code — so on a real fleet the "not captured" population is
// the overwhelming majority, and reading null as OK would be badly wrong.
fetch spans, from:-1h
| filter matchesValue(rpc.system, "grpc")
| summarize calls = count(), by: {rpc.grpc.status_code, span.status_code}
| sort calls desc
| limit 50
```

### Feature-flag context on spans

**OneAgent 1.343+.** OneAgent 1.343 also adds **OpenFeature SDK support for Java**, enriching traces with feature-flag evaluation data. The value is attribution rather than novelty: a latency or error difference can be tied to the flag *variant* that produced it, instead of inferred from deploy timing and a change log. As with gRPC status codes, this ships per agent fleet — **verify the OneAgent version on the Java hosts concerned.**

**Python from OneAgent 1.347** (rollout from 09/30/2026): OneAgent adds OpenFeature flag monitoring for Python, for the OpenFeature SDK 0.8.0 and later. The same per-fleet rule applies — verify the OneAgent version on the Python hosts concerned.

**PHP and Node.js from OneAgent 1.351** (rollout from 12/01/2026): the PHP code module enriches distributed traces with OpenFeature feature-flag evaluations, and OneAgent adds OpenFeature tracing support for Node.js. Verify the OneAgent version on the PHP and Node.js hosts concerned; until 1.351 reaches them, the working path below applies.

> <sub>**Sources:** [OneAgent 1.347 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-347) — *"Rollout start: September 30, 2026"*; *"Added reporting OpenFeature flag monitoring for Python."*, [OneAgent 1.351 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-351) — *"Rollout start: December 1, 2026"*; *"The OneAgent code module for PHP now enriches distributed traces with information about feature flag evaluations of the OpenFeature SDK."*; *"Added OpenFeature tracing support for Node.js."*, [Technology support news (DT docs)](https://docs.dynatrace.com/latest/news/new-technology-support) — under *1.347 OneAgent*: *"OpenFeature SDK 0.8.0+ (Python module)"*, [OneAgent 1.343 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-343) — *"The OneAgent code module for Java now enriches distributed traces with information about feature flag evaluations of the OpenFeature SDK."*</sub>

**The pre-1.343 working path is unchanged and stays valid:** set the flag variant yourself as a custom span attribute at instrumentation time (see **OTEL-04 § 5 — Span Attributes and Events**) and query it like any other business attribute. That approach is also the portable one — it works on any runtime and any agent version, and it is what you fall back to for languages the platform-native enrichment does not cover.

Either way, keep the variant a **flat, low-cardinality scalar** (`checkout-v2`, `control`) so it works as a `by:{...}` dimension.

---

<a id="database-span-queries"></a>
## 8. Database Span Queries
Analyze database operations captured as spans:

| Attribute | Description |
|-----------|-------------|
| `db.system` | Database type (mysql, postgresql, redis) |
| `db.namespace` | Database name (was `db.name`) |
| `db.operation.name` | Operation type (SELECT, INSERT, UPDATE) (was `db.operation`) |
| `db.query.text` | The database query — may contain sensitive data (was `db.statement`) |
| `db.collection.name` | Table or collection (was `db.mongodb.collection` and similar) |

The older names in brackets are the pre-1.0 OpenTelemetry database conventions. They have no row in the semantic dictionary, but instrumentation still on the old conventions sends them: on the validation tenant one OpenTelemetry service sent `db.statement` and no `db.query.text` (12/07/2026). Check both when you audit query text.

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
// Find all database spans
fetch spans, from:-1h
| filter isNotNull(db.system)
| fields start_time,
         dt.service.name,
         db.system,
         db.namespace,
         db.operation.name,
         duration
| sort duration desc
| limit 50
```

```dql
// Find slow database queries (over 100ms)
fetch spans, from:-1h
| filter isNotNull(db.system) 
      and duration > 100ms
| filter not(in(coalesce(db.operation.name, ""), {"CONNECT", "COMMIT", "PREPARE", "RESULTSET"}))  // statements only, not connection/driver phases
| fieldsAdd duration_ms = duration / 1ms
| fields start_time,
         dt.service.name,
         db.system,
         db.operation.name,
         db.query.text,
         duration_ms
| sort duration_ms desc
| limit 50
```

```dql
// Summarize database usage
fetch spans, from:-1h
| filter isNotNull(db.system)
| filter not(in(coalesce(db.operation.name, ""), {"CONNECT", "COMMIT", "PREPARE", "RESULTSET"}))  // statements only, not connection/driver phases
| summarize {
    db_span_count = count(),
    avg_duration_ms = avg(duration) / 1ms
  }, by: {db.system, db.namespace}
| sort db_span_count desc
```

---

<a id="working-with-null-values"></a>
## 9. Working with NULL Values
⚠️ **DQL has no `== null`.** Comparing a field with the `null` literal is rejected outright, so null checks always go through `isNull()` / `isNotNull()`. A comparison with a field that happens to be null (`span.status_code != "error"` on a span with no status) does not return true either — test for the null case explicitly.

![NULL Handling in DQL](images/02-null-handling-dql.png)

<!--MARKDOWN_TABLE_ALTERNATIVE
| Expression | Returns | Explanation |
|------------|---------|-------------|
| `field == null` | Query error | Rejected: *"`null` isn't allowed here"* |
| `field != null` | Query error | Rejected the same way |
| `isNull(field)` | true/false | Returns true if field is null |
| `isNotNull(field)` | true/false | Returns true if field is NOT null |
-->

```dql
// Find spans that have database information
fetch spans, from:-1h
| filter isNotNull(db.system)
| summarize {db_span_count = count()}, by: {db.system, db.namespace}
| sort db_span_count desc
```

```dql
// Find server HTTP spans whose route is missing or was derived by Dynatrace (potential instrumentation issue)
fetch spans, from:-1h
| filter span.kind == "server" and isNotNull(http.request.method) and (isNull(http.route) or supportability.is_http_route_derived == true)
| fields dt.service.name, span.name, http.request.method, http.route, supportability.is_http_route_derived, url.path
| dedup dt.service.name, span.name
| limit 20
```

---

<a id="combining-multiple-filters"></a>
## 10. Combining Multiple Filters
Build complex queries by combining multiple filter conditions:

> 💡 **Performance Tip:** Apply more restrictive filters first for better query performance.

```dql
// Complex filter: Find slow SERVER spans in the checkout service
fetch spans, from:-1h
| filter dt.service.name == "checkout"
      and span.kind == "server"
      and duration > 500ms
| fieldsAdd duration_ms = duration / 1ms
| fields start_time,
         span.name,
         duration_ms,
         span.status_code
| sort duration_ms desc
| limit 50
```

```dql
// Find error spans for specific services and operations
fetch spans, from:-1h
| filter (span.status_code == "error" or http.response.status_code >= 500)
      and in(dt.service.name, {"payment", "checkout"})
      and span.kind == "server"
| fieldsAdd duration_ms = duration / 1ms
| fields start_time,
         dt.service.name,
         span.name,
         span.status_message,
         trace.id,
         duration_ms
| sort start_time desc
| limit 50
```

```dql
// Find spans: either server errors OR slow successful requests
fetch spans, from:-1h
| filter http.response.status_code >= 500
      or (http.response.status_code >= 200 
          and http.response.status_code < 300 
          and duration > 1s)
| fieldsAdd duration_ms = duration / 1ms
| fields start_time,
         dt.service.name,
         http.request.method,
         http.route,
         http.response.status_code,
         duration_ms
| sort start_time desc
| limit 100
```

---

<a id="request-attributes-on-spans"></a>
## 11. Request Attributes on Spans

Request attributes configured in your environment surface on spans under two templated field families. Both are `stable` in the semantic dictionary, and the difference between them is not visible in the name:

| Field | Scope | Values | Type |
|-------|-------|--------|------|
| `request_attribute.<name>` | Request | Reconciled for the request as a whole | depends on the definition (dictionary type: array) |
| `captured_attribute.<name>` | Span | Raw, as captured on that span | **array** |

Use `request_attribute.<name>` when you want the attribute's settled value for a request; use `captured_attribute.<name>` when you need what an individual span actually captured before reconciliation.

> ⚠️ **Don't rely on `==`.** `captured_attribute.<name>` is an array, and the type of `request_attribute.<name>` depends on the attribute definition (dictionary: *"The data type of the value depends on the request attribute definition."*). Against an array, `filter request_attribute.order_id == "A-1"` matches **nothing** — and fails silently, with no error. Use `matchesValue()`, which accepts a string or an array, or an array function to reach an element.

Two further traps:

- **Mixed capture types collapse to string.** If the captured values have mixed types, all of them are converted to string and stored as a string array — so a numeric comparison that works in one environment can stop matching in another.
- **The field name is yours.** `<name>` is whatever you called the request attribute in its configuration, so these fields are not discoverable by browsing the dictionary. Read them from the request-attribute configuration, or from a span that carries them.

> **Confidential request attributes are sensitive fields.** The distributed-tracing permissions page: *"Dynatrace automatically identifies selected span attributes defined in the Global field reference and requests attributes marked as confidential."* and *"Only users with the builtin-sensitive-spans and builtin-request-attributes-spans field permissions can see these sensitive fields."*

For the request-attribute question in its wider context — including what happened to the classic PurePath sub-timings and why external calls carry no endpoint — see **FAQ-22**.

> <sub>**Sources:** [Request attributes (DT docs)](https://docs.dynatrace.com/docs/shortlink/request-attributes), [Semantic Dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary), [Sensitive spans fields (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/tags/sensitive-spans), [Distributed Tracing permissions (DT docs)](https://docs.dynatrace.com/latest/observe/distributed-tracing/permissions). Field names, `stable` levels, array typing, and the mixed-type-to-string rule read from `dt.semantic_dictionary.fields` on a live SaaS tenant, 08/04/2026; re-read 12/07/2026, when a string-typed `request_attribute` on the validation tenant matched `==` and `matchesValue()` alike.</sub>

```dql
// Confirm the contract for both request-attribute field families
// before writing a filter. Scans zero billable bytes.
fetch dt.semantic_dictionary.fields
| filter contains(name, "request_attribute")
    or contains(name, "captured_attribute")
| fields name, stability, type, description
```

---

## Summary

In this notebook, you learned:

✅ **DQL ≠ SQL** - Critical syntax differences (arrays use `{}`, use `==`, `isNull()`)  
✅ **Filter by service** using exact match, `in()`, and pattern matching  
✅ **Filter by span kind** - values are lowercase (`"server"`, `"client"`)  
✅ **String matching** - `contains()`, `startsWith()`, `endsWith()`, `matchesPhrase()`  
✅ **Find traces** by trace.id and identify root spans  
✅ **Query HTTP spans** including status codes, methods, routes  
✅ **Analyze database spans** to find slow queries  
✅ **Handle NULL values** with `isNull()` / `isNotNull()`  
✅ **Use `dedup`** to see unique values  
✅ **Combine filters** for complex, precise queries  
✅ **Query request attributes** — `request_attribute.<name>` and `captured_attribute.<name>` are often arrays — use `matchesValue()`, which works on a string or an array  

---

## Next Steps

Continue to **SPANS-03: Trace Analysis & Troubleshooting** to learn:
- Identifying error patterns and failure points
- Latency analysis across services
- Root cause analysis techniques
- Tracing request flows through your system

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
