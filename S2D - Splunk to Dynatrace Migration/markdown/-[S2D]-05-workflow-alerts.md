# S2D-05: Alert Migration - Workflow-Based Alerts

> **Series:** S2D — Splunk to Dynatrace Migration | **Notebook:** 5 of 9 | **Created:** January 2026 | **Last Updated:** 12/25/2026

## Overview

While Davis Anomaly Detectors are preferred for continuous monitoring, some Splunk alerts are better suited for workflow-based alerting. This notebook explains when and how to use Dynatrace Workflows for alert migration.

![Workflow vs Anomaly Detector](images/05-workflow-vs-anomaly-detector.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Feature | Anomaly Detector | Workflow |
|---------|-----------------|----------|
| Execution | Continuous | Scheduled |
| Max sliding window (Timeseries) | 60 minutes | Unlimited |
| AI Integration | Davis AI | Manual logic |
| Cost | DQL query cost per execution | Workflow hours + Standard Function Calls + DQL query cost |
| Use for | Continuous alerts up to 60 minutes; over 60 minutes as a Records custom alert | Over 1 hour where a Records alert won't fit, scheduled runs (e.g., 6 AM daily), business-hours-only alerting, report-style alerts |
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [When to Use Workflows for Alerting](#when-to-use-workflows-for-alerting)
2. [Drawbacks of Workflow-Based Alerts](#drawbacks-of-workflow-based-alerts)
3. [Basic Alerting Workflow Structure](#basic-alerting-workflow-structure)
4. [Example Workflow Query](#example-workflow-query)
5. [Event Creation JavaScript](#event-creation-javascript)
6. [Schedule Configuration](#schedule-configuration)
7. [Alternative: Business Hours with Anomaly Detectors](#alternative-business-hours-with-anomaly-detectors)
8. [Important Disclaimers](#important-disclaimers)
9. [Migration Checklist](#migration-checklist)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Workflows enabled |
| **Permissions** | `automation:workflows:write`, `storage:logs:read`, `storage:buckets:read`, `storage:smartscape:read`, `openpipeline:events.davis:ingest` (to raise the event) |
| **Knowledge** | Understanding of Dynatrace Workflows |

## Learning Objectives

By the end of this notebook, you will be able to:

1. Identify when workflows are more appropriate than anomaly detectors
2. Structure a basic alerting workflow
3. Configure scheduled triggers
4. Create events from workflow results

<a id="when-to-use-workflows-for-alerting"></a>
## When to Use Workflows for Alerting
### Use Workflows When:

1. **Query timeframe exceeds 1 hour, and a records-based custom alert does not fit**
   - Anomaly Detectors have a maximum sliding window of 60 minutes. A records-based custom alert (S2D-04) covers a longer lookback in `from:`, with the threshold as a final `filter`
   - Use a workflow when the alert is report-style, or must do more than raise an event
   - Example: A daily report on 7-day log volume trends

2. **Alert runs on a schedule (few times per day)**
   - Scheduled reports that happen at specific times
   - Example: Run every weekday at 6 AM

3. **Alert is disabled for extended periods**
   - Business hours-only alerting
   - Example: Alert every 5 minutes during 8 AM - 6 PM only

4. **Alert is actually a report**
   - Some Splunk "alerts" are reports that always trigger
   - Indicators:
     - Returns multiple appended datasets
     - Threshold of 0 for consistently large results
     - Very large timeframes

### Use Anomaly Detectors When:

- Continuous, real-time monitoring is needed
- Timeframe is ≤ 60 minutes
- Alert should run every minute
- Dynatrace Intelligence problem correlation is beneficial

<a id="drawbacks-of-workflow-based-alerts"></a>
## Drawbacks of Workflow-Based Alerts
Before choosing workflows, consider these limitations:

| Aspect | Impact |
|--------|--------|
| **License consumption** | Every standard workflow is billed per hour it exists, regardless of how often it runs; the DQL it runs is billed separately as query consumption |
| **Setup effort** | More complex than anomaly detectors |
| **Event handling** | Manual event creation required |
| **Event lifetime** | *"Problem-opening events can be refreshed and therefore kept open by sending the same payload again."* Timeout: *"If not set, 15 is used."* It is *"capped to a maximum of 360 minutes (6 hours)"* |
| **No Dynatrace Intelligence correlation** | Won't be correlated with other problems |

> <sub>**Sources:** [Ingest an event (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/events/events-ingest-post).</sub>

<a id="basic-alerting-workflow-structure"></a>
## Basic Alerting Workflow Structure
A typical alerting workflow has three main components:

### 1. Trigger (Schedule)

Defines when the workflow runs:

| Schedule Type | Use Case | Example |
|--------------|----------|----------|
| Fixed time | Daily reports | Every day at 9:00 AM |
| Time interval | Regular checks | Every 10 minutes |
| Cron | Complex schedules | Weekdays at 6 AM (a Fixed time trigger on selected days also covers this) |

### 2. Query (DQL Execution)

Executes the DQL query to retrieve data:
- Unlike Timeseries custom alerts, does NOT require timeseries output
- Can return single aggregated values
- Timeframe specified in the query, not from notebook/dashboard selector

### 3. Event Creation (JavaScript)

Evaluates results and creates events if threshold exceeded:
- Extracts values from query results
- Compares against threshold
- Creates custom event with appropriate properties

<a id="example-workflow-query"></a>
## Example Workflow Query
Unlike Anomaly Detectors, workflow queries often return a single aggregated value:

```dql
// Workflow alert query - returns single count
// Timeframe explicitly specified (last 7 days)
fetch logs, from:now()-7d
| filter status == "ERROR"
| filter matchesPhrase(k8s.deployment.name, "payment-service")
| summarize error_count = count()
```

### Query with Dimensions

Add dimensions to provide context in the event:

```dql
// Query with dimensions for event context
// dt.entity.cloud_application is deprecated (semantic dictionary); its Smartscape successors are not on log records yet (10/2026)
fetch logs, from:now()-24h
| filter status == "ERROR"
| summarize error_count = count(), by:{k8s.deployment.name, k8s.namespace.name, dt.entity.cloud_application}
| filter error_count > 100
| sort error_count desc
```

<a id="event-creation-javascript"></a>
## Event Creation JavaScript
The final workflow step uses JavaScript to create events. Here's a template:

```javascript
// Event Creation Template
import { result } from '@dynatrace-sdk/automation-utils';
import { eventsClient } from '@dynatrace-sdk/client-classic-environment-v2';

export default async function () {
  // Get query results from previous step
  const queryResult = await result('query_step_name');
  const records = queryResult.records;

  // Configuration
  const THRESHOLD = 100;
  const ALERT_TITLE = '[AppName] High Error Count';

  // Check each result against threshold
  for (const record of records) {
    const errorCount = record.error_count;
    const entityId = record['dt.entity.cloud_application'];

    // No entity, no event. An unattributed event lands on the environment - see below.
    if (errorCount <= THRESHOLD || !entityId) continue;

    await eventsClient.createEvent({
      body: {
        eventType: 'ERROR_EVENT',
        title: ALERT_TITLE,
        // Attribution. This is the line that lets the event join an existing problem.
        entitySelector: `entityId("${entityId}")`,
        properties: {
          'error.count': String(errorCount),
          'deployment.name': record['k8s.deployment.name'],
          'team': 'checkout'
        },
        timeout: 75 // minutes: longer than the schedule interval, so each run refreshes the open event (max 360)
      }
    });
  }
}
```

Set `timeout` longer than the schedule interval; with the default 15 minutes, an hourly run's event closes 45 minutes before the next run.

The Run JavaScript action docs describe this retrieval pattern: *"Use the automation-utils SDK for a concise way to retrieve a predecessor task's result"*. If you need the execution ID, the runtime passes it as `executionId` (*"The runtime injects workflow and task identifiers into the function parameters"*).

### Why `entitySelector` is the load-bearing line

Davis groups alerts by the entity they are *about*. Most Davis events carry `dt.smartscape_source.id` — the Smartscape entity ID of whatever the signal concerns; 84.9% did on a validation tenant over 7 days, 08/11/2026 — and the documented rule is that the same-Smartscape-entity rule groups all events sharing the same `dt.smartscape_source.id` value. Events naming the same entity inside the correlation window collapse into **one** problem that updates as the condition persists.

On the ingest API you do not set that field directly. You attribute the event with `entitySelector`, and the event is associated with the entity it resolves. The failure mode is quiet by design: if `entitySelector` is not set, the event is associated with the environment (`dt.entity.environment`) entity — one bucket for the entire tenant. Technically attributed, useless for correlation.

**That fallback is the whole failure, and it runs in the opposite direction from the one people expect.** An event with no `entitySelector` does not become unmergeable — it becomes maximally mergeable, because one bucket for the entire tenant means every such alert names the same entity, and on a validation tenant such events collected in large problems. Measured there over 7 days to 10/12/2026, across all event sources and not only API posts, the 2,053 problems attached to the environment entity alone averaged **14.7 events each** (up to 633), against **1.1** for the 3,042 problems attached to a real entity. Not every environment-only problem comes from a missing `entitySelector`, because some integrations report against the environment themselves. An API event posted without one, though, lands there by definition. This is a structural failure rather than a sensitivity one, and no threshold change fixes it.

**The loop is what makes this destructive.** A scheduled workflow that iterates records emits one event per breaching row per run. Attributed, an hourly run against twelve breaching deployments keeps twelve problems updated — one per deployment, each naming the workload that broke. Unattributed, that same run folds all twelve into **one** problem on the environment entity, and every subsequent run folds into it too. You do not get an alert storm; you get a single permanently-open problem that names the whole tenant, cannot be routed to an owner, and no longer tells you which deployment is failing. This is the single most common way a migrated Splunk alert stops being useful in Dynatrace, and it does not look like a threshold problem when you go to debug it.

### Getting a usable entity ID

Use an ID the query already returns; do not derive one from a display name.

The dimensioned query in the previous section groups by `dt.entity.cloud_application`, which is a real entity ID (`CLOUD_APPLICATION-<id>`) and drops straight into `entityId(...)`. The semantic dictionary marks the field `deprecated` (read 10/14/2026), but its Smartscape successors (`dt.smartscape.k8s_deployment` and its siblings) are not on log records yet, so it is still the workload ID to use here. **`k8s.deployment.name` is not a substitute** — on the tenant this notebook was validated against, those values come back normalized with a trailing wildcard (`"recommendationservice-*"`, `"cartservice-*"`), so matching on the name is not dependable.

**Confirm your IDs actually resolve before trusting them.** The Smartscape node ID and the classic entity ID are different strings for the same workload — `K8S_DEPLOYMENT-<id>` and `CLOUD_APPLICATION-<id>` — and `id_classic` is the bridge between them. Run this against your own estate:

```dql
// Do the entity IDs in your alert query resolve to real workloads?
// A null smartscape_id means that row cannot be attributed - skip it, don't send it.
// dt.entity.cloud_application is deprecated (semantic dictionary); its Smartscape successors are not on log records yet (10/2026)
fetch logs, from:now()-24h
| filter status == "ERROR"
| summarize error_count = count(), by:{k8s.deployment.name, k8s.namespace.name, dt.entity.cloud_application}
| filter error_count > 100
| lookup [smartscapeNodes "K8S_DEPLOYMENT", "K8S_STATEFULSET", "K8S_DAEMONSET", "K8S_REPLICASET", "K8S_JOB", "K8S_CRONJOB" | fields id, id_classic],
    sourceField: dt.entity.cloud_application, lookupField: id_classic, fields:{smartscape_id = id}
| sort error_count desc
| limit 5
```

Executed against the validation tenant over 24 hours on 11/02/2026, the top five breaching rows resolved like this:

| `k8s.deployment.name` | `k8s.namespace.name` | `error_count` | resolved `smartscape_id` |
|---|---|---:|---|
| `fluent-bit` | `dynatrace-fluent-bit` | 1,117,049 | `K8S_DAEMONSET-<id>` |
| *(null)* | `online-boutique` | 1,086,402 | *null* |
| `recommendationservice-*` | `hipstershop` | 196,718 | `K8S_DEPLOYMENT-<id>` |
| *(null)* | *(null)* | 142,577 | *null* |
| *(null)* | `kube-system` | 140,685 | *null* |

**Three of the top five do not resolve, including the second largest.** All three carry no `dt.entity.cloud_application` value, so there is nothing to look up. The lookup spans all six workload node types because a `dt.entity.cloud_application` value can map to any of them: the `fluent-bit` row resolves to a DaemonSet, not a Deployment.

Skip the rows that stay null rather than sending an unattributed event for them. An event you cannot attribute is worse than no event: it lands on the environment entity, and on the validation tenant above, problems attached to the environment alone averaged 14.7 events each and named nothing actionable. No tuning will stop it. If a workload you care about lands in that group, the fix is upstream — get the workload properly monitored — not in the alerting template.

To find detectors already failing this way in your tenant, AIOPS-02 §8 ranks them by firing count and shows which are unattributed; AIOPS-03 §1 covers the correlation rules themselves, and ALERT-99 §3 explains which Davis data object to count when you audit.

> <sub>**Sources:** [Avoid overalerting (DT docs)](https://docs.dynatrace.com/latest/best-practices/intelligence/avoid-overalerting) — "The same Smartscape entity rule groups all events that share the same `dt.smartscape_source.id` field value.", [Ingest an event — POST /api/v2/events/ingest (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/events/events-ingest-post) — `entitySelector` is optional, and "If not set, the event is associated with the environment (`dt.entity.environment`) entity." **Derived:** the skip-unresolvable-rows rule combines that documented environment fallback and same-entity grouping rule with the measured resolution gap in the table above.</sub>

<a id="schedule-configuration"></a>
## Schedule Configuration
> **Illustrative only.** Dynatrace has no `schedule:` YAML format. Set these values in the workflow's schedule trigger, which offers Fixed time, Time interval and Cron schedule. Fixed time and Time interval triggers default to UTC (*"IANA time zone for the configured time. Default: UTC."*); a Cron schedule defaults to your browser's locale (*"The time zone defaults to your browser's locale."*). Set the time zone explicitly.

### Fixed Time Schedule

Run at specific times:

```yaml
# Every day at 9:00 AM
schedule:
  type: fixed
  time: "09:00"
  timezone: "America/New_York"
```

### Interval Schedule

Run at regular intervals:

```yaml
# Every 6 hours
schedule:
  type: interval
  interval: "6h"
```

### Cron Schedule

Complex scheduling with cron expressions. Cron is for *"advanced scheduling patterns not covered by fixed time or time interval"*; Fixed time can *"Run at a specific time on days you define"*, so the weekday example below works as a Fixed time trigger too:

```yaml
# Weekdays at 6 AM
schedule:
  type: cron
  expression: "0 6 * * 1-5"
  timezone: "America/New_York"
```

<a id="alternative-business-hours-with-anomaly-detectors"></a>
## Alternative: Business Hours with Anomaly Detectors
For business hours-only alerting, consider these alternatives before using workflows:

### Option A: Filter by Hour in Query

Add hour-of-day filtering to exclude off-hours. Without `timezone:`, `getHour` uses the time zone of the query request, which is not always UTC. Set the time zone explicitly.

**Custom-alert query** (no `from:`/`to:`, per S2D-04 Step 1):

```dql
// Paste into the custom alert WITHOUT from:/to:
fetch logs
| filter status == "ERROR"
| fieldsAdd hour = getHour(timestamp, timezone:"America/New_York")
| filter hour >= 8 and hour < 18
| makeTimeseries count = count(default: 0), interval:1m
```

Notebook preview of the same query:

```dql
// Filter logs to business hours only (8 AM - 6 PM in YOUR time zone - set it explicitly)
// Notebook PREVIEW: remove from:-24h when you paste it into the custom alert
fetch logs, from:-24h
| filter status == "ERROR"
| fieldsAdd hour = getHour(timestamp, timezone:"America/New_York")
| filter hour >= 8 and hour < 18
| makeTimeseries count = count(default: 0), interval:1m
```

> **Turn off the missing-data alert for this query.** With `default: 0`, off-hours minutes count as 0 instead of null, so this query has no gaps while any record exists in the window. Without `default: 0`, off-hours minutes have no matching records and `makeTimeseries` leaves them null: on a test tenant (12/25/2026) the same preview returned 841 null points out of 1,441 over 24 hours. With the missing-data alert on, Dynatrace *"regularly checks whether the sliding window of the anomaly detection configuration contains any measurements"*, and the docs *"recommend disabling missing data alerts for sparse data streams, where measurements are not expected in regular intervals, as it will result in alert storms."*
>
> <sub>**Sources:** [Anomaly detection configuration (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-configuration) — *"If the alert is active, Dynatrace regularly checks whether the sliding window of the anomaly detection configuration contains any measurements."*</sub>

### Option B: Workflow to Enable/Disable Detector

Create a workflow that enables/disables the anomaly detector on schedule:

1. Morning workflow (8 AM): Enable detector
2. Evening workflow (6 PM): Disable detector

This preserves the benefits of Dynatrace Intelligence while limiting alert times.

<a id="important-disclaimers"></a>
## Important Disclaimers
1. **This pattern raises an event rather than notifying directly**
   - The alert then flows through Davis problem correlation and your problem-triggered notification workflows (see WFLOW and ALERT-03)
   - A workflow *can* send email or Slack directly (*"Automate sending out-of-the-box emails based on the events and schedules defined for your workflows."* — [Email (DT docs)](https://docs.dynatrace.com/latest/operate/email)), but that bypasses correlation

2. **Event lifetime is set by the timeout**: the event closes when its timeout expires unless the workflow resends the same payload
   - *"Problem-opening events can be refreshed and therefore kept open by sending the same payload again."*
   - Timeout: *"If not set, 15 is used."* It is *"capped to a maximum of 360 minutes (6 hours)"* ([Ingest an event (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/events/events-ingest-post))

3. **License considerations**
   - Every standard workflow is billed per hour it exists, regardless of how often it runs: *"Workflow hours are the number of hours that a workflow has existed in your environment, measured since the point of its creation."*
   - The DQL the workflow runs is billed separately as query consumption
   - Each run also consumes Standard Function Calls: *"Each workflow execution triggers Standard Function Calls that execute tasks—each execution is an invocation."* ([Automation (DT docs)](https://docs.dynatrace.com/latest/administer/license/automation/automation-consumption))
   - See [Workflow consumption documentation](https://docs.dynatrace.com/docs/shortlink/dps-automation-consumption)

<a id="migration-checklist"></a>
## Migration Checklist
| Step | Action |
|------|--------|
| 1 | Confirm workflow is appropriate (see criteria above) |
| 2 | Create DQL query with explicit timeframe |
| 3 | Confirm the query returns a usable entity ID per row (`dt.entity.*`), not just a name |
| 4 | Configure schedule trigger |
| 5 | Implement event creation logic |
| 6 | Test workflow execution |
| 7 | Configure notification routing |

## Next Steps

- **S2D-06: ArrayMovingSum** - Rolling sums within the detector's 60-minute window, and longer rolling windows on dashboards
- **S2D-07: Metric Creation** - For performance-critical alerting queries

## References

- [Dynatrace Workflows](https://docs.dynatrace.com/docs/shortlink/workflows)
- [Workflow Schedules](https://docs.dynatrace.com/docs/shortlink/workflows-schedules)
- [Workflow Consumption](https://docs.dynatrace.com/docs/shortlink/dps-automation-consumption)
- [Run JavaScript action (DT docs)](https://docs.dynatrace.com/latest/operate/default-workflow-actions/run-javascript-workflow-action)
- [Workflow actions (DT docs)](https://docs.dynatrace.com/latest/operate/connectors-overview)
- [Event Ingest API](https://developer.dynatrace.com/develop/sdks/client-classic-environment-v2/#createevent)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
