# NR2DT-05: Step 5 — Migrate Dashboards & Alerts

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 5 of 10 | **Created:** April 2026 | **Last Updated:** 01/02/2027

## Overview

**Goal of this step:** rebuild dashboards (Wave 1, low risk) and alerts (Wave 3, HIGH risk). Dashboards land first as read-only signal; alerts go through a 1–2 week dual-alert window before NR alerts are silenced.

Procedural — see **NRLC-03** (Dashboard Migration) and **NRLC-04** (Alert & Workflow Migration) for component depth.

---

## Table of Contents

1. [Wave 0 — Apply Foundations](#wave0)
2. [Wave 1 — Dashboards](#wave1)
3. [Wave 3 — Alerts (Dual-Alert)](#wave3)
4. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Completed** | NR2DT-04 — Translate |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-03, NRLC-04 |
| **Permissions** | To run the validation queries: `storage:logs:read` (§ 1), `storage:events:read` (§ 3, `dt.davis.problems`) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="wave0"></a>
## 1. Wave 0 — Apply Foundations

Phase-1 Terraform from Step 3 lands first.

```bash
cd terraform
terraform apply -target=module.buckets -target=module.host_groups \
    -target=module.iam_groups -target=module.openpipeline_enrichments
```

**Wait ~45 minutes** for OpenPipeline enrichment propagation on EKS clusters before Wave 2 Terraform applies any routing rules.

**Validate W0:**

```dql
fetch logs, from:-15m
| summarize records = count(), by:{dt.system.bucket}
```

Every active bucket should show ingest. If anything lands in `default_logs` for a routed source, Wave 0 isn't done.

<a id="wave1"></a>
## 2. Wave 1 — Dashboards

Dashboards are low-risk because they're read-only — users can compare visualizations side-by-side during the parallel run.

Rebuild each dashboard from its inventory JSON and the DQL from Step 4. Choose one route per dashboard:

- **In the Dashboards app:** build it by hand, or adapt a similar dashboard. **Download** saves the definition as JSON, which you can keep in the migration repo and **Upload** elsewhere.
- **As code:** the Terraform resource `dynatrace_document` or the Monaco `document` type. Prefer this for dashboards that several environments share.

With Terraform, save the plan, review it, and apply exactly what you reviewed:

```bash
terraform plan -out=wave1.tfplan     # shows the changes, applies nothing
terraform apply wave1.tfplan
```

> **`monaco deploy --dry-run` is a syntax check, not a preview.** It *"doesn't connect to Dynatrace and can't validate the content of the JSON sent to Dynatrace"*, so deploy to a non-production environment first.

**Keep a deployment log.** For every object you create, by hand or as code, record its type, name, ID, wave and creation route in `created-objects.csv`. NR2DT-09 rolls back from this log.

> <sub>**Sources:** [Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new), [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands), [Monaco CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas), [Monaco API support and access permission handling (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-api-support-and-access-handling), read 12/23/2026.</sub>

**W1 — Dashboard parity:**

Sample 10–20% of dashboards. Open each NR dashboard and the corresponding DT document side-by-side. Acceptable diff:

- Visual layout: minor variations OK
- Data values: ±5% on count widgets
- Time-series shape: matches

Document any dashboard with > 5% delta in `wave1-issues.md` for follow-up.

<a id="wave3"></a>
## 3. Wave 3 — Alerts (Dual-Alert)

**HIGH RISK.** Follow this exactly.

### Step 1: Deploy to silent test channels

Create the service user first (NR2DT-00 §2.3) and use it as the actor of every custom alert.

For each NR alert condition, create a custom alert from its Step 4 DQL, and carry over the threshold, the window and the direction (above or below) from the inventory. Work in **Settings** (the Anomaly Detection app is deprecated), or create settings objects of schema `builtin:davis.anomaly-detectors` through the Settings API, Monaco or Terraform. Then create one Workflow per NR notification route. Add each object to `created-objects.csv`.

A log condition that fires on any match, with no threshold to carry over, can instead become a Davis event extracted from logs. The docs say *"For simple alerting scenarios where setting thresholds is not necessary, use Davis events extracted from logs."* and call it *"ideal in cases of very sparse occurrences of log pattern (once a week, once per month) when metrics wouldn't be useful."* ([Log alerts (DT docs)](https://docs.dynatrace.com/latest/observe/logs/alerting-on-logs)). Keep it for sparse, specific patterns.

APM conditions have no query to translate: decide per condition whether Dynatrace Intelligence baselining already covers it (NR2DT-02 §3).

Routing in this step goes to a **silent test Slack channel** (or equivalent). Point the Workflow tasks at the test channel before enabling them.

### Step 2: Run dual-alert for 1–2 weeks

Both NR and DT raise alerts. Compare volume daily:

```dql
// One record per problem: count distinct problems, not problem updates
fetch dt.davis.problems, from:-1d
| summarize problems = countDistinctExact(display_id), by:{event.name, event.category}
| sort problems desc
```

Count problems from `dt.davis.problems`, not from `fetch events | filter event.kind == "DAVIS_PROBLEM"`. The `events` form returns one record per problem *update*: over the same 24 h on the validation tenant (10/05/2026) it returned 15,738 records for 465 distinct problems — about 34× the real number, which would make the ±10% comparison meaningless.

DT problem count should match NR alert count within ±10% per condition. Investigate any condition with > 25% delta.

### Step 3: Promote per policy

**One policy at a time.** When a policy's dual-alert volume aligns:

1. Update its Workflow tasks to point at the production channel (re-enter secrets in DT credentials vault)
2. Disable all of that policy's conditions in NR — a New Relic policy has no on/off state of its own: *"You can't disable a policy directly. However, you can disable all of the policy's conditions."*
3. Move to the next policy

Don't batch — sequential cutover lets you reverse one policy without affecting others.

> <sub>**Sources:** [Create, edit, or find an alert policy (New Relic docs)](https://docs.newrelic.com/docs/alerts/organize-alerts/create-edit-or-find-alert-policy/), read 10/05/2026; [Anomaly Detection app (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-app) — *"Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."*, read 01/02/2027; [Automate alerts with API (DT docs)](https://docs.dynatrace.com/latest/intelligence/set-up-anomaly-detectors-via-api), read 12/23/2026.</sub>


![Dual-Alert Window Pattern](images/05-dual-alert-window_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Phase | Action |
|-------|--------|
| 1 | Deploy to silent test channel (Day 0) |
| 2 | Dual-alert for 1–2 weeks; compare volume daily |
| 3 | Promote per policy (one at a time); disable the NR policy's conditions |

Volume query: `fetch dt.davis.problems, from:-1d` — `countDistinctExact(display_id)` by `event.name`, `event.category`.

Pass criteria: DT vs NR alert count within ±10% per condition.
For environments where SVG doesn't render
-->

<a id="gate"></a>
## 4. Step Exit Criteria

**S5 — Dashboards + Alerts Migrated**

- [ ] All Wave 0 Foundations applied; W0 validated
- [ ] All dashboards migrated; W1 visual-diff sample passed
- [ ] All alert policies migrated; dual-alert window completed (≥ 1 week)
- [ ] W3 dual-alert volume aligned within ±10%
- [ ] All notification secrets re-entered in DT credentials vault
- [ ] NR conditions disabled for migrated policies only (NR ingest still on)

**Next step:** **NR2DT-06 — Migrate Synthetics, SLOs, Workloads**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
