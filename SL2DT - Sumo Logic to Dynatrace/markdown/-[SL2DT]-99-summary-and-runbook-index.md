# SL2DT-99: Summary & Runbook Index

> **Series:** SL2DT — Sumo Logic to Dynatrace | **Notebook:** 11 of 11 | **Created:** April 2026 | **Last Updated:** 12/16/2026

## Overview

**Goal of this notebook:** single-page index for the entire SL2DT series. Use as a reference card during migration work, a hand-off document for incoming teams, and a quick-start for future Sumo-to-Dynatrace engagements.

This notebook is intentionally terse. Each section points to the authoritative detail in SL2DT-01 through SL2DT-10.

---

## Table of Contents

1. [Migration Framework Summary](#framework)
2. [Series Index — Which Notebook Does What](#index)
3. [Critical Decisions Checklist](#decisions)
4. [Artifacts Produced Across All Steps](#artifacts)
5. [Failure-Mode Reference](#failures)
6. [Quick Reference — Common DQL Patterns](#quick-dql)
7. [Engagement Timeline Template](#timeline)
8. [Companion Assets](#companions)
9. [References](#references)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Audience** | Anyone onboarding to a Sumo-to-Dynatrace engagement |
| **Prior reading** | None required — this notebook is the entry point |
| **Grail read permissions** | To run the DQL cells: `storage:logs:read`, `storage:metrics:read`, `storage:events:read` (`dt.davis.problems`), `storage:entities:read` (`dt.entity.host` lookup) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements)) |

<a id="framework"></a>
## 1. Migration Framework Summary

Sumo-to-Dynatrace in 9 steps + a parallel metrics track + summary:

```text
01 Overview         → strategy, mental model, anti-patterns
02 Inventory        → audit-log-driven cut scope
03 Ingest           → OneAgent + OTel + OpenPipeline + buckets
04 Translate        → SumoQL → DQL, confidence-scored
05 Monitors         → custom alert / Workflow / Metric Event decisions
06 Dashboards       → Notebooks (analytical) + Dashboards (operational)
07 Governance       → Platform IAM, bucket-scoped policies
08 Automation       → Terraform + Monaco + CI/CD
09 Cutover          → 3-tier validation, decommission
10 Metrics          → Telegraf / metric sources (parallel track with 02–06)
99 Summary          → this notebook
```

Typical duration: **3–6 months** for a mid-size deployment (100–500 active users, 2k–8k dashboards/monitors). Large enterprises (10k+ assets, multi-tenant) may need 9–12 months.

Target outcomes:

- Sumo contract terminated by deadline
- ≥ 95% monitor fidelity and ≥ 90% dashboard fidelity (SL2DT-01 § 7)
- ≥ 40% new monitors using anomaly detection (not static thresholds)
- Alert noise ≤ Sumo baseline

<a id="index"></a>
## 2. Series Index — Which Notebook Does What

| # | Notebook | When to read | Primary artifacts |
|---|----------|-------------|---------------------|
| 01 | Overview & Migration Strategy | First, always | Strategy doc, risk register |
| 02 | Assessment & Inventory | Before any hands-on work | `inventory/*.json`, `cut-scope.md`, `taxonomy-map.md` |
| 03 | Log Ingest Architecture | Wave 1 | Bucket configs, OpenPipeline pipelines, FER conversions |
| 04 | SumoQL → DQL Translation | Wave 1 / 2 | `translations/all-queries.csv` |
| 05 | Monitor/Alert Conversion | Wave 2 | Custom alerts (anomaly detectors), Workflows, Metric Events |
| 06 | Dashboard Conversion | Wave 3 / 4 | Notebook + Dashboard JSON |
| 07 | User Governance & Access | Wave 1 (do early!) | IAM groups/policies/bindings |
| 08 | Automation & GitOps | Wave 1 ongoing | Terraform + Monaco configs, CI pipelines |
| 09 | Cutover, Validation & Decommission | Wave 5 | Cutover runbook, validation report, retro |
| 10 | Telegraf Metric Migration | Parallel track — run alongside 02-06 | `inventory/metrics.json`, `metric-key-map.md`, `parity-report.md` |
| 99 | Summary (this notebook) | Any time — reference card | — |

<a id="decisions"></a>
## 3. Critical Decisions Checklist

Six decisions shape the entire migration. Make them early, document them in `DECISIONS.md`:

| Decision | Default | When to deviate |
|----------|---------|------------------|
| **`_sourceCategory` strategy** | Mixed: bucket for coarse isolation + attribute for query grouping | Bucket-only if retention tiers dominate; attribute-only if uniform retention |
| **Ingest path per source** | OneAgent for hosts and Kubernetes; Dynatrace cloud integrations for CloudWatch, EventHub and Pub/Sub; OpenPipeline HTTP endpoint for HTTP sources; ActiveGate syslog or an OTel Collector for syslog and other non-OneAgent sources | An OTel Collector (HTTP or OTLP receiver) where a team already runs one; map each collector in **SL2DT-02** §6 |
| **Monitor conversion** | anomaly detection for metric-backed alerts | Static threshold only when truly static |
| **Dashboard target** | Notebooks for analytical, Dashboards for operational | Hybrid for SRE pages |
| **Automation tool split** | Terraform for IAM/buckets/pipelines, Monaco for dashboards/monitors | Single-tool if team mandates |
| **Parallel-run duration** | 2–4 weeks | Longer only with documented cause (rarely a good sign) |

<a id="artifacts"></a>
## 4. Artifacts Produced Across All Steps

Cumulative list. All committed to the migration repo.

| Artifact | Step | Purpose |
|----------|------|---------|
| `inventory/*.json` | SL2DT-02 | Asset inventory |
| `inventory/audit-usage.csv` | SL2DT-02 | Usage data for cut scope |
| `taxonomy-map.md` | SL2DT-02 | `_sourceCategory` → bucket/attribute |
| `cut-scope.md` | SL2DT-02 | Per-asset decision + owner signoff |
| `terraform/buckets.tf` | SL2DT-03 | Bucket configs |
| `openpipeline/*.json` | SL2DT-03 | Pipeline + processor configs |
| `translations/all-queries.csv` | SL2DT-04 | Per-query DQL + confidence |
| `monitors/decision-matrix.csv` | SL2DT-05 | Dynatrace Intelligence/Workflow/Metric-event decision |
| `dashboards/*` | SL2DT-06 | Notebook/Dashboard JSON |
| `iam/groups.tf`, `policies.tf` | SL2DT-07 | IAM as code |
| `.github/workflows/*.yml` | SL2DT-08 | CI pipelines |
| `cutover/runbook.md` | SL2DT-09 | Cutover step-by-step |
| `cutover/validation-report.md` | SL2DT-09 | 3-tier validation results |
| `cutover/post-cutover-retro.md` | SL2DT-09 | Retro after 30-day stable window |

<a id="failures"></a>
## 5. Failure-Mode Reference

When things go wrong, consult this table first:

| Symptom | Root cause category | Fix (notebook) |
|---------|---------------------|----------------|
| App teams recreating static thresholds in DT | Dynatrace Intelligence not explained | SL2DT-05 §3 |
| Bucket writes to wrong bucket | OpenPipeline matcher wrong | SL2DT-03 §4 |
| Queries time out | No `from:` or too wide range | SL2DT-04 §3 Rule 1 |
| Sort/filter on timeseries fails | Array not reduced | SL2DT-04 §3 Rule 3 |
| Parse returns null | DPL syntax wrong | SL2DT-03 §8, sumoql-to-dql skill |
| Users can't see their data | Bucket policy wrong | SL2DT-07 §3 |
| ServiceNow incidents not created | Webhook payload not rebuilt | SL2DT-05 §6 |
| Alert volume exploded | baselines still learning | SL2DT-05 §8 |
| Dashboard blank after migration | Time range or bucket mismatch | SL2DT-06 §3 |
| SSO assigns no permissions | Claim → group mapping wrong | SL2DT-07 §4 |

<a id="quick-dql"></a>
## 6. Quick Reference — Common DQL Patterns

### Count logs per scope

```dql
// 6. Quick Reference — Common DQL Patterns
fetch logs, from:-1h
| summarize c = count(), by:{sumo.source_category}
| sort c desc

```

### Top errors by host

```dql
// Top errors by host
// status == "ERROR" covers ERROR, SEVERE, CRITICAL, ALERT, FATAL and EMERGENCY; loglevel == "ERROR" misses SEVERE.
fetch logs, from:-1h
| filter sumo.source_category == "prod/api"
| filter status == "ERROR"
| filter isNotNull(host.name)   // logs with no host.name (e.g. OTLP or API ingest) would otherwise be counted together in one null row
| summarize c = count(), by:{host.name}
| sort c desc
| limit 10

```

### Error rate timeseries

```dql
// Error rate timeseries
fetch logs, from:-1h
| filter sumo.source_category == "prod/api"
| fieldsAdd is_error = if(status == "ERROR", 1, else:0)
| makeTimeseries {total = count(), errors = sum(is_error)}, interval:1m
| fieldsAdd error_pct = 100.0 * errors[] / total[]

```

### Latency percentiles

```dql
// Latency percentiles
fetch logs, from:-1h
| filter sumo.source_category == "prod/api"
| parse content, "LD? 'latency=' INT:latency"
// adjust 'path=' to your log layout (Sumo's `by path` used a field extracted outside the query, e.g. by a Field Extraction Rule)
| parse content, "LD? 'path=' NSPACE:http.path"
| summarize {
    p50 = percentile(latency, 50),
    p95 = percentile(latency, 95),
    p99 = percentile(latency, 99)
  }, by:{http.path}

```

### Recent detected problems

```dql
// Recent detected problems (dt.davis.problems: one record per problem)
fetch dt.davis.problems, from:-24h
| fields event.start, display_id, event.name, event.category, event.status
| sort event.start desc
| limit 20

```

### Timeseries with array reduction

```dql
// Pattern when you need to filter/sort after makeTimeseries
timeseries avg_cpu = avg(dt.host.cpu.usage), from:-1h, by:{dt.entity.host}
| fieldsAdd max_cpu = arrayMax(avg_cpu)
| filter max_cpu > 80
| sort max_cpu desc

```

### Lookup for enrichment

```dql
// Lookup for enrichment
//
// Corrected 08/12/2026: `dt.tags.<name>` is not a field. Entity tags are a single `tags` field
// holding an ARRAY of "key:value" strings, so a tag is matched with an iterative expression —
// iAny(startsWith(tags[], "team:")) — not addressed as a nested field. The old cell failed with
// FIELD_DOES_NOT_EXIST. Pass the whole `tags` array through the lookup and read it downstream.
// Join on the host entity ID. `host.name` is not the host entity's name, so a
// host.name → entity.name join matches no host and leaves `tags` empty.
fetch logs, from:-1h
| filter sumo.source_category == "prod/api"
| summarize c = count(), by:{dt.entity.host}
| lookup [fetch dt.entity.host, from:-7d
         | fields id, entity.name, tags],
    sourceField:dt.entity.host, lookupField:id,
    fields:{entity.name, tags}
```

<a id="timeline"></a>
## 7. Engagement Timeline Template

Scaled to a 6-month mid-size migration. Adjust for your scope.

![Engagement Timeline — 6 Months](images/99-engagement-timeline_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Month | Focus | Weeks 1-2 | Weeks 3-4 |
|-------|-------|-----------|-----------|
| 1 | Discovery | Onboarding, inventory pull, audit log + workshops | Taxonomy map, buckets, IAM, tooling |
| 2 | Wave 1 Ingest | OneAgent rollout, OTel deploy | OpenPipeline + FERs, parity validation |
| 3 | Wave 2 Core Monitors | Translation pass | Top-10 rebuild, noise tuning, monitor validation |
| 4 | Wave 3 Dashboards | 5 demo dashboards (core team) | Wave 3 high-usage rebuilds |
| 5 | Wave 4 App Teams | Train-the-trainer delivery | App-team PRs + core reviews |
| 6 | Wave 5 Cutover | Final validation, team signoffs, go/no-go decision | Cutover, 7-day stability window, retro (Sumo decommission at T+30, after month 6 — SL2DT-09) |
For environments where SVG doesn't render
-->

### Parallel tracks that can overlap

- IAM (SL2DT-07) runs in parallel with ingest (SL2DT-03)
- Translation (SL2DT-04) can start once taxonomy is mapped, before ingest is complete
- Automation (SL2DT-08) runs continuously from Month 2 onward

<a id="companions"></a>
## 8. Companion Assets

### Skill

- `sumoql-to-dql` skill — translation tables, confidence scoring (internal authoring aid, not a published asset)
  - `references/mapping-tables.md` — complete operator/function/field maps
  - `references/examples.md` — 15 worked translations
  - `references/out-of-scope.md` — features not covered in v1

### Parallel series

- **NR2DT** — New Relic → Dynatrace procedural
- **NRLC** — New Relic component deep dives
- **S2D** — Splunk → Dynatrace
- **M2S** — Managed → SaaS
- **S2S** — SaaS → SaaS

### Official documentation

- [Sumo Logic Docs](https://www.sumologic.com:443/help/docs/)
- [Dynatrace Docs](https://docs.dynatrace.com/docs/)

---

<a id="references"></a>
## 9. References

### Dynatrace — by topic

**Platform / DQL / Grail**
- [DQL Reference (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language)
- [DPL Pattern Reference (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language)
- [Grail (DT docs)](https://docs.dynatrace.com/docs/platform/grail)
- [OpenPipeline (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline)

**Ingest**
- [Ingest from (DT docs)](https://docs.dynatrace.com/docs/ingest-from)
- [Dynatrace OneAgent (DT docs)](https://docs.dynatrace.com/docs/ingest-from/dynatrace-oneagent)
- [OpenTelemetry ingest (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry)
- [Logs (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs)
- [Dynatrace API (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api)

**Intelligence and workflows**
- [Anomaly detection (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection)
- [Problems app (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/problems-app)
- [Workflows (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/workflows)
- [Notifications and alerting (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/alerting-and-notifications-classic)
- [Maintenance windows (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/alerting-and-notifications-classic/maintenance-windows)

**Visualization**
- [Dashboards and notebooks (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks)
- [Notebooks (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/notebooks)

**Access and tokens**
- [Identity and access management (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management)
- [Manage user permissions and policies (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies)
- [Access tokens (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management-classic/access-tokens-and-oauth-clients/access-tokens)
- [Platform tokens (DT docs)](https://docs.dynatrace.com/docs/shortlink/platform-tokens)
- [API authentication (DT docs)](https://docs.dynatrace.com/docs/shortlink/api-authentication)

**Automation**
- [Configuration as code (DT docs)](https://docs.dynatrace.com/docs/deliver/configuration-as-code)
- [Terraform configuration (DT docs)](https://docs.dynatrace.com/docs/deliver/configuration-as-code/terraform)
- [Monaco configuration (DT docs)](https://docs.dynatrace.com/docs/deliver/configuration-as-code/monaco)
- [Dynatrace Terraform provider (Terraform Registry)](https://registry.terraform.io/providers/dynatrace-oss/dynatrace/latest/docs)
- [Monaco (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-configuration-as-code)

### Sumo Logic — by topic
- [Sumo Logic search operators (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/search/search-query-language/search-operators/)
- [Sumo Logic parse operators (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/search/search-query-language/parse-operators/)
- [Sumo Logic monitors (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/alerts/monitors/)
- [Sumo Logic dashboards (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/dashboards/)
- [Sumo Logic users and roles (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/manage/users-roles/)
- [Sumo Logic API (Sumo Logic docs)](https://www.sumologic.com:443/help/docs/api/)
- [Sumo Logic Terraform provider (Terraform Registry)](https://registry.terraform.io/providers/SumoLogic/sumologic/latest/docs)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace or Sumo Logic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [Sumo Logic documentation](https://www.sumologic.com:443/help/docs/).*</sub>
