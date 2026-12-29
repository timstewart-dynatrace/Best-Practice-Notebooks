# S2D-01: Splunk to Dynatrace Migration - Getting Started

> **Series:** S2D — Splunk to Dynatrace Migration | **Notebook:** 1 of 9 | **Created:** January 2026 | **Last Updated:** 12/28/2026

## Overview

This notebook series provides comprehensive guidance for migrating monitoring capabilities from Splunk to Dynatrace. Whether you're moving dashboards, alerts, reports, or log queries, these notebooks will help you understand the key differences between platforms and make informed translation decisions.

![Migration Overview](images/01-migration-overview.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
Configuration migration — the migration moves configuration: queries, alerts, dashboards and reports.
| Splunk | Dynatrace | Coverage |
|--------|-----------|----------|
| SPL queries | DQL queries | S2D-03 |
| Scheduled alerts (most) | Anomaly detectors (custom alerts) — a timeseries query up to 60 min, a records query beyond | S2D-04 |
| Scheduled alerts (report-style, few runs a day, or extra actions) | Workflows — scheduled trigger | S2D-05 |
| Dashboards | Dashboards | S2D-08 |
| Reports | Workflows, notebooks or dashboards | S2D-05, S2D-09 |
Data — not migrated:
| Splunk | Dynatrace | Coverage |
|--------|-----------|----------|
| Indexes — history stays in Splunk or an archive | Buckets (Grail) — new data from the point ingest starts | S2D-02 (verify new log data) |
Indexed history is not migrated — see Historical Splunk Data.
Series notebooks: S2D-02 Locating Logs · S2D-03 SPL to DQL · S2D-04 Anomaly Detectors · S2D-05 Workflow Alerts · S2D-06 ArrayMovingSum · S2D-07 Metric Creation · S2D-08 Dashboard Migration · S2D-09 Naming Standards
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [Key Platform Differences](#key-platform-differences)
2. [Migration Planning](#migration-planning)
3. [Series Roadmap](#series-roadmap)
4. [Quick Start: Verify Your First Log Source](#quick-start-verify-your-first-log-source)

---

### Sprint 1.337 (April 2026) Updates Affecting S2D

Three 1.337 release items touch the Splunk → Dynatrace migration:

1. **Primary fields on AWS Lambda logs (OneAgent 1.337)** — *"Primary fields set via DT_TAGS are now added to logs and spans in AWS Lambda deployments of OneAgent."* The item covers Lambda deployments only, not hosts in general. Where it applies, you do not need an OpenPipeline processor to add those fields to Lambda logs.
2. **OpenPipeline field recommendations (SaaS 1.337)** — *"Recommendations automatically cover all permission- and cost-relevant fields or dimensions, with support for all Smartscape identifiers and Grail primary tags."* This helps when you convert Splunk field extractions into OpenPipeline processors.
3. **Configuration API deprecations (SaaS 1.337)** — *"Certain Configuration API endpoints are now deprecated"*, and *"No immediate action is required on your part."* The release note adds *"We recommend migrating to the Environment API v2 endpoints for a more robust integration"*, so point new migration automation there. If that automation uses platform tokens, they carry the `dt0s16` prefix: *"dt0s16 Platform Token enabling programmatic access to Dynatrace platform services."*

These changes reinforce the Gen3-first migration baseline.

> <sub>**Sources:** [OneAgent 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-337), [SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337), [SaaS 1.337 on Classic docs (DT docs)](https://docs.dynatrace.com/classic/news/saas/sprint-337), [Tokens and authentication (DT docs)](https://docs.dynatrace.com/latest/reference/api-basics/api-authentication).</sub>

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **Permissions** | `storage:logs:read`, `storage:buckets:read`, `settings:objects:read` |
| **Splunk Access** | Ability to view existing queries, alerts, dashboards |
| **Knowledge** | Basic familiarity with both Splunk SPL and Dynatrace DQL |

## Learning Objectives

By the end of this series, you will be able to:

1. Validate that required log data is available in Dynatrace
2. Translate SPL queries to DQL
3. Migrate Splunk alerts to custom alerts (Anomaly Detectors), and report-style alerts to Workflows
4. Convert Splunk dashboards to Dynatrace format
5. Apply consistent naming standards to migrated assets
6. Request metric extraction for performance-critical queries

<a id="key-platform-differences"></a>
## Key Platform Differences
Understanding the fundamental differences between Splunk and Dynatrace is critical for a successful migration.

### Data Model

| Aspect | Splunk | Dynatrace |
|--------|--------|------------|
| **Storage** | Indexes | Buckets (Grail) |
| **Query Language** | SPL (Search Processing Language) | DQL (Dynatrace Query Language) |
| **Data Types** | Events (logs) | Logs, Metrics, Traces, Events, Entities |
| **Schema** | Schema-on-read | Schema-on-read with semantic model |
| **Retention** | Index-based | Bucket-based; retention is set per bucket |

> <sub>**Sources:** [organize-data (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — Retention row: *"creates a new user-defined bucket with a specified name, table type (for example, logs, events, bizevents, spans, or metrics), and retention period"*.</sub>

### Alerting Model

| Aspect | Splunk | Dynatrace |
|--------|--------|------------|
| **Execution** | Scheduled queries | Continuous monitoring |
| **Frequency** | User-defined schedule | Every minute by default (configurable Delay, max 60 min) |
| **Evaluation** | Single point-in-time | Sliding window |
| **Threshold** | Total over period | Per-minute samples |
| **Intelligence** | Rule-based | Dynatrace Intelligence powered |

> **Alerts that fire on any match.** For a Splunk alert that fires on any match of a log pattern, with no threshold to tune, Dynatrace's log-alerting guidance says: *"For simple alerting scenarios where setting thresholds is not necessary, use Davis events extracted from logs."* **S2D-04** *Migration Decision Tree* covers when to choose it over a custom alert.

> <sub>**Sources:** [Log alerts (DT docs)](https://docs.dynatrace.com/latest/observe/logs/alerting-on-logs).</sub>

<a id="migration-planning"></a>
## Migration Planning
A successful migration follows this general sequence:

### Phase 1: Discovery

1. **Inventory existing assets** - Document all dashboards, alerts, reports, and saved searches
2. **Identify data sources** - Map log sources to hosts, clusters, or namespaces
3. **Prioritize by criticality** - Focus on production monitoring first

### Phase 2: Data Validation

1. **Verify log ingestion** - Confirm logs are flowing into Dynatrace
2. **Check field mappings** - Ensure required fields are available
3. **Configure ingest rules** - Add any missing log sources

### Phase 3: Query Translation

1. **Convert SPL to DQL** - Translate query syntax
2. **Validate results** - Compare output with Splunk
3. **Optimize performance** - Apply DQL best practices

### Phase 4: Alert Migration

1. **Choose alert type** - A custom alert (Anomaly Detector) for most alerts, with a records query when the timeframe is over 60 minutes (S2D-04); a Workflow for report-style alerts, a few runs a day, or actions beyond raising an event (S2D-05)
2. **Translate thresholds** - Apply conversion formula
3. **Configure notifications** - Route problems through problem-triggered workflows

### Phase 5: Dashboard Migration

1. **Recreate visualizations** - Build equivalent charts
2. **Apply filters** - Configure time and segment filters
3. **Validate accuracy** - Compare with Splunk dashboards

### Historical Splunk Data

Data already stored in Splunk indexes is **not migrated** into Dynatrace log storage. The migration moves configuration — queries, alerts, dashboards — and Dynatrace holds log data only from the point ingest starts. Replaying a bulk export of Splunk history through log ingest does not work either: *"The event is dropped if it contains a timestamp older than the configured log age limit."*

That limit depends on when the environment was created: *"For environments created on or after the release of Dynatrace version 1.348, the default log age limit is 72 hours."* Older environments default to 24 hours, which Dynatrace Support can raise to 72 hours on request. Either way the window covers days, not the months or years a Splunk index holds. If you replay recent days to close a gap, check your environment's limit first (the *Log Management and Analytics default limits* page's *Check your environment's log age limit* section shows how); if you cannot, plan for 24 hours.

Plan for history instead:

1. **Keep historical data readable outside Dynatrace** - Keep Splunk searchable, or move the data to an archive, for as long as your audit, compliance or investigation requirements say it must be kept.
2. **Size the parallel run to the look-back you need** - In community practice, teams run both platforms until Dynatrace has accumulated the history its dashboards, alert baselines and the data-driven threshold strategy in S2D-04 depend on — verify the window against your own longest look-back before cutover.

The `splunksearchapireceiver` Collector component, which ships in the Dynatrace Bindplane OTel Collector distribution, exports Splunk search results with each event's original `_time` as the record timestamp, so it is bound by the same age limit and cannot backfill history either.

**If your archive is text files in Amazon S3, a Preview can query it in place.** SaaS 1.348 (staged tenant rollout from 10/12/2026) introduces *Query external cloud data with DQL (Preview)*. Grail reads files you reference through an External Data Store and parses them at read time with DPL, while the files stay in your bucket. Access is by request. The preview covers Amazon S3 only and text formats only (JSON, NDJSON, CSV, XML and plain text), so check your archive's format against that list before counting on it. The same preview also covers importing archived S3 logs into Grail once, with their original timestamps, so they become normal Grail records. SaaS 1.352 announces the import as a preview for NDJSON archives, imported into a dedicated bucket: *"Import NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps."* Check your Splunk export format against that before planning a backfill. Until you have preview access, the plan above stands: keep history readable where it is.

> <sub>**Sources:**</sub>
> - <sub>[Log Management and Analytics default limits (DT docs)](https://docs.dynatrace.com/docs/shortlink/lma-limits)</sub>
> - <sub>[SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"Rollout start: October 12, 2026"*; *"You can now read and analyze data stored in the cloud directly with DQL, providing access to historical data and archives in common formats such as JSON, NDJSON, CSV, XML, or plain text."*</sub>
> - <sub>[SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Import NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps."*; *"Log archive import is available as a preview."*</sub>
> - <sub>[Query and import archived data with DQL preview (DT docs)](https://docs.dynatrace.com/latest/news/preview-releases/query-archived-data-with-dql) — *"The computation runs in Grail while the data stays in S3, with no re-ingest and no rehydration."*; *"The preview covers Amazon S3 only, with text-based data formats."*; *"Import archived logs from S3 into Grail once, with their original timestamps, so they become normal Grail records."*; *"To join, request access to the archived data preview"*</sub>
> - <sub>[splunksearchapireceiver at v1.2.0 (Dynatrace GitHub)](https://github.com/dynatrace/dynatrace-bindplane-otel-contrib/tree/v1.2.0/receiver/splunksearchapireceiver). **Code read (10/29/2026):** `model.go` maps the search result's `_time` to `Time`; `receiver.go` parses it and passes it to `log.SetTimestamp`; `metadata.yaml` lists `distributions: [Dynatrace-Bindplane]`.</sub>

<a id="series-roadmap"></a>
## Series Roadmap
| Notebook | Topic | Description |
|----------|-------|-------------|
| **S2D-01** | Getting Started | This notebook - overview and planning |
| **S2D-02** | Locating Logs | Validating log data availability |
| **S2D-03** | SPL to DQL | Query translation fundamentals |
| **S2D-04** | Anomaly Detectors | Translating alerts to continuous monitoring |
| **S2D-05** | Workflow Alerts | When and how to use workflow-based alerting |
| **S2D-06** | ArrayMovingSum | Rolling sums up to the 60-minute detector limit, and longer windows on dashboards |
| **S2D-07** | Metric Creation | Creating log metrics via OpenPipeline |
| **S2D-08** | Dashboard Migration | Converting Splunk dashboards |
| **S2D-09** | Naming Standards | Organization and naming conventions |

<a id="quick-start-verify-your-first-log-source"></a>
## Quick Start: Verify Your First Log Source
Before diving deeper, let's verify that logs are available in Dynatrace. This query shows log sources and their record counts.

```dql
// View available log sources and counts
fetch logs, from:-1h
| summarize count = count(), by:{log.source}
| sort count desc
| limit 20
```

Check logs by host name to match Splunk source mapping.

```dql
// View log counts by host
fetch logs, from:-1h
| summarize count = count(), by:{host.name}
| sort count desc
| limit 20
```

For Kubernetes workloads, check by cluster and namespace.

```dql
// View log counts by Kubernetes attributes
fetch logs, from:-1h
| filter isNotNull(k8s.cluster.name)
| summarize count = count(), by:{k8s.cluster.name, k8s.namespace.name}
| sort count desc
| limit 20
```

## Next Steps

Continue to **S2D-02: Locating Logs in Dynatrace** to learn the complete process for validating log data availability before beginning your migration.

## References

- [Dynatrace DQL Reference](https://docs.dynatrace.com/docs/shortlink/dql-reference)
- [anomaly-detection (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-overview)
- [Dynatrace Workflows](https://docs.dynatrace.com/docs/shortlink/workflows)
- [Logs (DT docs)](https://docs.dynatrace.com/latest/observe/logs)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
