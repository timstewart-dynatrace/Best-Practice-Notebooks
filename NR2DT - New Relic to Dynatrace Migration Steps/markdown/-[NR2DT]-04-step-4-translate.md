# NR2DT-04: Step 4 — Translate

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 4 of 10 | **Created:** April 2026 | **Last Updated:** 01/02/2027

## Overview

**Goal of this step:** convert every NRQL query in the inventory to DQL. Translate the direct queries, check the constructs that commonly go wrong, and redesign what has no equivalent. Resolve every gap before any artifact migrates.

Procedural — see **NRLC-02** for translating NRQL by hand and the list of what to check for each construct.

---

## Table of Contents

1. [What You'll Produce](#outputs)
2. [Translate Query by Query](#translate)
3. [Check the Constructs That Go Wrong](#medium)
4. [Redesign Queries Without a Direct Equivalent](#low)
5. [Validate Translated DQL](#validate)
6. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Completed** | NR2DT-03 — Design |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-02 (NRQL→DQL Translation deep dive) |
| **Permissions** | To run the example queries: `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="outputs"></a>
## 1. What You'll Produce

| Artifact | Format | Purpose |
|----------|--------|---------|
| `translated-queries.csv` | CSV | All queries with final DQL, class and review status |
| `manual-translations.md` | Markdown | Redesigned queries with rationale |
| `dql-validation-report.md` | Markdown | Tier 1 syntax validation results |
| `translation-coverage.md` | Markdown | % of queries translated; remaining gaps |

<a id="translate"></a>
## 2. Translate Query by Query

Copy `nrql-inventory.csv` from Step 1 to `translated-queries.csv` and add three columns: `dql`, `status` (open / approved / needs-work / deferred) and `notes`.

Work through the *redesign* class first, then *review*, and leave *direct* for last: the hard queries decide whether the plan holds. Within a class, translate one query per shape and reuse the result.

For each query, in this order:

1. **Source** — map `FROM` to the Dynatrace data object, and decide what one record means there. A New Relic `Transaction` is one request, so on spans keep only request roots.
2. **Time window** — write `from:` and `to:` yourself, also where the NRQL has no `SINCE`: the default windows differ (**NRLC-02**). On a dashboard, leave the window to the dashboard timeframe.
3. **Filters** — map each attribute name to its Dynatrace field. A wrong field name returns no rows rather than an error.
4. **Aggregation** — map each function, and give every result an alias.
5. **Grouping and units** — `FACET` becomes `by:{…}`. Check the unit on both sides. In Dynatrace, `duration` on a span is a duration value, so compare it with `500ms` or `5s`, not with a bare number.

Example, NRQL:

```sql
SELECT count(*), average(duration) FROM Transaction
WHERE appName = 'checkout' SINCE 1 hour ago FACET host
```

DQL:

```dql
// isNotNull(endpoint.name) keeps request root spans: one per New Relic Transaction
fetch spans, from:-1h
| filter dt.service.name == "checkout" and isNotNull(endpoint.name)
| summarize {requests = count(), average_duration = avg(duration)}, by:{host.name}
```

**NRLC-02** has the full source, function and time-expression mappings.

<a id="medium"></a>
## 3. Check the Constructs That Go Wrong

These constructs translate to DQL that parses and runs, but can return the wrong number. Check every query that contains one:

| Construct | What to verify |
|-----------|----------------|
| `COMPARE WITH` | The previous window has the same length as the current one, shifted back; the `append` produces the shape the visualization expects |
| Subquery via `lookup` | The lookup target exists as queryable Grail data |
| `SLIDE BY` | DQL has no sliding-window clause. For counts and sums, query at the slide step and sum a moving window (example below). A sliding average or percentile has no exact equivalent |
| Nested `if()` in `FACET CASES` | The conditions are evaluated in the same order, and unmatched records land where NRQL puts them |
| Custom event types | The source mapping (`FROM` → `fetch`) points at the data object the events really land in |

`TIMESERIES 5 minutes SLIDE BY 1 minute` on a request count (the first four points cover partial windows):

```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| makeTimeseries requests = count(default: 0), interval:1m
| fieldsAdd requests_5m = arrayMovingSum(requests, 5)
```

**Process:** run the NRQL and the DQL over the same window and compare the results. Mark each query approved or needs-work in the CSV. A needs-work query goes to §4.

<a id="low"></a>
## 4. Redesign Queries Without a Direct Equivalent

Some queries cannot be mapped clause by clause. Start from the question the query answers, not from its text. Common causes:

| Cause | Action |
|-------|--------|
| `apdex(field, t:N)` | Configure DT Apdex via custom DQL or define a Service-Level Objective (Service-Level Objectives app) |
| `funnel(...)` | Count each step with its own `countIf()`; use a `lookup` chain when a step must follow the previous one for the same user |
| Custom event type with no source mapping | Add ingest mapping via OpenPipeline first |

Document each redesigned query in `manual-translations.md` with the original NRQL, the new DQL, and the rationale.

If a query can't be translated and the requirement can't be reformulated, document it as **deferred** — it joins the gap analysis from Step 1.

> <sub>**Sources:** [service-level-objectives (DT docs)](https://docs.dynatrace.com/latest/operate/service-level-objectives-overview).</sub>

<a id="validate"></a>
## 5. Validate Translated DQL

Tier 1 syntax validation — confirm every final DQL query parses against the target tenant.

Run each query in the target tenant, in a notebook or with `dtctl verify query`, and record pass / fail in `dql-validation-report.md`. Read more than the pass / fail result:

- **Notifications:** a query can succeed and still carry a warning, for example about an entity type that was not found. Treat it as a failure.
- **Empty results:** no rows can mean a wrong field name, a missing permission or no data. Prove the data object with a query you know returns rows before you accept a zero.

**Tier 2 tenant validation** (referenced metrics/entities/buckets exist) runs in Step 8, across every migrated artifact, before cutover.

<a id="gate"></a>
## 6. Step Exit Criteria

**S4 — Translation Complete**

- [ ] Every query has a final DQL or is deferred
- [ ] All translations pass Tier 1 syntax validation
- [ ] Every query containing a construct from §3 has been compared with its NRQL result
- [ ] `manual-translations.md` documents every redesigned query
- [ ] Deferred queries documented with deferred-rationale

**Next step:** **NR2DT-05 — Migrate Dashboards & Alerts**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
