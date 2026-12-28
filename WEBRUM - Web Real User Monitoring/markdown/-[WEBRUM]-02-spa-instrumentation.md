# WEBRUM-02: SPA Instrumentation

> **Series:** WEBRUM — Web Real User Monitoring | **Notebook:** 2 of 10 | **Created:** March 2026 | **Last Updated:** 12/28/2026

## Overview

Single-Page Applications (SPAs) present unique challenges for Real User Monitoring. Unlike traditional multi-page apps where each navigation triggers a full page load, SPAs dynamically update content via JavaScript — meaning route changes, data fetches, and user interactions happen without the browser firing standard navigation events. Dynatrace addresses this with automatic SPA detection, XHR/fetch monitoring, route change tracking, and custom action naming.

---

## Table of Contents

1. [SPA Monitoring Challenges](#spa-monitoring-challenges)
2. [RUM Injection Methods](#rum-injection-methods)
3. [Route Change Detection](#route-change-detection)
4. [Framework-Specific Instrumentation](#framework-specific)
5. [Custom Action Naming](#custom-action-naming)
6. [XHR and Fetch Monitoring](#xhr-fetch-monitoring)
7. [Validating SPA Instrumentation](#validating-instrumentation)
8. [Hybrid Apps: Mobile WebView + Desktop](#hybrid-apps)
9. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **RUM Enabled** | At least one SPA with RUM injection active |
| **Permissions** | `storage:user.events:read`, `storage:user.sessions:read`, `storage:entities:read`, `storage:buckets:read` |
| **Knowledge** | Familiarity with SPA frameworks (Angular, React, or Vue.js) |
| **Previous Notebook** | WEBRUM-01: RUM Fundamentals |

<a id="spa-monitoring-challenges"></a>

## 1. SPA Monitoring Challenges

Traditional RUM relies on browser navigation events (`load`, `DOMContentLoaded`) to detect page loads. SPAs break this model:

| Challenge | Traditional App | SPA |
|-----------|----------------|-----|
| **Page load detection** | Browser `load` event fires on every page | Only fires once on initial load |
| **Route changes** | Full HTTP request per page | JavaScript updates the URL and DOM |
| **Data fetching** | Server renders HTML with data | Client fetches data via XHR/fetch after load |
| **User interactions** | Links trigger navigation | Clicks trigger state changes without navigation |
| **Timing measurement** | Navigation Timing API covers full load | Custom timing needed for virtual route changes |

Dynatrace handles these by:

- **Monitoring `history.pushState` and `hashchange`** events for route detection
- **Tracking XHR/fetch calls** triggered by user interactions
- **Grouping related XHR calls** into a single user action
- **Using special support for Angular 2–16** (Angular 12+ needs the Angular package name; Angular 17+ needs the documented additional configuration) and generic support for other frameworks

> **Important:** SPA monitoring requires the **Async Web Requests** and **SPA route changes** capture settings to be enabled in your web application configuration.

<a id="rum-injection-methods"></a>

## 2. RUM Injection Methods

For SPAs, choose the injection method that matches your deployment architecture:

### Automatic Injection (the default where OneAgent runs)

If your SPA is served by a web server with OneAgent installed in full-stack mode, injection happens automatically. OneAgent modifies the HTML response to include the RUM JavaScript snippet in the `<head>` section.

```html
<!-- Automatically injected by OneAgent -->
<script type="text/javascript" src="/ruxitagentjs_..." data-dtconfig="..."></script>
```

### Manual Injection

For pages of an application OneAgent already monitors, when you place the tag yourself:

```html
<!-- Add to <head> before other scripts -->
<script type="text/javascript" src="/ruxitagentjs_..." 
        data-dtconfig="..."></script>
```

The code is requested root-relative from your own web or application server, as with automatic injection. Copy the exact tag from the frontend's setup page.

> <sub>**Sources:** [Configure the RUM code source (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/configure-monitoring-code-source) — *"If the RUM JavaScript is inserted manually even though your process groups are instrumented with OneAgent, the monitoring code, like with automatic injection, is requested from your web or application server using a root-relative URL where the filename starts with `ruxitagentjs_`."*</sub>

### Agentless RUM (JavaScript Tag)

For SPAs served from CDNs or static hosting (S3, Netlify, Vercel), or other environments where you cannot install OneAgent:

1. Go to **Experience Vitals > Overview** and select **Frontend** to start the frontend creation flow
2. Select the frontend type **Web**, then the instrumentation method **Agentless**, and select **Create**
3. Under **Copy JavaScript tag**, copy the RUM JavaScript
4. Paste into your application's `index.html`

> <sub>**Sources:** [Set up agentless monitoring (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/set-up-agentless-monitoring) — *"Select Frontend to start the Frontend creation flow."*, *"In the Select instrumentation method step, select Agentless."*, *"Under Copy JavaScript tag, select to copy the RUM JavaScript to the clipboard."*</sub>

> **Tip:** For SPAs built with modern bundlers (Webpack, Vite), you can inject the RUM tag via an HTML plugin to keep it out of source code.

> **New RUM cookies (SaaS 1.348, rollout from 10/12/2026, staged).** Once your tenant has been upgraded, RUM sets additional cookies. Check anything that filters or allowlists cookies by name before the upgrade reaches you: CDN and WAF rules, consent managers, and cookie-size limits. Dynatrace provides a setting that upgrades only the RUM cookies first, so you can test this on its own. The current cookie list, all first-party, is on the RUM cookies and web storage page.
>
> <sub>**Sources:** [What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"To help you identify and resolve any compatibility issues with your infrastructure before upgrading the tenant, a setting is provided to upgrade only the RUM cookies."*; [Cookies and client-side storage for RUM and Session Replay (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/rum-cookies-and-web-storage) — *"These are all first-party cookies."*; re-read 11/11/2026. **Derived:** the list of infrastructure to check follows from cookies being added, not from either page.</sub>

<a id="route-change-detection"></a>

## 3. Route Change Detection

Dynatrace detects SPA route changes by monitoring:

- **`history.pushState()` / `history.replaceState()`** — Used by most modern SPAs
- **`hashchange` events** — Used by hash-based routing (e.g., `/#/page`)
- **Framework-specific routing** — Angular Router, React Router, Vue Router

In New RUM, each detected route change is a soft navigation and emits a navigation event. It becomes a user action with `user_action.type == "soft_navigation"` only when a user interaction (such as a click) triggered it. The fields to query:

| Field | Description |
|-------|-------------|
| `user_action.type` | `soft_navigation` — *"triggered by a soft navigation that led to a view change"* (Classic: `RouteChange`) |
| `page.detected_name` | The page the route change happened on |
| `characteristics.has_navigation` | `true` on the navigation event the route change emits |
| `duration` | Duration of the user action |

> <sub>**Sources:** [User actions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-user-actions) — *"The user action was triggered by a soft navigation that led to a view change."*; [User actions (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/user-actions) — *"soft navigation and same view user actions need a triggering user interaction"*, *"the navigation event is sent separately and not merged into the user action event"*; re-read 11/29/2026.</sub>

> **Synthetic and bot traffic.** These queries count every user event, including synthetic monitors and bots (`dt.rum.user_type` = `synthetic` / `robot`). To limit them to real users, add `| filter dt.rum.user_type == "real_user"` after the `fetch`.
>
> <sub>**Sources:** [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"The user event was produced by a bot user."*, *"The user event was produced by a synthetic test."*</sub>

Let's query route change actions to validate detection:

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
// Route change actions in the last hour — verify SPA detection is working.
// Route changes are "soft_navigation" (corrected 10/05/2026); "same_view" is an interaction
// followed by an XHR or fetch request, the New RUM form of a classic Xhr action.
fetch user.events, from:-1h
| filter characteristics.has_user_action == true
| filter user_action.type == "soft_navigation"
| summarize {route_count = count(), avg_duration = avg(duration)}, by:{page.detected_name, frontend.name}
| sort route_count desc
| limit 20
```

<a id="framework-specific"></a>

## 4. Framework-Specific Instrumentation

In New RUM, *"Web frontends use view-based analysis to track soft navigations and virtual page transitions in SPAs."* The framework notes below apply to RUM Classic.

### Angular

RUM Classic offers special support for Angular 2–16. For Angular 12+, you must specify your application's Angular package name; *"Otherwise, Real User Monitoring won't work."* Angular 17+ uses esbuild instead of Webpack by default, so the RUM JavaScript can no longer instrument Angular automatically: *"For Angular 17+, additional configuration is required"* — activate generic JavaScript framework support, implement exception capture, and set up page group detection.

**Configuration tips:**
- Enable **Async Web Requests** capture for Zone.js tracked calls
- Set **User action naming rules** to map Angular routes to meaningful names
- For lazy-loaded modules, ensure the RUM agent loads before the router initializes

### React

React applications typically use React Router or Next.js routing. RUM Classic offers special support only for Angular; for other frameworks, *"If another JavaScript framework is used for your application, try activating generic support"*.

**Configuration tips:**
- For Next.js SSR/SSG, use automatic injection on the Node.js server
- For client-only React apps, use agentless monitoring
- Set **User action naming** to use URL path segments for clearer action names

### Vue.js

Vue applications use Vue Router with `history.pushState` or hash mode. As for React, activate generic support; the RUM Classic docs name no special support for Vue.js.

**Configuration tips:**
- For Nuxt.js, inject the RUM tag in `nuxt.config.js` head configuration
- Turn on **Capture fetch() requests** under **Capturing > Async web requests and SPAs > Generic support** — check it rather than assume it is on (see section 6)

> **Note:** Regardless of framework, the key setting is enabling **SPA route changes** in your web application configuration. Without it, Dynatrace only captures the initial page load.

> <sub>**Sources:** [Capture XHR actions, RUM Classic (DT docs)](https://docs.dynatrace.com/classic/observe/rum/set-up/configure-dynatrace-real-user-monitoring-to-capture-xhr-actions) — *"We offer special support for Angular 2–16"*, *"For Angular 17+, additional configuration is required"*, *"As Angular 17 uses esbuild instead of Webpack by default, the RUM JavaScript can no longer automatically instrument Angular"*; [Upgrade Real User Monitoring (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-digital-experience-monitoring/upgrade-rum) — *"Web frontends use view-based analysis to track soft navigations and virtual page transitions in SPAs"*.</sub>

```dql
// Compare action types across applications — identify SPA vs traditional apps
fetch user.events, from:-24h
| filter characteristics.has_user_action == true
| summarize action_count = count(), by:{frontend.name, user_action.type}
| sort frontend.name asc, action_count desc
```

If an SPA shows only `hard_navigation` actions and no `soft_navigation` or `same_view` actions, SPA instrumentation may not be configured correctly. A traditional multi-page application legitimately shows mostly `hard_navigation`. The classic values `Load`, `RouteChange` and `Xhr` never appear on New RUM data, so a check that looks for them reports a working setup as broken.

<a id="custom-action-naming"></a>

## 5. Custom Action Naming

Default action names like "loading of page /app/dashboard" or "route change to /app/users/12345" can be noisy — especially with dynamic URL segments (IDs, tokens). Custom action naming rules let you normalize names:

### Naming Rule Configuration

Configure per application: open the application's settings, then **Capturing > User actions > User action naming rules**:

| Rule Type | Example Pattern | Result |
|-----------|----------------|--------|
| **URL cleanup** | `/users/{id}` → `/users/{*}` | Groups all user detail pages |
| **CSS selector** | Use `data-dtname` attribute | `<button data-dtname="Checkout">` |
| **JavaScript variable** | Read from SPA router state | Dynamic names from app context |
| **Regex replacement** | `/api/v[0-9]+/` → `/api/` | Normalize API versions |

### RUM API for Custom Actions

For fine-grained control, use the Dynatrace JavaScript RUM API:

```javascript
// Start a custom action
const actionId = dtrum.enterAction('Checkout - Payment Step');

// ... perform user interaction ...

// End the action
dtrum.leaveAction(actionId);
```

The `dtrum` calls above are the RUM Classic JavaScript API. In the New RUM model, a user action reported through the Dynatrace API carries `user_action.type == "api"` — *"The user action was reported via the Dynatrace API"* — and `characteristics.is_api_reported == true`. Filter on those rather than on the classic `Custom` action type, which never matches New RUM data.

On New RUM, create such actions with the New RUM JavaScript API: user actions *"are available through the dynatrace.userActions namespace"*, for example `const userAction = dynatrace?.userActions?.create({ customName: "Checkout - Payment Step" });`, then `userAction?.complete();` when the step ends: *"By default, `completeAutomatically` is `false` for API-created user actions, so you must call `complete()` explicitly."* The package documents it as experimental: *"The User Actions API is experimental and may change in future releases."*

> <sub>**Sources:** [User actions — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events-user-actions) — *"The user action was reported via the Dynatrace API."*; [New RUM JavaScript API (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/web-frontends/new-javascript-api) — *"All are available through the dynatrace.userActions namespace."*; [User Actions API (@dynatrace/rum-javascript-sdk docs, jsDelivr)](https://cdn.jsdelivr.net/npm/@dynatrace/rum-javascript-sdk/docs/3-useractions.md) — *"The User Actions API is experimental and may change in future releases."*</sub>

> **Naming on New RUM (SaaS 1.348, rollout from 10/12/2026, staged).** On the latest Dynatrace you can name and group RUM user actions, errors, pages and views with OpenPipeline rules, or report the names from your frontend. Events are grouped by name, so a naming rule decides which events are analysed and alerted on together. The naming rules above are the RUM Classic settings, and they remain the working path for RUM Classic applications.
>
> <sub>**Sources:** [What's new in SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"You can now customize how Dynatrace names RUM user actions, errors, pages, and views with OpenPipeline rules or by reporting names from your frontend."*, *"Because events are grouped by name, you can combine them into a single group or split them into finer ones"*; re-read 11/11/2026.</sub>

> **Which field carries the grouped page name.** The semantic dictionary describes `page.name` as *"An identifier for grouping pages (human-readable version of page.id). The value is automatically calculated by Dynatrace from page.detected_name."* Dynatrace's own DQL examples group pages by it (`by: {page.name}`). The page queries in this series group by `page.detected_name`, the value `page.name` is calculated from. To group by the calculated name, use `by: {page = coalesce(page.name, page.detected_name)}`: `page.name` can be empty on some page summaries (it was on part of them on the validation tenant, 12/08/2026), and grouping by `page.name` alone puts those in one empty row.
>
> <sub>**Sources:** [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"The value is automatically calculated by Dynatrace from page.detected_name."*; [Monitor web performance with DQL (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/analyze-and-alert/rum-dql-web-performance) — `summarize LCP = percentile(web_vitals.largest_contentful_paint, 75), by: {page.name}`.</sub>

<a id="xhr-fetch-monitoring"></a>

## 6. XHR and Fetch Monitoring

SPAs rely heavily on asynchronous API calls. Dynatrace monitors both `XMLHttpRequest` and the Fetch API to:

- **Correlate API calls with user actions** — Which button click triggered which API call?
- **Measure API response times** — How long did the backend take?
- **Detect failed requests** — HTTP 4xx/5xx responses and network errors (`characteristics.has_failed_request`)
- **Track third-party calls** — Calls to external APIs, CDNs, analytics services

### Enabling Fetch API Monitoring

Out of the box, RUM Classic captures page loads; XHR actions are something you activate. Under **Generic support**, `fetch()` and `XmlHttpRequest` are **separate toggles**, so a SPA whose calls go through `fetch()` needs its own switch turned on:

Application settings → **Capturing > Async web requests and SPAs** → **Generic support** → **Capture fetch() requests** (and **Capture XmlHttpRequest (XHR)** for XHR-based calls)

> <sub>**Sources:** [Configure Real User Monitoring Classic to capture XHR actions (DT docs)](https://docs.dynatrace.com/classic/observe/rum/set-up/configure-dynatrace-real-user-monitoring-to-capture-xhr-actions) — *"When you activate XHR-action support, you add visibility into each kind of user interaction, not just the regular page loads that are captured by default."*</sub>

```dql
// Unit trap (08/12/2026): New RUM timing fields such as lcp.start_time and ttfb.value
// are PLAIN NUMBERS already in milliseconds, not durations. `field / 1ms` yields null on them —
// silently, so a chart of nulls looks like "no data". Compare and aggregate them directly.
// XHR action performance — identify slow API calls impacting user experience.
// Request events also cover the page's documents and static resources (scripts, CSS, images);
// performance.initiator_type keeps only the XHR and fetch calls (corrected 11/22/2026).
fetch user.events, from:-1h
| filter characteristics.has_request == true
| filter in(performance.initiator_type, {"fetch", "xmlhttprequest"})
| summarize {xhr_count = count(),
    avg_duration = avg(duration),
    p95_duration = percentile(duration, 95)},
    by:{page.detected_name}
| sort p95_duration desc
| limit 15
```

```dql
// XHR error rate by action — find failing API calls. error.count is a SESSION field and is
// null on every user event, so it cannot count failed requests (corrected 10/05/2026).
fetch user.events, from:-24h
| filter characteristics.has_request == true
| filter in(performance.initiator_type, {"fetch", "xmlhttprequest"})   // XHR and fetch only (corrected 11/22/2026)
| summarize {total = count(),
    errors = countIf(characteristics.has_failed_request == true)},
    by:{page.detected_name}
| fieldsAdd error_rate_pct = round(toDouble(errors) / toDouble(total) * 100.0, decimals: 2)
| filter total > 10
| sort error_rate_pct desc
| limit 10
```

<a id="validating-instrumentation"></a>

## 7. Validating SPA Instrumentation

After configuring SPA monitoring, validate that instrumentation is working correctly with this checklist:

| Check | DQL Validation | Expected Result |
|-------|---------------|------------------|
| Route changes detected | Query for `user_action.type == "soft_navigation"` | Actions appear for route changes a user interaction triggered |
| XHR/fetch captured | Query for `user_action.type == "same_view"` and `characteristics.has_request` events | API calls visible per action |
| Action names meaningful | Review the `page.detected_name` distribution | No generic/unclear names |
| No duplicate actions | Check for overlapping actions | One action per interaction |
| API-reported actions working | Query for `user_action.type == "api"` | Developer-reported actions appear |

```dql
// Instrumentation health check — action type distribution per app
fetch user.events, from:-24h
| filter characteristics.has_user_action == true
| summarize total_actions = count(), by:{frontend.name, user_action.type}
| sort frontend.name asc, total_actions desc
```

<a id="hybrid-apps"></a>

## 8. Hybrid Apps: Mobile WebView + Desktop

A common pattern is a web application served to both desktop browsers and mobile app WebViews — the same `app.example.com` pages, but consumed in two very different contexts. Dynatrace documents a hybrid app as two linked parts: a **mobile application** for the native shell and a **web application** for the WebView pages.

![Hybrid App Monitoring Architecture](images/02-hybrid-app-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Description |
|-----------|-------------|
| Mobile App (Native Shell) | iOS/Android app instrumented with Mobile OneAgent SDK |
| Mobile App (WebView) | Embedded browser loading app.example.com, instrumented in hybrid mode |
| Desktop Browser | Standard browser loading app.example.com, standard RUM JS |
| Web Server | Shared origin serving the same web app to both clients |
| Detection Rules | Match on domain or URL only |
| Dynatrace | Mobile application (native part) and web application (WebView part), plus a separate desktop web application if its pages have their own domain or URL; Grail stores all of it |
For environments where SVG doesn't render
-->

### Architecture Overview

| Client | Instrumentation | Dynatrace application |
|---|---|---|
| **iOS / Android app, native part** | Mobile OneAgent SDK + `hybridWebView` enabled | Mobile application ("MyApp Mobile") |
| **iOS / Android app, WebView part** | RUM JavaScript in the pages the WebView loads | Web application ("MyApp WebView") |
| **Desktop browser** | RUM JavaScript (auto-inject or manual tag) | Web application ("MyApp Desktop"), only if desktop pages have their own domain or URL |

### Step 1: Create the Hybrid Application

| Application | Type | What reports to it |
|---|---|---|
| **MyApp Mobile** | Mobile application | *"User actions and crashes from the mobile app"* |
| **MyApp WebView** | Web application, the second part of the hybrid app | *"User actions from the web views"* |

In Dynatrace, go to **Mobile**, create the mobile app, then open **Instrumentation wizard** > **Cordova** in its settings and select **Monitor the web view**: that step creates the web application. If your app is not a Cordova app, skip the wizard steps for the Cordova plugin.

### Step 2: Decide Whether to Separate Desktop Traffic

Application detection rules match on the **domain** or the **URL** of the page. The settings schema lists no User-Agent condition, so a rule cannot tell a WebView from a desktop browser when both load the same address.

| Your setup | What to do |
|---|---|
| WebView and desktop load **different** domains or paths (for example `m.example.com` and `app.example.com`) | Create a web application for each, with one detection rule per domain or URL |
| WebView and desktop load the **same** URLs | Both report to the same web application. To report on them separately, serve the WebView pages from their own domain or path |

> <sub>**Sources:** [Instrument hybrid apps (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-hybrid-app) — *"User actions and crashes from the mobile app are reported to this application."*, *"User actions from the web views are reported to this web application."*; [Application detection settings schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-rum-web-app-detection) — matchers `DOMAIN_CONTAINS` to `DOMAIN_STARTS_WITH` and `URL_CONTAINS` to `URL_STARTS_WITH`, read 12/23/2026. **Derived:** the same-URL row follows from the matcher list.</sub>

### Step 3: Enable Hybrid Monitoring in the Mobile SDK

#### Android (Gradle Plugin)

```groovy
// build.gradle (app module)
dynatrace {
    configurations {
        defaultConfig {
            autoStart {
                applicationId "your-application-id"
                beaconUrl "https://your-env.bf.dynatrace.com/mbeacon"
            }
            hybridWebView {
                enabled true
                domains "app.example.com"   // Only instrument your own domain
            }
        }
    }
}
```

Then instrument the WebView instance:

```kotlin
// In your Activity or Fragment
import com.dynatrace.android.agent.Dynatrace

val webView = findViewById<WebView>(R.id.webView)
Dynatrace.instrumentWebView(webView)
webView.loadUrl("https://app.example.com")
```

#### iOS (plist or manual config)

Add to your `Info.plist`:

```xml
<key>DTXHybridApplication</key>
<true/>
<key>DTXSetCookiesForDomain</key>
<array>
    <string>.example.com</string>
</array>
<key>DTXSetSecureCookiesForDomain</key>
<array>
    <string>.example.com</string>
</array>
```

Or configure programmatically:

```swift
import Dynatrace

// In AppDelegate or SceneDelegate
Dynatrace.startupWithInfoPlistSettings()

// When creating a WKWebView
let webView = WKWebView(frame: view.bounds)
// The SDK automatically instruments WKWebView when DTXHybridApplication is true
```

### Step 4: Session Correlation (dtAdk Cookie)

When hybrid monitoring is enabled, the Mobile OneAgent SDK sets a **`dtAdk` cookie** on the WebView domain. This cookie links the WebView's web session to the native mobile session, creating a **unified session** that includes both native actions (taps, gestures) and web actions (page loads, XHR calls).

| Correlation Mechanism | Description |
|---|---|
| `dtAdk` cookie | Set by Mobile SDK on the WebView; links web beacon to mobile session |
| `x-dtc` header | Optional, explicitly enabled — links **cross-origin** XHR actions to distributed traces where RUM cookies cannot reach; same-origin requests correlate via the RUM cookies |
| `applicationId` | Routes beacons to the correct Dynatrace application |

> **Important:** Only add your own domains to `domains` / `DTXSetCookiesForDomain`. Never instrument third-party WebViews (e.g., OAuth login pages, payment providers) — this can break functionality and violate privacy policies.

> <sub>**Sources:** [Instrument hybrid apps (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-hybrid-app) — *"configuration keys to allow OneAgent to pass cookies to WKWebView and domains specified in your app's Info.plist file"*.</sub>

> **RUM JavaScript joins mobile-controlled sessions (OneAgent 1.349, published 11/05/2026, staged rollout from 11/09/2026).** RUM JavaScript can now take part in a session that the mobile agent controls, so a WebView's web events and the app's native events can be correlated into one session on the latest Dynatrace. Check that 1.349 has reached both your tenant and the RUM JavaScript your WebView pages load. Until it has, the `dtAdk` correlation described above is the working path.
>
> <sub>**Sources:** [What's new in OneAgent 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-349) — *"The RUM JavaScript now supports sessions controlled by the mobile agent, allowing you to correlate user sessions between your mobile and web app."*; re-read 11/11/2026.</sub>
>
> **RUM on Grail for hybrid and WebView apps (Mobile Agent 8.353 with RUM JavaScript 1.353.2, rollout from 12/15/2026).** *"Starting with Mobile Agent 8.353 and JavaScript Agent 1.353.2, RUM on Grail supports Cordova, Ionic, and Capacitor apps along with native apps using a WebView."* Verify both versions have reached your apps before relying on it. Until then, the hybrid setup above remains the working path.
>
> <sub>**Sources:** [What's new in OneAgent for Mobile 8.353 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-353) — *"Starting with Mobile Agent 8.353 and JavaScript Agent 1.353.2, RUM on Grail supports Cordova, Ionic, and Capacitor apps along with native apps using a WebView."*; re-read 12/21/2026.</sub>

### Step 5: Validate the Setup

After deploying, verify that:

1. **Native user actions and crashes** appear under "MyApp Mobile"
2. **WebView user actions** appear under "MyApp WebView"
3. **Desktop sessions** appear under "MyApp Desktop", if you gave desktop pages their own domain or URL
4. **The native and web parts are linked.** Dynatrace notes that *"one "hybrid" session might be displayed as two separate sessions in Dynatrace: one as a web session and another as a mobile session."*
5. **Distributed traces** connect WebView XHR calls to server-side services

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
// Compare user action metrics between mobile WebView and desktop browser apps
fetch user.events, from:-24h
// Replace the placeholders with your two frontend names (corrected 10/14/2026: dt.rum.application.id
// is an ID — "an 8-byte HEX string" for web apps — so comparing it with a display name never matched)
| filter in(frontend.name, {"<your-desktop-frontend>", "<your-mobile-webview-frontend>"})
| filter characteristics.has_user_action == true
| summarize
    {actions = count(),
    avg_duration = avg(duration),
    actions_with_errors = countIf(coalesce(error.exception_count, 0) + coalesce(error.http_4xx_count, 0) + coalesce(error.http_5xx_count, 0) > 0)},
    by:{frontend.name, user_action.type}
| sort frontend.name asc, actions desc
```

### WebView Session Analysis

Identify sessions in the mobile app that include WebView activity — these are your hybrid users.

```dql
// Identify WebView sessions in the mobile app — sessions with both native and web events.
// Classified by dt.rum.agent.type ("android" / "ios" = OneAgent for Mobile, "javascript" = RUM
// JavaScript) — the classic "UserAction" / "Load" / "RouteChange" / "Xhr" values never appear on
// New RUM data. Not execution-verified: the validation tenant has no hybrid app.
fetch user.events, from:-24h
// Replace the placeholders with the frontend names of the app's native and WebView parts
// (corrected 10/14/2026: dt.rum.application.id is an ID and never equals a display name)
| filter in(frontend.name, {"<your-mobile-frontend>", "<your-mobile-webview-frontend>"})
| summarize
    {native_events = countIf(in(dt.rum.agent.type, {"android", "ios"})),
    web_events = countIf(dt.rum.agent.type == "javascript")},
    by:{dt.rum.session.id}
| filter native_events > 0 and web_events > 0
| sort web_events desc
| limit 20
```

### Performance Comparison: Mobile WebView vs Desktop

WebView performance typically differs from desktop browsers due to device constraints, network conditions, and rendering engine differences.

```dql
// Compare page load performance: mobile WebView vs desktop browser
fetch user.events, from:-24h
// Real users only: this is a user-experience figure, and monitors and bots would skew it
| filter dt.rum.user_type == "real_user"
| filter characteristics.has_navigation == true
// Replace the placeholders with your two frontend names (corrected 10/14/2026: dt.rum.application.id
// is an ID and never equals a display name)
| filter in(frontend.name, {"<your-desktop-frontend>", "<your-mobile-webview-frontend>"})
| summarize
    {p50_duration = percentile(duration, 50),
    p95_duration = percentile(duration, 95),
    avg_dom_interactive = avg(performance.dom_interactive),
    actions = count()},
    by:{frontend.name}
```

<a id="summary"></a>

## 9. Summary and Next Steps

In this notebook, we covered:

- **SPA monitoring challenges** — Why traditional page-load tracking fails for SPAs
- **Injection methods** — Automatic, manual, and agentless approaches
- **Route change detection** — How Dynatrace captures SPA navigation
- **Framework-specific tips** — Angular, React, and Vue.js considerations
- **Custom action naming** — Normalizing action names for cleaner analytics
- **XHR/fetch monitoring** — Tracking API call performance and errors
- **Hybrid app setup** — Monitoring the native part as a mobile application and the WebView part as a web application

### Next Steps

- **WEBRUM-03: Core Web Vitals** — Measure LCP, INP, and CLS with DQL
- **WEBRUM-05: Error Analysis** — Deep dive into JavaScript error tracking in SPAs

### References

- [User actions in RUM Classic (DT docs)](https://docs.dynatrace.com/classic/observe/rum/rum-concepts/user-actions)
- [Android mobile frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/01-initial-setup)
- [Web applications in RUM Classic (DT docs)](https://docs.dynatrace.com/classic/observe/rum)
- [Link cross-origin XHR user actions and their distributed traces (DT docs)](https://docs.dynatrace.com/classic/observe/rum/set-up/link-cross-origin-xhrs)
- [Customize RUM with the JavaScript API (DT docs)](https://docs.dynatrace.com/classic/observe/rum/configure/customize-rum)
- [User events — semantic dictionary (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
