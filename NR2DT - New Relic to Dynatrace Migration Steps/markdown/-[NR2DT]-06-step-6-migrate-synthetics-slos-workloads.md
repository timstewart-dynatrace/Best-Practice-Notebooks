# NR2DT-06: Step 6 — Migrate Synthetics, SLOs & Workloads

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 6 of 10 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

**Goal of this step:** complete Wave 2 (synthetics) and Wave 4 (SLOs + workloads). Synthetics are external-facing and visible quickly; SLOs need a 7-day delta-validation window before the math is trusted.

Procedural — see **NRLC-05** (Synthetic Migration) and **NRLC-06** (SLO & Workload Migration) for component depth.

---

## Table of Contents

1. [Wave 2 — Synthetics](#wave2)
2. [Wave 4 — SLOs & Workloads](#wave4)
3. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Completed** | NR2DT-05 — Migrate Dashboards & Alerts |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-05, NRLC-06 |

<a id="wave2"></a>
## 1. Wave 2 — Synthetics

Order: HTTP first (lowest risk), then Browser, then API multi-step. Scripted browsers are out of band — they get rebuilt manually.

Recreate each monitor from the inventory: URL or request sequence, frequency, locations, and validation rules. Match each NR location to the nearest Dynatrace location, and confirm that it is available in your tenant. Add each monitor to `created-objects.csv`.

**Re-enter secrets** in the DT credentials vault for any monitor that uses bearer tokens, basic auth, or OAuth.

**Scripted browser monitors** are rebuilt, not translated:

1. Create a browser monitor for the target URL
2. Keep the original NR script in the migration repo as the specification of the user journey
3. An engineer rebuilds the journey in Dynatrace: *"Record a clickpath or add steps manually."*
4. Validation: confirm the new clickpath catches the same regressions during a 1-week dual-run

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor), [Create and configure a browser monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-configure-browser-monitors), read 12/23/2026.</sub>

**W2 — Synthetics SLA:** dual-run for ≥ 1 week. DT availability % matches NR within ±0.5%. If delta exceeds, investigate location coverage and credential validity first.

<a id="wave4"></a>
## 2. Wave 4 — SLOs & Workloads

SLOs depend on metric expressions being mathematically equivalent. Workloads become OpenPipeline enrichments + IAM bucket conditions.

Create each SLO in the Service-Level Objectives app, through its API, with the Terraform resource `dynatrace_platform_slo`, or with the Monaco `slo-v2` type. Carry over the target and the evaluation period from the inventory. Create the workload scoping (enrichment rule, IAM condition) from the NR2DT-03 design, and add every object to `created-objects.csv`.

**Check every SLO definition** before you compare numbers:

- The query runs without a warning and returns data for the whole evaluation period.
- It has the field the SLO needs: *"Your query must include an sli field that returns an array of double type values"*.
- Every metric and field it names exists in the tenant.
- Good and total are counted on the same records as in New Relic.

**Then compute the 7-day SLI delta.** For each SLO, take NR's SLI for `SINCE 7 days ago` and the DT SLO's evaluated value over the same 7 days, and record the delta. Any SLO with delta > 0.5% needs investigation:

1. Check unit conversion (ms vs. s vs. ns)
2. Check entity scope — does the bucket / OpenPipeline enrichment filter capture the same entities as NR's workload?
3. Check time alignment — NR's `SINCE 7 days ago` may bin differently than DT's `from:-7d`

**W4 — SLO delta:** all SLOs within tolerance for ≥ 7 days (measured as above), and every SLO definition passes the check above.

> <sub>**Sources:** [Create service-level objectives (DT docs)](https://docs.dynatrace.com/latest/operate/create-slo), [Monaco API support and access permission handling (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-api-support-and-access-handling), [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands), read 12/23/2026.</sub>

<a id="gate"></a>
## 3. Step Exit Criteria

**S6 — Synthetics + SLOs Migrated**

- [ ] All synthetics migrated; W2 dual-run availability ±0.5%
- [ ] Scripted browsers rebuilt and validated
- [ ] All synthetic credentials re-entered in DT vault
- [ ] All SLOs migrated; every definition checked; W4 7-day delta ≤ 0.5%
- [ ] Workload identifiers visible as OpenPipeline-enriched attributes in DQL queries

**Next step:** **NR2DT-07 — Migrate Logs, Tags & Drop Rules**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
