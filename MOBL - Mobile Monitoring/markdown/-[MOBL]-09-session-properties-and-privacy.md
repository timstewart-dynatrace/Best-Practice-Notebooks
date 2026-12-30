# MOBL-09: Session Properties & Data Privacy

> **Series:** MOBL — Mobile Monitoring | **Notebook:** 9 of 12 | **Created:** February 2026 | **Last Updated:** 12/30/2026

## Overview

This notebook covers how to enrich mobile sessions with custom session properties, implement user tagging for session identification, configure data collection levels to control what telemetry the SDK captures, and ensure compliance with GDPR and CCPA privacy regulations. Session properties and privacy controls are two sides of the same coin -- properties make your data actionable, while privacy controls ensure you collect only what you're permitted to.

---

## Table of Contents

1. [Custom Session Properties](#custom-session-properties)
2. [User Tagging](#user-tagging)
3. [Data Collection Levels](#data-collection-levels)
4. [Opt-In Mode](#opt-in-mode)
5. [Privacy Compliance (GDPR/CCPA)](#privacy-compliance)
6. [Querying with Session Properties](#querying-session-properties)
7. [Data Retention](#data-retention)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **Permissions** | `storage:user.sessions:read`, `storage:user.events:read`, `storage:buckets:read`; `user.identifier` is in the sensitive fieldset `builtin-sensitive-user-events-and-sessions`, so reading user tags also needs a grant for that fieldset |
| **Mobile App** | At least one mobile app with Dynatrace SDK integrated |
| **SDK Version** | iOS Agent 8.x+ or Android Agent 8.x+ |
| **Prior Knowledge** | Basic understanding of GDPR/CCPA privacy regulations |
| **Recommended** | Complete MOBL-01 through MOBL-08 first |

<a id="custom-session-properties"></a>

## 1. Custom Session Properties

![Session Properties Architecture](images/session-properties-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Description |
|-----------|-------------|
| Mobile SDK (New RUM) | Sends session properties with sendSessionPropertyEvent() and `session_properties.` keys; these reach Grail |
| Mobile SDK (RUM Classic) | Reports values on a user action with reportValue(); they become user action or session properties once defined in the app settings, and the `session_properties.*` query does not read them |
| Session Context | Properties are attached to the user session and sent with beacons |
| Server-Side Rules | Additional properties can be extracted from request attributes |
| Grail Storage | Properties are stored alongside session data for DQL querying |
| Dynatrace UI | Filter and segment sessions by property values in dashboards |
For environments where SVG doesn't render
-->

**Session properties** are custom key-value pairs attached to a user session. They enrich your mobile telemetry with business context that Dynatrace cannot automatically detect -- subscription tier, A/B test variant, feature flags, cart value, or any other app-specific attribute.

### Property Types

**RUM Classic `reportValue` types:**

| Type | Description | Example |
|------|-------------|---------|
| **String** | Text values | `"subscription_tier" = "premium"` |
| **Int / Long** | Integer values | `"items_in_cart" = 5` |
| **Double** | Decimal values | `"cart_value" = 149.99` |

The Android SDK documents `int`, `long`, `double` and `string` values; report a date as a string or an epoch number.

**New RUM event and session properties** also accept Boolean: *"Property values must be of a primitive type: String, Int, Long, Double, or Boolean."*

> <sub>**Sources:** [Event and session properties (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/additional-configuration/event-and-session-properties) — *"Property values must be of a primitive type: String, Int, Long, Double, or Boolean."*</sub>

### Setting Properties from the SDK

> **Latest RUM (Experience Vitals frontends): allow each property first.** *"To prevent unconfigured properties from being dropped during ingest, you must allow each property."* **Experience Vitals > Overview > Mobile** → frontend → **Settings** → **Capture properties** → **Allowed API-reported properties** → **New property**. *"You can allow up to 200 API-reported properties per frontend."*

> **New RUM experience:** action-scoped `reportValue` is RUM Classic only (Android API reference). Send session properties with `Dynatrace.sendSessionPropertyEvent(...)`. Each key needs the `session_properties.` prefix and must be allowed in Dynatrace first. The samples below are the RUM Classic calls.
>
> <sub>**Sources:** [DTXAction (Android Javadoc)](https://docs.dynatrace.com/javadoc/oneagent/android/agent/com/dynatrace/android/agent/DTXAction.html) — *"Note: This feature is only supported for RUM Classic."*; [User and session — Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/09-user-and-session) — *"Before you can send session properties from your application, you must first allow each property key in Dynatrace."*; [User and session — iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/09-user-and-session) — *"Keys must be prefixed with session_properties."*</sub>

Properties can be reported at any point during a session, and are sent with the next beacon.

Values are reported **on a user action** -- *"The reported values must be part of a user action"* -- and are then converted into user action and session properties in the Dynatrace UI. There is no static `reportValue`.

**iOS (Swift):**

```swift
// iOS -- report values on an open action
Dynatrace.identifyUser("usr_a1b2c3d4")
let action = DTXAction.enter(withName: "Load account")
action?.reportValue(withName: "subscription_tier", stringValue: "premium")
action?.reportValue(withName: "cart_value", doubleValue: 149.99)
action?.leave()
```

**Android (Kotlin):**

```kotlin
// Android -- report values on an open action
Dynatrace.identifyUser("usr_a1b2c3d4")
val action = Dynatrace.enterAction("Load account")
action.reportValue("subscription_tier", "premium")
action.reportValue("cart_value", 149.99)
action.leaveAction()
```

> **Correction (09/28/2026).** Earlier revisions called `DTXAction.reportValue(...)` / `Dynatrace.reportValue(...)` statically. Both SDKs report values on an action instance.

> <sub>**Sources:** [OneAgent SDK for Android (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-oneagent-sdk/oneagent-sdk-for-android) — *"The reported values must be part of a user action."*, [OneAgent SDK for iOS (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-ios-app/oneagent-sdk-for-ios), [Event and session properties (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/additional-configuration/event-and-session-properties) — *"To prevent unconfigured properties from being dropped during ingest, you must allow each property."*, *"You can allow up to 200 API-reported properties per frontend."*</sub>

### Where Mobile Properties Come From

In the New RUM Experience, properties land in two namespaces on Grail: **event properties** (`event_properties.*` on `user.events`) and **session properties** (`session_properties.*` on `user.sessions`). For a mobile frontend there are three ways to get them:

| Method | Scope | Mobile? |
|--------|-------|---------|
| **Reported via the RUM APIs** (from your app code) | Event and session properties | Yes |
| **Enriched in OpenPipeline** (aggregated from event properties at ingest) | Session properties | Yes |
| **Config-less via the API** *(Preview)* | Event and session properties | Yes |
| Captured by rules set in the Dynatrace web UI (extracted from a web page) | Event properties | **Web frontends only** |

So mobile properties always start in your code. CSS selectors and JavaScript variables are web capture methods — for a hybrid app they apply to the web content, which is monitored as web RUM. In RUM Classic, values reported with `reportValue()` become properties once they are defined in the mobile app's **Session and user action properties** settings.

> <sub>**Sources:** [RUM data model (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/concepts/data-model) — *"Event properties apply to individual user events and are stored in the event_properties namespace. Session properties are aggregated across user sessions and stored in the session_properties namespace."*; method table: rule capture is *"Extracted from a web page, without any code changes required."* (web frontends only); API reporting is *"Sent from your frontend through the RUM APIs."* (web and mobile frontends).</sub>

### Best Practices for Session Properties

| Practice | Reason |
|----------|--------|
| Use descriptive, consistent key names | Makes DQL queries readable and maintainable |
| Set properties early in the session | Ensures they are available for all subsequent actions |
| Keep the property set small and deliberate | Every property is data you send, store and must justify under data minimization |
| Keep PII out of property values | A property is stored as sent — treat it like any other field you would have to delete on request |
| Use enum-like values for strings | Facilitates aggregation (e.g., `"tier" = "free"` vs `"tier" = "Free Trial Account"`) |

<a id="user-tagging"></a>

## 2. User Tagging

User tagging associates a mobile session with a specific user identity. This enables you to track individual user journeys across sessions, correlate mobile issues with support tickets, and analyze per-user performance.

### How User Tagging Works

The `identifyUser()` SDK call sets the user tag for the current session. Once set, the tag persists for the duration of the session and appears in all related telemetry. The tag is not stored: call `identifyUser()` in every new session, including after the app restarts and after `applyUserPrivacyOptions`, which starts a new session. Sessions split by idle or duration timeout are re-tagged automatically. In Grail it is the `user.identifier` field on `user.sessions`, which belongs to the sensitive fieldset `builtin-sensitive-user-events-and-sessions` and is hidden unless that fieldset is granted.

**iOS (Swift):**

```swift
// Tag the session after user login
Dynatrace.identifyUser("user-id-12345")
```

**Android (Kotlin):**

```kotlin
// Tag the session after user login
Dynatrace.identifyUser("user-id-12345")
```

### Privacy-Aware User Tagging

User tagging requires careful consideration of privacy:

| Approach | Example | Privacy Level |
|----------|---------|---------------|
| **Opaque ID** (recommended) | `"usr_a1b2c3d4"` | High -- no PII exposed |
| **Hashed email** | `sha256("user@example.com")` | Medium -- reversible with rainbow tables |
| **Email address** | `"user@example.com"` | Low -- contains PII, not recommended |
| **Internal user ID** | `"12345"` | High -- meaningless without backend lookup |

> **Important:** Avoid using email addresses, phone numbers, or full names as user tags. Use opaque identifiers that can be correlated with user records on the backend but do not expose personally identifiable information (PII) in Dynatrace.

### Clearing the User Tag

When a user logs out, clear the user tag to prevent subsequent anonymous sessions from being attributed to the previous user:

```swift
// iOS -- clear user identity on logout
Dynatrace.identifyUser(nil)
```

```kotlin
// Android -- clear user identity on logout
Dynatrace.identifyUser(null)
```

> <sub>**Sources:** [User and session — iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/09-user-and-session) — *"To remove the user tag (for example, on logout), pass nil or an empty string"*, *"Not persisted—the user tag is not stored. You must call identifyUser() for every new session."*, *"When the user closes the app or when privacy settings change, sessions are not automatically re-tagged."*, *"when a session splits due to idle or duration timeout, the subsequent session is automatically re-tagged with the same user identifier."*; [Privacy and data collection — iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/04-privacy-and-data-collection) — *"When you apply new privacy options, a new session is created"*; [User and session — Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/09-user-and-session) — *"To remove the user tag (for example, on logout), pass null or an empty string"*</sub>

<a id="data-collection-levels"></a>

## 3. Data Collection Levels

![Data Privacy Collection Levels](images/data-privacy-collection-levels.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Level | New RUM experience | RUM Classic |
|-------|--------------------|-------------|
| Off | No data is sent | One "Loading <App>" event with device metadata |
| Performance | Same data as User Behavior, identifiers randomized | Monitoring data only, no personal data, identifiers randomized |
| User Behavior | Same data as Performance, identifiers not randomized | Personal data, user tags and session properties |
For environments where SVG doesn't render
-->

Dynatrace provides three **data collection levels** that control how much telemetry the mobile SDK captures. This is the primary mechanism for implementing privacy controls at the SDK level.

**What a level means depends on the RUM experience.** Write your consent text for the experience your app reports to. On New RUM, choosing Performance does not reduce the captured data; it randomizes the identifiers.

**New RUM experience** (`user.events` / `user.sessions`):

| Level | What is sent |
|-------|--------------|
| **Off** | No data |
| **Performance** | The same data as User Behavior, with session identifiers randomized on every launch |
| **User Behavior** | The same data as Performance, with identifiers not randomized, so returning users are recognized |

> <sub>**Sources:** [Configure data privacy settings for mobile frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/configure-data-privacy-settings-for-mobile-frontends) — *"No data is sent to Dynatrace."*, *"In RUM, this level captures the same data as User behavior, with identifiers remaining randomized."*, *"Note that currently there is no difference between the Performance and User behavior data collection levels for events."*</sub>

**RUM Classic:**

| Level | Description | Data Captured |
|-------|-------------|---------------|
| **Off** | Single monitoring event only | One "Loading <App>" event with device metadata (the IP address travels with the HTTP request); identifiers randomized on every launch. Business events are still sent unless your app checks the level before calling `sendBizEvent` |
| **Performance** | Anonymous performance data | Crashes, actions, network timings (no user info) |
| **User Behavior** | Full RUM with user identification | Actions, sessions, user tags, properties, session replay |

### Setting the Data Collection Level

**iOS (Swift):**

```swift
// iOS -- configure data collection level and crash reporting
let privacyConfig = Dynatrace.userPrivacyOptions()
privacyConfig.dataCollectionLevel = .userBehavior
privacyConfig.crashReportingOptedIn = true
privacyConfig.crashReplayOptedIn = true // Session Replay on crashes
Dynatrace.applyUserPrivacyOptions(privacyConfig) { (successful) in }
```

**Android (Kotlin):**

```kotlin
// Android -- configure data collection level and crash reporting
Dynatrace.applyUserPrivacyOptions(
    UserPrivacyOptions.builder()
        .withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)
        .withCrashReportingOptedIn(true)
        .withCrashReplayOptedIn(true) // Session Replay on crashes
        .build()
)
```

OneAgent **persists** these preferences and applies them again when the app restarts, and starts a new session whenever they change.

> <sub>**Sources:** [OneAgent SDK for iOS (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-ios-app/oneagent-sdk-for-ios) — *"OneAgent persists the data privacy preferences and automatically applies them when the application is restarted."*, [OneAgent SDK for Android (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-oneagent-sdk/oneagent-sdk-for-android).</sub>

### What Each Level Controls (RUM Classic)

| Feature | Off | Performance | User Behavior |
|---------|-----|-------------|---------------|
| User actions | No | Yes (anonymous) | Yes (with user context) |
| Network requests | No | Yes (anonymous) | Yes (with correlation) |
| Crash reporting | No | Only if opted in | Only if opted in |
| User tagging | No | No | Yes |
| Session properties | No | No | Yes |
| Session replay | No | No | Yes (if enabled) |
| Device context | Device metadata in a single event | Yes | Yes |

> **Note:** Crash reporting has its own opt-in flag (`crashReportingOptedIn`) that is separate from the level. Set it to `false` as well when a user declines or withdraws consent; don't rely on Off alone to stop crash reports.

> <sub>**Sources:** [Configure RUM privacy for mobile (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/configure/configure-rum-privacy-mobile) — Off: *"No personal data but device metadata is sent in a single event; all identifiers are randomized on every launch."*; *"Business events are sent even when data collection is set to Off. To prevent sending business events in this case, check the data collection level before calling sendBizEvent and only send when the level is Performance or User behavior."*; [Privacy and data collection — iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/04-privacy-and-data-collection) — *"Crash reports and ANRs will be sent only if crash reporting is opted in, regardless of the data collection level."*</sub>

<a id="opt-in-mode"></a>

## 4. Opt-In Mode

**Opt-in mode** means OneAgent starts with the `OFF` data collection level and waits for the user to explicitly consent before collecting data. In community practice, it is the usual basis for consent-before-collection under the EU GDPR — confirm the legal position with your privacy counsel.

### How Opt-In Mode Works

1. **Enable opt-in mode** -- New RUM experience: in **Experience Vitals > Overview > Mobile**, select the frontend, then **Settings** tab > **Data privacy** > **Enable user opt-in mode**. RUM Classic: in the mobile app's settings, select **General > Data privacy** and turn on **Enable user opt-in mode**. Then add the `DTXUserOptIn` key (set to `true`) to `Info.plist` on iOS, or set `userOptIn(true)` in the Dynatrace Android Gradle plugin configuration (MOBL-03 §3). OneAgent starts at the Off level until preferences are applied. On New RUM, Off sends no data; on RUM Classic it sends a single "Loading <App>" event with device metadata. If no data at all may be transmitted before consent, the docs say to *"turn off the OneAgent for Mobile auto-start and start it manually after consent is given"*.
2. **Consent dialog shown** -- The app displays a privacy consent dialog explaining what data will be collected and why.
3. **User grants consent** -- The app calls `applyUserPrivacyOptions` with the level the user agreed to.
4. **User declines** -- The app does nothing (or applies `OFF` explicitly); the app functions normally without monitoring.

### iOS

```xml
<!-- Info.plist -->
<key>DTXUserOptIn</key>
<true/>
```

```swift
// After the user grants consent:
func userGrantedConsent() {
    let privacyConfig = Dynatrace.userPrivacyOptions()
    privacyConfig.dataCollectionLevel = .userBehavior
    privacyConfig.crashReportingOptedIn = true
    Dynatrace.applyUserPrivacyOptions(privacyConfig) { (successful) in }
}
```

### Android

```kotlin
// build.gradle.kts (top-level) -- opt-in mode
configure<com.dynatrace.tools.android.dsl.DynatraceExtension> {
    configurations {
        create("sampleConfig") {
            userOptIn(true)
        }
    }
}
```

```kotlin
// After the user grants consent:
fun userGrantedConsent() {
    Dynatrace.applyUserPrivacyOptions(
        UserPrivacyOptions.builder()
            .withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)
            .withCrashReportingOptedIn(true)
            .build()
    )
}
```

### Persisting Consent

OneAgent **persists** the privacy preferences you apply and re-applies them on the next app start, so you do not have to call `applyUserPrivacyOptions` on every launch. Your app is still responsible for:

- Showing the consent dialog only when no choice has been made yet
- Providing a way for the user to change their consent in app settings, which calls `applyUserPrivacyOptions` again
- Recording consent for your own compliance records

> **Correction (09/28/2026).** Earlier revisions presented disabling auto-start and calling a startup method as the opt-in mechanism, created privacy options with `DTXUserPrivacyOptions()`, and said the SDK does not persist consent. The standard opt-in mechanism is the `DTXUserOptIn` key / `userOptIn` property plus `applyUserPrivacyOptions`, and OneAgent persists the preferences. Disabling auto-start and starting OneAgent manually is documented for when no data at all may be sent before consent (step 1).

> <sub>**Sources:** [OneAgent SDK for iOS (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-ios-app/oneagent-sdk-for-ios) — *"To activate the user opt-in mode, add the DTXUserOptIn configuration key to your app's Info.plist file"*, [Adjust OneAgent configuration (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/adjust-oneagent-configuration) — *"To activate the user opt-in mode (when you use the automatic OneAgent startup ), enable the userOptIn property."*, [Configure data privacy for mobile (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/configure/configure-rum-privacy-mobile) — *"From the application settings, select General > Data privacy. Turn on Enable user opt-in mode."*, *"The following steps describe the standard workflow for setting up the user opt-in mode"*, *"Only a single monitoring event is sent"*, *"turn off the OneAgent for Mobile auto-start and start it manually after consent is given"*, [Configure data privacy settings for mobile frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/configure-data-privacy-settings-for-mobile-frontends) — *"On the Settings tab, select Data privacy."*, *"No data is sent to Dynatrace."*</sub>

<a id="privacy-compliance"></a>

## 5. Privacy Compliance (GDPR/CCPA)

When implementing mobile monitoring, you must comply with applicable privacy regulations. The two most common are GDPR (European Union) and CCPA (California, United States).

### Regulation Requirements & Dynatrace Features

| Regulation | Requirement | Dynatrace Feature |
|------------|-------------|-------------------|
| GDPR | Consent before collection | Opt-in mode (`DTXUserOptIn` / `userOptIn`) |
| GDPR | Right to erasure (Art. 17) | Grail record deletion for RUM data; Sensitive Data Center deletion request for personal data in logs |
| GDPR | Data minimization (Art. 5) | Data collection levels (Off / Performance / User Behavior) |
| GDPR | Purpose limitation | Configurable session properties (collect only what's needed) |
| CCPA | Right to opt out | Privacy options API (`applyUserPrivacyOptions`) |
| CCPA | Data disclosure | Session export via DQL and Grail APIs |
| CCPA | Right to delete | Grail record deletion for RUM data; Sensitive Data Center deletion request for personal data in logs |

### GDPR Implementation Checklist

1. **Implement opt-in mode** -- SDK must not collect data before consent
2. **Display clear consent dialog** -- Explain what data is collected and why, using plain language
3. **Provide granular consent options** -- Allow users to consent to performance monitoring separately from user behavior tracking
4. **Support consent withdrawal** -- Users must be able to revoke consent at any time (set collection level to "Off")
5. **Implement data deletion** -- Use Grail record deletion for RUM data (`user.events`, `user.sessions`, `user.replays`), and a Sensitive Data Center deletion request for personal data in logs, when users exercise their right to erasure
6. **Document data processing** -- Maintain records of processing activities (Art. 30)
7. **Avoid storing PII in session properties** -- Use opaque user IDs, not email addresses or names

### CCPA Implementation Checklist

1. **Add "Do Not Sell" option** -- Provide a mechanism to opt out of data sharing
2. **Disclose data collection in privacy policy** -- List categories of data collected by the mobile SDK
3. **Support data access requests** -- Be able to export a user's session data via DQL
4. **Support data deletion requests** -- Use Grail record deletion for RUM data, and a Sensitive Data Center deletion request for personal data in logs
5. **Do not discriminate** -- Users who opt out should receive the same app experience

### Deleting a User's Data

Dynatrace documents two routes for erasure requests:

1. **Sensitive Data Center deletion request** (UI) -- the built-in deletion request workflow searches for, reviews and removes personal data associated with specific users, tracks each request on the **Requests** tab, and keeps an audit trail of every step. Its documented procedure scopes the request to log buckets (the *Log bucket scope* step), so for RUM data in `user.events`, `user.sessions` and `user.replays` use route 2.
2. **Grail record deletion** (API) -- deletes records selected by a DQL condition. It covers `user.events`, `user.sessions` and `user.replays` among other tables; Sensitive Data Center uses this API underneath.

Identify the user's records first, for example by `user.identifier` (the user tag set with `identifyUser()`), then submit the request through one of the two routes.

> **Warning:** Record deletion is final and cannot be undone. Ensure you have proper authorization and audit logging before processing deletion requests.

> **Correction (09/28/2026).** Earlier revisions showed a `POST /api/v2/data-privacy/deletion` call with `dataTypes: ["RUM"]`. That endpoint is not documented, so an erasure procedure built on it would fail.

> <sub>**Sources:** [Delete personal data in Sensitive Data Center (DT docs)](https://docs.dynatrace.com/latest/administer/data-privacy/sensitive-data-center/delete-personal-data) — *"The built-in deletion request workflow makes it straightforward to search for, review, and remove personal data associated with specific users."* and *"In the Log bucket scope step, select All log buckets, or select Selected log buckets and choose the buckets that contain the data."*, [Record deletion in Grail via API (DT docs)](https://docs.dynatrace.com/latest/operate/record-deletion-in-grail) — *"Record deletion is final and can't be undone."* and *"Sensitive Data Center utilizes the record deletion API and provides a user-friendly interface on top of it."* **Derived:** route 2 for `user.*` tables combines the SDC log-bucket step with the record-deletion table list, which includes `user.events`, `user.sessions` and `user.replays`.</sub>

<a id="querying-session-properties"></a>

## 6. Querying with Session Properties

Session properties, geolocation, device metadata, and operating system information are available in Grail and can be queried using DQL. `user.sessions` holds one record per session, so `count()` is a session count; `geo.country.iso_code`, `device.manufacturer`, `device.model.identifier`, `os.name`, `os.version` and `app.short_version` are session fields. The following queries demonstrate how to segment mobile sessions by various dimensions.

### Sessions by Country (Geolocation)

```dql
// Sessions by country (geolocation) -- one user.sessions record per session
fetch user.sessions, from:-24h
| join [fetch user.events, from:-24h | filter in(dt.rum.agent.type, {"android", "ios"}) | summarize n = count(), by:{dt.rum.session.id}], on:{dt.rum.session.id}, fields:{n}
| summarize session_count = count(), by:{geo.country.iso_code}
| sort session_count desc
| limit 20
```

### Sessions by Device Manufacturer

```dql
// Sessions by device manufacturer
fetch user.sessions, from:-24h
| join [fetch user.events, from:-24h | filter in(dt.rum.agent.type, {"android", "ios"}) | summarize n = count(), by:{dt.rum.session.id}], on:{dt.rum.session.id}, fields:{n}
| filter isNotNull(device.manufacturer)
| summarize session_count = count(), by:{device.manufacturer}
| sort session_count desc
| limit 15
```

### Sessions by Operating System

```dql
// Sessions by operating system
fetch user.sessions, from:-24h
| join [fetch user.events, from:-24h | filter in(dt.rum.agent.type, {"android", "ios"}) | summarize n = count(), by:{dt.rum.session.id}], on:{dt.rum.session.id}, fields:{n}
| summarize session_count = count(), by:{os.name, os.version}
| sort session_count desc
| limit 20
```

### Sessions by App Version

```dql
// Sessions by app version
fetch user.sessions, from:-24h
| join [fetch user.events, from:-24h | filter in(dt.rum.agent.type, {"android", "ios"}) | summarize n = count(), by:{dt.rum.session.id}], on:{dt.rum.session.id}, fields:{n}
| filter isNotNull(app.short_version)
| summarize session_count = count(), by:{app.short_version, os.name}
| sort session_count desc
| limit 20
```

<a id="data-retention"></a>

## 7. Data Retention

Dynatrace Grail stores mobile RUM data in built-in buckets by default. Understanding data retention is critical for both performance analysis and privacy compliance.

### Default Retention Periods

| Data Type | Default Retention | Configurable |
|-----------|-------------------|-------------|
| User events and sessions (`user.events`, `user.sessions` — actions, crashes, errors, requests) | 35 days | Built-in bucket: no; preview / custom buckets: see § 7 |
| Mobile session replay (`default_mobile_user_replays`) | 35 days | Built-in bucket: no; preview / custom buckets: see § 7 |
| Business events your app sends (`bizevents`) | 35 days | Yes, per bucket |
| Metrics (aggregated performance data, `default_metrics`) | 15 months | Longer retention depends on your subscription (ORGNZ series) |
| Entities (mobile app configurations) | Lifetime of entity | N/A |

### RUM Retention Today

Mobile RUM data lands in built-in buckets (`default_user_events`, `default_user_sessions`, `default_mobile_user_replays`) with 35-day retention, and built-in buckets can't be modified ([Organize data (DT docs)](https://docs.dynatrace.com/latest/operate/setup)). Extending their retention is in preview: *"You can extend the bucket retention period after you join the preview program"*. The [RUM permissions (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/permissions) page also describes user events and sessions stored in custom buckets, and [Manage buckets for RUM (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/analyze-and-alert/manage-rum-buckets) describes how to *"create custom buckets and assign relevant RUM data to them"*. That page is the specific one: *"Custom buckets for RUM are configured the same way as for other Grail data"*, and you *"choose user.sessions or user.events as the Bucket table type"*. Setting their retention is the preview part: *"To be able to set Retention period (in days), join the Extended retention for RUM and Synthetic preview"*.

A dedicated bucket applies to data you can route, such as business events your app sends:

1. **Create a dedicated bucket** -- Create a Grail bucket for those business events with the desired retention period
2. **Configure OpenPipeline** -- Route the business events to the dedicated bucket using OpenPipeline processing rules

### Privacy Implications of Retention

| Consideration | Recommendation |
|---------------|----------------|
| **GDPR data minimization** | Set the shortest retention that meets business needs where retention is configurable (business events); for RUM data, minimize what the SDK captures |
| **Right to erasure** | Use Grail record deletion for RUM data (and a Sensitive Data Center deletion request for personal data in logs) for individual user requests; do not rely solely on retention expiry |
| **Regulatory audit** | Ensure retention periods are documented in your data processing records |
| **Cross-border data** | Verify that Grail storage regions comply with data residency requirements |
| **Session replay** | Replay retention is 35 days by default in a built-in bucket, so limit what is captured instead — masking and replay sampling (MOBL-08) |

> <sub>**Sources:** [Organize data (DT docs)](https://docs.dynatrace.com/latest/operate/setup) — built-in bucket table: `default_metrics` metrics 15 months; `default_user_events`, `default_user_sessions`, `default_mobile_user_replays` 35 days; *"You can extend the bucket retention period after you join the preview program"*; *"you can create custom buckets for events, security events, bizevents, logs, spans and metrics"*. [RUM permissions (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/permissions) — *"suppose you want to allow specific users to query user events and sessions stored in custom buckets"*. [Manage buckets for RUM (DT docs)](https://docs.dynatrace.com/latest/observe/digital-experience/analyze-and-alert/manage-rum-buckets) — *"Create custom buckets and assign relevant RUM data to them."*</sub>

---

## Summary

In this notebook, you learned:

- **Custom session properties** -- how to enrich mobile sessions with key-value pairs using `reportValue()` on a user action (RUM Classic) or `sendSessionPropertyEvent` (New RUM experience)
- **User tagging** -- how `identifyUser()` associates sessions with a user identity, and why opaque IDs are preferred over PII
- **Data collection levels** -- the three levels (Off, Performance, User Behavior) and what each one sends on New RUM and on RUM Classic
- **Opt-in mode** -- how `DTXUserOptIn` / `userOptIn` keeps OneAgent from collecting until the app applies the user's consent
- **GDPR and CCPA compliance** -- regulation requirements mapped to Dynatrace features, including Sensitive Data Center deletion requests and Grail record deletion
- **Querying session properties** -- DQL patterns for segmenting sessions by country, device, OS, and app version
- **Data retention** -- built-in 35-day RUM buckets (extension in preview) and their privacy implications

---

## Next Steps

Continue to **MOBL-10: DQL for Mobile Analytics** to learn:
- The mobile data model in Grail (`user.events`, `user.sessions`, Smartscape `FRONTEND`)
- Engagement, crash and app-start analysis queries (network queries: MOBL-07)
- Device, OS, geography and release segmentation

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
