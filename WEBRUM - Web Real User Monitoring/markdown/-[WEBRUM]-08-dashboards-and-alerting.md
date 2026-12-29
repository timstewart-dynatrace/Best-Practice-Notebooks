# WEBRUM-08: Dashboards and Alerting

> **Series:** WEBRUM — Web Real User Monitoring | **Notebook:** 8 of 10 | **Created:** March 2026 | **Last Updated:** 12/28/2026

## Overview

An effective RUM monitoring strategy requires both visibility (dashboards) and proactive detection (alerting). Dashboards provide at-a-glance health views for different audiences — executives care about business impact and Apdex trends, while operations teams need real-time error rates and performance breakdowns.

---

## Table of Contents

1. [Executive RUM Dashboard KPIs](#executive-kpis)
2. [Apdex Score Calculation](#apdex)
3. [Operational RUM Dashboard](#operational-dashboard)
4. [RUM Alerting Strategies](#alerting-strategies)
5. [Error Rate Alerts](#error-alerts)
6. [Performance Degradation Alerts](#performance-alerts)
7. [RUM + Synthetic Combined View](#rum-synthetic)
8. [Summary and Series Recap](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **RUM Enabled** | Web applications with at least 7 days of data |
| **Permissions** | `storage:user.events:read`, `storage:user.sessions:read`, `storage:metrics:read`, `storage:buckets:read`, dashboard create permissions |
| **Previous Notebooks** | All prior WEBRUM notebooks (01-07) |

<a id="executive-kpis"></a>

## 1. Executive RUM Dashboard KPIs

Executive dashboards should be simple, business-focused, and actionable. Key metrics:

| KPI | What It Tells Executives | Target |
|-----|-------------------------|--------|
| **Apdex score** | Overall user satisfaction (0-1) | > 0.85 |
| **Session count** | Traffic volume and trends | Depends on business |
| **Error rate %** | Percentage of sessions with errors | < 2% |
| **Bounce rate %** | Users leaving after one page | < 40% |
| **CWV pass rate** | % of page loads meeting all 3 CWV | > 75% |
| **Avg session duration** | User engagement level | Varies by app type |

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
// Executive KPI summary — single-query dashboard tile
fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| summarize
    {total_sessions = count(),
    error_sessions = countIf(error.count > 0),
    bounce_sessions = countIf(user_action_count == 1),
    avg_actions = avg(user_action_count),
    avg_duration_min = avg(duration / 1m)},
    by:{frontend.name}
| fieldsAdd error_rate_pct = round(toDouble(error_sessions) / toDouble(total_sessions) * 100.0, decimals: 1),
    bounce_rate_pct = round(toDouble(bounce_sessions) / toDouble(total_sessions) * 100.0, decimals: 1),
    avg_duration_min = round(avg_duration_min, decimals: 1)
| sort total_sessions desc
```

```dql
// Session volume trend — 7-day daily session counts
fetch user.sessions, from:-7d
| filter dt.rum.user_type == "real_user"
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| makeTimeseries session_count = count(default: 0), interval:24h, by:{frontend.name}
```

<a id="apdex"></a>

## 2. Apdex Score Calculation

The **Application Performance Index (Apdex)** is an open standard for measuring user satisfaction. It classifies every user action into three buckets based on a threshold T:

| Classification | Duration | Description |
|---------------|----------|-------------|
| **Satisfied** | ≤ T | Action completed within acceptable time |
| **Tolerating** | T < duration ≤ 4T | Action was slow but user waited |
| **Frustrated** | > 4T | Action was too slow or failed |

**Apdex formula:**

```
Apdex = (Satisfied + (Tolerating / 2)) / Total
```

The threshold T is configurable per application. Common defaults:

| Action Type | Default T |
|-------------|----------|
| Page load | 3 seconds |
| XHR action | 2.5 seconds |
| Route change | 2.5 seconds |

> **Experience score on the latest Dynatrace (SaaS 1.348, rollout from 10/12/2026, staged).** SaaS 1.348 adds an Apdex-based score on Grail. Each scored `user.events` record gets an `experience.level` (satisfied, tolerating or frustrated) and an `experience.weight`. These combine into `experience.score`, from 0 to 1, per frontend and per session. By default the classification uses user-action duration, and you can change it in OpenPipeline. On the validation tenant (24 h, 11/11/2026) none of 3,271 synthetic sessions carried a score. The Semantic Dictionary documents `experience.score` (`experimental`) on user sessions and `experience.level` / `experience.weight` (`stable`) on user actions; the validation tenant's own dictionary did not list them yet (12/13/2026). Until the score reaches your tenant, the DQL Apdex below is the working path. WEBRUM-09 maps the classic `userExperienceScore` to it.
>
> <sub>**Sources:** [What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"Experience Score is a new 0-1 score that reflects how good the users' experience with your frontend and session was."*, *"By default, this classification applies to user actions based on their duration, but it can be changed, extended, or replaced through OpenPipeline."*; re-read 11/11/2026. [User sessions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-sessions) — *"Weighted average Experience Score for the user session"*; [User actions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-user-actions) — *"The user experience level of an event."*; both re-read 12/13/2026. **Dictionary:** no `experience.*` row on the validation tenant, read 12/13/2026 (control: `characteristics.has_user_action` returned `stable`).</sub>

**Classify page loads on navigation events.** The Apdex, SLA and page-load alert queries below read `performance.load_event_end` on events with `characteristics.has_w3c_navigation_timings == true` — the field and filter Dynatrace's own page-load query uses. A page summary's `duration` is how long the page was open, not how long it took to load: a page summary covers the page instance until *"the next document request starts or when the tab is closed"*. Apdex built on it scores reading time. On the synthetic-only validation tenant (24 h, 10/05/2026) the same T = 3 s Apdex read 0.99 on load time and 0.32 on page-summary duration. The Apdex queries below classify by load time only, so a page load that failed is scored by its load time rather than counted as Frustrated as the table above describes.

> <sub>**Sources:** [Monitor web performance with DQL (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/analyze-and-alert/rum-dql-web-performance) — *"Load event end measures the time from navigation start to the completion of the browser's load event."*; [Navigation-related events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-navigation-related) — *"A page instance begins with each hard navigation and ends when the next document request starts or when the tab is closed."*</sub>

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// Apdex calculation with T = 3 seconds for page loads
fetch user.events, from:-24h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_sec = performance.load_event_end / 1s
| summarize {total = count(),
    satisfied = countIf(load_sec <= 3),
    tolerating = countIf(load_sec > 3 and load_sec <= 12),
    frustrated = countIf(load_sec > 12)},
    by:{frontend.name}
| fieldsAdd apdex = round((toDouble(satisfied) + toDouble(tolerating) / 2.0) / toDouble(total), decimals: 3)
| sort apdex asc
```

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// Apdex trend over 7 days — daily Apdex score (tolerating is pre-halved in is_tolerating)
fetch user.events, from:-7d
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_sec = performance.load_event_end / 1s
| fieldsAdd is_satisfied = if(load_sec <= 3, 1.0, else: 0.0),
    is_tolerating = if(load_sec > 3 and load_sec <= 12, 0.5, else: 0.0)
| makeTimeseries {
    total_actions = count(),
    satisfied_score = sum(is_satisfied, default: 0),
    tolerating_score = sum(is_tolerating, default: 0)},
    interval:24h
// total_actions has no default: a day without page loads has no Apdex, not an Apdex of 0
| fieldsAdd apdex = (satisfied_score[] + tolerating_score[]) / total_actions[]
```

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// Apdex by page — which pages have the worst user satisfaction?
fetch user.events, from:-24h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_sec = performance.load_event_end / 1s
| summarize {total = count(),
    satisfied = countIf(load_sec <= 3),
    tolerating = countIf(load_sec > 3 and load_sec <= 12)},
    by:{page.detected_name}
| filter total > 20
| fieldsAdd apdex = round((toDouble(satisfied) + toDouble(tolerating) / 2.0) / toDouble(total), decimals: 3)
| sort apdex asc
| limit 10
```

### Interpreting Apdex Scores

| Apdex Range | Rating | Action |
|-------------|--------|--------|
| 0.94 - 1.00 | Excellent | No action needed |
| 0.85 - 0.93 | Good | Monitor for changes |
| 0.70 - 0.84 | Fair | Investigate slow pages |
| 0.50 - 0.69 | Poor | Prioritize optimization |
| < 0.50 | Unacceptable | Immediate attention required |

<a id="operational-dashboard"></a>

## 3. Operational RUM Dashboard

Operations teams need real-time visibility into errors, performance anomalies, and traffic patterns.

> **Synthetic and bot traffic.** The two error queries below count every user event, including synthetic monitors and bots (`dt.rum.user_type` = `synthetic` / `robot`). To limit them to real users, add `| filter dt.rum.user_type == "real_user"` after the `fetch`. The performance SLA query already keeps real users only.
>
> <sub>**Sources:** [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"The user event was produced by a bot user."*, *"The user event was produced by a synthetic test."*</sub>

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
// Real-time error rate — errors per 15 minutes over the last 6 hours
fetch user.events, from:-6h
| filter characteristics.has_error == true
| makeTimeseries error_count = count(default: 0), interval:15m, by:{error.type}
```

```dql
// Active error summary — current top errors in the last hour
fetch user.events, from:-1h
| filter characteristics.has_error == true
| summarize {error_count = count(),
    affected_sessions = countDistinct(dt.rum.session.id)},
    by:{error.type, exception.message, error.reason, frontend.name}
| sort affected_sessions desc
| limit 10
```

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// Performance SLA — percentage of page loads under 3 seconds
fetch user.events, from:-1h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_sec = performance.load_event_end / 1s
| summarize {total = count(),
    under_3s = countIf(load_sec <= 3)},
    by:{frontend.name}
| fieldsAdd sla_pct = round(toDouble(under_3s) / toDouble(total) * 100.0, decimals: 1)
| sort sla_pct asc
```

<a id="alerting-strategies"></a>

## 4. RUM Alerting Strategies

Effective RUM alerting requires the right balance — too sensitive triggers alert fatigue, too loose misses real issues.

### Recommended Alert Categories

| Category | What to Alert On | Threshold Example |
|----------|-----------------|-------------------|
| **Error rate spike** | Sudden increase in JS error rate | > 5% of sessions with errors |
| **Apdex drop** | User satisfaction below threshold | Apdex < 0.7 for 15 minutes |
| **Performance degradation** | p75 page load exceeds baseline | p75 > 5s for 15 minutes |
| **Traffic anomaly** | Unexpected drop in session volume | < 50% of previous day's hourly average |
| **CWV regression** | Core Web Vitals crossing into Poor | LCP p75 > 4s for 30 minutes |

### Alert Configuration

**Modern path (recommended for new alerting):** build these conditions as **Davis anomaly detectors** (`builtin:davis.anomaly-detectors`), driven by DQL — configured in Settings from SaaS 1.344, or in the Anomaly Detection app on earlier versions (see the callout below). Detectors read Grail, so they work against the New RUM field vocabulary the rest of this series uses, and they carry forward past the upgrade.

> **Where detectors are created (SaaS 1.344).** *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings. Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."* SaaS 1.344 began a staged tenant rollout on 07/29/2026 — check your tenant's version before following either path. On earlier versions the **Anomaly Detection** app is where custom alerts are created, and the modern path above is built there.

> <sub>**Sources:** [Anomaly Detection (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-app) — *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings."*</sub>

**Legacy path — metric events:** the classic surface below still works and is what most existing RUM alerting uses, but `builtin:anomaly-detection.metric-events` is on Dynatrace's list of Settings schemas removed in Latest Dynatrace (the *Check your upgrade readiness* dashboard also flagged it **Blocked at upgrade** on a tenant observed 07/31/2026), and the `builtin:apps.web.*` metric keys it alerts on are Metrics Classic keys that **DQL cannot query** (**FAQ-11** § 3.1). Both facts point the same way: do not author new RUM alerting here.

Configure the legacy path via:

**Settings > Anomaly detection > Metric events > Add metric event**

| Setting | Recommended Value |
|---------|-------------------|
| **Metric** | RUM metric (e.g., `builtin:apps.web.action.apdex`) |
| **Sliding window** | 15 one-minute samples (balances speed and noise) |
| **Violating samples** | for example 5 of the 15 |
| **Threshold type** | Static (metric key events, as in the example above, support only static thresholds); auto-adaptive or seasonal baselines need a metric selector event |

> <sub>**Sources:** [Metric key events (DT docs)](https://docs.dynatrace.com/classic/intelligence/metric-events/metric-key-events) — *"Sliding window : The number of one-minute samples that form the sliding evaluation window."* and *"For metric key queries, only static thresholds are available."*, [Metric events (DT docs)](https://docs.dynatrace.com/classic/intelligence/metric-events) — *"Auto-adaptive thresholds and seasonal baselining are available only for metric selector events."*, [Settings 2.0 schemas removed in Latest Dynatrace (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/settings/removed-schemas) — lists `builtin:anomaly-detection.metric-events`; *"None of the schemas on this page are visible in Latest Dynatrace."*</sub>

<a id="error-alerts"></a>

## 5. Error Rate Alerts

The following queries provide the data foundation for error rate alerting. Use these patterns to detect when error rates exceed acceptable thresholds.

```dql
// Error rate per 15-minute window — alert threshold data
fetch user.sessions, from:-6h
| filter dt.rum.user_type == "real_user"
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| fieldsAdd has_error = if(error.count > 0, 1.0, else: 0.0)
| makeTimeseries
    {total_sessions = count(default: 0),
    error_sessions = sum(has_error, default: 0)},
    interval:15m,
    by:{frontend.name}
```

```dql
// New errors — error groups first seen in the last hour (potential deployment issue).
// Corrected 10/05/2026: user.events has no populated timestamp (use start_time), and "first seen"
// must be measured over a longer lookback than the window it is compared against — with
// from:-1h every recurring error looked new.
fetch user.events, from:-7d
| filter characteristics.has_error == true
| summarize {first_seen = min(start_time), error_count = count(),
    affected_sessions = countDistinct(dt.rum.session.id)},
    by:{error.type, exception.message, error.reason}
| filter first_seen > now() - 1h
| sort first_seen desc
| limit 10
```

<a id="performance-alerts"></a>

## 6. Performance Degradation Alerts

Detect when page load performance degrades beyond acceptable thresholds.

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// p75 page load time per 15-minute window — performance alert data
fetch user.events, from:-6h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_ms = performance.load_event_end / 1ms
| makeTimeseries p75_load_ms = percentile(load_ms, 75), interval:15m, by:{frontend.name}
```

```dql
// Page-load time corrected 10/05/2026: performance.load_event_end on navigation events
// (has_w3c_navigation_timings). A page summary's `duration` is how long the page was OPEN.
// Apdex per 15-minute window — satisfaction alert data
fetch user.events, from:-6h
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_w3c_navigation_timings == true
| fieldsAdd load_sec = performance.load_event_end / 1s
| fieldsAdd apdex_score = if(load_sec <= 3, 1.0,
    else: if(load_sec <= 12, 0.5,
    else: 0.0))
| makeTimeseries avg_apdex = avg(apdex_score), interval:15m, by:{frontend.name}
```

> **Tip:** For production alerting, use Dynatrace Intelligence anomaly detection rather than static thresholds. Dynatrace Intelligence automatically baselines normal behavior and detects deviations, reducing false positives from seasonal traffic patterns.

<a id="rum-synthetic"></a>

## 7. RUM + Synthetic Combined View

RUM and synthetic monitoring complement each other. Combining them provides a complete UX monitoring picture:

| Aspect | RUM Covers | Synthetic Covers |
|--------|-----------|------------------|
| **Availability** | Only when users visit | 24/7 scheduled monitoring |
| **Baseline** | Real-world conditions (variable) | Clean-room conditions (stable) |
| **Coverage** | Pages users visit | All critical paths (scripted) |
| **Error detection** | Errors users hit | Errors in scripted flows |
| **Geographic** | Where users are | From configured locations |

### Side-by-Side Comparison

Compare the two queries below to see RUM and synthetic performance for the same application:

```dql
// RUM session summary — real user experience
fetch user.sessions, from:-24h
| filter dt.rum.user_type == "real_user"
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| summarize {rum_sessions = count(),
    rum_error_sessions = countIf(error.count > 0),
    rum_avg_actions = avg(user_action_count)},
    by:{frontend.name}
| fieldsAdd monitoring_type = "RUM",
    error_rate_pct = round(toDouble(rum_error_sessions) / toDouble(rum_sessions) * 100.0, decimals: 1)
```

```dql
// Synthetic vs RUM — compare session types for the same app (user-type values are lowercase:
// "real_user", "robot", "synthetic"; "SYNTHETIC" matched nothing — corrected 10/05/2026)
fetch user.sessions, from:-24h
| expand frontend.name   // array on sessions: a multi-frontend session counts once per frontend
| summarize {session_count = count(),
    avg_duration_sec = avg(duration / 1s),
    error_sessions = countIf(error.count > 0)},
    by:{frontend.name, dt.rum.user_type}
| filter dt.rum.user_type == "real_user" or dt.rum.user_type == "synthetic"
| fieldsAdd error_rate_pct = round(toDouble(error_sessions) / toDouble(session_count) * 100.0, decimals: 1)
| sort frontend.name asc, dt.rum.user_type asc
```

<a id="summary"></a>

## 8. Summary and Series Recap

In this notebook, we covered:

- **Executive KPIs** — Session count, error rate, bounce rate, Apdex
- **Apdex calculation** — Satisfied/tolerating/frustrated classification via DQL
- **Operational dashboard** — Real-time error rates, SLA tracking, active errors
- **Alerting strategies** — Error rate spikes, Apdex drops, performance degradation
- **RUM + Synthetic** — Combining both monitoring types for complete coverage

### WEBRUM Series Recap

| Notebook | Topic | Key Takeaway |
|----------|-------|---------------|
| **01** | RUM Fundamentals | JavaScript agent, data model, basic queries |
| **02** | SPA Instrumentation | Route changes, framework tips, XHR monitoring |
| **03** | Core Web Vitals | LCP, INP, CLS measurement and scoring |
| **04** | Session Analysis | Segmentation, journeys, conversions, bounce rates |
| **05** | Error Analysis | Error impact, XHR errors, error-session correlation |
| **06** | Performance Analysis | Waterfall, TTFB, slow pages, geographic performance |
| **07** | Session Replay | Privacy, masking, finding and correlating replays |
| **08** | Dashboards & Alerting | Apdex, KPI dashboards, alerting strategies |
| **09** | Migrating USQL to DQL | Pick the target model first, then map grammar and fields |

### References

- [Apdex (Apdex Users Group)](https://www.apdex.org/)
- [Experience Vitals (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/experience-vitals)
- [Anomaly Detection (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-app)
- [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
