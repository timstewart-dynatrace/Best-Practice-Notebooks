# NRLC-04: Alert & Workflow Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 4 of 9 | **Created:** April 2026 | **Last Updated:** 12/30/2026

## Overview

Alerts are the highest-stakes migration artifact — they wake people up. This deep dive covers the structural mismatch between NR alert policies and Gen3 Dynatrace, where alert routing lives in **Workflows** (not the Gen2 Alerting Profile object). It covers how NRQL conditions become anomaly detectors, which conditions translate directly and which you redesign, the notification mapping (Workflow tasks instead of standalone Notification Channels), and the dual-alert window pattern that protects on-call during cutover.

**What needs a decision, not a translation:** a static NRQL condition becomes a static-threshold detector with the same numbers. Baseline conditions become adaptive detectors, which you tune again. APM, infrastructure and synthetic conditions often overlap with detection that Dynatrace already does, so check that first (§5). Mute rules become maintenance windows and workflow filters (§8). Secrets are always re-entered (§6).

**Two terms to keep apart:** a New Relic *workflow* routes issues to destinations. A Dynatrace *Workflow* is an automation with a trigger and tasks, and sending a notification is one kind of task. They share a name but don't map one to one.

---

## Table of Contents

1. [NR Alert Model](#nr-alerts)
2. [DT Alert Model](#dt-alerts)
3. [Policy → Workflow](#policies)
4. [NRQL Condition → Metric Event](#nrql-conditions)
5. [APM Condition → Dynatrace Intelligence Adaptive Baseline](#apm-conditions)
6. [Notification Channel Mapping](#channels)
7. [Dual-Alert Window Pattern](#dual-alert)
8. [Mute Rules & Maintenance Windows](#muting)
9. [Runbook: Alert-Only Migration](#runbook-alerts)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | On-call leads, SRE, platform engineers wiring alert paths |
| **Standalone** | This notebook is self-contained for alert + workflow migration. No required prerequisite reading. |
| **Optional depth** | NRLC-02 (translating NRQL by hand), NRLC-08 (validation), NRLC-09 (end-to-end runbook, configuration as code) |
| **High-stakes warning** | Alert migration affects on-call. Plan a dual-alert window of 1–2 weeks before NR alerts are silenced. |
| **Permissions** | To run the example queries: `storage:spans:read`, `storage:events:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="translation-ctx"></a>
## Embedded Translation Context — Alert Condition Query Patterns

Each NRQL alert condition contains a query that becomes a DQL Metric Event. The patterns below cover the vast majority of alert conditions — enough to migrate alerts without consulting the full NRLC-02 translation guide.

An anomaly detector evaluates these queries, so each one returns a timeseries at `interval:1m` and sets no `from:` (*"The query result must be of the type timeseries, either by using timeseries or makeTimeseries DQL commands"*; *"The query must have a time interval explicitly set to interval:1m"*; *"You can't set timeframes using from: and to: DQL operators with this configuration"*). With the Timeseries data type, a `fetch … | summarize` query returns one row and does not work as a detector query. A custom alert with the Records data type does accept aggregation queries (*"a records-based analyzer supports a wider range of Grail queries. This means that you can use a variety of commands, such as aggregation commands, to set the threshold."*).

### Threshold on simple count
```sql
-- NRQL
SELECT count(*) FROM TransactionError WHERE appName = 'checkout'
-- threshold: above 10 for at least 5 minutes
```

```dql
// DQL (Metric Event query)
fetch spans
| filter dt.service.name == "checkout" and isNotNull(endpoint.name)
| filter span.status_code == "error"
| makeTimeseries failures = count(default: 0), interval:1m
// threshold: failures > 10
```

NR `TransactionError` becomes request spans (`isNotNull(endpoint.name)`) whose `span.status_code` is `"error"`. Do not translate it as `isNotNull(error)`: `error` is not a Dynatrace field, so that filter matches only spans where some instrumentation set a custom `error` attribute. On the validation tenant it counted 0 failures on a service with 235 of 749 requests failing in five minutes (10/05/2026) — an alert built on it never fires. For service-level failure counts the `dt.service.request.failure_count` metric is the alternative.

### Percentile threshold
```sql
-- NRQL
SELECT percentile(duration, 95) FROM Transaction WHERE appName = 'api'
-- threshold: above 1.0 for at least 5 minutes
```

```dql
fetch spans
| filter dt.service.name == "api" and isNotNull(endpoint.name)
| fieldsAdd duration_ms = duration / 1ms
| makeTimeseries p95_ms = percentile(duration_ms, 95), interval:1m
// threshold: p95_ms > 1000
```

Convert `duration` to milliseconds before `makeTimeseries`, so the threshold is a plain number. Dividing the timeseries afterwards (`p95[] / 1ms`) returns a type-mismatch warning and no values.

### Error rate threshold
```sql
-- NRQL
SELECT percentage(count(*), WHERE error) FROM Transaction
-- threshold: above 5 (= 5%) for 5 minutes
```

```dql
fetch spans
| filter isNotNull(endpoint.name)
| makeTimeseries {errors = countIf(span.status_code == "error", default: 0), total = count(default: 0)}, interval:1m
| fieldsAdd error_pct = 100.0 * errors[] / total[]
| fieldsRemove errors, total
// threshold: error_pct > 5
```

### What to Check per Condition Pattern

| Condition pattern | What to check after translating |
|------------------|-------|
| Static threshold on count/avg/sum | The threshold is in the unit the query returns |
| Percentile threshold | `percentile(field, N)` with the field already converted to a plain number |
| Percentage threshold | `100.0 * countIf(x) / count()` with the same denominator as NR |
| Baseline (NR adaptive) | Don't port the numbers. Use an adaptive detector and tune it during the dual-alert window |
| APM condition (built-in error rate, etc.) | Whether Dynatrace already detects this for the service (§5) before you build a detector |

> <sub>**Sources:** [Set up anomaly detectors via API (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api) — *"The query must have a time interval explicitly set to interval:1m"*, [anomaly-detection-configuration (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-configuration) — *"a records-based analyzer supports a wider range of Grail queries."*. **Derived:** the three queries were run on a validation tenant on 11/30/2026 and each returned a 1-minute timeseries.</sub>

<a id="nr-alerts"></a>
## 1. NR Alert Model

NR's alert model is a 3-tier structure:

```
Alert Policy
  ├─ Alert Condition (NRQL, APM, Infrastructure, Synthetic, ...)
  │   ├─ Threshold (warning, critical)
  │   └─ Duration / Aggregation
  └─ Notification Channel (Email, Slack, PD, Webhook, ...)
```

Conditions are typed:
- **NRQL Condition** — query + threshold; most flexible, most common
- **APM Condition** — prebuilt detection (error rate, response time, throughput)
- **Infrastructure Condition** — host/process metrics with thresholds
- **Synthetic Condition** — monitor-result-based
- **External Service Condition** — cross-service detection

The migration target depends on the source condition type.

<a id="dt-alerts"></a>
## 2. DT Alert Model

Dynatrace Gen3 splits NR's monolithic alert into two layers, with **Workflows** replacing the Gen2 Alerting Profile + Notification Channel pattern:

```
Metric Event (the detection)
  │ schema: builtin:anomaly-detection.metric-events (classic) / builtin:davis.anomaly-detectors (Gen3)
  │ query (DQL or metric expression)
  │ threshold + operator
  │ duration (n out of m samples)
  └───── raises a Detected Problem (event)
              │
              └── Workflow (the routing + action layer)
                    │ trigger: detected problem event
                    │ filter: severity, entity attributes, tags, bucket
                    └── Tasks (run in sequence or parallel):
                          │ Slack Send message / Send email / PagerDuty Send event
                          │ HTTP Request / Run JavaScript
                          └── trigger downstream automation
```

The decoupling is intentional: a single detected problem can match multiple Workflows (different teams react differently). Notification *delivery* lives inside Workflow tasks rather than as a separate object — this is the Gen3 model. The legacy Alerting Profile + Notification Channel pattern still exists for backward compatibility but is **not** the recommended Gen3 path.

<a id="policies"></a>
## 3. Policy → Workflow

An NR Alert Policy + its Notification Channels maps to a Gen3 **Workflow** in Dynatrace.

| NR Concept | Gen3 Workflow Equivalent |
|-----------|---------------------------|
| `name` | Workflow name |
| `incidentPreference` (PER_POLICY / PER_CONDITION / PER_CONDITION_AND_TARGET) | Workflow trigger filters + grouping settings |
| Channel binding (channel.id list) | Workflow tasks (one task per delivery target) |
| Channel-level filters | Filter step on the detected problem trigger |

Create one Workflow per NR policy:

- **Trigger:** detected problem event with filter conditions matching the policy's intended scope (severity, affected entities by attribute, bucket scope)
- **Tasks:** one per original notification channel (e.g., a policy with Email + Slack + PagerDuty becomes one Workflow with three tasks)
- **Conditional branches:** for `PER_CONDITION` policies, separate trigger filters per condition; for `PER_POLICY` grouping, a single trigger covers all conditions

Before cutover, compare each Workflow with its NR policy: every channel needs a task.

Delivery targets are deduplicated at the **task** level, not at a separate Notification-object level. Two Workflows that both send to the same Slack channel each name that channel in their own Slack *Send message* task (`dynatrace.slack:slack-send-message`); the bot token behind it lives once, in the Slack connection both tasks reference (§6).

<a id="nrql-conditions"></a>
## 4. NRQL Condition → Metric Event

Each NR NRQL condition becomes a DT Metric Event: a custom alert that uses the `builtin:davis.anomaly-detectors` schema. For each condition:

1. **Translate the NRQL to DQL** that returns a timeseries at `interval:1m` with no `from:` (see the embedded context above).
2. **Run the query on its own** and compare the values with the NR condition's chart for the same hour.
3. **Map the threshold and operator** (first table below).
4. **Map the duration** to a sliding window and a number of violating samples (second table).
5. **Set the event template:** name, description, `event.type`, and the entity the alert is about.
6. **Set the actor** to a service user that can read the queried data: queries run on its behalf.
7. **Create the detector** in the Anomaly Detection app, through the Settings API, or with Terraform (§9).

**Threshold mapping:**

| NR | DT |
|----|----|
| `thresholdType: STATIC` + `operator: ABOVE` | `analyzer.input`: `threshold` + `alertCondition: ABOVE` |
| `thresholdType: BASELINE` | An auto-adaptive or seasonal-baseline detector instead of a static threshold. NR states the threshold in standard deviations; `numberOfSignalFluctuations` (auto-adaptive) and `tolerance` (seasonal) are different scales, so start from their defaults and tune |
| `terms.priority: CRITICAL` | The detector's threshold, with event template `event.type: CUSTOM_ALERT` |
| `terms.priority: WARNING` | One detector holds one threshold. If the condition has only a WARNING term, use it as the threshold. If it has both and the NR warning paged someone, add a second detector for it with `CUSTOM_ALERT` and route it in the workflow. Do not give it an info event type to mark it as "lower severity": *"An info event never opens a problem on its own"*, so no problem-triggered workflow ever sees it |

**Duration mapping:**

| NR | DT |
|----|----|
| `5 minutes` | `slidingWindow: 5, violatingSamples: 5` (1-min granularity) |
| `at least once in 5 minutes` | `slidingWindow: 5, violatingSamples: 1` |
| `for at least 5 minutes` | `slidingWindow: 5, violatingSamples: 5` |
| 61–120 minutes (New Relic allows up to 120) | No 1:1 mapping: `slidingWindow` is *"A numerical value, maximum 60"*, in 1-minute samples. Redesign the condition by hand; a 61–120 sample window does not fit the detector |

> <sub>**Sources:** [builtin:davis.anomaly-detectors schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-davis-anomaly-detectors), [Set up anomaly detectors via API (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api) — *"slidingWindow: A numerical value, maximum 60"*, [Set thresholds for an alert condition (New Relic docs)](https://docs.newrelic.com/docs/alerts/create-alert/set-thresholds/set-thresholds-alert-condition/) — *"The same happens with the maximum time interval, where the amount is 120 minutes"*, [newrelic_nrql_alert_condition (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/nrql_alert_condition.html.markdown) — *"The value is the number of standard deviations from the baseline that the metric must exceed in order to create an incident."*</sub>

**Before it pages anyone:** have a second person compare the DQL with the NRQL for every condition that uses more than one aggregation, a subquery or a custom event. A wrong query with a correct threshold looks healthy and stays silent.

### The correlation requirement NR has no equivalent for

In New Relic an alert is effectively a standalone notification: the condition fires, the policy routes it, and each firing stands on its own. Dynatrace does not work that way, and the difference is not cosmetic — it decides whether your migrated alerts consolidate or multiply.

Most Davis events carry `dt.smartscape_source.id`, the Smartscape entity ID of whatever the signal is about — 84.9% on a validation tenant over 7 days, 08/11/2026. Davis's universal correlation rule groups events that share the same `dt.smartscape_source.id` into a single problem. What happens to a detector event that leaves the field unset is **not documented** — the one documented fallback belongs to the Events API v2, where an event posted without an `entitySelector` is associated with the environment entity. On a validation tenant, events without a `dt.smartscape_source.id` mostly behaved the same way: re-checked 09/28/2026 over 1 day, **3,940 carried `affected_entity_ids` naming the environment entity** and 691 named no entity at all. **Where they land on the environment entity, every such alert names the same entity and merges into the same problem**, and no threshold or duration tuning changes that, because the fault is attribution rather than sensitivity.

This lands at exactly one point in the steps above: the `by:{}` clause the translated DQL inherits from the NRQL `FACET`.

| Detector query groups by | Attribution | Consequence |
|---|---|---|
| An entity dimension the metric already carries (`dt.smartscape.service`, `dt.smartscape.host`, `dt.smartscape.k8s_deployment`) | **Available** — the event template interpolates the grouping dimension into the field, and entity-scoped built-in detectors populate it without extra work | Alerts consolidate per entity |
| A bare string dimension (`appName`, a hostname label, a parsed log field) | **Not available** — there is no entity in the query to attribute to | No entity of its own — on the validation tenant, most such events landed on the environment entity and merged with every other unattributed alert |
| Nothing — a single aggregate series with no `by:` | **Not available** | Same — one shared problem, no usable root cause |

`FACET appName` is the common trap. It *looks* like an entity grouping because in NR it was the unit of alerting, but it translates to a string dimension, and a string is not an entity. The fix is to group the detector query on the entity dimension the metric already carries, then set the detector's event template to interpolate that dimension — AIOPS-02 §4 covers the template mechanics, AIOPS-03 §1 the correlation rules.

**Audit migrated detectors before the dual-alert window (§7) closes.** An unattributed detector passes NR-parity testing cleanly — the alerts do fire, on time, at the right threshold — and the damage only shows up afterwards, by which point the parallel run is over and the NR side is gone. Watch for the right symptom: **not a problem-count spike, but problems whose blast radius makes no sense** — a single problem naming unrelated services with no usable root cause, because the mis-attributed alerts landed on the same environment entity. Measured on a validation tenant over 7 days on 07/31/2026, **36,763 of 251,792 Davis events (14.6%) carried no correlation key**. Re-measured on the same tenant over 7 days on 08/11/2026, the events that had landed on the environment entity ran at **583 firings per correlation across a single entity** — 28,004 firings collapsed into 48 correlations — against **1.1 firings per correlation** for the 192,199 events that named a real entity, and one migrated detector fired 8,005 times into a **single** correlation. AIOPS-02 §8 carries the query that finds them.

> <sub>**Sources:** [Avoid overalerting (DT docs)](https://docs.dynatrace.com/latest/best-practices/intelligence/avoid-overalerting) — "The same Smartscape entity rule groups all events that share the same `dt.smartscape_source.id` field value.", [Ingest an event — POST /api/v2/events/ingest (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/events/events-ingest-post) — "If not set, the event is associated with the environment (`dt.entity.environment`) entity." (Events API v2 only), [Event categories (DT docs)](https://docs.dynatrace.com/latest/intelligence/event-analysis-and-correlation) — *"Informational Davis events aren't sent out as alerts and no problems are opened"*. **Derived:** the three-row attribution table maps the documented same-entity grouping rule onto the `FACET` → `by:{}` translation step this section already describes; its environment-entity outcome for unattributed detectors is the dated tenant observation above, not a documented contract.</sub>

<a id="apm-conditions"></a>
## 5. APM / Non-NRQL Condition → Dynatrace Intelligence Adaptive Baseline

NR's APM conditions ("alert when error rate above 5% for 10 minutes") use a built-in detection model. DT solves the same problem with **Dynatrace Intelligence adaptive baselines** — but the configuration is fundamentally different:

- NR sets a **fixed threshold** with a sensitivity dial.
- DT learns the **expected baseline** for each entity and alerts on statistically significant deviation.

**Check before you build.** An APM condition often exists because NR needed it. Look at which problems Dynatrace already raises for the same service, and build a detector only for the gap. Rebuild infrastructure and synthetic conditions by the same rule.

| NR Condition | DT Target | Recommended DT Refinement |
|-----------|---------------|---------------------------|
| Error rate above N% (APM) | Dynatrace Intelligence error-rate anomaly detector | Raise/lower sensitivity based on baseline width |
| Response time above N ms | Dynatrace Intelligence response-time adaptive detector | Consider pairing with SLO for burn-rate alerts |
| Throughput drop | Dynatrace Intelligence throughput adaptive baseline | — |
| Apdex below N | Custom DT Apdex calculation + DQL anomaly detector. Dynatrace rates Apdex natively for RUM Classic applications ([configure-apdex-web (DT docs)](https://docs.dynatrace.com/classic/observe/rum/configure/configure-apdex-web): *"You can adjust the Apdex thresholds (Satisfactory, Tolerable, and Frustrating) for your application"*) | Keep the NR threshold `T` in the calculation, or the two scores are not comparable |
| NR baseline condition | Auto-adaptive or seasonal-baseline detector (§4) | Tune during the dual-alert window |
| NR outlier condition (one group member differs from its peers) | No direct equivalent: custom alerts offer static, auto-adaptive and seasonal-baseline models, and each evaluates a series against its own threshold or baseline | Split the query by the member (`by:{…}`) and alert on each series, or compute the deviation from the group in DQL |
| Multi-location synthetic | The monitor's own **Outage handling**: global outage, or local outage with a number of failing locations | Set the number of locations and consecutive failures per monitor (NRLC-05) |

**Review pattern:** Dynatrace Intelligence's adaptive nature means DT will fire on different events than NR did. The dual-alert window (§7) catches this — expect DT volume to deviate from NR volume in both directions, and tune from there.

> <sub>**Sources:** [Set up anomaly detectors via API (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api) — *"There are three models to choose from"*, [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"At the monitor level, you can also determine the number of monitor locations that need to fail in order to generate a local outage problem."* **Derived:** the outlier row follows from the three listed models.</sub>

<a id="channels"></a>
## 6. Notification → Workflow Task Mapping

In Gen3, notifications are not standalone objects — they are **tasks inside a Workflow**. Each NR notification channel becomes a task in the policy's Workflow, as in the table below.

| NR Channel | Workflow Task | Migration Notes |
|-----------|---------------|------------------|
| Email | Email: *Send email* (`dynatrace.email:send-email`) | Email addresses copy directly into task config |
| Slack | Slack Connector: *Send message* (`dynatrace.slack:slack-send-message`) | The task references a Slack **connection** holding a bot OAuth token — not a webhook URL. Create the connection; NR's Slack webhook is not reused |
| PagerDuty | PagerDuty Connector: *Send event* | The routing (integration) key lives in a PagerDuty **Events connection**, not in the task |
| OpsGenie | *HTTP Request* (`dynatrace.automations:http-function`), or the Jira Service Management Connector (SaaS 1.349, rollout from 10/27/2026) | No dedicated Opsgenie connector; the API key goes into the request — **reissue required** |
| ServiceNow | ServiceNow Connector (e.g. `dynatrace.servicenow:snow-create-incident`) | Instance credentials live in a ServiceNow connection |
| Webhook | *HTTP Request* (`dynatrace.automations:http-function`) | URL + headers + payload template migrate; **secrets do not** |
| User (channel) | Email: *Send email* | Resolved to user's email |
| xMatters | *HTTP Request* (`dynatrace.automations:http-function`) | No dedicated connector; xMatters webhook URL |

**Critical:** every task that uses a secret (token, webhook URL, API key) **must have its secret rotated and re-entered** — in the app's connection for Slack, PagerDuty, ServiceNow and Microsoft Teams, or in the task config / Dynatrace credentials vault for *HTTP Request* tasks. New Relic secrets don't carry over, so enter them before you enable the Workflow, and run it once to prove that the message arrives.

**Workflow task ordering:** *"The tasks run as a directed acyclic graph (DAG)."* Order comes from the transitions between tasks, not the order they are declared or placed: *"Rearranging the tasks alone doesn't change the logical flow."* A task runs when its predecessors finish in the state its task condition requires (the *"default condition configuration (success and skipped)"*). Make the critical task the predecessor, and set the condition on any task that must also run after a failure.

> <sub>**Sources:** [Upgrade from Classic problem notification to simple workflows (DT docs)](https://docs.dynatrace.com/latest/best-practices/keep-problems-and-alerting-working/upgrade-guide-alert-notification) — classic integration → workflow connector mapping, incl. Opsgenie and xMatters, [Slack Connector setup (DT docs)](https://docs.dynatrace.com/latest/operate/slack/automation-workflows-slack-setup) — *"Your Dynatrace Slack Connector requires an OAuth token to authorize sending messages to Slack."*, [PagerDuty Connector setup (DT docs)](https://docs.dynatrace.com/latest/operate/pagerduty/pagerduty-workflows-setup), [Dynatrace workflow samples — AGENTS.md (Dynatrace GitHub)](https://github.com/Dynatrace/Dynatrace-workflow-samples/blob/main/AGENTS.md) — action identifiers `dynatrace.email:send-email`, `dynatrace.slack:slack-send-message`, `dynatrace.automations:http-function`, [Build workflows (DT docs)](https://docs.dynatrace.com/latest/operate/build), [SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349) — *"Rollout start: October 27, 2026"*.</sub>

<a id="dual-alert"></a>
## 7. Dual-Alert Window Pattern

**Never** silence NR alerts on the same day DT alerts go live. Run both for 1–2 weeks.

### The Pattern

1. Migrate alerts to DT, but route notifications to a **silent test channel** (e.g., a Slack channel only the SRE team sees).
2. Run for 7–14 days.
3. Compare alert volume: DT should match NR within ±10%. If higher, DT is over-alerting (tune thresholds). If lower, DT may be missing detections (review condition logic).
4. Compare alert content: same problem detected at roughly the same time on both platforms?
5. Once dual-alert volume aligns, swap DT to the production channel and silence NR for that policy.
6. Migrate next policy. Don't batch — cutover one policy at a time.

### Volume Comparison Query (DQL)

```dql
fetch dt.davis.problems, from:-7d
| summarize problems = countDistinctExact(display_id), by:{event.name, event.category}
| sort problems desc
```

Count distinct problems, not records. `fetch events | filter event.kind == "DAVIS_PROBLEM"` returns one record per problem *update*: over 24 hours on the validation tenant it returned 15,735 records for 465 distinct problems (10/05/2026), so `count()` there inflates every condition by a factor that depends on how often its problems update. Compare against NR's `Issues` count for the same period. Investigate any condition with > 25% delta.

<a id="muting"></a>
## 8. Mute Rules & Maintenance Windows

A New Relic muting rule selects incidents by their attributes (`policyName`, `conditionName`, `tags.<NAME>`, `entity.guid` and others) and can carry a schedule. Dynatrace splits that into two parts: a **maintenance window** says when and for what, and a filter on the **Problem trigger** stops the notification.

| NR Concept | DT Equivalent |
|-----------|--------------|
| Muting rule without a schedule | A condition in the Problem trigger filter of each affected Workflow. If the mute has been on for months, delete the detector instead |
| Muting rule with a one-time schedule | `builtin:maintenance-windows`, one-time (`once`) trigger, plus the Problem trigger filter below |
| Muting rule with a repeating schedule | `builtin:maintenance-windows`, recurring (`time`) trigger with a recurrence rule, plus the Problem trigger filter below |

**Translating the conditions:** the NR attributes describe the NR incident, so they have no field with the same name in Dynatrace. A mute on `policyName` belongs in the Workflow that replaced the policy. A mute on `conditionName` becomes a filter on the problem's name. A mute on `tags.<NAME>` or `entity.guid` becomes a window scoped by the matching Grail primary field or tag.

> **Choose the schema.** The Settings schema list names two maintenance-window schemas:
>
> - **`builtin:maintenance-windows`** — the Latest Dynatrace maintenance windows. Scope is a DQL filter: *"Window scope uses DQL matcher filter criteria on Grail primary fields and tags."* By default, problems are still detected — *"Dynatrace always detects problems."* — so the mute happens in the workflow: add `maintenance.is_under_maintenance == false` to the **Problem trigger** filter. The schema also lists an optional `suppressProblems` setting: *"When enabled, Davis does not open new problems in the window's scope while the maintenance window is running."* Check that your tenant's schema has it before you plan around it. Windows cannot be back-dated: *"Retroactive maintenance windows are not supported."*
> - **`builtin:alerting.maintenance-window`** — classic maintenance windows, scoped by entity type, entity, entity tags or management zones, with once / daily / weekly / monthly recurrence. Use it only on a tenant still running classic alerting.
>
> **Rolling out (SaaS 1.348, rollout start 10/12/2026, staged tenant rollout):** Synthetic adds *"Support for maintenance windows defined in Settings"*: *"Metrics and events produced by Synthetic monitors are enriched with maintenance window information for any executions that ran during maintenance."* The *"Exclude periods with maintenance windows from availability calculation"* setting then applies to these windows. That covers NR mute rules written against synthetic conditions — verify the feature has reached your tenant before relying on it.

> <sub>**Sources:** [Settings API schemas (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/available-schemas), [builtin:maintenance-windows schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-maintenance-windows), [builtin:alerting.maintenance-window schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-alerting-maintenance-window), [Upgrade from Classic maintenance windows (DT docs)](https://docs.dynatrace.com/latest/best-practices/keep-problems-and-alerting-working/upgrade-from-classic-maintenance-windows), [SaaS 1.348 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348), [newrelic_alert_muting_rule (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/alert_muting_rule.html.markdown). **Derived:** the condition translation pairs the NR muting attributes with the Dynatrace object that carries the same information.</sub>

**Test each window before you rely on it.** Create a short window over a non-production entity, raise a problem there, and confirm that the problem opens and the Workflow stays quiet.

## Summary

Alert migration is the highest-risk phase: errors here wake people up. The pattern is:

1. Translate static NRQL conditions to detectors with the same threshold; build baseline conditions as adaptive detectors; check existing Dynatrace detection before you rebuild APM, infrastructure and synthetic conditions
2. Review every detector's entity attribution (§4) — Dynatrace Intelligence adaptive behavior also differs from NR fixed thresholds
3. Recreate notification secrets manually
4. Rebuild muting rules as maintenance windows, and add the maintenance filter to each Workflow (§8)
5. Run dual-alert for 1–2 weeks before silencing NR
6. Cut over one policy at a time, starting with a low-risk one

Continue to **NRLC-05 Synthetic Monitor Migration** for monitor-type-by-monitor-type migration.

<a id="runbook-alerts"></a>
## 9. Runbook: Alert-Only Migration

Use this order when you migrate only alerts (Metric Events + Workflows).

1. **Inventory.** List every NR policy with its conditions, muting rules, destinations, owner, and how often it fired in the last 90 days. Drop conditions that never led to an action.
2. **Prepare the prerequisites.** Create the service user that runs the detector queries, and the Slack, PagerDuty and ServiceNow connections (§6).
3. **Translate and run each condition query** (embedded context, §4).
4. **Create the detectors**, by one of these routes:

| Route | Use it when |
|-------|-------------|
| Anomaly Detection app | A few detectors, or you are still tuning |
| Settings API, schema `builtin:davis.anomaly-detectors` | You script the creation. Use an OAuth client or a platform token: *"Classic authentication methods like username and password won't work."* The [API guide (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api) has a complete example request |
| Terraform `dynatrace_davis_anomaly_detectors` and `dynatrace_automation_workflow` | You want detectors and Workflows in version control and reviewed as code. NRLC-09 covers configuration as code |

5. **Create one Workflow per policy** (§3), with every task pointed at a **silent test channel**.
6. **Prove each Workflow once.** Run it, read the execution log, and confirm that the message arrives.
7. **Check attribution** of every detector that has fired (§4).
8. **Run the dual-alert window** for 1–2 weeks and compare NR and DT alert volume (§7).
9. **Promote one policy at a time:** switch its tasks to the production channel, then mute the NR policy. Don't delete it yet.
10. **Keep the muted NR policies** until the next on-call rotation signs off. To roll back a policy, unmute it in NR and disable its Workflow in Dynatrace.

**Deployment markers.** If NR alerts were read next to deployment markers, send the same signal to Dynatrace from your pipeline as `CUSTOM_DEPLOYMENT` events through the Events API v2, with an `entitySelector` for the deployed entity.

**Before you re-run a script or template,** list the detectors and Workflows that already exist. Creating a detector a second time gives you two alerts for one fault. Match them by title, and keep the NR policy and condition name in the description so that you can trace each one.

> <sub>**Sources:** [Ingest an event — POST /api/v2/events/ingest (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/events/events-ingest-post), [Set up anomaly detectors via API (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api), [builtin:davis.anomaly-detectors schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-davis-anomaly-detectors) — *"Queries will be executed on behalf of the service user."*, [dynatrace_davis_anomaly_detectors (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/davis_anomaly_detectors.md), [dynatrace_automation_workflow (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/automation_workflow.md).</sub>

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
