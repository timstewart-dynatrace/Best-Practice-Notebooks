# S2S-99: Best Practice Summary

> **Series:** S2S — SaaS to SaaS Migration | **Notebook:** 99 | **Created:** March 2026 | **Last Updated:** 12/31/2026

## Overview

This notebook consolidates **112 actionable best practices** from the S2S series into a single reference organized around the 9-step migration framework. Each practice gives a concrete setting to start from, with when and why to apply it; adjust it to your environment. Use this as a pre-flight checklist and ongoing reference throughout your SaaS-to-SaaS migration.

The S2S series follows a **9-step framework** (Discover through Optimize) supported by an **11-step Order of Operations** that governs execution sequence. When the migration retires a cloud provider — moving the environment to an Azure-hosted cluster *and* the workloads from AWS to Azure — the appendix LAB **S2S-94** sequences both.

## The 9-Step Migration Framework

| Step | Name | Focus |
|------|------|-------|
| **1** | **Discover** | Migration scenarios and inventory |
| **2** | **Strategize** | Define your migration approach |
| **3** | **Design** | Target tenant architecture |
| **4** | **Prepare** | Export and pre-stage |
| **5** | **Execute** | Configuration import and agent cutover |
| **6** | **Integrate** | Cloud, dashboards, and workflows |
| **7** | **Expand** | OpenPipeline, SLOs, and alerting |
| **8** | **Enable** | Parallel operation and stakeholder handover |
| **9** | **Optimize** | Cutover validation and decommission |

## The 11-Step Order of Operations

| # | Operation | Description |
|---|-----------|-------------|
| 1 | **Assess** | Inventory source tenant |
| 2 | **Provision** | Target SaaS tenant and access (SSO/IAM) |
| 3 | **Export** | Configuration from source tenant |
| 4 | **Migrate** | Configuration to target tenant |
| 5 | **Rebuild** | Dashboards, SLOs, alerts |
| 6 | **Redirect** | OneAgents and operators to target |
| 7 | **Reconnect** | Cloud integrations and extensions |
| 8 | **Migrate** | Any remaining configuration |
| 9 | **Validate** | Data flow and performance |
| 10 | **Cutover** | Full switch to target tenant |
| 11 | **Decommission** | Source tenant |

> **OneAgent Attribute Enrichment (1.333+):** OneAgent can enrich telemetry at the source — metrics, spans, logs, events and entities — with primary fields (`dt.security_context`, `dt.cost.costcenter`, `dt.cost.product`) and primary tags (`primary_tags.environment`, `primary_tags.team`). The values travel with the data and are the foundation for OpenPipeline routing, bucket assignment and Grail permissions. Set them with `--set-host-tag` at install time or with `oneagentctl` afterwards, or per process with `DT_TAGS`. See [docs](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-attribute-enrichment).

---

## Table of Contents

