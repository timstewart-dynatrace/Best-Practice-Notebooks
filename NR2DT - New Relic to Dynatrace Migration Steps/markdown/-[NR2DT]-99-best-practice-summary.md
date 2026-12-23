# NR2DT-99: Best Practice Summary

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 10 of 10 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

**Reference card for everything the NR2DT series prescribes.** Use this as the post-mortem checklist and as the ongoing reference for similar migrations.

---

## Table of Contents

1. [The 9-Step Framework](#framework)
2. [Best Practices by Step](#practices)
3. [Common Pitfalls](#pitfalls)
4. [Where the Deep Dives Live](#nrlc-map)
5. [When to Reuse This Series](#reuse)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead writing the post-mortem; future teams reusing the framework |
| **Format** | Reference summary — best-practice card, no procedural commands |

<a id="framework"></a>
## 1. The 9-Step Framework

| Step | Notebook | Output |
|------|----------|--------|
| 1 | NR2DT-01 Discover | Inventory + classified query list + effort estimate |
| 2 | NR2DT-02 Strategize | Wave plan + scope decisions + gate definitions |
| 3 | NR2DT-03 Design | Bucket + host group + IAM + OpenPipeline design |
| 4 | NR2DT-04 Translate | All NRQL converted to DQL; queries without an equivalent redesigned or deferred |
| 5 | NR2DT-05 Migrate Dashboards & Alerts | Wave 0/1/3 deployed; dual-alert window completed |
| 6 | NR2DT-06 Migrate Synthetics, SLOs & Workloads | Wave 2/4 in place; SLO 7-day delta validated |
| 7 | NR2DT-07 Migrate Logs, Tags & Drops | Wave 5 OpenPipeline rules applied from the NR2DT-03 design; log forwarders reconfigured |
| 8 | NR2DT-08 Validate | Three-tier validation passed |
| 9 | NR2DT-09 Cutover, Rollback & Decommission | Cutover complete; NR archived |
| 99 | NR2DT-99 Summary | This reference card |

<a id="practices"></a>
## 2. Best Practices by Step

| # | Practice | Why It Matters |
|---|---------|---------------|
| 1 | Treat discovery as a deliverable, not a task | Skipping it makes every later step a guess |
| 1 | Classify every NRQL query early to size the redesign work | Queries without a direct DQL equivalent are the dominant cost driver |
| 2 | Get stakeholder sign-off on the *plan*, not just delivery | Surfaces scope disputes early |
| 2 | Define gate criteria before each wave starts | Prevents "are we done?" debates |
| 3 | Lock in bucket strategy + IAM model before any artifact migrates | Both are foundational; retrofit is painful |
| 4 | Compare each review-class query with its NRQL result over the same window | Wrong DQL silently produces wrong data |
| 5 | Dashboards first (low risk) builds trust in the translated queries | Catches systemic issues before alerts |
| 5 | Dual-alert for 1–2 weeks before silencing NR | Catches volume / detection delta |
| 5 | Promote alerts policy-by-policy, not in batch | Reversible per-policy |
| 5 | Log every object you create, with its ID | Rollback and cutover evidence both depend on it |
| 6 | Check every SLO definition and measure the 7-day NR-vs-DT SLI delta before declaring SLO migration done | The check catches missing metrics; the delta catches math drift |
| 7 | Dual-ship logs during cutover; volume parity validates the switch | Ensures no log gap |
| 8 | All three validation tiers must pass; skipping Tier 3 is the most common error | Syntactically valid ≠ semantically correct |
| 9 | Retain the deployment log and configuration code ≥ 30 days post-cutover | Late-discovered regressions still recoverable |
| 9 | Halt NR ingest after dashboards archived, not before | Preserves dual-source comparison capability |

<a id="pitfalls"></a>
## 3. Common Pitfalls

| Pitfall | Symptom | Mitigation |
|---------|---------|------------|
| Skipping discovery | "How many dashboards do we have?" mid-migration | Make Step 1 a hard gate |
| Accepting a translated query because it runs | DT alert fires/doesn't fire when NR's equivalent did the opposite | Compare NRQL and DQL results over the same window before approving |
| Cutting over alerts without dual-alert window | On-call surprises in week 2 | Make 1–2 week dual-alert non-negotiable |
| Migrating notification channels but not rotating secrets | Migrated webhooks fail silently | Document secret rotation as part of Wave 3 |
| Trying to make DT behave like NR | Endless customization debt | Adopt DT patterns (Workflows, OpenPipeline, Dynatrace Intelligence) |
| Single host group everywhere | Can't set per-environment thresholds | See FAQ-01 — plan host grouping in Step 3 |
| Default bucket as permanent destination | Compliance + cost + IAM all suffer | See ORGNZ-02 / ORGNZ-99 — plan buckets in Step 3 |
| Skipping SLO 7-day delta check | Compliance reporting drifts post-cutover | Compute the 7-day NR-vs-DT SLI delta before declaring Wave 4 done |
| Treating `monaco deploy --dry-run` as a preview | Deployment fails, or creates something unexpected, after a clean dry run | It checks file structure and never contacts the tenant; deploy to a non-production environment first (NR2DT-05) |
| Rolling back one component with `terraform destroy` | Every object in the configuration deleted, foundations included | Remove only that component's resources, then plan and apply (NR2DT-09) |
| Creating objects by hand without recording them | Rollback misses them | Add each one to `created-objects.csv` when you create it |

<a id="nrlc-map"></a>
## 4. Where the Deep Dives Live

NR2DT is the procedural runbook. NRLC is the deep-dive reference. Each NRLC notebook is standalone — you can read just the one you need.

| When you want depth on... | Read |
|--------------------------|------|
| Why DT is structurally different from NR | NRLC-01 Platform Comparison |
| Translating NRQL by hand; what to check per construct | NRLC-02 NRQL→DQL Translation |
| Dashboard widget translation, multi-page, variables | NRLC-03 Dashboard Migration |
| Workflows event routing (replaces Alerting Profiles) | NRLC-04 Alert & Workflow Migration |
| Synthetic type mapping; scripted browser caveat | NRLC-05 Synthetic Migration |
| SLO math equivalence; OpenPipeline workload enrichment | NRLC-06 SLO & Workload Migration |
| OpenPipeline filter / parsing / tagging | NRLC-07 Logs, Tags & Drops |
| Three-tier validation; diff; rollback | NRLC-08 Validation, Diff & Rollback |
| End-to-end manual runbook; Monaco and Terraform reference | NRLC-09 |

<a id="reuse"></a>
## 5. When to Reuse This Series

This 9-step framework applies whenever you're migrating to Dynatrace from another observability platform with similar entity classes:

- New Relic → Dynatrace (this series)
- Datadog → Dynatrace (substitute Datadog query language and entity model)
- Splunk → Dynatrace (overlap with the **S2D** series)
- AppDynamics → Dynatrace (similar APM → OneAgent translation)

The procedural shape (discover → strategize → design → translate → wave migrate → validate → cutover) is platform-agnostic. The deep-dive content lives in the platform-specific deep-dive series (NRLC for New Relic, S2D for Splunk, etc.).

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
