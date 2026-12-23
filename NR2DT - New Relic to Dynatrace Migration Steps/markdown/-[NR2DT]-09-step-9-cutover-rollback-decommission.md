# NR2DT-09: Step 9 — Cutover, Rollback & Decommission

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 9 of 10 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

**Goal of this step:** complete the cutover from NR to DT. Halt NR ingest, archive NR artifacts, and confirm DT is the sole source of truth. Rollback plan stays valid for 30+ days.

Procedural — see **NRLC-08** (validation, diff and rollback) and **NRLC-09** (end-to-end runbook and configuration-as-code reference) for depth.

---

## Table of Contents

1. [Cutover Sequence](#cutover)
2. [Rollback Plan](#rollback)
3. [Decommission NR](#decommission)
4. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Completed** | NR2DT-08 — Validate |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-08 (rollback), NRLC-09 (runbook and configuration as code) |

<a id="cutover"></a>
## 1. Cutover Sequence

Cutover is per-component, sequenced.

| Order | Component | Cutover Action |
|-------|-----------|----------------|
| 1 | Dashboards | Disable NR dashboard sharing; communicate DT URLs to consumers |
| 2 | Synthetics | Disable NR synthetic monitors (one type at a time) |
| 3 | Alerts | Disable the conditions of the remaining NR alert policies (last: critical incident routes) |
| 4 | SLOs | Disable NR SLO reports; switch SLA dashboard data source to DT |
| 5 | Logs | Stop dual-shipping; NR log ingest disabled per source |

New Relic has no on/off switch for a policy itself: *"You can't disable a policy directly. However, you can disable all of the policy's conditions."*

**Halt criteria:** if any cutover step surfaces a regression, **stop and roll back that component**. Don't proceed to the next.

> <sub>**Sources:** [Create, edit, or find an alert policy (New Relic docs)](https://docs.newrelic.com/docs/alerts/organize-alerts/create-edit-or-find-alert-policy/), read 10/05/2026.</sub>


![Cutover, Rollback & Decommission Sequence](images/09-cutover-rollback-sequence_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Cutover Action |
|------|----------------|
| 1 | Dashboards — disable NR sharing |
| 2 | Synthetics — disable NR monitors |
| 3 | Alerts — disable NR policy conditions (critical routes LAST) |
| 4 | SLOs — switch SLA dashboard data source |
| 5 | Logs — halt NR ingest per source |

Rollback: Terraform — remove the component from the code, then plan and apply. Monaco — generate a delete file, review it, then delete. By hand — delete by ID from the deployment log.

Deployment log and code retained ≥ 30 days post-cutover.
For environments where SVG doesn't render
-->

<a id="rollback"></a>
## 2. Rollback Plan

Rollback means deleting what the migration created, one component at a time. It relies on two records: the code (Terraform or Monaco) for objects deployed as code, and `created-objects.csv` (NR2DT-05) for everything else. Retain both for **at least 30 days** post-cutover.

### Objects managed with Terraform

Remove the component's resource blocks from the configuration, then plan and apply. The plan lists what will be deleted before anything happens:

```bash
terraform plan -out=rollback.tfplan   # read the list of objects to destroy
terraform apply rollback.tfplan
```

Do not use `terraform destroy` for a partial rollback: it removes everything the configuration created, including the Wave 0 buckets and IAM groups.

### Objects managed with Monaco

1. Run `monaco generate deletefile` with `--project <name>`. It writes `delete.yaml`, and it covers all projects in the manifest unless you name one, so keep each component in its own project.
2. Review `delete.yaml`: every entry in it will be deleted.
3. Delete, and name the environment. Without `--environment` or `--group`, Monaco deletes from every environment in the manifest:

```bash
monaco delete --manifest manifest.yaml --file delete.yaml --environment <name>
```

### Objects created by hand

Filter `created-objects.csv` by component, open each object by ID, and delete it. Mark the row as removed.

**What rollback DOES NOT undo:**

- Data already ingested into Grail (configuration-only rollback)
- NR-side changes (NR dashboards stay disabled even after rollback)
- Manual edits to migrated entities (the edits are lost with the object)
- Anything created outside the code and missing from the deployment log

> <sub>**Sources:** [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Destroys the previously created infrastructure."*, [Monaco CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas) — *"If not specified, all projects in the manifest are used."* and *"If neither --group nor --environment is present, all environments are used."*, read 12/23/2026.</sub>

If you need a full rebuild after rollback, treat it as a fresh migration starting from Step 4 (translation is still valid).

<a id="decommission"></a>
## 3. Decommission NR

Final-stage cleanup. Sequenced for safety.

| Order | Action | Reversible? |
|-------|--------|-------------|
| 1 | Disable NR alert routing (Workflows / channels) | Yes — re-enable in NR UI |
| 2 | Set NR dashboards to private / read-only | Yes |
| 3 | Halt NR ingest per source (uninstall / reconfigure agents) | Yes (reinstall) |
| 4 | Export NR account snapshot for archive | One-way |
| 5 | Cancel NR contract / reduce seat count | Per contract terms |

**Decommission gate W7** (NR2DT-02 §4)**:** all stakeholders sign off that DT is operational and NR is no longer needed.

<a id="gate"></a>
## 4. Step Exit Criteria

**S9 — Migration Complete**

- [ ] All components cut over to DT
- [ ] Deployment log and configuration code retained per retention policy (≥ 30 days)
- [ ] NR alert routing disabled
- [ ] NR dashboards archived / set to read-only
- [ ] NR ingest halted at all sources
- [ ] NR account snapshot exported and stored
- [ ] All stakeholders signed off on completion

**Next step:** **NR2DT-99 — Best Practice Summary** (post-mortem and ongoing best practices).

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
