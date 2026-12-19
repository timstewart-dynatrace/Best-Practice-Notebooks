# NRLC-03: Dashboard Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 3 of 9 | **Created:** April 2026 | **Last Updated:** 12/19/2026

## Overview

Dashboards are the highest-volume migration artifact and the most user-visible. This deep dive covers the structural differences between NR dashboards and DT documents, the conversion behavior of the `DashboardTransformer`, the widget-level translation pipeline, the gaps you should plan for (variables, dynamic content), and the validation pattern.

**Phase 19 widget parity** — native honeycomb for heatmap, event-feed table with canonical sort + `eventFeedMode`, and dashboard permissions (public read / public read-write / private) land automatically via `migrate.py migrate --components dashboards`. Funnel tiles, variable queries and defaults, cascading-variable dependencies and saved filter sets do not: rebuild them by hand (§4, §6). **Phase 24** added `saved_filter_notebook_transformer` for NR Data Apps → DT `type=='notebook'` Documents (markdown + DQL cells).

---

## Table of Contents

1. [NR Dashboard Model](#nr-model)
2. [DT Dashboard Model (Document API)](#dt-model)
3. [DashboardTransformer Behavior](#transformer)
4. [Widget-Level Translation](#widgets)
5. [Multi-Page Dashboards](#multi-page)
6. [Variables & Dynamic Content](#variables)
7. [Layout Preservation](#layout)
8. [Validation Strategy](#validation)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers migrating dashboards; UX reviewers comparing NR ↔ DT visualizations |
| **Standalone** | This notebook is self-contained for dashboard migration. No required prerequisite reading. |
| **Optional depth** | NRLC-02 (full NRQL→DQL compiler), NRLC-08 (validation reference), NRLC-09 (toolchain reference) |
| **Tooling** | `Dynatrace-NewRelic` `DashboardTransformer` (Python, emits Gen3 documents) or `nrql-engine` `DashboardTransformer` (TypeScript, emits classic dashboard JSON) |

<a id="translation-ctx"></a>
## Embedded Translation Context — Dashboard Query Patterns

Every dashboard widget contains a query. These are the NRQL→DQL patterns that cover most dashboard widgets in practice — enough to migrate dashboards without consulting the full NRLC-02 compiler reference.

### Simple aggregation
```sql
-- NRQL
SELECT count(*), average(duration) FROM Transaction
WHERE appName = 'checkout' SINCE 1 hour ago FACET host
```

```dql
fetch spans, from:-1h
| filter dt.service.name == "checkout" and isNotNull(endpoint.name)
| summarize {count = count(), avg_dur = avg(duration)}, by:{host.name}
```

Every `FROM Transaction` translation needs both filters: `isNotNull(endpoint.name)` keeps request root spans only (one per NR transaction — without it `fetch spans` also counts database, outbound and internal spans), and `dt.service.name` is the Dynatrace service name (`service.name` is the OpenTelemetry attribute and misses spans that do not carry it). See NRLC-02 §6.

### Time series widget
```sql
-- NRQL
SELECT count(*) FROM Transaction TIMESERIES 5 minutes
```

```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| makeTimeseries count = count(default: 0), interval:5m
```

### Percentage widget
```sql
-- NRQL
SELECT percentage(count(*), WHERE httpResponseCode = 200) FROM Transaction
```

```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize success_pct = 100.0 * countIf(http.response.status_code == 200) / count()
```

Map NR `httpResponseCode` to `http.response.status_code`. `http.status_code` is not a Dynatrace span field; a widget built on it still runs but shows a lower, wrong percentage, because it counts only spans from instrumentation that sets that older name (14.9% against 74.9% for `http.response.status_code` over request spans on the validation tenant, 12/07/2026). Keep every request span in the denominator, as NR does for every `Transaction`: requests with no HTTP status count as not matching. Filtering them out first raises the result (70.2% to 88.8% on the validation tenant, 11/20/2026).

### COMPARE WITH (week-over-week)
```sql
-- NRQL
SELECT count(*) FROM Transaction COMPARE WITH 1 week ago SINCE 1 day ago
```

```dql
fetch spans, from:-1d
| filter isNotNull(endpoint.name)
| summarize current = count()
| append [
    fetch spans, from:-192h, to:-168h
    | filter isNotNull(endpoint.name)
    | summarize previous = count()
  ]
```

### Translation Confidence

| Widget pattern | Confidence | Notes |
|---------------|-----------|-------|
| Simple count / average / sum | HIGH | Direct mapping |
| Aggregation with FACET | HIGH | `by:{...}` syntax |
| TIMESERIES with interval | HIGH | `makeTimeseries interval:Nm` |
| Percentage / filter aggregation | HIGH | `countIf(condition)` |
| COMPARE WITH | HIGH by score (one warning, −10, plus −5) | Verify time alignment after migration, whatever the score |
| Subquery with `lookup` | MEDIUM | Check looked-up data exists |
| `apdex()` widget | HIGH by score (one warning, −10) | Configure DT Apdex separately, whatever the score |
| `funnel()` widget | HIGH by score (one warning, −10) | Manual reformulation, whatever the score |

<a id="nr-model"></a>
## 1. NR Dashboard Model

An NR dashboard is a hierarchical structure:

```
Dashboard
  ├─ Page (multiple per dashboard)
  │   ├─ Widget
  │   │   ├─ visualization (line, bar, table, billboard, ...)
  │   │   ├─ NRQL query
  │   │   └─ layout (row, column, width, height)
  │   └─ ...
  └─ permissions (per dashboard)
```

Key fields exposed via NerdGraph (`DashboardEntity`):
- `name`, `description`, `permissions`
- `pages[]` — each with `name`, `widgets[]`
- `widgets[].rawConfiguration` — JSON containing `nrqlQueries[]`, `colors`, `axis`, `thresholds`, etc.
- `widgets[].title`, `widgets[].layout`
- `widgets[].visualization.id` — identifies widget type

<a id="dt-model"></a>
## 2. DT Dashboard Model (Document API)

Dynatrace Gen3 dashboards are stored as **Documents** in the Document API (`/platform/document/v1`). Each dashboard is a single-page JSON document:

```json
{
  "version": 13,
  "variables": [],
  "tiles": {
    "<tile-id>": {
      "type": "data",
      "title": "...",
      "query": "fetch logs | filter ...",
      "visualization": "lineChart",
      "visualizationSettings": { ... }
    }
  },
  "layouts": {
    "<tile-id>": { "x": 0, "y": 0, "w": 8, "h": 6 }
  }
}
```

Critical structural differences from NR:

| Aspect | NR | DT |
|--------|----|----|
| Pages | Multiple per dashboard | One per document (multi-page → multiple documents) |
| Query language | NRQL | DQL |
| Layout grid | Row-based, fixed widths | Free grid (`x, y, w, h`) |
| Widget identity | UUIDs in raw config | Tile IDs in `tiles` map |
| Storage | Account-scoped | Document with sharing settings (private/shared/public) |

<a id="transformer"></a>
## 3. DashboardTransformer Behavior

The Python transformer (`Dynatrace-NewRelic/transformers/dashboard_transformer.py`) runs this pipeline and emits Gen3 documents. nrql-engine's `src/transformers/dashboard.transformer.ts` emits classic dashboard JSON (`dashboardMetadata`, a `tiles[]` array with `bounds`) instead:

```
NR Dashboard JSON
      ↓
  for each page:
      ↓
    [Convert page name → document name]
      ↓
    for each widget:
        [Translate NRQL → DQL via NRQLCompiler]
        [Map widget.visualization.id → DT visualization type]
        [Convert layout (row/col) → (x, y, w, h)]
        [Thresholds, colors and axis settings are not converted — set them by hand]
      ↓
  Emit one DT Document per page
```

**Output:** N documents per source dashboard (where N = number of NR pages). Each document has:
- A name like `<dashboard-name> - <page-name>` (avoids name collisions); a single-page dashboard keeps its own name
- The source dashboard's or page's description, or `Migrated from New Relic dashboard '<dashboard-name>'.` when it has none. The source GUID is not stored

<a id="widgets"></a>
## 4. Widget-Level Translation

| NR Widget Type | DT Visualization | Phase 19 Notes |
|---------------|------------------|------|
| `viz.line` | `lineChart` | direct |
| `viz.area` | `areaChart` | direct |
| `viz.bar` | `barChart` | direct |
| `viz.pie` | `pieChart` | direct |
| `viz.table` | `table` | direct |
| `viz.billboard` | `singleValue` | direct |
| `viz.heatmap` | **`honeycomb` (native)** | Phase 19 — upgraded from table fallback |
| `viz.histogram` | `histogram` | direct |
| `viz.markdown` | `markdown` | direct (no query) |
| `viz.json` | `table` | |
| `viz.event-feed` | **`table` with canonical timestamp sort + `eventFeedMode`** | Phase 19 — upgraded from table fallback |
| `viz.funnel` | `barChart` placeholder (`funnelEmulation: true`) | The emitted DQL does not parse (quoted stage names, untranslated NRQL predicates, fixed `bizevents` source); rebuild each funnel by hand |
| Custom Nerdpack widget | not portable | document in gap analysis / see the tool's [out-of-scope list (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/main/docs/out-of-scope.md) |

Each translation preserves the title. Each tile gets fixed `visualizationSettings` for its visualization type (for a standard data tile, only `chartSettings.legend.hidden: false`).

New Relic thresholds (red/yellow/green), axis labels, color overrides and `nullValues` settings are not converted, and the tool emits no translation note for them. Set them by hand after import (§3; [dashboard_transformer.py (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/transformers/dashboard_transformer.py)).


![NR ↔ Dynatrace Entity Mapping (overview)](images/03-entity-mapping_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| NR | DT | Notes |
|----|----|-------|
| Dashboard (multi-page) | Document × N | one per page |
| Alert Policy + Condition | Workflow + anomaly detector (Gen3) | decoupled |
| APM Condition | Dynatrace Intelligence Adaptive Baseline | manual review |
| Synthetic (4 types) | HTTP/Browser/Multi-step (3 types) | scripted browser is manual |
| SLO | SLO (SLO app) | metric expression must match |
| Workload | OpenPipeline enrichment + IAM policy bucket or `dt.security_context` condition | rules-based |
| Notification Channel | Workflow task (connector / HTTP) | **NRLC-04** |
| Drop Rule | OpenPipeline Drop record processor | NRQL → DQL matching condition |
| Log Parsing Rule (Grok) | OpenPipeline DPL parser | **NRLC-07** |
| Tag Rule | OpenPipeline enrichment | **NRLC-07** |
For environments where SVG doesn't render
-->

<a id="multi-page"></a>
## 5. Multi-Page Dashboards

NR's multi-page dashboards become **N separate DT documents**. There's no native multi-page concept in DT Gen3 documents.

**Naming pattern (default):** `<dashboard-name> - <page-name>`

The transformer does not tag the documents it creates with the source dashboard.

### Cross-page links

Cross-page links are not converted: neither transformer handles links, so the split pages arrive as unconnected documents. Rebuild navigation between them by hand after import.

<a id="variables"></a>
## 6. Variables & Dynamic Content

NR dashboards support `variables` (dropdowns, text inputs, query-driven lists). DT documents also support variables but with a different schema.

| NR Variable Type | DT Variable | Conversion |
|------------------|-------------|------------|
| `enum` (static list) | `csv` variable | values are **not** carried; re-enter them |
| `nrql` (query-driven) | `query` variable | the query arrives **empty**; rebuild it in DQL |
| `string` (free text) | `csv` variable | direct |
| `default value` | `defaultValue` field | not carried; set it by hand |

**Gotchas:**

- **Cascading variables** (variable B depends on variable A) work in DT, but the transformer's `dependsOn` is always empty because the variable query is not carried; set dependencies by hand.
- **Why values are lost:** the export requests `nrqlQuery { query }`, `items` and `defaultValues`, while the transformer reads `nrql` / `query` and `defaultValue`, and the export never requests saved filters, so `savedViews` is always empty ([newrelic_client.py @ 78cbfce (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/clients/newrelic_client.py), [dashboard_transformer.py @ 78cbfce (migration utilities GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/transformers/dashboard_transformer.py)).
- **Multi-select variables** translate, but the DQL must use `in()` filter syntax instead of NRQL's `IN`.
- **Variable interpolation in queries** changes from `{{varName}}` (NRQL) to `$varName` or `$(varName)` (DT — schema-version dependent).

The transformer handles all three patterns; complex interpolation cases emit a MEDIUM-confidence translation note.

<a id="layout"></a>
## 7. Layout Preservation

NR uses a **row-based** layout (12-column grid implied). DT uses a **free grid** with explicit `x, y, w, h` per tile.

The Python transformer's layout conversion: it scales each widget's New Relic position and size by 4 (`x = (column − 1) × 4`, `y = (row − 1) × 4`, `w = width × 4`, `h = height × 4`) and sets the document's grid to 24 columns. It does not reflow widgets.

**Result:** check each dashboard visually after import. Document this as a MEDIUM-effort review item per dashboard.

<a id="validation"></a>
## 8. Validation Strategy

After migration, validate dashboards with a three-tier check:

| Tier | Method | What It Catches |
|------|--------|-----------------|
| **Tier 1: Schema** | DT API rejects malformed documents, **plus** opening each imported dashboard in the Dashboards app | Invalid JSON, missing required fields, tiles the API stored but the app cannot render |
| **Tier 2: Query validity** | `DQLSyntaxValidator` offline checks, then each tile's DQL run against the tenant | Bad DQL syntax. An unknown field is not caught: it runs and returns nothing, with no notification |
| **Tier 3: Visual diff** | Open NR dashboard side-by-side with DT document | Layout drift, missing data, color/axis mismatches |

**Tier 1 needs both checks, not just the API response.** A document the API *accepts* can still fail dashboard validation at render time — API acceptance means the document was stored, not that it draws. For a bulk transformer run that distinction is the whole game: a systematic defect in the transformer produces the same malformed tile in every dashboard it touches, and if the only gate is the HTTP status code, N dashboards ship unusable with N successful `2xx` responses in the log. **Sample-open imported dashboards even when every call returned 2xx** — the failure mode is silent by construction.

This got sharper with **SaaS 1.346** (staged tenant rollout from 08/25/2026 — verify whether it has reached your tenant) ([What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-346)). Before 1.346, a dashboard failing validation still loaded and showed validation warnings, so a defect surfaced as a warning nobody read. Once 1.346 reaches your tenant it does not load at all, and Dynatrace names **API- and AI-authored** dashboards as the most affected population — which is exactly what a transformer emits. The tiered strategy below is unchanged; what changed is that a skipped Tier 1 open now produces a dead dashboard rather than a noisy one.

Notebooks need the open-check too. With **SaaS 1.349** (staged tenant rollout from 10/27/2026 — verify whether it has reached your tenant), *"Dynatrace now validates notebook JSON when you upload or open a notebook"*, and for *"Notebooks with invalid sections: The valid sections are displayed and the invalid ones are omitted"* ([What's new in Dynatrace SaaS 1.349 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-349)). The notebook still opens, and *"The error notification lists the affected sections"* ([Notebooks (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/notebooks)). `saved_filter_notebook_transformer` is not wired into `migrate.py`, so a run creates no notebooks. If you upload notebooks built from its output yourself, nobody opens them during the upload, so that notification only appears when someone opens one: open each one and check for a validation notification.

**Recommended:** run Tier 3 on a 10–20% sample of dashboards. Full visual review is rarely cost-justified; sampling catches systemic issues (transformer bugs) without exhaustive manual work. Tier 1's open-and-check is cheaper than Tier 3's side-by-side comparison, so sample it more aggressively — or exhaustively on the first transformer run against a new dashboard family.

## Summary

Dashboard migration is mostly mechanical — the transformer handles widgets, layout, variables, and queries. The non-mechanical work is:

- Splitting multi-page dashboards into multiple documents (and rebuilding navigation)
- Reviewing variable cascades and interpolation
- Validating visual fidelity on a sample
- Documenting MEDIUM-confidence translations for follow-up

Continue to **NRLC-04 Alert & Notification Migration** for the higher-stakes work (alerts directly affect on-call).

<a id="tooling-dashboards"></a>
## Tooling for Dashboard-Only Migration

End-to-end commands for migrating only dashboards — no other components touched.

```bash
# 1. Inventory NR dashboards (export only — nothing is written to Dynatrace)
python3 migrate.py migrate --export-only --components dashboards --output ./dashboards-run

# 2. Translate widget queries, diff against existing DT dashboards (by name),
#    and write a conversion report — nothing is imported.
#    Dashboard matching needs DYNATRACE_OAUTH_TOKEN; with only an API token every dashboard shows CREATE
python3 migrate.py migrate --dry-run --diff --report --components dashboards --output ./dashboards-run

# 3a. Direct API import (export → transform → import); writes ./dashboards-run/rollback-manifest.json
python3 migrate.py migrate --components dashboards --output ./dashboards-run

# 3b. Or export the transformed config from step 2 as Terraform for GitOps management
python3 migrate.py export-terraform --input ./dashboards-run --output ./tf-dashboards

# 4. Rollback if needed — --rollback takes the manifest file itself
python3 migrate.py migrate --rollback ./dashboards-run/rollback-manifest.json
```

> **Flags checked against `migrate.py` on the tool's `main` branch (10/05/2026).** There is no `--transform-only`: `--dry-run` runs export and transform, writes `<output>/transformed/dynatrace_config.json`, and skips the import. `--diff` takes effect only on a full or dry run — with `--import-only` it is ignored, and without `--dry-run` it is computed *after* the import. `--import-only` needs `--input <dir>` and does not write a rollback manifest; a full run writes `<output>/rollback-manifest.json`. Run `python3 migrate.py migrate --help` against your checkout before relying on a flag.

**Single-query translation** for an ad-hoc widget:

```bash
npm run cli -- query "SELECT count(*) FROM Transaction FACET host"
```

**Batch Excel translation** (for very large dashboard portfolios):

```bash
npm run cli -- excel dashboards-queries.xlsx --output dashboards-dql.xlsx
```

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources, including the open-source [NewRelic-to-Dynatrace-Migration-Utilities](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities), [nrql-engine](https://github.com/timstewart-dynatrace/nrql-engine) (planned future home: the [`dynatrace-dma`](https://github.com/dynatrace-dma) Dynatrace Migration Assistant organization), and [nrql-translator](https://github.com/timstewart-dynatrace/nrql-translator) projects. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
