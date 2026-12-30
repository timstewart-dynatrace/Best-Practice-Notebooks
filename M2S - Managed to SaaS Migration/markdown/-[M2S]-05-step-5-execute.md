# M2S-05: Step 5 — Execute: Migrate Configuration and Agents

> **Series:** M2S — Managed to SaaS Migration | **Notebook:** 5 of 9 | **Phase:** Upgrade | **Step:** Execute | **Created:** March 2026 | **Last Updated:** 12/30/2026

With your SaaS environment prepared, it is time to execute the migration. This step covers deploying configurations via the SaaS Upgrade Assistant in dependency-ordered waves, redirecting OneAgents from Managed to SaaS, and validating data flow after each wave. By the end of this step, all hosts and services will be reporting to your SaaS tenant.

> **M2S Migration Journey — 3 Phases / 9 Steps**
>
> **Plan:** 1. Discover | 2. Strategize | 3. Design
>
> **Upgrade:** 4. Prepare | **5. Execute** | 6. Integrate
>
> **Run:** 7. Enable | 8. Expand | 9. Optimize

---

## Table of Contents

1. [Configuration Migration Strategy](#configuration-migration-strategy)
2. [Configuration Wave Deployment](#configuration-wave-deployment)
3. [Manual Configuration Items](#manual-configuration-items)
4. [OneAgent Migration](#oneagent-migration)
5. [Migration Wave Execution](#migration-wave-execution)
6. [SaaS Upgrade Assistant Deploy Results](#saas-upgrade-assistant-deploy-results)
7. [Step Completion Checklist](#step-completion-checklist)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Steps 1-4 Complete** | Discovery, strategy, design, and preparation all finished |
| **SaaS Tenant** | Provisioned with Grail enabled and SaaS Upgrade Assistant installed |
| **ActiveGates Deployed** | SaaS-connected ActiveGates operational in all network zones (Step 4) |
| **Network Connectivity** | Firewall rules in place for OneAgent-to-SaaS or OneAgent-to-ActiveGate communication |
| **Configuration Archive** | Exported from Managed Cluster Management Console |
| **API Tokens** | SaaS tokens with `settings.write`, `entities.read`, `logs.read`, `metrics.read` scopes |
| **Change Windows** | Approved change windows for non-production and production waves |
| **Permissions** | To run the DQL cells on the SaaS tenant: `storage:entities:read`, `storage:metrics:read`, `storage:spans:read`, `storage:logs:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

> **Order of Operations — You Are Here**
>
> This notebook covers operations **4-6** of the 11-step Order of Operations (see **M2S-02: Step 2 — Strategize**) defined in Step 2:
>
> | # | Operation | Status |
> |---|-----------|--------|
> | 1 | Assess — Inventory current environment | Step 1: Discover ✅ |
> | 2 | Provision — SaaS tenant and access (SSO) | Step 4: Prepare ✅ |
> | 3 | Install — New ActiveGates in parallel | Step 4: Prepare ✅ |
> | **4** | **Migrate — Configuration and integrations** | **This notebook** |
> | **5** | **Rebuild — Dashboards, zones, alerts** | **This notebook** |
> | **6** | **Redirect — OneAgents to SaaS** | **This notebook** |
> | 7 | Reconnect — Integrations and extensions | Step 6: Integrate |
> | 8 | Migrate — Remaining config and integrations | Step 6: Integrate |
> | 9 | Validate — Data flow and performance | Step 9: Optimize |
> | 10 | Cutover — Full switch to SaaS | Step 9: Optimize |
> | 11 | Decommission — Managed environment | Step 9: Optimize |

![Configuration Migration](images/05-config-migration.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Phase | Action | Tool |
|-------|--------|------|
| Export | Download configuration archive | Managed CMC |
| Upload | Import archive to SaaS | SaaS Upgrade Assistant |
| Review | Inspect and fix incompatible items | SaaS Upgrade Assistant |
| Deploy | Push configurations in waves | SaaS Upgrade Assistant |
| Validate | Verify deployment results | Deploy result CSV |
For environments where SVG doesn't render
-->

<a id="configuration-migration-strategy"></a>

## 1. Configuration Migration Strategy

Configurations must be migrated **before** redirecting OneAgents. When agents start reporting to SaaS, they need to find the correct service detection rules, tagging rules, and monitoring settings already in place. Without this, you lose visibility during the transition.

### Migration Order Principle

**Configurations first → OneAgents second → validation after each.**

### SaaS Upgrade Assistant Workflow

1. **Export** — Download the configuration archive from Managed Cluster Management Console
2. **Upload** — Import the archive into the SaaS Upgrade Assistant on your target tenant
3. **Review** — The assistant groups configurations by type and flags incompatible items
4. **Edit** — Fix failed or incompatible configurations individually or in bulk
5. **Deploy** — Use Smart Selective Import to push configurations in dependency-ordered waves
6. **Track** — Download the deploy result CSV after each wave

### Smart Selective Import

The SaaS Upgrade Assistant supports **Smart Selective Import**, which allows you to deploy configurations incrementally rather than all at once. This is critical for a controlled migration:

| Feature | Benefit |
|---------|----------|
| **Dependency awareness** | Automatically identifies prerequisite configurations |
| **Incremental deployment** | Deploy one configuration type at a time |
| **Preview before deploy** | Review every change before it takes effect |
| **Deploy troubleshooting** | Marks failed and skipped configurations, with error messages to fix them |
| **Rollback visibility** | CSV reports show exactly what was deployed |

> **Important:** When you edit a configuration in the SaaS Upgrade Assistant, preview the change before you deploy it. The preview shows your edit. The documentation does not describe a comparison against what already exists in your SaaS tenant.

> <sub>**Sources:** [SaaS Upgrade Assistant (DT docs)](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview) — *"Troubleshoot failed and skipped configurations with ease thanks to error messages"*, *"leverage preview changes to make sure the update is correct"*.</sub>

<a id="configuration-wave-deployment"></a>

## 2. Configuration Wave Deployment

Deploy configurations in four waves, ordered by dependency. Each wave builds on the previous one.

### Wave Deployment Order

| Wave | Configurations | Rationale |
|------|---------------|------------|
| **Wave 1** | Management zones, auto-tagging rules, host groups | Foundation — everything else depends on these for scoping and targeting |
| **Wave 2** | Service detection rules, request attributes, deep monitoring settings | Instrumentation — must be in place before agents report so services are detected correctly |
| **Wave 3** | Alerting profiles, anomaly detection, SLOs, maintenance windows | Monitoring — needs entities present to validate thresholds and baselines |
| **Wave 4** | Dashboards, calculated metrics, remaining configurations | Visualization — needs data flowing to populate charts and tiles |

### Wave 1: Foundation

Deploy first because all other configurations reference management zones and tags:

| Configuration Type | Why First |
|--------------------|----------|
| Management zones | Scope alerting, dashboards, and access |
| Auto-tagging rules | Tag entities as they appear — must be ready before agents report |
| Host groups | Group hosts for configuration targeting |

### Wave 2: Instrumentation

Deploy before OneAgents migrate so services are detected with the correct naming and grouping:

| Configuration Type | Why Second |
|--------------------|----------|
| Service detection rules | Custom service naming and merging must match Managed behavior |
| Request attributes | Capture rules for request metadata used in filtering and analysis |
| Deep monitoring settings | Code-level visibility settings (exception rules, method sensors) |
| Data privacy settings | Masking rules must be active before data flows |
| Settings on the manual-migration list | The SaaS Upgrade Assistant does not deploy *Merged services*, *Request naming order*, *Custom service rules order*, *Key requests and their references*, or four server-side deep monitoring settings (real-time updates to Java and PHP services, exclude noisy exceptions, exclude incoming web request URLs, capture SQL bind variables). Re-create them by hand in this wave |

> <sub>**Sources:** [Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration) — *"To ensure a complete configuration migration, you need to check and manually migrate the additional settings listed below."*</sub>

### Wave 3: Monitoring

Deploy after at least some entities exist in SaaS so the system can validate references:

| Configuration Type | Why Third |
|--------------------|----------|
| Alerting profiles | Filter and route alerts to the correct channels |
| Anomaly detection | Custom thresholds and sensitivity settings |
| SLOs | Service Level Objectives referencing services and management zones |
| Maintenance windows | Prevent false alerts during migration activity |

### Wave 4: Visualization

Deploy last because dashboards and calculated metrics need data to be meaningful:

| Configuration Type | Why Last |
|--------------------|----------|
| Classic dashboards | Need entities and data to populate tiles |
| Calculated metrics | Derive from incoming data — no value without data flow |
| Remaining configurations | Application detection, RUM settings, etc. |

> **After each wave:** Download the deploy result CSV, review failures, fix or document exclusions with justification, then proceed to the next wave.

### Entity-Level Configuration Timing

> **Important:** Some entity-level configurations can ONLY be migrated AFTER OneAgents are redirected, because they depend on entities that do not yet exist in the SaaS tenant. Examples: custom settings associated with a specific host or service entity.

| Config Type | When to Migrate | Why |
|------------|----------------|-----|
| **Environment-level** (management zones, tags, alerting) | BEFORE OneAgent redirect | Independent of entities |
| **Service detection, request attributes** | BEFORE OneAgent redirect | Must be in place when services appear |
| **Entity-level custom settings** | AFTER OneAgent redirect | Entity must exist in SaaS first |
| **Deep monitoring, container rules** | BEFORE OneAgent redirect | Needed for correct instrumentation |
| **Grail bucket routing & retention** (OpenPipeline Storage stage) | BEFORE high-volume log-source redirect | Records cannot be moved between buckets after ingest; a bucket's name and class (live/historic) are fixed at creation, while retention and the query-billing model can be changed later |

Also note:
- **Process restarts are needed for full-stack mode** — for services to appear in the new SaaS tenant
- **Process restarts are also needed for infra-only mode** — for Application Security vulnerability detection and JMX metrics
- **Minimize delta** with recent configuration changes — this is why the configuration freeze (Step 4) is critical

> **Log-heavy migration — decide bucket strategy before logs flow.** Grail bucket layout, retention, and query-billing model are among the most consequential decisions in a log-driven migration, and most of it is **irreversible after first ingest**: records cannot be moved between buckets, and a bucket's name and class (live/historic) are fixed at creation, while retention and the query-billing model can be changed later. Route logs to the right buckets via the OpenPipeline **Storage** stage on the SaaS tenant *before* redirecting high-volume log sources — otherwise everything lands in `default_logs` and cannot be re-bucketed later. See **ORGNZ-03: Bucket Strategy and Design** and **OPLOGS-04: Buckets & Data Governance** for the full bucket/retention design, and confirm bucket routing is in place as part of Step 4 (Prepare).

<a id="manual-configuration-items"></a>

## 3. Manual Configuration Items

The SaaS Upgrade Assistant handles most configurations, but some items require manual recreation due to security constraints or architectural differences.

### Items Requiring Manual Recreation

| Item | Action | Priority |
|------|--------|----------|
| **Credentials Vault** | Re-enter all credentials in SaaS Credentials Vault — secrets cannot be exported | Before Wave 3 (integrations need credentials) |
| **API tokens** | Generate new tokens with minimal required scopes | Before OneAgent migration |
| **Webhook endpoints** | Create new notification integrations with SaaS-appropriate URLs | Before Wave 3 (alerting needs endpoints) |
| **Synthetic private locations** | Deploy new Synthetic ActiveGates in SaaS, recreate locations | After ActiveGate deployment |
| **Network zones** | Already created in Step 4 (Prepare) — verify they match Managed topology | Verify before OneAgent migration |
| **Custom extensions (1.0)** | Rebuild as Extensions 2.0 — EF1 reached end of support on 2025-03-31 (JMX and PMI EF1 extensions: July 1, 2027) | Plan separately (may be post-migration) |
| **Plugin-based integrations** | Migrate to Extensions 2.0 or ActiveGate extensions | Plan separately |

> <sub>**Sources:** [OneAgent end-of-support news (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/oneagent) — *"2025-03-31 End of support"*: *"Dynatrace Extension Framework 1.0"*; *"JMX and PMI EF1.0 will reach End of Support on July 1, 2027."*</sub>

### Credentials Vault Checklist

For each credential in Managed, recreate in SaaS:

| Credential Type | Examples | Notes |
|----------------|----------|-------|
| **Username/password** | Database monitoring, SNMP | Must be re-entered manually |
| **Token/key** | Third-party integration API keys | Generate new keys if possible |
| **Certificate** | mTLS, client certificates | Upload new certificates |

### API Token Strategy

Create purpose-specific tokens in SaaS with minimal scopes:

| Token Purpose | Required Scopes |
|---------------|----------------|
| OneAgent installation | `InstallerDownload` |
| Configuration API | `settings.read`, `settings.write` |
| Entity queries | `entities.read` |
| Metrics/logs queries | `metrics.read`, `logs.read` |
| AutomationEngine (Workflows) | OAuth client scopes `automation:workflows:read`, `automation:workflows:write` (not a classic API-token scope) |

> **Important:** Never reuse Managed API tokens. Generate fresh tokens in SaaS with the principle of least privilege.

![Agent Migration Sequence](images/05-agent-migration-sequence.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Action | Result |
|------|--------|--------|
| 1 | Deploy Environment ActiveGate (if needed) | Verify connectivity to SaaS |
| 2 | Migrate non-production hosts first | `oneagentctl --set-server`, `--set-tenant`, `--set-tenant-token` |
| 3 | Validate data flow | DQL checks for hosts, services, metrics |
| 4 | Migrate production in a maintenance window | Same process as non-production |
| 5 | Final validation | Stakeholder sign-off |
For environments where SVG doesn't render
-->

<a id="oneagent-migration"></a>

## 4. OneAgent Migration

Once configurations are deployed, redirect OneAgents from Managed to SaaS. The Managed upgrade guide lists four migration methods and marks remote bulk migration as recommended — choose based on your requirements.

### Migration Methods

| Method | Command | Use When |
|--------|---------|----------|
| **Remote bulk migration (recommended)** | Remote configuration management, triggered from Deployment Status on the Managed environment | Many hosts: changes the communication settings centrally; the change still runs on each host |
| **Local reconfigure** | `oneagentctl --set-server` + `--set-tenant` + `--set-tenant-token` + `--restart-service` | Single hosts, or where remote configuration management isn't available — keeps the existing OneAgent install, its host ID source and host tags; minimal downtime |
| **OneAgent deployment orchestration** | Your orchestration tooling | Where agents are already deployed by orchestration |
| **Reinstall** | Uninstall Managed agent, install SaaS agent | Clean start needed — resets all agent state |

None of these is dual reporting. **A host cannot report to Managed and SaaS at the same time** — so "run both in parallel until we trust the new tenant" is not an option to weigh. See [Zero-Gap Requirements](#zero-gap-requirements) below for what to do instead.

> **"Keeps the host install" is not "keeps the entity ID."** Reconfiguring preserves the agent — its installation, host ID source and host tags — so the SaaS tenant recognizes the machine consistently from the first heartbeat. It does **not** carry the classic `HOST-…` entity ID across. Entity IDs are environment-scoped, and the SaaS tenant mints new ones for every entity it discovers. Anything referencing an entity ID — dashboard tiles, SLO definitions, alerting filters, workflow actions — needs remapping; the SaaS Upgrade Assistant handles this for the configuration types it supports, and a configuration that still points at an entity that was not migrated fails with a *Given entity ID not found* issue (see [Deploy Results](#saas-upgrade-assistant-deploy-results)). When you reconcile old and new IDs in DQL, note that `id == id_classic` on a Smartscape node is always false — compare `toString(id) == id_classic` instead (FAQ-25 § 4).

> <sub>**Sources:** [Migrate OneAgent (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/up-execute-upgrade/up-migrate-oa) — *"There are several different ways to do this. Choose the method that works best for your situation."*; *"You can use remote configuration management to modify the communication settings of OneAgents from the same environment in bulk mode"*; *"you trigger it and control it centrally from Deployment Status in the Dynatrace web UI."*</sub>

### Reconfigure Method (oneagentctl)

The local reconfigure method preserves host identity and requires only a brief restart. Remote configuration management changes the same communication settings, triggered centrally:

```bash
# Linux — one call: server, environment ID and tenant token change together,
# then the OneAgent service restarts to apply them
sudo /opt/dynatrace/oneagent/agent/tools/oneagentctl \
  --set-server="https://{tenant-id}.live.dynatrace.com:443/communication" \
  --set-tenant={tenant-id} \
  --set-tenant-token={tenant-token} \
  --set-network-zone=<zone-name> \
  --restart-service

# Windows (elevated prompt)
"C:\Program Files\dynatrace\oneagent\agent\tools\oneagentctl.exe" ^
  --set-server="https://{tenant-id}.live.dynatrace.com:443/communication" ^
  --set-tenant={tenant-id} ^
  --set-tenant-token={tenant-token} ^
  --set-network-zone=<zone-name> ^
  --restart-service
```

**Do not omit `--set-tenant`.** A Managed environment and the SaaS tenant have different environment IDs, so pointing the server URL and token at SaaS while the agent keeps its Managed environment ID leaves it unable to connect. Dynatrace's guidance for `--set-tenant` is *"Always use in combination with --set-tenant-token"*. Get the tenant token from the SaaS tenant's Deployment API: `GET /api/v1/deployment/installer/agent/connectioninfo`, authenticated with an access token that has the *PaaS integration - Installer download* scope, returns it in the `tenantToken` field (and the server address in `formattedCommunicationEndpoints`). Leave out `--set-network-zone` if you do not use zones.

> <sub>**Sources:** [OneAgent configuration via command-line interface (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-configuration-via-command-line-interface) — *"Always use in combination with --set-tenant-token"*; example `oneagentctl --set-server=… --set-tenant=… --set-tenant-token=…`; [Tenant token (DT docs)](https://docs.dynatrace.com/classic/administer/access-tokens/rotate-tenant-token) — *"To obtain a tenant token for your environment, execute the GET connectivity information for OneAgent request of the Deployment API. You will find the tenant token in the tenantToken field of the response body."*; [Migrate OneAgent (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/up-execute-upgrade/up-migrate-oa) — *"Create an access token – scope PaaS integration - Installer download."*; *"You can use formattedCommunicationEndpoints value from the API's response."*</sub>

### If Using ActiveGate Routing

When OneAgents connect through ActiveGates rather than directly to SaaS:

```bash
# Point to ActiveGate instead of SaaS directly
sudo /opt/dynatrace/oneagent/agent/tools/oneagentctl \
  --set-server="https://{activegate-host}:9999/communication" \
  --set-tenant={tenant-id} \
  --set-tenant-token={tenant-token} \
  --set-network-zone=<zone-name> \
  --restart-service
```

### Critical: Restart Application Processes

> **Warning:** Application processes **MUST** be restarted after OneAgent migration. Without a restart, you get host-level metrics but **NO distributed tracing**, **NO service detection**, and **NO code-level visibility**.

| What Works Without Restart | What Requires Restart |
|---------------------------|----------------------|
| Host CPU, memory, disk metrics | Distributed tracing (PurePaths) |
| Network metrics | Service detection and naming |
| Process-level metrics | Code-level exception analysis |
| Log monitoring | Request attributes capture |
| | Method-level hotspots |

Plan application restarts as part of your migration wave — coordinate with application teams for scheduled restart windows.

<a id="zero-gap-requirements"></a>

### Zero-Gap Requirements: Phased Waves, Not Dual Agents

The instinct on a migration this size is to run both agents side by side until the SaaS tenant is proven. **That configuration does not exist.** Dynatrace states the constraint plainly — *"A single OneAgent per host is required to collect all relevant monitoring data—even if your hosts are deployed within Docker containers, microservices architectures, or cloud-based infrastructure."* ([Dynatrace OneAgent (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent)) A single OneAgent cannot be pointed at two environments either; multi-tenant reporting is not supported. Installing a second agent to work around this is not a heavier-but-viable option, it is an unsupported state.

The overlap you build is therefore **across the estate, not on a single host**:

| Requirement | What actually works |
|-------------|---------------------|
| **Both environments live during cutover** | Phased waves. Migrated hosts report to SaaS, unmigrated hosts keep reporting to Managed. Both tenants carry real traffic for the whole overlap — just never the same host. |
| **Traces that cross the boundary mid-migration** | Connect the two environments and enable **cross-environment tracing** in Distributed Traces Classic, so a synchronous call (such as HTTP) from a migrated service into an unmigrated one links to its trace in the other environment. Asynchronous and messaging hops do not carry across, IBM z/OS and AWS Lambda are not supported, and the new Distributed Tracing app does not support cross-environment tracing yet. |
| **One view across both tenants** | **Cross-environment dashboard tiles** surface remote-environment metrics on a local dashboard for the duration of the overlap. |
| **Continuity on one specific signal** | Non-OneAgent sources genuinely can dual-send. Cloud integrations (AWS / Azure / GCP), OpenTelemetry collectors, and API-based log and metric ingest all accept two destinations with separate credentials. If one signal cannot tolerate any gap at all, that is where the guarantee comes from. |

**Sequence waves so the boundary stays narrow.** Migrate tightly-coupled services together rather than leaving a call chain split across tenants for weeks. Cross-environment tracing covers only the synchronous part of the seam, and fewer seams is less to validate.

> **The residual gap is real — plan for it rather than engineering around it.** A reconfigured host is dark for its restart window, and its services stay incomplete until the application processes restart (above). That is the cost of the supported path. Scheduling waves inside existing maintenance windows is what holds a cutover inside a < 15-minute gap target; a second agent is not.

> **Tip — OneAgent Attribute Enrichment (1.333+):** During agent redirect, consider adding primary tags and fields in the same call using `--set-host-tag` (for example `--set-host-tag="dt.cost.costcenter=12345"`). This enriches all telemetry at the source with `primary_tags.environment`, `dt.security_context`, `dt.cost.costcenter`, etc. — eliminating the need for some server-side auto-tagging rules. See [docs](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-attribute-enrichment).

> <sub>**Sources:** [Cross-environment tracing (DT docs)](https://docs.dynatrace.com/classic/observe/distributed-traces-classic/analysis/connect-environments) — *"Cross-environment tracing is limited to traces of requests that can transfer information about response headers and trace context from the receiving environment, such as HTTP or synchronous requests."* and *"IBM z/OS (CICS, IMS, and Java) and AWS Lambda don't support cross-environment tracing."*; [Distributed Tracing (DT docs)](https://docs.dynatrace.com/latest/observe/distributed-tracing) — *"Does the new distributed tracing experience support cross-environment tracing? Not yet."*</sub>

<a id="redirecting-containerized-and-serverless-workloads"></a>

### Redirecting Containerized and Serverless Workloads

The `oneagentctl` reconfigure method above applies to **host-based OneAgents** (VMs and bare metal). Containerized and serverless workloads have no long-lived host to reconfigure, so the redirect happens through the deployment surface — the operator custom resource, the image build, or the exporter endpoint — not through `oneagentctl`.

| Surface | Redirect mechanism | Restart / redeploy |
|---------|--------------------|--------------------|
| **Host VM** (GCE / EC2 / on-prem) | `oneagentctl --set-server` + `--set-tenant` + `--set-tenant-token` (+ `--set-network-zone`) + `--restart-service`, as above | Restart the OneAgent service **and** restart app processes to re-inject deep monitoring |
| **Kubernetes / GKE** (Dynatrace Operator / DynaKube) | `spec.apiUrl` is **immutable** (Operator 1.3.0+): delete the DynaKube custom resource and its token secret, recreate both against the new `apiUrl`, then roll the workloads | Rolling pod restart adopts the new tenant; no node restart |
| **Cloud Run — Java / Node.js / Python** (OneAgent) | OneAgent connection parameters (`DT_TENANT`, `DT_TENANTTOKEN`, `DT_CONNECTION_POINT`) are stored in **Secret Manager**: update the secrets for the new tenant and deploy a new revision | The new revision *is* both the redirect and the re-injection |
| **Cloud Run — other runtimes / OTLP apps** | Repoint the OTLP exporter endpoint and API token, then deploy a new revision | New revision |

> <sub>**Sources:** [Migrate Dynatrace Operator to a new environment (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-dto-to-tenant) — *"starting with Dynatrace Operator version 1.3.0, editing spec.apiUrl is not allowed"*.</sub>

> **Key difference from VMs:** On containerized and serverless surfaces the redirect and the deep-code re-injection are the **same action** — the rolled pods or the new revision. There is no separate "now also restart your applications" step the way there is on a VM, because the workload is recreated from scratch on every deploy.

**Cloud Run runtime caveat:** the Cloud Run setup page gives OneAgent build steps for **Java, Node.js and Python** (Python added 10/28/2026); other runtimes report via **OTLP** rather than OneAgent — verify current runtime support before planning the redirect. If your images were built with the earlier setup, which passed tenant values as build arguments, rebuild them with the current steps. Cloud Run instances appear on the **Hosts** page, and first-generation execution environments do not expose CPU/memory metrics.

<a id="migration-wave-execution"></a>

## 5. Migration Wave Execution

Execute the OneAgent migration in waves, starting with non-production and progressing to production.

> **Capacity pre-warm for large waves:** in community practice, teams connecting more than ~1,000 hosts to a SaaS tenant within a few hours tell their Dynatrace account team in advance, and pace the wave rather than flipping the whole fleet at once. No Dynatrace page sets this threshold — treat it as a prompt to ask, not a rule.

### Wave Execution Order

| Wave | Environment | Hosts | Purpose |
|------|-------------|-------|----------|
| **Wave A** | Development/Test | 5-10 hosts | Validate process, identify issues |
| **Wave B** | Non-production (all) | All non-prod | Confirm at scale, validate services |
| **Wave C** | Production (pilot) | 10-20% of prod | Validate production behavior |
| **Wave D** | Production (full) | Remaining prod | Complete migration |

### Per-Wave Procedure

For each wave, follow this sequence:

1. **Pre-check** — Verify SaaS ActiveGates are healthy and configurations are deployed
2. **Reconfigure agents** — Run `oneagentctl` commands (manually or via automation)
3. **Restart OneAgent** — `--restart-service` in the same call, or restart the agent service on each host
4. **Verify host check-in** — Confirm each host appears under **Deployment Status > OneAgents** in the SaaS tenant. The migration guide gives no check-in time: time the first wave and use that as the threshold for later waves
5. **Restart applications** — Coordinate with application teams for process restarts
6. **Validate data flow** — Run the DQL queries below to confirm metrics, traces, and logs
7. **Document results** — Record successes, failures, and lessons learned
8. **Apply lessons** — Adjust procedures for subsequent waves

### Automation for Bulk Migration

For large environments, the Managed guide's recommended path is remote configuration management, triggered from Deployment Status on the Managed environment, which changes the communication settings of many OneAgents in bulk. Where you script the change instead, use automation tools to execute the reconfigure commands across many hosts:

```bash
# Ansible example — reconfigure OneAgent on all hosts in a group
ansible-playbook -i inventory/nonprod migrate_oneagent.yml \
  --extra-vars "tenant_url=https://{tenant-id}.live.dynatrace.com:443/communication \
                tenant_id={tenant-id} \
                tenant_token={token} \
                network_zone=datacenter-east"
```

### Post-Wave Validation

After each wave, run the following DQL queries against your SaaS tenant to verify data flow.

### Verify Hosts Reporting to SaaS

```dql
// Count hosts reporting to SaaS — compare against expected count from migration wave
fetch dt.entity.host, from:-2h
| summarize hostCount = count()

// from:-2h counts hosts seen in the last two hours (the default window, stated explicitly).
// Alternative: Smartscape on Grail
// smartscapeNodes "HOST" | summarize hostCount = count()

```

### Check for Metric Data Gaps

```dql
// Verify CPU metrics are flowing — hosts with data in the last hour
// PaaS hosts (paasVendorType set, for example AWS_ECS_FARGATE) report no dt.host.cpu.usage, so they are
// absent here. Compare against hosts without paasVendorType, not the full host count above:
// fetch dt.entity.host, from:-2h | fieldsAdd paasVendorType | filter isNull(paasVendorType) | summarize hostCount = count()
timeseries avgCpu = avg(dt.host.cpu.usage), from:-1h, by:{dt.entity.host}
| fieldsAdd hasData = arrayAvg(avgCpu)
| filter isNotNull(hasData)
| summarize hostsWithData = count()
```

### Verify Services Discovered

```dql
// Count discovered services — should grow as applications restart
fetch dt.entity.service, from:-2h
| summarize serviceCount = count()

// Alternative: Smartscape on Grail
// smartscapeNodes "SERVICE" | summarize serviceCount = count()

```

### Check Distributed Traces Flowing

```dql
// Verify spans are arriving — traces require application process restart
fetch spans, from:-1h
| summarize spanCount = count(), by:{time_bucket = bin(start_time, 5m)}
| sort time_bucket desc
| limit 12
```

### Verify Log Ingestion

```dql
// Confirm log data is flowing from migrated hosts
fetch logs, from:-1h
| summarize logCount = count(), by:{time_bucket = bin(timestamp, 5m)}
| sort time_bucket desc
| limit 12
```

### Compare Expected vs Actual Host Count

After each wave, compare the expected host count (from your migration plan) against actual hosts reporting:

```dql
// Hosts grouped by OS type — verify all expected host types are present
fetch dt.entity.host, from:-2h
| summarize {hostCount = count()}, by:{osType}
| sort hostCount desc

// Alternative: Smartscape on Grail (osType → os.type; values change, e.g. LINUX → OS_TYPE_LINUX)
// smartscapeNodes "HOST" | summarize hostCount = count(), by:{os.type} | sort hostCount desc

```

> **Tip:** If span counts are zero but host metrics are flowing, application processes have not been restarted yet. Coordinate restarts before declaring the wave complete.

<a id="saas-upgrade-assistant-deploy-results"></a>

## 6. SaaS Upgrade Assistant Deploy Results

After each configuration wave deployment, download and review the deploy result CSV from the SaaS Upgrade Assistant.

### Result Categories

The app marks failed and skipped configurations, with error messages to troubleshoot them, and the deploy result CSV lists every configuration's status. The Upgrade Assistant pages do not define the status names below; they reflect community practice. Confirm them against the statuses in your own CSV.

| Status | Meaning | Action |
|--------|---------|--------|
| **Deployed** | Configuration successfully created or updated in SaaS | No action needed |
| **Skipped** | Configuration already exists in SaaS (no overwrite) | Verify existing config is correct |
| **Failed** | Configuration could not be deployed (incompatible or error) | Fix and retry, or document exclusion |
| **Excluded** | Manually excluded from deployment | Document justification |

### Handling Failed Configurations

For each failed configuration:

1. **Identify the failure reason** — The CSV includes error details
2. **Determine if fixable** — Can the configuration be edited in the SaaS Upgrade Assistant?
3. **Fix and retry** — Edit the configuration and redeploy
4. **Or exclude with justification** — If the configuration is no longer needed or will be rebuilt differently in SaaS

### Common Failure Reasons

The Upgrade Assistant docs list known deploy issues to fix in edit mode, and name four: *Failed to store configuration (Unacceptable space in the configuration name)*, *Exception when parsing DQL query* (log matching rules must be converted from LQL to DQL before deployment), *Constraints violated* and *Given entity ID not found*. The *Unsupported configuration type*, *Duplicate name conflict* and *Permission denied* rows below are not on that list: in community practice, migration teams report causes like them. Read the error message the app shows for each failed configuration before acting.

| Failure | Cause | Resolution |
|---------|-------|------------|
| Given entity ID not found | The configuration references an entity that was not migrated; entity IDs differ between Managed and SaaS | Remove the JSON node that holds the entity ID in edit mode, or exclude the configuration |
| Constraints violated | The configuration lacks a required element, for example a calculated service metric without a condition of a required type | Add the required JSON node in edit mode |
| Unsupported configuration type | Legacy feature not available in SaaS | Rebuild using SaaS-native equivalent |
| Duplicate name conflict | Configuration with same name already exists | Rename or merge with existing |
| Failed to store configuration (Unacceptable space in the configuration name) | Leading or trailing space in a name, for example in application web configurations | Edit the name property in edit mode |
| Permission denied | Missing IAM policy | Add `upgrade-assistant:environments:write` policy |

### Archiving Deploy Results

Archive all deploy result CSVs for compliance and audit purposes:

```text
deploy-results/
  wave-1-foundation-YYYY-MM-DD.csv
  wave-2-instrumentation-YYYY-MM-DD.csv
  wave-3-monitoring-YYYY-MM-DD.csv
  wave-4-visualization-YYYY-MM-DD.csv
```

> **Best Practice:** Store deploy result CSVs in your migration project repository alongside your migration runbook. This creates an auditable record of every configuration change.

> <sub>**Sources:** [SaaS Upgrade Assistant (Dynatrace Hub)](https://www.dynatrace.com/hub/detail/saas-upgrade-assistant/) — *"Troubleshoot failed and skipped configurations with ease thanks to error messages"*, *"download the deploy result with configurations' statuses"*, *"Added a warning if the permission upgrade-assistant:environments:write is not present."*; [Update configuration in SaaS Upgrade Assistant (DT docs, Managed)](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/sua-update-config) — *"Use edit mode to solve known issues"*, *"Failed to store configuration (Unacceptable space in the configuration name)"*, *"Log matching rules must be converted from LQL to DQL"*, *"This can be resolved by adding an appropriate JSON node in edit mode."*, *"Not all entities need to be migrated when upgrading from Managed to SaaS."*, *"This can now be achieved by removing JSON nodes in edit mode."*</sub>

<a id="step-completion-checklist"></a>

## 7. Step Completion Checklist

Before proceeding to Step 6, confirm that you have completed each item:

| Checkpoint | Status |
|-----------|--------|
| Wave 1 deployed: management zones, auto-tagging rules, host groups | [ ] |
| Wave 2 deployed: service detection, request attributes, deep monitoring | [ ] |
| Wave 2 manual settings re-created: merged services, request naming order, custom service rules order, key requests, and the deep monitoring settings on the manual-migration list | [ ] |
| Wave 3 deployed: alerting profiles, anomaly detection, SLOs | [ ] |
| Wave 4 deployed: dashboards, calculated metrics, remaining configs | [ ] |
| Manual items recreated (credentials vault, API tokens, webhook endpoints) | [ ] |
| All deploy result CSVs downloaded and archived | [ ] |
| Non-production OneAgents migrated and validated | [ ] |
| Production OneAgents migrated and validated | [ ] |
| Application processes restarted (all waves) | [ ] |
| Data flow confirmed: host metrics flowing | [ ] |
| Data flow confirmed: distributed traces flowing | [ ] |
| Data flow confirmed: log ingestion active | [ ] |

## Next Step

> **M2S-06: Step 6 — Integrate** — Reconnect all integrations and extensions. Migrate notification channels, rebuild Extensions 2.0, configure cloud integrations, and validate end-to-end alerting workflows.

### Additional Resources

- [SaaS Upgrade Assistant Documentation](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview)
- [OneAgent Configuration via Command Line](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-configuration-via-command-line-interface)
- [Migrate Dynatrace Operator to a New Environment](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-dto-to-tenant)
- [Monitor Google Cloud Run (Managed)](https://docs.dynatrace.com/classic/ingest/google-cloud-platform-classic/cloudrun)
- [Network Zones Configuration](https://docs.dynatrace.com/classic/administer/network-zones-classic/network-zones-basic-info)
- [Extensions 2.0 Framework](https://docs.dynatrace.com/latest/ingest/extensions)

---

## Summary

In Step 5, you:

- Deployed configurations to SaaS in four dependency-ordered waves using the SaaS Upgrade Assistant
- Recreated manual configuration items (credentials vault, API tokens, webhook endpoints)
- Migrated OneAgents from Managed to SaaS using the reconfigure method
- Restarted application processes for full distributed tracing and service detection
- Validated data flow (metrics, traces, logs) after each migration wave
- Archived all deploy result CSVs for compliance

> **Key Takeaway:** Migrate configurations before agents, validate after every wave, and always restart application processes. Without application restarts, you see host metrics but lose distributed tracing and service detection.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
