# MOBL-02: iOS SDK Setup (Swift & SwiftUI)

> **Series:** MOBL — Mobile Monitoring | **Notebook:** 2 of 12 | **Created:** February 2026 | **Last Updated:** 12/22/2026

## Overview

This notebook walks through setting up the **Dynatrace Mobile RUM SDK** for iOS applications using **Swift Package Manager (SPM)**. You will learn how to create a mobile app configuration in Dynatrace, install and configure the SDK, instrument both UIKit and SwiftUI views, and verify that session and action data is flowing into your Dynatrace environment.

The Dynatrace iOS SDK provides:
- **Automatic user-action detection** for UIKit view controllers, navigation, and network requests
- **Crash reporting** with symbolicated stack traces
- **SwiftUI instrumentation** at build time by the Dynatrace SwiftUI instrumentor (`DTSwiftInstrumentor`)
- **Manual action and event APIs** for custom business logic

---

## Table of Contents

1. [Creating a Mobile App in Dynatrace](#creating-mobile-app)
2. [Installing the SDK](#installing-sdk)
3. [Configuring Info.plist](#configuring-plist)
4. [Auto-Instrumentation (UIKit)](#auto-instrumentation-uikit)
5. [SwiftUI Integration](#swiftui-integration)
6. [Manual Startup Configuration](#manual-startup)
7. [Verifying Data in Dynatrace](#verifying-data)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Xcode** | 16.0 or later |
| **iOS Deployment Target** | iOS 15.0 or later (tvOS 15.0+). From April 2027 Dynatrace stops supporting iOS 15 and 16; the minimum becomes iOS 17 |
| **Dynatrace Environment** | SaaS with Grail, with a mobile frontend created in Experience Vitals (RUM Classic frontends: RUM turned on for the frontend; Section 1) |
| **Mobile App Configuration** | A mobile app created in Dynatrace (or you will create one in Section 1) |
| **Language** | Swift, with the toolchain of Xcode 16.0 or later (the docs state no separate Swift minimum) |
| **Build Mac (from April 2027)** | Apple Silicon: *"In April 2027, the SDK will switch to Xcode 27. This removes x86_64 (Intel) support for the Swift instrumentor (DTSwiftInstrumentor) and the symbol extractor (DSSClient)."* |
| **Permissions** | `storage:user.events:read`, `storage:user.sessions:read` (mobile RUM on Grail), `storage:buckets:read`, `storage:smartscape:read` (app inventory) |

> <sub>**Sources:** [Initial setup for iOS frontends (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-01-initial-setup) — *"iOS 15.0+ tvOS 15.0+ Xcode 16.0+"*, *"Starting April 2027 Dynatrace will stop supporting iOS 15 and iOS 16."*; [Instrument SwiftUI controls (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/instrumentation/instrument-swiftui-controls) — *"Only Apple Silicon (arm64) will be supported from that point on."*</sub>

<a id="creating-mobile-app"></a>

## 1. Creating a Mobile App in Dynatrace

Before integrating the SDK into your iOS project, you need to create a **mobile application configuration** in Dynatrace. This generates two critical values:

- **Application ID** (`DTXApplicationID`) -- uniquely identifies your app in Dynatrace
- **Beacon URL** (`DTXBeaconURL`) -- the endpoint where the SDK sends telemetry data

### Steps

1. **Create the frontend:** open **Experience Vitals**, select **Add Frontend**, and follow the Frontend creation wizard with **iOS** as the platform. The wizard gives you the **Application ID** and **Beacon URL** — copy both.
2. Optionally enable **Crash reporting**, **Session replay**, or **User tagging** from the frontend settings.

> **Upgrading a RUM Classic iOS frontend?** Turn RUM on for it: **Experience Vitals > Overview > Mobile** → select the frontend → **Settings** → under **Enablement and cost control**, turn on **RUM**. For all mobile frontends at once: **Settings > Collect and capture > Real User Monitoring > Enablement and cost control > Mobile** → **RUM**. The `user.events` / `user.sessions` queries in this series read the data RUM sends to Grail. RUM requires OneAgent for iOS 8.329+, and user actions require 8.343+: on an older agent, the user-action queries return no rows.

> **Tip:** The instrumentation wizard in Experience Vitals shows your Application ID and Beacon URL at any time. (RUM Classic tenants find them under **Mobile > Your App > Settings > General**.)

> <sub>**Sources:** [Initial setup for iOS frontends (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-01-initial-setup) — *"Select Add Frontend in the upper-right corner. Follow the steps in the Frontend creation wizard . Select iOS as your platform."*; [Enable RUM for iOS frontends (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-01-initial-setup/enable-rum-for-ios-frontends) — *"If you already monitor your iOS frontends with RUM Classic, upgrading to RUM requires only a configuration change."*, *"Under Enablement and cost control , turn on RUM ."*, *"The OneAgent for Mobile version is OneAgent for iOS version 8.329+."*, *"user actions require OneAgent for iOS version 8.343+"*</sub>

<a id="installing-sdk"></a>

## 2. Installing the SDK

Install the Dynatrace iOS SDK with **Swift Package Manager (SPM)**. A manual setup is also documented; CocoaPods is deprecated (see below).

### Swift Package Manager (Recommended)

SPM is Apple's native dependency manager and requires no additional tooling.

**In Xcode:**
1. Go to **File > Add Package Dependencies...**
2. Enter the Dynatrace iOS SPM repository URL.
3. Select the version rule (e.g., **Up to Next Major Version**).
4. Add the `Dynatrace` library to your app target.

```swift
// Package.swift (if using a Package.swift-based project)
dependencies: [
    .package(url: "https://github.com/Dynatrace/swift-mobile-sdk", from: "8.0.0")
]
```

The repository is `github.com/Dynatrace/swift-mobile-sdk` (tags follow the agent version, for example `8.347.1`).

### CocoaPods (deprecated)

*"CocoaPods is deprecated. The CocoaPods Specs repository is read-only as of December 2026, so Dynatrace no longer publishes new versions of OneAgent for iOS to CocoaPods, including hotfixes and critical updates."* If your app still uses the Dynatrace pod, migrate it to Swift Package Manager.

> <sub>**Sources:** [dynatrace-auto-instrumentation-for-ios (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/ios-instrumentation/dynatrace-auto-instrumentation-for-ios) — *"CocoaPods is deprecated. The CocoaPods Specs repository is read-only as of December 2026, so Dynatrace no longer publishes new versions of OneAgent for iOS to CocoaPods, including hotfixes and critical updates."*, *"If your app still uses CocoaPods, migrate to Swift Package Manager"*, *"Swift Package Manager is the recommended option"*.</sub>

<a id="configuring-plist"></a>

## 3. Configuring Info.plist

The simplest way to configure the Dynatrace SDK is through your app's `Info.plist` file. When `DTXAutoStart` is set to `true`, the SDK initializes automatically at app launch.

Add the following keys to your `Info.plist`:

```xml
<key>DTXApplicationID</key>
<string>YOUR_APP_ID</string>
<key>DTXBeaconURL</key>
<string>YOUR_BEACON_URL</string>
<key>DTXAutoStart</key>
<true/>
<key>DTXCrashReportingEnabled</key>
<true/>
```

### Key Reference

| Key | Type | Description |
|-----|------|-------------|
| `DTXApplicationID` | String | The Application ID from your Dynatrace mobile app configuration |
| `DTXBeaconURL` | String | The Beacon URL endpoint for telemetry data |
| `DTXAutoStart` | Boolean | When `true`, the SDK starts automatically at app launch |
| `DTXCrashReportingEnabled` | Boolean | Enables or disables automatic crash reporting (default `true`) |
| `DTXHybridApplication` | Boolean | Set to `true` if the app uses WKWebView hybrid content |
| `DTXUserOptIn` | Boolean | When `true`, OneAgent captures no data until the user opts in via `Dynatrace.applyUserPrivacyOptions(...)` |
| `DTXStartupWithGrailEnabled` | Boolean | When `true`, sends data to Grail from the **first** app start (default `false`) |
| `DTXEnvironmentID` | String | Your environment ID, from the instrumentation section. On RUM on Grail it is mandatory when `DTXStartupWithGrailEnabled` or `DTXHybridApplication` is `true`; a missing value is a configuration error, like a missing application ID |

> <sub>**Sources:** [Configuration (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-03-configuration) — *"DTXAutoStart Boolean true When true, OneAgent starts automatically when your app launches."*, *"DTXCrashReportingEnabled Boolean true Enables or disables automatic crash reporting."*; [Initial setup for iOS frontends (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-01-initial-setup) — *"DTXStartupWithGrailEnabled false Sends data to Grail from the first app start"*; [Migrate hybrid iOS apps from RUM Classic (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/12-migration) — *"It is mandatory when DTXStartupWithGrailEnabled or DTXHybridApplication is set to true, which is the case for all apps covered by this guide. A missing value is treated as a configuration error in the same way as a missing application ID."*</sub>

> **Important:** Replace `YOUR_APP_ID` and `YOUR_BEACON_URL` with the actual values from your Dynatrace mobile app configuration (see Section 1).

<a id="auto-instrumentation-uikit"></a>

## 4. Auto-Instrumentation (UIKit)

When the SDK is properly configured and `DTXAutoStart` is enabled, the Dynatrace agent automatically instruments standard UIKit components without any code changes. This is the primary advantage of the Dynatrace mobile SDK -- **zero-code instrumentation** for common patterns.

### What Gets Auto-Detected

| Component | What Is Captured |
|-----------|------------------|
| **UIViewController views** | Views detected automatically for `UIViewController` subclasses, from iOS lifecycle callbacks |
| **Taps on UI elements** | A touch on an element with an action handler (for example, a button or a list item) can become a user action, named after the element type and the screen class, for example `touch on UIButton on ViewController` |
| **View navigations** | Transitions between views, reported as navigation events. The app going to background is reported too, as a navigation with a source view but no current view. View controllers inside container controllers are detected too: `UINavigationController` push and pop, `UITabBarController` tab selections, `UISplitViewController` detail changes, and modal presentations |
| **URLSession network requests** | Request URL, HTTP method, response status code, request and response size, request duration, and errors for requests made through `URLSession` |
| **WKWebView** | `WKWebView` requests are among the automatically instrumented APIs. Requests issued inside the web view are captured by the RUM JavaScript when hybrid monitoring is set up (`DTXHybridApplication` shares the visit with it) |
| **App start** | App starts (cold, warm, hot) after a startup or foreground transition, each also reported as a user action |
| **Crashes** | Exception name and reason, signal name and number, and the full stack trace. Upload dSYM files for human-readable stack traces |

> <sub>**Sources:**</sub>
> - <sub>[App performance (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-05-app-performance) — *"Based on this information, OneAgent can automatically detect views for UIViewController subclasses."*, *"The App Start event measures how long it takes for an app to become ready after a startup or foreground transition."*, *"OneAgent automatically detects view controllers within container controllers"*, *"Visibility change to background—a navigation with a source view but no current view."*</sub>
> - <sub>[User action instrumentation (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-10-user-actions) — *"Only user interactions that have an action handler attached can produce a user action."*, *"OneAgent automatically creates a user action for each app start (cold, warm, or hot)."*</sub>
> - <sub>[Mobile RUM concepts (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/mobile-rum-concepts) — *"A navigation represents the transition between views in a mobile application."*</sub>
> - <sub>[Web request performance (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-06-web-request-performance) — *"The OneAgent for iOS automatically instruments web requests made using Apple's URLSession API"*</sub>
> - <sub>[Auto-instrumentation features (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/instrumentation/ios-auto-instrumentation-features) — *"Note that OneAgent does not monitor requests issued inside WKWebView."*; [iOS configuration keys (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-ios-app/ios-configuration-keys) — *"This is necessary to share the same visit for user actions created by the RUM JavaScript."*</sub>
> - <sub>[Error and crash reporting (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-07-error-and-crash-reporting) — *"Without symbolication, stack traces contain memory addresses instead of function names and line numbers."*</sub>

### How It Works

The SDK uses method swizzling at runtime to intercept UIKit delegate methods and lifecycle callbacks. This means:

- No subclassing or protocol conformance required
- Works with existing `UIViewController` subclasses automatically
- Network monitoring hooks into the `URLSession` delegate chain
- Crash reporting installs signal and exception handlers

> **Note:** Auto-instrumentation covers most common UIKit patterns. For custom gestures, programmatic transitions, or non-standard networking libraries, use the manual action API (covered in **MOBL-05 §5**).

<a id="swiftui-integration"></a>

## 5. SwiftUI Integration

SwiftUI does not use `UIViewController` in the traditional sense, so the runtime swizzling that instruments UIKit does not reach SwiftUI controls. Dynatrace instruments them **at build time** instead, with the **Dynatrace SwiftUI instrumentor** (`DTSwiftInstrumentor`, OneAgent for iOS 8.249+). During each build the instrumentor adds observation code to your `*.swift` files, notifies OneAgent about UI-element state changes, and reverts the source changes after the build completes. No view modifier is needed to instrument controls. The optional `withCustomInstrumentationConfig(...)` modifier only changes how a control is reported: for example, `.useControlName(...)` sets a custom label and `.skipInstrumentation` (OneAgent for iOS 8.263+) excludes the control.

### Install the instrumentor (Homebrew)

```bash
brew tap dynatrace/tools
brew trust dynatrace/tools/DTSwiftInstrumentor   # Homebrew 6.0.0+ only; safe on earlier versions
brew install DTSwiftInstrumentor
```

Then quit Xcode and run:

```bash
DTSwiftInstrumentor install    # optional: <PROJECT.xcodeproj> --scheme <SCHEME> --target <TARGET>
```

Without project arguments the tool auto-detects targets and schemes and starts an interactive selection. A manual (ZIP) install path is also documented.

### What gets instrumented

| OneAgent for iOS | Supported SwiftUI controls |
|------------------|----------------------------|
| 8.249+ | `Button`, `Stepper`, `Picker`, `Toggle`, `Slider` |
| 8.265+ | `PasteButton`, `EditButton`, `RenameButton`, `Link`, `ShareLink`, `NavigationLink`, `DatePicker`, `MultiDatePicker`, `ColorPicker`, `TabView`, `List` -- plus closures such as `onTapGesture`, `refreshable`, `sheet`, `popover`, `navigationDestination` |
| 8.269+ | `Menu`, `WindowGroup` |

Requirements: SwiftUI 2.0+, iOS 14+. Controls can be excluded globally or locally when needed.

Simulator builds are not instrumented by default: *"As a workaround, we disabled the SwiftUI instrumentation for simulator builds."* Check SwiftUI actions on a device, or follow *Instrument simulator builds* on the same page.

### When to add manual actions

Use the manual action API only for **business flows the instrumentor cannot see** -- for example, a checkout that spans several screens:

> **New RUM experience:** the Android API reference marks `enterAction` and `DTXAction` (including action-scoped `reportValue` / `reportEvent` / `reportError`) *"only supported for RUM Classic"*. To start an API-triggered user action on the New RUM experience, use `Dynatrace.createUserAction(UserActionConfiguration)` (Android) or `Dynatrace.createUserAction(configuration:)` (Swift). The samples below are the RUM Classic calls.
>
> <sub>**Sources:** [Dynatrace class (Android Javadoc)](https://docs.dynatrace.com/javadoc/oneagent/android/agent/com/dynatrace/android/agent/Dynatrace.html) — *"Note: This feature is only supported for RUM Classic."*; [DTXAction (Android Javadoc)](https://docs.dynatrace.com/javadoc/oneagent/android/agent/com/dynatrace/android/agent/DTXAction.html) — *"This interface provides functionality to create (child) actions, report events/values/errors and tracing web requests in RUM Classic."*; [User actions — Android (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/android/id-10-user-actions) — *"Pass a UserActionConfiguration with a custom name that describes the workflow you are tracking."*; [User actions — iOS (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-10-user-actions) — *"Pass a DTXUserActionConfiguration with a custom name that describes the workflow you track."*</sub>

```swift
import Dynatrace

let checkout = DTXAction.enter(withName: "Checkout flow")
// ... several screens and requests later ...
checkout?.leave()
```

> **Correction (09/28/2026).** Earlier revisions of this section told readers to decorate SwiftUI views with a `.dtAction(name:)` modifier. No such modifier exists in the Dynatrace iOS SDK, so those samples did not compile. SwiftUI controls are instrumented by `DTSwiftInstrumentor`.

> <sub>**Sources:** [Instrument SwiftUI controls (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/instrumentation/instrument-swiftui-controls) — *"Run brew install DTSwiftInstrumentor to install our SwiftUI instrumentor."*, *"As a workaround, we disabled the SwiftUI instrumentation for simulator builds. If you want to add the SwiftUI instrumentation to simulator builds, see Instrument simulator builds."*, *"With the withCustomInstrumentationConfig(.skipInstrumentation) function, you can locally exclude controls from SwiftUI instrumentation."*, [OneAgent SDK for iOS (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/customization/oneagent-sdk-for-ios).</sub>

<a id="manual-startup"></a>

## 6. Manual Startup Configuration

If you need more control over when and how the SDK starts (for example, to inject configuration values from a remote config service), set `DTXAutoStart` to `false` in `Info.plist` and start the SDK programmatically — *"Make sure to disable auto-start if you plan on starting the agent manually."* Values passed at startup take precedence over `Info.plist`. Manual startup runs later than automatic startup, so early lifecycle events such as the application start are not captured until the agent is initialized.

### AppDelegate (UIKit Lifecycle)

```swift
import UIKit
import Dynatrace

class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        Dynatrace.startupWithConfig([
            kDTXApplicationID: "YOUR_APP_ID",
            kDTXBeaconURL: "YOUR_BEACON_URL"
        ])

        return true
    }
}
```

### SwiftUI App Lifecycle

For apps using the SwiftUI `App` protocol (no `AppDelegate`):

```swift
import SwiftUI
import Dynatrace

@main
struct MyApp: App {
    init() {
        Dynatrace.startupWithConfig([
            kDTXApplicationID: "YOUR_APP_ID",
            kDTXBeaconURL: "YOUR_BEACON_URL"
        ])
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### Deferred Start (User Consent)

If your app requires user opt-in before monitoring:

For consent, the documented mechanism is **user opt-in mode**, not deferring startup: set `DTXUserOptIn` to `true`, and OneAgent captures nothing until you apply the user's choice with `Dynatrace.applyUserPrivacyOptions(...)` (MOBL-09). `DTXAutoStart` is `true` by default — omitting it does **not** defer startup.

> **Important:** Replace `YOUR_APP_ID` and `YOUR_BEACON_URL` with the actual values from your Dynatrace mobile app configuration.

> <sub>**Sources:** [Configuration (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-03-configuration) — *"Make sure to disable auto-start if you plan on starting the agent manually."*, *"Manual startup occurs later, meaning those early events aren't captured until the agent is initialized."*</sub>

<a id="verifying-data"></a>

## 7. Verifying Data in Dynatrace

After installing and configuring the SDK, launch your iOS app on a device and interact with a few screens (simulator builds get no SwiftUI instrumentation by default; Section 5). Data should begin appearing within a few minutes. Without `DTXStartupWithGrailEnabled`, the very first app start may not reach Grail — launch the app a second time before concluding that nothing arrives.

### Where to Check

| Location | What to Verify |
|----------|----------------|
| **Experience Vitals > Overview > Mobile > your frontend** | Sessions and user actions appear (RUM Classic: **Mobile > Your App**) |
| **Error Inspector** | Crash reporting is active (trigger a test crash if needed: run the app without the debugger attached, then relaunch it; the crash is sent on the next launch) |
| **Your frontend's requests view** | HTTP calls from URLSession appear |
| **Notebooks / DQL** | Query for mobile entities and actions programmatically |

> <sub>**Sources:** [Error and crash reporting — iOS (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/rum/mobile-frontends/ios/id-07-error-and-crash-reporting) — *"Crash reports are sent only when the app is restarted after a crash."*; *"Crash detection is automatically disabled when a debugger is attached to avoid interference during development."*</sub>

The following DQL queries help confirm that data is arriving from your iOS app.

### Find iOS Mobile Applications

This query lists mobile application entities that contain "iOS" in their name or tags, confirming your app is registered in Dynatrace.

```dql
// Find iOS mobile applications
// PREFERRED -- Smartscape. FRONTEND carries both mobile and web apps, so the
// frontend.type filter is what narrows this to mobile.
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| filter contains(name, "iOS", caseSensitive: false)
    or contains(toString(tags), "iOS", caseSensitive: false)
| fields name, id, id_classic, tags
| sort name asc

// CORRECTION (07/30/2026): a previous revision claimed dt.entity.mobile_application had no
// Grail Smartscape equivalent. It does -- FRONTEND filtered on frontend.type == "mobile"
// (dt.smartscape.frontend). SaaS 1.344 (staged tenant rollout from 07/29/2026)
// makes Smartscape the primary surface for the Digital Experience apps; verify it has
// reached your tenant.
// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | filter contains(toString(entity.name), "iOS") or contains(toString(tags), "iOS")
// | fields entity.name, id, tags
// | sort entity.name asc
```

### Verify Beacon Data Arriving

This query checks for recent mobile user actions received from iOS devices in the last hour. Mobile RUM data lands in the Grail `user.events` and `user.sessions` stores; `characteristics.has_user_action` selects user-action events. If rows appear, the SDK is successfully sending telemetry.

```dql
// Recent mobile user actions on iOS (last hour)
// Mobile RUM is stored in user.events (one record per event, typed by the
// characteristics.has_* flags) and user.sessions -- not in bizevents.
fetch user.events, from:-1h
| filter in(dt.rum.agent.type, {"android", "ios"}) and os.name == "iOS"
| filter characteristics.has_user_action
| summarize action_count = count(), by:{frontend.name, ui_element.detected_name, interaction.type}
| sort action_count desc
| limit 20
```

### Look Up App Entity Details

This query retrieves general details for your mobile app entities, including their lifetime and any assigned tags.

```dql
// iOS app entity details
// PREFERRED -- Smartscape
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| fields name, id, id_classic, lifetime, tags
| limit 10

// CORRECTION (07/30/2026): a previous revision claimed dt.entity.mobile_application had no
// Grail Smartscape equivalent. It does -- FRONTEND filtered on frontend.type == "mobile"
// (dt.smartscape.frontend). SaaS 1.344 (staged tenant rollout from 07/29/2026)
// makes Smartscape the primary surface for the Digital Experience apps; verify it has
// reached your tenant.
// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | fields entity.name, id, lifetime, tags
// | limit 10
```

## Summary

In this notebook you learned how to:

- **Create a mobile app configuration** in Dynatrace and obtain the Application ID and Beacon URL
- **Install the Dynatrace iOS SDK** via Swift Package Manager
- **Configure `Info.plist`** for auto-start, crash reporting, and beacon communication
- **Leverage auto-instrumentation** for UIKit view controllers, navigation, and network requests
- **Instrument SwiftUI controls** at build time with the Dynatrace SwiftUI instrumentor (`DTSwiftInstrumentor`)
- **Manually start the SDK** for deferred initialization or user-consent scenarios
- **Verify data flow** using DQL queries against the mobile `FRONTEND` inventory and `user.events`

## Next Steps

Continue to **MOBL-03: Android SDK Setup (Kotlin & Jetpack Compose)** for the Android counterpart. Custom user actions are covered in **MOBL-05: User Action Tracking**, user tagging in **MOBL-09: Session Properties & Data Privacy**, and business events in **MOBL-12: Advanced Instrumentation & Optimization**.

## References

- [Dynatrace Mobile Monitoring Documentation](https://docs.dynatrace.com/latest/observe/mobile/mobile-frontends)
- [iOS SDK Integration Guide](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/instrumentation/get-started-with-ios-monitoring)
- [SwiftUI Instrumentation](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/instrumentation/instrument-swiftui-controls)
- [OneAgent SDK for iOS (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/customization/oneagent-sdk-for-ios)
- [Mobile App Configuration Settings](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-ios-app/customization/configuration-settings)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
