# NRLC-02: NRQL → DQL Translation

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 2 of 9 | **Created:** April 2026 | **Last Updated:** 12/24/2026

## Overview

Query translation is the technical core of any New Relic → Dynatrace migration. NRQL is SQL-like and declarative; DQL is pipeline-based. A direct string substitution doesn't work — the structure, source resolution, and time semantics all differ. This deep dive is a guide to translating NRQL to DQL by hand: a repeatable set of steps, the source, function and time mappings each step needs, worked examples, the constructs that need review, and a loop for checking the result against New Relic.

---

## Table of Contents

1. [Translate the Structure, Not the Text](#structure)
2. [Translation Steps](#steps)
3. [Clause and Operator Mapping](#surface)
4. [Constructs That Need Review](#review)
5. [Pattern Library — Worked Examples](#patterns)
6. [Source-Class Mapping (FROM clause)](#source-mapping)
7. [Function Mapping (Aggregations)](#function-mapping)
8. [Time Expression Mapping](#time-mapping)
9. [NRQL Without a Direct Equivalent — What to Do](#gaps)
10. [Validation Loop](#validation)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers translating NRQL queries; reviewers of translated queries |
| **Recommended** | NRLC-01 (platform comparison); familiarity with both NRQL and DQL syntax |
| **Access** | Query access to the New Relic account and to the Dynatrace environment, so you can run both versions of a query over the same window |
| **Permissions** | To run the example queries: `storage:spans:read`, `storage:user.events:read`, `storage:metrics:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="structure"></a>
## 1. Translate the Structure, Not the Text

It is tempting to translate with find and replace: find `SELECT count(*)`, replace it with `summarize count = count()`. This breaks fast:

| NRQL construct | Why find and replace fails |
|--------------|------------------|
| Nested function calls | `percentage(count(*), WHERE status = 200)` carries a condition inside an aggregation; in DQL the condition moves into `countIf()` and the ratio becomes arithmetic |
| `FACET CASES` | Each case becomes a branch of a nested `if()`, computed in its own stage before the aggregation |
| Subqueries / `SELECT ... FROM (SELECT ...)` | The inner query has its own source, filters and time window |
| Time expressions | `SINCE 1 day ago UNTIL 1 hour ago` sits at the end of the NRQL statement, but becomes parameters of the `fetch` or `timeseries` command at the start of the DQL |
| Compound `WHERE` with mixed operators | `AND` / `OR` / `NOT` precedence has to survive the rewrite; keep the parentheses, and add them where the original relied on precedence |

Read the NRQL statement as a set of clauses, decide what each one means, and rebuild that meaning as a DQL pipeline. The most damaging mistakes are not syntax errors, which Grail reports. They are queries that run and return a plausible wrong number, such as a request count that also includes database spans (§6).

<a id="steps"></a>
## 2. Translation Steps

Work through the clauses in this order. It is the order of the DQL pipeline, not the order in which NRQL is written.

1. **Source.** Look up the `FROM` event class in §6. It decides between `fetch` (records) and `timeseries` (stored metrics), and whether the source needs its own filter. `Transaction` always needs `filter isNotNull(endpoint.name)`.
2. **Time window.** Move `SINCE` / `UNTIL` to `from:` / `to:` on the source command (§8). If the NRQL has no `SINCE`, write the window out anyway, because the defaults differ.
3. **Filters.** Turn `WHERE` into `filter`, directly after the source. Map each field name, then each operator (§3), and check that every field holds data in your environment.
4. **Aggregation.** Turn each `SELECT` function into its DQL counterpart (§7) inside `summarize`, or inside `makeTimeseries` when the NRQL has `TIMESERIES`. Give every result a name.
5. **Grouping and order.** Turn `FACET` into `by:{…}`, then add `sort` and `limit` as the last stages.
6. **Validation.** Run the query, read the notifications as well as the rows, and compare the result with New Relic over the same window (§10).

For a large set of queries, group them by shape first (same `FROM`, same functions, different filters). Translate and validate one query of each shape, then reuse it for the rest of the group.

![NRQL to DQL Translation Steps](images/02-nrql-compiler-pipeline_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | NRQL | DQL |
|------|------|-----|
| 1. Source | FROM Transaction | fetch spans, plus filter isNotNull(endpoint.name) |
| 2. Time window | SINCE 1 hour ago | from:-1h on the fetch command |
| 3. Filters | WHERE appName = 'checkout' | filter dt.service.name == "checkout" |
| 4. Aggregation | SELECT count(*), average(duration) | summarize {count = count(), average_duration = avg(duration)} |
| 5. Grouping and order | FACET host | by:{host.name}, then sort and limit |
| 6. Validation | Run in New Relic | Run in Dynatrace over the same window; compare shape and magnitude |
For environments where SVG doesn't render
-->

<a id="surface"></a>
## 3. Clause and Operator Mapping

**Clauses**

| NRQL | DQL | Notes |
|------|-----|-------|
| `FROM` | `fetch` or `timeseries` | §6 |
| `SINCE` / `UNTIL` | `from:` / `to:` on the source command | §8 |
| `WHERE` | `filter` | Place it directly after the source |
| `SELECT <function>` | `summarize` | §7 |
| `TIMESERIES` | `makeTimeseries` for records, `timeseries` for stored metrics | Replaces `summarize`; §8 |
| `FACET x` | `by:{x}` | |
| `FACET CASES (…)` | `fieldsAdd` with a nested `if()`, then `by:{…}` on the new field | Worked example in §5 |
| `ORDER BY x DESC` | `sort x desc` | Sort by the name you gave the aggregation |
| `LIMIT n` | `limit n` | Last, after `sort` |
| `COMPARE WITH` | `append` with a shifted window | §5 and §8 |

**Operators**

| NRQL | DQL |
|------|-----|
| `=` | `==` |
| `<>` | `!=` |
| `AND` / `OR` / `NOT` | `and` / `or` / `not` (lowercase) |
| `IS NULL` / `IS NOT NULL` | `isNull(x)` / `isNotNull(x)` |
| `IN ('a', 'b')` | `in(x, {"a", "b"})` |
| `LIKE '%x%'` | `like(field, "%x%")` or `contains(field, "x")`. `contains()` is case-sensitive unless you set `caseSensitive: false` |
| Regular expression match | `matchesPattern(field, "…")`, which takes a DPL pattern, not a regular expression: rewrite the expression |
| `'single quotes'` | `"double quotes"` |

**Expressions**

- **Arithmetic between aggregations** (`sum(a) / count(*)`) works inside `summarize`. Multiply by a decimal such as `100.0` first when both sides are integers.
- **Time grouping:** `hourOf` becomes `getHour(start_time)`, `dateOf` becomes `formatTimestamp(start_time, format:"yyyy-MM-dd")`, and `weekOf` becomes `getWeekOfYear(start_time)`. On logs, use `timestamp`. `getHour()` takes an optional `timezone`; set it when the New Relic chart used a local time zone.
- **Kubernetes field names** change from camelCase to dotted names: `k8s.podName` becomes `k8s.pod.name`, and likewise for the container, cluster, namespace, deployment and node names.
- **Dashboard variables** change from `{{var}}` to `$var`.

> <sub>**Sources:**</sub>
> - <sub>[string-functions (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/string-functions) — *"Tests if a string expression matches the DPL pattern and returns `true` if it does, otherwise, returns `false`."*</sub>
> - <sub>[time-functions (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/time-functions)</sub>
> - <sub>[conditional-functions (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/conditional-functions)</sub>

<a id="review"></a>
## 4. Constructs That Need Review

A plain `SELECT count(*) FROM X WHERE Y FACET Z TIMESERIES` translates directly once the source and the field names are right. The constructs below can produce DQL that runs without an error and still gives a different answer. Review every query that contains one.

| Construct | Why it needs review | What to check |
|-----------|---------------------|---------------|
| `FROM Transaction` | `fetch spans` reads every span, not one record per request | The query has `filter isNotNull(endpoint.name)`, and its count is close to the New Relic count (§6) |
| `FROM TransactionError` | Failure detection and span status are different definitions of an error | The same definition is used on both sides of a comparison (§6) |
| `appName`, HTTP status and other renamed fields | A filter on a field that does not exist returns nothing, or a wrong percentage | Each field holds data: count the records where it is not null before you rely on it |
| `percentage()` | An extra filter shrinks the denominator | Only the condition moved into `countIf()`; every other record is still counted (§5) |
| `duration` thresholds | New Relic durations are numbers of seconds; DQL compares duration values | Every threshold has a unit, for example `duration > 500ms` |
| `latest()` / `earliest()` | `takeLast()` / `takeFirst()` depend on record order | The query sorts by time, ascending, before `summarize` (§7) |
| `uniqueCount()` | `countDistinct()` is an estimate | Use `countDistinctExact()` when the exact number matters |
| `apdex()` | The threshold becomes fixed duration conditions, and errors need their own condition | The threshold matches the one set in New Relic, and failed requests are not counted as satisfied (§5) |
| `funnel()` | One `countIf()` per step counts records, not users, and does not enforce the order of the steps | The query first groups by session or user, and the missing step order is acceptable (§9) |
| `FACET CASES` | The first matching branch wins | The branches are in the same order as the cases, and there is a value for records that match none (§5) |
| `COMPARE WITH` | Both ends of the window have to move | The two windows have the same length, and the previous one is offset by the full shift (§8) |
| `SLIDE BY` | DQL has no rolling-window aggregation, and `bin()` gives fixed buckets | Counts and sums use `arrayMovingSum()`; averages and percentiles are redesigned (§8) |
| Subquery | The inner list has to exist somewhere DQL can read | The looked-up data is in Grail, is current, and has one row per key (§5) |
| Custom event type | The data can land in more than one Grail data object | Where your ingest path writes it, before you choose `bizevents` or `events` (§6) |

### Planning the review

- **None of these constructs:** validate one query of each shape, then sample the others during dual-run.
- **One or more of them:** compare every query with New Relic during dual-run, including quiet periods and empty results.
- **No direct equivalent (§9):** go back to the question the query answers and write new DQL for it. Do not put the query in a dashboard or alert until someone has checked the result.

> <sub>**Sources:** [aggregation-functions (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/functions/aggregation-functions) — *"This function is an alias for the `countDistinctApprox` function."*</sub>

<a id="patterns"></a>
## 5. Pattern Library — Worked Examples

### Simple aggregation with FACET

**NRQL:**
```sql
SELECT count(*), average(duration) FROM Transaction
WHERE appName = 'checkout' SINCE 1 hour ago FACET host
```

**DQL:**
```dql
fetch spans, from:-1h
| filter dt.service.name == "checkout" and isNotNull(endpoint.name)
| summarize {count = count(), average_duration = avg(duration)}, by:{host.name}
```

**Check:** keep both filters. `isNotNull(endpoint.name)` restricts `fetch spans` to request root spans (one per NR `Transaction`); `dt.service.name` is the Dynatrace service name, whereas `service.name` is the OpenTelemetry resource attribute and misses spans that do not carry it. See §6.

### Percentage with conditional

**NRQL:**
```sql
SELECT percentage(count(*), WHERE status = 200) FROM Transaction
```

**DQL:**
```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize success_pct = 100.0 * countIf(http.response.status_code == 200) / count()
```

**Check:** the status field must be mapped. Dynatrace spans carry the HTTP status as `http.response.status_code` (`stable`, type `long`) — map NR `httpResponseCode` / `http.statusCode` / `status` to it. A literal translation to `status == 200` or `http.status_code == 200` runs without error and returns 0% or a lower, wrong percentage: neither is a span field in the semantic dictionary, and on the validation tenant, over request spans, they gave 0% and 1.7% where `http.response.status_code` gave 76.5% (12/01/2026). By 12/07/2026 `http.status_code` gave 14.9% against 74.9%, because some instrumentation sets that older name. Keep every request span in the denominator: NR `percentage()` returns *"the percentage of a target data set that matches some condition"* ([NRQL functions (New Relic docs)](https://docs.newrelic.com/docs/nrql/nrql-syntax-clauses-functions/)), and here the target data set is every `Transaction`, including those with no HTTP status. Adding `isNotNull(http.response.status_code)` to the filter shrinks the denominator; on the same data it raised the result to 89.9%.

### Rate (decomposed)

**NRQL:**
```sql
SELECT rate(count(*), 1 minute) FROM Transaction
```

**DQL:**
```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize requests = count()
| fieldsAdd requests_per_min = requests / 60.0
```

**Check:** the divisor. Without `TIMESERIES`, New Relic returns one rate averaged over the window, so the DQL divides the window's count by its length in minutes (60 for one hour; `60.0` avoids integer division). With `TIMESERIES`, NRQL `rate(count, N)` is a per-interval count: over event data DQL expresses it with `makeTimeseries requests = count(default: 0), interval:1m`; `timeseries` reads stored metrics and needs a metric key (`timeseries count = count()` fails with *missing: metricKey*). For request counts, `timeseries requests = sum(dt.service.request.count, rollup: sum), interval:1m, from:-1h` reads the same rate from the service metric.

### COMPARE WITH (time-shifted append)

**NRQL:**
```sql
SELECT count(*) FROM Transaction COMPARE WITH 1 week ago SINCE 1 day ago
```

**DQL:**
```dql
fetch spans, from:-1d
| filter isNotNull(endpoint.name)
| summarize current_count = count()
| append [
    fetch spans, from:-192h, to:-168h
    | filter isNotNull(endpoint.name)
    | summarize previous_count = count()
  ]
```

**Check:** the time alignment. Move both ends of the window by the full shift: one week is 168 hours, so `from:-1d` with an open end becomes `from:-192h, to:-168h`. The result has two records, one per window, each with the other count empty. For metric queries, use `shift:` instead (§8).

### FACET CASES

**NRQL:**
```sql
SELECT count(*) FROM Transaction
FACET CASES(WHERE duration < 0.1 AS 'fast', WHERE duration < 1 AS 'ok', WHERE duration >= 1 AS 'slow')
```

**DQL:**
```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| fieldsAdd speed = if(duration < 100ms, "fast", else: if(duration < 1s, "ok", else: "slow"))
| summarize requests = count(), by:{speed}
```

**Check:** the branch order and the units. The branches are evaluated from the outside in, so keep the order of the NRQL cases. The New Relic thresholds are in seconds.

### Apdex

**NRQL:**
```sql
SELECT apdex(duration, t: 0.5) FROM Transaction
```

**DQL:**
```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize {
    satisfied = countIf(duration <= 500ms and coalesce(span.status_code, "") != "error"),
    tolerating = countIf(duration > 500ms and duration <= 2s and coalesce(span.status_code, "") != "error"),
    total = count()
  }
| fieldsAdd apdex = (satisfied + 0.5 * tolerating) / total
```

**Check:** the threshold and the errors. This is the standard Apdex calculation: requests up to the threshold count in full, requests up to four times the threshold count half, and slower or failed requests count zero. Use the threshold that is set for the application in New Relic, and choose the error definition from §6 that you use elsewhere.

### Subquery via lookup

**NRQL:**
```sql
SELECT count(*) FROM PageView WHERE userAgent IN (SELECT name FROM BotList)
```

**DQL:**
```dql
fetch user.events, from:-1h
| filter characteristics.has_page_summary == true
| lookup [data record(name = "HeadlessChrome"), record(name = "Googlebot")],
    sourceField:browser.user_agent, lookupField:name, prefix:"bot."
| filter isNotNull(bot.name)
| summarize bot_page_views = count()
```

**Check:** where the bot list lives. NR page views are New RUM page summaries in `user.events`, not logs. The `data` subquery stands in for the bot list; replace it with your own table (for example a tabular file read with `load "/lookups/<file>"`). Confirm that `browser.user_agent` is populated on your real-user data first — on the validation tenant every page summary came from synthetic traffic and carried no user agent, so this query returned 0 (10/05/2026).

<a id="source-mapping"></a>
## 6. Source-Class Mapping (FROM clause)

NRQL's `FROM` references NR event classes; DQL's `fetch` references Grail data objects.

| NRQL FROM | DQL fetch | Notes |
|-----------|-----------|-------|
| `Transaction` | `fetch spans` + `filter isNotNull(endpoint.name)` | One record per request: `endpoint.name` is set only on request root spans. `span.kind == "server"` over-counts (it also matches server spans that are not request roots). Map `appName` to `dt.service.name`, not the OpenTelemetry `service.name` |
| `TransactionError` | `fetch spans` + `filter isNotNull(endpoint.name) and span.status_code == "error"`, or the `dt.service.request.failure_count` metric | `error` is not a Dynatrace field — `isNotNull(error)` matches only spans where some instrumentation set a custom `error` attribute, and read 0 failures on a service with 235 of 749 requests failing in five minutes (10/05/2026). The two options can differ: the metric follows Dynatrace failure detection (`dt.failure_detection.verdict == "failure"`), the span filter counts span-level errors. On the validation tenant, request spans with `span.status_code == "error"` ran 16–22% below the failure-detection verdict count each day from 12/04 to 12/08/2026, and within 0.1% of it on 12/09 and 12/10. Pick one and use it on both sides of a comparison |
| `Span` | `fetch spans` | Direct |
| `Log` | `fetch logs` | Direct |
| `Metric` | `timeseries <agg>(<metric.key>)` | NRQL metrics → DT metrics |
| `SystemSample` | `timeseries avg(dt.host.cpu.usage)` (etc.) | Infrastructure host metrics |
| `ProcessSample` | `timeseries ... by:{dt.entity.process_group_instance}` | Process metrics |
| `K8sContainerSample` | `timeseries ... by:{k8s.container.name}` | K8s container metrics |
| `PageView` | `fetch user.events` + `filter characteristics.has_page_summary == true` | New RUM page summaries; RUM data is not in `logs` or `events` |
| `BrowserInteraction` | `fetch user.events` + the matching `characteristics.has_*` flag (for example `has_user_action`) | New RUM; see WEBRUM-09 for the event characteristics |
| `MobileSession` | `fetch user.sessions` | New RUM sessions |
| `SyntheticCheck` | `fetch dt.synthetic.events` + `filter in(event.type, {"http_monitor_execution", "browser_monitor_execution"})` | For availability, also `filter not(coalesce(execution.retry_on_error, false) and result.state == "FAIL")` — a retried browser failure is otherwise counted twice |
| Custom event type | `fetch bizevents` or `fetch events` | Depends on ingest mapping |

**Always add the request-root filter to `Transaction` queries.** Without `filter isNotNull(endpoint.name)`, the query reads every span: over one hour on the validation tenant, `fetch spans` returned 249,521 spans against 77,038 request roots, about 3.2× (11/23/2026).

**For `TransactionError`, do not filter on `request.is_failed`.** The field is `deprecated` in the semantic dictionary; use one of the two filters in the table above.

> <sub>**Sources:** **Dictionary:** `request.is_failed` (`deprecated`), `span.status_code` (`stable`), read 12/23/2026.</sub>

<a id="function-mapping"></a>
## 7. Function Mapping (Aggregations)

| NRQL | DQL | Notes |
|------|-----|-------|
| `count(*)` | `count()` | |
| `count(field)` | `countIf(isNotNull(field))` | counts non-null; `count()` takes no positional field |
| `uniqueCount(field)` | `countDistinct(field)` | an estimate; use `countDistinctExact(field)` for the exact number |
| `average(field)` / `avg(field)` | `avg(field)` | |
| `sum(field)` | `sum(field)` | |
| `min(field)` / `max(field)` | `min(field)` / `max(field)` | |
| `percentile(field, 95)` | `percentile(field, 95)` | DQL uses positional; NRQL uses positional |
| `median(field)` | `median(field)` | |
| `stddev(field)` | `stddev(field)` | on a duration field use `stddev(duration / 1ms)` — `stddev(duration)` returns 0 with no warning |
| `latest(field)` | `takeLast(field)` | with `sort start_time asc` on spans, `sort timestamp asc` on logs (after a descending sort `takeLast` returns the oldest value) |
| `earliest(field)` | `takeFirst(field)` | |
| `uniques(field)` | `collectDistinct(field)` | |
| `rate(count(*), 1 minute)` | `summarize n = count()` then `fieldsAdd per_min = n / <window in minutes>.0`; with `TIMESERIES`, `makeTimeseries count(default: 0), interval:1m` | without `TIMESERIES` NR returns one value averaged over the window; `timeseries` needs a metric key |
| `percentage(count(*), WHERE x)` | `100.0 * countIf(x) / count()` | |
| `filter(count(*), WHERE x)` | `countIf(x)` | |
| `filter(sum(field), WHERE x)` | `sum(if(x, field))` | |
| `histogram(field, ...)` | `summarize ..., by:{bin(field, N)}` | bucket-based; on a duration use a duration width, e.g. `bin(duration, 100ms)` (`bin` has no `width:` parameter) |
| `apdex(field, t:N)` | `countIf()` for satisfied and tolerating requests, then `(satisfied + 0.5 * tolerating) / total` | worked example in §5; check the threshold |
| `funnel(...)` | one `countIf()` per step, after grouping by session or user | needs manual review; see §9 |

<a id="time-mapping"></a>
## 8. Time Expression Mapping

| NRQL | DQL |
|------|-----|
| `SINCE 1 hour ago` | `from:-1h` |
| `SINCE 1 day ago UNTIL 1 hour ago` | `from:-1d, to:-1h` |
| `SINCE '2026-04-14 00:00:00'` | `from:"2026-04-14T00:00:00Z"` |
| `TIMESERIES 5 minutes` | `interval:5m` |
| `TIMESERIES MAX` | `bins:366` — NRQL's bucket maximum. DQL rounds to a nearby interval (3 minutes over 1 day, where NRQL gives 4). Omitting `interval:` lets `makeTimeseries` / `timeseries` choose a much coarser interval (10 minutes over 1 day), which corresponds to `TIMESERIES AUTO` (`interval: auto` does not parse) |
| `TIMESERIES 5 minutes SLIDE BY 1 minute` | no direct equivalent. For counts and sums, query at the slide step and sum a moving window: `interval:1m` then `fieldsAdd c_5m = arrayMovingSum(c, 5)` (the first four points cover partial windows). A sliding average or percentile has no exact equivalent — review by hand. `bin()` produces fixed, non-overlapping buckets, not a sliding window |
| `COMPARE WITH 1 week ago` | the **same window, shifted back 168 h**: `timeseries …, shift:-168h` in an `append` for metrics, or a second `fetch` whose `from:` / `to:` are both moved back 168 h (`SINCE 1 day ago` → `from:-192h, to:-168h`, as in §5). Not `from:-2w, to:-1w`, which compares a whole week against a one-day window |

The metric form of `COMPARE WITH`, executed against a live tenant on 10/14/2026 (2 rows, no notifications; `shift:-7d` is also accepted but Grail rewrites it to `-168h`):

```dql
timeseries current = sum(dt.service.request.count, rollup: sum), from:-1d, interval:1h
| append [timeseries previous = sum(dt.service.request.count, rollup: sum), from:-1d, interval:1h, shift:-168h]
```

**Always write the window out.** When the NRQL has no `SINCE`, New Relic uses its default window of 1 hour; the DQL default is 2 hours unless the application or the API sets another one. Add `from:` / `to:` from the table above. In a dashboard tile, leave them out only when the tile should follow the dashboard timeframe.

> <sub>**Sources:** [dql-guide (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/dql-guide) — *"Unless specified in the application or in the API, the default timeframe is 2 hours."*; [metric-commands (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/metric-commands) — *"Timeseries `shift` parameter allows to compare two different timeframes for a metric series."*</sub>

<a id="gaps"></a>
## 9. NRQL Without a Direct Equivalent — What to Do

| NRQL | Why there is no direct equivalent | What to do |
|------|-----------------------------------|------------|
| `apdex(field, t:0.5)` | DQL has no Apdex function | Calculate it with `countIf()` (§5), or replace it with an SLO that has a latency target (NRLC-06) |
| `funnel(...)` | DQL has no funnel function | Group by session or user and count each step, then count the sessions that reached step 1, steps 1 and 2, and so on. This does not enforce the order of the steps |
| `SLIDE BY` with an average or percentile | A moving average of bucket values is not the average over a sliding window | Use fixed intervals, or an interval as wide as the window you need (§8) |
| `bytecountestimate()` | It estimates New Relic ingest, so the number has no meaning in Dynatrace | Drop the query; plan ingest volume from Dynatrace usage data instead |
| Subquery on data that is not in Grail | `lookup` can only read data that DQL can query | Bring the list into Grail first, for example as a lookup file, then join it (§5) |
| Custom event type with no known target | The event has not been routed to Dynatrace yet | Decide the ingest path and the target data object first, through OpenPipeline where needed, then translate the query |
| Metrics from a New Relic metric integration | The metric key does not exist in Dynatrace | Collect the source with OneAgent, OpenTelemetry (OTLP) or a Dynatrace integration, chosen per workload, then use the new metric key |

**Document gaps in the migration's gap analysis** (NR2DT-01 Discover). Queries that need to be rewritten are a planned cost, not a surprise.

<a id="validation"></a>
## 10. Validation Loop

A query that runs is not yet a correct query. Check each translation in this order:

1. **Syntax.** Run the query in a Dynatrace notebook over a short window. Fix the errors, then read the warnings: an unknown entity type, for example, gives a warning and an empty result, not an error.
2. **Data.** Check that each metric key, field, bucket and OpenPipeline enrichment attribute in the query exists in the target environment (see also NRLC-08). An empty result does not tell you which one is missing.
3. **Behavior.** Run the NRQL in New Relic and the DQL in Dynatrace over the same fixed window, and compare the shape and the magnitude. Exact equality is not expected when the two platforms collect the data with different agents. A constant factor between the two points to a missing filter or a unit error.

To check a field name, look it up in the semantic dictionary. Fields that you add yourself, such as custom attributes, are not listed there:

```dql
fetch dt.semantic_dictionary.fields
| filter in(name, {"http.response.status_code", "endpoint.name"})
| fields name, stability, type
| dedup name
```

### Common corrections

| Symptom | Likely cause | Correction |
|---------|--------------|------------|
| Count is several times higher than in New Relic | Every span is counted | Add `filter isNotNull(endpoint.name)` (§6) |
| Count is much lower than in New Relic | The filter uses `service.name`, which only some spans carry | Use `dt.service.name` (§6) |
| Percentage is 0 or too low | The status field is not mapped | Use `http.response.status_code` (§5) |
| Values differ by a factor of 1,000 or more | A duration was compared or shown without a unit | Compare with a duration literal; divide by `1ms` or `1s` to get a number |
| `timeseries` fails with *missing: metricKey* | An event count was written as a metric query | Use `makeTimeseries` on the fetched records (§5) |
| The previous window does not line up | Only one end of the window was shifted | Shift `from:` and `to:` by the same amount (§8) |

## Summary

Translate NRQL by rebuilding its meaning clause by clause: source, time window, filters, aggregation, grouping, then validation. Most queries need only the mapping tables. The constructs in §4 need a closer look, because they can return a plausible wrong number, and the ones in §9 need new DQL. Record those in the gap analysis, and compare every translated query shape with New Relic before you retire the original.

Continue to **NRLC-03 Dashboard Migration** to see how translated queries flow into Dynatrace dashboard artifacts.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
