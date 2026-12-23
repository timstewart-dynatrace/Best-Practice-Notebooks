# NR2DT-08: Step 8 — Validate

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 8 of 10 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

**Goal of this step:** run the three-tier validation across every migrated artifact. Syntax, tenant, and behavioral checks must all pass before cutover.

Procedural — see **NRLC-08** (Validation, Diff & Rollback) for the validation theory in depth.

---

## Table of Contents

1. [Three-Tier Validation Pass](#tiers)
2. [Diff Against Live Config](#diff)
3. [Assemble the Cutover Pack](#report)
4. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Completed** | NR2DT-07 — Migrate Logs, Tags & Drops |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-08 (Validation deep dive) |

<a id="tiers"></a>
## 1. Three-Tier Validation Pass

Run the tiers in order. Each one assumes that the tier before it passed.

### Tier 1 — Syntax

Every final DQL query parses against the target tenant. Run the DQL from `translated-queries.csv` in the tenant, in a notebook or with `dtctl verify query`. Include queries that were edited after Step 4: the version inside the deployed dashboard, alert or SLO is the one that counts.

### Tier 2 — Tenant

Confirm referenced metrics, entities, buckets, and OpenPipeline enrichment attributes exist in the target tenant. A successful deployment does not prove this: an object can save correctly and still query a field that nothing writes.

Check references by running the migrated queries in the tenant — a reference that does not exist usually returns zero rows rather than an error, so prove each data object with a known-good query first — and look fields and entity types up in the semantic dictionary (`fetch dt.semantic_dictionary.fields`, `fetch dt.semantic_dictionary.models`). NR2DT-00 §5 has the bucket, host and `dt.security_context` checks.

Common Tier 2 failures:

- Migrated alert references a metric the tenant doesn't ingest
- DQL filter on `environment` attribute that no enrichment rule produces
- Synthetic location `AWS_US_EAST_1` not enabled in this tenant

### Tier 3 — Output Parity (Behavioral)

Compare NR vs. DT outputs across the dual-run window. For each artifact, capture the NR value with NRQL and the DT value with DQL over the same window, and compare them against the tolerances below. Use a window that has ended, so that late data does not change either side.

Tolerance per artifact:

| Artifact | Tolerance |
|---------|-----------|
| Dashboards | ±5% |
| Alerts (dual-run volume) | ±10% |
| SLOs | ±0.5% |
| Synthetics | ±0.5% |
| Log volumes | Match NR after excluding the classes Dynatrace drop rules discard (NR2DT-07 §3); explain every gap |


![Validation Gate Decision Flow](images/08-validation-gate-flow_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Tier | Pass / Fail Action |
|------|--------------------|
| 1 Syntax | Fail → return to NR2DT-04 (re-translate) |
| 2 Tenant | Fail → return to NR2DT-03 (design) or 05+ (prerequisites) |
| 3 Behavioral | Fail → return to component migration step (tune translation) |
For environments where SVG doesn't render
-->

<a id="diff"></a>
## 2. Diff Against Live Config

Confirm that nobody has changed a migrated object since it was deployed:

```bash
# Terraform: lists the changes needed to return the tenant to the code
terraform plan
```

On an unchanged configuration, `terraform plan` should report no changes. Anything it lists is drift, or code that was never applied.

For objects managed with Monaco, run `monaco download` and compare the result with the project in version control. `monaco deploy --dry-run` does not help here, because it doesn't connect to Dynatrace. For objects created by hand, compare the live object with the JSON you saved in the migration repo.

Investigate each drift entry — someone manually changed a migrated artifact in DT. Decide whether the change should be incorporated into the migration source-of-truth (Terraform), reverted, or accepted.

> <sub>**Sources:** [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Shows changes required by the current configuration."*, [Monaco CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas), read 12/23/2026.</sub>

<a id="report"></a>
## 3. Assemble the Cutover Pack

Collect the evidence for the cutover decision in one place:

- Per-component pass/fail from the three tiers in §1
- Deferred queries (with reasons) from NR2DT-04
- Manual-review queue (APM conditions, scripted browsers)
- The drift result from §2
- `created-objects.csv`, the rollback source (NR2DT-09)
- Recommended next actions

Attach the pack to the cutover change-management ticket.

<a id="gate"></a>
## 4. Step Exit Criteria

**S8 — Cutover Ready**

- [ ] Tier 1 (syntax) — all components pass
- [ ] Tier 2 (tenant) — all references resolve
- [ ] Tier 3 (behavioral / output parity) — all artifacts within tolerance
- [ ] Diff shows no unexpected drift
- [ ] Cutover pack attached to cutover ticket
- [ ] Stakeholders briefed on remaining manual-review items

**Next step:** **NR2DT-09 — Cutover, Rollback & Decommission**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
