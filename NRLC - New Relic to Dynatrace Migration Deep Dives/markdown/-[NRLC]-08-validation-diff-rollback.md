# NRLC-08: Validation, Diff & Rollback

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 8 of 9 | **Created:** April 2026 | **Last Updated:** 12/16/2026

## Overview

Validation is what separates a real migration from "we hope this works." This deep dive covers DQL syntax validation, live tenant validation against the DT Environment Registry, diff against existing DT configuration, the rollback manifest pattern, and conversion-quality reports. These are the safety nets the migration runs through before each cutover gate.

---

## Table of Contents

1. [Three-Tier Validation Model](#tiers)
2. [DQL Syntax Validation](#syntax)
3. [Live Tenant Validation (DTEnvironmentRegistry)](#tenant)
4. [Behavioral Validation (Dual Run)](#behavioral)
5. [Diff Against Live Config](#diff)
6. [Rollback Manifests](#rollback)
7. [Conversion Quality Reports](#reports)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration leads, QA engineers, SRE doing cutover sign-off |
| **Tooling** | `Dynatrace-NewRelic` validators + `migration/` modules; `nrql-engine`'s `DQLSyntaxValidator` and `DTEnvironmentRegistry` |
| **Required reading** | NRLC-02 (validation depends on the compiler's confidence scoring) |

<a id="tiers"></a>
## 1. Three-Tier Validation Model

Every migrated artifact passes through three tiers of validation:

| Tier | What It Checks | Tool | Speed | Catches |
|------|---------------|------|-------|---------|
| **Tier 1: Syntax** | Offline pattern checks on the DQL | `DQLSyntaxValidator` | Fast | Unbalanced parentheses or braces, a wrong first command, known bad patterns |
| **Tier 2: Tenant** | Referenced metrics and entities exist; buckets and enrichment attributes checked by hand | `DTEnvironmentRegistry` | Medium | Environment-specific drift, missing prerequisites |
| **Tier 3: Behavioral** | Same data shape and magnitudes as NR | Dual-run + DQL diff | Slow (days) | Semantic translation errors |

All three tiers must pass before an artifact is production-ready. Skipping Tier 3 is the most common mistake — syntactically valid DQL can still produce wrong numbers.


![Three-Tier Validation Flow](images/08-validation-flow_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Tier | What it checks | Speed |
|------|---------------|-------|
| 1. Syntax | Offline pattern checks (DQLSyntaxValidator) | ms |
| 2. Tenant | Referenced metrics/entities exist (DTEnvRegistry) | seconds |
| 3. Behavioral | Same data shape/values as NR (dual-run diff) | days |

Tolerance: dashboards ±5%, alerts ±10%, SLOs ±0.5%, synthetics ±0.5%
For environments where SVG doesn't render
-->

<a id="syntax"></a>
## 2. DQL Syntax Validation

The `DQLSyntaxValidator` runs offline pattern checks: balanced parentheses and braces, a valid first command, known invalid patterns and anti-patterns. It makes no network call, so it cannot catch an unknown function or a field that does not exist.

With a tenant and `DYNATRACE_OAUTH_TOKEN` set, `DTEnvironmentRegistry.validate_dql_syntax` submits the query for execution. Without the OAuth token it submits nothing and returns *"No OAuth token -- live validation unavailable"*:

```http
POST /platform/storage/query/v1/query:execute
```

That catches parser errors, but not an unknown field: on the validation tenant, a filter on a nonexistent field returned 0 rows with an empty `notifications` array (10/31/2026). Tier 3 is what finds it.

### Auto-Fix Loop

When syntax validation fails, the engine attempts safe corrections via `DQLFixer`:

1. Try applying known fix patterns (named parameters, operator normalization, etc.)
2. Re-validate
3. If still failing, return failure with original DQL + attempted fix + error message

Applied fixes are returned in `result.fixes[]` for transparency.

> <sub>**Sources:** [registry/environment.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/main/registry/environment.py).</sub>

<a id="tenant"></a>
## 3. Live Tenant Validation (DTEnvironmentRegistry)

Syntax validation only confirms the DQL parses. Tenant validation confirms the DQL refers to things that exist in *your* tenant.

The `DTEnvironmentRegistry` lazy-loads tenant inventory:

| Lookup | Source API | Validates |
|--------|------------|-----------|
| Metric keys (`dt.host.cpu.usage`, etc.) | `GET /api/v2/metrics` — on a latest-Dynatrace tenant, prefer the DQL `metrics` command | Metric exists; displayName, unit |
| Entity types and IDs | `GET /api/v2/entities` — on a latest-Dynatrace tenant, prefer `smartscapeNodes` (FAQ entry 16) | Entity present; resolves names ↔ IDs |
| Existing dashboards | `GET /platform/document/v1/documents` | Avoids duplicate creation |
| Synthetic locations | `GET /api/v2/synthetic/locations` (platform alternative, early adopter: `GET /platform/synthetic/v1/locations`, `synthetic:locations:read`) | Location exists. The synthetic transformer does not use this lookup (NRLC-05 §6) |

The registry does not cover these, so check them by hand:

| Check | API |
|-------|-----|
| OpenPipeline enrichment rules | `GET /api/v2/settings/objects?schemaIds=builtin:openpipeline.logs.pipelines` (and `.routing`, `.ingest-sources` per scope) |
| Buckets and their retention | `GET /platform/storage/management/v1/bucket-definitions` |
| Notifications | `GET /api/v2/settings/objects?schemaIds=builtin:problem.notifications` — the **schema** is blocked at upgrade (the `objects` endpoint is not); workflow-based notifications replace it |

> **Note — OpenPipeline API deprecation:** The direct `GET` / `POST /platform/openpipeline/v1/configurations/{id}` endpoints were deprecated in SaaS 1.327 and reached end of life on **June 29, 2026**. Read and manage OpenPipeline configuration through Settings 2.0 with the `builtin:openpipeline.<scope>.routing`, `builtin:openpipeline.<scope>.pipelines`, and `builtin:openpipeline.<scope>.ingest-sources` schemas. The current OpenPipeline API reference still documents **List configuration identifiers** (`GET /platform/openpipeline/v1/configurations`, scope `openpipeline:configurations:read`), which lists configuration identifiers only. The SaaS 1.327 and 1.342 release notes in the Sources below record the deprecation and the end-of-life date.
>
> <sub>**Sources:** [SaaS 1.327 release notes (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-327) — *"are marked as deprecated."*, [SaaS 1.342 release notes (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-342) — *"On June 29, 2026, we will deactivate the legacy Configurations API and migrate all environments to the new configuration based on the Settings API."*, [List configuration identifiers (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api/platform-api/platform-openpipeline-v1/configurations-get) — *"you need a platform token or OAuth access token with openpipeline:configurations:read scope"*.</sub>

Common failures caught here:

- Migrated alert references `dt.host.cpu.usage` but tenant only ingests `dt.host.cpu.user` (and OOTB metric naming changed in DT version)
- Entity name lookup returns multiple matches — ambiguous selector
- Synthetic location `AWS_US_EAST_1` not enabled in target tenant

<a id="behavioral"></a>
## 4. Behavioral Validation (Dual Run)

Both platforms produce numbers from the same underlying world. Validate they agree.

### Dual-Run Pattern

1. Configure NR and DT both ingesting from the same source (during the dual-run window)
2. For each migrated artifact, run the original NRQL against NR and the translated DQL against DT for the **same time window**
3. Compare the result shape and magnitudes
4. Investigate any discrepancy > acceptable tolerance (typically 1–5% depending on artifact type)

### Comparison Tooling

The `Dynatrace-NewRelic` CLI has **no** NR-vs-DT result comparison. Its `migrate.py audit` command is a *configuration* drift check: it compares the transformed baseline a migration run wrote against the live Dynatrace tenant and reports `RENAMED`, `DELETED`, `MODIFIED` and `EXTRA` entities. It is read-only, exits 1 when it finds drift, and never queries New Relic.

```bash
# Config drift: live tenant vs the transformed baseline from a migration run
python3 migrate.py audit --baseline ./output/transformed/dynatrace_config.json --output drift.json
```

> **Known tool behaviour (commit `78cbfce`, the tool's `main` on 12/04/2026):** `audit` matches anomaly detectors on `value.name` ([audit.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/migration/audit.py)), but the detectors the tool imports carry `value.title` and no `name` ([alert_transformer.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/transformers/alert_transformer.py)). So every migrated detector is reported `DELETED`, its live copy `EXTRA`, and the command exits 1 even after a clean import. Every migrated workflow is reported `DELETED` too: the tool reads the Automation API's workflow list from a `workflows` key, but the API returns it under `results` ([automation_client.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/clients/automation_client.py)). Check migrated detectors and workflows in the tenant directly, and re-check against your checkout of the tool.

The dual-run comparison above is therefore manual: run each NRQL query in New Relic and its DQL translation in Dynatrace over the same window, record both values, and compare them against the tolerances below.

### Tolerance by Artifact Type

| Artifact | Tolerance |
|---------|-----------|
| Dashboard count widgets | ±5% (display) |
| Alert thresholds | ±10% during dual-alert tuning |
| SLO SLI values | ±0.5% |
| Synthetic availability | ±0.5% |
| Log volumes | ±5% |

<a id="diff"></a>
## 5. Diff Against Live Config

Before importing migrated artifacts, diff them against what already exists in the target DT tenant. This avoids duplicating dashboards that already exist (e.g., from a previous partial migration). The tool's diff looks up existing dashboards only (see below); it does not check Workflows or notifications, so compare those by hand before importing.

```bash
# --dry-run is what keeps this read-only: without it, --diff runs after a full import
python3 migrate.py migrate --dry-run --diff --components dashboards,alerts --output ./output
```

Output classifies each migrated entity (actions as defined in the tool's `migration/diff.py`, read 10/05/2026):

| Action | Meaning |
|--------|---------|
| `CREATE` | No match found in DT — will be created. Also the result for every entity type the diff cannot look up |
| `UPDATE` | An existing DT entity has the same name |
| `CONFLICT` | Counted in the summary, but the current diff logic never assigns it |
| `ORPHAN` | Exists in DT but not in the NR export |

The diff matches by name only for **dashboards**, and only when `DYNATRACE_OAUTH_TOKEN` is set: it reads existing dashboards through the Document API, which the tool calls only with an OAuth bearer token ([registry/environment.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/registry/environment.py)). With `DYNATRACE_API_TOKEN` alone every dashboard shows as `CREATE` and none as `ORPHAN`, so the diff cannot warn about a duplicate. It also tries management zones, but calls a registry method (`find_management_zone`) that the tool does not define at commit `78cbfce`. SLOs are always reported as `CREATE`. The default (Gen3) run's alerts (workflows, anomaly detectors), synthetic tests and workload segments are not listed at all, so an empty diff does not mean nothing will be created. `ORPHAN` lists every tenant dashboard that is not in this run, so a run without `dashboards` marks every existing dashboard `ORPHAN`. It cannot detect drift inside a matching dashboard or an alert that a previous run already migrated — check those by hand.

Always run `migrate --diff` with `--dry-run` before any full import. `--diff` is ignored with `--import-only`.

<a id="rollback"></a>
## 6. Rollback Manifests

Every full migration run generates a **rollback manifest** — a JSON record of every entity created, with enough metadata to reverse the operation.

A full `migrate` run (not `--import-only`) writes it to `<output>/rollback-manifest.json`. Any later full or `--dry-run` `migrate` run with the same `--output` (for example the §5 `--dry-run --diff`) overwrites it, and a dry run writes an empty manifest without saying so; `--rollback` on that file then has nothing to delete. Copy each wave's manifest elsewhere straight after the import, or give each run its own `--output` ([migrate.py @ 78cbfce (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/migrate.py), [migration/state.py @ 78cbfce (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/migration/state.py)).

Its shape, from the tool's `migration/state.py` (read 10/05/2026):

```json
{
  "entries": [
    {
      "entity_type": "<type>",
      "dynatrace_id": "<id>",
      "name": "<entity name>",
      "timestamp": "<ISO-8601 UTC>"
    }
  ]
}
```

### Rollback Command

```bash
python3 migrate.py migrate --rollback ./output/rollback-manifest.json
```

The rollback:

1. Reads the manifest and lists the target entities (with `--dry-run` it stops here)
2. Asks for confirmation
3. For each entity, calls the Dynatrace client's delete for that entity type, printing any failure
4. Prints a total of entities deleted and failed

**Always retain manifests for at least the dual-run window + 30 days.** Rollback at hour 71 of dual-run is rare but not theoretical.

<a id="reports"></a>
## 7. Conversion Quality Reports

Generate a quality report without importing anything. Without `--dry-run`, this command runs a full import. It writes `./output/reports/conversion-report.html` and `.json`:

```bash
python3 migrate.py migrate --dry-run --report --output ./output
```

Report sections:

| Section | Content |
|---------|---------|
| **Summary** | Counts for the run |
| **Query Details** | Queries named in migration warnings about NRQL or confidence |

The report has no manual review queue and no rollback list.

Reports are the migration's audit trail — attach them to your change-management ticket for each phase.

## Summary

Validation is the migration's safety net. Three tiers — syntax, tenant, behavioral — must pass before any artifact is production-ready. Diff and rollback give you reversibility. Conversion-quality reports give you the audit trail.

Continue to **NRLC-09 Toolchain Reference & End-to-End Runbook**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources, including the open-source [NewRelic-to-Dynatrace-Migration-Utilities](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities), [nrql-engine](https://github.com/timstewart-dynatrace/nrql-engine) (planned future home: the [`dynatrace-dma`](https://github.com/dynatrace-dma) Dynatrace Migration Assistant organization), and [nrql-translator](https://github.com/timstewart-dynatrace/nrql-translator) projects. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
