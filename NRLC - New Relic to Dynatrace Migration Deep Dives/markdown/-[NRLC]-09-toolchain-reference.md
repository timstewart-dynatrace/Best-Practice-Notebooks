# NRLC-09: End-to-End Migration Runbook & Configuration as Code

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 9 of 9 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

The operational view of a complete New Relic (NR) to Dynatrace (DT) migration: what to do in which order, what each phase must produce, and which gate has to pass before the next one starts. You rebuild each artifact in Dynatrace by hand, using the component notebooks in this series for the translation detail.

The second half covers what happens to the rebuilt configuration afterwards: how to bring it under version control with Monaco or Terraform, and how to deploy it from a CI/CD pipeline.

---

## Table of Contents

1. [The Runbook at a Glance](#runbook)
2. [Phases 0–3: Prepare, Discover, Design, Translate](#prepare)
3. [Phase 4: Build Wave by Wave](#waves)
4. [Phases 5–6: Validate, Cut Over, Decommission](#cutover)
5. [Configuration as Code with Monaco and Terraform](#config-as-code)
6. [Deploying from CI/CD](#cicd)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration leads and the engineers who run the migration end to end |
| **Related reading** | The **NR2DT** series has the step-by-step version of this runbook, one notebook per step. **NRLC-01** to **NRLC-08** have the depth for each component |
| **New Relic access** | A user who can read the dashboards, alerts, synthetics, SLOs, workloads and logs you are migrating |
| **Dynatrace access** | Permission to create dashboards, workflows, custom alerts, synthetic monitors, SLOs, segments and OpenPipeline configuration. For §5 and §6, also a platform token or OAuth client with the scopes for the types you manage |

<a id="runbook"></a>
## 1. The Runbook at a Glance

![End-to-End Migration Runbook](images/09-toolchain-overview_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Phase | What happens | Leave it when |
|-------|--------------|---------------|
| 0 Prepare | Access, telemetry flowing, readiness checklist | Readiness checklist signed |
| 1 Discover | Inventory, owners, gaps | Every artifact has an owner |
| 2 Plan and design | Waves, gates, buckets, IAM, OpenPipeline | Plan and design approved |
| 3 Translate | NRQL to DQL, each query run in the tenant | Every query translated or dropped |
| 4 Build in waves | 0 Foundations, 1 Dashboards, 2 Synthetics, 3 Alerts, 4 SLOs and workloads, 5 Logs, tags and drops | Gates W0 to W5 pass, one per wave |
| 5 Validate | Syntax, tenant references, output parity | W6: at least 2 weeks of clean dual operation |
| 6 Cut over and decommission | One component at a time, critical alert routes last, then retire NR | W7: all sign-offs documented |

If a gate fails, fix or roll back that wave before you start the next.
For environments where SVG doesn't render
-->

| Phase | Output | Step notebook |
|-------|--------|---------------|
| **0 — Prepare** | Signed readiness checklist | **NR2DT-00** |
| **1 — Discover** | Inventory, gap list, effort estimate | **NR2DT-01** |
| **2 — Plan and design** | Wave plan, scope decisions, gate definitions, target architecture | **NR2DT-02**, **NR2DT-03** |
| **3 — Translate** | A DQL query for every NRQL query you keep | **NR2DT-04** |
| **4 — Build in waves** | Rebuilt artifacts, running next to New Relic | **NR2DT-05** to **NR2DT-07** |
| **5 — Validate** | Three-tier validation passed, cutover pack | **NR2DT-08** |
| **6 — Cut over and decommission** | Dynatrace is the only source of truth | **NR2DT-09** |

Two rules hold for the whole runbook:

- **One gate per wave.** Don't start a wave until the previous wave's gate has passed, unless the plan explicitly approves an overlap.
- **Record every object you create.** Keep a change log per wave with the object's type, name, ID, creation time and the New Relic artifact it replaces. It is your rollback list (**NRLC-08**) and your audit trail.

<a id="prepare"></a>
## 2. Phases 0–3: Prepare, Discover, Design, Translate

### Phase 0 — Prepare

- [ ] New Relic and Dynatrace access confirmed for everyone who builds or validates
- [ ] Telemetry arrives in Dynatrace for the workloads in scope, from OneAgent, OpenTelemetry or both, chosen per workload
- [ ] Bucket strategy agreed (**ORGNZ-02**, **ORGNZ-99**)
- [ ] Host group strategy agreed (**FAQ-01**)
- [ ] A service user exists for the custom alerts you will rebuild. An anomaly detector names the user it runs as in a required `actor` field
- [ ] A silent test channel exists for the dual-alert window

Queries, alerts and SLOs can only be validated against data, so telemetry comes before artifacts.

### Phase 1 — Discover

Build one inventory row per New Relic artifact: name, ID, account, owner, the NRQL it contains, and whether anyone still uses it. Artifacts nobody uses are dropped here, not translated.

| New Relic artifact | Rebuild it as | Detail |
|--------------------|---------------|--------|
| Dashboards | Dashboard documents | **NRLC-03** |
| NRQL alert conditions | Custom alerts (`builtin:davis.anomaly-detectors`) | **NRLC-04** |
| APM and other non-NRQL conditions | Dynatrace Intelligence baselines, or a custom alert | **NRLC-04** |
| Notification channels, NR workflows | Dynatrace Workflows; secrets are entered again | **NRLC-04** |
| Mute rules, maintenance windows | Maintenance windows | **NRLC-04** |
| Synthetic monitors | HTTP and browser monitors; scripted browsers are rebuilt step by step | **NRLC-05** |
| SLOs | SLOs with a DQL-based indicator | **NRLC-06** |
| Workloads | OpenPipeline enrichment, segments and IAM policies | **NRLC-06** |
| Tags, parsing rules, drop rules, log forwarding | OpenPipeline processing, and reconfigured forwarders | **NRLC-07** |

These surfaces are often missed, because they are not in the dashboard and alert lists. Inventory them too, and plan each with the series that covers it:

| Surface | Where to plan it |
|---------|------------------|
| Custom instrumentation: calls to the New Relic agent API in application code | **OTEL-04** |
| Cloud provider integrations | **CLOUD-01** |
| Kubernetes | **K8S-02** |
| Database monitoring | **DBMON-01** |
| Browser and mobile monitoring | **WEBRUM-01**, **MOBL-01** |
| OpenTelemetry and Prometheus sources | **OTEL-05**, **OTEL-07** |
| Custom events | **BIZEV-02** |
| Vulnerability management | **APPSEC-02** |
| Users, teams and roles | **IAM-03**, **IAM-04** |

To find custom instrumentation, search each source repository and list the hits for its owning team:

```bash
grep -rniE 'newrelic\.' ./app-source
```

**Historical data is a scope decision.** This runbook moves configuration, not the event data already stored in New Relic. Decide now which data you must retain, and export it before you decommission. For logs, SaaS 1.352 adds a preview that imports NDJSON archives from cloud object storage into a Grail bucket with their original timestamps. Check that your tenant is in the preview and that your archive fits before you rely on it. Until then, a stored export remains the working path.

### Phase 2 — Plan and design

- [ ] Wave plan with owners and dates
- [ ] A scope decision for every gap: rebuild, redesign or drop
- [ ] Pass criteria written down for every gate, before the wave starts
- [ ] Buckets, IAM groups, OpenPipeline enrichment and routing designed
- [ ] A decision on configuration as code: which tool, and which types it manages (§5)

### Phase 3 — Translate

1. Translate each NRQL query to DQL with **NRLC-02**.
2. Run each DQL query in the target tenant. Read the result and any warnings, not only whether it ran.
3. For a query without a direct DQL counterpart, choose: reformulate it, or drop the artifact.
4. Store the NRQL and its DQL side by side in the inventory. You need the pair again for the parity check in Phase 5.

> <sub>**Sources:** [Anomaly detectors schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-davis-anomaly-detectors) — *"UUID of a service user. Queries will be executed on behalf of the service user."*, [SaaS 1.352 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Import NDJSON archives from an external datastore into a dedicated bucket, preserving the original record timestamps."* and *"Log archive import is available as a preview."*</sub>

<a id="waves"></a>
## 3. Phase 4: Build Wave by Wave

| Wave | Build | Gate: go on when | Step notebook |
|------|-------|------------------|---------------|
| **0 — Foundations** | Buckets, host groups, IAM groups, OpenPipeline enrichment | **W0:** test data lands in the right bucket, and access scopes work | **NR2DT-05** |
| **1 — Dashboards** | All dashboards you keep | **W1:** a 10–20% sample matches New Relic side by side; count widgets within ±5% | **NR2DT-05** |
| **2 — Synthetics** | HTTP monitors, then browser, then multi-step API | **W2:** availability within ±0.5% over at least 1 week of dual run | **NR2DT-06** |
| **3 — Alerts (high risk)** | Custom alerts and workflows, routed to a silent test channel | **W3:** alert volume within ±10% over 1–2 weeks of dual alerting | **NR2DT-05** |
| **4 — SLOs and workloads** | SLOs, workload enrichment, segments | **W4:** 7-day SLI difference of 0.5% or less | **NR2DT-06** |
| **5 — Logs, tags, drops** | Forwarders, parsing, enrichment and drop rules | **W5:** volume matches once dropped classes are excluded; parsed fields present | **NR2DT-07** |

The tolerances are this series' recommended starting points. Agree your own in Phase 2.

**Why this order.** Foundations come first because everything else depends on buckets, access and enrichment. Dashboards are read-only, so they expose translation mistakes at low risk. SLOs wait until their underlying metrics are stable.

### Repeat this loop in every wave

1. **Check for duplicates.** Look for an object with the same name or purpose in the tenant, for example from an earlier partial migration.
2. **Build one artifact of each type first**, and validate it before you build the rest.
3. **Record** each new object in the change log.
4. **Compare** New Relic and Dynatrace over the same time window.
5. **Pass the gate, or stop.** If a gate fails, fix or roll back that wave (**NRLC-08**) before you start the next.

### Extra care for Wave 3

- Keep the New Relic conditions active and route the Dynatrace side to the silent test channel for the whole dual-alert window.
- Compare counts per condition, not only the total. Two opposite errors can cancel out.
- Promote one policy at a time: point its workflow at the production channel, then disable that policy's conditions in New Relic.
- Enter webhook and integration secrets again, and send a test notification through every production route.

<a id="cutover"></a>
## 4. Phases 5–6: Validate, Cut Over, Decommission

### Phase 5 — Validate

Check every artifact on three tiers (**NRLC-08**):

| Tier | Question | If it fails |
|------|----------|-------------|
| 1 — Syntax | Does the final DQL run in the target tenant? | Translate again (Phase 3) |
| 2 — Tenant | Do the metrics, fields, buckets and locations it uses exist in this tenant? | Fix the design or the ingest (Phase 2, Wave 0) |
| 3 — Output parity | Do New Relic and Dynatrace return the same result over the same window? | Correct the translation in that wave |

Don't skip Tier 3. A query can be valid and still return the wrong number.

**Gate W6 — ready to cut over:** at least 2 weeks of clean dual operation. Attach the validation results, the open manual items and the change log to the cutover ticket.

### Phase 6 — Cut over and decommission

Cut over one component at a time. If a component regresses, stop and roll it back before you continue.

| Order | Component | Action |
|-------|-----------|--------|
| 1 | Dashboards | Give consumers the Dynatrace links; stop sharing the New Relic dashboards |
| 2 | Synthetics | Disable the New Relic monitors, one type at a time |
| 3 | Alerts | Disable the remaining New Relic conditions; critical incident routes last |
| 4 | SLOs | Switch SLA reports to Dynatrace |
| 5 | Logs | Stop dual shipping, source by source |

**Gate W7 — decommission:** all stakeholders have signed off, and the rollback plan is still valid. Then:

- [ ] New Relic alert routing disabled, dashboards archived or read-only
- [ ] New Relic ingest stopped at every source, only after the dashboards are archived
- [ ] The data you decided to retain in Phase 1 exported, stored and readable
- [ ] Per-wave change logs kept for at least 30 days after cutover
- [ ] The New Relic contract ended or reduced, as the last step

Rolling back removes Dynatrace configuration only. It does not remove data already ingested, and it does not restore anything you disabled in New Relic.

<a id="config-as-code"></a>
## 5. Configuration as Code with Monaco and Terraform

You can build every wave in the Dynatrace apps. Bring the result under version control before cutover, so that later changes are reviewed and repeatable.

### Choose one tool per configuration type

| Choose | When |
|--------|------|
| **Terraform** | Your team already works with it, you manage several providers in one workspace, or you want external state management |
| **Monaco** | You don't want to use Terraform, or can't |

Don't manage the same object with both: each deployment would overwrite the other's changes. **AUTOM-01** compares the tools; **AUTOM-03** covers Monaco and **AUTOM-04** Terraform.

### What the rebuilt artifacts are called

| Artifact | Monaco `type` | Platform scopes Monaco needs |
|----------|---------------|------------------------------|
| Dashboards, notebooks | `document` | `document:documents:read`, `document:documents:write` |
| Workflows | `automation` (`resource: workflow`) | `automation:workflows:read`, `automation:workflows:write` |
| Custom alerts | `settings`, schema `builtin:davis.anomaly-detectors` | `settings:objects:read`, `settings:objects:write`, `settings:schemas:read` |
| OpenPipeline (logs) | `settings`, schemas `builtin:openpipeline.logs.pipelines` and `builtin:openpipeline.logs.routing` | As for custom alerts |
| SLOs | `slo-v2` | `slo:slos:read`, `slo:slos:write`, `slo:objective-templates:read` |
| Segments | `segment` | `storage:filter-segments:read`, `storage:filter-segments:write` |
| Buckets | `bucket` | `storage:bucket-definitions:read`, `storage:bucket-definitions:write` |

Monaco also needs `app-engine:apps:run`. The delete command needs the matching delete scopes, listed on the access-handling page. For Terraform, documents, workflows and SLOs are `dynatrace_document`, `dynatrace_automation_workflow` and `dynatrace_platform_slo`; **AUTOM-04** has the resource and the required credential for each of the other types, synthetic monitors and IAM included.

> <sub>**Sources:**</sub>
> - <sub>[Configuration as code overview (DT docs)](https://docs.dynatrace.com/latest/operate/configuration-as-code-overview) — *"We recommend Terraform with the Dynatrace Terraform provider if:"*, *"If you don't want to or can't use Terraform, we offer the Dynatrace-proprietary CaC CLI tool, Monaco."*</sub>
> - <sub>[Monaco YAML type fields (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/configuration/yaml-configuration-saas-type-fields)</sub>
> - <sub>[Monaco API support and access handling (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-api-support-and-access-handling)</sub>
> - <sub>[Monaco resources (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/configuration/monaco-manage-resources) — *"This permission is required to access Dynatrace Platform metadata endpoints."*</sub>
> - <sub>[Settings schemas (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/available-schemas)</sub>
> - <sub>[Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands)</sub>

### Adopt what you built by hand

Both tools can export existing configuration, so you don't need to write it again.

**Monaco.** The flags take the *names* of environment variables that hold the token, never the token itself:

```bash
monaco download \
  --url "$DT_TENANT_URL" \
  --platform-token DT_PLATFORM_TOKEN \
  --output-folder ./downloaded-config \
  --only-documents --only-automation --only-slo-v2 --only-segments --only-buckets
```

Download custom alerts and OpenPipeline by schema, in a second run:

```bash
monaco download \
  --url "$DT_TENANT_URL" \
  --platform-token DT_PLATFORM_TOKEN \
  --output-folder ./downloaded-settings \
  --settings-schema builtin:davis.anomaly-detectors,builtin:openpipeline.logs.pipelines,builtin:openpipeline.logs.routing
```

Add `--admin-access`, which requires `settings:objects:admin`, to include OpenPipeline configuration that other users own. Keep the `originObjectId` values the download writes: Monaco uses them to update the existing object when you redeploy.

**Terraform.** The provider executable has its own export function. Run `terraform init` first, then call the executable in the `.terraform/providers` directory:

```bash
export DYNATRACE_ENV_URL="https://<env-id>.apps.dynatrace.com"
export DYNATRACE_PLATFORM_TOKEN="<your-platform-token>"
export DYNATRACE_TARGET_FOLDER="./exported-config"

./terraform-provider-dynatrace -export -import-state \
  dynatrace_document dynatrace_automation_workflow dynatrace_platform_slo
```

`-import-state` also imports the resources into the Terraform state. The export moves files it can't process to `.flawed` and `.required_attention`, with the reason at the top of each file.

**After either export:** remove the objects the migration did not create, compare the rest with your change log, and commit only then. Exports leave out secrets, so check each credential by hand.

> <sub>**Sources:**</sub>
> - <sub>[Monaco commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas) — *"The name of the environment variable that contains the Dynatrace platform token."*, *"Download OpenPipeline configurations of all owners, not just those owned by the current user."*, *"Typically, these types contain secrets that must not be exported"*</sub>
> - <sub>[Monaco YAML configuration (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/configuration/yaml-configuration-saas) — *"automatically set when downloading the config objects."*</sub>
> - <sub>[Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Initialize Terraform modules and import resources into the state."*, *"This may be due to sensitive data or instances where the files require additional attention."*</sub>
> - <sub>[Terraform API support and access handling (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-api-support-access-permission-handling)</sub>

### Check, deploy, remove

| Step | Monaco | Terraform |
|------|--------|-----------|
| Check the files | `monaco deploy manifest.yaml --dry-run` | `terraform validate` |
| Preview the changes | No equivalent: the dry run doesn't connect to Dynatrace | `terraform plan` |
| Deploy | `monaco deploy manifest.yaml --environment <name>` | `terraform apply` |
| Remove | `monaco generate deletefile`, edit the file, then `monaco delete` | Remove the resource from the files, then plan and apply |

A clean Monaco dry run is not proof that a deployment will succeed: it can't validate the content of the JSON templates. Deploy to a non-production environment first.

**Be careful with `monaco delete`.** It has no dry run, and without `--environment` or `--group` it deletes from every environment in the manifest. Without `--project`, a generated delete file lists the configurations of every project. Read the file before you run it.

> <sub>**Sources:** [Monaco commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas) — *"A `dry-run` doesn't connect to Dynatrace and can't validate the content of the JSON sent to Dynatrace."*, *"If neither `--group` nor `--environment` is present, all environments are used."*, [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Shows changes required by the current configuration."* **Derived:** the delete command's option table lists no dry-run option.</sub>

<a id="cicd"></a>
## 6. Deploying from CI/CD

Once the configuration is in Git, let a pipeline deploy it, and stop editing the managed objects in the UI.

| Trigger | Monaco | Terraform |
|---------|--------|-----------|
| Pull request | `monaco deploy manifest.yaml --dry-run` | `terraform validate` and `terraform plan` |
| Merge to `main` | Deploy to staging, then to production behind an approval | `terraform apply`, behind an approval |
| Schedule | Download again and compare with Git | `terraform plan`; any planned change is drift |

### Example: Terraform with GitHub Actions

```yaml
# .github/workflows/dt-config.yml
name: dt-config
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

env:
  DYNATRACE_ENV_URL: ${{ secrets.DT_ENV_URL }}
  DYNATRACE_PLATFORM_TOKEN: ${{ secrets.DT_PLATFORM_TOKEN }}

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
      - run: terraform init
      - run: terraform validate
      - run: terraform plan

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production   # add required reviewers to this environment in the repository settings
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
      - run: terraform init
      - run: terraform apply -auto-approve
```

The secret names are placeholders. Three things to settle before you use it:

- **State.** A hosted runner keeps no files between runs, so configure a remote backend first (**AUTOM-09**).
- **Credentials.** The example covers types that a platform token can manage. **AUTOM-04** lists which types need an API token or an OAuth client as well.
- **Approval.** Without required reviewers on the `production` environment, every merge deploys straight away.

**AUTOM-07** has the Monaco pipelines, a complete drift-detection workflow, and versions for GitLab, Bitbucket, Bamboo and Azure DevOps.

> <sub>**Sources:** [Terraform API support and access handling (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-api-support-access-permission-handling), [Terraform CLI commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Shows changes required by the current configuration."*, [Monaco commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas), [Install Terraform CLI (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli)</sub>

## Summary

Run the migration in order: prepare, discover, design, translate, build in waves, validate, cut over. Hold every gate, record every object you create, and keep New Relic running until Dynatrace has proved itself in dual operation. Then manage the result as code, with one tool per configuration type, so that the configuration you validated is the configuration you keep.

## Series Complete

You've reached the end of the NRLC deep-dive series. For the step-by-step procedure, see the **NR2DT** series. For reference, NRLC covers:

| # | Topic |
|---|-------|
| 01 | Platform Comparison |
| 02 | NRQL → DQL Translation |
| 03 | Dashboard Migration |
| 04 | Alert & Workflow Migration |
| 05 | Synthetic Monitor Migration |
| 06 | SLO & Workload Migration |
| 07 | Logs, Tags & Drop Rules |
| 08 | Validation, Diff & Rollback |
| 09 | End-to-End Migration Runbook & Configuration as Code |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
