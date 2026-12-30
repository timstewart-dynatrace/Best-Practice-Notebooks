# M2S-99: Best Practice Summary

> **Series:** M2S — Managed to SaaS Migration | **Notebook:** 99 | **Created:** March 2026 | **Last Updated:** 12/30/2026

An actionable reference of every best practice extracted from the M2S Managed-to-SaaS Migration series (notebooks 01–09). Each practice names a concrete setting or action, its priority, and its step. Treat them as recommended starting settings and adjust them to your environment.

## The 9-Step Migration Framework

The M2S series follows a structured, step-based approach to Managed-to-SaaS migration:

| Step | Name | Focus |
|------|------|-------|
| 1 | **Discover** | Understand SaaS Differences |
| 2 | **Strategize** | Define Your Migration Approach |
| 3 | **Design** | Create Target Architecture |
| 4 | **Prepare** | Readiness and Pre-Migration |
| 5 | **Execute** | Migrate Configuration and Agents |
| 6 | **Integrate** | Reconnect Integrations |
| 7 | **Enable** | User Enablement and Communication |
| 8 | **Expand** | Adopt New SaaS Capabilities |
| 9 | **Optimize** | Validate, Optimize, and Decommission |

> **OneAgent Attribute Enrichment (1.333+):** OneAgent can enrich all telemetry (metrics, spans, logs, events) with primary fields (`dt.security_context`, `dt.cost.costcenter`) and primary tags (`primary_tags.environment`, `primary_tags.team`) at the source. Enriching at the source needs no additional configuration in Dynatrace, and primary tags and fields are the foundation for OpenPipeline routing, bucket assignment, and Grail permissions. Configure via the installer's `--set-host-tag` parameter at install time, or `oneagentctl --set-host-tag` on existing installations. See [docs](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-attribute-enrichment).

## The 11-Step Order of Operations (Upgrade Phase)

Within the upgrade phase, follow this precise execution order:

| # | Operation | Description |
|---|-----------|-------------|
| 1 | **Assess** | Inventory current environment |
| 2 | **Provision** | SaaS tenant and access (SSO) |
| 3 | **Install** | New ActiveGates in parallel with old ActiveGates |
| 4 | **Migrate** | Configuration and integrations |
| 5 | **Rebuild** | Dashboards, zones, alerts |
| 6 | **Redirect** | OneAgents to SaaS |
| 7 | **Reconnect** | Integrations and extensions |
| 8 | **Migrate** | Any remaining configuration and integrations |
| 9 | **Validate** | Data flow and performance |
| 10 | **Cutover** | Full switch to SaaS |
| 11 | **Decommission** | Managed environment |

---

## Table of Contents

