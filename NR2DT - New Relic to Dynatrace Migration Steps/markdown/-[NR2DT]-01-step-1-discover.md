# NR2DT-01: Step 1 — Discover

> **Series:** NR2DT — New Relic to Dynatrace Migration Steps | **Notebook:** 1 of 10 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

**Goal of this step:** produce a complete inventory of the source New Relic account, a classified list of every NRQL query, and a defensible effort estimate. Nothing else moves until discovery is complete.

This is procedural. For the *why* behind each artifact and the deeper translation theory, see **NRLC-02** (NRQL→DQL Translation) and the relevant NRLC component notebook for each entity class.

### Sprint 1.337 (April 2026) Updates Affecting NR2DT

Sprint 1.337 introduces two changes worth surfacing during the discovery step, and one standing recommendation is listed with them:

1. **OneAgent primary fields/tags at source** — when designing the post-migration tag taxonomy (see NR2DT-03 Design), prefer OneAgent primary tags over OpenPipeline parsing where possible. From OneAgent 1.333, hosts set primary Grail tags with `--set-host-tag` / `oneagentctl --set-host-tag`; the key carries the `primary_tags.` prefix (`primary_tags.team`, `primary_tags.cost_center`, `primary_tags.env`).
2. **OTel `service.name` for SDv1 service names** — SaaS 1.337 lets the OTel `service.name` attribute name SDv1 services; Smartscape shows the name in the form `service.name (detected name)` (NRLC-01 § Sprint 1.337 covers the deeper detail).
3. **Settings v2 + Platform tokens** for new automation (NR2DT-05 to NR2DT-07 deployments, NR2DT-09 cutover scripts). Not a 1.337 change: the 1.337 release notes mention neither.

**Check your own scripts:** if you reuse scripts that call the Dynatrace Environment API v1, confirm that they do not read the property that API 1.337 removed from the `/entity` responses (`attributes`).

