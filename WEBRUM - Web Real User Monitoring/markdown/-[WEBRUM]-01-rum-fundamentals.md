# WEBRUM-01: Web RUM Fundamentals

> **Series:** WEBRUM — Web Real User Monitoring | **Notebook:** 1 of 10 | **Created:** March 2026 | **Last Updated:** 12/28/2026

## Overview

Real User Monitoring (RUM) captures the actual experience of users interacting with your web applications. Unlike synthetic monitoring, which simulates user interactions from controlled locations, RUM measures real browser performance, user behavior, and errors as they happen. Dynatrace RUM uses a lightweight JavaScript agent (OneAgent RUM injection) to automatically capture page loads, user actions, XHR/fetch calls, JavaScript errors, and Core Web Vitals — all flowing into Grail for DQL analysis.

### Sprint 1.337 (April 2026): `frontend.name` Now Permission-Relevant

Sprint 1.337 added `frontend.name` as a **permission-relevant field** on RUM metrics and Smartscape entities in Grail. This means IAM policies can now scope record-level and field-level access by frontend application, eliminating the need to split RUM data into separate buckets purely for access control.

Practical impact for WEBRUM authors:

- When you instrument a new application, choose `frontend.name` deliberately — it now drives **both observability** (queries, dashboards, segments) **and access control** (which teams can see the data).
- Stable, hyphenated identifiers work best: `checkout-web`, `account-web`, `public-marketing`. Avoid spaces, version numbers in the name, or environment suffixes (those belong on `dt.security_context` or environment fields).
- Existing tenants automatically gain the field — no re-instrumentation required. Update IAM policies (see **IAM-04 § SaaS 1.337**) to take advantage.

> <sub>**Sources:** [SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337) — *"You can now use the frontend.name field for metrics and Smartscape in your access control policies."*</sub>

---

---

## Table of Contents

