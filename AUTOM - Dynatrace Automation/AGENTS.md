# AGENTS.md — AUTOM: Dynatrace Automation

Per-series routing for AI agents. Repo-wide rules: [../AGENTS.md](../AGENTS.md).
Humans: see [README.md](README.md).

14 notebooks on automating Dynatrace configuration and operations: the tool
landscape (Settings API, Monaco, Terraform, Workflows, SDKs), CI/CD and GitOps
pipelines, tenant-to-tenant migration, a Terraform GitOps bootstrap recipe,
four hands-on labs, and a best-practice checklist.

## Routing table

Read only the file(s) matching the question. All paths are under `markdown/`.

| When the question is about… | Read |
|---|---|
| Which automation tool to pick (Monaco vs Terraform vs API vs SDK), decision framework, zero-to-GitOps setup path, token-type overview (platform token / OAuth first; classic access tokens only where the environment still has them) | `-[AUTOM]-01-automation-landscape.md` |
| Settings 2.0 API — schemas, objects CRUD via `/api/v2/settings` with a platform token (`settings:objects:*`), `validateOnly` dry runs, `externalId` upserts and `updateToken`, the schema catalog by domain (`builtin:*` IDs), classic Config API contrast; the catalog's **Upgrade status** column (Blocked / Carries forward / Verify) — which `builtin:*` schemas are removed at the upgrade to the latest Dynatrace, why blocking hits Monaco and Terraform harder than the objects API, and `davis.anomaly-detectors` as the named Gen3 target. This is the catalog other series cite for upgrade status. | `-[AUTOM]-02-settings-api.md` |
| Monaco CLI — manifest.yaml (`token` + `platformToken`), `monaco download`/`deploy` and the `--only-*` flags, YAML config structure with `type: slo-v2` as the worked example, the platform type blocks (`segment`, `automation`, `document`, `bucket`) with version gates, references between configs, delete files, multi-environment projects; using a download as a backup — what it does not capture (credentials, filtered and read-only settings, other owners' objects, `--admin-access`, `monaco account download`); classic MZ/auto-tag/alerting shapes in a labelled block | `-[AUTOM]-03-monaco.md` |
| Terraform provider — API Token vs Platform Token vs OAuth client auth, `DYNATRACE_HTTP_OAUTH_PREFERENCE`, resource catalog by domain, `-export -ref -id`, state leakage, mint-out-of-band; Gen3 platform resources first (workflows, documents, segments, `dynatrace_platform_slo`, `dynatrace_davis_anomaly_detectors`, maintenance) with classic resources in a labelled block naming each successor and the categories that need OAuth client credentials — platform SLOs and IAM (Grail buckets: the resource page documents OAuth, the provider code path also takes a Platform Token — verify in non-production); per-resource **Upgrade status** in the resource catalog — which `dynatrace_*` resources map onto schemas removed at upgrade (including the `dynatrace_maintenance` → `dynatrace_maintenance_windows` case where the provider-deprecation fix and the upgrade fix coincide), and why the auth column is not a proxy for survival | `-[AUTOM]-04-terraform.md` |
| Workflows as an automation option — components, Problem/event triggers, template-format workflow YAML with `predecessors`, connector action IDs (Slack, ServiceNow, email), HTTP Request `payload` and the allowlist, auto-remediation patterns, agentic workflow actions (overview; depth lives in the WFLOW series) | `-[AUTOM]-05-workflows.md` |
| TypeScript SDK (`@dynatrace-sdk`), Python via the REST APIs (no official Python SDK), programmatic queries (`queryExecutionClient` start + poll) and config, the hosted Dynatrace MCP server (the local npm server is deprecated) | `-[AUTOM]-06-sdks.md` |
| CI/CD pipelines — GitHub Actions, GitLab, Bitbucket, Bamboo, Azure DevOps, ArgoCD/Flux, Operator GitOps, Vault, drift detection (`terraform_wrapper: false` for `-detailed-exitcode`), ephemeral Platform Token minting, S3 native state locking (`use_lockfile`), GitHub OIDC immutable `sub`, SDLC deployment events; policy-as-code gates (OPA/Conftest, Sentinel) including the `blocked_at_upgrade.rego` gate that fails the build when a resource type whose schema is removed at upgrade enters the repo, run warn-then-deny as a migration ratchet; and the entity-selector activity window — selectors match only entities active within the last 24 hours, with the `entityId` filter as the documented exception for inactive entities | `-[AUTOM]-07-cicd-integration.md` |
| Moving config between tenants — Monaco/Terraform export-import, Managed→SaaS, consolidation, validation; `-export -migrate` vs `-ref` (mutually exclusive; `-migrate` is the tenant-to-tenant one), bulk vs iterative export, the export output structure, importing to the target; which config types are portable (platform types first, classic ones only to a classic target); per-config-type count comparison across two Monaco downloads; platform credentials for platform configs on both sides; the SaaS Upgrade Assistant as documented | `-[AUTOM]-08-migration-automation.md` |
| Standing up a Terraform GitOps shop — repo layout, state backends (S3 with native `use_lockfile` locking / GCS / Azure / HCP), credentials (API token, platform token, plus an OAuth client for IAM), promotion, `prevent_destroy` lifecycle protections, secrets end-to-end, team onboarding — examples built on platform SLOs, problem-routing workflows and Grail buckets | `-[AUTOM]-09-terraform-gitops-setup-recipe.md` |
| Hands-on lab: account-level IAM via Terraform — OAuth client scopes, `dynatrace_iam_group`/`_policy`/`_bindings_v2`, permission statements from the IAM policy reference, management-zone conditions by name, bindings re-assign-all gotcha (V1 and V2 both overwrite), IAM being excluded from the provider's default export (per its own `-list-exclusions`, since account management needs OAuth) | `-[AUTOM]-95-[LAB]-terraform-iam.md` |
| Hands-on lab: GitHub Actions pipeline — one OIDC token, two parallel trusts (AWS IAM for S3 state, Vault for the Platform Token), the immutable `sub` format for repos created after 07/15/2026, plan-comment PRs, environment-gated apply (required reviewers need a public repo or GitHub Enterprise), Terraform 1.11+ | `-[AUTOM]-96-[LAB]-cicd-github-actions.md` |
| Hands-on lab: Monaco walkthrough built on an `slo-v2` SLO — install, access token + platform token (`.apps.` URL; `app-engine:apps:run`, `settings:*`, `slo:*` scopes), manifest, download (`--only-slo-v2`), author an SLO with a DQL SLI, reference a segment, dry-run, deploy, delete (no `--dry-run` for delete), per-environment target overrides, CI/CD, validating dashboard configs before deploying them | `-[AUTOM]-97-[LAB]-monaco.md` |
| Hands-on lab: Terraform provider basics — first resource (a notebook `dynatrace_document`), provider auth (`client_id`/`client_secret`/`account_id`), Settings 2.0, `import` blocks + `-generate-config-out`, variables, directory-per-environment, state, drift | `-[AUTOM]-98-[LAB]-terraform.md` |
| Consolidated checklist: token management, per-tool best practices, governance, tool selection | `-[AUTOM]-99-best-practice-summary.md` |

If more than three rows match, start with `-[AUTOM]-99-best-practice-summary.md`
and follow its pointers.

## Related series

- Workflow authoring depth (triggers, notifications, JavaScript actions): `../WFLOW - Workflows and Alert Notifications/`
- IAM concepts behind the Terraform IAM lab (policies, groups, boundaries): `../IAM - IAM Administration/`
- GitOps for the DynaKube CR and Dynatrace Operator specifically: `../K8S - Kubernetes Monitoring/`
- SLOs as code (`dynatrace_platform_slo` with a DQL SLI, Monaco `slo-v2`; classic `dynatrace_slo_v2` for existing SLOs only) and Site Reliability Guardians (`dynatrace_site_reliability_guardian`, guardian objectives/thresholds, CI/CD pipeline gating): `../SLO - Service Level Objectives/`

## Rules

- Read-only; markdown only (see repo-root AGENTS.md for the full format table).
- Filenames contain literal brackets and a leading dash — quote paths in shell.
- Prefer `smartscapeNodes` query forms when quoting; `fetch dt.entity.*`
  variants shown in these notebooks are deprecated alternatives.
- Cite by notebook ID (e.g. "AUTOM-04") and mention that the matching JSON in
  `notebooks/` can be imported into a Dynatrace tenant for interactive use.
