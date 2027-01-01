# DASH-01: Dashboard Fundamentals

> **Series:** DASH — Dashboard Design & Building | **Notebook:** 1 of 7 | **Created:** March 2026 | **Last Updated:** 01/01/2027

## Overview

Dashboards are the primary visualization layer in Dynatrace, turning raw observability data into actionable insights. This notebook covers the distinction between dashboards and notebooks, when to use each, the architecture of Dynatrace dashboards (tiles, rows — Markdown header tiles before SaaS 1.350 — and variables), and core design principles that make dashboards effective. Whether you are building your first dashboard or refining an existing library, these fundamentals provide the foundation for every notebook in this series.

### Dashboards Failing Validation Do Not Load (SaaS 1.346)

> **A dashboard that fails validation does not load (SaaS 1.346).** SaaS 1.346 has a staged tenant rollout from 08/25/2026. Confirm which version your tenant runs — enforcement arrives with the version. Before 1.346, a dashboard whose payload failed validation still loaded and surfaced validation warnings ([What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344)); from 1.346 it does not load at all until fixed.
>
> Dynatrace names dashboards **created externally via API or by AI tooling** as the most affected population. If you build dashboards only in the UI, this changes little — the UI emits shapes it can render. If you deploy dashboards as code (Documents API, Monaco, Terraform) or generate them with a script or an assistant, treat the warning state as a grace period rather than a supported state: deploy to a non-production tenant, open the dashboard in the Dashboards app, and confirm zero validation warnings before merging. **DASH-07 §5** carries the full gate, including why a `2xx` from the Documents API is not render confirmation.
>
> SaaS 1.353 (staged rollout from 12/14/2026) extends the rule to visualization settings: Dynatrace *"will not open the dashboard if the visualization settings"* fail validation, and *"from Dynatrace version 1.354 these rules will even be stricter for tile"* color and threshold rules. Verify which version your tenant runs.
>
> <sub>**Sources:** [What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346) — *"Starting with Dynatrace version 1.346, Dynatrace applies stricter validation rules to dashboards and won't display dashboards that fail validation until you fix them."*; [SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353).</sub>

### New Dashboard Building Blocks

Recent platform changes make several dashboard patterns simpler:

1. **OneAgent primary fields/tags as top-level fields** (OneAgent 1.333+, Latest Dynatrace) on metrics, spans, logs, events and entities. Filters and `by:` groupings can dispatch on `dt.security_context`, `dt.cost.costcenter`, `dt.cost.product`, and customer-defined `primary_tags.<key>` directly — no more `parse(content, ...)` in dashboard tile queries. Particularly impactful for executive dashboards (DASH-03) that need cost-by-business-unit views.
2. **Ownership by team** — split by owning team with primary Grail tags, not a node attribute. There is no `ownership.*` field on Smartscape nodes: on a validation tenant (09/24/2026) `getNodeField(id, "ownership.team")` returned null for 35 of 35 services while `getNodeField(id, "name")` resolved all 35, and `dt.semantic_dictionary.fields` has no field containing `ownership`. Primary tags do reach metrics: *"Dynatrace enriches all derived signals (service metrics, Davis events, and problems) with the same tags"* ([Primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/primary-tags)). So a tile can split by `primary_tags.team` directly:

   ```dql
   timeseries requests = sum(dt.service.request.count), by:{primary_tags.team}, from:-2h
   ```

   The split is only as good as the tag — where no `team` primary tag is set, every series lands in one null group. For notifying the owning team from a workflow, the Ownership app's *Get owners* action *"Retrieves owners from entities and team identifiers"* ([Actions for Ownership (DT docs)](https://docs.dynatrace.com/latest/operate/ownership-app/ownership-actions)).

3. **`dt.service.name`** (semantic dictionary: `stable`, *"equal to the Smartscape service node name"*) sits beside the OTel `service.name` — split service-level tiles by name without joining through entity enrichment.

---

---

## Table of Contents

