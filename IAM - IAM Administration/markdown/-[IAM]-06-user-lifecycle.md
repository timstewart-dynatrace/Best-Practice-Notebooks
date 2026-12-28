# IAM-06: User Lifecycle and Provisioning

> **Series:** IAM — IAM Administration | **Notebook:** 6 of 12 | **Created:** January 2026 | **Last Updated:** 12/28/2026

## Automating User Management at Scale
Manual user management doesn't scale. This notebook covers user lifecycle automation including SCIM provisioning, JIT access, service accounts, token management, and inviting external users from other domains.

---

## Table of Contents

1. [User Lifecycle Overview](#user-lifecycle-overview)
2. [SCIM Provisioning](#scim-provisioning)
3. [Just-in-Time Provisioning](#just-in-time-provisioning)
4. [User Onboarding Workflows](#user-onboarding-workflows)
5. [User Offboarding](#user-offboarding)
6. [Service Accounts and OAuth Clients](#service-accounts-and-oauth-clients)
7. [API Token Management](#api-token-management)
8. [External User and Cross-Domain Access](#external-user-and-cross-domain-access)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Gen3 IAM enabled |
| **Permissions** | `account-user-management` for user/token management |
| **IdP** | Enterprise IdP (Okta, Azure AD, etc.) for SCIM |
| **Grail read permissions** | To run the DQL cells: `storage:system:read` (`dt.system.events`) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="user-lifecycle-overview"></a>
## 1. User Lifecycle Overview

Users have a lifecycle from creation to deactivation. Effective management requires automation at each stage.

![User Lifecycle Flow](images/06-user-lifecycle-flow.png)
<!-- MARKDOWN_TABLE_ALTERNATIVE
| Stage | Trigger | Actions |
|-------|---------|----------|
| Provision | New hire, role change | Create user, assign groups |
| Activate | First login | IdP sign-in (MFA enforced by the IdP), accept terms |
| Operate | Ongoing | Access resources, membership changes |
| Review | Periodic | Verify access still needed |
| Offboard | Termination, role change | Revoke access, disable account |
-->

### Lifecycle Stages

| Stage | Description | Automation |
|-------|-------------|------------|
| **Provision** | Create user identity | SCIM, JIT |
| **Assign** | Add to groups, grant access | SCIM group sync |
| **Activate** | First login through the IdP | SSO integration |
| **Operate** | Normal access and usage | N/A |
| **Review** | Periodic access review | Audit queries |
| **Modify** | Change groups/access | SCIM update |
| **Offboard** | Remove access | SCIM delete; JIT and manual users removed by hand |

### Manual vs Automated

| Method | Pros | Cons | Scale |
|--------|------|------|-------|
| **Manual** | Full control | Slow, error-prone | < 50 users |
| **SCIM** | Automated sync | Setup complexity | 50 - 10,000+ users |
| **JIT** | No pre-provisioning | Less control | Any size |

<a id="scim-provisioning"></a>
## 2. SCIM Provisioning
SCIM (System for Cross-domain Identity Management) automatically syncs users and groups from your IdP to Dynatrace.

> **Breaking (SaaS 1.347, rollout from 09/16/2026): `GET /Users` pagination is RFC-compliant.** Verbatim: *"The SCIM `GET /Users` endpoint now interprets `startIndex` as the absolute, 1-based index of the first result, per RFC 7644."*
>
> **A client that passed a page number silently reads the wrong window.** Under the old interpretation `startIndex=2` meant "the second page"; under RFC 7644 it means "start at record 2". The request still returns `200` with a well-formed body, so the failure surfaces as users that never sync rather than as an error — the same silent shape that makes provisioning bugs hard to attribute.
>
> The note names no client type as exempt: *"If your SCIM client relied on the previous page-number behavior of startIndex, update it to pass absolute record indexes."* Check every client, commercial IdP connectors (Entra ID, Okta) included. **Hand-rolled sync scripts are the likeliest to be affected**, since a page-number loop is exactly what one looks like. Convert to `startIndex = (page - 1) * count + 1` and reconcile a full user list after the rollout reaches your tenant.


![SCIM Provisioning Flow](images/06-scim-provisioning-flow.png)
<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Component | Action |
|------|-----------|--------|
| 1 | IdP | Detects user/group change |
| 2 | SCIM Client | Sends API request to Dynatrace |
| 3 | Dynatrace | Processes user/group operation |
| 4 | Sync | User/group state matches IdP |
-->

### How SCIM Works

1. You configure SCIM in your IdP (Okta, Azure AD, etc.)
2. When users/groups change in IdP, SCIM syncs to Dynatrace
3. Users are automatically created, updated, or deactivated
4. Group memberships stay in sync

### Documented IdPs

| IdP | Dynatrace documentation |
|-----|-------------------------|
| Microsoft Entra ID (Azure) | IdP-specific example instructions |
| Okta | IdP-specific example instructions |

Dynatrace documents example instructions for Azure and Okta only. In community practice, other SCIM 2.0 clients (OneLogin, PingFederate and similar) are connected with the same endpoint and token — verify the behavior against your IdP before relying on it.

### SCIM Configuration Steps

**In Dynatrace:**

1. **Verify your domain.** Verification is a DNS TXT record check, and an account needs to verify a domain only once. DNS propagation can take from a few minutes up to 24 hours.
2. Navigate to **Account Management** → **Identity & access management** → **SCIM configuration**
3. Copy the SCIM endpoint URL and create a token

**In Your IdP (Example: Okta):**

1. Open your Dynatrace SAML application
2. Go to Provisioning tab
3. Configure SCIM connection:
   - SCIM connector base URL
   - API token (from Dynatrace)
4. Enable provisioning features:
   - Create Users
   - Update User Attributes
   - Deactivate Users
   - Push Groups

### SCIM Attributes Synced

| Attribute | Source | Dynatrace Field |
|-----------|--------|------------------|
| userName | IdP email | Email (login) |
| givenName | IdP first name | First name |
| familyName | IdP last name | Last name |
| active | IdP status | Account status |
| groups | IdP group membership | Group membership |

### SCIM Groups and Permissions

Every group SCIM creates appears in Account Management as a group of type `SCIM`. Those groups are managed by SCIM only: they cannot be removed or modified through Account Management, so change them in the IdP. **SCIM syncs membership, not access.** Permissions for SCIM groups still have to be assigned manually in Dynatrace, so a newly pushed group grants nothing until you bind policies to it.

### Best Practices

- **Test in sandbox** before production
- **Push only the groups you intend to bind** — each pushed group needs its policy bindings added in Dynatrace
- **Use consistent naming** between IdP and Dynatrace
- **Monitor sync status** for failures

> <sub>**Sources:** [SCIM (DT docs)](https://docs.dynatrace.com/latest/administer/identity-management/scim) — *"Verification is based on a DNS TXT Record check."*; *"Groups of type `SCIM` are managed by SCIM only and cannot be removed or modified through Account Management"*; *"Permissions to SCIM groups still have to be assigned manually in Dynatrace"*. [What's new in Dynatrace SaaS 1.347 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-347) — the SCIM `GET /Users` `startIndex` change quoted above.</sub>

<a id="just-in-time-provisioning"></a>
## 3. Just-in-Time Provisioning
With SAML federation, Dynatrace creates users just in time: a federated user who doesn't yet exist is created automatically at sign-in. There is no setting to switch this on and no default group to configure — it is how SAML federation behaves.

### How JIT Works

1. User authenticates via SAML SSO
2. If the user doesn't exist, Dynatrace creates them (existing users are updated)
3. At each successful login, Dynatrace checks the incoming group claims against each group's **SAML Group Attribute Value** and adds the user to every matching group
4. User accesses Dynatrace with the permissions bound to those groups

### JIT vs SCIM

| Aspect | JIT | SCIM |
|--------|-----|------|
| User created | On first login | Before login |
| Deactivation | Manual (no JIT expiry is documented) | Automatic sync |
| Group sync | At login only | Continuous |
| Setup | Simple | More complex |
| Control | Less | More |

### Configuring JIT

JIT needs no separate switch. Configure SAML federation, then map groups:

1. Configure SAML federation for your domain
2. On each Dynatrace group that should be driven by the IdP, set the **SAML Group Attribute Value** to the IdP group claim it should match
3. Bind policies to those groups — a user whose claims match no group gets no permissions

> **Caution:** switching an existing `LOCAL` group to SAML removes all of its current user assignments. Membership is then driven by the group claims at each login.

### JIT Group Mapping

SAML assertion includes groups, which are mapped to Dynatrace groups:

| SAML Group | Dynatrace Group |
|------------|------------------|
| `IT-Dynatrace-Admins` | `dt-platform-admins` |
| `App-Checkout-Team` | `dt-checkout-editors` |
| `All-Employees` | `dt-all-viewers` |

### JIT Considerations

| Pro | Con |
|-----|-----|
| Simple setup | User created only after login |
| No pre-provisioning needed | Group sync only at login |
| Self-service access | Harder to audit who has access |

> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"During sign-in, a user that doesn't already exist in Dynatrace is created automatically."*; *"Upon a federated user's successful login, Dynatrace checks incoming group claims against SAML Group Attribute Values"*; *"Federated users are created or updated on the fly after successful authentication"*. **Derived:** the page documents JIT creation and update but no expiry or deactivation, so a JIT user stays until removed.</sub>

<a id="user-onboarding-workflows"></a>
## 4. User Onboarding Workflows
### Standard Onboarding Process

| Step | Action | Owner |
|------|--------|-------|
| 1 | Add user to IdP group | HR/IT |
| 2 | SCIM syncs user to Dynatrace | Automatic |
| 3 | User receives welcome email | IT |
| 4 | User logs in via SSO | User |
| 5 | User completes MFA enrollment in the identity provider | User |
| 6 | Access verified | User/Manager |

### New Employee Checklist

```text
□ Employee added to corporate directory
□ Employee assigned to appropriate IdP groups
□ SCIM sync verified (user appears in Dynatrace)
□ Employee logs in successfully
□ Employee completes MFA enrollment in the IdP
□ Employee confirms access to required data
```

### Role Change Process

When users change roles:

1. Manager requests access change
2. IAM admin approves
3. Update IdP group membership
4. SCIM syncs changes
5. User has new access on next login

### Temporary Access

For contractors or short-term access:

| Method | Duration | Automation |
|--------|----------|------------|
| IdP time-limited group | Days to months | IdP policy |
| Manual group removal | Any | Calendar reminder |

<a id="user-offboarding"></a>
## 5. User Offboarding
Proper offboarding is critical for security.

### Offboarding Triggers

| Trigger | Response | Timing |
|---------|----------|--------|
| Termination | Full revocation | Immediate |
| Resignation | Full revocation | Last day |
| Role change | Partial revocation | At change |
| Contract end | Full revocation | End date |

### Automated Offboarding (SCIM)

1. User disabled/removed in IdP
2. SCIM syncs deactivation to Dynatrace
3. User cannot login
4. In community practice, also confirm that sessions opened before the deactivation have ended — verify the behavior in your own tenant

### Manual Offboarding Checklist

```text
□ Remove from all Dynatrace groups
□ Revoke any API tokens created by user
□ Deactivate OAuth clients owned by user
□ Transfer ownership of dashboards/notebooks
□ Review audit log for recent activity
□ Document offboarding completion
```

### Token Revocation on Offboarding

Critical: User-created tokens remain active until explicitly revoked.

Tokens live in two places, so revoke in both:

1. **Classic access tokens — in each environment.** They are generated per environment on the **Access Tokens** page, so check every environment the user could reach. To find them by owner across many environments, the Tokens API v2 *List Api Tokens* endpoint (*"Lists all available API tokens"*) filters with `apiTokenSelector=owner("<owner>")` (*"The user that owns the token. Case-sensitive."*):
   ```bash
   curl -s -H "Authorization: Api-Token $TOKEN" \
     "https://<env-id>.live.dynatrace.com/api/v2/apiTokens?apiTokenSelector=owner(%22<owner>%22)"
   ```
   Then revoke each returned token on the Access Tokens page (or `DELETE /api/v2/apiTokens/{id}`). API 1.348 marks the `/apiTokens` endpoints deprecated. On an environment not yet on Latest Dynatrace they keep working during the deprecation period (§ 7, *Token Rotation Process*). In a latest environment, classic access tokens and `v2/apiTokens` don't exist, so only step 2 (platform tokens) applies.
2. **Platform tokens — in Account Management.** *"Account admins can disable or delete platform tokens created by all users under their account."*
3. **OAuth clients** the user owns — deactivate them (checklist above).

For evidence an auditor can keep, the token-lifecycle query in **IAM-07** (§ 4) lists every token creation and deletion in the environment, with who did it.

> <sub>**Sources:** [Access tokens classic (DT docs)](https://docs.dynatrace.com/classic/administer/access-tokens), [List Api Tokens (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/access-tokens/api-tokens-get) — *"Lists all available API tokens"*; [Platform tokens (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/platform-tokens) — *"Account admins can disable or delete platform tokens created by all users under their account."*; [Upgrade from Classic access tokens to platform tokens (DT docs)](https://docs.dynatrace.com/latest/best-practices/set-up-your-environment/upgrade-from-access-tokens-classic) — *"Platform tokens only. Classic access tokens don't exist, and `v2/apiTokens` isn't available."*</sub>

### Verification

After offboarding, verify:

- [ ] User cannot login via SSO
- [ ] User not in any groups
- [ ] User's tokens are revoked
- [ ] No active OAuth clients

<a id="service-accounts-and-oauth-clients"></a>
## 6. Service Accounts and OAuth Clients
Non-human identities require special handling.

### Service Accounts vs OAuth Clients

| Type | Use Case | Authentication |
|------|----------|----------------|
| **Service Account** | Automation, scripts | API token |
| **OAuth Client** | Apps, integrations | OAuth 2.0 |

### Creating OAuth Clients

1. Account Management → **Identity & access management** → **OAuth clients** → **Create client**
2. Configure:
   - Name and description
   - Grant type (client credentials)
   - **Subject user email**: an active service user, or a user with the **View and manage users and groups** permission
   - Scopes (permissions)
3. Save client ID and secret securely

> <sub>**Sources:** [OAuth clients (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/oauth-clients) — *"For Client credentials only: provide the Subject user email"*; *"This needs to be an active user, and either a service user or any user with the View and manage users and groups permission."*</sub>

### OAuth Client Best Practices

| Practice | Rationale |
|----------|------------|
| One client per application | Isolation, easy revocation |
| Minimum scopes | Least privilege |
| Store the client secret in a secrets manager | The secret mints tokens; OAuth token expiry itself is not configurable |
| Rotate secrets regularly | Security hygiene |
| Document ownership | Accountability |

### OAuth Scopes

Common scopes for automation:

| Scope | Grants |
|-------|--------|
| `storage:logs:read` | Read logs |
| `storage:metrics:read` | Read metrics |
| `settings:objects:read` | Read settings |
| `settings:objects:write` | Modify settings |
| `document:documents:read` | Read dashboards |

### Service Account Lifecycle

| Event | Action |
|-------|--------|
| Create | Document owner, purpose, expiry |
| Review (quarterly) | Verify still needed |
| Owner change | Update documentation |
| Decommission | Revoke client, archive docs |

<a id="api-token-management"></a>
## 7. API Token Management
API tokens provide access for scripts, tools, and legacy integrations.

### Token Types

| Type | Scope | Use Case |
|------|-------|----------|
| **Personal** | User's permissions | User automation |
| **Service** | Specific scopes | Application integration |

### Token Scopes Reference

| Scope | Permission |
|-------|------------|
| `logs.read` | Read log data |
| `metrics.read` | Read metrics |
| `entities.read` | Read entity data |
| `settings.read` | Read settings |
| `settings.write` | Modify settings |
| `problems.read` | Read problems |
| `events.ingest` | Send events |

### Token Best Practices

| Practice | Implementation |
|----------|----------------|
| Minimum scopes | Only grant what's needed |
| Descriptive names | `cicd-pipeline-metrics-reader` |
| Expiration dates | Set reasonable expiry |
| Rotation schedule | Rotate every 90 days |
| Secure storage | Use secrets manager |
| No sharing | One token per use case |

### Token Rotation Process

1. Create new token with same scopes
2. Update applications with new token
3. Verify applications work
4. Revoke old token
5. Document rotation

> **Deprecation — Dynatrace API 1.348 (rollout start 10/12/2026, staged tenant rollout).** The [API 1.348 changelog (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-api/sprint-348) marks the whole `/apiTokens` endpoint family deprecated — *"The following endpoints are deprecated"*: `GET`/`POST /apiTokens`, `POST /apiTokens/lookup`, and `GET`/`PUT`/`DELETE /apiTokens/{id}`. That changelog names no successor; the upgrade guide maps the operations to platform tokens — *"Each Classic `v2/apiTokens` operation maps to a platform token operation in the Account Management API"* — and in a latest environment the endpoints are gone: *"Platform tokens only. Classic access tokens don't exist, and `v2/apiTokens` isn't available."* ([Upgrade from Classic access tokens to platform tokens (DT docs)](https://docs.dynatrace.com/latest/best-practices/set-up-your-environment/upgrade-from-access-tokens-classic)). On an environment not yet on Latest Dynatrace, deprecated endpoints keep working during the deprecation period, so the rotation steps above remain the working path; plan new rotation automation expecting to move off these endpoints.
>
> **Phase 3 environments cannot run step 1.** Once an environment opts into **Phase 3** of the upgrade to Latest Dynatrace, *"classic API token creation is disabled; all new integrations must use platform tokens"* ([Best practices for upgrading App Observability API endpoints (DT docs)](https://docs.dynatrace.com/classic/best-practices/upgrade-best-practices/stage-11-api-tokens/upgrade-api-endpoints)). "Create new token with same scopes" then fails. Check your environment's upgrade phase before you rotate. In a Phase 3 environment, move the consumer onto a platform token or an OAuth client instead of minting a replacement classic token.

### Tenant Token Rotation — a Different Object

Everything above concerns **API tokens**. The **tenant token** is a different credential: it is what OneAgents and ActiveGates use to authenticate to the cluster. It is not created, scoped, or revoked through the API-token surface, and rotating it affects **the monitored fleet**, not a script or a pipeline. Nothing in the rotation process above applies to it.

| | API token | Tenant token |
|---|---|---|
| **Used by** | Scripts, pipelines, integrations | OneAgents and ActiveGates |
| **Created / scoped by you** | Yes — you choose the scopes | No — issued by the environment |
| **Rotation blast radius** | The consumers you updated | Every agent reporting to the environment |
| **"Done" means** | Your applications still work | Every agent has picked up the new token |

**API 1.344 (rollout from 07/29/2026).** Dynatrace API 1.344 (published 07/15/2026) added **`GET /tenantTokenRotation/status`** to Environment API v2 — check that your tenant is on 1.344 or later before scripting against it.

The point of the endpoint is that it makes a rotation **auditable rather than assumed**. Rotating a tenant token is a two-state affair: the new token is issued, and then agents pick it up on their own schedule. Without a status surface you retire the old token on faith. With it you can confirm the fleet has converged *before* treating the old token as retired — which is exactly the evidence an auditor asks for, and the check that prevents a stranded agent from going dark.

**On a tenant still below 1.344, the pre-1.344 working path is unchanged:** verify rotation from the deployment surface — check the Deployment Status page and confirm agents reconnect and keep reporting after the rotation, rather than inferring success from the absence of complaints. Keep that check even once the endpoint is available; it is the one that tells you an agent is *monitoring*, not merely *authenticated*.

### Monitoring Token Usage

Use audit logs to track token activity.

```dql
// Track API token usage patterns
// Data object corrected 08/12/2026. The Dynatrace audit trail is NOT in `logs`: this cell used
// `fetch logs | filter matchesPhrase(log.source, "audit")`, and no log.source on a Grail tenant
// contains "audit" — the filter matched nothing, silently, forever. Platform audit records live in
// `dt.system.events` with `event.kind == "AUDIT_EVENT"` (265,000+ records over 7 days here), and
// they are STRUCTURED, so the old `matchesPhrase(content, ...)` string-scraping is replaced by real
// field predicates. Key fields: user.id, user.organization, event.type (GET/POST/PUT/PATCH/DELETE/
// CREATE/LOGIN/app.opened), event.outcome (HTTP status or "success"), authentication.type
// (OAUTH2/TOKEN/NONE), authentication.grant.type, resource (the API path), origin.address,
// origin.type, request.source, dt.app.id, event.provider.
// Enumerate your own with:
//   fetch dt.system.events, from:-24h | filter event.kind == "AUDIT_EVENT" | limit 1
fetch dt.system.events, from:-7d
| filter event.kind == "AUDIT_EVENT"
| filter authentication.type == "TOKEN"
// Calls made with a classic access token carry user.id "UNKNOWN" (about 48,000 of 55,000 TOKEN calls over
// 7 days on the validation tenant, 12/03/2026), so group by authentication.token as well — the
// dictionary's "public token identifier of authentication.type 'TOKEN'" (experimental, read 12/03/2026).
| summarize calls = count(), by:{user.id, authentication.token, event.provider}
| sort calls desc
| limit 25
```

```dql
// Token lifecycle: API and ActiveGate token creation, update and deletion
// Token events carry event.provider API_TOKEN / ACTIVE_GATE_TOKEN, and their resource is the token ID —
// a contains(resource, "token") filter misses them and matches only /lookups/iam_tokens uploads.
// Data object corrected 08/12/2026. The Dynatrace audit trail is NOT in `logs`: this cell used
// `fetch logs | filter matchesPhrase(log.source, "audit")`, and no log.source on a Grail tenant
// contains "audit" — the filter matched nothing, silently, forever. Platform audit records live in
// `dt.system.events` with `event.kind == "AUDIT_EVENT"` (265,000+ records over 7 days here), and
// they are STRUCTURED, so the old `matchesPhrase(content, ...)` string-scraping is replaced by real
// field predicates. Key fields: user.id, user.organization, event.type (GET/POST/PUT/PATCH/DELETE/
// CREATE/LOGIN/app.opened), event.outcome (HTTP status or "success"), authentication.type
// (OAUTH2/TOKEN/NONE), authentication.grant.type, resource (the API path), origin.address,
// origin.type, request.source, dt.app.id, event.provider.
// Enumerate your own with:
//   fetch dt.system.events, from:-24h | filter event.kind == "AUDIT_EVENT" | limit 1
fetch dt.system.events, from:-30d
| filter event.kind == "AUDIT_EVENT"
| filter in(event.provider, {"API_TOKEN", "ACTIVE_GATE_TOKEN"})
| fields timestamp, user.id, event.provider, event.type, resource, event.outcome
| sort timestamp desc
| limit 50
```

```dql
// Monitor OAuth client activity
// Data object corrected 08/12/2026. The Dynatrace audit trail is NOT in `logs`: this cell used
// `fetch logs | filter matchesPhrase(log.source, "audit")`, and no log.source on a Grail tenant
// contains "audit" — the filter matched nothing, silently, forever. Platform audit records live in
// `dt.system.events` with `event.kind == "AUDIT_EVENT"` (265,000+ records over 7 days here), and
// they are STRUCTURED, so the old `matchesPhrase(content, ...)` string-scraping is replaced by real
// field predicates. Key fields: user.id, user.organization, event.type (GET/POST/PUT/PATCH/DELETE/
// CREATE/LOGIN/app.opened), event.outcome (HTTP status or "success"), authentication.type
// (OAUTH2/TOKEN/NONE), authentication.grant.type, resource (the API path), origin.address,
// origin.type, request.source, dt.app.id, event.provider.
// Enumerate your own with:
//   fetch dt.system.events, from:-24h | filter event.kind == "AUDIT_EVENT" | limit 1
fetch dt.system.events, from:-7d
| filter event.kind == "AUDIT_EVENT"
| filter authentication.type == "OAUTH2"
| summarize calls = count(), by:{authentication.grant.type, request.source}
| sort calls desc
```

<a id="external-user-and-cross-domain-access"></a>
## 8. External User and Cross-Domain Access

Not all users come from your corporate directory. Consultants, partners, vendors, and Dynatrace support engineers may need access to your tenant. This section covers how to invite users from external domains and manage their access securely.

### Inviting an External User

**Account Management UI:**

1. Navigate to **Account Management** → **Identity & access management** → **User management**
2. Click **Invite user**
3. Enter the external user's email address (any domain — no allowlisting required)
4. The user receives an email invitation to create a Dynatrace account or log in with existing credentials
5. Once accepted, assign the user to the appropriate groups

> **Note:** The invitation is sent to the email address you enter. The external user does not need to be in your corporate directory or IdP. They create a local Dynatrace account with that email address.

### How External Users Authenticate

| Scenario | Auth Method | Notes |
|----------|-------------|-------|
| **No SSO configured for their domain** | Local Dynatrace account (email + password) | User creates account when accepting the invitation |
| **Their domain is federated** | SSO via their own IdP | Requires Account or Environment Federation configuration |
| **Your IdP includes them as guest** | SSO via your IdP | Common with Azure AD B2B guest users |
| **SAML Federation configured** | SSO via federated IdP | External domain must be added to your SAML federation |

### Assigning Permissions to External Users

External users can be assigned to any Dynatrace group — the same groups and policies that apply to internal users. Best practices:

| Practice | Rationale |
|----------|-----------|
| **Create a dedicated group** (e.g., `external-consultants`) | Isolate external access for easy audit and revocation |
| **Apply least-privilege policies** | External users should only see what they need |
| **Use WHERE clauses** to scope access | Restrict to specific environments, schemas, or data boundaries |
| **Set time-bound access** | Use IdP group expiration or calendar reminders for contractor end dates |
| **Enforce MFA at the identity provider** | Dynatrace does not configure MFA itself; require it in the IdP that authenticates external users (or in yours, for guest accounts) |

### Example: Granting a Consultant Read-Only Access

1. **Create group:** `external-acme-consultants`
2. **Bind policy:** Read-only access scoped to the relevant environment

```text
ALLOW environment:roles:viewer;
ALLOW automation:workflows:read;
ALLOW settings:objects:read
  WHERE settings:schemaId = "builtin:davis.anomaly-detectors";
ALLOW storage:buckets:read
  WHERE storage:table-name = "logs";
ALLOW storage:logs:read
  WHERE storage:dt.security_context = "checkout-team";
```

The two alerting lines give read access to notification workflows and custom alerts (anomaly detectors) in Latest Dynatrace. On a **Dynatrace Classic** environment, read access to alerting profiles and problem notifications is `ALLOW settings:objects:read WHERE settings:schemaId startsWith "builtin:alerting";` (plus `"builtin:problem"`) instead — those schemas are not visible in Latest Dynatrace, so the classic line grants nothing there.

> <sub>**Sources:** [Settings 2.0 schemas that are removed in Latest Dynatrace (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/removed-schemas) — *"None of the schemas on this page are visible in Latest Dynatrace."*; `builtin:problem.notifications` and `builtin:alerting.profile` are *"Replaced by Workflows"*.</sub>

3. **Invite user:** consultant@acme.com
4. **Add to group:** `external-acme-consultants`
5. **Set review date:** Contractor end date in your access review calendar

### API Provisioning of External Users

The Account Management API supports programmatic user invitation:

| Operation | API Endpoint | Method |
|-----------|-------------|--------|
| Invite user | `/iam/v1/accounts/{accountUuid}/users` | POST |
| List users | `/iam/v1/accounts/{accountUuid}/users` | GET |
| Add user to groups (body: JSON array of group UUIDs) | `/iam/v1/accounts/{accountUuid}/users/{email}` | POST |
| Remove user from groups | `/iam/v1/accounts/{accountUuid}/users/{email}/groups?group-uuid={groupUuid}` | DELETE |

### Security Considerations

| Consideration | Recommendation |
|---------------|----------------|
| **No SCIM sync** | External users without SSO cannot benefit from automatic provisioning or group sync — manage manually |
| **Domain verification** | Required for federated SSO configurations; not required for local account invitations |
| **Token creation** | External users with appropriate permissions can create API tokens — monitor via audit logs |
| **Offboarding** | External users must be explicitly removed; they are not deactivated by your corporate IdP offboarding flow |
| **Regular access reviews** | Review external user access quarterly (or more frequently for privileged access) |
| **Fallback admin** | Keep a non-federated user (an email address on a domain that is not federated to your IdP) with the **View and manage users and groups** permission as the break-glass account, so an IdP or federation problem cannot lock you out |

### External User Offboarding Checklist

```text
□ Remove from all Dynatrace groups
□ Revoke any API tokens created by the external user
□ Deactivate any OAuth clients they own
□ Transfer ownership of shared dashboards/notebooks
□ Verify user cannot login
□ Document offboarding completion with date
```

## Next Steps

With user lifecycle management in place, proceed to compliance:

### Recommended Path

1. **IAM-07: Audit Logging and Compliance** - Monitor and report on access
2. **IAM-08: Multi-Environment IAM** - Scale across environments
3. **IAM-09: Troubleshooting Access Issues** - Debug problems

### User Lifecycle Checklist

Before moving on, ensure you have:

- [ ] Chosen SCIM, JIT, or manual provisioning
- [ ] Configured IdP integration for provisioning
- [ ] Documented onboarding process
- [ ] Documented offboarding process
- [ ] Established token management policy
- [ ] Created service account inventory
- [ ] Defined process for inviting and managing external users

---

## Summary

In this notebook, you learned:

- User lifecycle stages and automation options
- SCIM provisioning configuration
- Just-in-time provisioning via SSO
- User onboarding and offboarding workflows
- Service account and OAuth client management
- API token best practices and rotation
- How to invite external users from other domains and manage cross-domain access securely

---

## References

- [Manage Users, Groups, and Permissions](https://docs.dynatrace.com/latest/administer/identity-access-management)
- [SCIM Provisioning](https://docs.dynatrace.com/latest/administer/identity-management/scim)
- [SAML Federation](https://docs.dynatrace.com/latest/administer/saml)
- [OAuth Clients](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/oauth-clients)
- [API Tokens](https://docs.dynatrace.com/classic/administer/access-tokens)
- [Dynatrace API 1.348 changelog (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-api/sprint-348) — *"The following endpoints are deprecated"* (the `/apiTokens` family; rollout start 10/12/2026)
- [Best practices for upgrading App Observability API endpoints (DT docs)](https://docs.dynatrace.com/classic/best-practices/upgrade-best-practices/stage-11-api-tokens/upgrade-api-endpoints) — *"For Phase 3 environments, classic API token creation is disabled; all new integrations must use platform tokens."*
- [Account Management API](https://docs.dynatrace.com/latest/reference/account-management-api)
- [Add a user to groups (DT docs)](https://docs.dynatrace.com/latest/reference/account-management-api/user-management/iam-v1-accounts-account-uuid-users-email-post) — *"Adds a user to groups. Any existing group membership remains unaffected."*
- [Remove a user from groups (DT docs)](https://docs.dynatrace.com/latest/reference/account-management-api/user-management/iam-v1-accounts-account-uuid-users-email-groups-delete)
- [Token concepts (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients) — the IAM token types table lists *"Expiry configurable?"* as *"No"* for OAuth tokens
- [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"Configuring multi-factor authentication (MFA) is not supported by Dynatrace."*; break-glass: *"we recommend that you invite a non-federated user to the environment with the View and manage users and groups permission and use that as your Break Glass account"*; *"enter a non-federated email address (an email address with a different domain from the one for which you are setting up SAML)"*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
