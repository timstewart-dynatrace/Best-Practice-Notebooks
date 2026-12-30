# MOBL-01: Mobile Monitoring Fundamentals

> **Series:** MOBL — Mobile Monitoring | **Notebook:** 1 of 12 | **Created:** February 2026 | **Last Updated:** 12/30/2026

## Overview

This notebook introduces Dynatrace mobile Real User Monitoring (RUM) -- the architecture, supported platforms, mobile entity types, and how beacon data flows from device to Grail. Whether you're a mobile developer instrumenting an app or an SRE analyzing mobile performance, this is your starting point.

### OneAgent for Mobile 8.337 (April 2026): What's New

Sprint 8.337 of OneAgent for Mobile lands platform updates and developer-tooling changes that affect both new instrumentations and existing app builds.

| Item | Detail | Impact |
|---|---|---|
| **Android 17 support** | OneAgent Mobile now supports Android 17 | Verify build/test targets; no app code changes needed |
| **Gradle 9.5 compatibility** | Android Gradle plugin works with Gradle 9.5 | Update `gradle-wrapper.properties` if pinned to older versions |
| **Swift Instrumentor: macOS 11.5+ required** | Build-time instrumentation tool now needs newer macOS | **Build pipeline impact** — update CI runner images for iOS builds |
| **Session-level RUM toggle (Android)** | The New RUM Experience can be toggled at session start without app restart | Faster A/B testing of monitoring config |
| **Touch event stability fix (Android)** | Better protection against invalid pointer states during multi-touch | Reduces crashes on gesture-heavy apps |
| **App startup values fix (iOS)** | *"Fixed an issue that could cause incorrect app startup values to be reported in certain scenarios."* | Startup values reported by iOS apps on 8.337 can differ from earlier builds |
| **SwiftUI button + Tab/TabSection (iOS)** | Fixed instrumentation for button labels and Tab/TabSection components | Re-run instrumentor on apps that previously failed |
| **Modal animation performance (iOS)** | Fixed slow/stuttering modal presentation animations | UX improvement |

> **Action:** if your CI runs Swift Instrumentor on a macOS image older than 11.5, plan the runner-image upgrade before adopting 8.337. iOS builds otherwise still produce instrumented binaries on the prior agent.

---

### OneAgent for Mobile 8.345 (August 2026)

| Item | Detail | Impact |
|---|---|---|
| **Gradle 9.7 compatibility** | The Dynatrace Android Gradle plugin now supports Gradle 9.7 | Unblocks Android projects already on 9.7; update `gradle-wrapper.properties` if pinned |
| **Android fixes (build 8.345.1)** | ANR eliminated in Jetpack Compose instrumentation with Session Replay, and in Compose user-interaction monitoring; 5G NSA sessions no longer misreported as 4G; native crash attribution corrected across sessions | If Compose + Session Replay was deferred over ANR reports, this is the build that addresses them; network-type analytics shift for 5G NSA users |
| **iOS fixes (build 8.345.1)** | User-action navigation and web-request detection improved; Session Replay stack overflow prevented; iOS 27 tab-switch Session Replay fixed; a configuration-handling race condition eliminated | The user-action fix affects *measured values* (navigation and web-request linking), not just stability |

Rollout started 08/11/2026. No Flutter, React Native, or Cordova changes in this sprint. As always with mobile, the agent version that matters is the one **compiled into shipped app builds** — these land as users update, not when the tenant updates.

> <sub>**Sources:** [What's new in OneAgent for Mobile 8.337 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-337), [What's new in OneAgent for Mobile 8.345 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-345) — *"Fixed an issue where user actions would not properly detect navigations and web requests for linking."*</sub>

### OneAgent for Mobile 8.347 – 8.353 (August – December 2026)

