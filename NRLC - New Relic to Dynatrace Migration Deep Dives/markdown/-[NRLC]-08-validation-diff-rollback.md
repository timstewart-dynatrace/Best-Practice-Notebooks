# NRLC-08: Validation, Diff & Rollback

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 8 of 9 | **Created:** April 2026 | **Last Updated:** 12/30/2026

## Overview

Validation is what separates a real migration from "we hope this works." This deep dive covers checking that translated DQL parses, checking that what it refers to exists in your tenant, comparing New Relic and Dynatrace results during the dual run, comparing your changes with the configuration already in the tenant, keeping a record that lets you undo each wave, and documenting translation quality. Work through these safety nets before each cutover gate.

---

## Table of Contents

1. [Three-Tier Validation Model](#tiers)
2. [DQL Syntax Validation](#syntax)
3. [Live Tenant Validation](#tenant)
4. [Behavioral Validation (Dual Run)](#behavioral)
5. [Diff Against Live Config](#diff)
6. [Rollback Record](#rollback)
7. [Translation Quality Record](#reports)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration leads, QA engineers, SRE doing cutover sign-off |
| **Access** | Permission to run DQL and read configuration in the target tenant; write permission for each object type you may need to roll back |
| **Optional tools** | Monaco or Terraform, if you manage the migrated configuration as code |
| **Recommended reading** | NRLC-02 (how the DQL under test was translated from NRQL) |
| **Permissions** | To run the example queries: `storage:metrics:read` (the `metrics` query), `storage:system:read` (the `dt.system.events` query) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements), [metric-commands (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/metric-commands)) |

<a id="tiers"></a>
## 1. Three-Tier Validation Model

Every migrated artifact passes through three tiers of validation:

| Tier | What It Checks | How | Speed | Catches |
|------|---------------|------|-------|---------|
| **Tier 1: Syntax** | Grail can parse the DQL | Verify the query without running it, or run it in a notebook | Fast | Unbalanced parentheses or braces, a wrong first command, invalid function calls |
| **Tier 2: Tenant** | Referenced metrics, entities, buckets and enrichment attributes exist | DQL lookups and API reads against the target tenant | Medium | Environment-specific drift, missing prerequisites |
| **Tier 3: Behavioral** | Same data shape and magnitudes as NR | Dual run, comparing both results | Slow (days) | Semantic translation errors |

All three tiers must pass before an artifact is production-ready. Skipping Tier 3 is the most common mistake — syntactically valid DQL can still produce wrong numbers.


![Three-Tier Validation Flow](images/08-validation-flow_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Tier | What it checks | Speed |
|------|---------------|-------|
| 1. Syntax | Grail parses the DQL (query:verify) | seconds |
| 2. Tenant | Referenced metrics, entities and buckets exist (DQL and API lookups) | minutes |
| 3. Behavioral | Same data shape/values as NR (dual-run diff) | days |

Tolerance: dashboards ±5%, alerts ±10%, SLOs ±0.5%, synthetics ±0.5%
For environments where SVG doesn't render
-->

<a id="syntax"></a>
## 2. DQL Syntax Validation

Paste each translated query into a notebook and run it, or use the query API to check it without running it (send the DQL as `query` in the request body):

```http
POST /platform/storage/query/v1/query:verify
```

Verification suits a long list of queries, because nothing is executed. It confirms that the query is well formed, not that it returns the right data. Running a query is not proof either: on the validation tenant, a filter on a nonexistent field returned 0 rows with an empty `notifications` array (10/31/2026). Tier 3 is what finds that error.

When you do run a query, read the `notifications` array as well as the rows. A warning there, such as an entity type that wasn't found, is a failure even when the query succeeds.

### Fix and Re-Verify

When a query fails, change one thing at a time and verify again. Check these NRQL habits first:

| Symptom in the translated query | Correct DQL |
|------|------|
| `field = 'value'` | `field == "value"` |
| `field IN ('a', 'b')` | `in(field, {"a", "b"})` |
| `round(val, 2)` | `round(val, decimals: 2)` |
| `sort count() desc` | `summarize c = count()`, then `sort c desc` |
| `SINCE 1 hour ago` | `from:-1h` on the `fetch` or `timeseries` command |

Keep the original NRQL next to the corrected DQL in your migration record (§7), so a reviewer can see what changed and why.

> <sub>**Sources:** [query-verify-post (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-query-v1/query-verify-post) — *"Verifies the supplied query string and other query parameters for lack of any errors"*.</sub>

<a id="tenant"></a>
## 3. Live Tenant Validation

Syntax validation only confirms the DQL parses. Tenant validation confirms the DQL refers to things that exist in *your* tenant.

Collect everything the migrated artifacts refer to, then look each item up:

| Lookup | How | Validates |
|--------|------------|-----------|
| Metric keys (`dt.host.cpu.usage`, etc.) | DQL `metrics` command (below), or `GET /api/v2/metrics` | Metric exists and has data |
| Entity types and IDs | `smartscapeNodes` (FAQ entry 16), or `GET /api/v2/entities` for classic entities | Entity present; resolves names ↔ IDs |
| Existing dashboards | `GET /platform/document/v1/documents` | Avoids duplicate creation |
| Synthetic locations | `GET /api/v2/synthetic/locations` (platform alternative, early adopter: `GET /platform/synthetic/v1/locations`, `synthetic:locations:read`) | Location exists |
| OpenPipeline enrichment rules | `GET /api/v2/settings/objects?schemaIds=builtin:openpipeline.logs.pipelines` (and `.routing`, `.ingest-sources` per scope) | The attribute a query filters on is written at ingest |
| Buckets and their retention | `GET /platform/storage/management/v1/bucket-definitions` | Bucket exists and keeps data long enough |
| Notifications | `GET /api/v2/settings/objects?schemaIds=builtin:problem.notifications` — the **schema** is blocked at upgrade (the `objects` endpoint is not); workflow-based notifications replace it | Existing notification routes you must rebuild |

Check a list of metric keys in one query. A key that is missing from the result had no series in the window:

```dql
metrics from:-24h
| filter in(metric.key, {"dt.host.cpu.usage", "dt.service.request.count", "dt.service.request.failure_count"})
| summarize series = count(), by:{metric.key}
```

> **Note — OpenPipeline API deprecation:** The direct `GET` / `POST /platform/openpipeline/v1/configurations/{id}` endpoints were deprecated in SaaS 1.327 and reached end of life on **June 29, 2026**. Read and manage OpenPipeline configuration through Settings 2.0 with the `builtin:openpipeline.<scope>.routing`, `builtin:openpipeline.<scope>.pipelines`, and `builtin:openpipeline.<scope>.ingest-sources` schemas. The current OpenPipeline API reference still documents **List configuration identifiers** (`GET /platform/openpipeline/v1/configurations`, scope `openpipeline:configurations:read`), which lists configuration identifiers only. The SaaS 1.327 and 1.342 release notes in the Sources below record the deprecation and the end-of-life date.
>
> <sub>**Sources:** [SaaS 1.327 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-327) — *"are marked as deprecated."*, [SaaS 1.342 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-342) — *"On June 29, 2026, we will deactivate the legacy Configurations API and migrate all environments to the new configuration based on the Settings API."*, [List configuration identifiers (DT docs)](https://docs.dynatrace.com/latest/reference/platform-openpipeline-v1/configurations-get) — *"you need a platform token or OAuth access token with openpipeline:configurations:read scope"*.</sub>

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
4. Investigate any discrepancy > acceptable tolerance (see Tolerance by Artifact Type below)

### Recording the Comparison

The comparison is manual. Keep one row per query, so that the result can be reviewed and repeated:

| Column | What to record |
|--------|----------------|
| Artifact | Dashboard tile, alert condition, SLO or synthetic test |
| Window | Absolute start and end time, with time zone, used on both sides |
| NRQL and result | The original query and its value |
| DQL and result | The translated query and its value |
| Delta | Difference in percent, against the tolerance below |
| Verdict | Pass, or the cause of the gap and who fixes it |

Use an absolute window that has already closed. With a relative window such as "last hour", the two queries run at different moments and cover different data. When a gap is larger than the tolerance, check the time window, the units and the entity scope before you change the query.

### Tolerance by Artifact Type

| Artifact | Tolerance |
|---------|-----------|
| Dashboard count widgets | ±5% (display) |
| Alert thresholds | ±10% during dual-alert tuning |
| SLO SLI values | ±0.5% |
| Synthetic availability | ±0.5% |
| Log volumes | ±5%, measured before the Dynatrace-only drop rules (**NRLC-07** § 5) are enabled, or with the dropped classes excluded from both counts |

<a id="diff"></a>
## 5. Diff Against Live Config

Before you create migrated artifacts, compare them with what already exists in the target DT tenant. This avoids duplicating dashboards that already exist (e.g., from a previous partial migration) and avoids overwriting configuration that another team owns.

### Step 1: Take a Baseline

Export the current configuration before each wave, and commit it to version control. With Monaco:

```bash
monaco download --manifest manifest.yaml --environment <environment-name> \
  --only-documents --only-automation --only-settings --only-slo-v2 --only-segments \
  --output-folder baseline-wave-1
```

The Dynatrace Terraform provider has an equivalent `-export` option. It leaves out dashboards and some other resources unless you name them. Without either tool, list the objects through their APIs (§3 and §6) and save the responses.

### Step 2: Classify Each Artifact

Look up each planned artifact by name in the baseline, and decide what happens to it:

| Decision | When | Action |
|--------|---------|---------|
| **Create** | Nothing in the tenant does the same job | Create it, and add its ID to the rollback record (§6) |
| **Update** | A previous wave created it | Compare the content, not only the name, then update it |
| **Conflict** | Someone else owns an object with the same name or purpose | Agree with the owner first; rename yours or reuse theirs |
| **Leave alone** | It exists in the tenant but is not part of this migration | Do nothing |

A matching name does not mean matching content, and a missing name does not prove there is no duplicate: an alert can exist under another title. Compare detectors by what they query, and workflows by their trigger.

### Step 3: Preview the Change

| How you deploy | Preview |
|----------------|---------|
| Terraform | `terraform plan` shows the changes the configuration requires |
| dtctl | `dtctl apply -f <file> --dry-run` shows what would be created |
| Settings API | `POST /api/v2/settings/objects?validateOnly=true` validates the objects without saving them |
| Monaco | `monaco deploy --dry-run` checks the file structure only. It does not connect to Dynatrace, so it is not a diff |
| By hand in the apps | A second person compares the planned object with the baseline |

### Step 4: Compare Again After the Wave

Take a second export into a new folder and compare it with the baseline (`git diff --no-index baseline-wave-1 after-wave-1`). Every difference should be an artifact you planned. The same comparison later shows whether someone changed a migrated object by hand.

> <sub>**Sources:**</sub>
> - <sub>[Monaco commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas) — *"Back up existing Dynatrace configurations."*</sub>
> - <sub>[terraform-cli-commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands) — *"Shows changes required by the current configuration."*</sub>
> - <sub>[dtctl (DT docs)](https://docs.dynatrace.com/latest/adopt/dtctl)</sub>
> - <sub>[settings-objects-post (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-objects-post) — *"the request runs only validation of the submitted settings objects, without saving them."*</sub>

<a id="rollback"></a>
## 6. Rollback Record

You can only undo what you wrote down. For every wave, keep a **rollback record**: one row per object you create or change, filled in as you go.

| Column | Why you need it |
|--------|-----------------|
| Wave and date | Limits a rollback to one wave |
| Object type | Decides how you undo it (table below) |
| Dynatrace ID | Names are not unique; the ID is what you delete or restore |
| Name | Lets a person check the row |
| Created or changed | A created object is deleted; a changed object is restored |
| Previous state | For a changed object: the version number, or the exported JSON from the §5 baseline |
| New Relic source | The dashboard, condition or monitor it replaces |

Keep the record in version control next to the baseline, one file per wave. Do not overwrite an earlier wave's file.

### How to Undo Each Object Type

| Object | Created in this wave | Changed in this wave |
|--------|----------------------|----------------------|
| Dashboard, notebook | `DELETE /platform/document/v1/documents/{id}` moves it to the trash | **Version history** > **Restore** in the app |
| Workflow | `DELETE /platform/automation/v1/workflows/{id}?trash=true` moves it to the trash; without `trash=true` it is deleted permanently | `POST /platform/automation/v1/workflows/{id}/history/{version}/restore` |
| Settings object (anomaly detector, OpenPipeline pipeline, and others) | `DELETE /api/v2/settings/objects/{objectId}` | Read `jsonBefore` from `GET /api/v2/settings/history`, then write it back with `PUT /api/v2/settings/objects/{objectId}` |
| SLO | `DELETE /platform/slo/v1/slos/{id}` | `PUT /platform/slo/v1/slos/{id}` with the definition from the baseline |
| Segment | `DELETE /platform/storage/filter-segments/v1/filter-segments/{id}` | Restore the definition from the baseline |
| Synthetic monitor | `DELETE /api/v2/synthetic/monitors/{monitorId}` | Restore the definition from the baseline |
| Bucket | Stop routing data to it. Deleting a bucket also deletes its content and is irreversible | — |

Watch the time limits. Documents in the trash are deleted permanently after 30 days, and document snapshots are also deleted after 30 days. The settings history returns only the last 2 weeks unless you filter on `modificationInfo.lastModifiedTime`. The exported baseline has no such limit, so treat it as the main copy.

The document and SLO `DELETE` calls need the object's current version in `optimistic-locking-version`. If someone edited the object after you created it, the version no longer matches the one you noted. Find out who changed it before you delete it.

### Rolling Back a Wave

1. Stop the effect first: disable the migrated workflows and detectors, so that nobody is alerted by half a configuration.
2. Undo the objects in reverse order of creation, so that nothing is left pointing at a deleted object: dashboards, workflows and SLOs before the segments and pipelines they rely on.
3. Mark each row in the record as done, or note the error.
4. Compare the tenant with the baseline again (§5, step 4).
5. Confirm that the New Relic alerts and dashboards for that wave are still active.

Rollback restores configuration, not data. Records that an OpenPipeline drop rule discarded were never stored and cannot be recovered.

If you manage the wave with Monaco or Terraform, the project files already hold part of this record. `monaco generate deletefile` builds a delete file from your project, and `monaco delete` removes those configurations. With Terraform, revert the commit and run `terraform apply`, or run `terraform destroy` on a configuration that holds only that wave. Check the plan or the delete file before you run it.

### Check the Record Against the Audit Log

Dynatrace records settings changes as audit events. Compare them with your record to find objects you forgot to write down:

```dql
fetch dt.system.events, from:-24h
| filter event.kind == "AUDIT_EVENT" and event.provider == "SETTINGS"
| filter in(event.type, {"CREATE", "UPDATE", "DELETE"}) and event.outcome == "success"
| fields timestamp, event.type, schema_id = details.dt.settings.schema_id, object_id = details.dt.settings.object_id, user.id
| sort timestamp desc
| limit 100
```

Set the window to the wave, and filter on the `user.id` that did the work. This query covers Settings objects only, so check documents, workflows and SLOs in their own apps.

**Retain each record for at least the dual-run window + 30 days.** Rollback late in a dual run is rare but not theoretical.

> <sub>**Sources:**</sub>
> - <sub>[platform-document-v1 (DT docs)](https://docs.dynatrace.com/latest/reference/platform-document-v1) — *"Deleted documents are moved to the trash and permanently deleted after 30 days."*, [document-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/platform-document-v1/document-id-delete), [document-version (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/document-version)</sub>
> - <sub>[workflow-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/platform-automation-v1/workflow-id-delete) — *"moves the workflow to trash instead of permanently deleting it."*, [workflow-id-history-version-restore-post (DT docs)](https://docs.dynatrace.com/latest/reference/platform-automation-v1/workflow-id-history-version-restore-post)</sub>
> - <sub>[settings-objects-object-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-objects-object-id-delete), [settings-objects-object-id-put (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-objects-object-id-put), [settings-history-get (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/settings-history-get) — *"If this parameter is omitted only revisions of the last 2 weeks are returned."*</sub>
> - <sub>[slo-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/platform-slo-v1/slo-id-delete), [filter-segment-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-filter-segments-v1/filter-segment-id-delete), [synthetic-monitors-monitor-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/synthetic/synthetic-monitors-monitor-id-delete)</sub>
> - <sub>[bucket-id-delete (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-management-v1/bucket-id-delete) — *"This operation will remove the content of a given bucket and then delete the bucket itself."*</sub>
> - <sub>[Monaco commands (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-reference/commands-saas), [terraform-cli-commands (DT docs)](https://docs.dynatrace.com/latest/operate/terraform-cli-commands), [stages-and-processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"The record isn't processed further and isn't stored."*</sub>
> - <sub>[audit-logs-grail (DT docs)](https://docs.dynatrace.com/latest/administer/data-security/audit-logs-grail) — *"Audit events cover changes to the settings of your environment"*</sub>

<a id="reports"></a>
## 7. Translation Quality Record

Keep one sheet for the whole migration, with one row per translated query or rebuilt artifact. It tells reviewers what still needs attention, and it is the migration's audit trail.

| Column | Content |
|---------|---------|
| **Source** | New Relic artifact and its original NRQL |
| **Result** | Dynatrace artifact, its ID and the DQL |
| **Kind of translation** | Direct, rewritten, or redesigned because there is no equivalent |
| **What changed** | Any difference in meaning: a different field, unit, percentile method or entity scope |
| **Tier 1 / 2 / 3** | Date and result of each validation tier (§1) |
| **Owner and sign-off** | Who accepted the artifact, and when |

Review the rewritten and redesigned rows first: that is where semantic errors hide. A direct translation still has to pass Tier 3. Attach the sheet for each phase to your change-management ticket, together with the rollback record (§6).

## Summary

Validation is the migration's safety net. Three tiers — syntax, tenant, behavioral — must pass before any artifact is production-ready. A baseline export and a rollback record give you reversibility. The translation quality record gives you the audit trail.

Continue to **NRLC-09** for the end-to-end runbook.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
