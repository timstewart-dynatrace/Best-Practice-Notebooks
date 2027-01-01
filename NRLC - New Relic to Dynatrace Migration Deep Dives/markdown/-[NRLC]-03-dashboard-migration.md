# NRLC-03: Dashboard Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 3 of 9 | **Created:** April 2026 | **Last Updated:** 01/01/2027

## Overview

Dashboards are the highest-volume migration artifact and the most user-visible. This deep dive covers the structural differences between NR dashboards and DT documents, how to rebuild a dashboard page by page, which visualization replaces each NR widget type, the parts with no direct equivalent (funnels, custom Nerdpack widgets, multi-page dashboards), and the validation pattern.

**Plan the manual work first.** Widget queries translate with a small set of patterns (see the embedded context below). The time goes into the rest: funnel widgets, variable queries and defaults, thresholds and colors, links between pages, and sharing settings all need a decision per dashboard (§3–§6).

---

## Table of Contents

1. [NR Dashboard Model](#nr-model)
2. [DT Dashboard Model (Document API)](#dt-model)
3. [Rebuilding a Dashboard](#rebuild)
4. [Widget-Level Translation](#widgets)
5. [Multi-Page Dashboards](#multi-page)
6. [Variables & Dynamic Content](#variables)
7. [Layout Preservation](#layout)
8. [Validation Strategy](#validation)
9. [Runbook: Dashboard-Only Migration](#runbook-dashboards)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers migrating dashboards; UX reviewers comparing NR ↔ DT visualizations |
| **Standalone** | This notebook is self-contained for dashboard migration. No required prerequisite reading. |
| **Optional depth** | NRLC-02 (translating NRQL by hand), NRLC-08 (validation reference), NRLC-09 (end-to-end runbook, configuration as code) |
| **NR access** | Read access to the source dashboards and their JSON |
| **DT access** | Permission to create and share documents, and to read the Grail data the tiles query |
| **Permissions** | To run the example queries: `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="translation-ctx"></a>
## Embedded Translation Context — Dashboard Query Patterns

Every dashboard widget contains a query. These are the NRQL→DQL patterns that cover most dashboard widgets in practice — enough to migrate dashboards without consulting the full NRLC-02 translation guide.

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

Every `FROM Transaction` translation needs both filters: `isNotNull(endpoint.name)` keeps request root spans only (one per NR transaction — without it `fetch spans` also counts database, outbound and internal spans), and `dt.service.name` is the Dynatrace service name (`service.name` is the OpenTelemetry attribute and misses spans that do not carry it). See NRLC-02.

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

### What to Check per Widget Pattern

| Widget pattern | What to check after translating |
|---------------|-------|
| Simple count / average / sum | Same event scope: both request filters above are present |
| Aggregation with FACET | `by:{...}` uses a field that is populated; carry an NRQL `LIMIT` over as `sort` plus `limit` |
| TIMESERIES with interval | `makeTimeseries interval:Nm` matches the NR bucket size |
| Percentage / filter aggregation | `countIf(condition)` over the full denominator |
| COMPARE WITH | Both windows have the same length and the offset is right |
| Subquery with `lookup` | The looked-up data exists in Grail |
| `apdex()` widget | The threshold `T` is carried into the query; Apdex for the service or application is configured separately in Dynatrace |
| `funnel()` widget | Rebuild by hand (§4) |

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
  "version": 21,
  "variables": [],
  "tiles": {
    "<tile-id>": {
      "type": "data",
      "title": "...",
      "query": "fetch logs | filter ...",
      "visualization": "lineChart",
      "visualizationSettings": { ... },
      "querySettings": {}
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

> <sub>**Sources:** [document-structure-dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/document-api/document-structure-dashboards) — *"Query-specific settings object. Can be empty."*, *"Use `21` for new dashboards."*</sub>

<a id="rebuild"></a>
## 3. Rebuilding a Dashboard

Work through one NR page at a time. Each page becomes one Dynatrace dashboard:

1. **Name the document.** Use `<dashboard-name> - <page-name>` so pages with the same name in different dashboards don't collide. A single-page dashboard keeps its own name.
2. **Record the origin.** Carry over the description, and add the source dashboard's name and GUID. You need them for the side-by-side check in §8.
3. **Translate each widget's NRQL to DQL**, using the patterns above, and run the query before you put it in a tile.
4. **Choose the visualization** from the table in §4.
5. **Set thresholds, colors, axis labels and units by hand.** NR keeps them in the widget's `rawConfiguration`; Dynatrace keeps them in the tile's `visualizationSettings`, in a different structure.
6. **Recreate the variables** (§6) and reference them in the tile queries.
7. **Place the tiles** (§7).
8. **Set sharing** to match the NR permission:

| NR permission | Dynatrace sharing |
|---------------|-------------------|
| `private` | Leave the document unshared |
| `public_read_only` | Turn on **Visible to anyone in your environment (Read only)** |
| `public_read_write` | No environment-wide edit switch: the "access for all" option is view-only. Give edit permission to a user group, or distribute an edit link |

**Rebuild one dashboard in the app before you script anything.** Then open **Edit JSON** on it: that JSON is a working template for the rest, and you can upload a dashboard from a JSON file or manage it as code (§9).

> <sub>**Sources:** [Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new), [Share documents (DT docs)](https://docs.dynatrace.com/latest/adopt/dynatrace-ui/share) — *"No write access: this is view-only sharing."*, [newrelic_one_dashboard (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/one_dashboard.html.markdown). **Derived:** the permission table pairs the three NR `permissions` values with the documented sharing options.</sub>

<a id="widgets"></a>
## 4. Widget-Level Translation

| NR Widget Type | DT Visualization | Rebuild notes |
|---------------|------------------|------|
| `viz.line` | `lineChart` | Query returns a time series |
| `viz.area` | `areaChart` | Query returns a time series |
| `viz.bar` | `categoricalBarChart` | NR's bar widget compares facet values. In Dynatrace, `barChart` plots bars *over time*; use it for NR's stacked bar widget |
| `viz.pie` | `pieChart` | `summarize … by:{category}` |
| `viz.table` | `table` | |
| `viz.billboard` | `singleValue` | Set the warning and critical colors as thresholds |
| `viz.heatmap` | `heatmap` | Group by a `range()` bucket plus the facet. `honeycomb` fits better when each cell is one entity with one value |
| `viz.histogram` | `histogram` | `summarize count(), by:{range(field, bucket)}` replaces NRQL `histogram()` |
| `viz.markdown` | Markdown tile | A tile type, not a visualization; no query |
| `viz.json` | `raw` | Shows the raw query result |
| `viz.event-feed` | `table` | `sort timestamp desc` plus a `limit` (`start_time` on spans) |
| `viz.funnel` | `categoricalBarChart` | No funnel visualization. See below |
| Custom Nerdpack widget | not portable | Document it in the gap analysis and decide per widget: standard tile, code tile, or retire |

Histogram query, checked on the validation tenant (12/23/2026):

```dql
fetch spans, from:-1h
| filter isNotNull(endpoint.name)
| summarize requests = count(), by:{duration_bucket = range(duration, 100ms)}
```

**Thresholds and colors.** Re-enter New Relic thresholds (red/yellow/green), axis labels, color overrides and `nullValues` handling on each tile. Not every Dynatrace visualization has threshold settings, so check this before you settle on a visualization for a widget people read by color.

**Funnels.** The documented visualization types don't include a funnel. Count the distinct sessions that reached each stage, one value per stage, and chart the values as a categorical bar chart. A count per stage does not enforce the *order* of the stages, which NRQL `funnel()` does, so compare the numbers with the NR widget and tell the owner about the difference.

> <sub>**Sources:**</sub>
> - <sub>[Edit visualizations (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations)</sub>
> - <sub>[Bar chart (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar) — *"When you want to show the frequency of a single or a few (2-3) different categories over time."*, *"Not all visualization types have thresholds settings"*</sub>
> - <sub>[Categorical bar chart (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar-categorical), [Heatmap (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-heatmap), [Histogram (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-histogram), [Raw (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-raw)</sub>
> - <sub>[create-widgets-dashboards-api (New Relic docs)](https://docs.newrelic.com/docs/apis/nerdgraph/examples/create-widgets-dashboards-api/) for the `viz.*` widget IDs, [newrelic_one_dashboard (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/one_dashboard.html.markdown) for the NR widget types</sub>
> - <sub>**Derived:** the pairing of NR widgets with Dynatrace visualizations compares what each page says the chart is for</sub>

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

Give all documents that come from one NR dashboard the same name prefix, so they sort together in the dashboards list.

### Cross-page links

NR readers move between pages with tabs, and facet clicks can filter another dashboard. After the split, the pages are unconnected documents. Rebuild navigation by hand: put a Markdown tile at the top of each document with a link to each sibling dashboard. Copy the address from `/ui/` onwards out of the browser's address bar, and use it as the link target. Create all the documents first, because the links need their IDs.

> <sub>**Sources:** [Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new) — *"Copy everything on the browser address line starting from `/ui/`."*</sub>

<a id="variables"></a>
## 6. Variables & Dynamic Content

NR dashboards support `variables` (dropdowns, text inputs, query-driven lists). DT documents also support variables but with a different schema.

| NR Variable Type | DT Variable (UI name / JSON `type`) | What to do |
|------------------|-------------|------------|
| `enum` (static list) | List / `csv` | Enter the values as a comma-separated list |
| `nrql` (query-driven) | DQL / `query` | Rewrite the query in DQL so that it returns the list of values |
| `string` (free text) | Free Text / `text` | Direct |
| Default value | **Default value** | Set it by hand. Without one, a dropdown starts on the first available value |

**Gotchas:**

- **Variables in queries** change from `{{varName}}` (NRQL) to `$varName` (DQL). The value arrives in quotes. Use `$varName:noquote` for numbers, units and function names.
- **Multi-select variables** need `in(field, array($varName))`. A single-select variable uses `field == $varName`.
- **Cascading variables** (variable B depends on variable A) work: reference `$A` in B's query, and B is recalculated when A changes. Loops aren't allowed.
- **Variable keys** can differ from the name you type: Dynatrace replaces any character that isn't a letter or a number with `_`, so `My Total` is `$My_Total` in a query. Names can't start with `dt_`.
- **Facet filtering** (clicking a facet value to filter the page) has no setting to carry over. Readers can filter a dashboard from a chart, but *"Filters aren't saved with the dashboard."* Where a team relies on the filter, make it a variable.

> <sub>**Sources:** [Add a variable to a dashboard (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new/dashboard-component-variable) — *"Loops aren't allowed."*, *"Filters aren't saved with the dashboard."*, [newrelic_one_dashboard (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/one_dashboard.html.markdown).</sub>

<a id="layout"></a>
## 7. Layout Preservation

NR uses a **row-based** layout (12-column grid implied). DT uses a **free grid** with explicit `x, y, w, h` per tile.

**Converting positions.** A Dynatrace dashboard's grid is 24 columns wide by default (`settings.gridLayout.columnsCount` in the dashboard JSON; confirm it in one of your own dashboards with **Edit JSON**), twice NR's 12. NR rows and columns count from 1, while `x` and `y` count from 0. Doubling keeps the proportions:

| DT | From NR |
|----|---------|
| `x` | `(column − 1) × 2` |
| `y` | `(row − 1) × 2` |
| `w` | `width × 2` |
| `h` | `height × 2`, as a starting point; adjust by eye |

If you build in the app instead, skip the arithmetic and drag the tiles into the same order.

**Result:** check each dashboard visually. Plan a short layout review for every dashboard, not only the sampled ones.

> <sub>**Sources:** [newrelic_one_dashboard (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/one_dashboard.html.markdown) for the NR 12-column positions. **Derived:** the factor of 2 is 24 columns divided by 12.</sub>

<a id="validation"></a>
## 8. Validation Strategy

After migration, validate dashboards with a three-tier check:

| Tier | Method | What It Catches |
|------|--------|-----------------|
| **Tier 1: Schema** | DT API rejects malformed documents, **plus** opening each imported dashboard in the Dashboards app | Invalid JSON, missing required fields, tiles the API stored but the app cannot render |
| **Tier 2: Query validity** | Run each tile's DQL against the tenant and read the rows and the notifications | Bad DQL syntax. An unknown field is not caught: it runs and returns nothing, with no notification |
| **Tier 3: Visual diff** | Open NR dashboard side-by-side with DT document | Layout drift, missing data, color/axis mismatches |

**Tier 1 needs both checks, not just the API response.** A document the API *accepts* can still fail dashboard validation at render time — API acceptance means the document was stored, not that it draws. That matters most when you create many dashboards from one JSON template or script: a mistake in the template produces the same malformed tile in every dashboard, and if the only gate is the HTTP status code, N dashboards ship unusable with N successful `2xx` responses in the log. **Sample-open imported dashboards even when every call returned 2xx** — the failure mode is silent by construction.

This got sharper with **SaaS 1.346** (staged tenant rollout from 08/25/2026 — verify whether it has reached your tenant) ([What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346)). Before 1.346, a dashboard failing validation still loaded and showed validation warnings ([What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344)), so a defect surfaced as a warning nobody read. Once 1.346 reaches your tenant it does not load at all, and Dynatrace names dashboards created or modified *"via the API or external AI tools"* as the most affected population — which includes any dashboard you import as JSON. The tiered strategy is unchanged; what changed is that a skipped Tier 1 open now produces a dead dashboard rather than a noisy one. With **SaaS 1.353** (staged tenant rollout from 12/14/2026 — verify whether it has reached your tenant), Dynatrace *"will not open the dashboard if the visualization settings"* fail validation, and *"from Dynatrace version 1.354 these rules will even be stricter for tile"* color and threshold rules ([What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353)).

Notebooks need the open-check too. With **SaaS 1.349** (staged tenant rollout from 10/27/2026 — verify whether it has reached your tenant), *"Dynatrace now validates notebook JSON when you upload or open a notebook"*, and for *"Notebooks with invalid sections: The valid sections are displayed and the invalid ones are omitted"* ([What's new in Dynatrace SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349)). The notebook still opens, and *"The error notification lists the affected sections"* ([Notebooks (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/notebooks)). If you rebuild New Relic Data Apps as Dynatrace notebooks and upload them as JSON in the Notebooks app, the upload itself reports invalid sections: *"If the uploaded notebook JSON fails validation, a notification lists the invalid sections"* ([Notebooks (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/notebooks)). If you create them through the Document API instead, no one is in the app to see a notification at that point, so open each one and check for it.

**Recommended:** run Tier 3 on a 10–20% sample of dashboards. Full visual review is rarely cost-justified; sampling catches systemic issues (a wrong template or a wrong field mapping) without exhaustive manual work. Tier 1's open-and-check is cheaper than Tier 3's side-by-side comparison, so sample it more aggressively — or exhaustively for the first batch built from a new template.

<a id="runbook-dashboards"></a>
## 9. Runbook: Dashboard-Only Migration

Use this order when you migrate only dashboards and touch no other component.

1. **Inventory.** List the NR dashboards with their owner, page count, widget count and last use. Retire the ones nobody opens before you rebuild anything.
2. **Save the source.** Keep each NR dashboard's JSON in version control. It is the reference for thresholds, layout and variables after New Relic is gone.
3. **Check what already exists.** Look for a ready-made or existing Dynatrace dashboard that answers the same question before you rebuild one.
4. **Rebuild one dashboard per family** in the app (§3), validate it (§8), and agree the result with its owner.
5. **Repeat for the rest of the family** by the route that fits:

| Route | Use it when |
|-------|-------------|
| Duplicate and edit in the app | A handful of dashboards, or each one differs |
| Edit the JSON and upload the file | Many similar dashboards, moved once |
| Terraform `dynatrace_document` (`type = "dashboard"`) | Dashboards you want to keep in version control and review as code. NRLC-09 covers configuration as code |

6. **Validate every document** with Tier 1 and Tier 2, and a sample with Tier 3 (§8).
7. **Set sharing, then announce.** Send owners the new links.
8. **Keep the NR dashboards readable** until the owners sign off. That is your rollback: nothing in New Relic changes while you rebuild. In Dynatrace, use version history to restore an earlier version of a dashboard, or delete the document.

> <sub>**Sources:** [Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new), [dynatrace_document resource (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/document.md).</sub>

## Summary

Dashboard migration is mostly repetitive work: translate the queries, pick the visualizations, place the tiles. The parts that need judgment are:

- Splitting multi-page dashboards into multiple documents (and rebuilding navigation)
- Rebuilding funnels and custom widgets, which have no direct equivalent
- Reviewing variable cascades, multi-select filters and defaults
- Re-entering thresholds, colors and sharing settings
- Validating visual fidelity on a sample

Continue to **NRLC-04 Alert & Notification Migration** for the higher-stakes work (alerts directly affect on-call).

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