> <sub>**Sources:** [Primary Grail tags on OneAgent (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-oneagent) — *"Primary Grail field and tag enrichment requires OneAgent version 1.333+."*, [What's new in Dynatrace SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337) — *"You can now use the OTel service.name attribute to customize the name of SDv1 services."*, read 11/03/2026; [Dynatrace API 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-api/sprint-337), read 12/23/2026.</sub>

---

---

## Table of Contents

1. [What You'll Produce](#outputs)
2. [Prerequisites & Access](#access)
3. [Build the Inventory](#inventory)
4. [Classify the NRQL Surface](#translate)
5. [Write the Effort Estimate](#estimate)
6. [Step Exit Criteria](#gate)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Migration lead + assigned engineer for this step |
| **Format** | Procedural step — use as a runbook; defer to NRLC for depth |
| **NRLC deep dives** | NRLC-01 (Platform Comparison) for orientation |

<a id="outputs"></a>
## 1. What You'll Produce

By the end of this step you will have these artifacts checked into your migration repo:

| Artifact | Format | Purpose |
|----------|--------|---------|
| `inventory/` | JSON and CSV | One folder per component class: dashboards, alerts, synthetics, SLOs, workloads, notification channels, log rules |
| `nrql-inventory.csv` | CSV | Every NRQL query with its source object and a class: direct, review or redesign |
| `effort-estimate.md` | Markdown | Hours/days/weeks per component class |
| `gap-analysis.md` | Markdown | Entities flagged for manual work (APM conditions, scripted browsers) |
| `risk-register.md` | Markdown | Known risks with proposed mitigations |

These artifacts gate Step 2 (Strategize). Don't proceed without them.


![NR2DT 9-Step Framework](images/01-9-step-framework_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Output |
|------|--------|
| 1 Discover | Inventory + classified query list |
| 2 Strategize | Wave plan + gates |
| 3 Design | Buckets + IAM + OpenPipeline |
| 4 Translate | All NRQL → DQL |
| 5 Migrate Dash & Alerts | Wave 0/1/3 |
| 6 Migrate Synth/SLO | Wave 2/4 |
| 7 Migrate Logs/Tags | Wave 5 |
| 8 Validate | 3-tier validation passed |
| 9 Cutover & Decommission | NR archived |
For environments where SVG doesn't render
-->

<a id="access"></a>
## 2. Prerequisites & Access

### NR API key

A New Relic **User key** (`NRAK-…`) belonging to a user who has read access to the account's dashboards, alerts, NRQL data, synthetics, SLOs, workloads and logs. User keys carry no per-capability scopes — the key acts with its user's access: *"The user key allows you to make queries for any accounts you've been granted access to"*.

### DT platform token

Discovery itself needs only New Relic access. Request the Dynatrace Platform Token now anyway (NR2DT-00 §2.1), because Step 4 validates DQL in the tenant and Steps 5–8 deploy to it. `dt0s16` is the Platform Token prefix (*"Platform token enabling programmatic access to Dynatrace platform services"*); `dt0c01` is a classic access token.

Keep both credentials in a secret store or an untracked `.env` file, never in the migration repo.

> <sub>**Sources:** [New Relic API keys (New Relic docs)](https://docs.newrelic.com/docs/apis/intro-apis/new-relic-api-keys/), read 10/05/2026; [Tokens and authentication (DT docs)](https://docs.dynatrace.com/latest/reference/api-basics/api-authentication), read 12/23/2026.</sub>

<a id="inventory"></a>
## 3. Build the Inventory

List every object of each class in the New Relic UI, or query NerdGraph (New Relic's GraphQL API) with the User key from §2. Save the definitions, not only the names: the JSON of each dashboard, the settings of each alert condition, the script of each scripted monitor.

**What to record per class** (your numbers, for the wave plan in Step 2):

| Class | Count | Save with it |
|-------|-------|--------------|
| Dashboards | Dashboards, pages and widgets | Dashboard JSON, owner |
| Alerts | Policies, NRQL conditions, APM conditions | Query, threshold, window, linked channels |
| Synthetics | Monitors by type (Ping / Browser / API / Step) | URL, locations, frequency, script, credentials used |
| SLOs | SLOs | Indicator query, target, window |
| Workloads | Workloads | Entity rules and owning team |
| Notification channels | Channels by type | Destination, and which policies use it (not the secret) |
| Log rules | Drop rules, parsing rules, tag rules | The NRQL filter or Grok pattern |

Record a zero for a class the account does not use, so that an empty class and a forgotten one look different.

### Extract NRQL for the translation pass

Step 4 needs a flat list of NRQL queries. If you saved dashboards and alert conditions as JSON files, this `jq` command collects every `query` string at any depth, with the file it came from:

```bash
{ echo '"source","nrql"'
  jq -r '(.. | objects | .query? | strings) as $q
         | [input_filename, ($q | gsub("\\s+"; " "))] | @csv' \
    inventory/dashboards/*.json inventory/alerts/*.json | sort -u
} > nrql-inventory.csv
```

It puts each query on one line and drops duplicates within a file. Open a sample of dashboards and compare their widgets with the CSV: a query stored under another key is not collected. Add the SLO indicator queries and the drop-rule filters by hand.

Capture the query count (`tail -n +2 nrql-inventory.csv | wc -l`). That is the denominator for Step 4.

<a id="translate"></a>
## 4. Classify the NRQL Surface

Every dashboard widget, alert condition, and SLO indicator contains a NRQL query that must become DQL. Classify the queries now, before translating them, to size the effort. Add a `class` column to `nrql-inventory.csv`:

| Class | The query contains | Action in Step 4 |
|-------|--------------------|------------------|
| **direct** | Only `count`, `sum`, `average`, `min`, `max`, `percentile`, simple `WHERE` and `FACET`, on a source with a known Dynatrace equivalent | Translate; validate a sample during dual-run |
| **review** | `COMPARE WITH`, `SLIDE BY`, subqueries, `FACET CASES`, `rate()`, `percentage()`, custom event types with a known destination | Translate, then check each one |
| **redesign** | `apdex()`, `funnel()`, custom event types with no destination yet, queries nobody can explain | Reformulate, or defer with a reason |

A query that fits two rows takes the later one. Queries often share one shape and differ only in the application name, so group them by shape and classify the group once.

If the *redesign* class is a large part of the list, surface this to stakeholders early — it's the dominant cost driver.

**Deep-dive reference:** **NRLC-02** covers translating NRQL by hand and what to check for each construct.

<a id="estimate"></a>
## 5. Write the Effort Estimate

Write `effort-estimate.md` from the two artifacts you now have. It needs no Dynatrace access. Include:

- The count per component class from §3
- The number of queries in each class from §4, and the number of distinct query shapes
- The effort band per component class from the table below
- The objects that must be rebuilt rather than translated: scripted browser monitors and APM conditions
- Assumptions, and who confirmed them

Estimating heuristic per component class. Each cell is a count of objects of that class; the column heading gives the effort that count implies:

| Class | Light (hrs) | Moderate (days) | Heavy (weeks) |
|-------|-------------|-----------------|---------------|
| Dashboards | < 20 | 20–80 | 80+ |
| Alert conditions | < 50 | 50–200 | 200+ |
| Synthetics (incl. scripted) | < 10 | 10–40 | 40+ |
| SLOs | < 5 | 5–20 | 20+ |
| Notification channels (with secrets) | < 5 | 5–20 | 20+ |

<a id="gate"></a>
## 6. Step Exit Criteria

**S1 — Discovery Complete**

Pass criteria — all six must be true:

- [ ] `inventory/` holds the definitions for every component class in scope, or a recorded zero where the NR account has none of that class
- [ ] Per-component counts captured and documented
- [ ] `nrql-inventory.csv` complete; every query has a class, and the *redesign* share has been shared with stakeholders
- [ ] `effort-estimate.md` reviewed by lead
- [ ] `gap-analysis.md` reviewed; manual-work items have estimated owners
- [ ] `risk-register.md` written; each known risk has a proposed mitigation

If any check fails, do not proceed to Step 2. Fix the gap first.

**Next step:** **NR2DT-02 — Strategize** (wave planning, scope decisions, gate definitions for the rest of the migration).

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