| Version | Item | Impact |
|---|---|---|
| **8.347** (rollout from 09/08/2026) | An **app start user action** on every launch, and **capped cold-start durations** | Action counts rise and startup percentiles fall once instrumented builds ship; both are measurement changes, not app changes (MOBL-05 §2) |
| **8.349** (rollout from 10/06/2026) | Xcode 27 / iOS 27 / tvOS 27, Gradle 9.8 and Android Gradle Plugin 9.4.0 support; **breaking:** the debug-only certificate-validation option is removed from the Android Gradle plugin and SDK | Builds that still set it fail to compile (MOBL-03 Prerequisites) |
| **8.349** (fix) | Fix for apps built with **R8 full mode**, which AGP 9.0+ turns on automatically: the Room library prevented OneAgent for Android from recording events | If an AGP 9 app sends no events, move to the newest 8.349 build or later (MOBL-03 §6) |
| **8.351** (rollout from 11/18/2026) | **New session rules** for RUM on Latest Dynatrace (below); Jetpack Compose 1.12 support; **breaking:** Kotlin Gradle plugin 2.2 minimum | Session counts and per-session ratios change for apps on 8.351 (below); Kotlin upgrade before adopting (MOBL-03 Prerequisites) |
| **8.353** (rollout from 12/15/2026) | Hybrid apps (Cordova, Ionic, Capacitor, native apps with a WebView) on RUM on Grail, together with RUM JavaScript 1.353.2 | Verify that both versions have reached your app and tenant before relying on it (MOBL-04 §6) |
| **8.353** | **Screen vitals**: how long each screen takes to appear and finish loading, and slow or frozen frames, for Android, iOS, React Native and Flutter | New `mobile_vitals.*` fields on view summary events, and built-in metrics |
| **8.353** | Gradle 9.9.0 and Android Gradle Plugin 9.5.0 support; on iOS, taps on `UIButton`s that use a `UIAction` handler are now reported | Tap and action counts can rise on iOS apps that use `UIAction` handlers (MOBL-05 §2) |

**The 8.351 session rules.** Verbatim: *"For RUM on the latest Dynatrace, OneAgent for Mobile uses new rules to start and end user sessions, so that only user actions and navigations keep a session active, and a session ends after 30 minutes of inactivity; if it's still active after 8 hours, a new session starts. There's no event limit per session anymore, and each event is assigned to the session that was active when the event started."* Session counts, session duration, actions per session, crash-free-session rates and bounce rate are all computed over sessions, so expect them to shift as users move to app builds on 8.351. Compare app versions before and after the agent upgrade rather than reading the change as user behaviour, and re-baseline session-based alerts. Older app builds keep the old rules until users update.

> <sub>**Sources:** [What's new in OneAgent for Mobile 8.347 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-347), [What's new in OneAgent for Mobile 8.349 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-349) — *"R8 full mode is enabled automatically with Android Gradle Plugin 9.0 or higher."*, [What's new in OneAgent for Mobile 8.351 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-351) — the session rules quoted above, all re-read 11/11/2026, [What's new in OneAgent for Mobile 8.353 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-353) — *"OneAgent for Mobile now measures how long each screen takes to appear and finish loading, and how many of its frames render slowly or freeze."*, *"UIButtons with UIActions as handlers now correctly report User Actions and User Interactions."*, read 12/23/2026. **Derived:** the list of affected session metrics follows from the new start and end rules.</sub>

---

## Table of Contents

