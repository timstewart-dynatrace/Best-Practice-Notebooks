# M2S-01: Step 1 — Discover: Understand SaaS Differences

> **Series:** M2S — Managed to SaaS Migration | **Notebook:** 1 of 9 | **Phase:** Plan | **Step:** Discover | **Created:** March 2026 | **Last Updated:** 12/30/2026

The first step in any Managed-to-SaaS migration is understanding what you are moving to and why. This notebook helps you document the benefits of Dynatrace SaaS for your organization, take inventory of your current Managed environment, and confirm your use cases and goals for the upgrade.

> **M2S Migration Journey — 3 Phases / 9 Steps**
>
> **Plan:** **1. Discover** | 2. Strategize | 3. Design
>
> **Upgrade:** 4. Prepare | 5. Execute | 6. Integrate
>
> **Run:** 7. Enable | 8. Expand | 9. Optimize

### Platform Changes That Affect an M2S Migration

1. **Primary Grail fields and tags enriched at the source** (OneAgent 1.333+) — OneAgent can stamp `dt.security_context`, `dt.cost.costcenter`, `dt.cost.product` and `primary_tags.*` onto every signal it sends. Decide the tag and security-context model before the agent migration waves begin, and set these values in the same `oneagentctl` call that redirects each agent (M2S-05).
2. **Platform tokens** for new automation. Classic API tokens still work for the classic API paths, but new SaaS pipelines against the platform services should use `dt0s16` platform tokens (`Authorization: Bearer …`). Note: `dt0s01` is a SCIM token for account-level user provisioning — it is NOT a platform-token prefix and should not be used for environment-level automation.

**Extensions review** — if Managed carries custom **Extensions Framework 1.0** extensions, migration to SaaS is the natural moment to rebuild them as **Extensions 2.0**, the current extensions framework. Extensions Framework 1.0 reached end of support on 2025-03-31 (its Python 3.8 variant on 2024-10-31). JMX and PMI extensions on Framework 1.0 were carried past that date as deprecated and now have their own end-of-support date, **July 1, 2027**, after which *"they will no longer be supported in SaaS environments."*

