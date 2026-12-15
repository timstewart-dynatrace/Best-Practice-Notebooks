# NRLC-02: NRQL → DQL Translation

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 2 of 9 | **Created:** April 2026 | **Last Updated:** 12/14/2026

## Overview

Query translation is the technical core of any New Relic → Dynatrace migration. NRQL is SQL-like and declarative; DQL is pipeline-based. A direct string substitution doesn't work — the structure, source resolution, and time semantics all differ. This deep dive covers the **architecture and behavior of the open-source [`nrql-engine`](https://github.com/timstewart-dynatrace/nrql-engine) compiler** (292 tested patterns, AST-based), the translation surface it covers, the confidence scoring it produces, the gaps it flags for manual review, and the patterns to recognize when reading its output.

The TypeScript `nrql-engine` and the Python compiler in `Dynatrace-NewRelic/compiler/` share three compiler items pinned by the **Phase 19b regression suite** (`test_phase19b_engine_parity.py` in CI): shorthand expansion, Kubernetes metric overrides plus the entity-field map, and DQL-fixer rule coverage. The suite does not pin the translation patterns. The two compilers share the confidence bands (§4) but not the scoring formulas.

---

## Table of Contents

1. [Why a Compiler, Not Regex](#why-compiler)
2. [Compiler Pipeline](#pipeline)
3. [Translation Surface](#surface)
4. [Confidence Scoring](#confidence)
5. [Pattern Library — Worked Examples](#patterns)
6. [Source-Class Mapping (FROM clause)](#source-mapping)
7. [Function Mapping (Aggregations)](#function-mapping)
8. [Time Expression Mapping](#time-mapping)
9. [Unsupported NRQL — What to Do](#gaps)
10. [Tooling: Engine, Translator, CLI](#tooling)
11. [Validation Loop](#validation)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers translating NRQL queries; reviewers of automated translations |
| **Recommended** | NRLC-01 (platform comparison); familiarity with both NRQL and DQL syntax |
| **Companion projects** | [`nrql-engine`](https://github.com/timstewart-dynatrace/nrql-engine), [`nrql-translator`](https://github.com/timstewart-dynatrace/nrql-translator), [`NewRelic-to-Dynatrace-Migration-Utilities`](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities) |

## Engine Support (Phase 19b)

The compiler is exposed through three projects (Phase 19b pins shorthand expansion, Kubernetes metric overrides and DQL-fixer coverage between the Python compiler and `nrql-engine`):

| Surface | Module / CLI |
|---------|--------------|
| Single NRQL query | `migrate.py compile "<nrql>"` or `nrql-translator query` |
| Batch translation | `migrate.py batch --file queries.csv` or `nrql-translator excel` |
| Translate + auto-fix + post-processing | `migrate.py convert "<nrql>"` (one query; for a file of queries use `migrate.py compile --file …` or `migrate.py batch --file …`; wraps compile + DQLFixer + Phase 19 apdex/compare/rate/percentage uplift) |
| Validate against a live tenant (needs `DYNATRACE_ENVIRONMENT_URL` and `DYNATRACE_OAUTH_TOKEN`; with only `DYNATRACE_API_TOKEN` the tool prints *"Live validation skipped"* and validates nothing; [registry/environment.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/registry/environment.py)) | `migrate.py compile --validate` |
| Shorthand pre-expand (`averageDuration`, `apdexScore`, `errorRate`, `throughput`, etc.) | `compiler/shorthands.py` (9 patterns; Phase 19b) |
| DQL auto-fix rules | `validators/dql_fixer.py` (24 methods; Phase 19b: at least as many fix methods as TS `dql-fixer.ts`) |

See §1 APM of the [coverage matrix (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/main/docs/COVERAGE.md) for the full NRQL event-class → DT data-object mapping (Transaction, Span, Log, Metric, SystemSample, PageView, MobileSession, SyntheticCheck, and custom event types).

<a id="why-compiler"></a>
## 1. Why a Compiler, Not Regex

Early translation tools used regular expressions: find `SELECT count(*)`, replace with `summarize count = count()`. This breaks fast:

| Failure mode | Why regex fails |
|--------------|------------------|
| Nested function calls | `percentage(count(*), WHERE status = 200)` requires recursion, not pattern match |
| `FACET CASES` with nested `if()` | Requires understanding the AST to emit nested DQL |
| Subqueries / `SELECT ... FROM (SELECT ...)` | Regex can't track scope |
| Time expressions | `SINCE 1 day ago UNTIL 1 hour ago` vs. `SINCE bin(now(), 24h)` need semantic awareness |
| Compound `WHERE` with mixed operators | Operator precedence requires a parser |

[`nrql-engine`](https://github.com/timstewart-dynatrace/nrql-engine) replaced an early 2,197-line regex translator with a proper compiler. The result: 292 tested translation patterns, **1,200+ unit tests in the Python orchestrator (post-Phase-24)**, and the ability to translate complex queries that the regex tool silently produced wrong DQL for. Phase 19b added a CI parity job (`test_phase19b_engine_parity.py`) that pins three compiler items (shorthand expansion, Kubernetes metric overrides plus the entity-field map, DQL-fixer rule coverage) between the Python compiler and the TS `nrql-engine` — it pins the Python side against a snapshot of the TS values, so a change in `nrql-engine` does not trip it.

<a id="pipeline"></a>
## 2. Compiler Pipeline

```
NRQL string
    ↓
  Lexer       → token stream
    ↓
  Parser      → AST (recursive descent)
    ↓
  Emitter     → DQL string + CompileResult
    ↓
  Validator   → syntactically valid? against tenant?
    ↓
  Auto-fixer  → attempt safe corrections (operator normalization, duration literals)
    ↓
Output: { dql, confidence, notes[], warnings[], fixes[] }
```

Each stage lives in a separate module: `compiler/lexer.py`, `compiler/parser.py`, `compiler/ast_nodes.py`, `compiler/emitter.py` (Python project), or `src/compiler/*.ts` (TypeScript engine).

The `CompileResult` is the contract every consumer uses:

```typescript
interface CompileResult {
  success: boolean;
  dql: string;
  confidence: 'HIGH' | 'MEDIUM' | 'LOW';
  confidenceScore: number;     // 0-100
  ast?: NRQLNode;
  notes: TranslationNotes;     // structured guidance
  warnings: string[];
  fixes: string[];             // applied auto-fixes
}
```


![NRQL → DQL Compiler Pipeline](images/02-nrql-compiler-pipeline_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Stage | Output |
|-------|--------|
| Lexer | tokens |
| Parser | AST |
| Emitter | DQL string |
| Validator | syntax + tenant check |
| Auto-fixer | safe corrections |
| Result | { dql, confidence: HIGH/MED/LOW, score: 0-100, notes, fixes } |
For environments where SVG doesn't render
-->

<a id="surface"></a>
## 3. Translation Surface

**Supported NRQL clauses:** `SELECT`, `FROM`, `WHERE`, `FACET`, `TIMESERIES`, `LIMIT`, `ORDER BY`, `COMPARE WITH`

**Supported aggregations:** `count`, `average`/`avg`, `sum`, `min`, `max`, `uniqueCount`, `percentile`, `latest`, `earliest`, `uniques`, `median`, `stddev`, `rate`, `percentage`, `cdfPercentage`, `filter`, `histogram`, `funnel`, `apdex` (with caveats)

**Supported expressions:**
- Arithmetic between aggregations (`sum(a) / count()`)
- Nested `if()` for conditional faceting
- Time grouping (`hourOf`, `dateOf`, `weekOf`)
- Subqueries via `lookup` patterns
- `WHERE` with `AND` / `OR` / `NOT` / `IN` / `LIKE` / regex

**Partial / produces warnings:**
- `SINCE` / `UNTIL` — parsed, but dropped from the output; add `from:` / `to:` by hand (§8)
- `apdex()` — decomposed into `countIf()` buckets (satisfied, plus tolerating × 0.5, over the count) with a compiler warning; check the threshold
- `bytecountestimate()` — no DQL equivalent; recommend reformulation
- `funnel()` — multi-stage; emitted as one `countIf()` per step, with conversion rates and a compiler warning

**Not supported:**
- Custom event types not present in DT (manual mapping required)
- Some metric streaming integrations — routed through OneAgent or OTLP instead

<a id="confidence"></a>
## 4. Confidence Scoring

Every translation gets a confidence label and a 0–100 score. The scoring is rule-based, not heuristic:

| Confidence | Score | Meaning |
|-----------|-------|---------|
| **HIGH** | 80–100 | Pattern fully covered; structural and semantic equivalence |
| **MEDIUM** | 50–79 | Translation correct in common case; edge cases (NULLs, empty sets, time boundaries) need spot-check |
| **LOW** | 0–49 | Manual review required; one or more constructs lack a direct equivalent |

### What lowers confidence

| Construct | Confidence Impact |
|-----------|-------------------|
| Use of `apdex()` | Not lowered enough: one warning (−10), so a query with no other issue scores 90 (**HIGH**; [compiler.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/compiler/compiler.py)). The threshold is not portable: review every apdex translation whatever its score |
| Use of `funnel()` | Not lowered enough: one warning (−10), so a query with no other issue scores 90 (**HIGH**). Multi-stage: review every funnel translation whatever its score |
| Subquery with `lookup` | MEDIUM (correctness depends on lookup data) |
| `SLIDE BY` | Not lowered enough: the compiler deducts 10 points for its one SLIDE BY warning, so a query with no other issue scores 90 (**HIGH**; [compiler.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/compiler/compiler.py)), yet the output fails. It emits `rolling()`, and DQL has no such function (`UNKNOWN_FUNCTION`). Review every SLIDE BY translation whatever its score, and rewrite it by hand per §8 |
| Nested `if()` in `FACET CASES` | MEDIUM (emits nested DQL; review structure) |
| `COMPARE WITH` | Not lowered enough: one warning (−10) plus 5 points, so a query with no other issue scores 85 (**HIGH**). Emits append + time-shift: verify the alignment of every COMPARE WITH translation whatever its score |
| Standard `SELECT count(*) FROM X WHERE Y FACET Z TIMESERIES` | HIGH |

### Acting on Confidence

- **HIGH** → trust the translation; sample-validate 5–10% during dual-run. Confidence does not cover the request-root filter: add it to compiled `Transaction` queries first (§6)
- **MEDIUM** → 100% review during dual-run; verify edge cases
- **LOW** → hand-translate or reformulate the requirement; do not auto-import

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

Confidence: **HIGH (100)** — provided the translation keeps both filters. `isNotNull(endpoint.name)` restricts `fetch spans` to request root spans (one per NR `Transaction`); `dt.service.name` is the Dynatrace service name, whereas `service.name` is the OpenTelemetry resource attribute and misses spans that do not carry it. See §6.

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

Confidence: **HIGH (95)** only when the status field is mapped. Dynatrace spans carry the HTTP status as `http.response.status_code` (`stable`, type `long`) — map NR `httpResponseCode` / `http.statusCode` / `status` to it. A literal translation to `status == 200` or `http.status_code == 200` runs without error and returns 0% or a lower, wrong percentage: neither is a span field in the semantic dictionary, and on the validation tenant, over request spans, they gave 0% and 1.7% where `http.response.status_code` gave 76.5% (12/01/2026). By 12/07/2026 `http.status_code` gave 14.9% against 74.9%, because some instrumentation sets that older name. Keep every request span in the denominator: NR `percentage()` returns *"the percentage of a target data set that matches some condition"* ([NRQL functions (New Relic docs)](https://docs.newrelic.com/docs/nrql/nrql-syntax-clauses-functions/)), and here the target data set is every `Transaction`, including those with no HTTP status. Adding `isNotNull(http.response.status_code)` to the filter shrinks the denominator; on the same data it raised the result to 89.9%.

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

Confidence: **HIGH (90)** — without `TIMESERIES`, New Relic returns one rate averaged over the window, so the DQL divides the window's count by its length in minutes (60 for one hour; `60.0` avoids integer division). With `TIMESERIES`, NRQL `rate(count, N)` is a per-interval count: over event data DQL expresses it with `makeTimeseries requests = count(), interval:1m`; `timeseries` reads stored metrics and needs a metric key (`timeseries count = count()` fails with *missing: metricKey*). For request counts, `timeseries requests = sum(dt.service.request.count, rollup: sum), interval:1m, from:-1h` reads the same rate from the service metric.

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

Confidence: **MEDIUM (75)** — verify the time alignment; DT default behavior on `append` may need a join for visualization.

The compiler does not produce these windows: for event and span queries it drops `SINCE` and always builds the previous window as `from:now()-<shift>-1h, to:now()-<shift>`, one hour, whatever the query's window (metric `timeseries` queries get `shift:` instead, §8) ([emitter.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/compiler/emitter.py)). Replace both windows with the ones in this example.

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

Confidence: **MEDIUM (70)** — correctness depends on where the bot list lives. NR page views are New RUM page summaries in `user.events`, not logs. The `data` subquery stands in for the bot list; replace it with your own table (for example a tabular file read with `load "/lookups/<file>"`). Confirm that `browser.user_agent` is populated on your real-user data first — on the validation tenant every page summary came from synthetic traffic and carried no user agent, so this query returned 0 (10/05/2026).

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

**The compiler does not add the request-root filter.** A compiled `FROM Transaction` query reads every span: add `filter isNotNull(endpoint.name)` to it, whatever its confidence. Over one hour on the validation tenant, `fetch spans` returned 249,521 spans against 77,038 request roots, about 3.2× (11/23/2026). A compiled `FROM TransactionError` query filters on `request.is_failed == true`; on the validation tenant every such span was a request root (3,642 of 3,642, 11/23/2026). `request.is_failed` is `deprecated` in the semantic dictionary (read 12/14/2026); replace it with one of the two filters in the table above.

The compiler picks the `fetch` source from a built-in lookup. There is no CLI flag to override it — if your NR custom event lands in a different DT data object, edit the translated DQL.

> <sub>**Sources:** **Dictionary:** `request.is_failed` (`deprecated`), `span.status_code` (`stable`), read 12/14/2026.</sub>

<a id="function-mapping"></a>
## 7. Function Mapping (Aggregations)

| NRQL | DQL | Notes |
|------|-----|-------|
| `count(*)` | `count()` | |
| `count(field)` | `countIf(isNotNull(field))` | counts non-null; `count()` takes no positional field |
| `uniqueCount(field)` | `countDistinct(field)` | |
| `average(field)` / `avg(field)` | `avg(field)` | |
| `sum(field)` | `sum(field)` | |
| `min(field)` / `max(field)` | `min(field)` / `max(field)` | |
| `percentile(field, 95)` | `percentile(field, 95)` | DQL uses positional; NRQL uses positional |
| `median(field)` | `median(field)` | |
| `stddev(field)` | `stddev(field)` | on a duration field use `stddev(duration / 1ms)` — `stddev(duration)` returns 0 with no warning |
| `latest(field)` | `takeLast(field)` | with `sort start_time asc` on spans, `sort timestamp asc` on logs (after a descending sort `takeLast` returns the oldest value) |
| `earliest(field)` | `takeFirst(field)` | |
| `uniques(field)` | `collectDistinct(field)` | |
| `rate(count(*), 1 minute)` | `summarize n = count()` then `fieldsAdd per_min = n / <window in minutes>.0`; with `TIMESERIES`, `makeTimeseries count(), interval:1m` | without `TIMESERIES` NR returns one value averaged over the window; `timeseries` needs a metric key |
| `percentage(count(*), WHERE x)` | `100.0 * countIf(x) / count()` | |
| `filter(count(*), WHERE x)` | `countIf(x)` | |
| `histogram(field, ...)` | `summarize ..., by:{bin(field, N)}` | bucket-based; on a duration use a duration width, e.g. `bin(duration, 100ms)` (`bin` has no `width:` parameter) |
| `apdex(field, t:N)` | `countIf()` buckets, with a compiler warning; check the threshold | DT uses Apdex via Dynatrace Intelligence or custom DQL |
| `funnel(...)` | one `countIf()` per step, with a compiler warning | manual review |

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

The compiler converts `TIMESERIES` intervals and `COMPARE WITH` shifts, not the query window. A common gotcha: NRQL's default time window (1 hour) differs from DQL's defaults; the compiler drops `SINCE`/`UNTIL`, so add `from:`/`to:` yourself using the table above, or let the dashboard timeframe apply.

<a id="gaps"></a>
## 9. Unsupported NRQL — What to Do

When the compiler emits LOW confidence or a warning:

| Symptom | Cause | Action |
|---------|-------|--------|
| Warning `apdex(t:…) decomposed into multi-step` | NRQL `apdex(field, t:0.5)` — the threshold becomes fixed `countIf()` duration buckets | Configure DT Apdex calculation separately or use Dynatrace Intelligence SLO with target value |
| Warning `FUNNEL decomposed into N countIf() steps` | Multi-stage funnel | Emit per-stage metrics + custom DQL with `lookup` chain |
| Compiler returns `success: false` | Unparseable NRQL (likely malformed or uses a private NR feature) | Hand-translate; capture in gap-analysis |
| LOW confidence on subquery | `lookup` target not validated against Grail | Check that the looked-up data exists as queryable Grail content |
| LOW confidence on custom event type | Source mapping unknown | Add a source mapping override or route the data via OpenPipeline first |

**Document gaps in the migration's gap-analysis artifact** (NR2DT-01 Discover §6). LOW-confidence queries are a planned cost, not a surprise.

<a id="tooling"></a>
## 10. Tooling: Engine, Translator, CLI

Three projects expose the same compiler in different shapes:

| Tool | Form | Use Case |
|------|------|----------|
| **[`nrql-engine`](https://github.com/timstewart-dynatrace/nrql-engine)** | TypeScript library on GitHub Packages (`@timstewart-dynatrace/nrql-engine`; see the install note below) | Embed in your own tool, web app, or CI — **planned future home: [`dynatrace-dma`](https://github.com/dynatrace-dma) (Dynatrace Migration Assistant)** |
| **[`nrql-translator`](https://github.com/timstewart-dynatrace/nrql-translator)** | Thin CLI around the engine | Single query, batch Excel, validation, notebook generation |
| **[`NewRelic-to-Dynatrace-Migration-Utilities`](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities)** | Python CLI orchestrating full migration | End-to-end NR→DT including all entity transformers |

**Installing the engine.** It is not on npmjs.com. Its README says it needs *"authentication even for public packages"*: export a `GITHUB_TOKEN` with `read:packages`, and add this to `.npmrc`:

```text
@timstewart-dynatrace:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

**Running the translator.** Run it from a checkout of the repository: `npm install`, then `npm run build:all`.

### Single-query CLI

```bash
# Using nrql-translator
npm run cli -- query "SELECT count(*) FROM Transaction FACET host"

# Or Dynatrace-NewRelic Python CLI
python3 migrate.py compile "SELECT count(*) FROM Transaction FACET host"
```

### Batch translation

```bash
# CSV in, CSV out (with confidence column)
python3 migrate.py batch --file all-queries.csv

# Excel batch (preserves dashboard mapping)
npm run cli -- excel dashboards.xlsx --output dashboards-dql.xlsx
```

### Notebook output

The translator can emit Dynatrace notebook JSON (not a Jupyter `.ipynb`) from a `*_ast_test.json` file. It does not read a CSV:

```bash
npm run cli -- notebook dashboard_ast_test.json -o migrated-dashboard_notebook.json
```


### Dynatrace Migration Assistant (`dynatrace-dma`) Home

The [`dynatrace-dma`](https://github.com/dynatrace-dma) GitHub organization is the upstream **Dynatrace Migration Assistant** home for source-platform migration tooling. It already hosts:

- [`splunk-to-dynatrace`](https://github.com/dynatrace-dma/splunk-to-dynatrace) — Splunk → Dynatrace migration resources
- [`datadog-to-dynatrace`](https://github.com/dynatrace-dma/datadog-to-dynatrace) — Datadog configuration extraction scripts

The NRQL engine is planned to relocate here under a `newrelic-to-dynatrace` repo following the same pattern. Until the move, the engine remains canonical at `timstewart-dynatrace/nrql-engine`; track `dynatrace-dma` for the official Dynatrace-supported version going forward.

<a id="validation"></a>
## 11. Validation Loop

Translation alone doesn't guarantee correctness. The full loop is:

```
NRQL → [compile] → DQL → [syntax validate] → [tenant validate] → [behavioral validate]
```

1. **Syntax validate** — the engine's `DQLSyntaxValidator` runs offline pattern checks and makes no network call. With a tenant and `DYNATRACE_OAUTH_TOKEN` set, `DTEnvironmentRegistry.validate_dql_syntax` submits the query to `POST /platform/storage/query/v1/query:execute`.
2. **Tenant validate** — `DTEnvironmentRegistry` checks that referenced metrics and entities exist in the target tenant. Buckets and OpenPipeline enrichment attributes are not in the registry, so check those by hand (NRLC-08 §3).
3. **Behavioral validate** — run both NRQL (against NR) and translated DQL (against DT) over the same time window and compare result shape and magnitudes.

### Auto-fix

When syntax validation fails, the engine attempts safe corrections before reporting failure:

- Field-name mapping for a short list of known fields: a backticked camelCase Kubernetes name such as `k8s.podName` becomes `k8s.pod.name` (likewise the container, cluster, namespace, deployment and node names)
- Operator normalization: `<>` → `!=`, `=` → `==`, `AND` / `OR` / `NOT` → lowercase, `IS NULL` / `IS NOT NULL` → `isNull()` / `isNotNull()`
- NRQL template variables: `{{var}}` → `$var`

Applied fixes are returned in `result.fixes[]` so reviewers can see what changed.

## Summary

NRQL→DQL translation is a compiler problem, not a string-replace problem. The open-source `nrql-engine` covers 292 patterns with confidence scoring; LOW-confidence queries are flagged for manual review rather than silently emitted as wrong DQL. Pair the translator with the validation loop, treat MEDIUM confidence as a review obligation, and keep an explicit gap-analysis for the genuinely unsupported constructs.

Continue to **NRLC-03 Dashboard Migration** to see how translated queries flow into Dynatrace dashboard artifacts.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources, including the open-source [NewRelic-to-Dynatrace-Migration-Utilities](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities), [nrql-engine](https://github.com/timstewart-dynatrace/nrql-engine) (planned future home: the [`dynatrace-dma`](https://github.com/dynatrace-dma) Dynatrace Migration Assistant organization), and [nrql-translator](https://github.com/timstewart-dynatrace/nrql-translator) projects. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