1. [How Dynatrace RUM Works](#how-dynatrace-rum-works)
2. [RUM vs Synthetic Monitoring](#rum-vs-synthetic)
3. [RUM Data Model](#rum-data-model)
4. [Exploring User Sessions](#exploring-user-sessions)
5. [Exploring User Actions](#exploring-user-actions)
6. [Session and Action Counts](#session-and-action-counts)
7. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **RUM Enabled** | At least one web application with RUM injection active |
| **Permissions** | `storage:user.events:read`, `storage:user.sessions:read`, `storage:smartscape:read`, `storage:entities:read`, `storage:buckets:read` |
| **Data** | At least 24 hours of RUM session data |

<a id="how-dynatrace-rum-works"></a>

## 1. How Dynatrace RUM Works

Dynatrace captures real user experience through a **JavaScript agent** that is automatically injected into web pages by OneAgent. The injection process works as follows:

1. **OneAgent instruments the web server** — When a browser requests a page, OneAgent on the server-side injects a small JavaScript snippet into the HTML response.
2. **The JavaScript agent loads** — The snippet loads the RUM JavaScript from your web or application server (automatic injection) or from the Dynatrace CDN (agentless).
3. **Browser events are captured** — The agent hooks into browser APIs (Performance API, Navigation Timing, Resource Timing, PerformanceObserver) to capture timing data, user interactions, and errors.
4. **Data is sent to Dynatrace** — Captured data is batched and sent as beacons to the Dynatrace cluster via the beacon endpoint.
5. **Data lands in Grail** — Sessions, actions, and errors are stored as structured records queryable via DQL.

### Injection Methods

| Method | How It Works | Best For |
|--------|-------------|----------|
| **Automatic injection** | OneAgent modifies HTML responses at the web server | Traditional server-rendered apps |
| **Manual insertion** | Developer places the RUM tag in pages of an application OneAgent already monitors | Pages of an auto-injected application where you prefer to place the tag yourself |
| **Agentless RUM** | JavaScript tag added without full OneAgent | CDN-hosted content, static hosting, SPAs with no server-side OneAgent |

> **Note:** Where the web server runs OneAgent, automatic injection is the default path — OneAgent in full-stack monitoring mode *"by default automatically injects the RUM JavaScript"* into the pages it serves, with no code change. In community practice it is the preferred method for that reason. Manual insertion is for pages of an auto-injected application; agentless RUM is for serving tiers where OneAgent cannot run.
>
> <sub>**Sources:** [Configure automatic injection in RUM Classic (DT docs)](https://docs.dynatrace.com/classic/observe/rum/set-up/rum-injection) — *"Use manual insertion for pages of an auto-injected application"*; [Set up agentless monitoring (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/set-up-agentless-monitoring) — *"You don't have access to the web server, or your technology doesn't support automatic injection"*; [Configure monitoring code source (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/configure-monitoring-code-source) — *"both RUM and Session Replay monitoring code are requested from your web or application server"*.</sub>

<a id="rum-vs-synthetic"></a>

## 2. RUM vs Synthetic Monitoring

RUM and synthetic monitoring are complementary approaches — each answers different questions:

| Aspect | RUM | Synthetic |
|--------|-----|----------|
| **Data source** | Real user browsers | Simulated browsers from controlled locations |
| **Coverage** | Only when real users visit | Runs on schedule, even at 3 AM |
| **Variability** | High — reflects real network conditions, devices, geographies | Low — consistent execution environment |
| **Baseline** | Organic — based on actual usage patterns | Fixed — ideal for SLA monitoring |
| **Error detection** | Catches errors users actually encounter | Catches errors in scripted flows |
| **Performance data** | Real-world load times with real content | Clean-room load times (no cache, extensions) |
| **Geographic insight** | Wherever real users are located | Only from configured locations |

> **Tip:** Use synthetic for availability SLAs and baseline benchmarks. Use RUM for understanding the actual user experience and identifying issues affecting real users.

<a id="rum-data-model"></a>

## 3. RUM Data Model

Dynatrace RUM data is organized into a hierarchical model:

![RUM Data Model Hierarchy](images/01-rum-data-model.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Level | Data Object | Description |
|-------|-------------|-------------|
| 1 | Application | Web app monitored by RUM JS agent |
| 2 | User Session (user.sessions) | One complete visit; a web session can span several frontends (Application N : M User Session) |
| 3 | User Event (user.events) | Navigation, page summary, user action, request, or error |
| 4 | Event Fields | Timing (performance.*, lcp.*), errors (error.type, error.reason), requests |
For environments where SVG doesn't render
-->

### Key Data Objects

| DQL Data Object | Description | Key Fields |
|----------------|-------------|------------|
| `user.sessions` | A complete user visit from first page to last | `dt.rum.session.id`, `dt.rum.user_type`, `duration`, `user_action_count`, `error.count` |
| `user.events` | A single event — navigation, page summary, user action, request, interaction — told apart by `characteristics.has_*` flags | `page.detected_name`, `user_action.type`, `performance.load_event_end` (navigations), `lcp.start_time` (page summaries) |
| `user.events` (`characteristics.has_error == true`) | JavaScript exception, failed request or CSP violation | `error.reason`, `error.type` (`exception` / `request` / `csp`), `error.source` |
| `smartscapeNodes "FRONTEND"` | The monitored application **entity** — one node per configured web or mobile app | `name`, `frontend.name`, `frontend.type`, `id_classic` |


### The Application Entity: `FRONTEND`

Everything else in the table above is *session and action data*. The last row is the **entity** — the configured application those sessions belong to. On the classic surface that was `dt.entity.application`; on Smartscape it is the `FRONTEND` node type (model `dt.smartscape.frontend`, titled *Frontend*), which holds web **and** mobile applications, discriminated by `frontend.type`.

```dql
smartscapeNodes "FRONTEND"
| filter frontend.type == "web"
| fields name, frontend.name, id, id_classic, tags
| sort name asc
```

SaaS 1.344 (**staged tenant rollout from 07/29/2026**) is what makes this the primary entity surface: the Digital Experience apps — Experience Vitals, Users & Sessions, Error Inspector, Synthetic — moved so that their queries and filters "primarily use `dt.smartscape.*` entities, instead of `dt.entity.*` and `dt.rum.application.*`". Verify 1.344 has reached your tenant before depending on the app-side change. The node type is queryable via DQL either way. Classic `fetch dt.entity.application` can return 0 rows even where `FRONTEND` nodes exist (0 over 30 days on the validation tenant, 12/28/2026, against 31 web frontends), and the SaaS 1.344 notes recommend to stop using it in DQL queries and notebooks. Use `smartscapeNodes "FRONTEND"`, and reconcile older saved queries through `id_classic`.

Three details worth knowing before you use the node:

- **`name` vs `frontend.name`.** `name` is the display name (for example `Beta - Shop`); `frontend.name` is the normalized form determined at ingest (`Beta_-_Shop`). Use `name` for reporting, `frontend.name` when matching against ingest-side configuration.
- **`id_classic` is the join key.** It holds the `APPLICATION-*` id (or `MOBILE_APPLICATION-*` for a mobile app), so dashboards and saved queries still written against `dt.entity.application` can be reconciled with migrated ones.
- **`frontend.type` is listed in the model's own `fields` array** (Semantic Dictionary, read 11/30/2026), so a dictionary lookup confirms the discriminator before you filter on it.

> **WEBRUM-09 maps USQL session fields to the New RUM vocabulary; `FRONTEND` is the entity vocabulary and is independent of it.**

### Frontend-to-Backend Topology (SaaS 1.344)

Two 1.344 changes connect this RUM data to the backend side of the platform:

- **The Smartscape service dependency graph now displays `FRONTEND` nodes**, letting you "drill down the call path from user-facing applications to the services they depend on, all in one view" — frontend and service topology were previously separate pictures.
- **Distributed tracing can explore frontend events and sessions without switching apps.**

The Semantic Dictionary exposes the linkage itself as **`frontend.link`** — *"a frontend-backend tracing link that connects a span to a frontend user event and/or user session"*, explicitly distinct from a span link, which references other spans. Two cautions before building on it: the field is `frontend.link` (dotted), and its declared stability is **`experimental`** — not yet a foundation for a production dashboard or alert.

**Until 1.344 reaches your tenant**, the working correlation path is unchanged — and it keeps working afterwards. On **New RUM**, *"the W3C trace context links XHR and Fetch requests to distributed traces captured on backends instrumented with OneAgent or OpenTelemetry"*: it is added to **same-origin** XHR and fetch requests by default. For **cross-origin** requests, enter a **Cross-origin URL pattern** under the frontend's **Frontend-backend linking** settings, and first make the receiving endpoints accept the `traceparent` and `tracestate` headers in CORS, or those requests fail with CORS errors. On **RUM Classic** applications, same-origin linking works out of the box: the browser sends the RUM cookies, which OneAgent on a supported first tier evaluates. Classic **cross-origin** XHR actions are not linked automatically; the fix is either cookies on cross-origin calls or the optional `x-dtc` header, which the RUM JavaScript adds only once you enable it, because the receiving endpoints must first be configured to accept it (WEBRUM-02 covers the SPA instrumentation side). Session-level joins on the application and session identifiers supplement both.

> **The topology side belongs to the tracing series.** SPANS-04 is the better home for the service-dependency-graph and trace-exploration mechanics; this note exists so a reader arriving from RUM knows the linkage exists and what it is called.

> <sub>**Sources:** [Dynatrace SaaS release notes 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344) — *"We recommend to stop using legacy fields like `dt.entity.application`, `dt.rum.application.entity`, `dt.rum.application.entities`, and `dt.rum.application.type` in queries, dashboards, segments, and integrations, and start using Smartscape fields (`dt.smartscape.*`)"*, [Configure frontend-backend linking for web frontends (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/configure-frontend-backend-linking-web) — *"By default, the W3C trace context is added to same-origin XHR and Fetch requests. Optionally, you can also configure its addition for cross-origin requests."* and *"If the endpoints aren't prepared to accept the traceparent and tracestate headers, the affected requests will fail with CORS errors"*, [Link cross-origin XHR user actions and their distributed traces (DT docs)](https://docs.dynatrace.com/classic/observe/rum/set-up/link-cross-origin-xhrs) — *"Its addition needs to be explicitly enabled because the endpoints that handle the cross-origin requests need to be configured to accept the header."* **Dictionary:** `frontend.link` (`experimental`, type `record`), read 09/28/2026.</sub>

### Session Types

Every session and user event carries `dt.rum.user_type`. Its documented values are lowercase:

| `dt.rum.user_type` | Description |
|-----------|-------------|
| `real_user` | *"The user event was produced by a real user."* |
| `robot` | *"The user event was produced by a bot user."* |
| `synthetic` | *"The user event was produced by a synthetic test."* |

> **Note:** Always filter for `dt.rum.user_type == "real_user"` when analyzing genuine user experience to exclude bots and synthetic executions. The classic `userType == "REAL_USER"` form reads null on New RUM data and filters out every session without an error.

> <sub>**Sources:** [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"The user event was produced by a real user."* **Dictionary:** `dt.rum.user_type` (`experimental`, example `real_user`), read 10/05/2026; the public Semantic Dictionary 1.354 (12/14/2026) lists it as `stable`, read 12/28/2026.</sub>

### Tagging this producer — primary Grail tags on RUM data

RUM data *"enters Dynatrace through the rumagent ingest source. Tagging for RUM data cannot be configured at source."* Ingest enrichment rules don't reach it either, so team, app and security-context values are set with an OpenPipeline **DQL processor** keyed on `frontend.name`:

- **Add it in every RUM scope.** User events, Smartscape events, Events, Davis events, Business events and Metrics — *"Each scope is independent."* Put the processor in a base pipeline (pipeline groups) so the tag exists before any team pipeline runs.
- **Guard it.** Match on `isNotNull(frontend.name) and isNull(primary_tags.team)`, so a value set earlier is not overwritten.
- **User sessions are different.** `frontend.name` is an array there, *"because a web session can span multiple web frontends"*. Match with `arrayContains(frontend.name, "<frontend>")`; a session that crossed two teams' frontends carries both team values, so query it with `matchesValue(primary_tags.team, "<team>")`, not `==`.

The same path applies to mobile apps (OneAgent for Mobile). FAQ-26 § 5.7 has the full pattern.

> <sub>**Sources:** [Enrich RUM telemetry with primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-rum) — *"RUM data from web frontends (RUM JavaScript) and mobile apps (OneAgent for Mobile) enters Dynatrace through the rumagent ingest source. Tagging for RUM data cannot be configured at source."* and *"Each scope is independent."*; [Apply primary Grail tags across an example AWS estate (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-example-end-to-end-aws) — RUM step, User sessions matching condition.</sub>

<a id="exploring-user-sessions"></a>

## 4. Exploring User Sessions

Let's start by examining what a user session looks like in Grail. A session represents a single visit — from the first page load to when the user closes the tab or the session times out (30 minutes of inactivity by default).

> <sub>**Sources:** [User sessions in web frontends (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/user-sessions-web) — *"After 30 minutes of browser inactivity."*</sub>

```dql
// Session/performance field vocabulary corrected 08/12/2026 (New RUM). Classic camelCase RUM
// names are null on New RUM data and fail silently. Verified against 3,261 user.sessions:
//   userType -> dt.rum.user_type      userActionCount -> user_action_count
//   totalErrorCount -> error.count    sessionId -> dt.rum.session.id
//   hasSessionReplay -> characteristics.has_replay
//   browserFamily -> browser.name     osFamily -> os.name
//   application -> frontend.name (stable; an array on user.sessions, so expand it before grouping)
//                  primary_tags.application exists only if your OpenPipeline adds it (corrected 10/14/2026)
//   country/city/continent -> geo.country.name / geo.city.name / geo.continent.name (SaaS 1.348, staged
//                             rollout; until it reaches your tenant, group by geo.country.iso_code)
//   screen.width|height -> browser.window.width|height
//   dom.interactive.time -> performance.dom_interactive
//   load.event.time -> performance.load_event_end
//   server.time -> ttfb.value (page summaries; web_vitals.time_to_first_byte where populated) —
//                  NOT ttfb.waiting_duration, which is the pre-request wait/redirect phase
// TWO TENANT CAVEATS on the validation tenant, both of which leave a CORRECT query empty:
//   * every session is dt.rum.user_type == "synthetic", so a real-user filter matches nothing —
//     the documented values are "real_user" / "robot" / "synthetic" (lowercase);
//   * geo.* is 0-populated, because synthetic traffic carries no geolocation.
// Explore recent user sessions — sample 10 sessions to see available fields
fetch user.sessions, from:-1h
| filter dt.rum.user_type == "real_user"
| fieldsKeep dt.rum.session.id, frontend.name, dt.rum.user_type, duration, user_action_count, error.count, geo.city.name, geo.country.name, os.name, browser.name
| sort duration desc
| limit 10
```

The query above returns the 10 longest sessions from the last hour. Each record includes the session ID, application name, duration, action count (number of interactions), error count, and geographic/device information.

### Session Duration Distribution

Understanding how long sessions last helps identify engagement patterns:

```dql
// Session duration distribution — bucket sessions by duration range
fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| fieldsAdd duration_sec = duration / 1s
| fieldsAdd duration_bucket = if(duration_sec < 10, "< 10s",
    else: if(duration_sec < 30, "10-30s",
    else: if(duration_sec < 60, "30-60s",
    else: if(duration_sec < 300, "1-5 min",
    else: "> 5 min"))))
| summarize session_count = count(), by:{duration_bucket}
| sort session_count desc
```

<a id="exploring-user-actions"></a>

## 5. Exploring User Actions

User actions represent individual interactions within a session. In New RUM each one is a `user.events` record with `characteristics.has_user_action == true`, and `user_action.type` says what triggered it. The web values are:

| `user_action.type` | Classic RUM equivalent | Documented meaning |
|-------------|-------------|----------|
| `hard_navigation` | Load | *"The user action was triggered by a hard navigation (full page load)."* |
| `soft_navigation` | Route change | *"The user action was triggered by a soft navigation that led to a view change."* |
| `same_view` | XHR | *"The user action was triggered by a user interaction, followed by an XHR or fetch request."* |
| `api` | Custom | *"The user action was reported via the Dynatrace API."* |

> <sub>**Sources:** [User actions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-user-actions) — *"The user action was triggered by a soft navigation that led to a view change."*</sub>

> **How user actions changed in OneAgent 1.347 and 1.349 (RUM JavaScript, updated 11/11/2026).** OneAgent 1.347 (rollout from 09/30/2026) lists *Improved user actions* as a **breaking change**: user actions now always start from an interaction, and any soft navigations that follow are folded into that same action. The same release adds triggers beyond clicks (drop, input change, Enter) and records on a `hard_navigation` action the interaction, element and view that caused it. The `user_action.type` values in the table above are unchanged. What shifts is how many actions a session produces and the mix between types, on pages whose RUM JavaScript has picked up 1.347. Compare a period before the update with one after it before you read a change in action counts as a regression.
>
> OneAgent 1.349 (published 11/05/2026, **staged rollout from 11/09/2026**) adds `interaction.is_user_action_trigger` to the interaction event that created the action. On the validation tenant the semantic dictionary has no row for that field yet (12/09/2026), so check your own tenant before you filter on it. The public Semantic Dictionary (1.354) lists the field on the User interactions model as `experimental`.

> <sub>**Sources:** [What's new in OneAgent 1.347 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-347) — *"User actions are always triggered by a user via an interaction, and if (soft) navigations occur, they are now part of the same user action, even when multiple navigations happen in quick succession."*, *"RUM JavaScript now creates user actions for drop events, input changes, and Enter keypresses, expanding user action generation beyond click interactions."*; [What's new in OneAgent 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-349) — *"RUM JavaScript now sets a new field interaction.is_user_action_trigger on the interaction event that caused the user action to be created."*; re-read 11/11/2026; [User interactions: basic — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-user-interactions/basic) — *"Set to true on the interaction that triggered the user action"*, listed as `experimental`. **Dictionary:** no row for `interaction.is_user_action_trigger`, read 12/09/2026 (control: `characteristics.has_user_action` returned `stable`). **Derived:** the shift in action counts and type mix follows from the 1.347 change to what one action contains.</sub>

Let's explore the most common user actions:

> **`dt.rum.application.id` is deprecated.** The User events semantic-dictionary page marks it *"deprecated Replaced with dt.rum.instrumentation.id"*. This series used to group by it; the per-application queries now group and filter by `frontend.name`, the stable primary field *"present on every user event and user session"* (corrected 10/14/2026). The change is still worth knowing if your own queries use the ID.
>
> **Deprecated is not removed.** Every query in this series keeps working; a deprecated field is a signal about where to point *new* work, not a break. Read 11/22/2026 on the validation tenant: its dictionary now returns `deprecated` for this field and lists the successor `dt.rum.instrumentation.id` as `experimental`. The public Semantic Dictionary 1.354 (12/14/2026) lists `dt.rum.instrumentation.id` as `stable` (read 12/28/2026).
>
> The User events page names the successor, `dt.rum.instrumentation.id`. Check the dictionary on your own tenant:
> `fetch dt.semantic_dictionary.fields | filter name == "dt.rum.application.id" | fields name, stability, description`

> <sub>**Sources:** [Enrich RUM telemetry with primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-rum) — *"This primary field is present on every user event and user session; its value comes from the frontend nodes defined in Dynatrace."* [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — `dt.rum.application.id` *"deprecated Replaced with dt.rum.instrumentation.id"*. **Dictionary:** `frontend.name` (`stable`), `dt.rum.application.id` (`deprecated`), `dt.rum.instrumentation.id` (`experimental`), read 11/22/2026; the public Semantic Dictionary 1.354 (12/14/2026) lists it as `stable`, read 12/28/2026.</sub>

> **Synthetic and bot traffic.** These queries count every user event, including synthetic monitors and bots (`dt.rum.user_type` = `synthetic` / `robot`). To limit them to real users, add `| filter dt.rum.user_type == "real_user"` after the `fetch`.
>
> <sub>**Sources:** [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"The user event was produced by a bot user."*, *"The user event was produced by a synthetic test."*</sub>

```dql
// Field vocabulary corrected 08/12/2026 — this series targets **New RUM**, but was written
// against names that are null on New RUM data, so these cells returned nothing while erroring
// nowhere. Verified against 5,556,127 user.events records (schema 0.24.0, javascript agent):
//   action.type == "Load"              -> characteristics.has_page_summary == true
//                                        (was characteristics.classifier — "not intended for query usage", SD 1.349)
//   action.type                        -> user_action.type      (hard_navigation | soft_navigation | same_view | api)
//   action.name                        -> page.detected_name
//   LCP / CLS                          -> web_vitals.largest_contentful_paint / web_vitals.cumulative_layout_shift
//                                        (stable — the fields Dynatrace's own DQL examples use), falling back to
//                                        lcp.start_time / cls.value (corrected 10/14/2026)
//   app.name                           -> frontend.name (stable; an array on user.sessions)
// UNITS DIFFER BETWEEN THE TWO FAMILIES. web_vitals.largest_contentful_paint is a DURATION, so
// `/ 1ms` turns it into milliseconds; lcp.start_time is a PLAIN NUMBER already in milliseconds,
// and dividing it by 1ms yields null. The CWV cells therefore read
// coalesce(web_vitals.largest_contentful_paint / 1ms, lcp.start_time) and
// coalesce(web_vitals.cumulative_layout_shift, cls.value), against the 2500/4000 ms and 0.1/0.25 thresholds.
// Why both: on the validation tenant every user event comes from the synthetic engine, which filled
// lcp.* / cls.* but not web_vitals.* until early 12/2026 (0 of 243,494 page summaries in 30 days,
// 10/14/2026). Since SaaS 1.352, browser monitors that use the new JS agent write Core Web Vitals to
// Grail: web_vitals.* is populated there from 12/03/2026, and the fallback covers the older records.
// Top 20 user actions by count in the last hour (user-action events only — most user.events
// records are requests, which carry no user_action.type)
fetch user.events, from:-1h
| filter characteristics.has_user_action == true
| summarize {action_count = count(), avg_duration = avg(duration)}, by:{page.detected_name, user_action.type}
| sort action_count desc
| limit 20
```

### Page Load Actions with Timing Breakdown

For load-type actions, Dynatrace captures detailed timing milestones:

> **Select `user.events` with the `characteristics.has_*` flags, not `characteristics.classifier`.** The User events semantic-dictionary page describes `characteristics.classifier` as the single characteristic picked by priority when an event has several, and says it is *"Used for internal optimization when storing the data and not intended for query usage."* The same page lists it as `experimental` (Semantic Dictionary 1.354), and the stable flags (`has_page_summary`, `has_navigation`, `has_error`, `has_request`, …) are the documented selectors.
>
> The flags can **overlap** where the classifier picked one winner. A navigation that also carried an error was classified `error`, so `classifier == "navigation"` silently dropped it; `characteristics.has_navigation == true` keeps it. On the validation tenant (24 h, 09/28/2026) that is **7,387** navigations against **6,235** — the 1,152 recovered page loads have full navigation timing. For page summaries the two filters select the same 7,268 events.

```dql
// Error / navigation vocabulary corrected 08/12/2026 (New RUM):
//   filter type == "Error"  -> filter characteristics.has_error == true  (11,909 events; identical
//                              population to isNotNull(error.type), whose values are request/csp/exception)
//   error.message           -> exception.message (exceptions); error.reason is a reason code (request/csp)
//   user_action.type: "Load" -> "hard_navigation", "RouteChange" -> "soft_navigation",
//                     "Xhr" -> "same_view", "Custom" -> "api" (documented values, corrected 10/05/2026)
//   connection.type         -> no web RUM equivalent (network.connection.type is OneAgent for Mobile
//                              only; network.protocol.name is the OSI protocol, e.g. "http")
// THE EVENT CHARACTERISTIC MATTERS AS MUCH AS THE FIELD: navigation-timing fields
// (performance.dom_interactive, performance.load_event_end) live on navigation events
// (characteristics.has_navigation) and are unpopulated on page summaries
// (characteristics.has_page_summary), so a page-summary filter silently empties them.
// ttfb.* is the opposite — it lives on page summaries. Select with the stable has_* flags, not
// characteristics.classifier (corrected 09/28/2026): the docs call classifier "not intended for
// query usage" and lists it as experimental (User events page, Semantic Dictionary 1.354).
// Page load timing breakdown — average timings for the top 10 pages
fetch user.events, from:-1h
// Real users only: this is a user-experience figure, and monitors and bots would skew it
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_navigation == true
| summarize {action_count = count(),
    avg_duration = avg(duration),
    avg_dom_interactive = avg(performance.dom_interactive),
    avg_load_event = avg(performance.load_event_end)},
    by:{page.detected_name}
| sort action_count desc
| limit 10
```

<a id="session-and-action-counts"></a>

## 6. Session and Action Counts

Tracking session and action volume over time reveals traffic patterns, peak hours, and trend changes.

```dql
// Session count over the last 24 hours, bucketed by hour
fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| makeTimeseries session_count = count(default: 0), interval:1h
```

```dql
// Action volume by type over the last 24 hours — user actions only; without the filter,
// requests and other events dominate as a null user_action.type series
fetch user.events, from:-24h
| filter characteristics.has_user_action == true
| makeTimeseries action_count = count(default: 0), interval:1h, by:{user_action.type}
```

```dql
// Sessions and actions per application — high-level overview
fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| summarize {session_count = count(),
    total_actions = sum(user_action_count),
    total_errors = sum(error.count),
    avg_duration = avg(duration)},
    by:{frontend.name}
| sort session_count desc
```

<a id="summary"></a>

## 7. Summary and Next Steps

In this notebook, we covered:

- **How RUM works** — JavaScript agent injection, browser event capture, beacon delivery to Grail
- **RUM vs synthetic** — Complementary approaches for full UX visibility
- **RUM data model** — Sessions, actions, and errors as hierarchical records in Grail
- **Basic DQL queries** — Exploring sessions, actions, timing breakdowns, and volume trends

### Next Steps

- **WEBRUM-02: SPA Instrumentation** — Deep dive into Single-Page Application monitoring with Angular, React, and Vue.js
- **WEBRUM-03: Core Web Vitals** — Track LCP, INP, and CLS with DQL

### References

- [Real User Monitoring Classic (DT docs)](https://docs.dynatrace.com/classic/observe/rum)
- [RUM JavaScript version (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/rum-javascript-version)
- [Monitor web performance with DQL (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/analyze-and-alert/rum-dql-web-performance)
- [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