> <sub>**Sources:** [Primary Grail fields and tags enrichment through OneAgent (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-attribute-enrichment) — *"OneAgent version 1.333"*; [Tokens and authentication (DT docs)](https://docs.dynatrace.com/latest/reference/api-basics/api-authentication); [Extensions end-of-support announcements (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/extensions) — *"EF1 JMX and PMI extensions reach end of support on July 1, 2027."*; [OneAgent end-of-support announcements (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/oneagent) — *"Note that JMX and PMI Extensions Framework 1.0 are supported past March 2025 but are deprecated."*</sub>

---

## Table of Contents

1. [Why Upgrade to SaaS](#why-upgrade-to-saas)
2. [Review Your Current Environment](#review-your-current-environment)
3. [Confirm Use Cases and Goals](#confirm-use-cases-and-goals)
4. [SaaS Upgrade Assistant Overview](#saas-upgrade-assistant-overview)
5. [What Migrates and What Doesn't](#what-migrates-and-what-doesnt)
6. [Product Safeguards, Limits & SaaS Security Review](#product-safeguards-and-security-review)
7. [Step Completion Checklist](#step-completion-checklist)

---

### Inventory Categories

A complete discovery must cover ALL of these categories — missing any one will create surprises during execution:

| Category | What to Inventory | Migration Method |
|----------|------------------|-----------------|
| **Configurations and settings** | All environment-level settings, entity-level settings | SaaS Upgrade Assistant — confirm each type in the app's review screen |
| **Credential Vault** | All stored credentials, certificates | Manual — secrets cannot be exported |
| **API tokens** | All tokens and their scopes | Manual — recreate with minimal scopes |
| **Extensions** | OneAgent extensions, ActiveGate extensions — are they current or need upgrade? | Manual — evaluate for Extensions 2.0 |
| **External and custom sources** | Cloud integrations (AWS/Azure/GCP), Kubernetes integration, log ingest, custom metrics | Manual — reconfigure each source |
| **Other integrations** | ITSM, CMDB, reports, data lakes, CI/CD pipelines | Manual — update endpoints and tokens |
| **Monitoring components** | OneAgent instances (hosts, PaaS, K8s/OpenShift), ActiveGate instances (routing, extensions, synthetic, zRemote) | Manual — reconfigure each OneAgent (`oneagentctl`) or redeploy it; install new ActiveGates (M2S-04/05) |
| **Dashboards** | All dashboards, their owners, and management zone filters | SaaS Upgrade Assistant — it can update dashboard owners automatically |
| **Process-group detection rules** | Simple and advanced detection rules, declarative process grouping rules | Manual, on Managed **before** the upgrade: *"you need to migrate them to Process Grouping Rules before upgrading to SaaS"* ([Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration)) |

> **Tip:** Consider environment clean-up during discovery. Excessive or legacy configuration items can be left behind. Configuration items such as tagging rules and management zones are generally carried by the SaaS Upgrade Assistant. Its documentation lists the settings it does not carry, which you migrate by hand (*Settings that require manual migration*, including credential vault, access tokens, merged services, key requests, request naming order and tags manually applied to entities). Confirm everything else in the app's review screen, and migrate dashboards selectively.

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Managed** | Active Managed environment with administrator access |
| **Dynatrace SaaS Tenant** | Provisioned SaaS environment (or planning to provision) |
| **API Tokens** | Tokens with `entities.read`, `settings.read` scopes on Managed |
| **Healthy source cluster** | Check the Managed cluster's health first with the DTM series (DTM-99 checklist) — a cluster with failing nodes, a full store or a broken backup carries its problems into the migration |
| **Stakeholder Access** | Ability to document and share findings with decision-makers |
| **Permissions** | To run the DQL cells on the SaaS tenant: `storage:entities:read`, `storage:smartscape:read`, `storage:events:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

![SaaS Benefits Overview](images/01-saas-benefits.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Benefit | What it means |
|---------|---------------|
| Reduced Operations | No server maintenance; no cluster OS patching |
| Automatic Updates | Upgrades every 2 weeks, run by Dynatrace |
| Elastic Scalability | Scale automatically; no capacity planning |
| Enhanced Security | Dynatrace manages the infrastructure; SOC 2 and ISO certified |
| Global Availability | Multi-AZ, in-region; built-in resilience |
| Cost Optimization | Predictable licensing; no hardware costs |
| Migration impact: Managed (before) | Infrastructure overhead, cluster OS patching, capacity planning |
| Migration impact: SaaS (after) | No cluster operations, automatic updates, elastic scale, new features |
For environments where SVG doesn't render
-->

<a id="why-upgrade-to-saas"></a>

## 1. Why Upgrade to SaaS

Moving from Dynatrace Managed to SaaS is not just a hosting change — it unlocks a fundamentally different platform architecture. Understanding these differences helps you build the business case and set expectations with stakeholders.

### Infrastructure and Operations

| Area | Managed | SaaS |
|------|---------|------|
| **Cluster management** | Customer-managed servers, storage, networking | Fully managed by Dynatrace |
| **Scaling** | Manual capacity planning and provisioning | Automatic scaling with licensing |
| **Updates** | Automatic cluster updates every 4 weeks, run in a maintenance window you define; a cluster with fewer than 3 nodes is unavailable while it updates | Automatic updates every 2 weeks, operated by Dynatrace |
| **Availability** | Customer-managed HA/DR | Contractual SLA — 99.5% monthly uptime with Standard Support, 99.95% with Enterprise Success and Support — on a multi-availability-zone architecture |
| **Security patches** | Operating-system patches on the cluster nodes are yours to apply | Operating-system security patches applied by Dynatrace |

### Platform Capabilities

SaaS provides capabilities that are not available on Managed:

| Capability | Description |
|-----------|-------------|
| **Grail** | Petabyte-scale data lakehouse — unified querying across logs, metrics, traces, events, and entities |
| **DQL** | Dynatrace Query Language — context-aware queries replacing USQL |
| **Notebooks** | Interactive, collaborative analysis documents (you are reading one now) |
| **AppEngine** | Build and deploy custom Dynatrace apps |
| **AutomationEngine** | Advanced workflow engine for alerting, remediation, and orchestration |
| **Dynatrace Assist** | AI-powered assistant for natural-language queries and analysis |
| **OpenPipeline** | Custom data processing, routing, and enrichment at ingest |
| **Business Analytics** | Full business event tracking and conversion funnel analysis |

### Operational Cost Reduction

Migrating to SaaS eliminates operational overhead associated with running Managed clusters:

- No hardware procurement, racking, or lifecycle management
- No cluster OS patching, and no cluster updates to schedule and run
- No capacity planning for Cassandra, Elasticsearch, or transaction storage
- No backup/restore procedures for cluster data
- No need for dedicated Managed cluster administrators

### Enhanced Security and Compliance

| Compliance | Coverage |
|-----------|----------|
| **SOC 2 Type II** | Annual audit of security controls |
| **ISO 27001** | Information security management certification |
| **HIPAA** | Health data handling compliance |
| **FedRAMP Moderate** | US government security authorization; confirm which SaaS deployment it covers before relying on it |
| **Automatic patching** | Security vulnerabilities addressed without customer action |

> <sub>**Sources:**</sub>
> - <sub>[Pre-upgrade information (DT docs)](https://docs.dynatrace.com/managed/best-practices/up-information) — Managed: *"Automatic upgrades every 4 weeks; OS Patches by Customer"*; SaaS: *"Automatic upgrades every 2 weeks; OS Security patches by Dynatrace ACE team."*</sub>
> - <sub>[Update a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/updates/update-cluster) — *"If your Managed Cluster consists of fewer than three nodes, Dynatrace Managed will not be accessible during the update process."*</sub>
> - <sub>[Dynatrace SaaS SLA (Dynatrace)](https://www.dynatrace.com/company/trust-center/sla/saas/)</sub>
> - <sub>[Trust Center (Dynatrace)](https://www.dynatrace.com/company/trust-center/) — *"FedRAMP Moderate GDPR HIPAA IRAP ISO 27001:2022"*</sub>

<a id="review-your-current-environment"></a>

## 2. Review Your Current Environment

Before planning the migration, take a complete inventory of what exists in your Managed environment. This inventory serves two purposes: sizing your SaaS license and identifying configurations that need migration.

> **Note:** DQL queries below run against your **SaaS tenant** (where entity data has been synced or where agents are already reporting). For Managed-only environments, use the **Entities API v2** or **Dynatrace UI** alternatives shown after each query.

### Host Inventory

```dql
// Count total monitored hosts
// from:-24h: without it, only entities seen in the default 2-hour window are counted — Step 9 compares against a 24 h count.
fetch dt.entity.host, from:-24h
| summarize hostCount = count()

// Smartscape equivalent (dt.entity.* is deprecated but still functional):
//   smartscapeNodes "HOST", from:-24h | summarize hostCount = count()
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer hosts than the classic entity store. For a
// pre-migration discovery inventory, keep the classic entity-store count above.
```

```dql
// Hosts grouped by OS type
// from:-24h: without it, only entities seen in the default 2-hour window are counted — Step 9 compares against a 24 h count.
fetch dt.entity.host, from:-24h
| summarize hostCount = count(), by:{osType}
| sort hostCount desc

// Smartscape equivalent (deprecated dt.entity.* still functional):
//   smartscapeNodes "HOST", from:-24h | summarize hostCount = count(), by:{os.type} | sort hostCount desc
// Field map: osType -> os.type (value form also changes, e.g. LINUX -> OS_TYPE_LINUX).
// The count caveat from the previous cell applies here too.
```

**Managed alternative (Entities API v2):**

```bash
# Total host count
curl -s "https://{managed-url}/api/v2/entities?entitySelector=type(HOST)&pageSize=1" \
  -H "Authorization: Api-Token {TOKEN}" | jq '.totalCount'
```

### Service Inventory

```dql
// Count total monitored services
// from:-24h: without it, only entities seen in the default 2-hour window are counted — Step 9 compares against a 24 h count.
fetch dt.entity.service, from:-24h
| summarize serviceCount = count()

// Smartscape equivalent (deprecated dt.entity.* still functional):
//   smartscapeNodes "SERVICE", from:-24h | summarize serviceCount = count()
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer entities than the classic entity store. For a
// pre-migration discovery inventory, keep the classic entity-store count above.
```

```dql
// Services grouped by technology
// from:-24h: without it, only entities seen in the default 2-hour window are counted — Step 9 compares against a 24 h count.
fetch dt.entity.service, from:-24h
| summarize serviceCount = count(), by:{serviceType}
| sort serviceCount desc

// Smartscape equivalent (deprecated dt.entity.* still functional):
//   smartscapeNodes "SERVICE", from:-24h | summarize serviceCount = count(), by:{dt.service.sdv1_type} | sort serviceCount desc
// Field map: serviceType -> dt.service.sdv1_type (same value labels, e.g. WEB_REQUEST_SERVICE).
// dt.service.sdv1_type is set only when dt.service_detection.version is 1; on SDv2 services it is null — add dt.service_detection.version to the by: list to see which applies.
// The count caveat applies here too.
```

### Application Inventory

```dql
// Count monitored web and mobile applications
smartscapeNodes "FRONTEND", from:-24h
| summarize appCount = count(), by:{frontend.type}

// Smartscape (preferred, verified 07/2026): dt.entity.application maps to the FRONTEND node,
// filtered on frontend.type == "web" (mobile apps are the same node with frontend.type ==
// "mobile"). This corrects an earlier note here that claimed no Smartscape equivalent existed.
// FRONTEND also carries id_classic holding the APPLICATION-* id, for joining migrated and
// unmigrated queries. The classic `fetch dt.entity.application` can return 0 even where
// FRONTEND nodes exist (0 over 30 days on the validation tenant, 11/25/2026, beside 31 web frontends).
// Use it only to cross-check, never as the count of record. It reads the classic entity store, which can return entities
// the other surface does not return in the same window, so cross-check if the two counts disagree.
// Classic fallback: fetch dt.entity.application | summarize appCount = count()
```

### Synthetic Test Inventory

```dql
// Count synthetic monitors by type (browser, HTTP, multi-protocol) — Step 9 repeats this count
// from:-7d (types in braces, which DQL asks for once from: is added): without a window only monitors seen in the last
// 2 hours are listed (11 vs 149 on a validation tenant, 11/20/2026), and migrated monitors read as missing.
smartscapeNodes {"BROWSER_MONITOR", "HTTP_MONITOR", "NETWORK_AVAILABILITY_MONITOR"}, from:-7d
| summarize syntheticCount = count(), by:{type}
| sort type asc

// Smartscape (preferred, verified 07/2026): dt.entity.synthetic_test maps to the BROWSER_MONITOR
// node (individual steps are a separate BROWSER_MONITOR_STEP node). HTTP monitors are HTTP_MONITOR,
// multi-protocol monitors NETWORK_AVAILABILITY_MONITOR, private locations SYNTHETIC_LOCATION. This
// corrects an earlier note here that claimed no Smartscape equivalent existed. Unlike ActiveGate,
// `fetch dt.entity.synthetic_test` does still work and remains a genuine fallback — it reads the
// classic entity store, which can return entities the other surface does not return in the same window.
// Classic fallback (browser monitors only): fetch dt.entity.synthetic_test, from:-7d | summarize syntheticCount = count()
```

```dql
// Synthetic monitors that executed in the last hour, by type (HTTP, browser, multi-protocol).
// Counts only monitors with executions in the window, so disabled and on-demand monitors (which
// still need migrating) are missed. Use the Smartscape count above as the inventory of record.
fetch dt.synthetic.events, from:-1h
| filter in(event.type, {"http_monitor_execution", "browser_monitor_execution", "network_availability_monitor_execution"})
| summarize testCount = countDistinct(dt.synthetic.monitor.id), by:{event.type}
| sort testCount desc

// Note: event.type values map to monitor types:
//   http_monitor_execution      → HTTP monitor
//   browser_monitor_execution   → Browser (clickpath) monitor
//   network_availability_monitor_execution → Network availability (TCP/ICMP/DNS) monitor
// (event.type literal per the synthetic model in the semantic dictionary, docs.dynatrace.com/docs/semantic-dictionary/model/synthetic)
```

### OneAgent Version Assessment

Understanding your OneAgent version spread is important because SaaS supports a rolling 9-month (Standard) / 12-month (Enterprise) version window. Agents older than this window must be updated before or during migration.

> **Breaking (SaaS 1.347 — staged tenant rollout from 09/16/2026):** *"Starting with this release, Dynatrace rejects connections from OneAgent versions 1.241 and earlier."* Falling outside the support window stops fixes; being at or below 1.241 stops **data** once 1.347 reaches your tenant — an agent that old, redirected to SaaS, reports nothing. Managed estates are where agents this old survive, so find them with the query below and upgrade them on Managed **before** redirecting them in Step 5. Until 1.347 reaches your tenant, such agents still connect but are outside support, so the support-window check above remains the working rule. See FAQ-04 for managing OneAgent updates on SaaS.
>
> **The same cutoff on the source cluster (Managed 1.348):** the Managed 1.348 release notes carry the identical breaking change. It changes the inventory only if the source cluster is already on 1.348 or later. There, agents at or below 1.241 are rejected by Managed too, so they are not reporting and an inventory of the hosts the cluster monitors will not list them. Find them in your own deployment records, and upgrade them before Step 5. On a cluster still on 1.346, they connect to Managed and are rejected only after the redirect to SaaS. DTM-14 lists every Managed cutoff.
>
> <sub>**Sources:** [Support policy (Dynatrace)](https://www.dynatrace.com/company/trust-center/support-policy/) — *"Standard Support Enterprise Support OneAgents & ActiveGates 9 months 12 months"*; *"Timeframes indicated commence upon version release date"*; [What's new in Dynatrace SaaS 1.347 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-347) — *"Starting with this release, Dynatrace rejects connections from OneAgent versions 1.241 and earlier."*; [What's new in Dynatrace Managed 1.348 (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348) — *"Starting with this release, Dynatrace rejects connections from OneAgent versions 1.241 and earlier."* **Derived:** "will not list them" combines the Managed rejection with an inventory taken from monitored hosts.</sub>

```dql
// OneAgent versions across hosts
// from:-24h: without it, only entities seen in the default 2-hour window are counted — Step 9 compares against a 24 h count.
fetch dt.entity.host, from:-24h
| summarize hostCount = count(), by:{installerVersion}
| sort hostCount desc

// Smartscape equivalent: smartscapeNodes "ONEAGENT", from:-24h | summarize hostCount = count(), by:{dt.agent.module.version} | sort hostCount desc
```

### ActiveGate Assessment

```dql
// ActiveGate inventory
smartscapeNodes "ACTIVEGATE", from:-24h
| summarize activeGateCount = count()

// Correction (verified 07/2026): this cell previously ran `fetch dt.entity.active_gate` and
// carried a note claiming Smartscape had no ActiveGate node. Both were wrong. There is NO classic
// ActiveGate entity type in any spelling (active_gate, environment_active_gate,
// environment_activegate), so the classic query returned zero rows in every tenant —
// indistinguishable from "no ActiveGates deployed". `smartscapeNodes "ACTIVEGATE"` (no
// underscore) is the working path, and it works on tenants today.
// Field maps: entity.name → name, softwareVersion → dt.active_gate.version,
// networkZone → dt.network_zone.id.
// ActiveGate 1.343 (staged tenant rollout from 07/28/2026) deprecates
// GET /api/v2/activeGates, /api/v2/activeGates/{agId} and /api/v2/activeGates/groups in favour of
// this same Smartscape node — the classic REST endpoints are deprecated on SaaS, not
// removed. If you need a REST surface in the meantime, the classic Entities API v2 selector
// (GET /api/v2/entities?entitySelector=type("ENVIRONMENT_ACTIVE_GATE")) is a different surface and
// may still respond; the DQL `fetch dt.entity.*` form does not.
```

### Environment Size Summary

Record your findings in this table:

| Entity Type | Count | Notes |
|------------|-------|-------|
| Hosts | ___ | Include OS breakdown |
| Services | ___ | Include technology breakdown |
| Applications | ___ | Web and mobile |
| Synthetic Tests | ___ | HTTP, browser, scripted |
| ActiveGates | ___ | Environment and cluster |
| Management Zones | ___ | Will migrate as-is |
| Dashboards | ___ | Classic dashboards migrate; rebuild as modern recommended |

> **Important:** In community practice, a single environment is planned at roughly **25,000 hosts of typical load** (no Dynatrace page states this figure); the platform can technically scale higher, but beyond that threshold plan to split host-unit quota across multiple SaaS tenants/environments. This is a planning guideline, not a hard cap — discuss tenant topology with your Dynatrace account team before proceeding.

<a id="confirm-use-cases-and-goals"></a>

## 3. Confirm Use Cases and Goals

Every migration needs clearly documented motivations and success criteria. Use the table below to identify which benefits matter most to your organization and align them with concrete goals.

### Common Migration Motivations

| Motivation | SaaS Benefit | Success Metric |
|-----------|-------------|----------------|
| Eliminate cluster maintenance | Fully managed infrastructure | Zero hours spent on cluster patching |
| Access new capabilities | Grail, Notebooks, AppEngine, Dynatrace Assist | Teams actively using SaaS-exclusive features |
| Improve availability | 99.5%+ SLA | Reduced monitoring downtime incidents |
| Reduce operational cost | No hardware, patching, capacity planning | Measured reduction in Managed infrastructure spend |
| Enhance security posture | Managed infrastructure, automatic security patches | Faster time-to-patch for vulnerabilities |
| Simplify compliance | SOC 2 Type II, ISO 27001, HIPAA | Inherited compliance controls |
| Consolidate tenants | Single SaaS platform | Fewer environments to manage |
| Enable self-service | IAM policies, Grail permissions | Teams can query their own data without admin requests |

### Documenting Your Goals

For each selected motivation, document:

1. **Current pain point** — What problem does this solve today?
2. **Expected outcome** — What does success look like after migration?
3. **Measurement** — How will you verify the goal was achieved?
4. **Timeline** — When should this benefit be realized (during migration or post-migration)?

> **Tip:** Share this goals document with stakeholders before proceeding to Step 2 (Strategize). Alignment on goals prevents scope creep and sets realistic expectations.

<a id="saas-upgrade-assistant-overview"></a>

## 4. SaaS Upgrade Assistant Overview

The **[SaaS Upgrade Assistant](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview)** is Dynatrace's primary migration tool for Managed-to-SaaS upgrades. Understanding its capabilities early helps you plan what will be automated versus what requires manual effort.

### How It Works

1. **Export** — Download configuration archive from your Managed Cluster Management Console
2. **Upload** — Import the archive into the SaaS Upgrade Assistant app on your target SaaS tenant
3. **Review** — Configurations are grouped by type with error highlighting for incompatible items
4. **Edit** — Fix failed or incompatible configurations individually or in bulk
5. **Deploy** — Push selected configurations to your SaaS environment
6. **Track** — Monitor progress and download deployment result reports (CSV)

### Key Features

| Feature | Description |
|---------|-------------|
| **Automated configuration import** | Most settings and dashboards migrate automatically |
| **Selective import** | Smart dependency-aware import — choose what to deploy per wave |
| **Dashboard ownership migration** | Updates dashboard owners from Managed to SaaS user identifiers |
| **Entity ID adjustment** | Handles entity ID changes between environments |
| **Bulk editing** | Edit and correct failed configurations in batch |
| **Preview changes** | Review all changes before deploying |
| **Progress tracking** | Real-time status with CSV export of results |

### Requirements

| Requirement | Details |
|-------------|----------|
| **Managed version** | No fixed minimum in the SaaS Upgrade Assistant docs — align to the same *major* version as the target SaaS tenant (verify the current requirement in docs) |
| **Version alignment** | Export from the same **major** version as the target SaaS environment to avoid false-positive migration failures (docs example: Managed 1.284.x → SaaS 1.284.x) |
| **IAM policy** | `upgrade-assistant:environments:write` to operate the app, plus `app-engine:apps:install` to install it — both assigned in Account Management |
| **Installation** | Install the SaaS Upgrade Assistant app on your target SaaS tenant |

> **Tip:** Contact your Dynatrace account team for guided migration support. They can help plan waves and troubleshoot incompatible configurations.

> <sub>**Sources:** [Dynatrace Hub (DT docs)](https://docs.dynatrace.com/latest/adopt/hub) — *"You need app-engine:apps:install permissions to install apps"*.</sub>

<a id="what-migrates-and-what-doesnt"></a>

## 5. What Migrates and What Doesn't

Understanding portability constraints upfront prevents surprises during execution. The SaaS Upgrade Assistant imports environment configuration and can update dashboard owners and adjust entity IDs, and its documentation lists the settings it does not carry: the assistant *"does not support all of the settings that you may use"*, so you *"check and manually migrate the additional settings listed below"* on that page. There is no matching list of what it does carry. The tables below reflect what migration teams commonly report — check the documented manual list first, then confirm each type in the app's review screen before you rely on it. FAQ-25 explains the underlying rule: configuration moves, platform-minted identity is re-minted, and accumulated state (history, baselines, secrets) does not move at all.

### Commonly Carried by the SaaS Upgrade Assistant

| Configuration Type | Notes |
|--------------------|-------|
| Settings and configurations | Application detection, service detection, data privacy |
| Management zones | Migrate as-is; consider converting to Grail permissions post-migration |
| Auto-tagging rules | Tag definitions and conditions |
| Alerting profiles | Alert filtering and notification routing |
| Classic dashboards | Migrate automatically; rebuild as modern dashboards recommended |
| Service detection rules | Custom service naming. *Merged services* and *Custom service rules order* are on the documented manual-migration list |
| Request attributes | Capture rules for request metadata |
| Calculated metrics | Service, log, and RUM calculated metrics |
| Maintenance windows | Scheduled suppression windows |

### Requires Manual Recreation

| Configuration Type | Why | Recommended Action |
|--------------------|-----|--------------------|
| **Credentials Vault entries** | Security — secrets cannot be exported | Re-create in SaaS Credentials Vault |
| **API tokens** | Security — tokens are environment-specific | Generate new tokens in SaaS |
| **Webhook endpoints** | URLs may differ for SaaS network paths | Reconfigure notification integrations |
| **Synthetic private locations** | ActiveGate-bound, environment-specific | Deploy new ActiveGates, recreate locations |
| **Custom extensions (1.0)** | EF1 reached end of support on 2025-03-31 (JMX/PMI: July 1, 2027) — rebuild as Extensions 2.0 | Rebuild using Extensions 2.0 framework |
| **Network zones** | The Upgrade Assistant's Hub listing names network zones as supported — but SaaS ActiveGates must be assigned to them | Confirm they arrived; create missing ones; assign the new ActiveGates (M2S-04 § 6) |
| **Plugin-based integrations** | Legacy plugin framework | Migrate to Extensions 2.0 or ActiveGate extensions |

### Non-Portable (Data)

> **Important:** Historic data does **not** migrate. This includes metrics, logs, traces, user sessions, problems, and detected events. Plan for a baseline period where both Managed and SaaS run in parallel so SaaS accumulates its own history.

| Data Type | Retention Impact |
|-----------|------------------|
| Metrics | New baseline starts from SaaS go-live |
| Logs | No historic log data in SaaS |
| Traces/spans | Distributed traces start fresh |
| User sessions | RUM session data not transferred |
| Problems | detected problem history stays in Managed |
| Deployment events | Release tracking starts fresh |

> <sub>**Sources:** [Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration) — *"The SaaS Upgrade Assistant is based on the Dynatrace Configuration as Code implementation, which does not support all of the settings that you may use."*; [OneAgent end-of-support news (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/oneagent) — *"2025-03-31 End of support"*: *"Dynatrace Extension Framework 1.0"*; *"JMX and PMI EF1.0 will reach End of Support on July 1, 2027."*</sub>

<a id="product-safeguards-and-security-review"></a>

## 6. Product Safeguards, Limits & SaaS Security Review

During discovery, inventory the product safeguards and platform limits that behave differently on SaaS, and complete a short security and privacy review so nothing surprises you during execution. Several of these settings are **not** carried over automatically by the SaaS Upgrade Assistant and must be re-established manually.

### Capture Rates and Traffic Safeguards

**Adaptive Traffic Management (ATM)** governs how much trace and service-call data is captured. Its behavior depends on your licensing model — confirm which one your target tenant uses before you rely on full trace fidelity.

| Licensing model | Capture behavior | Plan for |
|-----------------|------------------|----------|
| **Classic (host-unit) license** | Safeguard caps apply: roughly **250 full-service calls/min per in-use host unit** (derived: the docs give the 5,000 floor as *"the equivalent of 20 host units"*), an environment floor of **5,000 full-service calls/min**, and per-process bounds of **50–50,000 calls/min**. | Environments near these caps may sample. Compare captured-vs-total call volume before assuming 100% trace fidelity. |
| **Dynatrace Platform Subscription (DPS)** | **Adaptive** — sampling adjusts to your licensed volume and typically approaches ~100% capture, with **no fixed per-host-unit number**. | DPS tenants scale capture to licensed volume rather than a static cap. Verify your tenant's licensing model (classic or DPS), as capture behavior differs between them. |

**SQL bind-variable capture** is a **self-service toggle** (the docs say to *"turn on or off Capture SQL bind values on the global level"* and give no default, so check its current state on Managed) — *Settings > Server-side service monitoring > Deep monitoring > Database > "Capture SQL bind values"* (global, with an optional process-group override), **not** a Support request. It is DPS-gated, consumes additional trace ingress volume (which can lower the overall OneAgent capture rate on SaaS), and, for Java applications that use JDBC, bind values are masked when a batch (`executeBatch()`) runs more than one command. Inventory where it is enabled on Managed so you can reproduce it deliberately — and narrowly — on SaaS.

This setting is on the documented manual-migration list: *"Server-side service deep monitoring settings: Capture SQL bind variables"* ([Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration)). The SaaS Upgrade Assistant does not carry it over, so re-apply it on SaaS yourself.

**API rate limits** — the Dynatrace API returns **HTTP 429** when request-rate limits are exceeded. Bulk automation during migration (token recreation, configuration import, entity queries) should use backoff/retry rather than tight loops.

### Settings the SaaS Upgrade Assistant Does Not Carry Over

Dynatrace publishes the full list of environment settings to migrate by hand: *"To ensure a complete configuration migration, you need to check and manually migrate the additional settings listed below"* ([Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration)). Work through that list during discovery.

Some cluster-level safeguards are **not** migrated by the SaaS Upgrade Assistant. Record their Managed values during discovery and re-apply them manually during Prepare/Execute:

| Setting | Why it matters | Action |
|---------|----------------|--------|
| Overload prevention — max entry-point PurePaths/traces per process per minute | Protects against trace floods from a single process | Record the Managed value. On SaaS, trace volume is governed by Adaptive Traffic Management, which works differently (*"The method of Adaptive Traffic Management on Dynatrace SaaS is different from Dynatrace Managed"*); review it there |
| Overload prevention — max user actions per minute (RUM) | Caps RUM ingestion spikes | Record and re-apply on SaaS (*"Plan to set up RUM overload prevention to match your requirements in your Dynatrace SaaS environment."*) |

### SaaS Security and Privacy Review

Identity, notification, and data-control surfaces differ on SaaS. Confirm each during discovery:

| Area | Managed | SaaS | Implication |
|------|---------|------|-------------|
| **SSO federation** | SAML, LDAP | **SAML 2.0** federation (plus SCIM provisioning) is what Dynatrace documents for SaaS; LDAP directories via SCIM | Plan SAML 2.0 through your IdP; the IdP must sign the **entire SAML message** (M2S-04 § 3). |
| **Outbound email (SMTP)** | Custom SMTP server (CMC) | SaaS sends email only through the Dynatrace email service (no custom SMTP) | If you need your own mail path, route to an internal relay via a webhook or Workflow action. |
| **Data-subject rights** | — | **Sensitive Data Center** app (formerly Privacy Rights): export and delete a specific end user's personal data through an auditable workflow with assignees and reviewers. It currently covers **Grail logs only** — other data types are not supported | Use this surface for GDPR/CCPA export and deletion requests. |
| **Network access control** | — | **IP allow-list** (CIDR) for UI and API | Caveat: it protects the latest Dynatrace UI and API only — it does **not** block the previous Dynatrace UI or any API on `*.live.dynatrace.com` (ingest APIs included), nor OneAgent and ActiveGate data ingest traffic. |
| **Dynatrace Support access** | Customer-grantable | Role-based and approved internally; *"restricted to the Dynatrace corporate network and requires multi-factor authentication when accessed remotely"*; *"every access and all changes are audit logged"*. The data-security page documents no customer grant/deny toggle | Governance shifts from a prospective switch to auditable, least-privilege access. |

> <sub>**Sources:** [Adaptive Traffic Management — classic license (DT docs)](https://docs.dynatrace.com/docs/shortlink/adaptive-traffic-management-saas-classic), [Adaptive Traffic Management — DPS (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/adaptive-traffic-management/adaptive-traffic-management-saas-dps) — *"In many cases, this results in a trace capture rate of 100% of all possible traces."*, [Support for SQL bind variables (DT docs)](https://docs.dynatrace.com/latest/observe/distributed-tracing/use-cases/support-for-sql-bind-variables), [SAML SSO (DT docs)](https://docs.dynatrace.com/docs/shortlink/access-saml), [up-plan (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/up-plan/overview), [Pre-upgrade information (DT docs)](https://docs.dynatrace.com/managed/best-practices/up-information) — *"SSO with SAML/SCIM; LDAP via SCIM"*, [Email workflow action (DT docs)](https://docs.dynatrace.com/docs/shortlink/email-integration), [Sensitive Data Center (DT docs)](https://docs.dynatrace.com/docs/shortlink/privacy-rights) — *"Sensitive Data Center currently supports export, deletion, and cleanup of Grail logs. Other data types are not supported."*, [Record deletion in Grail (DT docs)](https://docs.dynatrace.com/docs/shortlink/record-deletion-in-grail), [IP allow-listing (DT docs)](https://docs.dynatrace.com/docs/shortlink/ip-allowlist) — *"Access to the previous Dynatrace web UI and APIs (this includes all APIs on the `*.live.dynatrace.com` domain, including the ingest APIs)"* and *"Data ingest traffic of ActiveGates and OneAgents"*, [Data security controls (DT docs)](https://docs.dynatrace.com/docs/shortlink/data-security-controls), [Settings that require manual migration (DT docs)](https://docs.dynatrace.com/managed/shortlink/up-migrate-cfg#settings-that-require-manual-migration), [Pre-upgrade information (DT docs)](https://docs.dynatrace.com/managed/best-practices/up-information).</sub>

<a id="step-completion-checklist"></a>

## 7. Step Completion Checklist

Before proceeding to Step 2, confirm that you have completed each item:

| Checkpoint | Status |
|-----------|--------|
| SaaS benefits documented and shared with stakeholders | [ ] |
| Current environment inventory complete (hosts, services, applications, synthetics) | [ ] |
| OneAgent version spread assessed (any agents outside support window identified) | [ ] |
| ActiveGate inventory documented | [ ] |
| Migration use cases and goals documented with success metrics | [ ] |
| SaaS Upgrade Assistant requirements understood (version, IAM, installation) | [ ] |
| Non-portable items identified and manual recreation plan noted | [ ] |
| Historic data limitation communicated to stakeholders | [ ] |
| Product safeguards and limits reviewed (ATM capture behavior, SQL bind-variable capture, API rate limits) | [ ] |
| Overload-prevention settings inventoried (RUM limit to re-apply on SaaS; trace limit reviewed against Adaptive Traffic Management) | [ ] |
| SaaS security review complete (SSO surface, custom SMTP, Sensitive Data Center, IP allow-list, support-access model) | [ ] |

## Next Step

> **M2S-02: Step 2 — Strategize** — Define your migration approach, timeline, and risk assessment. Choose between big-bang and phased migration, plan your parallel-run period, and identify dependencies and risks.

### Additional Resources

- [SaaS Upgrade Assistant Documentation](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview)
- [SaaS Upgrade Assistant on Dynatrace Hub](https://www.dynatrace.com/hub/detail/saas-upgrade-assistant/)
- [Upgrading from Dynatrace Managed to SaaS](https://www.dynatrace.com/platform/saas-upgrade/)
- [Grail Data Lakehouse](https://docs.dynatrace.com/latest/operate/dynatrace-grail)
- [DQL Reference](https://docs.dynatrace.com/latest/reference/dynatrace-query-language)

---

## Summary

In Step 1, you:

- Documented the key benefits of Dynatrace SaaS compared to Managed
- Inventoried your current environment (hosts, services, applications, synthetics, ActiveGates)
- Confirmed your migration use cases and goals with measurable success criteria
- Understood the SaaS Upgrade Assistant as the primary migration tool
- Identified what migrates automatically, what requires manual recreation, and what data does not transfer
- Reviewed product safeguards, platform limits, and the SaaS security/privacy surface (capture rates, SSO, notifications, privacy controls, support-access model)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
