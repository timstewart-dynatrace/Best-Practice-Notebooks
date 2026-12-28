# IAM-03: Group Architecture and Design

> **Series:** IAM — IAM Administration | **Notebook:** 3 of 12 | **Created:** January 2026 | **Last Updated:** 12/28/2026

## Designing Scalable Group Structures
Groups are the foundation of access management. A well-designed group architecture simplifies administration, improves security, and scales with your organization.

---

## Table of Contents

1. [Group Fundamentals](#group-fundamentals)
2. [Group Design Patterns](#group-hierarchy-patterns)
3. [Naming Conventions](#naming-conventions)
4. [SAML Group Mapping](#saml-group-mapping)
5. [Group Lifecycle Management](#group-lifecycle-management)
6. [Separation of Duties](#separation-of-duties)
7. [Cross-Environment Patterns](#cross-environment-patterns)
8. [Group Assessment Queries](#group-assessment-queries)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Gen3 IAM enabled |
| **Permissions** | `account-user-management` or group management rights |
| **Prior Knowledge** | **IAM-01** and **IAM-02** (SSO configured) |
| **Grail read permissions** | To run the DQL cells: `storage:system:read` (`dt.system.events`) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="group-fundamentals"></a>
## 1. Group Fundamentals
Groups in Dynatrace Gen3 IAM are collections of users that share access permissions. Groups exist at the **account level** and can be assigned to one or more environments.

### Group Properties

| Property | Description | Required |
|----------|-------------|----------|
| **Group name** | Unique identifier for the group | Yes |
| **Description** | Purpose and ownership information (max 255 characters) — groups have no separate owner field, so record the owner here | Recommended |
| **Security claims** (SAML Group Attribute Value) | Federated group values that map IdP users into the group | Optional — only with an active SAML federation |

### What Groups Control

Groups are assigned:
- **Account-level policies** (apply to all environments)
- **Environment-level policies** (scoped to specific environments)
- **Boundaries** (attached to each policy binding, narrowing what that policy grants)

### Permissions Come Only Through Groups

Users get their Dynatrace permissions from the groups they belong to — there is no direct policy assignment to a user. Temporary or break-glass access is therefore a **group membership** change (see the break-glass group in Section 6), which keeps every grant visible in group membership and the account audit log.

> <sub>**Sources:** [Group management (DT docs)](https://docs.dynatrace.com/latest/administer/identity-management/group-management) — *"users inherit the Dynatrace access permissions that are assigned to the Dynatrace groups they belong to."* and *"Description (max length is 255 characters)"*</sub>

<a id="group-hierarchy-patterns"></a>
## 2. Group Design Patterns
Choose a structure that matches your organization and scales appropriately. Dynatrace groups are **flat** — the group documentation describes no nesting and no inheritance between groups — so every pattern below is a naming and membership convention over peer groups. A user who belongs to several groups gets the permissions of each.

> <sub>**Sources:** [Group management (DT docs)](https://docs.dynatrace.com/latest/administer/identity-management/group-management) — *"users inherit the Dynatrace access permissions that are assigned to the Dynatrace groups they belong to."*</sub>

![Group Design Patterns](images/03-group-hierarchy-patterns.png)
<!-- MARKDOWN_TABLE_ALTERNATIVE
| Pattern | Example groups | Best For |
|---------|----------------|----------|
| Ad hoc | platform-admins, team-a-users, auditors | Small orgs (< 50 users) |
| Role-Based | dt-admins, dt-editors, dt-viewers | Simple permission models |
| Team-Based | checkout-team, payments-team, platform-team | Ownership (DevOps) models |
| Matrix | checkout-admins, checkout-viewers, payments-admins, payments-viewers | Large enterprises |
All groups are peers: no nesting, no inheritance between groups. A user in several groups gets the permissions of each.
-->

### Pattern 1: Ad Hoc

Groups created as needs arise, with no role or team convention.

```text
Groups:
├── platform-admins
├── platform-viewers
├── team-a-users
├── team-b-users
└── auditors
```

**Pros:** Simple, easy to understand  
**Cons:** Doesn't scale — no role or team convention to keep group names and grants consistent

### Pattern 2: Role-Based

Groups organized by function/role.

```text
Groups:
├── dt-admins              (full access)
├── dt-editors             (read + write)
├── dt-viewers             (read only)
└── dt-auditors            (compliance access)
```

**Pros:** Clear permission levels  
**Cons:** Limited data segregation

### Pattern 3: Team-Based

Groups organized by team ownership.

```text
Groups:
├── checkout-team          (checkout service owners)
├── payments-team          (payments service owners)
├── platform-team          (infrastructure owners)
└── sre-oncall             (incident response)
```

**Pros:** Maps to ownership model  
**Cons:** Permission levels mixed within groups

### Pattern 4: Matrix (Recommended for Enterprise)

Combines role and team dimensions.

```text
Groups:
├── checkout-admins        (checkout team, admin access)
├── checkout-editors       (checkout team, edit access)
├── checkout-viewers       (checkout team, view access)
├── payments-admins
├── payments-editors
├── payments-viewers
├── platform-admins        (cross-cutting admin)
└── all-viewers            (everyone, read-only)
```

**Pros:** Fine-grained control, scales well  
**Cons:** More groups to manage

### Choosing a Pattern

| Organization Size | Recommended Pattern |
|-------------------|---------------------|
| < 50 users | Ad hoc or Role-Based |
| 50-500 users | Team-Based or Matrix |
| > 500 users | Matrix |

<a id="naming-conventions"></a>
## 3. Naming Conventions
Consistent naming makes groups discoverable and self-documenting.

### Recommended Format

```text
<scope>-<team/domain>-<role>
```

**Examples:**

| Group Name | Scope | Team | Role |
|------------|-------|------|------|
| `dt-checkout-admins` | Dynatrace | Checkout | Admin |
| `dt-payments-viewers` | Dynatrace | Payments | Viewer |
| `dt-platform-editors` | Dynatrace | Platform | Editor |
| `dt-all-oncall` | Dynatrace | All | On-call access |

### Naming Rules

| Rule | Rationale |
|------|------------|
| Use lowercase | Consistency, SAML compatibility |
| Use hyphens (not underscores) | URL-safe, readable |
| Prefix with `dt-` | Identify Dynatrace groups in IdP |
| Keep under 50 characters | Display limits |
| Avoid abbreviations | Clarity over brevity |

### Anti-Patterns to Avoid

| Bad Name | Problem | Better Name |
|----------|---------|-------------|
| `Team A` | Spaces, generic | `dt-team-a-users` |
| `ADMINS` | Uppercase, no context | `dt-platform-admins` |
| `grp_dt_chk_adm` | Cryptic abbreviations | `dt-checkout-admins` |
| `dynatrace-users` | Too generic | `dt-all-viewers` |

<a id="saml-group-mapping"></a>
## 4. SAML Group Mapping
Federating groups from your Identity Provider (IdP) automates user provisioning and ensures consistent access.

![SAML Group Mapping](images/03-saml-group-mapping.png)
<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Component | Action |
|------|-----------|--------|
| 1 | IdP | User authenticates, groups in assertion |
| 2 | Dynatrace | Receives SAML assertion |
| 3 | Mapping | IdP group mapped to DT group |
| 4 | Access | User gets group permissions |
-->

### How It Works

1. User authenticates via SAML SSO
2. IdP includes group memberships in SAML assertion
3. Dynatrace adds the user to every Dynatrace group whose SAML Group Attribute Value matches a value in the assertion
4. User receives permissions from mapped groups

### Mapping Strategies

| Strategy | Description | Use When |
|----------|-------------|----------|
| **1:1 Mapping** | IdP group = DT group | Simple, clear ownership |
| **Many:1 Mapping** | Multiple IdP groups → one DT group | Consolidating access |
| **1:Many Mapping** | One IdP group → multiple DT groups | Granting multiple roles |

### IdP Group Attribute

Configure your IdP to send groups in the SAML assertion:

**Azure AD (Entra ID):** Enterprise application → **Single sign-on** → **User Attributes & Claims** → **Add a group claim**, then choose which groups to emit (for example **Groups assigned to the application**).
```text
Group attribute: http://schemas.microsoft.com/ws/2008/06/identity/claims/groups
Values sent: group ObjectIds (not group names): enter these as SAML Group Attribute Values
```

**Okta:**
```text
Attribute: groups
Value: Matches regex: dt-.*
```

**OneLogin:**
```text
SAML Attribute: groups
Value: Member Of (filtered)
```

### Mapping Configuration in Dynatrace

Mapping is set **on each Dynatrace group**: Account Management → **Identity & access management** → **Group management** → the group's **Edit** pane → **SAML Group Attribute Value**. Enter the value(s) your IdP sends in the groups attribute — typically an identifier such as an LDAP ID, not the group's display name. One group can list several values (many-to-one), and the same value can be entered on several groups (one-to-many). The groups attribute's name is set once, as **Federated** in the SAML configuration's attribute mapping (**IAM-02**).

**Example Mappings:**

| IdP Group | Dynatrace Group |
|-----------|------------------|
| `IT-Dynatrace-Admins` | `dt-platform-admins` |
| `App-Checkout-Team` | `dt-checkout-editors` |
| `All-Employees` | `dt-all-viewers` |

> **⚠️ Converting a LOCAL group to SAML removes all its members.** Adding a SAML Group Attribute Value to an existing local group switches it to SAML and drops every current user assignment — plan the cutover per group and confirm the IdP sends the value first.

> <sub>**Sources:** [SAML (DT docs)](https://docs.dynatrace.com/latest/administer/saml) — *"This typically isn't a group display name."*, *"Switching a LOCAL group to SAML removes all user assignments to that group."*, [SAML with Microsoft Entra ID (DT docs)](https://docs.dynatrace.com/latest/administer/saml/idp-specific/azure) — *"groups are identified with an ObjectId, not a group name"*, [Group claims (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims) — *"Select Add a group claim."*</sub>

<a id="group-lifecycle-management"></a>
## 5. Group Lifecycle Management
Groups have a lifecycle that requires ongoing management.

### Group Lifecycle Stages

| Stage | Actions | Owner |
|-------|---------|-------|
| **Request** | Business justification, approval | Requestor |
| **Create** | Create group, configure policies | IAM Admin |
| **Populate** | Add initial members | IAM Admin / Group Owner |
| **Operate** | Ongoing membership changes | Group Owner |
| **Review** | Periodic membership audit | Group Owner + Auditor |
| **Retire** | Remove members, delete group | IAM Admin |

### Group Owner Responsibilities

Every group should have a designated owner who:

- Approves membership requests
- Removes departed employees
- Participates in access reviews
- Maintains group description/documentation

### Membership Change Process

**Adding Members:**
1. User or manager requests access
2. Group owner approves request
3. IAM admin (or automated process) adds user
4. User confirms access works

**Removing Members:**
1. Triggered by: role change, termination, access review
2. Group owner authorizes removal
3. IAM admin removes user
4. Audit log captures change

### Periodic Access Reviews

| Group Type | Review Frequency | Reviewer |
|------------|------------------|----------|
| Account admin groups | Monthly | CISO / Security |
| Admin groups | Quarterly | Security + Account Admin |
| Editor groups | Semi-annually | Group Owner + Manager |
| Viewer groups | Annually | Group Owner |

See **IAM-07: Audit Logging and Compliance** for access review automation.

<a id="separation-of-duties"></a>
## 6. Separation of Duties

> **No read-only IAM role yet.** Account Management has three account-level permissions, and none is documented as read-only IAM access: the Account Management permissions table grants the **Identity & access management** and **OAuth clients** rows only under **View and manage users and groups** (`account-user-management`), not under **View account** or **View and manage account and billing information**, and that permission also manages them. Route IAM change review through the account audit log (IAM-07), which needs the **View and manage account and billing information** permission (`account-company-info`).
>
> <sub>**Sources:** [Account Management permissions (DT docs)](https://docs.dynatrace.com/latest/administer/access-management/account-management-permissions), [Audit logs (DT docs)](https://docs.dynatrace.com/latest/administer/audit-logs) — *"To view the Audit logs page, you need the View and manage account and billing information permission (account-company-info)."*</sub>

Design your group structure to enforce separation of duties and reduce risk.

### Key Separations

| Separation | Groups to Separate | Reason |
|------------|-------------------|--------|
| Admin vs User | `dt-platform-admins` vs `dt-all-viewers` | Prevent privilege escalation |
| Dev vs Prod | `dt-app-dev-*` vs `dt-app-prod-*` | Protect production |
| Configure vs Operate | `dt-config-editors` vs `dt-operations` | Change control |
| Audit vs Admin | `dt-auditors` vs `dt-*-admins` | Independent oversight |

### Incompatible Group Pairs

Users should NOT be in both groups simultaneously:

| Group A | Group B | Risk |
|---------|---------|------|
| Production Admins | Development Editors | Dev-to-prod escalation |
| Security Auditors | Platform Admins | Self-audit |
| Token Managers | Application Users | Token abuse |

### Enforcement Options

1. **Manual Review**: Check during access reviews
2. **IdP Rules**: Configure mutually exclusive groups in IdP
3. **Automation**: Script to detect violations

### Break-Glass Groups

Emergency access should be handled through special groups:

```text
dt-breakglass-admins
├── Empty by default
├── Temporary membership only (< 24h)
├── Requires documented incident
└── Automatic expiration
```

<a id="cross-environment-patterns"></a>
## 7. Cross-Environment Patterns
When you have multiple Dynatrace environments, design groups that work across them.

### Environment Types

| Environment | Purpose | Typical Access |
|-------------|---------|----------------|
| Production | Live customer data | Restricted, audit-heavy |
| Non-Production | Dev, test, staging | Broader access |
| Sandbox | Learning, experimentation | Open access |

### Cross-Environment Group Patterns

**Pattern A: Environment-Specific Groups**
```text
dt-prod-checkout-admins    (prod env only)
dt-nonprod-checkout-admins (nonprod env only)
```

**Pattern B: Role Groups + Environment Assignment**
```text
dt-checkout-admins
├── Assigned to Prod env with boundary X
└── Assigned to NonProd env with boundary Y
```

**Pattern C: Tiered Groups**
```text
dt-tier1-admins  (all environments, full access)
dt-tier2-admins  (nonprod only, full access)
dt-tier3-viewers (all environments, view only)
```

### Recommendations

| Scenario | Recommended Pattern |
|----------|---------------------|
| Strong prod/nonprod separation | Pattern A (env-specific) |
| Simplified management | Pattern B (role + assignment) |
| Clear access tiers | Pattern C (tiered) |

<a id="group-assessment-queries"></a>
## 8. Group Assessment Queries
Use these queries to understand your current group usage.

> **Group, policy, boundary and binding changes are account-level, and this environment's audit events are not their change log.** *"Dynatrace provides audit logs of changes to your account-level identity and access (IAM) management settings"* — *"Administrators can view these logs in Account Management > Settings > Audit log"*, where they are kept for up to ten years (also queryable through the Account Audits API). The same page says *"The Account Management audit log doesn't yet cover every account-level change. Some IAM configuration and login events aren't recorded."* The query below shows IAM API calls made **through this environment** — useful for spotting automation, not a change log. These events show IAM API calls made through this environment, including environment-level policy-binding changes; scheduled `/lookups/iam_*` file uploads, settings audit events (their base64 object IDs can contain "iam" by chance) and read-only user and group list calls (POST to `…/organizational-levels/…`, which the IAM API documents as *"Get active users from organizational level Required scope: iam:users:read"*) are excluded by the query. Account-level group and policy changes are recorded in the account audit log.
>
> <sub>**Sources:** [Account Management audit logs (DT docs)](https://docs.dynatrace.com/latest/administer/audit-logs), [client-iam SDK (Dynatrace Developer)](https://developer.dynatrace.com/develop/sdks/client-iam/).</sub>

```dql
// IAM API activity in this environment — recent calls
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
| filter in(event.type, {"POST", "PUT", "PATCH", "DELETE", "CREATE", "UPDATE"}) and contains(resource, "iam")
| filter not startsWith(resource, "/lookups/")
// SETTINGS audit events carry a base64 object ID in resource, which can contain "iam" by chance
| filter event.provider != "SETTINGS"
// App-state writes (/platform/state/…) can carry "iam" in an app ID; they are not IAM changes
| filter not startsWith(resource, "/platform/state/")
// POSTs to /organizational-levels/ list users and groups (read-only, iam:users:read / iam:groups:read)
| filter not(event.type == "POST" and contains(resource, "/organizational-levels/"))
| fields timestamp, user.id, event.type, resource, event.outcome
| sort timestamp desc
| limit 50
```

```dql
// IAM API activity in this environment over 90 days (group creation itself is account-level)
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
fetch dt.system.events, from:-90d
| filter event.kind == "AUDIT_EVENT"
| filter in(event.type, {"POST", "PUT", "PATCH", "DELETE", "CREATE", "UPDATE"}) and contains(resource, "iam")
| filter not startsWith(resource, "/lookups/")
// SETTINGS audit events carry a base64 object ID in resource, which can contain "iam" by chance
| filter event.provider != "SETTINGS"
// App-state writes (/platform/state/…) can carry "iam" in an app ID; they are not IAM changes
| filter not startsWith(resource, "/platform/state/")
// POSTs to /organizational-levels/ list users and groups (read-only, iam:users:read / iam:groups:read)
| filter not(event.type == "POST" and contains(resource, "/organizational-levels/"))
| fields timestamp, user.id, event.type, resource, event.outcome
| sort timestamp desc
| limit 50
```

```dql
// IAM API activity in this environment, by user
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
| filter in(event.type, {"POST", "PUT", "PATCH", "DELETE", "CREATE", "UPDATE"}) and contains(resource, "iam")
| filter not startsWith(resource, "/lookups/")
// SETTINGS audit events carry a base64 object ID in resource, which can contain "iam" by chance
| filter event.provider != "SETTINGS"
// App-state writes (/platform/state/…) can carry "iam" in an app ID; they are not IAM changes
| filter not startsWith(resource, "/platform/state/")
// POSTs to /organizational-levels/ list users and groups (read-only, iam:users:read / iam:groups:read)
| filter not(event.type == "POST" and contains(resource, "/organizational-levels/"))
| summarize changes = count(), by:{user.id, event.type}
| sort changes desc
| limit 25
```

## Next Steps

With your group architecture defined, proceed to configure access controls:

### Recommended Path

1. **IAM-04: Policy Authoring and Management** - Create policies for your groups
2. **IAM-05: Boundary Design Patterns** - Define what each group can see
3. **IAM-06: User Lifecycle and Provisioning** - Automate user management

> **Workshop:** See **IAM-11: Policy Persona Workshop** for a guided exercise on mapping personas to groups.

### Group Architecture Checklist

Before moving on, ensure you have:

- [ ] Chosen a group design pattern
- [ ] Defined naming conventions
- [ ] Configured SAML group mappings (if using SSO)
- [ ] Documented group ownership
- [ ] Planned separation of duties
- [ ] Designed cross-environment patterns (if applicable)

---

## Summary

In this notebook, you learned:

- Group fundamentals and properties
- Four flat group design patterns: ad hoc, role-based, team-based, and matrix
- Naming conventions for scalable group management
- SAML group mapping strategies
- Group lifecycle management and ownership
- Separation of duties through group design
- Cross-environment group patterns

---

## References

- [User Groups](https://docs.dynatrace.com/latest/administer/identity-management/group-management)
- [SAML 2.0 Integration](https://docs.dynatrace.com/latest/administer/saml)
- [Manage User Permissions](https://docs.dynatrace.com/latest/administer/access-management/working-with-policies)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