1. [Step 1: Discover — Understand SaaS Differences](#step-1-discover)
2. [Step 2: Strategize — Define Your Migration Approach](#step-2-strategize)
3. [Step 3: Design — Create Target Architecture](#step-3-design)
4. [Step 4: Prepare — Readiness and Pre-Migration](#step-4-prepare)
5. [Step 5: Execute — Migrate Configuration and Agents](#step-5-execute)
6. [Step 6: Integrate — Reconnect Integrations](#step-6-integrate)
7. [Step 7: Enable — User Enablement and Communication](#step-7-enable)
8. [Step 8: Expand — Adopt New SaaS Capabilities](#step-8-expand)
9. [Step 9: Optimize — Validate, Optimize, and Decommission](#step-9-optimize)

---

<a id="step-1-discover"></a>
## 1. Step 1: Discover — Understand SaaS Differences

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Complete entity discovery before strategy | Run Entities API v2 inventory: `type(HOST)`, `type(SERVICE)`, `type(APPLICATION)`, `type(SYNTHETIC_TEST)` (browser monitors), `type(HTTP_CHECK)` (HTTP monitors), `type(MULTIPROTOCOL_MONITOR)` (network availability monitors). Document counts in a spreadsheet before any other planning work. | Critical |
| Plan for historic data loss | Historic metrics, logs, traces, problems, and session data **cannot be migrated**. Export critical reports before shutdown. Run dual environments to build SaaS baselines. | Critical |
| Plan tenant sizing against the host guideline | In community practice, a single environment is planned at roughly **25,000 hosts** of typical load (no Dynatrace page states this figure) — verify current thresholds with your Dynatrace account team. The enforced ceiling is your licensed **host-unit quota**, a separate metric. Split into multiple environments when consolidating Managed clusters would exceed that planning figure. | Recommended |
| Align Managed and SaaS versions | There is **no fixed minimum Managed version** for the SaaS Upgrade Assistant — align the Managed cluster to the **same major version** as the target SaaS tenant rather than targeting a specific floor. | Critical |
| Use SaaS Upgrade Assistant for most migrations | Install the app on the target SaaS tenant. Assign `upgrade-assistant:environments:write` IAM policy to migration users. The SaaS Upgrade Assistant is the recommended tool for the majority of migrations. | Recommended |
| Check the tool before consolidating tenants | The [SaaS Upgrade Assistant (DT docs)](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview) pages describe importing one Managed environment's configuration and say nothing about consolidating several, or about **identical configuration names** across them. In community practice, teams consolidating environments whose configurations share names prefer a tool where they control the names (Monaco or Terraform, M2S-95); if you use the Upgrade Assistant, check the failed-row list in its deploy results before committing to it. | Recommended |

<a id="step-2-strategize"></a>
## 2. Step 2: Strategize — Define Your Migration Approach

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Choose migration approach by environment size | <500 hosts: Big Bang. 500–2,000 hosts: Phased by environment. >2,000 hosts or complex integrations: Phased by region/application. | Critical |
| Define measurable success criteria | Set targets: 100% host coverage, 100% service discovery, <15 min data gaps, 100% alert delivery, 100% dashboard availability, 100% integration success. | Critical |
| Budget time for the manual remainder | Most configuration moves through the Upgrade Assistant; the small remainder (credentials, webhooks, custom scripts) takes most of the manual effort. "90/10" is community shorthand, not a documented ratio — the app's review screen gives your real split. | Recommended |
| Engage Dynatrace Professional Services early | Involve account team and PS during the Strategize phase, not during execution. Early engagement prevents avoidable rework. | Recommended |
| Choose one migration tool | Pick **one** primary tool: SaaS Upgrade Assistant (recommended), Monaco, Terraform, or Settings API. Don't let two tools write the same configuration in one window. The rule is one writer per configuration schema per migration window; sequencing tools with an explicit ownership handoff is safe. For the Terraform path and the handoff pattern, see M2S-95. | Critical |

<a id="step-3-design"></a>
## 3. Step 3: Design — Create Target Architecture

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Open outbound 443 to SaaS endpoints | Allow HTTPS (port **443**) from all monitored hosts and ActiveGates to `{tenant-id}.live.dynatrace.com` and `{tenant-id}.apps.dynatrace.com`. | Critical |
| Use ActiveGate routing for restricted networks | If hosts cannot reach the internet directly, deploy Environment ActiveGates. OneAgents connect to AG on port **9999**; AG connects outbound on **443**. | Critical |
| Have every network zone in SaaS before migrating | The Upgrade Assistant can import network zones (its Hub listing names them); confirm they arrived, create missing ones via Settings or the Settings API (`builtin:networkzones.zones`), then assign the new ActiveGates. | Critical |
| Deploy minimum 2 ActiveGates per network zone | Provides high availability within each zone. OneAgent auto-discovers available AGs. | Recommended |
| Configure SAML SSO with full message signing | IdP must sign the **entire SAML message**, not just the assertion. Microsoft Entra signs only the assertion by default for most gallery applications — set **Sign SAML response and assertion** on the Dynatrace enterprise app. Failure causes authentication errors. | Critical |
| Confirm data residency region at provisioning | Select the region during tenant provisioning, from the AWS, Azure and Google Cloud regions on the data-security-controls page. **Treat it as permanent**: moving regions means a new tenant and another migration. | Critical |
| Enforce TLS 1.2+ for all traffic | Dynatrace SaaS enforces TLS 1.2 minimum. Verify no legacy TLS 1.0/1.1 configurations on proxies or load balancers. | Critical |
| Ensure DNS resolves SaaS domains | Verify DNS resolution for `{tenant-id}.live.dynatrace.com`, `{tenant-id}.apps.dynatrace.com`, and `*.dynatrace.com`. | Critical |
| Match network zones to physical topology | Name zones by datacenter or region (e.g., `datacenter-east`, `aws-us-east-1`). Define alternative zones for failover. | Recommended |
| Size ActiveGates by host count | Up to 500 hosts: **2 CPU / 4 GB RAM / 20 GB disk**. 500–1,500: **4 CPU / 8 GB / 40 GB**. 1,500–5,000: **8 CPU / 16 GB / 80 GB**. >5,000: scale horizontally with multiple AGs. | Recommended |

> <sub>**Sources:** [Certificate signing options (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/certificate-signing-options) — *"Sign SAML assertion. This default option is set for most of the gallery applications."*</sub>

<a id="step-4-prepare"></a>
## 4. Step 4: Prepare — Readiness and Pre-Migration

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Align the Managed version before upgrading | The SaaS Upgrade Assistant has **no fixed minimum Managed version** — align the Managed cluster to the **same major version** as the target SaaS tenant rather than a specific floor. Upgrade the Managed cluster first if the versions differ. | Critical |
| Coordinate dual licensing | Work with Dynatrace account team to arrange temporary overlap licensing for the period both Managed and SaaS run simultaneously. | Critical |
| Deploy new SaaS ActiveGates in parallel | Install new SaaS-connected AGs alongside existing Managed AGs **before** migrating OneAgents. Validates connectivity without impacting monitored hosts. | Critical |
| Install SaaS Upgrade Assistant | Install the app on the target SaaS tenant, then export the configuration archive from the Managed Cluster Management Console and upload it to the app (the app does not connect to the Managed cluster). Confirm all required permissions are in place. | Critical |
| Announce configuration freeze | Notify all teams that no configuration changes should be made to the Managed environment during the migration window. Document the freeze start and end dates. | Recommended |
| Test rollback procedure | Document the Managed server URL, environment ID and tenant token. Rollback: `oneagentctl --set-server=<managed-url> --set-tenant=<managed-env-id> --set-tenant-token=<token> --restart-service`. Test on one host before bulk migration. | Critical |
| Test connectivity before migration | Run `curl -v https://{tenant-id}.live.dynatrace.com/api/v1/time` from monitored hosts and ActiveGate servers before scheduling the migration window. | Critical |
| Verify OneAgent versions are within support window | OneAgent support window is **9 months (Standard) / 12 months (Enterprise)**. Check oldest deployed versions before migration. Upgrade outdated agents first. SaaS 1.347 (staged tenant rollout) **rejects** OneAgent 1.241 and earlier — those hosts stop reporting, not just fall out of support. Managed 1.348 rejects the same versions, so on a source cluster at 1.348 or later find them from deployment records, not from the cluster (M2S-01). | Recommended |

<a id="step-5-execute"></a>
## 5. Step 5: Execute — Migrate Configuration and Agents

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Migrate configurations BEFORE redirecting OneAgents | Deploy foundational settings (management zones, tags, service detection rules) to SaaS before any agents start reporting. | Critical |
| Follow the 4-wave deployment order | **Wave 1:** Management zones, auto-tagging rules, host groups. **Wave 2:** Service detection, request attributes, deep monitoring, plus the settings on the documented manual-migration list (such as merged services and key requests), re-created by hand. **Wave 3:** Alerting profiles, anomaly detection, SLOs, maintenance windows. **Wave 4:** Dashboards, calculated metrics, remaining configurations. | Critical |
| Use `oneagentctl` to reconfigure (not reinstall) | Run one call: `oneagentctl --set-server="https://{tenant}.live.dynatrace.com:443/communication" --set-tenant={tenant} --set-tenant-token={token} --restart-service`. Omitting `--set-tenant` leaves the agent on its Managed environment ID. Preserves the installation and host metadata; entity IDs are re-minted. | Critical |
| Restart application processes after migration | Full-stack monitoring requires process restarts—Java, .NET, Node.js, PHP all inject instrumentation at process startup. Without restart: host metrics flow but **no distributed tracing, no service detection, no code-level visibility**. | Critical |
| Migrate non-production first, then production | Validate data flow on non-prod hosts before touching production. Apply lessons learned to each subsequent wave. | Critical |
| Download deploy result CSVs for audit | After each wave, download the deployment result CSV from SaaS Upgrade Assistant. Archive these for compliance and troubleshooting. | Recommended |
| Use SaaS Upgrade Assistant selective import | Deploy configuration types incrementally using Smart Selective Import. Smart dependency management auto-adds required configs. | Recommended |
| Preview all changes before deploying | Use the SaaS Upgrade Assistant **Preview Changes** feature to verify edits. The app retains original values for rollback reference. | Recommended |
| Manually recreate Credentials Vault entries | Cannot be exported. Re-enter all credentials (cloud platform integrations, extension credentials) directly in SaaS. | Critical |
| Generate new API tokens in SaaS | Managed tokens do not work in SaaS. Create new tokens with **minimal required scopes** for each use case. | Critical |
| Use Ansible/automation for bulk reconfiguration | For large environments, use configuration management (Ansible, Puppet, Chef) to execute `oneagentctl` commands and rolling application restarts across all hosts. | Recommended |

<a id="step-6-integrate"></a>
## 6. Step 6: Integrate — Reconnect Integrations

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Recreate webhooks with SaaS URLs | Endpoint URLs change for SaaS. Create new Slack, Teams, PagerDuty, ServiceNow, and custom webhook integrations with SaaS URLs. | Critical |
| Update all API base URLs | Change from `{managed-url}/e/{env-id}` to `{tenant}.live.dynatrace.com`. Update tokens in all CI/CD pipelines and automation scripts. | Critical |
| Test alert delivery end-to-end | Trigger a test alert and confirm delivery through every notification channel (email, Slack, Teams, PagerDuty, ServiceNow). | Critical |
| Recreate synthetic private locations | Deploy new Synthetic ActiveGates in SaaS. Private locations are infrastructure-specific and do not transfer. | Recommended |
| Update CI/CD pipelines | Replace Managed API endpoints and tokens in all deployment pipelines, quality gates, and automated testing integrations. | Critical |
| Deploy dedicated AGs for Extensions 2.0 | Plan **host-based** ActiveGates for remote extensions (SQL extensions can also run on Kubernetes through the Dynatrace Operator). Deploy a separate AG group for extension execution. | Recommended |
| Remove hardcoded entity IDs from dashboards | Before importing dashboards, replace hardcoded entity IDs with entity selectors. Update management zone IDs and dashboard owners. | Recommended |

<a id="step-7-enable"></a>
## 7. Step 7: Enable — User Enablement and Communication

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Communicate migration to all users | Send advance notice with migration timeline, expected impacts, new login URLs, and support channels. Communicate before, during, and after each migration wave. | Critical |
| Deliver persona-based training | Tailor training by role: SREs get DQL and alerting, developers get distributed tracing and code-level visibility, managers get dashboards and reporting. | Recommended |
| Update all documentation | Replace Managed URLs, procedures, and screenshots with SaaS equivalents in runbooks, architecture diagrams, onboarding guides, and disaster recovery plans. | Critical |
| Establish support channels | Create dedicated Slack/Teams channels for migration questions. Designate migration champions in each application team. | Recommended |
| Map Managed roles to SaaS IAM policies | Cluster admin > Account admin. Environment admin > Admin User (environment-level binding). Monitor user > Standard User + data read policy. Custom roles > Custom IAM policies. | Critical |
| Replace LDAP with SAML | Dynatrace documents SAML 2.0 federation for SaaS sign-in. Migrate LDAP users to SAML 2.0 SSO through your IdP. | Critical |
| Sign the entire SAML message | Dynatrace rejects assertion-only signatures with `400 Bad Request`. Microsoft Entra signs only the assertion by default for most gallery applications — set *Sign SAML response and assertion*. | Critical |
| Filter SAML group claims to Dynatrace groups only | Azure Entra limit: **150 groups** per user in SAML claim. Filter to Dynatrace-related groups to stay under the limit. | Recommended |

> <sub>**Sources:** [Group claims (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims) — *"The number of groups emitted in a token is limited to 150 for SAML assertions and 200 for JWT, including nested groups."*</sub>

<a id="step-8-expand"></a>
## 8. Step 8: Expand — Adopt New SaaS Capabilities

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Adopt Grail for unified querying | Replace ad-hoc USQL queries with Notebook-based DQL analysis. Grail provides a unified data lakehouse for logs, metrics, traces, events, and entities. | Recommended |
| Configure OpenPipeline for log masking | Configure log processing rules in OpenPipeline to redact PII (SSNs, credit card numbers, email addresses) before storage. | Recommended |
| Enable PII masking at capture | Enable masking on request attributes that capture user input, account numbers, or personal data, and configure session replay masking for RUM. OpenPipeline masking (DPL, not regex — FAQ-15) covers the other ingest channels. | Critical |
| Implement Workflows for automation | Replace Managed problem notifications with SaaS Workflow triggers + HTTP Request actions. Recreate custom webhook logic as workflow steps. | Recommended |
| Right-size data retention for cost optimization | Configure Grail bucket retention by data type. Logs: set retention based on compliance needs. Metrics: 15 months included in Grail, extensible to 10 years at extra cost (FAQ-11). Use `bucket:` targeting in queries to limit scan scope. | Recommended |
| Explore Dynatrace Assist for AI-assisted analysis | Enable Dynatrace Assist for natural language querying and root cause analysis. | Optional |

<a id="step-9-optimize"></a>
## 9. Step 9: Optimize — Validate, Optimize, and Decommission

| Practice | Recommended Setting/Value | Priority |
|----------|--------------------------|----------|
| Allow for the baseline relearn window | In community practice: availability ~2–3 days, response time and error rate ~1–2 weeks, resource usage and traffic ~2–4 weeks. Measure each host's history depth with the FAQ-25 § 5 query instead of guessing. Do not disable alerting. | Critical |
| Tune alert thresholds after the baseline period | Not during it — thresholds set against a half-learned baseline get baked in. Then: tune noisy detectors, set a Minimum duration on notifying workflows, and fix missing alerts. | Recommended |
| Compare entity counts against inventory | Run `fetch dt.entity.host, from:-24h \| summarize count()` (services and process groups the same way; applications via `smartscapeNodes "FRONTEND", from:-24h \| filter frontend.type == "web"`, synthetic monitors via `smartscapeNodes {"BROWSER_MONITOR", "HTTP_MONITOR", "NETWORK_AVAILABILITY_MONITOR"}, from:-7d`, as in M2S-09 § 1.1). Without `from:`, only entities seen in the last 2 hours are counted. Counts must match the planning-phase inventory. | Critical |
| Verify metrics flow with no gaps >15 minutes | Run `timeseries avg(dt.host.cpu.usage), from:-1h, to:-5m, by:{dt.entity.host}` (`to:-5m` leaves out the minutes still being filled, which read as null on healthy hosts). Any host without a `paasVendorType` that is missing from the result, or has null buckets, has a data gap. PaaS hosts (for example AWS ECS Fargate) report no `dt.host.cpu.usage`, so they never appear in this query. | Critical |
| Validate log ingestion is continuous | Run `fetch logs, from:-1h, to:-5m \| makeTimeseries c = count(default: 0), interval: 5m` and confirm no interval is 0 (a `summarize … by:{bin()}` result leaves empty intervals out, so it never shows a gap). | Critical |
| Confirm distributed traces are flowing | Run `fetch spans, from:-1h, to:-5m \| makeTimeseries c = count(default: 0), interval: 5m, time: start_time` and check for 0 intervals. Zero spans after agent migration means application processes need restart. | Critical |
| Get stakeholder sign-off | Obtain written approval from: Platform Team Lead, Security Team, Application Teams, Operations Team, Executive Sponsor. | Critical |
| Keep Managed running 2–4 weeks post-migration | Maintain access for historical reference and comparison. Decommission only after full validation period. | Recommended |
| Archive migration artifacts before decommission | Save SaaS Upgrade Assistant deploy result CSVs, entity inventory spreadsheets, and configuration mapping documents before decommissioning Managed. | Recommended |
| Validate all dashboard tiles show data | Open every migrated dashboard. Tiles with "No data" indicate missing entity mappings or incorrect management zone IDs. | Recommended |
| Set API token expiration dates | Set expiration on all tokens. Store in secrets management (HashiCorp Vault, AWS Secrets Manager). Rotate regularly. | Recommended |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
