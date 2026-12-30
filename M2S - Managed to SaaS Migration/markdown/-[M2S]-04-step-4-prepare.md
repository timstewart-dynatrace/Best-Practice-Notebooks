# M2S-04: Step 4 — Prepare: Readiness and Pre-Migration

> **Series:** M2S — Managed to SaaS Migration | **Notebook:** 4 of 9 | **Phase:** Upgrade | **Step:** Prepare | **Created:** March 2026 | **Last Updated:** 12/30/2026

With the target architecture designed, it is time to prepare everything needed for migration execution. This step ensures your SaaS tenant is provisioned, identity is configured, ActiveGates are deployed in parallel, and rollback procedures are tested—so that when you flip the switch in Step 5, there are no surprises.

> **M2S Migration Journey — 3 Phases / 9 Steps**
>
> **Plan:** 1. Discover | 2. Strategize | 3. Design
>
> **Upgrade:** **4. Prepare** | 5. Execute | 6. Integrate
>
> **Run:** 7. Enable | 8. Expand | 9. Optimize
---

## Table of Contents

1. [Licensing and Contract Alignment](#licensing-and-contract-alignment)
2. [SaaS Tenant Provisioning](#saas-tenant-provisioning)
3. [SSO and Identity Setup](#sso-and-identity-setup)
4. [ActiveGate Provisioning](#activegate-provisioning)
5. [SaaS Upgrade Assistant Setup](#saas-upgrade-assistant-setup)
6. [Network Zones in the SaaS Tenant](#network-zone-recreation)
7. [Configuration Freeze](#configuration-freeze)
8. [Rollback Procedure](#rollback-procedure)
9. [Readiness Checklist](#readiness-checklist)

---

## Prerequisites

Before starting this notebook, you should have:

| Requirement | Description |
|-------------|-------------|
| **Steps 1–3 completed** | Discovery inventory, migration strategy, and target architecture designed |
| **Dynatrace account team contact** | For licensing coordination and tenant provisioning |
| **Identity provider access** | Admin access to your SAML IdP (Azure Entra, Okta, etc.) |
| **Infrastructure access** | Ability to deploy new ActiveGate VMs/instances |
| **Network changes approved** | Firewall rules from Design step implemented or in progress |
| **Managed cluster version** | Align to the same *major* version as the target SaaS tenant (docs state no fixed minimum — verify the current requirement) |
| **Permissions** | To run the DQL cells on the SaaS tenant: `storage:smartscape:read`, `storage:system:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

---

## Learning Objectives

By the end of this notebook, you will:

- Understand the licensing considerations for a dual-run migration period
- Provision and configure a SaaS tenant in the correct region
- Set up SAML SSO and initial IAM groups and policies
- Deploy SaaS-connected ActiveGates in parallel with Managed AGs
- Install the SaaS Upgrade Assistant and import a Managed configuration archive
- Confirm or create network zones in the SaaS tenant
- Implement a configuration freeze on the Managed environment
- Document and test a rollback procedure
- Complete the readiness checklist before proceeding to Execute

---

> **Order of Operations — You Are Here**
>
> This notebook covers operations **2-3** of the 11-step Order of Operations (see **M2S-02: Step 2 — Strategize**) defined in Step 2:
>
> | # | Operation | Status |
> |---|-----------|--------|
> | 1 | Assess — Inventory current environment | Step 1: Discover ✅ |
> | **2** | **Provision — SaaS tenant and access (SSO)** | **This notebook** |
> | **3** | **Install — New ActiveGates in parallel** | **This notebook** |
> | 4 | Migrate — Configuration and integrations | Step 5: Execute |
> | 5 | Rebuild — Dashboards, zones, alerts | Step 5: Execute |
> | 6 | Redirect — OneAgents to SaaS | Step 5: Execute |
> | 7 | Reconnect — Integrations and extensions | Step 6: Integrate |
> | 8 | Migrate — Remaining config and integrations | Step 6: Integrate |
> | 9 | Validate — Data flow and performance | Step 9: Optimize |
> | 10 | Cutover — Full switch to SaaS | Step 9: Optimize |
> | 11 | Decommission — Managed environment | Step 9: Optimize |

<a id="licensing-and-contract-alignment"></a>
## 1. Licensing and Contract Alignment

Before any technical work begins, coordinate with your Dynatrace account team to ensure licensing covers the migration period.

### 1.1 Dual-Run Licensing

During migration, both the Managed environment and the SaaS tenant are active simultaneously. In community practice, this **dual-run period** lasts roughly 2–4 weeks (M2S-02 § 7), depending on the size and complexity of your environment. Verify the window against your own baseline readiness.

| Consideration | Detail |
|---------------|--------|
| **Overlap period** | Plan for 2–4 weeks of parallel operation |
| **DPS model** | SaaS uses Dynatrace Platform Subscription (DPS) |
| **Managed licensing** | Existing Managed license remains active during migration |
| **DPS for Hybrid** | If the Managed account is on DPS, one DPS license can cover both accounts. The page lists *"You want to migrate your Managed deployment to SaaS."* as a case it fits ([DPS for Hybrid (DT docs)](https://docs.dynatrace.com/latest/administer/license/dps-for-hybrid)) |
| **Budget impact** | Account for additional cost during overlap |
| **Account team** | Coordinate timing so both licenses are active simultaneously |

> **Important:** Do not let the Managed license expire before all agents are migrated. If the Managed license lapses during migration, OneAgents still connected to Managed will stop reporting.

> **Complimentary overlap licensing:** Dynatrace may provide, on request, additional SaaS licenses at no charge during the upgrade. They cover only the workloads and settings being migrated, and only for the upgrade period, up to six months. Confirm the scope and duration with your account team when you plan the dual-run window above.
>
> <sub>**Sources:** [Plan deployment upgrade (DT docs, Managed)](https://docs.dynatrace.com/managed/best-practices/up-plan/overview) — *"Dynatrace may provide, upon request, additional licenses for Dynatrace SaaS that can be used at no charge during your upgrade process."*; *"SaaS licenses can only be used for the workloads and settings that are being migrated and are provided only during the period of the upgrade, up to six months."*</sub>

### 1.2 DPS (Dynatrace Platform Subscription)

SaaS uses the DPS consumption model. Key differences from Managed licensing:

| Aspect | Managed | SaaS (DPS) |
|--------|---------|------------|
| **Billing unit** | Host units (HU), or DPS | DPS credits |
| **Consumption model** | Fixed capacity (HU), or consumption-based (DPS) | Consumption-based |
| **Data retention** | Managed by customer | Configurable per Grail bucket (Grail metrics: 15 months included by default) |
| **Grail storage** | N/A (Managed uses Cassandra) | Consumed under DPS through Retain capabilities. For example, *"Only data you keep beyond day 462 generates Metrics - Retain consumption"* ([Metrics (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics)) |

### 1.3 Timeline Coordination

| Milestone | Action |
|-----------|--------|
| T-4 weeks | Confirm dual-run licensing with account team |
| T-2 weeks | SaaS tenant provisioned and accessible |
| T-1 week | All preparation complete (this notebook) |
| T-0 | Begin agent migration (Step 5) |
| T+2–4 weeks | Complete migration, decommission Managed |

---

<a id="saas-tenant-provisioning"></a>
## 2. SaaS Tenant Provisioning

Your Dynatrace account team provisions the SaaS tenant. You must provide key decisions before provisioning begins.

### 2.1 Provisioning Decisions

| Decision | Options | Impact |
|----------|---------|--------|
| **Cloud provider** | AWS, Azure or Google Cloud | Determines underlying infrastructure and the regions on offer |
| **Data residency region** | One of the regions listed on the data-security-controls page | **Treat as permanent** — moving means a new tenant |
| **Azure Native** | Azure Native Dynatrace Service (if applicable) | Simplified billing via Azure Marketplace |

> **Critical:** The data residency region is permanent. Confirm your choice with compliance, legal, and security teams before requesting provisioning. Moving to a different region later requires a new tenant and full re-migration.

### 2.2 Azure Native Dynatrace Service

If your organization uses Azure, consider the Azure Native Dynatrace Service:

| Benefit | Detail |
|---------|--------|
| **Marketplace billing** | Dynatrace costs appear on your Azure invoice |
| **Simplified provisioning** | Create Dynatrace resources directly in Azure portal |
| **Native integration** | Automatic log and metric forwarding from Azure resources |
| **Single sign-on** | Leverage existing Azure Entra ID without separate SAML config |

> **New or existing environment:** It either creates a new environment and account (*"Azure Native Dynatrace Service creates a new Dynatrace environment and account."*), or links an existing environment on this condition: *"The Dynatrace environment runs on Azure and isn't already linked to another Azure subscription."* The linked environment and the Azure resource must be in the same region.

> **Marketplace and DPS for Hybrid:** the DPS for Hybrid page lists, under *When DPS for Hybrid is not for you*: *"You have purchased one of your DPS licenses via a marketplace"*, and *"DPS for Hybrid can't share license information between accounts on different marketplaces."* Before you pair Azure Native billing with the § 1.1 DPS for Hybrid overlap, confirm with your Dynatrace account team how the two licenses fit.
>
> <sub>**Sources:** [DPS for Hybrid (DT docs)](https://docs.dynatrace.com/latest/administer/license/dps-for-hybrid) — *"DPS for Hybrid can't share license information between accounts on different marketplaces."*</sub>

### 2.3 Initial Tenant Configuration

After the tenant is provisioned, configure these baseline settings:

| Setting | Location | Value |
|---------|----------|-------|
| **Timezone** | Account Management > Settings > Environments | Required per environment, but informational: it affects only report generation for dashboard subscriptions |
| **Data retention** | Grail bucket configuration | Set retention per bucket for logs, spans and metrics; Grail metrics include 15 months by default and a metrics bucket can be extended up to 10 years (retention beyond day 462 bills Metrics Retain) |
| **Session timeout** | Not configurable | SaaS user sessions end after 1 hour of inactivity and 12 hours at most (system-wide, non-adjustable); tell users before cutover |

> <sub>**Sources:** [Account Management settings (DT docs)](https://docs.dynatrace.com/latest/administer/account-management-settings) — *"The time zone setting here is informational and does not affect any Dynatrace functionality other than report generation for dashboard subscriptions"*; [Data retention periods (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/data-retention-periods) — *"Select the desired retention period for your logs in the bucket configuration."*, *"Select the desired retention period for your traces in the bucket configuration."*; [Metrics powered by Grail FAQ (DT docs)](https://docs.dynatrace.com/latest/observe/metrics/faq) — *"Grail metrics come with 15 months of included retention at 1-minute granularity by default. This retention can be increased to up to 10 years."*; [Metrics (DPS) (DT docs)](https://docs.dynatrace.com/latest/administer/license/telemetry/metrics) — *"Metrics retention is configured at the bucket level."*, *"Only data you keep beyond day 462 generates Metrics Retain consumption."*</sub>

> **Decide Grail bucket strategy before any logs flow — it is largely irreversible.** The **Data retention** row above is set per bucket. For a log-heavy migration the higher-leverage decision is your **custom Grail bucket layout**: which log sources land in which buckets, each bucket's retention, and its query-billing model. Records cannot be moved between buckets after ingest, and a bucket's name and class (live/historic) are fixed at creation, while retention and the query-billing model can be changed later — so this must be designed *before* Step 5 redirects high-volume log sources (otherwise everything lands in `default_logs` and cannot be re-bucketed later). Design it now against **ORGNZ-03: Bucket Strategy and Design** and **OPLOGS-04: Buckets & Data Governance**, and plan to route logs via the OpenPipeline **Storage** stage.
>
> <sub>**Sources:** [Use Grail buckets to partition data (DT docs)](https://docs.dynatrace.com/latest/operate/setup/partition-data) — *"you can't move data between buckets once it's been ingested"*; [Create a bucket (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-management-v1/bucket-post) — *"The bucket name can't be edited or changed at a later time."*; [Update a bucket (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-management-v1/bucket-id-put) — `bucketClass`: *"The class of the bucket. Read-only after creation."*; `includedQueryLimitDays`: *"The period in days in which queries from the bucket are included in the pricing model."*; `retentionDays` is an updatable field.</sub>

### 2.4 Verify Tenant Access

Confirm all migration team members can access the new tenant:

| Endpoint | Test |
|----------|------|
| `https://{tenant-id}.live.dynatrace.com` | Browser login succeeds |
| `https://{tenant-id}.apps.dynatrace.com` | Apps platform loads |
| `https://{tenant-id}.live.dynatrace.com/api/v1/time` | API responds with server time |

```bash
# Verify API access
curl -s "https://{tenant-id}.live.dynatrace.com/api/v1/time" \
  -H "Authorization: Api-Token {token}" | python3 -m json.tool
```

### 2.5 Request Feature Flags (if needed)

In community practice, migration teams report that some SaaS capabilities had to be enabled on the new tenant through a Dynatrace Support request; the Dynatrace upgrade pages do not describe per-tenant feature flags, so treat this as a check rather than a documented step. If your target design depends on a feature that is not visible in the freshly provisioned tenant, raise a Dynatrace Support request during preparation so it is enabled before Step 5 (Execute) — do not wait until cutover to discover a gap.

> <sub>**Sources:** [IAM limits (DT docs)](https://docs.dynatrace.com/latest/administer/iam-limits) — *"The following limits are system-wide and non-adjustable."*; [Buy Azure Native Dynatrace Service (DT docs)](https://docs.dynatrace.com/latest/adopt/azure-marketplace/buy) — *"Azure Native Dynatrace Service creates a new Dynatrace environment and account."*; [Set up Azure Native Dynatrace Service (DT docs)](https://docs.dynatrace.com/latest/adopt/azure-marketplace/set-up) — *"The Dynatrace environment runs on Azure and isn't already linked to another Azure subscription."*</sub>

---

<a id="sso-and-identity-setup"></a>
## 3. SSO and Identity Setup

Dynatrace documents SAML 2.0 federation for SaaS single sign-on. If your Managed environment uses LDAP, this is the point where you transition to SAML.

> **Before you turn on federation, create a fallback account.** The documented SAML setup starts with it: a non-federated user (an email address on a different domain from the one you are federating) in a group that has *View and manage users and groups* permission. If sign-in breaks mid-migration, that account signs in and fixes or disables the configuration.
>
> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"Your fallback account must be a non-federated user account belonging to a group that has View and manage users and groups permission and isn't covered by the federated sign-in."*; *"If you experience trouble, use the fallback user account you created earlier to sign in and change the configuration or disable federation."*</sub>

### 3.1 SAML 2.0 Configuration Requirements

| Requirement | Detail |
|-------------|--------|
| **Protocol** | SAML 2.0 |
| **IdP signing** | Must sign the **entire SAML message** (not just the assertion) |
| **Name ID** | Required: `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` |
| **Attributes** | First name, last name, email, groups |
| **SP Entity ID** | Provided by Dynatrace during SAML setup |
| **ACS URL** | Provided by Dynatrace during SAML setup |

> **Critical:** If the IdP signs only the SAML assertion (not the full message), sign-in fails with `400 Bad Request`. **Microsoft Entra ID signs only the assertion by default** for most gallery applications — set the enterprise application's signing option to **Sign SAML response and assertion**. For other IdPs (Okta, PingFederate, ADFS), verify the equivalent setting explicitly.
>
> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"The entire SAML message must be signed (signing only SAML assertions is insufficient and generates a 400 Bad Request response)."*; *"The NameIdFormat must be urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"*; [Advanced certificate signing options in a SAML token (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/certificate-signing-options) — *"This default option is set for most of the gallery applications."*.</sub>

### 3.2 Azure Entra ID Configuration

For organizations using Azure Entra ID as their IdP:

| Step | Action |
|------|--------|
| 1 | Create Enterprise Application for Dynatrace SSO |
| 2 | Configure SAML settings with SP Entity ID and ACS URL; set **Signing Option** to *Sign SAML response and assertion* |
| 3 | Map attributes: UPN, email, first name, last name |
| 4 | **Filter group claims** to Dynatrace-related groups only |
| 5 | Assign users and groups to the application |
| 6 | Test SSO login |

> **Warning:** Azure Entra has a **150-group limit** per SAML token. If a user belongs to more than 150 groups, the token will contain a group overage claim instead of individual group IDs. Always filter group claims to include only Dynatrace-relevant groups.
>
> <sub>**Sources:** [Group claims (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims) — *"The number of groups emitted in a token is limited to 150 for SAML assertions and 200 for JWT, including nested groups."*</sub>

### 3.3 DNS Domain Validation

Dynatrace requires domain validation for SSO:

| Step | Action |
|------|--------|
| 1 | Add your email domain in Dynatrace Account Management |
| 2 | Add the provided TXT record to your DNS |
| 3 | Wait for DNS propagation (typically minutes, up to 24 hours) |
| 4 | Verify domain in Dynatrace Account Management |

> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/docs/shortlink/access-saml) — *"It typically takes a few minutes for a record to propagate through the DNS system and the value to become available for Dynatrace to verify. In some cases, it may take up to 24 hours."*</sub>

### 3.4 Test SSO Login

Before proceeding, verify SSO works end-to-end:

1. Open an incognito/private browser window
2. Go to your tenant URL first (`https://{tenant-id}.apps.dynatrace.com`); that is how Dynatrace SSO gets the federation context and redirects you to your IdP
3. Authenticate via your IdP
4. Verify you land in the Dynatrace tenant with correct permissions

> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"To test an Account or Environment federation, go to the tenant URL first, because that's how Dynatrace SSO gets the context"*.</sub>

> **Tip:** Test with at least one user from each IAM group to confirm group-based policy assignment works correctly.

### 3.5 Initial IAM Groups and Policies

Create the IAM structure designed in Step 3. At minimum:

| Group | Policy (example: default policies) | Purpose |
|-------|--------|---------|
| `migration-admins` | Admin User (account level) + account management permissions | Migration team full access |
| `platform-admins` | Admin User (environment level) | Day-to-day administration |
| `sre-team` | Pro User | SRE operations access |
| `viewers` | Standard User | Read-only stakeholders |

Bind a data policy as well — default policies grant feature access; data policies *"control access to data types in Grail"*.

> <sub>**Sources:** [Default policies (DT docs)](https://docs.dynatrace.com/latest/administer/access-management/default-policies) — Admin User: *"Grants administrative access across all Platform Services."*; Pro User: *"Grants advanced permissions to build, deploy, and run fully featured Dynatrace Apps and automated workflows"*; Standard User: *"Grants access to Dynatrace environment and run Dynatrace Apps."*; *"control access to data types in Grail"*.</sub>

> **Note:** These are starting groups. Refine IAM after migration is complete (the **IAM** series covers policy design). The goal here is to have enough access for migration activities.

---

<a id="activegate-provisioning"></a>
## 4. ActiveGate Provisioning

Deploy new SaaS-connected ActiveGates **in parallel** with your existing Managed ActiveGates. This ensures continuous monitoring during migration and provides an easy rollback path.

### 4.1 Parallel Deployment Strategy

| Phase | Managed AGs | SaaS AGs | OneAgents Point To |
|-------|-------------|----------|--------------------|
| **Pre-migration (now)** | Running | Deploying | Managed AGs |
| **During migration** | Running | Running | Gradually shifting to SaaS AGs |
| **Post-migration** | Decommissioning | Running | SaaS AGs |

### 4.2 ActiveGate Installation

Install ActiveGates connected to the SaaS tenant. Use the sizing from your Design step.

```bash
# Download ActiveGate installer from SaaS tenant
curl -o Dynatrace-ActiveGate-Linux.sh \
  "https://{tenant-id}.live.dynatrace.com/api/v1/deployment/installer/gateway/unix/latest" \
  -H "Authorization: Api-Token {paas-token}"

# Install with network zone assignment
sudo /bin/sh Dynatrace-ActiveGate-Linux.sh \
  --set-network-zone={zone-name}
```

> **Deprecation note (SaaS 1.343, rollout start 07/14/2026):** this classic ActiveGate deployment API (`/api/v1/deployment/installer/gateway/...`) is **deprecated** in favor of the Latest Dynatrace deployment API. Its new ActiveGate deployment endpoints accept platform tokens and use fine-grained permission scopes. Verify that your tenant runs SaaS 1.343 or later before relying on them. The classic endpoint still works during the deprecation period — use it for in-flight migrations, but point new automation at the new deployment API.
>
> <sub>**Sources:** [SaaS 1.343 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-343) — *"We've deprecated the ActiveGate deployment API, which includes endpoints such as /api/v1/deployment/installer/gateway"*, *"Use the latest Dynatrace deployment API instead."*; *"You can now use platform tokens to authenticate against ActiveGate and OneAgent fleet management API endpoints, including new ActiveGate deployment APIs."*; *"The new deployment endpoints also use fine-grained permission scopes for better auditability."*</sub>

### 4.3 Network Zone Assignment

Assign each AG to the correct network zone during installation:

```bash
# Assign during installation (recommended)
sudo /bin/sh Dynatrace-ActiveGate-Linux.sh --set-network-zone=datacenter-east

# Or assign after installation (ActiveGate 1.333+)
sudo agctl network-zone set datacenter-east
# ...or in /var/lib/dynatrace/gateway/config/custom.properties:
#   [connectivity]
#   networkZone = datacenter-east
# Then restart: sudo systemctl restart dynatracegateway
```

### 4.4 ActiveGate Groups

Create AG groups as designed in Step 3:

| Group | Purpose | Configuration |
|-------|---------|---------------|
| `production-routing` | Route production OneAgent traffic | Default group for production zones |
| `nonprod-routing` | Route non-production traffic | Default group for non-production zones |
| `extensions` | Extensions 2.0 execution | Host-based AGs only |
| `synthetic` | Private synthetic monitoring | Dedicated synthetic AGs |

> **Reminder:** Plan host-based ActiveGates for Extensions 2.0. The documented Kubernetes path covers SQL extensions run through the Dynatrace Operator (M2S-03 § 3.4).

### 4.5 Validate AG Connectivity

After deploying each ActiveGate, verify it appears in the SaaS tenant and is healthy.

```dql
// Verify ActiveGates connected to SaaS tenant
smartscapeNodes "ACTIVEGATE"
| fields name, version = dt.active_gate.version, zone = dt.network_zone.id, is_containerized
| sort name asc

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

```dql
// Verify ActiveGate distribution across network zones
smartscapeNodes "ACTIVEGATE"
| summarize agCount = count(), by:{dt.network_zone.id}
| sort agCount desc

// Correction (verified 07/2026): this cell previously ran `fetch dt.entity.active_gate` and
// carried a note claiming Smartscape had no ActiveGate node. Both were wrong. There is NO classic
// ActiveGate entity type in any spelling (active_gate, environment_active_gate,
// environment_activegate), so the classic query returned zero rows in every tenant —
// indistinguishable from "no ActiveGates deployed". `smartscapeNodes "ACTIVEGATE"` (no
// underscore) is the working path, and it works on tenants today.
// Field maps: entity.name → name, softwareVersion → dt.active_gate.version,
// networkZone → dt.network_zone.id.
```

### 4.6 Connectivity Validation Checklist

| Check | Command | Expected Result |
|-------|---------|----------------|
| AG → SaaS | `curl -v https://{tenant-id}.live.dynatrace.com` from AG host | HTTP 200 |
| AG appears in tenant | DQL query above returns the AG | AG listed with correct zone |
| AG version current | Compare version to latest available | Within 1–2 minor versions |
| AG health | Dynatrace UI > Deployment status | Green / Healthy |

---

<a id="saas-upgrade-assistant-setup"></a>
## 5. SaaS Upgrade Assistant Setup

The [SaaS Upgrade Assistant](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview) is a Dynatrace app that automates configuration migration from Managed to SaaS. Install and connect it now so it is ready for Step 5 (Execute).

### 5.1 Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Managed cluster version** | No fixed minimum in the SaaS Upgrade Assistant docs; align to the same *major* version as the target SaaS tenant, and verify the current requirement in docs |
| **Version alignment** | Export from the same **major** version as the target SaaS environment to avoid false-positive migration failures (docs example: Managed 1.284.x → SaaS 1.284.x) |
| **IAM policy** | `upgrade-assistant:environments:write` (operate the app) + `app-engine:apps:install` (install the Hub app) assigned to migration users |
| **Token scopes** | Let the app create the token (§ 5.3, step 5). A token you create yourself needs every scope the app lists; the Hub release notes added `Read network zones`, `Write network zones`, `Capture request data` (network-zone and request-attribute support), then in 1.6.3 *"Application Protection API and Security Problems API scopes"* |

### 5.2 Installation Steps

| Step | Action |
|------|--------|
| 1 | Open the Dynatrace Hub in your **SaaS tenant** |
| 2 | Search for "SaaS Upgrade Assistant" |
| 3 | Install the app |
| 4 | Grant the required IAM policy to migration users |
| 5 | Open the app. It is ready to import a configuration archive (§ 5.3) |

### 5.3 Export the Managed Configuration and Upload It

The Upgrade Assistant does not connect to the Managed cluster. It works from a **configuration archive** that you export from the Cluster Management Console and upload to the app:

| Step | Action |
|------|--------|
| 1 | Sign in to the Managed **Cluster Management Console** |
| 2 | Go to **Environments** and select the environment to migrate |
| 3 | Select **Export configuration**, confirm, and store the archive locally |
| 4 | In the SaaS tenant, open the SaaS Upgrade Assistant and import the archive |
| 5 | Open **Settings** (cog icon), select **Create token** or provide your own token, then **Save** |
| 6 | Review the configurations it lists, grouped by type |

> <sub>**Sources:** [up-plan (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/up-plan/overview), [SaaS Upgrade Assistant (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview) — export from the CMC *Environments* page, then import, review, edit and deploy in the app; [SaaS Upgrade Assistant (Dynatrace Hub)](https://www.dynatrace.com/hub/detail/saas-upgrade-assistant/) — *"the required token's scope was extended to "Read network zones", "Write network zones", and "Capture request data""*; *"Select the Create token to auto-generate an authorization token or provide the one you created."*; 1.6.3: *"Add Application Protection API and Security Problems API scopes to the token."*</sub>

### 5.4 Verify the Import

After the upload, confirm the app lists configurations for the environment you exported, and that the archive came from a Managed version aligned with the SaaS tenant (§ 5.1).

> **Tip:** Upload and review now, but do **not** deploy any configurations yet. Configuration migration happens in Step 5. Export a fresh archive just before Step 5 if anything changed on Managed since — the configuration freeze (§ 7) is what keeps that delta small. The Assistant deletes the upgrade status and any uploaded configuration after 30 days of inactivity, so re-upload the archive if more than 30 days pass before Step 5.
>
> <sub>**Sources:** [SaaS Upgrade Assistant (DT Managed docs)](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview) — *"The upgrade status and any uploaded configurations will be deleted after 30 days of inactivity."*</sub>

### 5.5 Review Configuration Scope

The SaaS Upgrade Assistant groups configurations by type. Review the counts to validate against your Discovery inventory from Step 1:

| Configuration Type | Expected Count (from Step 1) | SUA Count | Match? |
|--------------------|------------------------------|-----------|--------|
| Management zones | | | [ ] |
| Auto-tagging rules | | | [ ] |
| Dashboards | | | [ ] |
| Alerting profiles | | | [ ] |
| Request attributes | | | [ ] |
| Service detection rules | | | [ ] |
| SLOs | | | [ ] |

> **Cluster-level safeguards:** in community practice, cluster overload-prevention settings — the maximum entry-point PurePaths/traces per process per minute and the maximum user actions per minute (RUM) — are reported as not carried by the export. For the RUM limit, the upgrade planning page says *"Plan to set up RUM overload prevention to match your requirements in your Dynatrace SaaS environment."* Re-apply the value you inventoried in Step 1. For the per-process trace limit, the same page says *"The method of Adaptive Traffic Management on Dynatrace SaaS is different from Dynatrace Managed"*: review trace volume in Adaptive Traffic Management on the SaaS tenant.

---

<a id="network-zone-recreation"></a>
## 6. Network Zones in the SaaS Tenant

Network zones are among the configuration types the SaaS Upgrade Assistant migrates — its Hub listing names *network zones* in the supported list. Either way, every zone your agents will use must exist in the SaaS tenant, with SaaS ActiveGates assigned to it, **before** you redirect any OneAgent. Confirm the zones arrived with the archive; create any that did not.

> <sub>**Sources:** [SaaS Upgrade Assistant (Dynatrace Hub)](https://www.dynatrace.com/hub/detail/saas-upgrade-assistant/) — lists *network zones* among the configurations the app supports.</sub>

### 6.1 What Has to Be True Before Agents Move

| Check | Detail |
|--------|--------|
| **Zones exist in SaaS** | Imported by the Upgrade Assistant or created by hand |
| **SaaS ActiveGates assigned** | Managed ActiveGates do not connect to the SaaS tenant — the new ones carry the zones |
| **Alternative zones and fallback mode set** | Decide where traffic goes if a zone's ActiveGates are down (M2S-03 § 2) |
| **Names match** | OneAgents keep their `--set-network-zone` value across the redirect, so SaaS zone names must match the Managed ones unless you reassign agents |

### 6.2 Create Zones in SaaS

Create any zone the archive did not carry.

**Turn network zones on first:** go to **Settings > Preferences > Network zones** and turn on **Enable network zones in this environment**. Then create zones with the Settings 2.0 API below, and review them under **Deployment Status > Network zones**.

In Latest Dynatrace, you can also manage network zones centrally under **Settings > Fleet management > Network zones** to view, edit, or create them.

> <sub>**Sources:** [Network zones basic information (DT docs)](https://docs.dynatrace.com/classic/administer/network-zones-classic/network-zones-basic-info) — *"To activate network zones Go to Settings and select Preferences > Network zones. Turn on Enable network zones in this environment."*; *"To get an overview of network zones, use the Settings API or go to Deployment Status and select Network zones."*; [Configure ActiveGate (DT docs)](https://docs.dynatrace.com/latest/ingest/dynatrace-activegate/configuration/configure-activegate) — *"you can manage network zones centrally by going to Settings > Fleet management > Network zones to view, edit, or create network zones"*</sub>

> **API 1.339 deprecation (May 2026):** the `/api/v2/networkZones` endpoints are deprecated in favor of the Settings 2.0 schema `builtin:networkzones.zones`. Prefer the Settings 2.0 form below for new automation; the legacy endpoint still works during the deprecation period.

**Via Settings 2.0 API (recommended):**

```bash
# Create a network zone via Settings 2.0
curl -X POST "https://{tenant-id}.live.dynatrace.com/api/v2/settings/objects" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: application/json" \
  -d '[{
    "schemaId": "builtin:networkzones.zones",
    "scope": "environment",
    "value": {
      "id": "datacenter-east",
      "description": "Primary datacenter in East region",
      "alternativeZones": ["datacenter-west"],
      "fallbackMode": "ANY_ACTIVE_GATE"
    }
  }]'
# id, alternativeZones (may be empty) and fallbackMode are required. Needs settings.write.
```

**Via legacy Configuration API (deprecated, still functional during deprecation window):**

```bash
# Create (or update) a network zone — PUT to the zone's ID; needs networkZones.write
curl -X PUT "https://{tenant-id}.live.dynatrace.com/api/v2/networkZones/datacenter-east" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Primary datacenter in East region",
    "alternativeZones": ["datacenter-west"]
  }'
```

> <sub>**Sources:** [Network zones - Settings API (DT docs)](https://docs.dynatrace.com/classic/administer/network-zones-classic/manage-via-settings-api) — `fallbackMode` *"Valid values: ANY_ACTIVE_GATE (default), ONLY_DEFAULT_ZONE, NONE"*; [PUT a network zone (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/network-zones/network-zones-id-put); [Dynatrace API 1.339 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-api/sprint-339) — *"The `/networkZones` endpoints are deprecated."*; [Configure ActiveGate (DT docs)](https://docs.dynatrace.com/latest/ingest/dynatrace-activegate/configuration/configure-activegate) — `networkZone` *"Defines the network zone to which the ActiveGate belongs."*</sub>

### 6.3 Assign ActiveGates to Zones

If you deployed AGs with `--set-network-zone` during installation (Section 4), they are already assigned. Otherwise, update the assignment:

```bash
# Update AG network zone after installation (ActiveGate 1.333+)
sudo agctl network-zone set datacenter-east
# ...or in /var/lib/dynatrace/gateway/config/custom.properties:
#   [connectivity]
#   networkZone = datacenter-east
sudo systemctl restart dynatracegateway
```

### 6.4 Verify Zone Topology

```dql
// Verify network zone configuration and AG assignment
smartscapeNodes "ACTIVEGATE"
| fields name, zone = dt.network_zone.id
| sort zone asc, name asc

// Correction (verified 07/2026): this cell previously ran `fetch dt.entity.active_gate` and
// carried a note claiming Smartscape had no ActiveGate node. Both were wrong. There is NO classic
// ActiveGate entity type in any spelling (active_gate, environment_active_gate,
// environment_activegate), so the classic query returned zero rows in every tenant —
// indistinguishable from "no ActiveGates deployed". `smartscapeNodes "ACTIVEGATE"` (no
// underscore) is the working path, and it works on tenants today.
// Field maps: entity.name → name, softwareVersion → dt.active_gate.version,
// networkZone → dt.network_zone.id.
```

### 6.5 Zone Topology Validation

Compare the SaaS zone topology against your Design step:

| Zone Name | Alternative Zone | AGs Assigned | Matches Design? |
|-----------|------------------|--------------|-----------------|
| | | | [ ] |
| | | | [ ] |
| | | | [ ] |
| | | | [ ] |

> **Important:** Plan at least two ActiveGates per network zone for high availability. The Managed upgrade plan states a minimum per data center — *"Dynatrace best practices dictate at least two ActiveGates per data center, with additional instances added based on capacity requirements."* — and applying it per network zone is community practice. With one, an outage of that ActiveGate leaves the zone to its alternative zones and fallback mode, and under fallback mode *None*: *"If no ActiveGate in those zones is available, OneAgents don't send data to another zone."* Verify each zone's ActiveGate count and fallback mode before proceeding.
>
> <sub>**Sources:** [Network zones (DT docs)](https://docs.dynatrace.com/classic/administer/network-zones-classic/network-zones-basic-info), [Plan deployment upgrade (DT docs)](https://docs.dynatrace.com/managed/best-practices/up-plan/overview) — *"Dynatrace best practices dictate at least two ActiveGates per data center, with additional instances added based on capacity requirements."*</sub>

---

<a id="configuration-freeze"></a>
## 7. Configuration Freeze

Announce and enforce a configuration freeze on the Managed environment. This prevents configuration drift between the source (Managed) and target (SaaS) during migration.

### 7.1 What to Freeze

| Category | Freeze Scope |
|----------|-------------|
| **Dashboards** | No new dashboards or modifications to existing ones |
| **Alerting** | No new alerting profiles, metric events, or notification rules |
| **Settings** | No changes to management zones, auto-tagging, or service detection |
| **Monitoring config** | No changes to OneAgent features, deep monitoring, or anomaly detection |
| **RUM/Mobile** | No new web or mobile application definitions |

### 7.2 Exception Process

Some changes may be unavoidable during the freeze period:

| Exception Type | Approval Required | Documentation |
|----------------|-------------------|---------------|
| **Critical fix** | Migration lead | Document change and apply to both Managed and SaaS |
| **Security patch** | Security team + Migration lead | Apply to both environments |
| **New deployment** | Migration lead | Ensure monitoring config exists in both environments |

### 7.3 Communication Template

Send to all Dynatrace users and configuration owners:

> **Subject:** Dynatrace Configuration Freeze — Effective {date}
>
> As part of the Managed-to-SaaS migration, a configuration freeze is now in effect on the Managed environment. **Do not create or modify** dashboards, alerting rules, management zones, or any other configuration in the Managed tenant.
>
> All configuration changes during this period require approval from the migration lead. Contact {migration-lead-email} for exception requests.
>
> The freeze will remain in effect until the migration is complete (estimated {end-date}).

### 7.4 Freeze Verification

Monitor for unauthorized changes during the freeze period. The check runs in two places, with two different tools.

**On Managed (the frozen source), use the audit log API, not DQL.** Grail and DQL are not available on Managed. Configuration changes are recorded in the Environment API v2 audit log under the `CONFIG` category:

```bash
# Managed: configuration changes in the last 24 h
curl -s -G "https://{managed}/e/{env-id}/api/v2/auditlogs" \
  --data-urlencode 'filter=category("CONFIG")' \
  --data-urlencode 'from=now-24h' \
  -H "Authorization: Api-Token {MANAGED_TOKEN}"
```

Audit logging is disabled by default on Managed. Before the freeze starts, go to **Settings > Preferences > Log audit events** and turn on **Log all audit-related system events**, or the API returns an empty log. Managed keeps entries for 30 days.

The token needs the `auditLogs.read` scope.

**On SaaS (the target), use DQL.** Changes made directly in the SaaS tenant after the Upgrade Assistant run drift away from what was migrated. Settings changes are recorded as platform audit events in `dt.system.events`:

> <sub>**Sources:** [Audit logs API - GET audit log (DT Managed docs)](https://docs.dynatrace.com/managed/reference/api-environment-v2/audit-logs/auditlogs-get) — *"you need an access token with auditLogs.read scope"*; [Audit logs API (DT Managed docs)](https://docs.dynatrace.com/managed/administer/configuration/audit-logs-api) — *"Turn on Log all audit-related system events."*; *"Dynatrace retains audit logs for 30 days and automatically deletes them afterwards."*; [Audit logs (DT docs)](https://docs.dynatrace.com/latest/administer/data-security/audit-logs-grail).</sub>

```dql
// SaaS target: configuration changes in the last 24 h (Settings and document audit events)
// Do not run this on Managed — Grail and DQL are SaaS-only; use the audit log API shown above there
// Dashboards and notebooks are provider DOCUMENTS; the record does not say which.
// DOCUMENT_CREATE is included, but no such record was seen on the validation tenant (30 d, 12/15/2026).
fetch dt.system.events, from:-24h
| filter event.kind == "AUDIT_EVENT"
| filter event.provider == "SETTINGS"
    or (event.provider == "DOCUMENTS" and in(event.type, {"DOCUMENT_CREATE", "DOCUMENT_UPDATE", "DOCUMENT_DELETE"}))
| fields timestamp, event.provider, event.type, user.id, schema = details.dt.settings.schema_id
| sort timestamp desc
| limit 50
```

---

<a id="rollback-procedure"></a>
## 8. Rollback Procedure

Before executing the migration, document and test a rollback procedure. If issues arise during Step 5, you need to be able to revert OneAgents back to Managed quickly.

### 8.1 Rollback Approach

Rollback redirects OneAgents from the SaaS tenant back to the Managed environment:

| Component | Rollback Action |
|-----------|----------------|
| **OneAgent** | Redirect to Managed server URL |
| **ActiveGate** | No change needed (Managed AGs still running during dual-run) |
| **Configuration** | No change needed (Managed config is frozen, not deleted) |
| **Data** | Managed retains all historical data until decommissioned |

### 8.2 OneAgent Rollback Command

The key rollback command redirects the OneAgent back to Managed:

```bash
# Linux rollback — server, environment ID and tenant token change together
sudo /opt/dynatrace/oneagent/agent/tools/oneagentctl \
  --set-server="{managed-server-url}" \
  --set-tenant={managed-env-id} \
  --set-tenant-token={managed-tenant-token} \
  --restart-service

# Windows rollback
"C:\Program Files\dynatrace\oneagent\agent\tools\oneagentctl.exe" ^
  --set-server="{managed-server-url}" ^
  --set-tenant={managed-env-id} ^
  --set-tenant-token={managed-tenant-token} ^
  --restart-service
```

Changing `--set-server` alone is not enough: the agent would keep the SaaS environment ID and token and fail to authenticate against Managed. Dynatrace's own guidance for `--set-tenant` is *"Always use in combination with --set-tenant-token"*. Take the exact server URL from the Managed OneAgent deployment page, or from `oneagentctl --get-server` on a host before you redirect it.

> <sub>**Sources:** [OneAgent configuration via command-line interface (DT docs)](https://docs.dynatrace.com/latest/ingest/oneagent/oneagent-configuration-via-command-line-interface) — *"Always use in combination with --set-tenant-token"*.</sub>

### 8.3 Pre-Migration Rollback Test

Test rollback on a non-production host **before** the production migration:

| Step | Action | Validation |
|------|--------|------------|
| 1 | Select a non-production host currently reporting to Managed | Host visible in Managed UI |
| 2 | Redirect OneAgent to SaaS: `oneagentctl --set-server=... --set-tenant={tenant-id} --set-tenant-token=... --restart-service` (M2S-05 § 4) | Host appears in the SaaS tenant; record how long it took |
| 3 | Verify monitoring data flows to SaaS | Metrics, logs, spans visible in SaaS |
| 4 | Execute rollback with the full command in § 8.2 | Host reappears in Managed UI |
| 5 | Verify monitoring data resumes in Managed | Metrics, logs, spans visible in Managed |

> **Important:** Do not proceed to Step 5 until you have successfully tested rollback on at least one host. This validates that the Managed environment is still fully operational and ready to accept agents back if needed.

### 8.4 Document Rollback Details

Record these values for use during migration:

| Parameter | Value |
|-----------|-------|
| **Managed server URL** | `{managed-server-url}` (copy the exact value from `oneagentctl --get-server`) |
| **Managed environment ID** | `{managed-env-id}` |
| **Managed tenant token** | (`tenantToken` from the Managed environment's Deployment API, `GET /api/v1/deployment/installer/agent/connectioninfo`) |
| **SaaS server URL** | `https://{tenant-id}.live.dynatrace.com/communication` |
| **SaaS environment ID** | `{tenant-id}` |
| **SaaS tenant token** | (`tenantToken` from the SaaS tenant's Deployment API, `GET /api/v1/deployment/installer/agent/connectioninfo`) |
| **Rollback tested on** | {hostname}, {date} |
| **Rollback time** | The agent reconnect time measured in this test |

> <sub>**Sources:** [Tenant token (DT Managed docs)](https://docs.dynatrace.com/managed/administer/access-tokens/rotate-tenant-token) — *"To obtain a tenant token for your environment, execute the GET connectivity information for OneAgent request of the Deployment API."*; *"You'll need your PaaS token to authenticate the request."*</sub>

---

<a id="readiness-checklist"></a>
## 9. Readiness Checklist

Complete every checkpoint before proceeding to Step 5 (Execute). Each item corresponds to a section in this notebook.

### Licensing

| Checkpoint | Status |
|------------|--------|
| Dual-run licensing confirmed with Dynatrace account team | [ ] |
| DPS consumption model understood and budgeted | [ ] |
| Migration timeline communicated to account team | [ ] |

### SaaS Tenant

| Checkpoint | Status |
|------------|--------|
| SaaS tenant provisioned in correct data residency region | [ ] |
| Tenant accessible at `{tenant-id}.live.dynatrace.com` | [ ] |
| Tenant accessible at `{tenant-id}.apps.dynatrace.com` | [ ] |
| Baseline settings configured (timezone, retention) | [ ] |
| Grail bucket strategy designed before ingest (buckets, retention, query-billing) — see ORGNZ-03 / OPLOGS-04 | [ ] |
| API access verified | [ ] |

### SSO and Identity

| Checkpoint | Status |
|------------|--------|
| Fallback non-federated account created in a group that can manage users and groups | [ ] |
| SAML SSO configured and tested | [ ] |
| IdP signs full SAML message (Entra: *Sign SAML response and assertion*) | [ ] |
| Azure Entra group claims filtered (if applicable) | [ ] |
| DNS domain validated | [ ] |
| Initial IAM groups and policies created | [ ] |
| SSO tested with users from each IAM group | [ ] |

### ActiveGates

| Checkpoint | Status |
|------------|--------|
| New SaaS-connected AGs deployed per Design step sizing | [ ] |
| Each AG assigned to correct network zone | [ ] |
| Minimum 2 AGs per network zone for HA | [ ] |
| AG groups created (routing, extensions, synthetic) | [ ] |
| AG connectivity to SaaS validated | [ ] |
| AG health confirmed in Dynatrace UI | [ ] |

### SaaS Upgrade Assistant

| Checkpoint | Status |
|------------|--------|
| App installed in SaaS tenant | [ ] |
| `upgrade-assistant:environments:write` IAM policy granted | [ ] |
| Simple and advanced detection rules and declarative process grouping rules migrated to Process Grouping Rules on Managed (M2S-01) | [ ] |
| Managed configuration archive exported from the CMC | [ ] |
| Archive imported and reviewed in the app | [ ] |
| Configuration counts match Discovery inventory | [ ] |

> <sub>**Sources:** [Migrate configuration (DT docs, Managed)](https://docs.dynatrace.com/managed/best-practices/up-execute-upgrade/up-migrate-cfg) — *"If you have simple detection rules, advanced detection rules, or declarative process grouping rules on Dynatrace Managed, you need to migrate them to Process Grouping Rules before upgrading to SaaS."*</sub>

### Network Zones

| Checkpoint | Status |
|------------|--------|
| Network zones enabled in the SaaS tenant (Settings > Preferences > Network zones) | [ ] |
| All zones present in SaaS (imported by the Upgrade Assistant or created) | [ ] |
| Alternative zones configured for failover | [ ] |
| AGs assigned to correct zones | [ ] |
| Zone topology matches Design step | [ ] |

### Configuration Freeze

| Checkpoint | Status |
|------------|--------|
| Configuration freeze announced to all stakeholders | [ ] |
| Exception process documented and communicated | [ ] |
| Monitoring for unauthorized changes in place | [ ] |

### Rollback

| Checkpoint | Status |
|------------|--------|
| Managed server URL, environment ID and tenant token documented | [ ] |
| SaaS server URL, environment ID and tenant token documented | [ ] |
| Rollback procedure documented | [ ] |
| Rollback tested on non-production host | [ ] |
| Rollback test successful (agent reconnected to Managed) | [ ] |

### Communication

| Checkpoint | Status |
|------------|--------|
| Migration schedule communicated to stakeholders | [ ] |
| Support team briefed on rollback procedure | [ ] |
| Escalation contacts identified for migration window | [ ] |

---

## Next Step

> **→ M2S-05: Step 5 — Execute** — Migrate configurations using the SaaS Upgrade Assistant and redirect OneAgents from Managed to SaaS.

### Continue the Series

| Next Notebook | Focus |
|---------------|-------|
| **M2S-05: Step 5 — Execute** | Configuration migration and agent redirection |

### Preparation Resources

- [SaaS Upgrade Assistant Documentation](https://docs.dynatrace.com/managed/best-practices/saas-upgrade-assistant/overview)
- [SaaS Upgrade Assistant on Dynatrace Hub](https://www.dynatrace.com/hub/detail/saas-upgrade-assistant/)
- [ActiveGate Installation](https://docs.dynatrace.com/latest/ingest/dynatrace-activegate/installation)
- [Network Zones Configuration](https://docs.dynatrace.com/classic/administer/network-zones-classic/network-zones-basic-info)
- [SAML SSO Setup](https://docs.dynatrace.com/latest/administer/saml)
- [IAM Documentation](https://docs.dynatrace.com/latest/administer/iam-overview)
- [OneAgent requirements (CPU and memory)](https://docs.dynatrace.com/latest/ingest/oneagent/oa-requirements)
- [Azure Native Dynatrace Service](https://docs.dynatrace.com/latest/adopt/azure-marketplace)

---

## Summary

In this notebook, you prepared:

- **Licensing** — Dual-run licensing coordinated with Dynatrace account team for the overlap period
- **SaaS tenant** — Provisioned in the correct data residency region with baseline configuration
- **SSO and identity** — SAML 2.0 configured, DNS domain validated, initial IAM groups created
- **ActiveGates** — New SaaS-connected AGs deployed in parallel, assigned to network zones
- **SaaS Upgrade Assistant** — Installed, Managed configuration archive exported and imported for review
- **Network zones** — All zones present in SaaS (imported or created) matching the Design step topology
- **Configuration freeze** — Announced and enforced on the Managed environment
- **Rollback** — Procedure documented and tested on a non-production host

> **Key Takeaway:** Preparation is the most critical step in a smooth migration. Every item in the readiness checklist reduces risk during execution. Do not proceed to Step 5 until every checkbox is complete—especially the rollback test. A tested rollback gives confidence to move forward.

---

*Continue to **M2S-05: Step 5 — Execute** to begin migrating configurations and redirecting agents.*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
