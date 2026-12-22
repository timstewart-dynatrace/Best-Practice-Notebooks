# WEBRUM-09: Migrating USQL to DQL

> **Series:** WEBRUM — Web Real User Monitoring | **Notebook:** 9 of 10 | **Created:** July 2026 | **Last Updated:** 12/22/2026

## Overview

User Sessions Query Language (USQL) is Dynatrace's own Gen2 query language for RUM data. On Gen3, RUM data lives in Grail and is queried with DQL from `user.sessions` and `user.events`, so both the query grammar and the field names change.

Get the field names wrong and every query returns zero rows with no error to explain why.

| | New RUM |
|---|---|
| Session fields | `user_action_count`, `error.count`, `browser.name` |
| Event typing | `characteristics.has_user_action == true` |
| What changes from USQL | Grammar **and** field names |

Dynatrace's USQL-to-DQL mapping translates to the RUM field names in the Semantic Dictionary — for example `country` → `geo.country.iso_code`, `browser` → `browser.name`.

> <sub>**Sources:** [Recreate measurements, analysis, and operations (DT docs)](https://docs.dynatrace.com/docs/platform/upgrade/upgrade-digital-experience-monitoring/upgrade-rum/measurements-analysis-and-operations) — *"Classic session analysis uses USQL (User Sessions Query Language), a SQL-like syntax"*; *"Update field name references to RUM field names."*; *"For the exact field names, see User sessions and User events in the Semantic Dictionary."*</sub>

---

## Table of Contents

1. [Why Field Names Change](#why-field-names-change)
2. [Confirming the New RUM Model and Your Data](#determining-which-model-your-tenant-serves)
3. [Grammar Mapping](#grammar-mapping)
4. [Table Mapping](#table-mapping)
5. [Field Mapping — Sessions](#field-mapping--sessions)
6. [Field Mapping — User Actions](#field-mapping--user-actions)
7. [Worked Conversions](#worked-conversions)
8. [What Does Not Translate](#what-does-not-translate)
9. [Summary and Next Steps](#summary-and-next-steps)

---

<a id="prerequisites"></a>
## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS with Grail |
| **RUM data** | At least one application reporting real-user sessions |
| **Permissions** | `storage:user.sessions:read`, `storage:user.events:read` and `storage:buckets:read` |
| **Prior reading** | WEBRUM-01 (fundamentals), WEBRUM-04 (session analysis) |

> **On the validation status of the queries in this notebook.** The field names on both sides are sourced from primary references — the USQL column from the USQL documentation (the Dynatrace **User sessions API** page), the DQL column from the Semantic Dictionary — a live query against `dt.semantic_dictionary.models` on a Dynatrace tenant (07/23/2026). Both are authoritative for *what the fields are called*.
>
> The discovery queries in [section 2](#determining-which-model-your-tenant-serves) were executed against a live tenant and returned the results described. The conversion examples in [section 7](#worked-conversions) were executed too, but **not against real-user data**: the validation tenant holds zero records in `default_user_sessions` and `default_user_events` (its RUM traffic is synthetic only), so the real-user filters return no rows there and the other conversions ran on synthetic sessions. They are schema-verified, not verified against real-user results. Run section 2 first, then confirm each conversion against your own data before relying on it.

<a id="why-field-names-change"></a>
## 1. Why Field Names Change

![USQL to DQL: grammar and field names change](images/09-usql-two-targets.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Source | Target | Nature of the change |
|--------|--------|----------------------|
| USQL on Gen2 | New RUM | Grammar plus a field-name translation (most names change, a few such as `duration` keep theirs); user.events splits into a set of event-type models (20 on 10/31/2026) |
For environments where SVG doesn't render
-->

USQL ran against a purpose-built session store. Gen3 moved RUM into Grail, and Dynatrace documents the move as a change of query language *and* field names:

- **New RUM** is a redesign around the Dynatrace Semantic Dictionary. Fields are renamed to the platform's snake_case dotted conventions, and `user.events` is no longer one flat table of typed actions — it is a set of event-type models distinguished by `characteristics.has_*` flags.

The rest of the WEBRUM series is written against the same New RUM vocabulary.

> <sub>**Sources:** [Recreate measurements, analysis, and operations (DT docs)](https://docs.dynatrace.com/docs/platform/upgrade/upgrade-digital-experience-monitoring/upgrade-rum/measurements-analysis-and-operations) — *"The endpoint, query language, and field names all differ from Classic."*, [User sessions API – table (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v1/rum/user-session-query-language-table-get), [Custom queries, segmentation, and aggregation of session data (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/session-segmentation/custom-queries-segmentation-and-aggregation-of-session-data).</sub>

<a id="determining-which-model-your-tenant-serves"></a>
## 2. Confirming the New RUM Model and Your Data

Run this first. It confirms that your tenant has the New RUM model and RUM data in Grail before you translate anything.

The Semantic Dictionary is the authoritative description of the New RUM model. If it returns the `rum.user_session` model with snake_case dotted fields, your tenant knows about New RUM.

```dql
// Does this tenant describe the New RUM session model?
// Expect rum.user_session with snake_case dotted fields (browser.name, user_action_count).
fetch dt.semantic_dictionary.models
| filter data_object == "user.sessions"
| fields name, title, fields
```

The event side matters just as much. Under New RUM, `user.events` is described by a set of event-type models rather than one flat table — `rum_user_action`, `rum_page_summary`, `rum_navigation`, `rum_request`, `rum_exception`, `rum_crash`, and others. That is what replaces USQL's `useraction` / `userevent` / `usererror` split.

```dql
// Event-type models behind user.events under New RUM.
// Each is selected in a query via its characteristics.has_* flag.
fetch dt.semantic_dictionary.models
| filter data_object == "user.events"
| fields name, title
| sort name asc
```

Then confirm where the data actually is. The model can be present while the real-user buckets are empty or unreadable, so check record counts and access rather than assuming.

```dql
// Which RUM buckets hold data, and can you read them?
// has_access == false means your permissions, not the data, are the problem.
fetch dt.system.buckets
| filter in(dt.system.table, {"user.sessions", "user.events"})
| fields name, dt.system.table, retention_days, records, has_access
| sort records desc
```

> **Reading the result.** Records in `default_user_sessions` and `default_user_events` are your real-user data. Records only in `default_synthetic_user_sessions` / `default_synthetic_user_events` mean the tenant is carrying synthetic traffic alone — conversions will parse and return nothing, which looks identical to a wrong field name. Confirm you have real-user records before concluding a query is broken.

<a id="grammar-mapping"></a>
## 3. Grammar Mapping

The grammar change below applies to every query; sections 5 and 6 cover the field names, which change as well.

| USQL | DQL | Notes |
|---|---|---|
| `SELECT <fields>` | `fields <fields>` | Or omit — DQL returns all fields by default |
| `SELECT <agg>` | `summarize <alias> = <agg>` | **DQL requires an alias** if you sort on it afterwards |
| `FROM usersession` | `fetch user.sessions, from:-24h` | **The time range is mandatory in DQL**; USQL inherited it from the UI or API call |
| `WHERE <cond>` | `\| filter <cond>` | `=` becomes `==` |
| `GROUP BY a, b` | `\| summarize ..., by:{a, b}` | Curly braces, not bare list |
| `ORDER BY x DESC` | `\| sort x desc` | Lowercase `desc` |
| `LIMIT 100` | `\| limit 100` | USQL default 50, max 5000; DQL default 1000 |
| `TOP(field, 10)` | `\| summarize c = count(), by:{field} \| sort c desc \| limit 10` | No direct equivalent — decompose |
| `COUNT(*)` | `count()` | |
| `AVG` / `SUM` / `MIN` / `MAX` | `avg` / `sum` / `min` / `max` | Same names, lowercase |
| `MEDIAN(x)` | `percentile(x, 50)` | |
| `PERCENTILE(x, 90)` | `percentile(x, 90)` | |
| `DISTINCT` | `countDistinctExact()` / `collectDistinct()` | Depending on whether you want the count or the values |
| `LIKE '%x%'` | `contains(field, "x")` | |
| `STARTSWITH` | `startsWith(field, "x")` | |
| `IN (a, b)` | `in(field, {"a", "b"})` | Curly braces for the value set |
| `BETWEEN a AND b` | `field >= a and field <= b` | |
| `IS NULL` / `IS NOT NULL` | `isNull(field)` / `isNotNull(field)` | |
| `YEAR` / `MONTH` / `DAY` / `HOUR` | `getYear()` / `getMonth()` / `getDayOfMonth()` / `getHour()` | |

**Two rules cause most first-attempt failures:**

1. **Every `fetch` needs a time range.** USQL took its window from the dashboard, the management-zone selector, or the API request. DQL does not — `fetch user.sessions` without `from:` is not the same query.
2. **Aggregations must be aliased before you sort on them.** `sort count() desc` is invalid; `summarize c = count()` then `sort c desc` is what USQL's implicit ordering becomes.

> <sub>**Sources:** [Custom queries, segmentation, and aggregation of session data (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/session-segmentation/custom-queries-segmentation-and-aggregation-of-session-data) — USQL keyword, function, and operator lists.</sub>

<a id="table-mapping"></a>
## 4. Table Mapping

USQL had four tables. DQL has two, and the distinction USQL encoded in the table name moves into a filter.

| USQL table | New RUM |
|---|---|
| `usersession` | `fetch user.sessions` |
| `useraction` | `fetch user.events` + `filter characteristics.has_user_action == true` |
| `userevent` | `fetch user.events` + the relevant `characteristics.has_*` flag |
| `usererror` | `fetch user.events` + `filter characteristics.has_error == true` |

Under New RUM the event-type models each expose their own fields — `rum_exception` carries `error.name` / `error.type` / `error.is_fatal`, `rum_crash` adds `exception.stack_trace` and `exception.crash_signal_name`, `rum_request` carries `http.request.method` and `http.response.status_code`. Filter to the event type first, then reference its fields.

> <sub>**Sources:** live query of `dt.semantic_dictionary.models` (Dynatrace tenant, 07/23/2026) for the New RUM column; [Custom queries, segmentation, and aggregation of session data (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/session-segmentation/custom-queries-segmentation-and-aggregation-of-session-data) for the USQL table list.</sub>

<a id="field-mapping--sessions"></a>
## 5. Field Mapping — Sessions

`usersession` → `user.sessions`.

| USQL (`usersession`) | New RUM |
|---|---|
| `duration` | `duration` |
| `startTime` / `endTime` | `start_time` / `end_time` |
| `endReason` | `end_reason` |
| `userActionCount` | `user_action_count` |
| `totalErrorCount` | `error.count` |
| `hasError` | `error.count > 0` |
| `hasCrash` | `error.has_crash` |
| `userType` | `dt.rum.user_type` |
| `userSessionId` | `dt.rum.session.id` |
| `browserFamily` | `browser.name` |
| `browserMajorVersion` | `browser.version` |
| `osFamily` / `osVersion` | `os.name` / `os.version` |
| `country` | `geo.country.iso_code` |
| `ip` | `client.ip` |
| `isp` | `client.isp` |
| `device` | `device.type` — **being removed; see note below** |
| `manufacturer` | `device.manufacturer` |
| `screenWidth` / `screenHeight` | `device.screen.width` / `device.screen.height` |
| `appVersion` | `app.version` |
| `hasSessionReplay` | `characteristics.has_replay` |
| `rootedOrJailbroken` | `device.is_rooted` |
| `stringProperties.<key>` | `session_properties.<key>` |
| `bounce` | `user_action_count == 1` — see note below |

**Added in SaaS 1.348 (rollout from 10/12/2026, staged — verify on your tenant):** `userExperienceScore` maps to `experience.score` (`experimental`). `city` / `continent` / `region` map to `geo.city.name` / `geo.continent.name` / `geo.region.name` on `user.events`; on `user.sessions`, verify on your tenant. Until these reach you, section 8's working paths apply.

**Fields with no direct New RUM equivalent in the session model:** `matchingConversionGoals`, `newUser` (see `characteristics.is_new_user` on `user.events`), `numberOfRageClicks`. See [section 8](#what-does-not-translate).

**New vs returning users (SaaS 1.352, rolling out).** SaaS 1.352 (rollout started 12/01/2026, staged) classifies each user session as coming from a new or a returning user, queryable as `user.recurrence`. Verify it has reached your tenant before relying on it; until then, the `characteristics.is_new_user` path above remains the working path. On web frontends, returning users are recognized only when **Use persistent cookies for user tracking** is on: *"The setting is turned off by default, so turn it on to identify returning users in your web frontends."* Until it is on, *"every web session counts as new."*

> <sub>**Sources:** [SaaS 1.352 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-352) — *"You can now see whether each user session comes from a new or a returning user."* and *"Query user.recurrence with Dynatrace Query Language (DQL) to segment your analytics and build dashboards."*; [built-in-enrichments (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/concepts/built-in-enrichments) — *"If Use persistent cookies for user tracking is turned off, or if end users decline consent, browse in private mode, or block cookies, every web session counts as new."*, *"The setting is turned off by default, so turn it on to identify returning users in your web frontends."*</sub>

**Bounce.** Dynatrace defines a bounced session as *"A session with only one user action or navigation"*. The rest of this series counts it as `user_action_count == 1`, which keeps sessions with zero user actions out of the bounce count; compare the result with the **Bounced Sessions** filter in Users & Sessions before treating the two as identical. The public Semantic Dictionary (1.353) lists `characteristics.is_bounce` (`experimental`) for Dynatrace's rule; check that it is populated on your tenant before using it in place of `user_action_count == 1` (see **WEBRUM-04** § 5).

**New RUM adds** counters USQL had no equivalent for: `navigation_count`, `page_summary_count`, `request_count`, `user_interaction_count`, `view_summary_count`, and a broken-out error family (`error.exception_count`, `error.http_4xx_count`, `error.http_5xx_count`, `error.csp_violation_count`, `error.anr_count`).

> <sub>**Sources:** [User sessions — semantic dictionary (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-sessions) — *"Weighted average Experience Score for the user session"*; [User sessions API – table (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v1/rum/user-session-query-language-table-get) for the USQL column; live query of `dt.semantic_dictionary.models` (model `rum.user_session`, Dynatrace tenant, 07/23/2026) for the New RUM column; [User sessions in web frontends (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/web-frontends/concepts/user-sessions-web) — *"A session with only one user action or navigation is tagged as bounced."*; [User sessions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-sessions) — *"the user session contains exactly one user action or standalone navigation"*.</sub>

> **`device.type` is being removed from the user-session model (Semantic Dictionary 1.348, released 08/25/2026).** A migrated USQL `device` query that lands on `device.type` stops resolving once 1.348 reaches your tenant.
>
> **No replacement is documented.** The same version adds a `client.*` family (`client.type`, `client.version`, `client.application.id`, and others) which *looks* like the successor, but the changelog states no mapping and this entry will not assert one. The docs session-model page no longer lists `device.type`. Verified against a live tenant on 10/31/2026: `device.type` is still on the `rum.user_session` model and on 3,269 of 3,269 sessions in 24 h, and `client.type` on none, so the row above still holds there and cannot responsibly be re-pointed yet.
>
> The removal is scoped to the **user-session** model. `device.type` also sits on three `dt.system.events` RUM billing models (`real_user_monitoring_usage_event` and siblings) that the changelog does not touch, so consumption queries splitting by it are unaffected — see FINOPS-01.

<a id="field-mapping--user-actions"></a>
## 6. Field Mapping — User Actions

`useraction` → `user.events`.

| USQL (`useraction`) | New RUM |
|---|---|
| `name` | `user_action.name` (`stable`) / `ui_element.name` |
| `type` | `user_action.type` (`hard_navigation` / `soft_navigation` / `same_view` / `api`) on `characteristics.has_user_action == true` events |
| `duration` | `duration` |
| `application` | `frontend.name` |
| `largestContentfulPaint` | `web_vitals.largest_contentful_paint` |
| `firstInputDelay` | `web_vitals.first_input_delay` |
| `cumulativeLayoutShift` | `web_vitals.cumulative_layout_shift` |
| *(no equivalent)* | `web_vitals.interaction_to_next_paint` |
| *(no equivalent)* | `web_vitals.time_to_first_byte` (on requests, page summaries and view summaries) |
| `javascriptErrorCount` | count `rum_exception` events |
| `requestErrorCount` | `characteristics.has_failed_request` |
| `hasCrash` | `characteristics.has_crash` |

`user_action.name` is `stable` in the public Semantic Dictionary (read 12/21/2026), but check it is populated on your tenant; check `countIf(isNotNull(user_action.name))` on your data before migrating TOP-by-name queries.

Request-shaped actions (USQL `type == 'Xhr'`) map onto the `rum_request` model, which exposes `http.request.method`, `http.response.status_code`, and `http.response.reason_phrase` — none of which existed as USQL user-action fields.

> **Select `user.events` with the `characteristics.has_*` flags, not `characteristics.classifier`.** The User events semantic-dictionary page describes `characteristics.classifier` as the single characteristic picked by priority when an event has several, and says it is *"Used for internal optimization when storing the data and not intended for query usage."* The same page lists it as `experimental` (Semantic Dictionary 1.353), and the stable flags (`has_page_summary`, `has_navigation`, `has_error`, `has_request`, …) are the documented selectors.
>
> The flags can **overlap** where the classifier picked one winner. A navigation that also carried an error was classified `error`, so `classifier == "navigation"` silently dropped it; `characteristics.has_navigation == true` keeps it. On the validation tenant (24 h, 09/28/2026) that is **7,387** navigations against **6,235** — the 1,152 recovered page loads have full navigation timing. For page summaries the two filters select the same 7,268 events.

> <sub>**Sources:** [User sessions API – table (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v1/rum/user-session-query-language-table-get) for the documented user-action fields; live query of `dt.semantic_dictionary.models` (models `rum_user_action`, `rum_request`, `rum_exception`, `rum_crash`, Dynatrace tenant, 07/23/2026) for the New RUM column; [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*. **Dictionary:** models `rum_page_summary` / `rum_navigation` list `characteristics.has_page_summary` / `characteristics.has_navigation`, read 09/28/2026. [User events: user actions (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-events/user-actions) — *"user_action.name string stable A human-readable version of user_action.id"*, *"hard_navigation The user action was triggered by a hard navigation (full page load)"*, *"same_view The user action was triggered by a user interaction, followed by an XHR or fetch request"*; on the validation tenant (24 h, 11/29/2026) user-action events split by `user_action.type` returned `hard_navigation` 6,598 and `same_view` 1,218. [User events: navigation-related (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-events/navigation-related) and [User events: requests (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-events/requests) both list *"web_vitals.time_to_first_byte duration Stable The Time to First Byte value"*, under the page summary, view summary and request web vitals fields (read 12/18/2026).</sub>

<a id="worked-conversions"></a>
## 7. Worked Conversions

Each cell shows the original USQL as a comment, then the DQL on New RUM.

> These were not executed against real-user data — see the note in [Prerequisites](#prerequisites). Verify against your own tenant.

```dql
// USQL: SELECT browserFamily, COUNT(*) FROM usersession GROUP BY browserFamily

fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"   // documented values: real_user / robot / synthetic
| summarize session_count = count(), by:{browser.name}
| sort session_count desc
| limit 10
```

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
// USQL: SELECT AVG(duration) FROM usersession WHERE browserFamily = 'Chrome'
// Note the two changes: = becomes ==, and the aggregation gets an alias.

fetch user.sessions, from:-24h
| filter browser.name == "Chrome"
| summarize avg_duration = avg(duration)
```

```dql
// USQL: SELECT country, COUNT(*) FROM usersession WHERE hasError IS TRUE GROUP BY country
// hasError has no DQL equivalent — it becomes a count comparison.

fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| summarize {total = count(),
    with_errors = countIf(error.count > 0)},
    by:{geo.country.iso_code}
| fieldsAdd error_pct = round(toDouble(with_errors) / toDouble(total) * 100.0, decimals: 1)
| sort error_pct desc
| limit 20
```

```dql
// USQL: SELECT TOP(name, 10), COUNT(*) FROM useraction GROUP BY name
// TOP() decomposes into summarize + sort + limit.

fetch user.events, from:-24h
| filter characteristics.has_user_action == true
| summarize action_count = count(), by:{user_action.name}
| sort action_count desc
| limit 10
```

```dql
// USQL: SELECT AVG(largestContentfulPaint) FROM useraction WHERE type = 'Load' GROUP BY application
// Web Vitals move into the web_vitals.* namespace under New RUM.

// A Load action maps to a page summary (WEBRUM-01), and the docs' web-vitals queries read page
// summaries. web_vitals.* is a duration; the lcp.start_time fallback is already in milliseconds.
fetch user.events, from:-24h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_page_summary == true
| fieldsAdd lcp_ms = coalesce(web_vitals.largest_contentful_paint / 1ms, lcp.start_time)
| filter isNotNull(lcp_ms)
| summarize {avg_lcp_ms = avg(lcp_ms),
    p90_lcp_ms = percentile(lcp_ms, 90)},
    by:{frontend.name}
| sort p90_lcp_ms desc
```

<a id="what-does-not-translate"></a>
## 8. What Does Not Translate

| USQL feature | Status | What to do instead |
|---|---|---|
| `FUNNEL` | No DQL equivalent | Rebuild as sequential `countIf()` stages, or model the funnel as business events — see the BIZEV series |
| `matchingConversionGoals` | Not in the New RUM session model | Conversion goals are a classic-application construct; express the goal as a filter on the action or as a business event |
| `userExperienceScore` | `experience.score` (`experimental`), SaaS 1.348, staged tenant rollout | Verify the field has reached your tenant. Until then, deriving an Apdex-style classification from duration thresholds remains the working path |
| `city` / `continent` / `region` | `geo.city.name` / `geo.continent.name` / `geo.region.name` on `user.events` | SaaS 1.348, staged tenant rollout. On `user.sessions`, verify on your tenant: the 1.348 note says all events and sessions, while the session model page lists only `geo.country.iso_code`. Until then, country-level granularity on sessions remains the working path |
| `newUser` | Not on `user.sessions`; on `user.events` as `characteristics.is_new_user` (`experimental`) | `fetch user.events \| filter characteristics.is_new_user == true`, then count distinct `dt.rum.session.id`. Verify the field is populated on your tenant; until it is, derive from user-id first-seen, or track as a session property. SaaS 1.352 (staged rollout from 12/01/2026) adds `user.recurrence` for new vs returning sessions; verify it on your tenant. On web frontends it recognizes returning users only when **Use persistent cookies for user tracking** is on (off by default) |
| `numberOfRageClicks` / `numberOfRageTaps` | No rage-click field or event model in the dictionary (10/31/2026) | See WEBRUM-05 § 6 |
| `KEYS` | No DQL equivalent | `KEYS` was USQL property discovery; use `fieldsSummary` or the Semantic Dictionary |
| `CONDITION` | `countIf()` for the `COUNT` case | `CONDITION(COUNT(*), WHERE <condition>)` becomes `countIf(<condition>)`, as in section 7's error-session query |

**Two behavioural differences worth knowing before you trust a result:**

- **Session windowing.** `fetch user.sessions, from:-24h` queries a time window. Long sessions can begin outside a narrow window, so a correlation query over a short range can under-count. Widen the lookback and filter afterwards when session boundaries matter.
- **Closed sessions only.** USQL documented that only closed sessions are queryable. Expect a comparable lag before an in-flight session is complete in Grail, and do not treat the most recent minutes as final.

**If `fetch user.sessions` returns nothing at all**, work through section 2 before assuming a field name is wrong — an unpopulated bucket, a missing `storage:user.sessions:read` scope, and a wrong field name all produce an empty result set, and only one of them is a query problem.

> <sub>**Sources:** [Custom queries, segmentation, and aggregation of session data (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/session-segmentation/custom-queries-segmentation-and-aggregation-of-session-data) — `FUNNEL` limits, closed-session constraint, `KEYS`/`CONDITION`; live query of `dt.semantic_dictionary.models` for the absent-field determinations; [User sessions — semantic dictionary (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-sessions) — *"Weighted average Experience Score for the user session"*; [Dynatrace SaaS release notes 1.348 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-348) — *"Rollout start: October 12, 2026"*; *"The following new attributes are available across all RUM events and sessions"*; [Aggregation functions (DT docs)](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/functions/aggregation-functions) — `countIf`: *"Counts the number of records that match the condition."*; [built-in-enrichments (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/concepts/built-in-enrichments) — *"The setting is turned off by default, so turn it on to identify returning users in your web frontends."*; [Navigation-related events (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary/model/rum/user-events/navigation-related) — *"A new user event indicates that the end user accessed the frontend for the first time"*. **Dictionary:** `characteristics.is_new_user` (`experimental`, models `rum_basic` and `rum_new_user`), read 12/02/2026; no field containing `rage` on any `user.events` or `user.sessions` model, read 10/31/2026 (control: the same filter returned `characteristics.classifier` on 20 models).</sub>

<a id="summary-and-next-steps"></a>
## 9. Summary and Next Steps

**The two things to carry away:**

1. **Confirm the model and your data before translating anything.** Section 2 takes a minute and confirms the New RUM model and where your RUM data is. Skipping it produces queries that parse cleanly and return nothing.
2. **Budget for a rewrite.** Field names change, and the `useraction` / `userevent` / `usererror` split becomes `characteristics.has_*` filters over event-type models with their own field sets.

**Where to go next:**

| If you need… | Read |
|---|---|
| Session analysis patterns on Gen3 | WEBRUM-04 (session analysis) |
| Error and crash analysis | WEBRUM-05 (error analysis) |
| Core Web Vitals in depth | WEBRUM-03 (core web vitals) |
| Funnels and conversion analytics | The BIZEV series |
| DQL syntax generally | ORGNZ-99 (best practice summary and DQL reference) |
| The wider classic-to-Gen3 migration this sits inside | The -START-HERE- playbook, Doorway 4 |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