1. [Step 1: Discover — Migration Scenarios and Inventory](#step-1-discover)
2. [Step 2: Strategize — Define Your Migration Approach](#step-2-strategize)
3. [Step 3: Design — Target Tenant Architecture](#step-3-design)
4. [Step 4: Prepare — Export and Pre-Stage](#step-4-prepare)
5. [Step 5: Execute — Configuration Import and Agent Cutover](#step-5-execute)
6. [Step 6: Integrate — Cloud, Dashboards, and Workflows](#step-6-integrate)
7. [Step 7: Expand — OpenPipeline, SLOs, and Alerting](#step-7-expand)
8. [Step 8: Enable — Parallel Operation and Stakeholder Handover](#step-8-enable)
9. [Step 9: Optimize — Cutover Validation and Decommission](#step-9-optimize)
10. [The Five Principles of S2S Migration](#five-principles)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **S2S Series** | Read S2S-01 through S2S-09 for full context |
| **Source Tenant** | Active Dynatrace SaaS with admin access |
| **Target Tenant** | Provisioned Dynatrace SaaS with admin access |
| **CLI Tools** | Monaco CLI v2.x, Terraform v1.5+ with provider ~> 1.91 |

<a id="step-1-discover"></a>
## 1. Step 1: Discover — Migration Scenarios and Inventory

*Source: S2S-01*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 1 | Complete entity discovery before anything else | Run `smartscapeNodes "HOST", from:-7d \| summarize count()` (and the `SERVICE` / `FRONTEND` equivalents; process groups stay on `fetch dt.entity.process_group`) to establish baseline numbers — and run the same queries in the target later | **Critical** |
| 2 | Identify your migration scenario | Classify as consolidation (many-to-one), split (one-to-many), regional relocation, hosting-cloud change (the environment moves to another cloud), or workload cloud change (the monitored workloads move) — retiring a cloud is both at once | **Critical** |
| 3 | Select Monaco for configuration, Terraform for IAM | Monaco v2 covers the settings, document, automation, bucket, segment, slo-v2 and classic api config types (OpenPipeline as `builtin:openpipeline.*` settings — Monaco 2.31.0 removed the `openpipeline` type), plus `credential-vault-v2` and `synthetic-v2` on Monaco 2.33.0+, and account IAM through `monaco account` (OAuth client); Terraform is the common choice for IAM because it keeps state and shows drift | **Critical** |
| 4 | Plan for entity ID changes | Entity IDs (HOST-xxx, SERVICE-xxx) are tenant-specific and will change; identify every dashboard, SLO, and alert that hardcodes an entity ID | **Critical** |
| 5 | Document the manual remainder | Most configuration moves with tooling; budget most of your effort for the remainder — entity ID remapping, integration repointing, IAM redesign, credential recreation ("90/10" is community shorthand, not a measured ratio) | **Critical** |
| 6 | Build a comprehensive endpoint inventory | Document every agent URL, API call, webhook, and integration endpoint that references the source tenant URL | **Critical** |
| 7 | Triage detected problems before migration | Active, short-lived and duplicate problems carry noise to the target tenant; tune the detectors behind sources with >500 active problems (the frequent-issue flag is being phased out — do not measure noise with it) | **Critical** |
| 8 | Identify configuration debt to leave behind | Catalog stale maintenance windows, disabled notification rules, inactive synthetic monitors, unused management zones — do not migrate these | **Critical** |
| 9 | Inventory Extensions 2.0 separately | Monaco does not export extension installations; Terraform can install/activate (`dynatrace_hub_extension_active_version`) and configure (`dynatrace_hub_extension_v2_config`) Hub extensions — otherwise reinstall from Hub; list all extensions and plan their path before migration | **Recommended** |
| 10 | Audit configuration changes from last 30 days | Query audit logs to identify recently changed settings that may not be in your last export | **Recommended** |

<a id="step-2-strategize"></a>
## 2. Step 2: Strategize — Define Your Migration Approach

*Source: S2S-02*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 11 | Choose phased approach for environments with >500 hosts | Migrate dev first, then staging, then production (for example, weeks 1-2, 3-4 and 5-6; size each wave from measured history, Step 8); gives Dynatrace Intelligence time to build baselines | **Critical** |
| 12 | Define success criteria before starting | Document measurable targets: host count parity, service count parity, log volume parity, SLO evaluation accuracy, alerting coverage | **Critical** |
| 13 | Engage your account team for licensing early | Contact Dynatrace to discuss temporary parallel licensing; negotiate before the migration window opens | **Critical** |
| 14 | Plan a per-wave overlap, sized by measurement | Historical data does not migrate; keep the source readable while each wave builds history in the target, and measure per-host history depth (FAQ-25 §5) rather than fixing a number of weeks | **Critical** |
| 15 | Establish a configuration freeze window | No settings modifications in the source tenant during cutover; communicate freeze dates to all teams | **Critical** |
| 16 | Migrate multi-source consolidations sequentially | Complete Source 1 → validate → Source 2 → validate; never migrate two sources in parallel; migrate the simpler source first (non-K8s before K8s) | **Critical** |
| 17 | Align migration timing with stable traffic periods | Avoid holidays, sales events, or other atypical traffic patterns that would distort Dynatrace Intelligence baselines | **Recommended** |
| 18 | Expect the 90/10 shape | Most configuration moves with tooling; budget most of the effort for the remainder | **Critical** |
| 19 | Prepare a rollback plan | Document how to revert agents to the source tenant if issues arise during cutover | **Recommended** |

<a id="step-3-design"></a>
## 3. Step 3: Design — Target Tenant Architecture

*Source: S2S-03*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 20 | Redesign IAM during consolidation | Use the migration as the opportunity to fix group sprawl and overprivileged policies; redesign from scratch for the target tenant | **Critical** |
| 21 | Deploy data foundation before governance | Buckets and enrichment rules must exist before OpenPipeline routing, segments, SLOs, and IAM policies that reference them | **Critical** |
| 22 | Replace entity IDs with tag-based filters | Convert `entityId("HOST-xxxx")` to `tag(app:checkout),tag(env:production)` in dashboards, SLOs, and notification rules before migration | **Critical** |
| 23 | Design bucket naming for consolidation | Use prefix naming (e.g., `us-east_app_logs`, `eu-west_app_logs`) to prevent collisions when consolidating multiple tenants | **Recommended** |
| 24 | Plan the 24-item deployment order | Buckets (1st) → Enrichment (2nd) → OpenPipeline (3rd) → Segments (4th) → Gen2 config (5th-13th) → Alerting/SLOs (14th-18th) → Dashboards/Workflows (19th-21st) → IAM last (22nd-24th) | **Critical** |
| 25 | Replace management zone ID references with names | Convert `mzId(123)` to `mzName("Production")` because zone IDs change between tenants | **Critical** |
| 26 | Prefix resources with source identifier during consolidation | Set `name = "${source_prefix} - ${resource_name}"` on all dashboards, rules, and SLOs to prevent naming collisions | **Recommended** |
| 27 | Tag everything by business unit before splitting a tenant | Apply auto-tags identifying ownership before splitting one tenant into many | **Recommended** |
| 28 | Map cloud provider identity constructs when changing providers | AWS IAM roles to Azure Service Principals, Azure AD Groups to GCP Google Groups, etc. | **Recommended** |

<a id="step-4-prepare"></a>
## 4. Step 4: Prepare — Export and Pre-Stage

*Source: S2S-04, S2S-10*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 29 | Export via `monaco download` | Run `monaco download --manifest manifest.yaml --environment source-tenant` to export all configuration in one operation | **Critical** |
| 30 | Use the S2S-10 migration scripts for export | Automates Monaco download with a short-lived, auto-revoked read-only token and stages a timestamped folder for `monaco deploy`, with an optional SaaS Upgrade Assistant package; Bash and PowerShell versions provided | **Recommended** |
| 31 | Plan on `monaco deploy`; treat the SaaS Upgrade Assistant as an optional, rehearsed path | The SUA is documented for a Managed source (*"imports your Dynatrace Managed environment configuration"*); importing a packaged Monaco export (S2S-10 §1) is a field practice — rehearse it on a non-production target and keep `monaco deploy` as the fallback | **Critical** |
| 32 | Store exported configuration in Git | Commit the Monaco export directory to a Git repository immediately after download | **Critical** |
| 33 | Validate export completeness | Compare the configurations the download wrote under `<export-dir>/project_<tenant>/` (one sub-folder per API or settings schema; Monaco appends the environment name to the project folder, `project_<environment>` by default, unless `--force` is passed) against Settings API `totalCount` per schema. A folder that does not exist also counts 0 | **Critical** |
| 34 | Validate export contains no secrets | Run `grep -r "dt0c01" <export-dir>/` on the folder the download wrote (its `--output-folder`) and confirm 0 matches. A path that does not exist also returns 0 matches | **Critical** |
| 35 | Run `monaco deploy manifest.yaml --environment <target> --dry-run` before any deploy | Checks manifest structure, references and template rendering; it does not contact the tenant, so a deploy can still fail with HTTP 400. Monaco has no `validate` command | **Critical** |
| 36 | Provision target tenant and verify admin access | Choose the hosting cloud and region deliberately (Azure-hosted regions are *"Available on request"*; Azure Native Dynatrace Service creates a new account and environment, or links an existing Azure-hosted environment); confirm SSO, API token creation, and environment admin role before proceeding | **Critical** |
| 37 | Configure SSO with full SAML message signing | Create a new SAML application in your IdP for the target tenant — new Entity ID, new ACS URL; never reuse the source SAML app. Dynatrace returns `400` for assertion-only signatures, and Microsoft Entra signs only the assertion by default for most gallery applications — set *Sign SAML response and assertion* | **Critical** |
| 38 | Test SSO with a pilot user before cutover | SAML configuration issues are the #1 day-of-cutover blocker | **Critical** |
| 39 | Deploy ActiveGates in the target tenant | ActiveGates cannot be reconfigured like OneAgents; install fresh from the target tenant UI | **Critical** |
| 40 | Prepare K8s operator manifests for the target tenant | Write a new DynaKube for the target in an API version your Operator release supports (check its release notes); the switch is delete-and-recreate — *"starting with Dynatrace Operator version 1.3.0, editing spec.apiUrl is not allowed"* | **Critical** |
| 41 | Recreate network zones in the target | Export with `monaco download … --settings-schema builtin:networkzones.zones` and deploy to the target before agent migration; zone names must match because agents keep their zone setting | **Critical** |
| 42 | Create new OAuth clients and API tokens in the target | Source credentials cannot be exported; create fresh clients with matching scopes | **Critical** |
| 43 | Keep Microsoft Entra ID group claims under 150 per SAML assertion | Microsoft: *"The number of groups emitted in a token is limited to 150 for SAML assertions"* — above it the claim is omitted entirely; emit only groups assigned to the application, or filter ([Group claims (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims)) | **Recommended** |

<a id="step-5-execute"></a>
## 5. Step 5: Execute — Configuration Import and Agent Cutover

*Source: S2S-05*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 44 | Follow the 24-item deployment order | Buckets → Enrichment → OpenPipeline → Segments → Gen2 config → Alerting/SLOs → Dashboards/Workflows → IAM last | **Critical** |
| 45 | Deploy IAM groups, policies, and bindings last | IAM `WHERE` clauses reference schemas, buckets, and security contexts that must already exist | **Critical** |
| 46 | Use `monaco deploy manifest.yaml --environment target` for import | Monaco resolves dependencies automatically within a single run (except IAM) | **Critical** |
| 47 | Read a clean dry-run as structure-only | Payload errors (HTTP 400) and missing permissions (HTTP 403) surface only at deploy time — deploy to a non-production target first | **Critical** |
| 48 | Deploy IAM via Terraform with `account-idm-read`, `account-idm-write`, `iam-policies-management` and `account-env-read` scopes | Groups need the idm scopes; policies and bindings need `iam-policies-management` plus `account-env-read` | **Critical** |
| 49 | Reconfigure OneAgent with `oneagentctl` — do not reinstall | Run `oneagentctl --set-server=<target-url>/communication --set-tenant=<target-id> --set-tenant-token=<target-token> --restart-service`, then restart applications monitored with deep code modules | **Critical** |
| 50 | Route firewall-restricted hosts through ActiveGates | Use `--set-server="https://<ag-host>:9999/communication"` for on-prem or DMZ hosts; semicolon-separate multiple AGs for failover | **Critical** |
| 51 | Restart application processes after agent reconfiguration | Application processes must restart for the agent to report to the new tenant | **Critical** |
| 52 | Migrate non-production first | Dev agents first, staging next, production last (for example, weeks 1-2, 3-4 and 5-6; size each wave from measured history, Step 8) | **Critical** |
| 53 | Validate after each migration wave | Verify host count, service count, and data flow in the target after each environment wave | **Critical** |
| 54 | Automate fleet-wide `oneagentctl` with config management | Use Ansible, Chef, Puppet, AWS SSM, or Azure Automation for large fleets | **Recommended** |
| 55 | Budget 540m CPU and 872Mi memory per node for Dynatrace overhead | OneAgent (100m/512Mi) + CSI Driver (440m/360Mi) per node; control plane adds 650m/320Mi per cluster | **Recommended** |
| 56 | Update IRSA (AWS), Managed Identity (Azure), or Workload Identity (GCP) to reference target | Cloud-specific K8s identity must point to the new tenant | **Critical** |

<a id="step-6-integrate"></a>
## 6. Step 6: Integrate — Cloud, Dashboards, and Workflows

*Source: S2S-06*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 57 | Recreate cloud provider connections in the target tenant | `monaco download` cannot export AWS, Azure, or K8s credentials; create new connections from the target (Latest Dynatrace Cloud Platform Monitoring first, classic integrations only as fallback) | **Critical** |
| 58 | Create the target's AWS connection | *"All AWS connection creation methods are powered by CloudFormation"* — deploy the stack the target generates in each account (classic fallback: IAM role trust policy with the target's external ID) | **Critical** |
| 59 | Create a new, dedicated service principal for the target's Azure connection | *"Do not share it across Dynatrace environments"*; and never leave a subscription on two connections — switch it per subscription | **Critical** |
| 60 | Create the GCP connection from the target and grant its Dynatrace principal impersonation on a service account with `roles/monitoring.viewer`, `roles/cloudasset.viewer` and `roles/browser` | No JSON key: the principal is per environment, so the source's grant does not carry over | **Critical** |
| 61 | Move cloud log ingest to the target | AWS: subscribe log groups to the Firehose streams of the target's connection (classic fallback: a new Lambda forwarder). Azure: Event Hubs ingest (classic forwarder: switch within 24 hours — older logs are rejected) | **Critical** |
| 62 | Update webhook URLs that reference source-tenant-specific endpoints | Verify custom webhooks accept traffic from the target tenant's IP range | **Critical** |
| 63 | Migrate dashboards via Monaco and audit for hardcoded entity IDs | Search dashboard JSON for `entityId(`, `HOST-`, `SERVICE-`, `PROCESS_GROUP-` patterns and replace with tag-based filters | **Critical** |
| 64 | Reassign dashboard ownership to a target tenant user or service account | Source user accounts may not exist in the target; set `owner` field to a valid target identity | **Critical** |
| 65 | Create new workflow service user (actor) in the target tenant | Source service users cannot be migrated; create new service user and set as workflow actor | **Critical** |
| 66 | Recreate Synthetic private locations in the target tenant | Private Synthetic locations are tenant-specific; update location references in all monitor configs | **Critical** |
| 67 | Use a classic API token (not OAuth) for Synthetic monitor migration | Synthetic monitors require classic token as of provider v1.88.0+ | **Critical** |
| 68 | Plan Extensions 2.0 separately | Monaco does not export extension installations; Terraform can install/activate (`dynatrace_hub_extension_active_version`) and configure (`dynatrace_hub_extension_v2_config`) Hub extensions — otherwise reinstall from Hub. Remote extensions run on an ActiveGate group; SQL extensions can alternatively run in Kubernetes via Dynatrace Operator — verify per extension | **Critical** |
| 69 | Standardize tag naming across cloud providers | Use consistent keys (`app`, `env`, `team`) regardless of AWS/Azure/GCP | **Recommended** |
| 70 | Verify every webhook integration (Teams, Slack, PagerDuty, ServiceNow, Jira) | Check each integration's URL and credential; many are unchanged, but none is guaranteed (see #62) | **Recommended** |

<a id="step-7-expand"></a>
## 7. Step 7: Expand — OpenPipeline, SLOs, and Alerting

*Source: S2S-07*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 71 | Deploy Grail buckets before OpenPipeline routing rules | OpenPipeline requires it: *"The bucket must exist before you assign records to it"*; the docs list a missing bucket among the reasons records end up in the default bucket (`default_logs`), not the intended one (S2S-07 §1) | **Critical** |
| 72 | Deploy in order: buckets → enrichment rules → OpenPipeline rules | This three-step sequence ensures data flows correctly from the first byte | **Critical** |
| 73 | Wait for K8s enrichment propagation before deploying routing rules | Enrichment rules typically take ~45 min to propagate on EKS; routing rules that depend on enriched attributes fail silently until propagation completes — data lands in `default_logs` | **Critical** |
| 74 | Add a CI/CD validation gate between enrichment and routing deploys | Query for the enriched field your routing matches on (e.g. `isNotNull(k8s.namespace.name)`) before applying routing rules; do not rely on `monaco deploy` alone (it does not wait for propagation) | **Recommended** |
| 75 | Use prefix naming for bucket consolidation | E.g., `us-east_app_logs`, `eu-west_app_logs` to prevent collisions when consolidating tenants | **Recommended** |
| 76 | Match retention policies exactly for regulated environments | Set to same days as source (e.g., 360 days for PCI); verify compliance requirements before cutover | **Critical** |
| 77 | Update bucket references in OpenPipeline routing rules | Routing rules from export contain source bucket names; replace with target bucket names | **Critical** |
| 78 | Rebuild SLOs without source-tenant entity IDs | Entity IDs change in the target tenant. Write each SLI as DQL (`dynatrace_platform_slo` or Monaco `slo-v2`) and scope it with a segment deployed to the target, not `dt.entity.service == "SERVICE-xxx"`; rewrite classic entity-selector SLOs rather than copying them (classic `dynatrace_slo_v2` targets: `tag(...)` filters, see S2S-07 §3 and SLO-05) | **Critical** |
| 79 | Shorten SLO timeframes while target history fills | The target tenant has no data from before cutover, so a 30-day SLO reads partial data for 30 days. Start with `timeframe_from = "now-7d"` on `dynatrace_platform_slo`, then move to the full window (S2S-07 §3) | **Critical** |
| 80 | Align SLO cutover with calendar boundaries | If using calendar-based SLOs, switch at the start of a month or quarter to avoid partial evaluation | **Recommended** |
| 81 | Port alerting profile severity and tag filters as-is | Ensure the referenced tags exist in the target tenant before deploying alerting profiles | **Critical** |
| 82 | Verify maintenance window timezone settings | Schedules are typed (once, daily, weekly or monthly), each with its own time zone; confirm schedules are correct after import | **Recommended** |
| 83 | Update maintenance window entity scopes | Source entity references in scope definitions must be remapped to target tenant entities | **Critical** |

<a id="step-8-enable"></a>
## 8. Step 8: Enable — Parallel Operation and Stakeholder Handover

*Source: S2S-08*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 84 | Keep the source readable through every wave's overlap | Historical data does not migrate; size each wave's overlap from measured history depth in the target (FAQ-25 §5) | **Critical** |
| 85 | Treat baseline timescales as estimates and measure them | In community practice: availability 2-3 days; response time and error rate 1-2 weeks; resource utilization 2-4 weeks — confirm per host with the FAQ-25 §5 history-depth query | **Critical** |
| 86 | Use phased parallel model to control cost | Each host reports to one tenant (OneAgent cannot dual-report), so agent cost does not double; overlap cost comes from integrations, synthetics and forwarders you point at both tenants, plus the per-wave window | **Critical** |
| 87 | Communicate to all personas | Application developers and external stakeholders: 2 weeks before cutover; service desk: 1 week before; SRE/platform team: throughout; executives: week 1, then weekly status | **Critical** |
| 88 | Communicate the SLO baseline gap to stakeholders | SLOs start at 0% in the target and accumulate data over 7-30 days depending on evaluation window | **Critical** |
| 89 | Warn about Dynatrace Intelligence false positives | Baselines relearn from the target's own data; expect noisier alerting for recently migrated hosts, and route it to a staging channel rather than disabling it | **Recommended** |
| 90 | Negotiate dual licensing with Dynatrace | Contact your account team to discuss temporary parallel licensing to reduce cost | **Recommended** |
| 91 | Configure SCIM provisioning for the target tenant | Set the Dynatrace SCIM base URL and secret token in your IdP; users and groups then sync automatically from the IdP (one-way), with no manual invitations | **Recommended** |
| 92 | Export problem history before decommission | Problem history cannot migrate; export critical incidents as documentation for post-mortem reference | **Recommended** |
| 93 | Keep a fallback local admin account | If SAML is misconfigured on day of cutover, local admin bypasses SSO | **Critical** |

> <sub>**Sources:** [access-scim (DT docs)](https://docs.dynatrace.com/latest/administer/identity-management/scim) — row 91: *"Users in your IdP will automatically be synchronized with Dynatrace, so there is no need to invite them manually"*, *"SCIM synchronization is one-way from the IdP to Dynatrace"*.</sub>

<a id="step-9-optimize"></a>
## 9. Step 9: Optimize — Cutover Validation and Decommission

*Source: S2S-09*

| # | Best Practice | Recommended Setting/Value | Priority |
|---|--------------|---------------------------|----------|
| 94 | Complete go/no-go checklist before cutover | Verify host count, service count, log volume, span volume, SLO evaluation, alerting coverage — all must match success criteria | **Critical** |
| 95 | Validate all data flows via DQL | Run `fetch logs, from:-1h \| summarize count()`, `fetch spans, from:-1h \| summarize count()`, and entity count queries to confirm parity | **Critical** |
| 96 | Verify enrichment tags are populating | Run `fetch logs, from:-1h \| filter isNotNull(<field your migrated rule sets>) \| summarize count()` and confirm count > 0 on the field your migrated rule sets — not `dt.security_context` alone, which host tags or at-source enrichment may already set | **Critical** |
| 97 | Run final `monaco download` → `monaco deploy` sync before cutover | Captures any configuration changes made since initial export | **Critical** |
| 98 | Get stakeholder sign-off | SRE, dev, security, management, and compliance each validate their domain: alerting, dashboards, IAM, SLO reporting, retention | **Critical** |
| 99 | Disable alerting in source tenant after cutover | Prevents duplicate alerts during the transition tail | **Critical** |
| 100 | Keep the source tenant readable after cutover (community practice: about 30 days) | Stop ingest (redirect agents and integrations, revoke ingest tokens); data stays queryable for its bucket retention. Do not deprovision until all stakeholders confirm | **Critical** |
| 101 | Rotate all credentials within 30 days of cutover | API tokens, OAuth clients, cloud provider keys — revoke any temporary migration credentials | **Critical** |
| 102 | Revoke all source tenant API tokens and deactivate OAuth clients | Prevents unauthorized access to the deprecated tenant | **Critical** |
| 103 | Remove SAML/SSO application from IdP for source tenant | Eliminates stale IdP configuration and prevents confusion | **Recommended** |
| 104 | Export final audit logs from source before decommission | Compliance requires audit trail retention; export before access is lost | **Critical** |
| 105 | Update all documentation | Replace source tenant URLs, API endpoints, and dashboard links in runbooks, CI/CD pipelines, and architecture diagrams | **Critical** |
| 106 | Tune Dynatrace Intelligence anomaly detection after the relearn window | Not during it — thresholds set against a half-learned baseline get baked in (FAQ-25 § 5). Route noise to a staging channel first, then tune what actually fired | **Critical** |
| 107 | Expand SLO timeframes to full duration after day 30 | Move `timeframe_from` from `now-7d` to the full window (e.g. `now-30d`) once 30 days of target data exist | **Recommended** |
| 108 | Consolidate redundant Synthetic monitors | If consolidating tenants, deduplicate monitors that tested the same endpoints from different tenants | **Optional** |
| 109 | Replace all remaining entity ID references | Post-migration cleanup ensures configuration is fully portable for future migrations | **Recommended** |
| 110 | Schedule credential rotation for cloud provider integrations | Rotate within 30 days of cutover for all AWS, Azure, and GCP integrations | **Recommended** |
| 111 | Conduct a lessons-learned review within 2 weeks of cutover | Capture planning gaps, tool issues, communication effectiveness, timeline accuracy | **Recommended** |
| 112 | Stop ingest into the source tenant after cutover | Redirect agents and integrations and revoke ingest tokens; historical data stays queryable for its bucket retention without active monitoring cost | **Critical** |

<a id="five-principles"></a>
## The Five Principles of S2S Migration

1. **Export early, validate often** — do not wait for cutover to discover missing config
2. **Tags over entity IDs** — make all configuration portable before migration
3. **Parallel is not optional** — historical data does not migrate; size the overlap from measured history (Step 8)
4. **IAM last** — deploy the resources first, then lock them down with policies
5. **Communicate relentlessly** — migration is as much about people as technology

## Summary

This notebook contains **112 best practices** across 9 migration steps. The breakdown by priority:

| Priority | Count | Guidance |
|----------|-------|----------|
| **Critical** | 84 | Must implement. Skipping any of these risks data loss, access failures, or migration rollback. |
| **Recommended** | 27 | Implement unless there is a documented reason not to. These reduce risk and cost. |
| **Optional** | 1 | Implement if resources allow. These improve efficiency but are not blockers. |

Use the 9-step framework table and the 11-step Order of Operations table at the top of this notebook to track progress and govern execution sequence. Each step's best practices align to the corresponding S2S notebook (S2S-01 through S2S-10) for full context and worked examples.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