1. [What is Mobile RUM?](#what-is-mobile-rum)
2. [Mobile Monitoring Architecture](#mobile-monitoring-architecture)
3. [Supported Platforms & SDKs](#supported-platforms)
4. [Mobile Entity Types](#mobile-entity-types)
5. [Data Flow: Beacon to Grail](#beacon-data-flow)
6. [Mobile vs Web RUM](#mobile-vs-web-rum)
7. [Getting Started Checklist](#getting-started-checklist)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **Permissions** | `storage:smartscape:read` (app inventory; classic table: `storage:entities:read`), `storage:user.events:read`, `storage:user.sessions:read`, `storage:buckets:read` |
| **Mobile App** | At least one configured mobile application |

<a id="what-is-mobile-rum"></a>

## 1. What is Mobile RUM?

**Real User Monitoring (RUM)** for mobile captures what real users experience when they interact with your native mobile applications. Unlike synthetic monitoring that simulates users, mobile RUM records actual sessions from real devices in the field.

Dynatrace mobile RUM automatically captures:

- **User actions** -- taps, swipes, screen loads, and custom actions
- **Sessions** -- complete user journeys from app launch to background/close
- **Crashes and ANRs** -- native crashes, unhandled exceptions, and Application Not Responding (ANR) events (Android, and iOS on Latest Dynatrace)
- **Network requests** -- all HTTP/HTTPS calls made by the app, including response times and errors
- **Device context** -- OS version, device model, carrier, connection type, battery level

> <sub>**Sources:** [Error and crash reporting for iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/07-error-and-crash-reporting) — *"On iOS, ANRs are detected when the main thread is blocked for longer than the configured timeout interval (default: 2 seconds)."*</sub>

### Key Mobile Metrics

| Metric | Description | Why It Matters |
|--------|-------------|----------------|
| **App Launch Time** | Time from tap to first interactive screen | Directly impacts user retention |
| **Crash Rate** | Percentage of sessions with a crash | Top driver of app store ratings |
| **User Actions per Session** | Average number of interactions | Measures engagement depth |
| **Network Error Rate** | Percentage of failed HTTP requests | Indicates backend or connectivity issues |
| **Session Duration** | Average time users spend in the app | Correlates with business value |
| **Apdex Score** | User satisfaction index (0-1) | Single number summarizing performance |

<a id="mobile-monitoring-architecture"></a>

## 2. Mobile Monitoring Architecture

![Mobile Monitoring Architecture](images/mobile-monitoring-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Role |
|-----------|------|
| Mobile SDK | Embedded in the app; captures user actions, crashes, network requests |
| Beacon Endpoint | HTTPS endpoint that receives beacon payloads from mobile devices |
| Cluster / ActiveGate | Processes, enriches, and routes beacon data |
| Grail Storage | Long-term storage for all mobile telemetry data |
| Dynatrace UI | Dashboards, notebooks, and analysis tools for mobile data |
For environments where SVG doesn't render
-->

### How It Works

1. **SDK embedded in app** -- The Dynatrace mobile SDK is integrated into your app during the build process. It hooks into lifecycle events, network layers, and crash handlers automatically.
2. **Collects telemetry** -- As users interact with the app, the SDK captures user actions (taps, screen loads), network requests (URL, status code, duration), crashes (stack traces, thread state), and device context.
3. **Sends beacons** -- Captured data is packaged into compressed beacon payloads and sent to the Dynatrace beacon endpoint over HTTPS. Beacons are batched and buffered for efficiency.
4. **Processed by cluster** -- The cluster (or ActiveGate) receives beacons, validates them, enriches with server-side correlation data, and normalizes fields.
5. **Stored in Grail** -- Processed mobile data is stored in Grail, making it queryable via DQL alongside logs, spans, metrics, and other telemetry.
6. **Analyzed in UI** -- Use Dynatrace dashboards, notebooks, and the mobile app overview to visualize performance, detect regressions, and drill into individual sessions.

<a id="supported-platforms"></a>

## 3. Supported Platforms & SDKs

Dynatrace provides native SDKs for all major mobile platforms and cross-platform frameworks:

| Platform | SDK | Language | Auto-Instrumentation |
|----------|-----|----------|---------------------|
| iOS | Dynatrace iOS Agent | Swift, Objective-C | UIKit (runtime), SwiftUI (build-time `DTSwiftInstrumentor`) |
| Android | Dynatrace Android Agent | Kotlin, Java | Activities, Jetpack Compose (plugin 8.271+) |
| Flutter | dynatrace_flutter_plugin | Dart | Navigation, HTTP |
| React Native | @dynatrace/react-native-plugin | JavaScript/TypeScript | Navigation, Fetch/XHR |
| Cordova, Ionic, Capacitor | @dynatrace/cordova-plugin | JavaScript | WebView-based |
| .NET MAUI | Dynatrace.OneAgent.MAUI | C# | User actions, lifecycle events, web requests |
| Xamarin | Dynatrace.OneAgent.Xamarin -- **end of support May 2025**; migrate to .NET MAUI | C# | Platform views |

### SDK Integration Methods

| Method | Description | Best For |
|--------|-------------|----------|
| **Auto-instrumentation** | SDK automatically captures lifecycle events, network calls, and crashes | Most applications; fastest setup |
| **Manual instrumentation** | Developer explicitly starts/ends actions and reports values | Custom user actions, business events |
| **Hybrid** | Auto-instrumentation + manual calls for custom events | Best of both worlds |

> **Note:** Auto-instrumentation coverage varies by platform and mechanism. UIKit and Android Views are instrumented at runtime/bytecode level; SwiftUI needs the build-time SwiftUI instrumentor (MOBL-02 §5); Jetpack Compose is auto-instrumented by default from Android Gradle plugin 8.271 (MOBL-03 §5).

> <sub>**Sources:** [.NET MAUI (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/cross-platform-frameworks/maui) — the .NET MAUI row's features: *"Supported features Auto-instrumentation User actions Lifecycle events Web requests Crashes"*</sub>

<a id="mobile-entity-types"></a>

## 4. Mobile Entity Types

Dynatrace models mobile monitoring data using specific entity types and data objects:

| Entity Type | DQL Identifier | Description |
|-------------|---------------|-------------|
| Mobile Application | Classic: `dt.entity.mobile_application` — Smartscape: `smartscapeNodes "FRONTEND"` filtered on `frontend.type == "mobile"` | The configured mobile app (iOS, Android, or hybrid) |
| User Action | `user.events` with `characteristics.has_user_action` | Tap, swipe, screen load, or custom action |
| Session | `user.sessions` (one record per session) | User session container linking all actions in a visit |
| Network Request | `user.events` with `characteristics.has_request` | HTTP request initiated by the mobile app |
| Crash | `user.events` with `characteristics.has_crash` (ANR: `characteristics.has_anr`) | Native crash, ANR, or unhandled exception |

> **Note:** Mobile user actions, requests, crashes and ANRs are stored as events in the Grail `user.events` store, and sessions in `user.sessions` -- not as traditional entities, and **not** as business events. On `user.events`, `in(dt.rum.agent.type, {"android", "ios"})` separates mobile from web events; `user.sessions` has no agent-type field, so session queries keep the session grain and select mobile sessions by joining on `dt.rum.session.id` to mobile `user.events` (MOBL-10 §1 explains why). The mobile application entity represents the configured app itself.

> **Correction (09/28/2026).** Earlier revisions of this table said actions, sessions and requests are business events (`bizevents`). That data model does not exist; see MOBL-10 §1 for the mapping and the semantic-dictionary evidence.

> **Correction (07/30/2026).** Earlier revisions of this notebook named the mobile application entity `dt.entity.device_application` in prose. **That entity type does not exist.** Query verification (for example `dtctl verify query`) reports `The entity type dt.entity.device_application wasn't found` — and then still reports the statement valid, so the query runs and returns zero rows, which is indistinguishable from "this environment has no mobile applications". The only `device_application` types that exist are `dt.entity.device_application_method` and `dt.entity.device_application_method_group` (RUM action-level types, not the app). The correct classic type is **`dt.entity.mobile_application`**, which every code cell in this notebook already used — the error was confined to the narrative. Treat a `wasn't found` warning from query verification as a blocking failure, not advice.

### Querying Mobile App Entities

Two surfaces answer this question, and **Smartscape is now the preferred one**. SaaS 1.344 (**staged tenant rollout from 07/29/2026**) migrated the Digital Experience apps — Experience Vitals, Users & Sessions, Error Inspector, Synthetic — so that their queries and filters "primarily use `dt.smartscape.*` entities, instead of `dt.entity.*` and `dt.rum.application.*`". Verify 1.344 has reached your tenant before relying on the UI change; the `FRONTEND` node type itself is queryable via DQL independently of it.

The classic `fetch dt.entity.mobile_application` table still exists, but returns only apps whose lifetime overlaps the query window (*"The lifetime of an entity needs to overlap with the query timeframe for the entity to be included in the query."* — [Querying monitored entities (DT docs)](https://docs.dynatrace.com/latest/operate/setup/querying-monitored-entities)), so it is not a complete inventory. It remains a genuine fallback for tenants awaiting 1.344 and for saved queries still in circulation.

The Smartscape query below lists all configured mobile applications in your environment:

```dql
// List all configured mobile applications
// PREFERRED — Smartscape. Mobile and web applications share the FRONTEND node type;
// frontend.type is the discriminator, so the filter is mandatory for a mobile-only list.
// id_classic carries the MOBILE_APPLICATION-* id, which joins back to unmigrated queries.
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| fields name, id, id_classic, tags
| sort name asc

// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | fields entity.name, id, tags
// | sort entity.name asc
```

<a id="beacon-data-flow"></a>

## 5. Data Flow: Beacon to Grail

![Beacon Data Flow](images/beacon-data-flow.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Stage | Description |
|------|-------|-------------|
| 1 | User Interaction | User taps a button, loads a screen, or triggers a network request |
| 2 | SDK Capture | The Dynatrace SDK captures the action with timing, context, and metadata |
| 3 | Beacon Creation | Captured data is serialized into a compressed beacon payload |
| 4 | Beacon Transmission | Beacon is sent to the Dynatrace beacon endpoint over HTTPS |
| 5 | Processing & Enrichment | Cluster processes the beacon, correlates with server-side data, enriches fields |
| 6 | Grail Storage | Processed data is stored in Grail for querying via DQL |
For environments where SVG doesn't render
-->

### Beacon Lifecycle Details

**Batching:** The SDK does not send a beacon for every individual action. Instead, it batches multiple events into a single beacon payload to reduce network overhead and battery consumption.

**Offline Buffering:** When the device has no network connectivity, the SDK buffers monitoring data locally and sends it once connectivity is restored. The buffer is bounded by the agent, so a long offline period can still lose data — treat the buffer as protection against short gaps (a subway ride, a dead zone), not as a guarantee.

**Compression:** Beacon payloads are compressed before transmission to minimize bandwidth usage, which is especially important for users on metered cellular connections.

**Session Correlation:** Each beacon includes a session ID that links all actions from a single user visit. The cluster uses this to reconstruct the full session timeline.

### Counting Mobile Applications by Name

Use the following query to see a summary of your configured mobile applications:

```dql
// Count mobile applications by name
// PREFERRED — Smartscape. Grouping by name preserves the per-app breakdown; drop the
// filter and group by frontend.type instead to see the mobile-vs-web split in one pass.
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| summarize app_count = count(), by:{name}
| sort app_count desc

// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | summarize app_count = count(), by:{entity.name}
// | sort app_count desc
```

<a id="mobile-vs-web-rum"></a>

## 6. Mobile vs Web RUM

> **Mobile sessions can carry bounce classification.** The semantic dictionary documents `characteristics.is_bounce` (`experimental`) on user sessions, including mobile sessions: sessions from agents older than the minimum version for the current session definition, or with an unknown agent version, are not evaluated and are always `false`. Check your app's shipped agent version, not just the tenant, before comparing bounce rate with web.
>
> <sub>**Sources:** [user-sessions (DT docs, semantic dictionary)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-sessions) — *"Mobile sessions from agents older than the minimum version for the current session definition, or with an unknown agent version, are not evaluated and are always"* `false`. **Dictionary:** `characteristics.is_bounce` (`experimental`), read 12/30/2026.</sub>

Understanding the differences between mobile and web RUM helps you choose the right approach and set correct expectations for each platform:

| Aspect | Mobile RUM | Web RUM |
|--------|-----------|--------|
| **Entity type** | Classic `dt.entity.mobile_application` → Smartscape `FRONTEND` with `frontend.type == "mobile"` | Classic `dt.entity.application` → Smartscape `FRONTEND` with `frontend.type == "web"` |
| **Instrumentation** | Native SDK embedded in app binary | JavaScript tag injected into page |
| **Crash detection** | Native crash, ANR, unhandled exception | JavaScript errors, promise rejections |
| **Network monitoring** | All HTTP/HTTPS calls from the app | XHR, Fetch API calls |
| **Session replay** | Screen recording (visual replay) | DOM replay (HTML reconstruction) |
| **Offline capability** | Beacon buffering (data saved locally) | No (requires active connectivity) |
| **Distribution** | App stores (Apple App Store, Google Play) | Web deployment (CDN, server) |
| **Update cycle** | Users must update the app | Instant (server-side deployment) |
| **Device diversity** | Thousands of device/OS combinations | Browser/OS combinations |
| **Performance factors** | CPU, memory, battery, network type | Browser rendering, network latency |


### The Entity Model Converged (SaaS 1.344)

On the classic surface mobile and web applications were two different entity types. On Smartscape they are **one node type**: `FRONTEND`. The distinguishing field is `frontend.type` (`"mobile"` / `"web"`) — not the node type. There is **no `dt.smartscape.mobile_application`** and no `dt.smartscape.application`; both classic types map onto the single model `dt.smartscape.frontend`, titled *Frontend*.

SaaS 1.344 (**staged tenant rollout from 07/29/2026**) is what promotes this to the primary surface: the Digital Experience apps moved their queries and filters onto `dt.smartscape.*` entities. Verify 1.344 has reached your tenant before depending on that; the node type is already queryable regardless, and the classic entity tables keep working either way.

What this changes in practice:

- **One inventory query covers both platforms.** `smartscapeNodes "FRONTEND" | summarize apps = count(), by:{frontend.type}` returns the mobile/web split in a single pass — no union of two entity tables.
- **Filtering on `frontend.type` is mandatory in mobile-only queries.** Omit it and a "list my mobile apps" query silently includes every web application as well. There is no error to warn you.
- **`frontend.type` is listed in the model's own `fields` array** (Semantic Dictionary, read 11/30/2026), so a dictionary lookup confirms the discriminator before you filter on it.
- **`id_classic` is the migration bridge.** Every `FRONTEND` node carries its classic id (`MOBILE_APPLICATION-*` or `APPLICATION-*`), so half-migrated query sets can be joined during the transition.

### Key Implications

- **Version fragmentation:** Mobile apps have multiple versions in the wild simultaneously. Your DQL queries should account for `app.version` when analyzing performance.
- **Offline data gaps:** Data from a device that was offline arrives late, when it reconnects. Recent time windows can still fill in after you first query them — re-check before treating a dip in the last hour as real.
- **Platform-specific issues:** iOS and Android have different crash signatures, lifecycle events, and performance characteristics. Analyze them separately when troubleshooting.

<a id="getting-started-checklist"></a>

## 7. Getting Started Checklist

Follow these steps to set up mobile monitoring for your application:

1. **Create a mobile frontend** -- create the frontend in **Experience Vitals** with the Frontend creation wizard. A frontend already monitored with RUM Classic needs **RUM** turned on in its **Settings > Enablement and cost control**, and RUM needs OneAgent for Android or iOS 8.329+ (user actions 8.343+). The Grail `user.events` / `user.sessions` queries throughout this series read the data RUM sends; MOBL-02 / MOBL-03 have the step-by-step.

2. **Integrate the SDK** -- Add the Dynatrace mobile SDK to your app's build system (Swift Package Manager for iOS, Gradle for Android, npm for React Native, pub (`pubspec.yaml`) for Flutter). Follow the platform-specific setup guide.

3. **Configure the app ID and beacon URL** -- Set the application ID and beacon endpoint URL provided by Dynatrace in your SDK configuration file.

4. **Build and test** -- Build the app with the SDK integrated, launch it on a test device, and verify that sessions appear in the Dynatrace UI within a few minutes.

5. **Verify data in Grail** -- Use DQL to confirm that mobile telemetry is flowing into Grail. Run the entity query below to check your app appears.

6. **Configure user action naming rules** -- Customize how user actions are named in Dynatrace to make them meaningful for your team (e.g., "Tap on Checkout" instead of generic "Touch on Button").

7. **Set up crash symbolication** -- Upload dSYM files (iOS) or ProGuard/R8 mapping files (Android) so that crash stack traces show human-readable class and method names.

8. **Enable session replay (optional)** -- Turn on mobile session replay to capture visual recordings of user sessions for debugging UI issues.

9. **Define custom actions (optional)** -- Use the SDK API to report custom user actions and business events that are specific to your app's workflow.

10. **Create dashboards and alerts** -- Build dashboards for crash rate, app launch time, and network errors. For alerting, use **custom alerts** (Settings, SaaS 1.344+) for detection and **Workflows** for notification routing, rather than classic alerting profiles. The [upgrade guide (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-best-practices/stage-09-team-based-global-alerting) says: *"For each classic alerting profile, translate the filter logic (management zone filters, severity thresholds, and tag-based rules) into equivalent workflow trigger conditions."* See ALERT-01 for the target architecture and MOBL-11 §5 for a mobile crash-rate alert.
> <sub>**Sources:** [enable-rum-for-android-frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/enable-rum-for-android-frontends) — *"The OneAgent for Mobile version is OneAgent for Android version 8.329+."* and *"user actions require OneAgent for Android version 8.343+"*; [enable-rum-for-ios-frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/enable-rum-for-ios-frontends) — *"The OneAgent for Mobile version is OneAgent for iOS version 8.329+."* and *"user actions require OneAgent for iOS version 8.343+"*</sub>

### Verify Your Mobile App Configuration

Run this query to confirm your mobile applications are configured and visible in Dynatrace:

```dql
// Mobile app inventory overview
// PREFERRED — Smartscape
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| fields name, id, id_classic, lifetime, tags
| sort name asc
| limit 20

// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | fields entity.name, id, lifetime, tags
// | sort entity.name asc
// | limit 20
```

---

## Summary

In this notebook, you learned:

- **What mobile RUM is** and the key metrics it captures (app launch time, crash rate, user actions per session, network error rate)
- **Mobile monitoring architecture** -- how the SDK, beacon endpoint, cluster, and Grail work together
- **Supported platforms** -- iOS, Android, Flutter, React Native, Cordova, and .NET MAUI (Xamarin is past end of support)
- **Mobile entity types** -- the `FRONTEND` Smartscape node filtered on `frontend.type == "mobile"` (preferred), or classic `dt.entity.mobile_application` (lists only apps active in the query window, not a complete inventory) -- **never** `dt.entity.device_application`, which does not exist -- plus `user.events` / `user.sessions` for actions, sessions, requests, and crashes
- **Why mobile and web share one node type** -- Smartscape collapsed both classic application entities into `FRONTEND`, discriminated by `frontend.type`, with `id_classic` bridging back to classic ids
- **Beacon data flow** -- batching, offline buffering, compression, and session correlation
- **Mobile vs Web RUM differences** -- entity types, instrumentation methods, offline capability, and platform-specific considerations
- **Getting started steps** -- from SDK integration through dashboard creation

---

## Next Steps

Continue to **MOBL-02: iOS SDK Setup (Swift & SwiftUI)** to learn:
- Creating a mobile app configuration and installing the iOS SDK (Swift Package Manager)
- Configuring `Info.plist` for auto-start and crash reporting
- UIKit auto-instrumentation and SwiftUI instrumentation with `DTSwiftInstrumentor`
- Verifying data flow with DQL

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