1. [Dashboards vs Notebooks](#dashboards-vs-notebooks)
2. [Dashboard Architecture](#dashboard-architecture)
3. [Design Principles](#design-principles)
4. [Dashboard Creation Workflow](#dashboard-creation-workflow)
5. [Your First Dashboard Query](#your-first-dashboard-query)
6. [Summary and Next Steps](#summary-and-next-steps)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail — the Dashboards app and DQL are not available on Dynatrace Managed, which keeps classic dashboards |
| **Permissions** | `storage:logs:read`, `storage:metrics:read`, `storage:events:read`, `storage:buckets:read` |
| **Access** | Dashboard creation privileges (`document:documents:write`) |
| **Data** | At least 1 hour of ingested logs and metrics |

<a id="dashboards-vs-notebooks"></a>

## 1. Dashboards vs Notebooks

Dynatrace provides two primary visualization tools, each designed for different use cases.

| Feature | Dashboard | Notebook |
|---------|-----------|----------|
| **Purpose** | Ongoing monitoring and reporting | Ad-hoc exploration and analysis |
| **Layout** | Grid-based tile arrangement | Sequential, document-style cells |
| **Audience** | Teams, stakeholders, wall screens | Individual analysts and engineers |
| **Interactivity** | Variables, filters, drill-down links | Inline DQL editing, iterative queries |
| **Refresh** | Auto-refresh (configurable interval) | Manual execution per cell |
| **Sharing** | Access for all, user/group shares, share links; scheduled delivery via Workflows (DASH-07 §3) | Share as document or export |
| **Persistence** | Saved as Dynatrace documents | Saved as Dynatrace documents |

### When to Use a Dashboard

- **Continuous monitoring** — service health, SLA tracking, infrastructure overview
- **Team visibility** — wall screens, shared views across roles
- **Stakeholder reporting** — executive summaries, weekly status
- **Alerting context** — a landing page linked from alert notifications

### When to Use a Notebook

- **Incident investigation** — iterating on queries to find root cause
- **Data exploration** — discovering patterns in new data sources
- **Knowledge sharing** — documented analysis with explanatory text
- **Training** — step-by-step DQL tutorials (like this series)

<a id="dashboard-architecture"></a>

## 2. Dashboard Architecture

![Tile Type Decision Guide](images/01-tile-type-decision.png)
<!-- MARKDOWN_TABLE_ALTERNATIVE
| Question | Tile Type |
|----------|-----------|
| What's the current value? | Single Value |
| How is it trending? | Line Chart |
| How do categories compare? | Categorical Chart |
| Show me detailed rows | Table |
| What share of the total? | Pie / Donut |
| Health of many entities? | Honeycomb |
| Static context / divider? | Markdown |
| Anything else | DQL / Custom Tile |
For environments where SVG doesn't render
-->

A Dynatrace dashboard is built from three things: tiles, the way you group them, and variables.

### Tiles

Tiles are the individual visualization units. Each data tile runs a DQL query and renders as a specific chart type; a code tile runs custom JavaScript instead, and a Markdown tile holds text. From SaaS 1.350, several tiles can start from one shared base query (staged tenant rollout; verify it has reached your tenant).

| Tile Type | Best For | Example |
|-----------|----------|----------|
| **Single value** | KPIs, counters, health scores | Error count, availability % |
| **Line chart** | Trends over time | CPU usage, request rate |
| **Categorical chart** | Comparing aggregated values across categories (a Bar chart shows categories over time) | Errors by service, logs by level |
| **Table** | Detailed data, top-N lists | Top 10 slowest endpoints |
| **Top list** (SaaS 1.349+) | Ranking entities by a metric | Top 10 hosts by CPU usage |
| **Pie / Donut** | Proportional breakdowns | Traffic by region |
| **Honeycomb** | Entity health at a glance | Host health grid |
| **Node graph** (SaaS 1.353+) | Relationships between entities | Which services throw which exceptions |
| **Markdown** | Static text, instructions | Section headers, links |

> <sub>**Sources:** [Top list visualization (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-top-list) — *"Rank entities by a metric. For example, to identify the top 10 hosts by CPU usage"*; [What's new in Dynatrace SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349) — *"Top list visualizations are now integrated into Dashboards and Notebooks"* (rollout start 10/27/2026, staged tenant rollout; verify it has reached your tenant, and until then use a Table); [Categorical chart (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar-categorical) — *"compare their aggregated values rather than see them over time"*; [Bar chart (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar) — *"When you want to show the frequency of a single or a few (2-3) different categories over time."*; [Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new) — *"In the numbered Code box, enter custom JavaScript to fetch external data from any available API."*; [Base query (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new/dashboard-component-base-query) — *"A base query is a DQL query that you define once on a dashboard and reuse as the first part of the query in several tiles."*; [What's new in Dynatrace SaaS 1.350 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-350) — *"Dashboards now let you define base queries centrally and reference them across multiple tiles"*; [Node graph visualization (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/edit-visualizations/visualization-node-graph) — *"Use a node graph to visualize relationships between entities. Examples include which services throw which exceptions"*; [What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"The new Node graph visualization is now available in Notebooks and Dashboards."* (rollout start 12/14/2026, staged tenant rollout; verify it has reached your tenant).</sub>

### Grouping Tiles

Group related tiles with a **row** — for example, a "Service Health" row for the service tiles and an "Infrastructure" row for the host tiles. Rows arrived with SaaS 1.350 (staged tenant rollout from 11/04/2026): *"A row is a full-width container for a group of tiles. You can give it a title and a color, and collapse it when you don't need those tiles."* and *"You no longer need a Markdown tile as a section heading."* Until 1.350 reaches your tenant, a dashboard has no collapsible container, so place related tiles together under a **Markdown tile** used as a header.

> <sub>**Sources:** [Group dashboard tiles into rows (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new/dashboard-component-row); [What's new in Dynatrace SaaS 1.350 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-350) — *"Bring structure to dashboards with collapsible rows"*.</sub>

### Variables

Variables make dashboards dynamic. A single dashboard template can serve multiple teams by letting users pick values — a service, an environment, a namespace — from variables populated by a DQL query, a list, code or free text. The timeframe comes from the dashboard's own timeframe selector, not a variable. Variables are covered in depth in **DASH-06**.

### Release Radar (April 2026): New Tile Types and Authoring Controls

Recent additions to the dashboard authoring surface:

| Addition | What it does | Where it helps |
|---|---|---|
| **Treemap visualization** | New tile type for hierarchical data — area encodes magnitude so dominant categories pop out (e.g. requests per service, grouped by Kubernetes namespace) ([SaaS 1.336 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-336)) | Spotting the big contributors in nested categories where a bar chart would need many rows |
| **Row marker coloring (tables)** | Color-coded row markers visually group related rows while keeping the table readable ([SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337)) | Operations tables (DASH-04) where rows belong to tiers, teams, or severities |
| **Centralized tile indicator controls** | Show/hide warnings, descriptions, and custom timeframes across *all* tiles from one dashboard-level control ([SaaS 1.336 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-336)) | Cleaning up a dense dashboard for a wall screen vs. an editing session |
| **Dashboard variables for dynamic coloring** | Variables can drive coloring and threshold conditions, so visual rules stay in sync with the selected environment/team ([SaaS 1.336 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-336)) | Reusable templates — see **DASH-06** |
| **Direct image upload in Markdown** | Built-in image library: upload images directly inside Markdown tiles across Dashboards, Notebooks, and Launcher ([SaaS 1.336 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-336)) | Embedding logos, legends, or architecture snippets without an external host |

Add **Treemap** to the tile-type vocabulary alongside the chart types in the table above. It is the right choice when you want *share-of-total within a hierarchy* at a glance, rather than precise per-category values.

<a id="design-principles"></a>

## 3. Design Principles

Effective dashboards follow consistent design principles regardless of the audience.

### Clarity

- **One purpose per dashboard** — avoid "everything" dashboards that try to serve every audience
- **Descriptive tile titles** — a tile titled "Error Rate (%) — Checkout Service" is immediately understandable; "Query 1" is not
- **Consistent time ranges** — all tiles should use the dashboard time selector unless there is a specific reason for a fixed range

### Audience Awareness

- **Executives** need 4-5 high-level KPIs, not 30 detailed charts
- **Operations** teams need real-time status and alert context
- **Engineers** need drill-down capability and raw data access

Design for your audience first, then consider the data.

### Actionability

Every tile should answer a question or trigger an action:

| Tile Shows | Action |
|------------|--------|
| Error rate above threshold | Investigate in notebook or traces |
| SLA breach trending | Escalate to engineering |
| Deployment marker + latency spike | Correlate with release |
| Host CPU saturated | Scale or investigate process |

If a tile does not lead to a decision, consider removing it.

### Layout Best Practices

- **Top-left anchor** — place the most critical KPI in the top-left (first thing the eye hits)
- **Z-pattern reading** — arrange tiles so the dashboard reads left-to-right, top-to-bottom
- **Group related tiles** — put them in a row (SaaS 1.350+); until rows reach your tenant, place them together under a Markdown header tile
- **Limit tile count** — aim for 8-12 tiles per dashboard; more than 15 creates cognitive overload
- **Keep headline KPIs out of rows (SaaS 1.350+)** — *"Rows are collapsed by default when someone opens the dashboard"*, while *"Tiles that aren't in a row sit at the top of the dashboard, above the first row"*. Put the top-left KPIs above the first row, or change that row's **Default state** setting.

> <sub>**Sources:** [Group dashboard tiles into rows (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new/dashboard-component-row) — *"Rows are collapsed by default when someone opens the dashboard. To change this for a row, use its Default state setting."*</sub>

<a id="dashboard-creation-workflow"></a>

## 4. Dashboard Creation Workflow

Follow this structured approach when building a new dashboard:

### Step 1: Define the Audience and Purpose

Answer these questions before opening the dashboard editor:

- **Who** will view this dashboard? (role, technical level)
- **What** decisions will it support?
- **When** will it be viewed? (real-time wall screen, weekly review, incident response)
- **How often** should data refresh?

### Step 2: Identify Key Metrics

Select 5-10 metrics that directly answer the audience's questions. Validate each query in a notebook first.

### Step 3: Prototype in a Notebook

Write and validate all DQL queries in a notebook before building the dashboard. This lets you iterate quickly without fighting the tile editor.

### Step 4: Build the Dashboard

Transfer validated queries to dashboard tiles. Group related tiles into rows (or under Markdown header tiles before SaaS 1.350), following the layout principles above.

### Step 5: Add Variables and Filters

Make the dashboard reusable by adding variables (DQL, List, Code or Free text — DASH-06) for the dimensions viewers filter on; leave time to the dashboard timeframe selector.

### Step 6: Share and Iterate

Share with the target audience, collect feedback, and refine. A dashboard is never "done" — it evolves with the team's needs.

<a id="your-first-dashboard-query"></a>

## 5. Your First Dashboard Query

Before building a dashboard, you need validated DQL queries. Let's start with a few foundational queries that appear on almost every dashboard.

### Total Log Volume by Level

This query provides a quick overview of log health — useful as a categorical chart tile.

```dql
// Log volume breakdown by severity level
fetch logs, from:-1h
| summarize log_count = count(), by:{loglevel}
| sort log_count desc
```

### Active Problem Count

A single-value tile showing how many detected problems are currently active — the most common executive KPI.

```dql
// Count of currently active detected problems
fetch dt.davis.problems, from:-24h
| filter dt.davis.is_duplicate == false
| filter event.status == "ACTIVE"
| summarize active_problems = countDistinctExact(event.id)
```

### Error Log Trend Over Time

A line chart showing error frequency — ideal for spotting spikes and correlating with deployments.

```dql
// Error log trend over the last 6 hours
fetch logs, from:-6h
// status == "ERROR" also counts SEVERE, CRITICAL and FATAL logs; loglevel == "ERROR" misses them
| filter status == "ERROR"
| makeTimeseries error_count = count(default: 0), interval:10m
```

### Host CPU Overview

A timeseries query for a line chart showing CPU usage across hosts.

```dql
// Average CPU usage by host over the last hour
timeseries avg_cpu = avg(dt.host.cpu.usage), from:-1h, by:{dt.entity.host}
```

<a id="summary-and-next-steps"></a>

## 6. Summary and Next Steps

In this notebook you learned:

- The difference between dashboards and notebooks, and when to use each
- Dashboard architecture: tiles, grouping into rows (Markdown header tiles before SaaS 1.350), and variables
- Core design principles: clarity, audience awareness, actionability
- A structured workflow for creating dashboards
- Foundational DQL queries that appear on most dashboards

**Next:** In **DASH-02: Dashboard Hierarchy**, we explore the three-tier model — Executive, Operations, and Engineering dashboards — and how to design information density for each audience.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
