# NRLC-06: SLO & Workload Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 6 of 9 | **Created:** April 2026 | **Last Updated:** 12/30/2026

## Overview

SLOs are the service contracts that survive migration only if their math survives. Workloads are the groupings that determine what an SLO targets. This deep dive covers SLO metric expression migration, how to confirm that each rebuilt SLO evaluates, how to compare its value with New Relic, and how to rebuild NR workloads as Gen3 OpenPipeline enrichments + IAM-scoped buckets.

**Key transactions:** rebuild each NR Key Transaction from three parts: an SLO whose DQL indicator is filtered to that endpoint, an OpenPipeline **Add fields** processor that marks its spans (for example `key_transaction = "checkout"`), and an alert or workflow scoped to the same endpoint (**NRLC-04**). Tag the SLO with the key transaction's name so you can trace it back to New Relic.

> <sub>**Sources:** [stages-and-processors (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors) — *"Adds fields with name and value."*</sub>

---

## Table of Contents

1. [SLO Models Compared](#slo-models)
2. [Metric Expression Migration](#expressions)
3. [Confirm Each SLO Evaluates](#evaluates)
4. [Workload → OpenPipeline Enrichment + IAM Policy](#workloads)
5. [Entity Selector Translation](#selectors)
6. [Validation — 7-Day SLI Delta](#validation)
7. [Working Sequence for SLO-Only Migration](#sequence)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | SRE leads, service owners maintaining SLOs |
| **Standalone** | This notebook is self-contained for SLO + workload migration. No required prerequisite reading. |
| **Optional depth** | NRLC-02 (NRQL→DQL translation), NRLC-08 (validation), NRLC-09 (end-to-end runbook) |
| **Stakes** | SLOs drive SLA reporting; arithmetic mismatch causes compliance issues |

<a id="translation-ctx"></a>
## Embedded Translation Context — SLO Indicator Patterns

Every SLO contains a NRQL indicator query that must produce the equivalent DQL. The patterns below cover the vast majority of SLO indicators.

### Availability SLO
```sql
-- NRQL: "good" events / total
SELECT percentage(count(*), WHERE error IS FALSE) FROM Transaction
-- target: > 99.9
```

```dql
// DQL (SLI): share of requests that did not fail, per service, as an array of doubles
timeseries {total = sum(dt.service.request.count), failures = sum(dt.service.request.failure_count, default:0)}, by:{dt.smartscape.service}
| fieldsAdd sli = (((total[] - failures[]) / total[]) * 100)
// target: 99.9
```

Base availability on the service request metrics (or on `span.status_code == "error"` for span-level SLIs), not on `error`. `error` is not a Dynatrace field: `isNull(error)` treats every request without a custom `error` attribute as good, and on the validation tenant it read 97.8% where `span.status_code` gave 96.2% over the same request spans (10/05/2026) — an SLO that reads healthier than reality.

### Latency SLO
```sql
-- NRQL
SELECT percentage(count(*), WHERE duration < 0.5) FROM Transaction
-- target: > 99
```

```dql
fetch spans
| filter isNotNull(endpoint.name)
| makeTimeseries {total = count(), good = countIf(duration < 500ms, default: 0)}
// total has no default: an interval without requests has no SLI, not a bad one
| fieldsAdd sli = 100.0 * good[] / total[]
// target: 99
```

### Error budget burn rate
```sql
-- NRQL
SELECT count(*) FROM TransactionError SINCE 1 hour ago
-- threshold: above (1 - SLO_target) * total
```

```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize error_rate = 100.0 * countIf(span.status_code == "error") / count()
// target inverted: error budget = 100 - SLO target
```

### What to Check per Indicator Pattern

| Indicator pattern | Check before you create the SLO |
|------------------|-------|
| Percentage-based SLI | Translates directly; confirm both sides count the same requests |
| Threshold-based with `duration` | Use a duration literal (`duration < 500ms`); `duration("500ms")` does not parse |
| Error budget burn | Verify alignment of denominator |
| Multi-source SLI (joined data) | No direct translation; rebuild it by hand and compare it against New Relic first |

<a id="slo-models"></a>
## 1. SLO Models Compared

### NR SLO Model

An NR SLO has:
- `target` (e.g., 99.9%)
- `timeWindow` (rolling 7d, 28d, etc.)
- `indicator` (a NRQL query computing the SLI value)
- `threshold` (the value the SLI must satisfy)
- entities the SLO targets (via workload or entity selector)

### DT SLO Model (Service-Level Objectives app)

The migration target is the Grail-based **Service-Level Objectives** app, reached through the **SLO Service Public API** (Terraform: `dynatrace_platform_slo`). A DT SLO has:
- `name`, `description`, `tags`
- `criteria` — `target` (numeric percentage), optional `warning` (early-warning percentage), and the evaluation timeframe as `timeframeFrom` / `timeframeTo` (e.g. `now-7d` / `now`)
- `customSli.indicator` — a DQL query that returns `sli` as an array of doubles, in percent
- optional filter segments that scope the SLI (bucket + enriched-attribute scope in Gen3)

Structurally similar; the math layer is what migrates.

> **Not the classic SLO.** `builtin:monitoring.slo` (Terraform `dynatrace_slo_v2`, API token scopes `slo.read`, `slo.write`, `settings.read`, `settings.write`) is **SLO Classic**. Use it only to manage classic SLOs that already exist; author migrated SLOs in the modern app, which authenticates with platform permissions (`slo:slos:read` / `slo:slos:write`). SLO-05 covers both paths and the classic surface's upgrade status. Dynatrace's upgrade guidance for existing classic SLOs is to *"keep both SLOs running for one evaluation period and compare the values before you remove the Classic SLO."*

> <sub>**Sources:** [Create SLO (DT docs)](https://docs.dynatrace.com/latest/operate/create-slo) — *"Your query must include an sli field that returns an array of double type values"*, [Upgrade from Service-Level Objectives Classic (DT docs)](https://docs.dynatrace.com/latest/best-practices/keep-problems-and-alerting-working/service-level-objective-upgrade-classic), [dynatrace_platform_slo resource (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/platform_slo.md) — *"an OAuth client including the following permissions: View SLOs (`slo:slos:read`) and Create and edit SLOs (`slo:slos:write`)"*, [dynatrace_slo_v2 resource (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/slo_v2.md) — "schemaId: `builtin:monitoring.slo`"; *"This resource requires the API token scopes Read SLO (`slo.read`), Write SLO (`slo.write`), Read settings (`settings.read`) and Write settings (`settings.write`)"*.</sub>

<a id="expressions"></a>
## 2. Metric Expression Migration

The SLI is a fraction:

```text
SLI = good_events / total_events
```

Both NR and DT model this; the difference is how each side counts.

### Example — Availability SLO

**NR NRQL indicator:**
```sql
SELECT count(*) FROM Transaction WHERE error IS FALSE
```

**NR threshold:** result / total > 0.999

**DT SLI (DQL):**
```dql
// DQL (SLI): share of requests that did not fail, per service, as an array of doubles
timeseries {total = sum(dt.service.request.count), failures = sum(dt.service.request.failure_count, default:0)}, by:{dt.smartscape.service}
| fieldsAdd sli = (((total[] - failures[]) / total[]) * 100)
// target: 99.9
```

**DT target:** 99.9

### Example — Latency SLO

**NR NRQL indicator:**
```sql
SELECT percentage(count(*), WHERE duration < 0.5) FROM Transaction
```

**DT SLI (DQL):**
```dql
fetch spans
| filter isNotNull(endpoint.name)
| makeTimeseries {total = count(), good = countIf(duration < 500ms, default: 0)}
// total has no default: an interval without requests has no SLI, not a bad one
| fieldsAdd sli = 100.0 * good[] / total[]
// target: 99
```

**Conversion considerations:**

- NR units in NRQL are often seconds; DT durations take a duration literal (`500ms`). To turn a duration into a number, divide by a unit (`duration / 1ms`)
- NR's `error IS FALSE` maps to "request not failed": the `dt.service.request.failure_count` metric, or `coalesce(span.status_code, "unset") != "error"` on request spans, because `span.status_code` is null on successful requests and `!=` does not match null. `isNull(error)` is not a translation — `error` is not a Dynatrace field. The two options can differ: the metric follows Dynatrace failure detection, the span filter follows span-level errors (measure the gap on your own services), so use the same one for the SLI and for the NR comparison
- Time windows: NR `SINCE 7 days ago` becomes the SLO criteria timeframe `timeframeFrom: now-7d`, `timeframeTo: now`
- Entity scope: NR's workload becomes a DT bucket + enriched-attribute filter (Gen3 pattern)

<a id="evaluates"></a>
## 3. Confirm Each SLO Evaluates

Before you compare anything with New Relic, confirm that the Dynatrace side works on its own. An SLO can be created successfully and still have no value, because its indicator names a metric, field or service that returns nothing. Check three things per SLO.

**1. The metrics the indicator reads exist and have data.** List the keys your SLOs use. A key that is missing from the result had no series in the window:

```dql
metrics from:-24h
| filter in(metric.key, {"dt.host.cpu.usage", "dt.service.request.count", "dt.service.request.failure_count"})
| summarize series = count(), by:{metric.key}
```

**2. The indicator returns an `sli` value.** Run the indicator itself in a notebook, and count the services that have no value:

```dql
timeseries {total = sum(dt.service.request.count), failures = sum(dt.service.request.failure_count, default:0)}, by:{dt.smartscape.service}, from:-1h
| fieldsAdd sli = (((total[] - failures[]) / total[]) * 100)
| fieldsAdd sli_avg = arrayAvg(sli)
| summarize services = count(), no_value = countIf(isNull(sli_avg)), lowest = min(sli_avg)
```

`services` should match the number of services you expect the SLO to cover, and `no_value` should be 0. In a latency SLI built on spans, also confirm that no NRQL syntax is left in the filter.

**3. The saved SLO evaluates.** Open it in the **Service-Level Objectives** app, or start an evaluation through the SLO Service Public API (`POST /platform/slo/v1/slos/evaluation:start`, scope `slo:slos:read`), then poll for the result if it is not returned directly.

None of these checks query New Relic. **Math equivalence is a separate manual step:** for each migrated SLO, run the original NRQL indicator in New Relic and the DQL SLI in Dynatrace over the same window, and compare the two values (§6).

> <sub>**Sources:** [slo-evaluation-start-post (DT docs)](https://docs.dynatrace.com/latest/reference/platform-slo-v1/slo-evaluation-start-post), [create-slo (DT docs)](https://docs.dynatrace.com/latest/operate/create-slo) — *"Your query must include an sli field that returns an array of double type values"*.</sub>

<a id="workloads"></a>
## 4. Workload → OpenPipeline Enrichment + IAM Policy

NR workloads are user-defined entity collections, scoped by entity tags or explicit GUID lists.

In **Dynatrace Gen3**, the equivalent is built on **OpenPipeline enrichment** — ingested data is enriched with workload-identifying attributes at ingest (e.g., `workload.name`, `team.owner`, `environment`), and **IAM policies** scope access by bucket (`storage:bucket-name`, fed by **bucket routing**) or by `dt.security_context`, so write the workload identifier into `dt.security_context` as well, or route each workload to its own bucket. `workload.name` itself is queryable in DQL but is not an IAM condition: the record-level conditions for `storage:logs:read` are a fixed list (`storage:bucket-name`, `storage:dt.security_context`, `storage:k8s.namespace.name`, `storage:host.name` and a few more). This is fundamentally different from the Gen2 management-zone or auto-tagging approach (both of which scope entity *visibility*); the Gen3 model scopes the *data itself* via attributes that travel with every record.

| NR Workload Field | Gen3 Equivalent |
|------------------|------------------|
| `name` | OpenPipeline enrichment value (e.g., `workload.name = "checkout"`) |
| `entityGuids[]` | OpenPipeline matcher resolves the entity by name/host group and emits the enriched attribute |
| `entitySearchQueries[]` (NRQL filter) | OpenPipeline matcher conditions (matchesValue on namespace, host group, etc.) |
| Tags-based selection | OpenPipeline matcher reads existing tags and emits a normalized workload attribute |

A bucket condition reads `storage:bucket-name = "workload_checkout_logs"`. Once enriched, the workload identifier is queryable in DQL (`filter workload.name == "checkout"`) and durable across dashboards, alerts, and SLOs without depending on Gen2 entity grouping.

Build the pieces for each workload in this order:

1. The OpenPipeline enrichment that writes the workload identifier, and `dt.security_context` or a bucket assignment if access depends on it.
2. A **segment** that filters on the enriched attribute, so users can pick the workload in an app. Create it in the UI, with `POST /platform/storage/filter-segments/v1/filter-segments` (scope `storage:filter-segments:write`), or as a `dynatrace_segment` Terraform resource.
3. The **IAM policy**, only when the workload also limits who can read the data. IAM policies are created at account or environment level through the Account Management API; they are not Settings objects.

A segment narrows what a user sees; it does not restrict access. Only the IAM policy does.

> <sub>**Sources:**</sub>
> - <sub>[iam-policystatements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)</sub>
> - <sub>[filter-segment-post (DT docs)](https://docs.dynatrace.com/latest/reference/storage/platform-storage-filter-segments-v1/filter-segment-post)</sub>
> - <sub>[segments-concepts-visibility (DT docs)](https://docs.dynatrace.com/latest/administer/segments/concepts/segments-concepts-visibility) — *"All queries, with or without segments, always respect data access permissions enforced by IAM policies."*</sub>
> - <sub>[create an IAM policy (DT docs)](https://docs.dynatrace.com/latest/reference/account-management-api/policy-management/iam-v1-repo-level-type-level-id-policies-post)</sub>

<a id="selectors"></a>
## 5. Entity Selector Translation

DT entity selectors are the language for entity rules. Common patterns:

| NR Concept | DT Entity Selector |
|-----------|---------------------|
| All hosts in account | `type(HOST)` |
| Hosts tagged `env:prod` | `type(HOST),tag("env:prod")` |
| Specific service by name | `type(SERVICE),entityName.equals("checkout-service")` (plain `entityName("…")` is a contains match) |
| Services in a namespace | `type(SERVICE),fromRelationships.<relationship>(type(CLOUD_APPLICATION_NAMESPACE),entityName.equals("prod"))`. Look up `<relationship>` with `GET /api/v2/entityTypes/SERVICE` (`fromRelationships`) |
| All entities in a workload | `tag("workload:<name>")` (Gen2 entity tag) **or** Gen3 DQL filter `filter workload.name == "<name>"` (attribute set by OpenPipeline enrichment) |

**Recommendation:** prefer **entity selectors over GUIDs** in any migrated artifact (dashboards, alerts, SLOs). Selectors are portable across tenants; GUIDs are not.

> <sub>**Sources:** [entity-selector (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/monitored-entities/entity-selector) — *"Changes the value operator of the entity name criterion to equals."* and *"To fetch the list of available relationships issue the GET entity type call and check the fromRelationships and toRelationships fields"*. **Dictionary:** model `dt.entity.cloud_application_namespace` exists and `dt.entity.kubernetes_namespace` does not (`fetch dt.semantic_dictionary.models`, control `dt.entity.service` returned), read 12/15/2026.</sub>

<a id="validation"></a>
## 6. Validation — 7-Day SLI Delta

Over a 7-day window, run each SLO's NRQL indicator in New Relic and its DQL SLI in Dynatrace, and compare. Run the §3 checks first, so that you compare SLOs that already evaluate. Acceptance criteria:

- Per-SLO delta ≤ 0.5% (tunable per service-criticality)
- All SLOs report a value in every evaluation window
- Bucket + enriched-attribute scope returns the same entity count in both platforms (±5%)

When delta exceeds tolerance:

1. Compare the values day by day — is the delta consistent (suggests a math bug) or sporadic (suggests data-availability issues)?
2. Check unit conversion (ms vs. s vs. ns)
3. Check entity scope — is the bucket / OpenPipeline enrichment filter capturing the same set as NR's workload?
4. Check time alignment — NR's `SINCE 7 days ago` may bin differently than DT's `from:-7d`

<a id="sequence"></a>
## 7. Working Sequence for SLO-Only Migration

1. **Inventory.** List every NR SLO with its indicator NRQL, target, time window and the workload or entities it covers. List every NR workload with its selection rule.
2. **Build the workload scope first** (§4), because the SLO filters depend on the enriched attribute. Confirm the attribute is present on new data before you go on.
3. **Translate each indicator** with the patterns in § Embedded Translation Context and §2, and run it in a notebook.
4. **Create the SLOs** in the Service-Level Objectives app, through the SLO Service Public API, or as `dynatrace_platform_slo` Terraform resources. Note each SLO's ID next to its New Relic source, so that you can roll back (**NRLC-08** §6).
5. **Confirm each SLO evaluates** (§3).
6. **Compare NR and DT SLI values** over the same 7-day window (§6), and sign off per SLO.

SLOs do not depend on alerts, so you can move them on their own. Move the alerts that watch an SLO after the SLO itself has passed step 6.

## Summary

SLO migration succeeds when the math is equivalent within tolerance. First confirm that the Dynatrace SLOs evaluate and reference real metrics, then compare them with New Relic by hand. Workloads become OpenPipeline enrichment, plus a segment for filtering and an IAM policy where access must be limited. Always run the 7-day delta check before declaring SLO migration complete.

Continue to **NRLC-07 Logs, Tags & Drop Rules**.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
