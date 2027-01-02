# FINOPS-03: DPS Consumption Optimization — When to Cut, Tune, or Filter

> **Series:** FINOPS — Cost Management & FinOps | **Reference:** 03 — DPS Consumption Optimization — When to Cut, Tune, or Filter | **Created:** May 2026 | **Last Updated:** 01/02/2027

## Overview

FINOPS-01 told you what's being consumed. FINOPS-02 told you when an alert should fire. **FINOPS-03 answers the only question that matters after the alert fires: what do you actually change?**

Most cost-optimization conversations stall because the team treats every reduction option as roughly equivalent — *"let's just sample more,"* or *"let's just shorten retention."* They are not equivalent. Each option has a different blast radius, a different reversibility profile, and a different relationship to the observability the business actually needs. Picking the wrong lever produces savings that erode the value of the platform.

**The framework: three levers — Cut, Tune, Filter.** Cut drops a signal entirely at the source. Tune adjusts a parameter on an otherwise-flowing signal (sample rate, retention period, resolution). Filter drops a *subset* of a flowing signal conditionally (specific severities, specific paths, specific apps). Each lever applies in different situations; mixing them up is the most common failure mode.

**Bias toward upstream levers.** The further upstream a change happens, the cheaper it is and the more reversible. Cut at the source (don't emit) beats Filter at OpenPipeline (don't ingest) beats Tune at storage (ingest cheaply). A flowing log stream that's been DEBUG-filtered at OpenPipeline still cost something to transit; the same stream that never emitted DEBUG didn't.

