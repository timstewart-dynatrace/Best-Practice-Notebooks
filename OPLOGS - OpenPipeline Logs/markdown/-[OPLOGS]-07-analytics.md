# OPLOGS-07: Analytics & Dashboards

> **Series:** OPLOGS — OpenPipeline Logs | **Notebook:** 7 of 8 | **Created:** December 2025 | **Last Updated:** 12/21/2026

## Aggregation, Time Series, and Visualization Queries
This notebook covers aggregation functions, time series analysis, statistical patterns, and dashboard-ready queries for log analytics.

---

## Table of Contents

1. [Aggregation Functions](#aggregation-functions)
2. [Time Series Analysis](#time-series-analysis)
3. [Statistical Analysis](#statistical-analysis)
4. [Dashboard-Ready Queries](#dashboard-ready-queries)
5. [Trend Analysis](#trend-analysis)
6. [Log Pattern Analysis](#log-pattern-analysis)
7. [Operational Dashboard Queries](#operational-dashboard-queries)
8. [📝 Summary](#summary)
9. [➡️ Next Steps](#next-steps)
10. [📚 References](#references)

---


## Prerequisites

- ✅ Access to a Dynatrace environment with log data
- ✅ Permissions to run the DQL cells: `storage:logs:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements))
- ✅ Completed OPLOGS-01 through OPLOGS-06
- ✅ Familiarity with dashboard concepts

<a id="aggregation-functions"></a>
## 1. Aggregation Functions
![Aggregation Functions](images/07-aggregation-functions.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
Aggregation Functions Reference:

Counting Functions:
- count() - Count all records
- countIf(condition) - Conditional count
- countDistinct(field) - Approximate unique count (alias of countDistinctApprox)
- countDistinct(if(condition, field)) - Unique count where condition

Numeric Functions:
- sum(field) - Sum values
- avg(field) - Average
- min(field) - Minimum value
- max(field) - Maximum value

Collection Functions:
- collectArray(field) - All values as array
- takeFirst(field) - First non-null value in record order
- takeLast(field) - Last non-null value in record order
- collectDistinct(field) - Array of unique values

Percentile Functions:
- percentile(field, 50) - Median (p50)
- percentile(field, 95) - 95th percentile
- percentile(field, 99) - 99th percentile
- stddev(field) - Standard deviation

All aggregations must use named aliases for downstream operations.
-->

### Common Aggregation Functions

| Function | Description | Example |
|----------|-------------|---------|
| `count()` | Count records | `summarize {total = count()}` |
| `countIf(condition)` | Conditional count | `countIf(status == "ERROR")` |
| `countDistinct(field)` | Approximate unique count (alias of `countDistinctApprox`); `countDistinctExact` for an exact count | `countDistinct(k8s.pod.name)` |
| `sum(field)` | Sum values | `sum(bytes)` |
| `avg(field)` | Average | `avg(response_time)` |
| `min(field)` | Minimum | `min(timestamp)` |
| `max(field)` | Maximum | `max(timestamp)` |
| `takeFirst(field)` | First non-null value in record order — `sort` before `summarize` for a consistent result | `takeFirst(content)` |
| `takeLast(field)` | Last non-null value in record order — `sort` before `summarize` for a consistent result | `takeLast(content)` |
| `collectDistinct(field)` | Array of unique values | `collectDistinct(loglevel)` |

### 🚨 Important: Named Aliases Required

```dql
// ✅ CORRECT - Named aliases
| summarize {count = count(), errors = countIf(...)}, by: {...}
| sort count desc

// ❌ WRONG - Anonymous aggregation can't be used in sort
| summarize count(), by: {...}
| sort count() desc  // ERROR!
```

```dql
// Basic aggregations
fetch logs, from: now() - 1h
| summarize {
    total_logs = count(),
    unique_hosts = countDistinct(dt.entity.host),
    unique_namespaces = countDistinct(k8s.namespace.name),
    unique_pods = countDistinct(k8s.pod.name)
  }
```

```dql
// Aggregations with grouping
// status == "ERROR" covers every error-class level (ERROR, SEVERE, CRITICAL, FATAL, …);
// loglevel == "ERROR" alone misses SEVERE and the rest
fetch logs, from: now() - 1h
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    total = count(),
    errors = countIf(status == "ERROR"),
    warnings = countIf(status == "WARN"),
    info = countIf(status == "INFO" AND NOT in(loglevel, {"DEBUG", "TRACE"}))
  }, by: {k8s.namespace.name}
| sort total desc
| limit 15
```

```dql
// Error rate calculation
fetch logs, from: now() - 1h
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    total = count(),
    errors = countIf(status == "ERROR")
  }, by: {k8s.namespace.name}
| filter total > 100  // Minimum sample size
| fieldsAdd error_rate_pct = round((errors * 100.0) / total, decimals: 2)
| sort error_rate_pct desc
| limit 15
```

<a id="time-series-analysis"></a>
## 2. Time Series Analysis
The `makeTimeseries` command creates time-bucketed data for trend visualization.

```dql
// Log volume over time (5-minute buckets)
fetch logs, from: now() - 6h
| makeTimeseries {log_count = count(default: 0)}, interval: 5m
```

```dql
// Error trend over time
fetch logs, from: now() - 6h
| makeTimeseries {
    total = count(default: 0),
    errors = countIf(status == "ERROR", default: 0),
    warnings = countIf(status == "WARN", default: 0)
  }, interval: 5m
```

```dql
// Time series by dimension (namespace)
fetch logs, from: now() - 6h
| filter isNotNull(k8s.namespace.name)
| makeTimeseries {
    log_count = count(default: 0)
  }, by: {k8s.namespace.name}, interval: 10m
```

```dql
// Error rate time series by host
fetch logs, from: now() - 6h
| filter isNotNull(dt.entity.host)
| makeTimeseries {
    total = count(default: 0),
    errors = countIf(status == "ERROR", default: 0)
  }, by: {dt.entity.host}, interval: 15m
```

<a id="statistical-analysis"></a>
## 3. Statistical Analysis

```dql
// Log volume statistics by source
fetch logs, from: now() - 24h
| summarize {
    total = count(),
    first_seen = min(timestamp),
    last_seen = max(timestamp)
  }, by: {dt.openpipeline.source}
// duration ÷ duration yields a number; a long ÷ duration would return null
| fieldsAdd span = last_seen - first_seen
| fieldsAdd duration_hours = round(span / 1h, decimals: 1)
| fieldsAdd logs_per_hour = round(total / (span / 1h), decimals: 0)
| sort total desc
```

```dql
// Content-length statistics, including the 95th percentile
fetch logs, from: now() - 1h
| fieldsAdd content_length = stringLength(content)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    avg_length = avg(content_length),
    p95_length = percentile(content_length, 95),
    min_length = min(content_length),
    max_length = max(content_length),
    total_logs = count()
  }, by: {k8s.namespace.name}
| sort avg_length desc
| limit 15
```

```dql
// Hourly distribution analysis
// Whole hours only: a rolling now() - 24h window gives a partial first hour and a partial current hour
fetch logs, from: bin(now(), 1h) - 24h, to: bin(now(), 1h)
| fieldsAdd hour_bucket = bin(timestamp, 1h)
| summarize {log_count = count()}, by: {hour_bucket}
| sort hour_bucket asc
```

```dql
// Daily distribution analysis
// Whole UTC days only: a rolling now() - 7d window gives a partial first day and a partial today
fetch logs, from: bin(now(), 24h) - 7d, to: bin(now(), 24h)
| fieldsAdd day_bucket = bin(timestamp, 24h)
| summarize {
    log_count = count(),
    error_count = countIf(status == "ERROR")
  }, by: {day_bucket}
| sort day_bucket asc
```

<a id="dashboard-ready-queries"></a>
## 4. Dashboard-Ready Queries

> 📊 **Reference queries moved to OPLOGS-99.** See **OPLOGS-99 § 9.1 Dashboard-Ready Queries** for single-value, time-series, breakdown, table and heat-map queries optimized for dashboard tiles. The DQL building blocks these queries use (filtering, string matching, field selection and parsing) are taught in OPLOGS-05 (querying-parsing).

> 💰 **Cost-aware design — prefer a metric for queries that run on a schedule.** Dashboard tiles and alerts re-run their query on every render and evaluation. A `fetch logs … | summarize` behind a recurring tile pays the Grail **log Query** cost every time under the usage-based model (with the Retain with Included Queries bucket option, data within the Included Queries retention period can be queried *"as often as you want, with no Query consumption."*), whereas the same answer sourced from a metric does not — the Metrics powered by Grail **Query** dimension is always included at no additional charge, so metric reads never appear on the bill. For any recurring aggregate, check for an out-of-the-box metric first, and otherwise extract one from the log stream at ingest (OpenPipeline metric extraction — see OPLOGS-03 §3). Reserve `fetch logs` for one-shot investigation. **FAQ-09** covers the full decision and the DPS query economics.

> <sub>**Sources:** [Log Analytics (DT docs)](https://docs.dynatrace.com/latest/administer/license/log-analytics) — *"you can query it as often as you want, with no Query consumption."*, [dps-metrics (DT docs)](https://docs.dynatrace.com/docs/license/capabilities/telemetry/dps-metrics) — *"querying metrics never generates a separate charge"*</sub>

<a id="trend-analysis"></a>
## 5. Trend Analysis

```dql
// Compare current hour to previous hour
fetch logs, from: now() - 2h
| fieldsAdd period = if(timestamp > now() - 1h, "current", else: "previous")
| summarize {count = count()}, by: {period, loglevel}
| sort period asc, count desc
```

```dql
// New error patterns: first seen in the last 30 minutes of a 24-hour window
// (a 1-hour window would call any pattern "new" that simply had not occurred in that hour)
fetch logs, from: now() - 24h
| filter status == "ERROR"
// Collapse UUIDs, then IP addresses, then digits: a raw prefix makes every timestamped line unique, and replacing digits alone
// leaves the hex letters of a UUID or an IPv6 address, so every request ID or client address becomes its own "new" pattern
// (validation tenant, 24h of errors: 31,290 digit-only signatures, 353 with UUIDs collapsed, 297 with UUIDs and IPs collapsed, 12/21/2026)
| fieldsAdd error_sig = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 80)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    count = count(),
    first_seen = min(timestamp)
  }, by: {error_sig, k8s.namespace.name}
| filter first_seen > now() - 30m
| sort first_seen desc
| limit 15
```

```dql
// Volume anomaly: latest complete 15-minute bucket vs the 6-hour average, per namespace
// The window is aligned to bucket boundaries with bin(now(), 15m); otherwise the last
// bucket is still filling and every namespace looks like a drop.
// default:0 counts empty buckets as 0; without it arrayAvg skips them and latest can be null
fetch logs, from: bin(now(), 15m) - 6h, to: bin(now(), 15m)
| filter isNotNull(k8s.namespace.name)
| makeTimeseries {log_count = count(default:0)}, by: {k8s.namespace.name}, interval: 15m
| fieldsAdd baseline = arrayAvg(log_count), latest = arrayLast(log_count)
| filter baseline > 0
| fieldsAdd ratio = round(toDouble(latest) / baseline, decimals: 2)
| fields k8s.namespace.name, baseline, latest, ratio
| sort ratio desc
| limit 20
```

<a id="log-pattern-analysis"></a>
## 6. Log Pattern Analysis

> **SaaS 1.349 (Preview; rollout started Oct 27, 2026):** *"Pattern analytics in Logs is now available as a preview feature in all Dynatrace environments."* *"Pattern analytics lets you aggregate your query results into patterns of data that show similar logs clustered together"*, and you can *"Reuse the generated DPL for the log pattern for other queries or in OpenPipeline"*. Verify it has reached your tenant before relying on it; until then, the DQL pattern queries below remain the working path.
>
> <sub>**Sources:** [SaaS 1.349 release notes (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-349).</sub>

```dql
// Top log patterns (by content prefix)
fetch logs, from: now() - 1h
// UUIDs → "<id>", then IP addresses → "<ip>", then digits → "#", so timestamps, IDs and addresses do not make every line its own pattern
| fieldsAdd pattern = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 60)
| summarize {count = count()}, by: {pattern}
| sort count desc
| limit 25
```

```dql
// Unique log levels and statuses
fetch logs, from: now() - 1h
| summarize {
    loglevels = collectDistinct(loglevel),
    statuses = collectDistinct(status),
    sources = collectDistinct(dt.openpipeline.source)
  }
```

```dql
// Log diversity score (unique patterns per namespace)
fetch logs, from: now() - 1h
| fieldsAdd pattern = substring(replacePattern(replacePattern(replacePattern(content, "[0-9a-fA-F]{8} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{4} '-' [0-9a-fA-F]{12}", replacement: "<id>"), "IPADDR", replacement: "<ip>"), "[0-9]+", replacement: "#"), from: 0, to: 50)
| fieldsAdd k8s.namespace.name = coalesce(k8s.namespace.name, "(no namespace)")
| summarize {
    total_logs = count(),
    unique_patterns = countDistinct(pattern)
  }, by: {k8s.namespace.name}
| fieldsAdd diversity_ratio = round((unique_patterns * 100.0) / total_logs, decimals: 2)
| sort diversity_ratio desc
| limit 15
```

<a id="operational-dashboard-queries"></a>
## 7. Operational Dashboard Queries

> 🚦 **Reference queries moved to OPLOGS-99.** See **OPLOGS-99 § 9.2 Operational Dashboard Queries** for operational queries: an operations summary, a namespace health scorecard and an ingestion-pipeline summary.

---

<a id="summary"></a>
## 📝 Summary
In this notebook, you learned:

✅ **Aggregation functions** - count, countIf, countDistinct, sum, avg  
✅ **Time series** - makeTimeseries with intervals  
✅ **Statistical analysis** - hourly/daily patterns, percentiles  
✅ **Dashboard queries** - cost-aware design (metrics for recurring tiles); the reference queries are in **OPLOGS-99** § 9  
✅ **Trend analysis** - Period comparison, anomaly detection  
✅ **Pattern analysis** - Log clustering and diversity  

---

<a id="next-steps"></a>
## ➡️ Next Steps
Continue to **OPLOGS-08: Security & Data Protection** for data protection patterns.

---

<a id="references"></a>
## 📚 References
- [Aggregation functions (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/functions/aggregation-functions)
- [DQL aggregation commands (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/commands/aggregation-commands#makeTimeseries)
- [Dashboards and Notebooks (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
