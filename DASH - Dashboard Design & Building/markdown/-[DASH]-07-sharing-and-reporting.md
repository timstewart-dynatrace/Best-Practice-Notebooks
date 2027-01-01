# DASH-07: Sharing and Reporting

> **Series:** DASH — Dashboard Design & Building | **Notebook:** 7 of 7 | **Created:** March 2026 | **Last Updated:** 01/01/2027

## Overview

A dashboard only delivers value when the right people can access it. This final notebook in the DASH series covers the full lifecycle of dashboard distribution — permission models, sharing with teams and stakeholders, scheduled reports via Dynatrace Workflows, exporting dashboard snapshots, managing dashboards as code through the Documents API, and version control patterns that keep your dashboard library maintainable.

---

## Table of Contents

1. [Permission Models](#permission-models)
2. [Sharing with Teams](#sharing-with-teams)
3. [Scheduled Reports via Workflows](#scheduled-reports)
4. [Exporting Dashboard Snapshots](#exporting-snapshots)
5. [Dashboard as Code](#dashboard-as-code)
6. [Version Control Patterns](#version-control)
7. [Summary and Series Wrap-Up](#summary-and-wrap-up)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | Dynatrace SaaS with Grail — the Dashboards app and DQL are not available on Dynatrace Managed, which keeps classic dashboards |
| **Permissions** | `document:documents:write`, `document:direct-shares:write`, `automation:workflows:write`; to run the DQL cells, `storage:system:read`, `storage:events:read`, `storage:spans:read`, `storage:logs:read`, `storage:entities:read` and `storage:buckets:read` |
| **API Access** | For dashboard-as-code: a platform token or OAuth client with `document:documents:read` and `document:documents:write` (Monaco CLI 2.24.0+ accepts a platform token or an OAuth client for documents — see §5). Dashboards are documents, not Settings objects |
| **Prior Reading** | DASH-01 through DASH-06 |

<a id="permission-models"></a>

## 1. Permission Models

Dynatrace provides granular control over who can view, edit, and manage dashboards.

### Dashboard Permission Levels

| Level | Can View | Can Edit | Can Share | Can Delete |
|-------|----------|----------|-----------|------------|
| **Can view** | Yes | No | No | No |
| **Can edit** | Yes | Yes | Only if the owner allows editors to share | No |
| **Owner** | Yes | Yes | Yes | Yes |

### Permission Assignment Strategies

| Strategy | Description | Best For |
|----------|-------------|----------|
| **Individual** | Share directly with specific users | Small teams, sensitive dashboards |
| **Group-based** | Share with IAM groups | Department-wide dashboards |
| **Environment-wide** | Share with all environment users | Public status dashboards |

### Recommended Permission Model by Dashboard Tier

| Tier | Owner | Editors | Viewers |
|------|-------|---------|----------|
| **Executive** | Platform team lead | Platform team | All managers + leadership |
| **Operations** | SRE team | SRE + on-call engineers | Operations group |
| **Engineering** | Service team lead | Service team members | Engineering org |

> **Tip:** Limit editor access to prevent well-intentioned modifications from breaking dashboards. Encourage teams to clone and customize rather than editing shared originals.

> **Is editor sharing on by default? Two Dynatrace pages disagree.** The *Share documents* page (updated 08/12/2026) says *"By default, only the document owner can share a document."* The Document Service API reference (published 10/13/2026) says *"By default, every user with write-access to a document is allowed to re-share it via direct-shares and environment-shares."* The API page is newer and names the property, so take it as the answer: an editor may be able to re-share a dashboard unless the owner has turned that off. For a dashboard that must not travel further, have the owner switch off **Allow editors to share**, or set `isReshareable` to `false` through the API, rather than relying on the default. Only the owner can change it.

> <sub>**Sources:** [Share Dynatrace documents (DT docs)](https://docs.dynatrace.com/latest/adopt/dynatrace-ui/share) — *"By default, only the document owner can share a document."* and turning on editor sharing *"allows anyone with Can edit permission to share your document with others."*; [Document Service API (DT docs)](https://docs.dynatrace.com/latest/reference/platform-document-v1) — *"The owner can disable this by setting the isReshareable property to false (via the updateDocument operation)."*; [Document SDK (Dynatrace Developer)](https://developer.dynatrace.com/develop/sdks/client-document/) — *"This can only be changed by the document owner."*</sub>

<a id="sharing-with-teams"></a>

## 2. Sharing with Teams

### Sharing Methods

The Dashboards app shares a dashboard three ways with Dynatrace users in your environment:

| Method | How | Audience |
|--------|-----|----------|
| **Access for all** | Share → *Visible to anyone in your environment (Read only)* | Every user in the environment, view only |
| **Share access** | Share → add users and user groups | Named users or groups, view or edit |
| **Share link** | Share → create a link for viewing or for editing | Anyone in the environment who has the link, at the level the link grants |
| **Default for a team** | There is no preset setting in the new Dashboards app — use *Access for all*, or a Launchpad as the team's landing page (FAQ-07) | New team members |

The upgrade carries over neither of two classic-dashboard distribution features. *"The upgrade doesn't carry over anonymous links from Dashboards Classic"*; instead, *"New Dashboards supports external links, so create a new external link for the upgraded dashboard"* (below). *"Report subscriptions need to be recreated."* In Workflows, *"create a workflow that runs on a schedule and sends a link to the dashboard"* (§3). From **SaaS 1.348** (rollout start 10/12/2026, staged tenant rollout) a dashboard owner can also create an **external link**: *"External links let you share a dashboard with people who don't have a Dynatrace account."* Embedding is optional per link: *"Enable Embedding to allow the dashboard to be embedded in an external page or tool such as Backstage or an internal portal."* Creating one needs *"the public-access:shares:read and public-access:shares:write permissions"*. Verify it has reached your tenant; until then, the three options above remain the working path.

Before creating an external link, note what it does that an internal share does not:

- **It runs as its creator.** *"Query and code tiles run under the identity of the user who created the link, regardless of who views it."* *"If the creator's account is removed or their data access permissions change, the link may stop returning data correctly."* Only *"the owner and creator of the dashboard"* can create one.
- **Viewers cost money.** *"Sharing a dashboard externally may increase data usage and costs, since viewer requests are billed like any other access to the dashboard."*
- **Removing the permission does not revoke links.** *"Removing permissions doesn't automatically delete existing links."* Existing links stay reachable until they are deleted or deactivated through the Public Access Admin API.
- **Some tiles do not display.** *"Tiles with a Davis analyzer enabled"*, SLO tiles and image tiles show *"Tile not supported"* on a shared dashboard.
- **Turning off the IP allowlist on a link needs a third permission:** *"the public-access:shares.ip-allowlist:write permission"*.
- **It is a snapshot.** *"Editing the dashboard doesn't automatically update existing links"*; *"affected link cards show a Publish changes link in the Share externally panel"*. *"Viewers always see the dashboard with those variable values. Variables aren't interactive."* A shared link's data *"can be up to a minute behind the same dashboard viewed while logged in."*

> <sub>**Sources:**</sub>
> - <sub>[Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new) — *"Share links: Create links (URLs) pointing to your document and distribute the links through the channels of your choice (email, for example)."*</sub>
> - <sub>[Share Dynatrace documents (DT docs)](https://docs.dynatrace.com/latest/adopt/dynatrace-ui/share) — *"No one outside your Dynatrace environment could use the link to access your document, of course, but anyone in your Dynatrace environment could use it."*</sub>
> - <sub>[Upgrade from Dashboards Classic to Dashboards (DT docs)](https://docs.dynatrace.com/latest/best-practices/get-apps-and-surfaces-working/upgrade-guide-dashboards) — *"The upgrade doesn't carry over anonymous links from Dashboards Classic."*</sub>
> - <sub>[Share a dashboard externally (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/share-dashboard-externally) — the external-link, embedding, permission, identity, cost and revocation quotes above</sub>
> - <sub>[What's new in Dynatrace SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"Each link supports a passcode, expiration date, IP allowlist enforcement, and optional iframe embedding"*</sub>

### Dashboard Organization

As your dashboard library grows, organization becomes critical.

| Practice | Description |
|----------|-------------|
| **Naming convention** | `[Tier] - [Team/Service] - [Purpose]` e.g., "Ops - Checkout - Service Health" |
| **Labels** | Label dashboards with tier, team, and service for easy filtering |
| **Ownership registry** | Maintain a list of dashboard owners for accountability |
| **Regular cleanup** | Archive dashboards nobody opened and that ran no tile queries in 90 days (queries below) |

### Querying Dashboard Usage

Two kinds of record in `dt.system.events` show which dashboards people use. Neither is a view count.

**Dashboard opens by user: API gateway audit events.** Grail audit events *"cover changes to the settings of your environment and requests that reach the Dynatrace API gateway"*, and the docs filter those requests with `event.provider == "API_GATEWAY"`. On a validation tenant (12/21/2026, 90 days), opening a dashboard in the Dashboards app left `GET` requests on `/platform/document/v1/documents/<id>` from the browser, with the user in `user.id`. The first query below keeps the request for the document itself (no `/metadata`, `/content` or `/snapshots` suffix) and counts it per dashboard, with the number of distinct users who opened it. These are **gateway requests, not views**: one open can issue more than one request, so compare dashboards with each other rather than reading `opens` as an exact number. A dashboard that never appears was not opened in the Dashboards app in the window.

> **Filter on `dt.app.id`, not `app.id`.** The docs' Notebooks example filters `app.id == "dynatrace.notebooks"`. In the semantic dictionary the `audit_event` model has `dt.app.id` (*"The unique ID of the Dynatrace application associated with the audit event"*) and no `app.id`. On the validation tenant `app.id` was empty on every API gateway audit event in 90 days, and `dt.app.id` carried the app ID, so the queries below use `dt.app.id`. Check which field your tenant fills before relying on either.

**Tile queries by dashboard: query execution events.** Every query Dynatrace executes is stored as a `QUERY_EXECUTION_EVENT` in `dt.system.events`; for tile queries run by the Dashboards app, `client.application_context` is `dynatrace.dashboards` and `client.source` carries the dashboard URL. The second query below counts those per dashboard. A count is queries, not views: a dashboard with many tiles produces many records per opening. Dashboards with the oldest `last_opened` and `last_used`, or that appear in neither result, are the cleanup candidates.

**Not the `DOCUMENTS` provider.** The document audit trail — `event.kind == "AUDIT_EVENT"` with `event.provider == "DOCUMENTS"` — is described in the docs as covering *"administrator actions made in the Document Management settings widget"*. On a validation tenant (12/18/2026, 90 days) it held 17 event types. Its reads (`DOCUMENT_CONTENT_READ`, `DOCUMENT_METADATA_READ`) all carried the ADMIN role. It also held sharing changes made by document owners, deletes and owner transfers. It held no read by an ordinary user, although the Dashboards app ran tile queries for 20 users after the first audited read (10/26/2026). Use it to answer *who changed sharing* or *who read a document as an administrator*; use the API gateway events for *who opened a dashboard*.

> **Corrected 09/28/2026.** An earlier version of the tile-query cell filtered `fetch events` on `event.kind == "AUDIT_LOG"`. No such kind exists, so it returned zero rows on every tenant — which the cleanup advice above would read as "no dashboard has been viewed".

> <sub>**Sources:**</sub>
> - <sub>[Audit logs in Grail (DT docs)](https://docs.dynatrace.com/latest/administer/data-security/audit-logs-grail) — *"Audit events cover changes to the settings of your environment and requests that reach the Dynatrace API gateway, including logins and logouts."*; *"To filter for requests that reached the Dynatrace API gateway, use the following query"*; *"administrator actions made in the Document Management settings widget"*</sub>
> - <sub>[Dashboards (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new) — labels: *"Labels let you organize and filter your dashboards."*</sub>
> - <sub>**Dictionary:** model `audit_event` (`dt.system.events`): fields `dt.app.id` (`stable`), `resource` (`stable`), `user.id` (`stable`); `app.id` is not in its field list (`fetch dt.semantic_dictionary.models | filter name == "audit_event"`), read 12/21/2026. Model `query_execution_event` (`dt.system.events`): fields `client.application_context` and `client.source`, read 09/28/2026.</sub>
> - <sub>**Derived:** the per-dashboard opens query combines the API gateway filter with the Document API's `/documents/<id>` path, checked on a validation tenant 12/21/2026.</sub>

```dql
// Dashboard opens per dashboard, last 90 days: API gateway audit events from the Dashboards app.
// GET .../documents/<id> with no suffix is the document itself. These are gateway requests,
// not views: one open can issue more than one, so compare dashboards rather than read exact counts.
// The docs' example filters app.id; dt.app.id is the field the audit_event model defines.
fetch dt.system.events, from:-90d
| filter event.kind == "AUDIT_EVENT" and event.provider == "API_GATEWAY"
| filter event.type == "GET" and event.outcome == "200" and dt.app.id == "dynatrace.dashboards"
| parse resource, "'/platform/document/v1/documents/' LD:dashboard_id EOS"
| filter isNotNull(dashboard_id) and not(contains(dashboard_id, "/"))
| summarize {opens = count(), users = countDistinct(user.id), last_opened = max(timestamp)}, by:{dashboard_id}
| sort last_opened asc
```

```dql
// Dashboard usage proxy: tile queries run by the Dashboards app, per dashboard, last 90 days.
// Complements the opens query above: this counts query executions, not views or opens.
// Dashboards with the oldest last_used — or that never appear — are cleanup candidates.
fetch dt.system.events, from:-90d
| filter event.kind == "QUERY_EXECUTION_EVENT"
| filter client.application_context == "dynatrace.dashboards"
| parse client.source, "LD '/ui/dashboard/' LD:dashboard_id EOS"
| filter isNotNull(dashboard_id)
| summarize {queries = count(), viewers = countDistinct(user.id), last_used = max(timestamp)}, by:{dashboard_id}
| sort last_used asc
```

<a id="scheduled-reports"></a>

## 3. Scheduled Reports via Workflows

Dynatrace Workflows can automate dashboard reporting — running DQL queries on a schedule and sending results via email, Slack, or other channels.

### Workflow-Based Reporting Architecture

| Component | Purpose |
|-----------|----------|
| **Trigger** | Schedule (daily, weekly) or event-based |
| **DQL Action** | Run the same queries used in dashboard tiles |
| **Format Action** | Transform results into human-readable format |
| **Notify Action** | Send via email, Slack, Teams, PagerDuty |

### Example: Weekly Problem Summary Query

This query would be used in a Workflow DQL action for a weekly executive report.

```dql
// Weekly problem summary — suitable for automated report
fetch dt.davis.problems, from:-7d
| filter dt.davis.is_duplicate == false
// MTTR averages CLOSED problems only — avg() ignores the nulls the if() returns for active ones
| summarize {total = count(), active = countIf(event.status == "ACTIVE"), closed = countIf(event.status == "CLOSED"), avg_mttr_hours = avg(if(event.status == "CLOSED", then: resolved_problem_duration / 1h))}
| fieldsAdd report_period = "Last 7 days"
```

### Example: Daily Error Rate Summary

```dql
// Daily error rate by service — automated operations report
fetch spans, from:-24h
| filter span.kind == "server"
| summarize {total = count(), errors = countIf(span.status_code == "error" or http.response.status_code >= 500)}, by:{dt.entity.service}
| fieldsAdd error_rate_pct = round(100.0 * errors / total, decimals: 2)
| filter error_rate_pct > 1.0
| sort error_rate_pct desc
| limit 10
```

### Example: Daily Log Volume Report

```dql
// Daily log volume by level — automated capacity report
fetch logs, from:-24h
| summarize log_count = count(), by:{loglevel}
| sort log_count desc
```

### Workflow Scheduling Recommendations

| Report Type | Schedule | Recipients |
|------------|----------|------------|
| Executive summary | Weekly (Monday 8 AM) | Leadership, management |
| Operations daily | Daily (7 AM) | SRE team, on-call |
| SLA compliance | Monthly (1st of month) | Account management, leadership |
| Cost/volume tracking | Weekly | Platform team, finance |

<a id="exporting-snapshots"></a>

## 4. Exporting Dashboard Snapshots

Sometimes stakeholders need a static copy of a dashboard — for compliance, auditing, or offline review.

### Export Options

| Method | Format | Use Case |
|--------|--------|----------|
| **Print view** (SaaS 1.350+, Chrome and Edge only) | PDF | Whole-dashboard PDF report for email or audit |
| **Screenshot** | PNG/PDF | Quick sharing, email attachments |
| **Dashboard JSON export** (dashboard menu → *Download*, or the Documents API below) | JSON | Backup, migration between environments |
| **DQL results export** | CSV | Data analysis in external tools |
| **Workflow-generated report** | Email/Slack message | Automated periodic snapshots |

> **Print view — SaaS 1.350 (staged tenant rollout from 11/04/2026).** *"You can export an entire dashboard as a PDF."* *"Print view displays a dashboard in a dedicated print layout. From there, you can print the dashboard or save it as a PDF file."* Verify it has reached your tenant; until then, a screenshot remains the working path.
>
> <sub>**Sources:** [sprint-350 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-350), [dashboards-new (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/dashboards-new) — *"Print view is available only in the Chrome and Edge browsers."*; *"Download writes the dashboard to a JSON file that you can import."*</sub>

### Dashboard JSON for Backup

Export the dashboard definition as JSON for version control or migration.

```bash
# Fetch a dashboard via the Documents API (platform token or OAuth client with document:documents:read)
curl -X GET "https://<environment>.apps.dynatrace.com/platform/document/v1/documents/<dashboard-id>" \
  -H "Authorization: Bearer <platform-token>" > dashboard-backup.multipart
```

This endpoint returns **metadata and content together as a `multipart/form-data` response** — not a bare dashboard JSON file. The dashboard definition is the content part; the other part is the document's metadata. A Monaco `template:` or a restore needs the content part only. The Document service's content-only operation is `downloadDocumentContent` (*"Download latest document content."*); use it through the Document SDK or call `GET /platform/document/v1/documents/<id>/content` (scope `document:documents:read`): *"The response returns the document content, and the Content-Type header matches the value used during upload"*.

> <sub>**Sources:** [Document SDK (Dynatrace Developer)](https://developer.dynatrace.com/develop/sdks/client-document/) — `getDocument`: *"Return metadata and content in one multipart response."* The multipart response was observed on a validation tenant, 09/28/2026. [document-id-content-get (DT docs)](https://docs.dynatrace.com/latest/reference/platform-document-v1/document-id-content-get) — the `/content` path and scope.</sub>

> **Note:** Dashboard export captures the definition (tiles, queries, variables) but not the current data. Re-importing will re-execute queries against the live environment.

<a id="dashboard-as-code"></a>

## 5. Dashboard as Code

Managing dashboards as code enables version control, peer review, and automated deployment across environments.

### Approaches

| Approach | Tool | Best For |
|----------|------|----------|
| **Documents API** | REST API, curl, scripts | Simple backup and restore |
| **Dynatrace Configuration as Code** | Monaco CLI | Multi-environment deployment |
| **Terraform Provider** | Terraform | Infrastructure-as-code workflows |

### Validate the Payload Before You Merge It

> **A dashboard that fails validation does not load (SaaS 1.346).** SaaS 1.346 (rollout from 08/25/2026) states the rule: *"Starting with Dynatrace version 1.346, Dynatrace applies stricter validation rules to dashboards and won't display dashboards that fail validation until you fix them."* Treat it as **current behavior** rather than something to wait for — while still confirming which version your tenant runs, because the enforcement arrives with the version. Before 1.346, a dashboard whose payload failed validation still loaded and surfaced validation warnings ([What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344)); now it does not load at all until fixed. Dynatrace names dashboards **created externally via API or by AI tooling** as the most affected population — which is precisely what every approach in the table above produces. Treat the warning state as a grace period, not a supported state — and note that 1.346 describes the rules as *stricter*, so a payload that used to load with warnings is not guaranteed to pass.
>
> **Gate every payload before you merge it:**
>
> 1. Deploy it to a **non-production tenant** and open the dashboard in the Dashboards app.
> 2. Confirm **zero validation warnings** — not "warnings we have decided to live with."
> 3. Prefer **exporting a working UI-authored dashboard** as your template over hand-writing the `tiles` / `layouts` map. The UI only emits shapes it can render.
>
> Note what this gate is *not*. `terraform plan`, a JSON linter, and Monaco's own config validation all check the surrounding configuration, not the dashboard document itself — to those tools the payload is an opaque blob. A `2xx` from the Documents API means the document was accepted for storage, not that it renders. The only check that answers the question is opening the dashboard.

> **Invalid query limits and Davis settings are removed — SaaS 1.350 (staged tenant rollout from 11/04/2026).** *"Dynatrace applies stricter rules to dashboards and will remove these options if they don't pass validation"*: query limits (`tiles.*.querySettings`) and analyze-and-alert options (`tiles.*.davis`). *"Dashboard tiles that contain invalid data in the querySettings or davis configuration in their JSON will see those settings removed."* This *"will mainly affect dashboards created or modified via the API or external AI tools."* *"The old configuration can be recovered from the version history and re-applied"*: select *Version history* from the dashboard menu, download a version from before the change, then paste its contents in *Edit JSON* — *"Errors in querySettings and davis will be shown, and you will need to resolve them to continue."* Verify the release has reached your tenant.

> **Invalid visualization settings stop a dashboard from opening — SaaS 1.353 (staged tenant rollout from 12/14/2026).** *"Starting with Dynatrace version 1.353, Dynatrace applies stricter rules to dashboards and notebooks and will not open the dashboard if the visualization settings"* (`tiles.*.visualizationSettings` or `sections.*.visualizationSettings`) fail validation. *"And from Dynatrace version 1.354 these rules will even be stricter for tile"* color and threshold rules (`visualizationSetting.coloring`). *"This will mainly affect documents created or modified via the API or external AI tools."* Verify which version your tenant runs.

The export → modify → review → deploy workflow described in §6 remains the working path. 1.346 raises the cost of skipping its validation step; it does not replace the workflow.

### Monaco Configuration Example

```yaml
# monaco/dashboards/config.yaml
configs:
  - id: ops-service-health
    type:
      document:
        kind: dashboard   # or "notebook" / "launchpad"
        private: false
    config:
      name: "Ops - Service Health"
      template: ops-service-health.json
      parameters:
        environment:
          type: environment
          name: DT_ENVIRONMENT
```

New dashboards are the Monaco **`document`** type (Monaco CLI 2.15.0+), not an `api:` type — `api:` selects classic configuration APIs. Parameters read environment variables with `type: environment` — a `{{ .Env.… }}` template string is not a documented Monaco 2 parameter form. Monaco authenticates to the Documents API with a **platform token** (Monaco CLI 2.24.0+) or an **OAuth client**, not a classic API token.

### Benefits of Dashboard as Code

| Benefit | Description |
|---------|-------------|
| **Version control** | Track changes, revert to previous versions |
| **Peer review** | Dashboard changes go through PR review |
| **Multi-environment** | Deploy same dashboard to dev, staging, prod |
| **Disaster recovery** | Rebuild entire dashboard library from code |
| **Standardization** | Enforce naming, layout, and variable conventions |

> <sub>**Sources:**</sub>
> - <sub>[What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346) — the stricter dashboard-validation rule quoted above</sub>
> - <sub>[What's new in Dynatrace SaaS 1.350 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-350) — the `querySettings` / `davis` removal and version-history recovery quoted above</sub>
> - <sub>[What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — the visualization-settings validation quoted above</sub>
> - <sub>[Monaco configuration YAML file - list of type fields (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/configuration/yaml-configuration-saas-type-fields) — *"Since Dynatrace Monaco CLI version 2.15.0+, the `document` type is supported, and it represents the API for Dashboards and Notebooks."*</sub>
> - <sub>[Monaco configuration YAML file structure (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/configuration/yaml-configuration-saas) — *"The `environment` type parameter allows you to reference an environment variable."*</sub>
> - <sub>[Monaco API support and access permission handling (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-api-support-and-access-handling) — *"Dynatrace Monaco supports the following authentication options: Platform tokens OAuth clients"*</sub>
> - <sub>[Create a platform token for Monaco (DT docs)](https://docs.dynatrace.com/latest/operate/monaco/monaco-guides/create-platform-token) — *"Dynatrace Monaco CLI version 2.24.0+"*; *"Manage documents document:documents:read , document:documents:write"*</sub>

<a id="version-control"></a>

## 6. Version Control Patterns

### Repository Structure for Dashboard Code

```text
dashboards/
├── executive/
│   ├── business-kpi.json
│   └── sla-compliance.json
├── operations/
│   ├── service-health.json
│   ├── infrastructure.json
│   └── log-intelligence.json
├── engineering/
│   ├── service-deep-dive.json
│   ├── database-performance.json
│   └── deployment-impact.json
├── templates/
│   └── golden-signals.json
└── README.md
```

### Change Management Process

| Step | Action | Tool |
|------|--------|------|
| 1 | Export current dashboard | Documents API |
| 2 | Modify in feature branch | Git |
| 3 | Review changes in PR | GitHub/GitLab |
| 4 | Deploy to staging | Monaco/Terraform |
| 5 | **Validate schema and render** — open the deployed dashboard in the Dashboards app on the staging tenant and confirm zero validation warnings | Dashboards app (staging tenant) |
| 6 | Review data fidelity — do the tiles show the numbers you expect, against the entities you expect? | Manual review |
| 7 | Deploy to production | Monaco/Terraform |

Steps 5 and 6 are deliberately separate checks answering different questions. Step 5 asks *does this dashboard load and render at all* — a schema fault a human reviewer will not catch, because a tile can read perfectly in a pull request and still refuse to render. Step 6 asks *are the numbers right*, which only a person who knows the domain can judge. Collapsing them into one "validate in staging" step is how a payload with a malformed tile reaches production having passed review. See §5 for why the schema check now matters more than it used to.

### Tracking Dashboard KPI Queries

Maintain a registry of which queries power which dashboards. This helps when DQL syntax changes or data sources are modified.

```dql
// Service count — useful for tracking monitoring coverage
// Without from: only services seen in the default 2-hour window are counted.
fetch dt.entity.service, from:-7d
| summarize total_services = count()

// Smartscape equivalent (dt.entity.* is deprecated but still functional):
//   smartscapeNodes "SERVICE", from:-7d
//   | summarize total_services = count()
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer entities than
// the classic entity store; for a pre-migration inventory keep the classic query above.
```

```dql
// Host count — useful for tracking infrastructure coverage
// Without from: only hosts seen in the default 2-hour window are counted.
fetch dt.entity.host, from:-7d
| summarize total_hosts = count()

// Smartscape equivalent (dt.entity.* is deprecated but still functional):
//   smartscapeNodes "HOST", from:-7d
//   | summarize total_hosts = count()
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer entities than
// the classic entity store; for a pre-migration inventory keep the classic query above.
```

<a id="summary-and-wrap-up"></a>

## 7. Summary and Series Wrap-Up

In this notebook you learned:

- Dashboard permission levels and assignment strategies
- Methods for sharing dashboards with teams and stakeholders
- How to build automated reports using Dynatrace Workflows
- Dashboard export and snapshot options
- Dashboard-as-code approaches using Monaco and Terraform
- Version control patterns and change management processes

### DASH Series Summary

| Notebook | Key Takeaway |
|----------|--------------|
| **DASH-01** | Dashboards vs notebooks, architecture, design principles |
| **DASH-02** | Three-tier hierarchy: Executive, Operations, Engineering |
| **DASH-03** | Executive KPIs: availability, MTTR, error budgets |
| **DASH-04** | Operations: real-time monitoring, log volume, problems |
| **DASH-05** | Engineering: traces, databases, endpoints, deployments |
| **DASH-06** | Variables, filters, template dashboard patterns |
| **DASH-07** | Sharing, reporting, dashboard-as-code, version control |

With this series complete, you have the knowledge to build a comprehensive dashboard strategy — from executive summaries to engineering deep-dives, with variables for reusability and automation for reporting.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