> **Scope:** Dynatrace SaaS on DPS. The decision framework is platform-agnostic but the implementation handles (OpenPipeline filter syntax, retention configuration, sampling controls) are Dynatrace-specific. Implementation depth lives in cross-referenced series (ORGNZ for buckets and retention; OPLOGS for sampling; OPIPE for non-log pipeline shapes).

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [The Three Levers — Cut / Tune / Filter](#three-levers)
3. [When to Cut](#when-to-cut)
4. [When to Tune](#when-to-tune)
5. [When to Filter](#when-to-filter)
6. [Decision Tree by Data Type](#decision-tree)
7. [Trade-offs and Hidden Costs](#tradeoffs)
8. [Worked Example — Production Log Stream](#wx-logs)
9. [Worked Example — High-Cardinality Metric](#wx-metrics)
10. [Cross-References to Implementation Depth](#cross-refs)
11. [Recommended Approach](#recommendation)
12. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Familiarity with FINOPS-01** | Understanding of per-capability schema and the `dt.system.events` / `dt.billing.*` surfaces — this entry assumes the *what is being consumed* picture is already in place. |
| **Familiarity with FINOPS-02** | This entry is the *response* layer to the alerts FINOPS-02 sets up. |
| **Audience** | Platform / Observability Lead (primary); Executive / Procurement (TL;DR, §7 trade-offs, §11 recommendation). |
| **Companion series** | ORGNZ (bucket strategy and retention), OPLOGS (OpenPipeline filtering and sampling), OPIPE (OpenPipeline for non-log signals), ADOPT-05 (optimization in the maturity-roadmap context). |
| **Posture** | This is a decision framework, not a tuning recipe. Decisions belong to the team that owns the affected workload; this notebook structures the conversation. |
| **Permissions** | To run the § 8 log query: `storage:logs:read` and `storage:buckets:read`. To run the § 9 series query: `storage:metrics:read` and `storage:buckets:read` (`metric.series` reads the metrics table) ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="short-answer"></a>
## 1. Short Answer

| Lever | What it does | When to reach for it | Reversibility |
|-------|--------------|----------------------|---------------|
| **Cut** | Stop emitting the signal at the source (agent setting, app config, integration disabled) | The signal has no consumer that depends on it; or the cost-of-emission consistently exceeds the value | High — turn the signal back on |
| **Tune** | Keep the signal flowing but adjust a parameter (sample rate, retention, metric resolution) | The signal is useful but at a different fidelity than current; rate / depth can be reduced without losing the workload | Medium — re-tune the parameter |
| **Filter** | Drop a subset of an otherwise-flowing signal at OpenPipeline (or equivalent) | The signal is useful overall but specific subsets are noise (DEBUG logs, healthcheck spans, synthetic-test bots) | High — remove the filter |

The three-lever split is this entry's framing, not a Dynatrace taxonomy — Dynatrace's own Optimize guide names two levers, sending and keeping less data and querying it more efficiently. Cut, Tune, and Filter subdivide the first; query-side tuning (§4) covers the second.

**The headline:** match the lever to the question. *"Is this signal still load-bearing?"* → Cut. *"Is the granularity right?"* → Tune. *"Is some-but-not-all of it noise?"* → Filter. Reach for the upstream-most option that solves the problem — emission-time changes are cheaper than ingest-time, which are cheaper than storage-time.

> <sub>**Sources:** [Optimize (DT docs)](https://docs.dynatrace.com/latest/administer/manage-your-costs/optimize) — *"Two levers drive DPS cost down: Send and keep less data. Query your data more efficiently with DQL, dashboards, workflows."* [Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"Generally, the closer to the client you drop data, the lower the overall cost."* [Log Management & Analytics consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"logs you filter out or drop during processing still count"*; *"Dropped logs are not stored, so they don't generate Retain or Retain with Included Queries consumption."*</sub>

<a id="three-levers"></a>
## 2. The Three Levers — Cut / Tune / Filter

![Optimization Decision Tree](images/03-optimization-decision-tree_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Lever | Question that triggers it | What it does |
|-------|---------------------------|---------------|
| Cut | Not load-bearing? | Stop emitting at source — disable monitor, remove logging, decommission host |
| Tune | Parameter wrong? | Adjust signal parameter — retention, sampling rate, ingest interval, resolution |
| Filter | Subset noisy? | Drop subset of flowing signal at OpenPipeline or in an OpenTelemetry Collector — DEBUG logs, healthcheck spans, high-cardinality dimensions |
Bias toward upstream levers: Cut (emission) → Filter (Collector or OpenPipeline) → Tune (storage).
-->

This entry sorts every consumption-reduction option into one of three patterns. Naming them helps the conversation move past "reduce cost" to deciding which signal-emission behavior to change.

### Cut

Stop emitting the signal at the source. Examples:

- Disable a synthetic monitor that no one looks at
- Remove a logging statement from application code
- Disable verbose collector exporters
- Disable a Dynatrace integration that no team owns
- Decommission a host that no longer hosts production workload

Cut is the strongest lever — it eliminates the underlying activity, not just its observability. It is also the lever with the most organizational friction, because *someone* originally chose to emit the signal and someone has to confirm it's safe to stop.

### Tune

Keep the signal flowing but adjust a parameter. Examples:

- Reduce log retention from 35 days to 14 days (Logs - Retain)
- Lower trace sampling rate (Traces - Ingest)
- Increase metric ingestion interval beyond one minute (Metrics - Ingest — sub-minute collection is already billed as at most one data point per minute)
- Move a bucket from Retain with Included Queries to standard Retain
- Switch a synthetic monitor from 1-minute to 5-minute frequency
- Slow a dashboard's auto-refresh from 1 minute to 5 minutes (Logs / Events / Traces - Query)
- Narrow a dashboard tile's default time range from 30 days to 24 hours
- Reduce session retention for a RUM application

Note that the last three examples are **query-side**, not ingest- or storage-side: Logs, Events, and Traces bill on query execution as well as on ingest and retention (Digital Experience Monitoring data has its own query billing event too — FINOPS-01 §9), so how often a dashboard re-reads its data is a tunable parameter in exactly the same sense as retention. § 4 covers this surface in full. Tune preserves the signal's existence — useful for cases where the signal is load-bearing but at lower fidelity than current. In community practice, Tune is the lever most often over-used because it requires no organizational conversation: the platform team can lower retention without consulting any application team.

### Filter

Drop a subset of an otherwise-flowing signal, typically at OpenPipeline (logs / events / spans) or at the source SDK (custom metrics).

Examples:

- OpenPipeline pipeline that drops DEBUG / TRACE level logs in production buckets
- Span filter that excludes spans from healthcheck endpoints
- Metric filter that excludes test / synthetic-traffic dimensions
- Log filter that drops noisy known-benign error patterns (e.g., expected 404s on /favicon.ico)

Filter is the most targeted lever — keep the load-bearing subset, drop the noise. In community practice it is also the lever most likely to drift over time: a filter that was correct in 2024 may suppress a signal that became load-bearing in 2026. Filters need ownership and periodic review.

> <sub>**Sources:** [OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow), [Optimize (DT docs)](https://docs.dynatrace.com/latest/administer/manage-your-costs/optimize), [Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"each timeseries is billed for no more than one data point per minute."* Examples are illustrative; the underlying mechanisms are documented per-capability.</sub>

<a id="when-to-cut"></a>
## 3. When to Cut

Cut applies when the signal has no consumer that justifies the cost-of-emission. In community practice, three diagnostic questions settle it:

### Q1 — Who looks at this signal?

If the answer is "nobody for the last 90 days," the signal is a candidate. The audit pattern: query notebook open events, dashboard queries, and alert configurations that reference the signal. If none exist over a 90-day window, the signal is operationally dark.

**Counter-question:** is the signal a *compliance* requirement (audit logs, security events, regulator-mandated retention)? Compliance retention is not a value question — the signal must exist for the contract / regulation even if no one looks at it. Do not Cut compliance signals; Tune retention to the minimum mandated period instead — and verify that period against your specific regulatory framework.

### Q2 — Does any alert / SLO depend on this signal?

If the signal feeds a workflow, an SLO calculation, a Davis problem-detection input, or a Cost Monitor, it is load-bearing in a way that's hard to see by reading logs / dashboards. Cross-check alert configurations before recommending Cut.

### Q3 — Has this signal generated actionable insight in the last incident?

An audit by incident — for the last 5 production incidents, did this signal contribute to detection, diagnosis, or post-mortem? If consistently no, the signal is operationally low-value and Cut is appropriate.

### How to Cut safely

1. **Communicate before disabling.** Find the team that owns the workload emitting the signal, even if they're not the team consuming it. The emit-side team may have a non-obvious dependency.
2. **Stage the Cut.** Disable in a non-production environment first, observe for one week, then promote to production.
3. **Document the Cut.** A short note in the team's runbook on what was disabled, when, and why. If the signal needs to come back, the documentation tells the next operator how.
4. **Set a review date.** Cuts that were correct in 2024 may be wrong in 2026 — schedule a 6-month review of the disabled signals list.

<a id="when-to-tune"></a>
## 4. When to Tune

Tune applies when the signal is load-bearing but at lower fidelity than the current configuration. Three categories of tuning:

### Retention tuning

In community practice, the most common Tune: logs / spans / events stored for 35 days when the use case only references the last 7 days. Retention is set per bucket and can be re-configured at any time. The workflow that works:

1. Audit query history: what's the longest lookback that actually fired against this bucket in the last 90 days?
2. Add a buffer — typically 1.5-2× the longest observed lookback.
3. Verify the buffer covers known periodic patterns: month-end batch jobs, quarterly audits, annual cleanups.
4. Apply the new retention; observe for one full periodic cycle (often a month) before declaring success.

Retention tuning is the easiest lever to justify because it has no impact on emission, ingestion, or current investigation — only on historical lookback that wasn't being used anyway. It is the lever to reach for first when in doubt.

### Sampling tuning

For traces especially. Reduce trace-ingest sample rate from 100% (all spans) to a lower rate (e.g., 25% — keep 1 in 4 traces). Workflow:

1. Determine the *statistical* requirement: at what sampling rate do you still detect error patterns reliably? (In community practice, 10-25% is often enough for apps with sustained traffic — verify against your own error rates.)
2. Prefer head-based sampling (deterministic per-trace) where it meets the need — it is simpler to reason about.
3. Keep error and exception traces at a higher rate where your sampling mechanism supports it (for example, tail-based sampling in an OpenTelemetry Collector) — confirm what your ingest path offers before relying on it.
4. Measure investigation success after one month — can your team still root-cause issues with the new sample rate?

**In an OpenTelemetry Collector, sample whole traces, not single spans.** The Dynatrace OTel Collector includes two trace-consistent samplers: `tail_sampling`, which decides after a trace completes (the mechanism in step 3), and `probabilistic_sampler`, a rate sampler whose decision is keyed to the trace — *"For traces pipelines, the source of randomness is always the TraceID."* Avoid any processor that drops a random fraction of spans one span at a time: it cuts volume by the same ratio, but leaves most traces with spans missing. OTEL-04 (Trace Instrumentation) covers head versus tail sampling and the two-tier Collector layout tail sampling needs; SPANS-07 (Grail Buckets & OpenPipeline) covers the OneAgent and OpenPipeline sides.

### Resolution tuning

For metrics. Lengthening a metric's collection interval lowers `data_points` consumption — **but only above one minute**. Dynatrace aggregates sub-minute measurements into one-minute buckets and bills each timeseries for at most one data point per minute, so moving a metric from 10-second to 1-minute collection changes nothing on the bill, while moving it from 1-minute to 5-minute cuts its billed points ~5×. Workflow:

1. What SLO depends on this metric? If it's a high-criticality SLO (sub-minute MTTD), keep one-minute resolution.
2. Otherwise, consider 5-minute or longer — Dynatrace names less-critical metrics, metrics read over hours or days, and slow-changing metrics such as disk usage as candidates. Longer intervals leave gaps at one-minute resolution, which can affect existing alerts.
3. Apply per-metric, not globally — some metrics warrant high resolution; most do not.

### Query-side tuning

The three tuning categories above are all ingest- or storage-side. **Logs, Events, and Traces also bill on query execution** — a Query capability separate from Ingest and Retain (FINOPS-01 §9 documents the schema; `client.source` — a dashboard URL for dashboard tiles — attributes the scan to a dashboard rather than a person). That makes query volume a fourth Tune surface — Dynatrace's own guidance is that with log queries *you are charged per execution* of every auto-refresh. In community practice, on a tenant with a wall-mounted dashboard estate it is often the largest one nobody is looking at. Note the asymmetry: metric queries through the `timeseries` command are always included and never billed, so this lever is about dashboards and notebooks reading **logs, events, and traces**, not metric tiles. A `makeTimeseries` over logs is a log query, not a metric query, and bills like one.

Three dials, in the order worth pulling them:

**1. Refresh cadence.** A dashboard on a 1-minute auto-refresh runs every one of its tile queries roughly **1,440 times a day**. Moving it to 5 minutes cuts that by ~5× and changes nothing about what the dashboard *shows* — the same tiles, the same queries, the same data, just re-read less often. It is among the cheapest consumption reductions in the platform because it costs no fidelity at all. DASH-02 §6 has the per-audience cadence table (NOC wall 1-2 min, on-call 2-5 min, executive wall 10-15 min, investigation manual); the FinOps read on that table is that anything faster than its audience needs is pure waste. Start by finding dashboards refreshing faster than their tier warrants.

**Caveat — log buckets on Retain with Included Queries.** Within that bucket's Included Queries retention period, *"you can query it as often as you want, with no Query consumption"*; only the logs a query reads outside that period bill under Log - Query. A dashboard whose log tiles read only such a bucket, inside that period, consumes no Query at any refresh cadence as long as your queries stay within the included query volume: *"In any 24-hour period, the queries you run can scan up to 15 times the volume of log data currently retained within the Included Queries retention period."* Above that volume, *"the Dynatrace team reaches out to help you evaluate and optimize your query consumption."* Check which bucket and time range a tile reads before tuning its cadence for cost. Cadence still matters for event and trace tiles, and for log tiles on buckets without the option.

**2. Tile default time ranges.** A tile whose default range is 30 days scans 30 days on every refresh, even when every viewer immediately narrows to the last hour. Multiply by cadence and this dominates. Set each tile default to the range the tile is actually *read* at, and let viewers widen deliberately.

**3. Dashboard count.** Duplicate near-identical dashboards multiply query volume by the number of copies. Consolidating five team-specific clones behind one `$team` variable is a **Cut**, not a Tune — it removes the queries rather than adjusting them — and it belongs in §3 with the other Cut decisions. It appears here because it is usually discovered while auditing cadence.

> **SaaS 1.344 (rollout from 07/29/2026): dashboard queries stop automatically when the browser tab closes.** Check that your tenant is on 1.344 or later. This removes a small, hard-to-attribute slice of consumption from queries that outlived the tab that started them. **It is not a lever you operate**, and it does not change the arithmetic above: an **open** tab still refreshes on its interval and still bills for every scan. Cadence and tile scope remain the load-bearing controls; treat 1.344 as removing an accounting nuisance, not as a substitute for tuning.

> **Rolling out (SaaS 1.350): tiles in a collapsed row skip their queries.** Staged tenant rollout from 11/04/2026 — verify whether it has reached your tenant. The release note says this *"reduces load time and query cost"*, so a tile nobody reads by default can sit in a collapsed row. Until the release reaches your tenant, cadence and tile scope remain the controls.

> **Preview (SaaS 1.352): DQL query guardrails.** *"Account admins can now cap the maximum amount of data a single DQL query can scan"*, per user or group, with an environment-wide default. *"When a query hits the cap, Grail returns partial results and attaches a warning to the response."* SaaS 1.352 rollout started 12/01/2026 and the feature is a preview — verify it is available to your account before relying on it. Until then, cadence and tile scope remain the controls.

> **Rolling out (SaaS 1.353): in-context Logs tabs read up to 1,000 records at no query cost.** Staged tenant rollout from 12/14/2026 — verify whether it has reached your tenant. The release note says the **Logs** tabs in **Infrastructure & Operations** and **Kubernetes** now show *"Up to 1,000 log records included at no query cost"*. Until the release reaches your tenant, cadence and tile scope remain the controls.

Query-side tuning has one property that makes it unusually easy to sell: unlike retention or sampling, it is **fully reversible and costs no fidelity**. If a team discovers that 5 minutes is too slow for their incident workflow, put it back. Nothing was discarded.

### When NOT to Tune

- **Compliance-mandated retention:** tune *down to the minimum*, not below.
- **Security-investigation logs:** under-sampling here is paid for during the next breach investigation. Sampling decisions on security signals merit security-team sign-off.
- **SLO-feeder metrics:** if the metric is the foundation of an availability SLO, reducing resolution may break the SLO calculation. Verify before tuning.
- **The dashboard that is your detection surface:** if a NOC wall dashboard is how an incident is actually noticed, slowing its refresh trades money for detection time. Tune cadence on the dashboards nobody watches in real time first, and leave the ones on the wall alone.

> <sub>**Sources:**</sub>
> - <sub>[Best practices for Log Management and Analytics (DT docs)](https://docs.dynatrace.com/latest/best-practices/ingest/lma-best-practices) — per-bucket retention periods</sub>
> - <sub>[What's new in SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344) — *"Dashboard queries now stop automatically when you close the tab or navigate away."*; the page shows *"Rollout start: July 29, 2026"*</sub>
> - <sub>[What's new in SaaS 1.350 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-350) — *"Tiles in a collapsed row skip their queries, which reduces load time and query cost."*; the page shows *"Rollout start: November 4, 2026"*</sub>
> - <sub>[What's new in Dynatrace SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Account admins can now cap the maximum amount of data a single DQL query can scan"*; *"When a query hits the cap, Grail returns partial results and attaches a warning to the response."*; the page shows *"Rollout start: December 1, 2026"*</sub>
> - <sub>[What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"The Logs tab in Infrastructure & Operations now includes several improvements"*; *"The Logs tab in Kubernetes now includes several improvements"*; *"Up to 1,000 log records included at no query cost"*; the page shows *"Rollout start: December 14, 2026"*</sub>
> - <sub>[Probabilistic Sampling Processor (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/probabilisticsamplerprocessor) — *"To achieve consistency, sampling randomness is taken from a deterministic aspect of the input data."*; *"For traces pipelines, the source of randomness is always the TraceID."*</sub>
> - <sub>[Dynatrace OTel Collector manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/main/manifest.yaml) — lists `probabilisticsamplerprocessor` and `tailsamplingprocessor`, read 10/29/2026; [Dynatrace OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector) — *"This support covers only the components and their versions that are included in the Dynatrace OTel Collector."*</sub>
> - <sub>**Derived:** a sampler that decides span by span, rather than by trace ID, keeps partial traces — the contrast with the probabilistic-sampler quote above.</sub>
> - <sub>[Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"For metrics collected at intervals shorter than one minute, Dynatrace aggregates the incoming measurements into fixed one‑minute buckets for efficient storage and querying. Therefore, each timeseries is billed for no more than one data point per minute."*; *"Longer ingest intervals can introduce gaps when you view data at one‑minute resolution. This can impact existing alerting setups."*</sub>
> - <sub>[Metrics consumption (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics#query) — *"Querying metrics with the DQL timeseries command is included with Metrics - Ingest & Process, regardless of where the query originates"*; *"A query that reads logs, traces, or events can generate query consumption for that data type even when it outputs a timeseries."*</sub>
> - <sub>[Optimize dashboards running log queries (DT docs)](https://docs.dynatrace.com/latest/observe/logs/lma-use-cases/lma-log-query-dashboard) — *"If you are using log queries, you are charged per execution."*</sub>
> - <sub>[Log Analytics overview (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics) — *"you can query it as often as you want, with no Query consumption."*; Query bills *"Uncompressed log data scanned by DQL queries, except data within an Included Queries retention period"*; *"In any 24-hour period, the queries you run can scan up to 15 times the volume of log data currently retained within the Included Queries retention period."*</sub>
> - <sub>[Log Management & Analytics consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"If you exceed the included query volume, the Dynatrace team reaches out to help you evaluate and optimize your query consumption."*</sub>

<a id="when-to-filter"></a>
## 5. When to Filter

Filter applies when the signal is useful overall but specific subsets are noise. The most common filter targets:

### Logs — severity-based filters

DEBUG / TRACE logs in production. In community practice, debug-level logging left on in production is a common cause of an ingest spike, and it is the highest-impact filter. Verify against your own data. Logs can be filtered on ingest with OneAgent log ingest rules or OpenPipeline — sent to a different bucket or dropped outright — conditionally on app or environment.

Implementation: OpenPipeline pipeline with a drop processor whose matching condition combines `matchesValue(loglevel, {"DEBUG", "TRACE"})` with a predicate that scopes it to production sources (for example a host-group or Kubernetes-namespace field). Full syntax covered in OPLOGS.

**Common mistake:** dropping ALL DEBUG everywhere. Some pre-production environments need DEBUG; some pre-incident-replay scenarios need DEBUG. Filter on environment, not globally.

### Spans — endpoint-based filters

Healthcheck endpoints (`/health`, `/ping`, `/readiness`, `/liveness`) emit one span per check, often every few seconds, and almost never carry diagnostic value. A trace filter that drops these is high-impact, low-risk.

**Common mistake:** dropping spans from any endpoint matching `/health` — some apps have legitimate `/health/<subsystem>` endpoints that are diagnostically valuable. Be specific.

### Logs — pattern-based filters for known-benign noise

Repetitive log lines that are *known to be benign* (e.g., favicon.ico 404s, robots.txt 404s, expected timeout messages from a known-flaky third-party). Drop them; they were never going to be investigated.

**Common mistake:** filtering on broad patterns. *"Drop all 404s"* hides the day a real customer flow starts 404-ing. Filter on the specific path or message pattern, not the category.

### Metrics — high-cardinality dimension filters

Custom metrics emitted with a high-cardinality dimension (user.id, request.id, span.id as a label) produce one time series per unique value, and every series that sends data points is billed for them. Filter the dimension at the SDK or at ingest — an OpenPipeline DQL or Remove-fields processor — keep the metric, drop the high-cardinality label.

**Common mistake:** assuming the dimension is the data. Often, the metric is useful at aggregate (counts per minute) and the dimension was added for debug-style exploration. Confirm before dropping the dimension.

### Where the filter runs — OpenPipeline or the Collector

For logs, traces and events, an OpenPipeline drop saves Retain, not Ingest & Process. Log ingest is metered on *"raw data in bytes sent to Dynatrace before enrichment and transformation"*, and for Ingest & Process Dynatrace states that *"logs you filter out or drop during processing still count"*. A record dropped in OpenPipeline has already been sent. Metrics are the exception: data points are counted after processing, so a metric drop in OpenPipeline also reduces Metrics - Ingest & Process, and removing a high-cardinality dimension there can lower it.

For data that reaches Dynatrace through an OpenTelemetry Collector, the same filter can run in the Collector instead. The `filter` and `transform` processors are both in the Dynatrace OTel Collector, so they are within Dynatrace support. A record the Collector drops is never sent, so it never reaches the ingest meter.

![Where the Filter Runs — and Which Meters It Avoids](images/03-filter-placement-meters_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Filter point | Saves Ingest & Process | Saves Retain | Can route instead of drop | Rule lives in | Covers |
|--------------|------------------------|--------------|---------------------------|---------------|--------|
| OTel Collector | Yes | Yes | No — drop is final | Every Collector | Collector-routed data only |
| OpenPipeline | No | Yes | Yes — short-retention bucket | One place | All sources |
Metrics are counted after processing: an OpenPipeline metric drop also avoids Metrics - Ingest & Process.
OneAgent logs do not pass through a Collector: filter them with OneAgent log ingest rules or in OpenPipeline.
Where the raw records may be needed later, keep OpenPipeline as the default filter point.
-->

The trade-offs decide which to use:

- **A Collector drop is final.** The data never reaches Dynatrace, so the OpenPipeline alternatives — routing it to a short-retention bucket instead of dropping it, or changing the rule later and keeping what arrives — are gone for that data. Where the raw records may be needed later, keep OpenPipeline as the default.
- **A Collector rule lives in every Collector.** Each Collector that carries the data needs the same rule, and they drift apart unless they are deployed from one configuration. An OpenPipeline rule is one place for every source.
- **It only covers data that passes through a Collector.** OneAgent logs do not. Filter those with OneAgent log ingest rules (above; FAQ-08 explains how they decide what is stored) or in OpenPipeline.

### When to Filter vs Tune

In this entry's framing, Filter targets a *known-noisy subset*. Tune adjusts a *parameter applied to everything*. If the noise is concentrated in a subset you can name ("DEBUG logs in prod," "healthcheck spans," "synthetic-traffic dimension on app metric X"), Filter. If the noise is *diffuse* ("all our traces are too detailed for the value they provide"), Tune the sample rate.

### Filter ownership and review

In community practice, filters drift: a rule that was correct in 2024 may suppress a signal that became load-bearing in 2026. Every filter needs:

- An owner (the team responsible for the filtered signal)
- A rationale (what makes the filtered subset noise)
- A review date (6-12 months)

Filters without owners become invisible cost optimization that no one can safely change.

> <sub>**Sources:**</sub>
> - <sub>[Best practices for Log Management and Analytics (DT docs)](https://docs.dynatrace.com/latest/best-practices/ingest/lma-best-practices) — filter logs on ingest with OneAgent or OpenPipeline</sub>
> - <sub>[DQL matcher in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/dql-matcher-in-openpipeline) — `matchesValue`: *"Searches the records for a specific value in a given attribute."*; *"One of the patterns in the array matches attribute value."* [DQL functions in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/openpipeline-dql-functions), which lists `in`: *"These functions apply exclusively to the DQL processor."*</sub>
> - <sub>[Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"High-cardinality dimensions, such as user IDs or request IDs, significantly increase metric storage requirements. Removing a high-cardinality dimension reduces the number of stored timeseries and can lower cost."*</sub>
> - <sub>[OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow), OPLOGS series (OpenPipeline Logs) — full filter-syntax depth</sub>
> - <sub>[Log Management & Analytics consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"Ingested data is the amount of raw data in bytes sent to Dynatrace before enrichment and transformation."*</sub>
> - <sub>[Log Management & Analytics consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"logs you filter out or drop during processing still count"*; *"Dropped logs are not stored, so they don't generate Retain or Retain with Included Queries consumption."*</sub>
> - <sub>[Dynatrace OTel Collector manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/main/manifest.yaml) — lists `filterprocessor` and `transformprocessor`, read 10/29/2026; [Dynatrace OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector) — *"This support covers only the components and their versions that are included in the Dynatrace OTel Collector."*</sub>
> - <sub>[Telemetry (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry) — *"For traces and events, Ingest & Process is billed on the volume of data sent to Dynatrace, measured before enrichment and processing, so data you drop during processing still counts."*; *"For metrics, it is billed when custom metric data points are saved in Grail, so dropped metrics do not count."* [Metrics (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics) — *"Because data points are counted after processing, any metric data points you drop during processing do not contribute to consumption."*</sub>
> - <sub>**Derived:** a record dropped in the Collector is never sent, so the ingest definition above does not count it.</sub>

<a id="decision-tree"></a>
## 6. Decision Tree by Data Type

A working version of this entry's framework for each major data type — verify each recommendation against your tenant's actual usage patterns before applying it:

### Logs

1. **Cut first?** Is the log-emitting application code still relevant? If a service emits logs no one reads and the service itself is on a deprecation path, Cut at the application.
2. **Filter next?** Are DEBUG / TRACE logs being emitted in production? Filter at OpenPipeline — or, for logs that arrive through an OpenTelemetry Collector and will not be needed later, in the Collector, which also saves Ingest & Process (§5). Are known-benign patterns repeating (favicon 404s, etc.)? Filter pattern-by-pattern.
3. **Tune last?** Adjust retention per bucket based on actual lookback patterns. Move buckets between Retain and Retain-with-Included-Queries tiers based on query frequency.

### Traces

1. **Cut first?** Is the service still in active use? If not, OneAgent / OTel SDK can be disabled for the service entirely.
2. **Filter next?** Are healthcheck spans dominating volume? Filter them at the OpenPipeline pipeline. Are synthetic-test traces inflating ingest? Filter them.
3. **Tune last?** Reduce overall sample rate, keeping error traces at higher rate (differential sampling).

### Metrics

1. **Cut first?** Is the custom metric still in use? Audit Notebooks, Dashboards, and alerts.
2. **Filter next?** Are high-cardinality dimensions inflating data_points without value? Drop the dimension at the SDK.
3. **Tune last?** Lengthen the ingest interval for non-SLO-feeder metrics beyond one minute (e.g., 1 min → 5 min). Going from 10 s to 1 min saves nothing — sub-minute collection is already billed as one data point per minute.

Retention is not a metrics cost lever below 462 days: *"Shortening a metrics bucket's retention below 462 days does not reduce your Retain cost"*, because *"Only data you keep beyond day 462 generates Metrics - Retain consumption."* SaaS 1.349 adds custom metric buckets with their own retention (staged tenant rollout; verify it has reached your tenant). Use a shorter retention for compliance or data minimization, not for cost.

### Synthetic monitors

1. **Cut first?** Is anyone watching this monitor? Disable monitors no one has touched in 90 days.
2. **Tune next?** Reduce frequency (5min → 15min) for monitors that don't feed sub-15-minute SLOs.
3. **Filter** — N/A for synthetic; synthetic actions are atomic, no subset to filter.

### Real User Monitoring (RUM)

RUM bills **per session** (`billed_sessions` — FINOPS-01 §7), so the unit of waste is a session nobody looks at.

1. **Cut first?** Is anyone watching this RUM application? An instrumented application with no dashboard, no SLO, and no owner is pure cost — every session it produces is billed and none is read. This is the highest-yield RUM lever and the one most often missed, because RUM instrumentation is usually added once and never revisited. Audit applications against actual dashboard, SLO, and alert references before assuming any of them is load-bearing.
2. **Tune next?** Session retention. Apply the same discipline as log retention in §4 — audit the longest lookback that actually fired against session data in the last 90 days, then add a 1.5–2× buffer, then verify the buffer covers known periodic patterns before applying. On SaaS, RUM user sessions are kept for 35 days by default (*"The default retention time for both user events (including user interactions) and user sessions is 35 days"*); longer retention is available only through a preview (*"You can extend data retention by joining the Extended retention for RUM and Synthetic preview"*). Unless your environment has joined that preview, retention is not a cost dial; go straight to step 3. On Dynatrace Managed, API 1.344 added `userSessionRetention` to the Cluster API v2 environment storage settings.
3. **Filter last?** Session Replay sampling is the main subset dial — replay is the expensive part of a session, and a sampled replay rate usually preserves the investigative value. Excluding specific user actions (health-probe clicks, synthetic-traffic paths, internal admin routes) trims the rest.

### Dashboards and other query volume

Cross-cutting rather than a data type — this is the consumption caused by *reading* logs, events, and traces, and Digital Experience Monitoring data, which has its own query billing event (see the query-side tuning subsection in §4). Metric queries through `timeseries` are always included and never billed, so metric-only dashboards are out of scope here.

1. **Cut first?** Duplicate and abandoned dashboards. Five team-specific clones of one dashboard run five times the queries; consolidate them behind a `$team` variable. A dashboard nobody has opened in 90 days that is still auto-refreshing on a wall screen is the pure-waste case.
2. **Tune next?** Refresh cadence, then tile default time ranges. A 1-minute refresh runs each tile query ~1,440×/day; 5 minutes cuts that ~5× with no change to what the dashboard shows. Match cadence to audience using the DASH-02 §6 table. Log tiles reading a Retain with Included Queries bucket inside its included period are not billed per query, so cadence is not a cost lever for them (§4).
3. **Filter** — the query equivalent of a filter is scoping the tile query itself: narrow the bucket, and add the filter early in the pipeline. This is DQL optimization rather than a consumption lever per se, but it reduces bytes scanned on every one of those 1,440 executions. Dropping fields you do not render is not part of this lever: it shrinks the result, not the scan. On a validation tenant (10/23/2026) the same filtered `summarize` over 15 minutes of logs scanned 419.4 MB with or without a `fields` command straight after `fetch`.

### Host monitoring (Full-Stack / Infrastructure)

1. **Cut first?** Decommission hosts that no longer host workload. Downgrade Full-Stack to Infrastructure for hosts that don't need code-level visibility.
2. **Tune** — no granularity dial for host monitoring; the lever is monitoring mode (Full-Stack / Infrastructure / Foundation).
3. **Filter** — N/A; host monitoring is per-host billed.

### Automation Workflows

Automation Workflow bills **workflow-hours**: every deployed standard workflow is billed for each hour it exists, run or not (FINOPS-01 §7).

1. **Cut first?** Delete standard workflows nobody uses — they bill every hour they exist, whether they ran in the last 90 days or not. Deleting moves a workflow to the trash, where a standard workflow stops consuming workflow-hours and can be restored for 30 days, so the cut is reversible inside that window.
2. **Tune next?** Where a workflow qualifies, make it a simple workflow, and leave unfinished work as a draft — neither consumes workflow-hours. **Reducing schedule frequency does not reduce Automation Workflow consumption**; it only reduces the Standard Function Calls and query usage of the tasks each run executes.
3. **Filter** — workflow filtering is at the trigger condition (only fire if X), which is an action-level filter. Like schedule frequency, it trims the AppEngine and query usage of the runs, not the workflow-hours.

> <sub>**Sources:** Per-capability billing semantics: [DPS docs](https://docs.dynatrace.com/latest/administer/license/concepts). [Calculate your consumption of Automation Workflow (DT docs)](https://docs.dynatrace.com/latest/administer/license/automation/automation-consumption) — *"Standard workflows consume workflow hours."*; *"Simple workflows do not directly consume workflow hours"*; *"Draft-only workflows do not directly consume workflow hours"*; *"Each workflow execution triggers Standard Function Calls that execute tasks"* [Delete and restore workflows (DT docs)](https://docs.dynatrace.com/latest/operate/manage-workflows/workflows-delete) — *"A standard workflow no longer consumes workflow hours."*; *"Trashed workflows are kept for 30 days."* [Metrics consumption (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics#query) — *"Querying metrics with the DQL timeseries command is included with Metrics - Ingest & Process, regardless of where the query originates"* [Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"each timeseries is billed for no more than one data point per minute."* [Log Management & Analytics consumption (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics/log-analytics-dps-consumption) — *"Query: GiB scanned during DQL query execution"* [DQL best practices (DT docs)](https://docs.dynatrace.com/latest/best-practices/reference/dql-best-practices) — *"Select the amount of processed data by selecting fields early"* (processed, not scanned). [Metrics consumption (DPS), Retain (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics) — *"Only data you keep beyond day 462 generates Metrics - Retain consumption."*; *"Shortening a metrics bucket's retention below 462 days does not reduce your Retain cost"*; *"Use a shorter retention period for compliance or data-minimization purposes instead."* [What's new in SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349) — *"Metrics now supports custom buckets."*; *"Configure custom retention per bucket."* [Data retention periods (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/data-retention-periods) — *"The default retention time for both user events (including user interactions) and user sessions is 35 days"*; *"You can extend data retention by joining the Extended retention for RUM and Synthetic preview"* [Dynatrace API 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-api/sprint-344).</sub>

<a id="tradeoffs"></a>
## 7. Trade-offs and Hidden Costs

![Cut · Tune · Filter — Lever Trade-offs](images/03-cut-tune-filter-tradeoffs_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Lever | Impact | Friction | Reversibility | Hidden cost | Mitigation |
|-------|--------|----------|---------------|-------------|------------|
| Cut | ★★★ Eliminates activity | High (emit-side coordination) | High (re-enable) | Lost visibility during future unrelated incident | 6-month review, stage in non-prod, document rationale |
| Tune | ★★ Proportional reduction | Low (platform-team unilateral) | Medium (re-tune) | Forensic lookback shortened; tail-distribution sampled out | Buffer 1.5-2× longest lookback, differential sampling, per-metric not global |
| Filter | ★★★ Targeted; preserves rest (OpenPipeline or Collector) | Medium (pattern owner sign-off) | High (remove filter) | Filter drift — noise becomes signal over time; Collector rules drift across Collectors | Owner per filter, 6-month review, specific not category-wide, env-scoped; deploy Collector rules from one configuration |
-->

| Lever | Visible benefit | Hidden cost | Mitigation |
|-------|-----------------|-------------|------------|
| **Cut** | Largest cost reduction; eliminates underlying activity | Lost visibility may surface during an unrelated future incident — "I wish we still had X" | 6-month review cadence; documented Cut rationale; non-prod staging before prod |
| **Tune (retention)** | Easy to apply; no emit-side coordination | Forensic / audit lookback becomes shorter — the next breach investigation may exceed the new retention window | Audit longest *historical* lookback used; buffer 1.5-2×; coordinate with security on logs of audit interest |
| **Tune (sampling)** | Reduces trace volume proportionally | Tail-of-distribution patterns (rare errors, edge-case latency) may sample out | Keep error / exception traces at higher rate (differential sampling); review investigation-success metrics after first month |
| **Tune (resolution)** | Reduces metric data_points | SLO calculations with sub-resolution sensitivity may break or become noisy | Per-metric, not global; preserve high resolution for SLO-feeder metrics |
| **Filter (severity)** | Drops known-noisy log volume | A real DEBUG-level diagnostic might be needed during a future deep-investigation | Filter on environment (prod only), not globally; keep DEBUG flowing in pre-prod |
| **Filter (endpoint)** | Drops healthcheck-span volume | If a healthcheck endpoint starts misbehaving, the noise *was* the signal | Filter on specific paths, not patterns; monitor health endpoints at the underlying-app layer instead |
| **Filter (pattern)** | Drops known-benign error patterns | The known-benign pattern may shift to known-malign without a clear signal | Pattern-specific, not category-wide; document the rationale per filter |
| **Filter (cardinality)** | Reduces metric series explosion | The cardinality may have been load-bearing for a specific debug workflow | Confirm with the team that added the high-cardinality dimension; preserve the dimension on a subset if needed |

### The category of trade-off that hurts most

**Coverage gaps surface at the worst moment.** A Cut to a synthetic monitor that no one watches is fine — until the day the corresponding service has a real outage and the absent monitor would have caught it 20 minutes earlier. In community practice, the cost-savings math from optimization tends to understate this risk by treating signals as if their value were proportional to their use-frequency. Signal value is observed to be highly skewed — most signals are operationally dark most of the time and load-bearing during specific incidents. The exact distribution depends on your workload and incident patterns; verify it in your own environment.

**Mitigation:** never optimize a signal that participates in incident-response workflows without explicit incident-team sign-off. *"Did the last 3 incidents reference this signal?"* is a better question than *"is anyone querying this dashboard regularly?"*

<a id="wx-logs"></a>
## 8. Worked Example — Production Log Stream

**Scenario:** The FINOPS-02 weekly burn-rate alert fires on Monday morning. The `payments-prod` bucket grew 60% week-over-week. The platform team wants to act before the next Cost Monitor anomaly.

### Step 1 — Diagnose

Run the FINOPS-01 §6 query to confirm the bucket-level numbers. Then drill in. The drill-down is itself a 7-day log query, so it scopes to the bucket and samples: `samplingRatio:100` reads about one record in a hundred, and the query scales the counts back up. On a validation tenant (10/23/2026), one hour of one bucket broken down by log level scanned 987.6 MB unsampled and 15.3 MB sampled, and the large levels came back within about 1% of the exact counts. Rare levels are much less precise (ERROR was estimated at 800 against 1,161), so re-run a level you care about unsampled over a short window.

> <sub>**Sources:** [DQL data source commands (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/data-source-commands) — the `fetch` sampling example, *"to get an estimation"*, multiplies by `takeAny(dt.system.sampling_ratio)`. [DQL best practices (DT docs)](https://docs.dynatrace.com/latest/best-practices/reference/dql-best-practices) — *"a fraction ( 1/<samplingRatio> ) of all available raw records is returned."*</sub>

```dql
// Diagnose the spike — payments-prod log volume by loglevel over the last 7 days
// samplingRatio:100 reads ~1/100 of the records; counts are scaled back up.
// Good for the shape of the distribution; rare levels are imprecise.
fetch logs, bucket:{"payments-prod"}, from:-7d, samplingRatio:100
| summarize { record_count = count() * takeAny(dt.system.sampling_ratio) }, by:{ loglevel }
| sort record_count desc
```

Suppose the result shows DEBUG = 14M records, INFO = 800K, WARN = 50K, ERROR = 5K. DEBUG is overwhelmingly dominant.

### Step 2 — Frame the levers

- **Cut?** The payments service is in active use — its logs are load-bearing. Cut is not the right lever.
- **Tune?** Retention is already 14 days. Lowering retention won't help the ingest spike.
- **Filter?** DEBUG logs in production are the canonical Filter target. The application team may have left a feature-flag DEBUG enabled in a recent deploy, or DEBUG is on permanently and shouldn't be.

**Filter is the right lever.** Specifically, an OpenPipeline pipeline that drops `loglevel == "DEBUG"` records bound for the `payments-prod` bucket.

### Step 3 — Coordinate before filtering

Ping the payments team before adding the filter. Two outcomes possible:

1. **Team confirms DEBUG should not be on in prod:** they fix the application config; the ingest returns to baseline; no filter needed. (Best outcome — root-cause fix.)
2. **Team explains DEBUG was intentionally enabled for an ongoing investigation:** add the filter with a time-boxed expiry (e.g., 30 days), and notify the team when the filter is removed.

### Step 4 — Implement (after coordination)

Implementation depth lives in OPLOGS. The filter spec at the framework level:

- Scope: records bound for the `payments-prod` bucket
- Condition: `matchesValue(loglevel, {"DEBUG", "TRACE"})`
- Action: drop
- Owner: platform team (with payments team as informed party)
- Review: 6 months

### Step 5 — Verify and measure

After deploying the filter, the FINOPS-02 daily burn-rate alert should show the bucket returning to baseline within 24-48 hours. If it doesn't, the spike has a different root cause (volume from non-DEBUG levels) and the framework loops back to Step 1 with a sharper question.

The diagnose → frame → coordinate → implement → verify loop is this entry's practice rather than a Dynatrace procedure — adapt it to your team's actual change-management process.

> <sub>**Sources:** [OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow).</sub>

<a id="wx-metrics"></a>
## 9. Worked Example — High-Cardinality Metric

**Scenario:** Metrics-Ingest billable usage is climbing. The FINOPS-01 §8 query shows `monitoring_source == "other"` (custom metrics, with no included quota) dominating. One specific custom metric, `app.request.processed`, is contributing 70% of the volume.

### Step 1 — Diagnose the cardinality

Query the metric's dimensions to find the high-cardinality one:

```dql
// Cardinality audit — how many distinct series a metric is producing
//
// Corrected 08/12/2026: `describe` is a STANDALONE command taking a data object
// (`describe metric.series`), not a pipeline stage — appending `| describe` failed with
// "1 mandatory parameter is missing: dataObject". It also reports the SCHEMA, not per-dimension
// cardinality, so it cannot answer this question. Count distinct dimension values directly.
//
// For the scenario: filter metric.key == "app.request.processed" and count distinct app.name, endpoint, request.id.
// Runnable demo of the same pattern on an ActiveGate self-monitoring metric:
fetch metric.series, from:-24h
| filter metric.key == "dt.sfm.active_gate.thread_pool.queue_size"
| summarize {
    series          = count(),
    distinct_gates  = countDistinctExact(dt.active_gate.id),
    distinct_pools  = countDistinctExact(thread_pool_name)
  }

// Read it as: `series` is the metric's cardinality. A dimension whose distinct count runs to
// thousands or millions is the one multiplying your series count — that is the cost driver.
```

Suppose the result shows: `app.name` (12 values), `endpoint` (47 values), `request.id` (8.4M values). `request.id` is the runaway dimension — every request creates a new time series.

### Step 2 — Frame the levers

- **Cut?** The metric itself (`app.request.processed`) is useful — it's the count of processed requests. Cut would lose load-bearing data.
- **Tune?** Lengthening the ingest interval helps proportionally but doesn't address the cardinality root cause.
- **Filter?** Drop the `request.id` dimension at the SDK or at ingest. The metric remains; the cardinality explosion stops.

**Filter is the right lever.** Specifically, remove the `request.id` label from the metric emission.

### Step 3 — Coordinate before changing

`request.id` was added for some reason. The application team may have used it for per-request debugging via traces or logs (where high cardinality is appropriate). If yes — confirm the use case is satisfied via spans / logs, not metrics. If no — the label can be removed.

### Step 4 — Implement

Implementation lives in the application's metric-emission code (OneAgent SDK, OpenTelemetry SDK, etc.). The framework-level spec:

- Source: application emitting `app.request.processed`
- Change: remove `request.id` label
- Owner: app team
- Review: not needed — root-cause fix

### Step 5 — Verify

After the app team deploys the change, the metric's cardinality should drop to the cross-product of remaining dimensions (`app.name` × `endpoint` = ~564 series instead of 8.4M+). Billable data_points should drop accordingly.

### The pattern

High-cardinality metrics are a documented cost driver — Dynatrace's guidance names user IDs and request IDs, and advises avoiding volatile dimensions when creating custom metrics. In community practice the root cause is usually a label that belongs on a span or log record rather than a metric dimension. The fix is structural — emit it as a span attribute (where high cardinality is fine) and remove it from the metric.

> <sub>**Sources:** [Metrics consumption (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics). [Best practices for optimizing metrics cost (DT docs)](https://docs.dynatrace.com/latest/best-practices/observe/best-practices-metrics) — *"High-cardinality dimensions, such as user IDs or request IDs, significantly increase metric storage requirements. Removing a high-cardinality dimension reduces the number of stored timeseries and can lower cost."*; *"avoid using volatile dimensions"*. The demo cardinality query executed on a SaaS tenant 10/05/2026 (136 series, 5 ActiveGates, 17 thread pools; no notifications).</sub>

<a id="cross-refs"></a>
## 10. Cross-References to Implementation Depth

This entry is the *framework* — it answers *which lever, when, why*. The implementation depth (how to write the OpenPipeline filter, how to configure retention per bucket, how to tune sample rate) lives in adjacent series:

| For depth on... | See |
|------------------|-----|
| Bucket strategy and retention configuration | **ORGNZ** topic series |
| OpenPipeline filter syntax for logs | **OPLOGS** topic series |
| OpenPipeline for non-log signals (spans, metrics, events) | **OPIPE** topic series |
| Trace sampling configuration | **SPANS** topic series |
| Custom metric emission with OneAgent SDK or OpenTelemetry | **OTEL** topic series |
| Synthetic monitor configuration and frequency tuning | **SYNTH** topic series |
| Optimization in the maturity-roadmap context | **ADOPT-05** notebook |
| `dt.cost.costcenter` / `dt.cost.product` label setup at ingest | **FAQ-02** (tagging sources, standards, strategy) |

This entry is intentionally shallow on syntax — the goal is to structure the decision before the team reaches for the implementation depth in the adjacent series. Reach for the right *lever* first; then read the adjacent series for the *handle*.

> <sub>**Sources:** Cross-reference targets are the project's existing topic series. Implementation depth is owned in those series, not duplicated here.</sub>

<a id="recommendation"></a>
## 11. Recommended Approach

A repeatable workflow for using the three-lever framework when an alert (FINOPS-02) fires:

1. **Diagnose at the bucket / capability / dimension level.** Use the FINOPS-01 §6-§10 queries to pinpoint *where* the consumption is. "Logs are up" is not enough — *which bucket, which loglevel, which app*.
2. **Frame the lever before reaching for syntax.** Ask the three diagnostic questions: is this signal load-bearing (Cut?), is the parameter wrong (Tune?), is a subset noisy (Filter?). Pick one lever; reaching for two at once muddies the diagnosis.
3. **Reach for the upstream-most lever that solves the problem.** Cut at source > Filter at OpenPipeline > Tune at storage. Each step downstream is cheaper to implement but moves further from the root cause.
4. **Coordinate before implementing.** The team that owns the workload should be informed (Cut, Filter) or consulted (Tune on their signal). Cost optimization done unilaterally erodes trust faster than it saves money.
5. **Implement, verify, document.** The FINOPS-02 burn-rate alert is also the verification mechanism — if the change worked, the alert should clear within 24-48 hours. Document the change with owner, rationale, review date.
6. **Set the review cadence.** Every Cut and every Filter should have a documented review date (6 months default). Reviews catch the case where the optimization was correct at the time and isn't anymore.
7. **Resist the urge to combine optimizations across teams in one change.** One team, one lever, one change at a time. Bundled cost reductions become un-debuggable when something breaks.

<a id="summary"></a>
## 12. Summary

Every DPS consumption-reduction option reduces to one of three levers: Cut (stop emitting), Tune (adjust a parameter), or Filter (drop a subset). Match the lever to the question — *is the signal load-bearing*, *is the parameter wrong*, *is a subset noisy*. Bias toward upstream levers — emission-time changes beat ingest-time changes beat storage-time changes. Coordinate before changing; document with owner, rationale, and review date. The cost savings that hurt most are the ones that surface six months later during an incident, because someone optimized a signal that turned out to be load-bearing — mitigate by treating signals that participate in incident response as off-limits without incident-team sign-off.

## Next Steps

- Read **FINOPS-01** if you skipped it — the *what is being consumed* picture is the diagnostic foundation for the levers in this entry.
- Read **FINOPS-02** for the alert-and-forecast layer that signals *when* a lever needs to be reached for.
- Read **ORGNZ** for bucket strategy and retention configuration — the structural decisions that make Tune effective.
- Read **OPLOGS** for log-pipeline filter syntax — the implementation depth for the Filter lever on logs.
- Read **OPIPE** for OpenPipeline beyond logs — Filter implementations for spans, metrics, and events.
- Audit your tenant's most-expensive bucket against the §8 worked example. Apply the diagnose → frame → coordinate → implement → verify loop once; build the muscle.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/docs).*</sub>
