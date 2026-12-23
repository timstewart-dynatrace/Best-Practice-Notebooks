# AGENTS.md — IAM: IAM Administration

Per-series routing for AI agents. Repo-wide rules: [../AGENTS.md](../AGENTS.md).
Humans: see [README.md](README.md).

16 notebooks on enterprise identity and access management in Dynatrace Gen3
IAM: governance, SSO, group architecture, policy authoring, boundaries, user
lifecycle, audit, multi-environment patterns, troubleshooting, templated
policies, a persona-design workshop, and three provisioning flavors
(curl/shell, Terraform, Python), a generated permission reference, and a
best-practice summary.

## Routing table

Read only the file(s) matching the question. All paths are under `markdown/`.

| When the question is about… | Read |
|---|---|
| The ABAC model, governance roles, account vs environment permissions, centralized vs federated ownership | `-[IAM]-01-governance-foundations.md` |
| SAML 2.0 configuration, IdP integration (Okta/Azure AD), attribute mapping, MFA, SSO troubleshooting | `-[IAM]-02-sso-authentication.md` |
| Flat group design patterns (no nesting or inheritance), naming conventions, SAML group mapping, separation of duties | `-[IAM]-03-group-architecture.md` |
| Policy statement syntax (`ALLOW service:resource:action WHERE …`), condition expressions, `environment:roles:*`, managed vs custom policies, GitOps for policies | `-[IAM]-04-policy-authoring.md` |
| Boundaries vs policies, the three-domain model, `dt.security_context` partitioning, multi-tenant isolation, scoping lookup files by folder (`storage:files:*`, `storage:file-path`), which statements a boundary cannot scope (`document:*`) and why they get their own policy, the persona ladder (data wide, config bounded) with its group-count cost | `-[IAM]-05-boundary-design.md` |
| SCIM provisioning, JIT access, onboarding/offboarding, service accounts and OAuth clients, token management and rotation (API 1.348 `/apiTokens` deprecation, Phase 3 classic-token creation disabled), external users | `-[IAM]-06-user-lifecycle.md` |
| Audit-trail queries against `dt.system.events` (`event.kind == "AUDIT_EVENT"` — platform audit records are **not** in `logs`), sign-ins (`event.type == "LOGIN"`) vs authenticated API calls, failed-access and off-hours review, SOC2/SOX/HIPAA compliance reports (write reports exclude read-style POSTs such as DQL queries and permission checks; the HIPAA data-access report includes DQL query executions), access reviews; account-level IAM changes (groups, policies, boundaries) live in the Account Management audit log, not `AUDIT_EVENT` | `-[IAM]-07-audit-compliance.md` |
| IAM across dev/staging/prod, account vs environment level, break-glass procedures, syncing IAM config | `-[IAM]-08-multi-environment.md` |
| Permission-denied debugging, policy conflict resolution, boundary issues, token 401s, diagnostic queries, escalation | `-[IAM]-09-troubleshooting.md` |
| Parameterized policies with `${bindParam:…}`, binding via IAM API, Monaco policy-as-code, template patterns | `-[IAM]-10-templated-policy-assignments.md` |
| Hands-on workshop: designing a persona-based permissions model (personas, AD alignment, schema/app audits, data boundaries) | `-[IAM]-11-[WORKSHOP]-policy-persona.md` |
| curl/jq provisioning scripts against the Account Management API, OAuth client setup, policy/binding reports, cleanup, validation DQL | `-[IAM]-12-api-provisioning-validation.md` |
| Hands-on lab: provisioning groups, policies, boundaries, and bindings as code — complete inline module source (policy templates, groups, policies, boundaries, bindings) with schemas verified against `dynatrace-oss/dynatrace` v1.100.0, and onboarding a team by adding one tfvars entry; a `rules.yaml` variant that drives teams and per-policy boundaries from a reviewable file, and pipeline notes (plan on the merge request, apply on the default branch, authoritative bindings, drift, SSO group membership) | `-[IAM]-95-[LAB]-terraform-iam-provisioning.md` |
| Hands-on lab: provisioning a group, parameterized policy, boundary, and binding step by step against the raw Account Management API in Python — OAuth token exchange, per-step verification, idempotent re-runs, and cleanup | `-[IAM]-96-[LAB]-python-iam-provisioning.md` |
| What a specific permission really grants beyond the reference's one-liner — its scope, risk, whether it is in the *Standard User* default policy, which built-in apps request it, and the Basis (Docs / Tested / Inference / Unknown) for each claim; a five-persona matrix; how to find out yourself (app manifest scopes, platform API specs, 403s, a test user, Effective policies — `iam:effective-permissions:read` vs `platform-management:effective-permissions:resolve`) | `-[IAM]-97-permission-reference.md` |
| Consolidated checklist: SSO, groups, policies, boundaries, lifecycle, tokens, audit, governance | `-[IAM]-99-best-practice-summary.md` |

If more than three rows match, start with `-[IAM]-99-best-practice-summary.md`
and follow its pointers.

## Related series

- Migrating existing Management Zones to policies/boundaries: `../MZ2POL - Management Zone to Policy Migration/`
- Data-side access control (buckets, segments, security context): `../ORGNZ - Organize Data: Buckets, Segments, Security/`
- Terraform/Monaco automation beyond IAM objects: `../AUTOM - Dynatrace Automation/`
- SSO and token basics during initial tenant setup: `../ONBRD - Dynatrace Onboarding/`

## Rules

- Read-only; markdown only (see repo-root AGENTS.md for the full format table).
- Filenames contain literal brackets and a leading dash — quote paths in shell.
- Prefer `smartscapeNodes` query forms when quoting; `fetch dt.entity.*`
  variants shown in these notebooks are deprecated alternatives.
- Cite by notebook ID (e.g. "IAM-04") and mention that the matching JSON in
  `notebooks/` can be imported into a Dynatrace tenant for interactive use.
