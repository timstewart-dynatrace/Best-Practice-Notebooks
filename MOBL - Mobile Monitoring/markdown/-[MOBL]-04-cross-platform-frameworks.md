# MOBL-04: Cross-Platform Frameworks

> **Series:** MOBL — Mobile Monitoring | **Notebook:** 4 of 12 | **Created:** February 2026 | **Last Updated:** 12/30/2026

## Overview

Cross-platform frameworks like Flutter and React Native let teams ship to iOS and Android from a single codebase. Dynatrace provides dedicated plugins for these frameworks that bridge into the native mobile SDKs, giving you auto-instrumentation, crash reporting, and custom action tracking without writing platform-specific monitoring code. (Session Replay for Flutter and React Native is available as a preview on Latest Dynatrace with DPS licensing; it is not available for Cordova, Xamarin or .NET MAUI -- see MOBL-08.)

This notebook walks through instrumenting **Flutter**, **React Native**, **Cordova**, **Xamarin**, and **.NET MAUI** apps with Dynatrace. You will learn how each plugin integrates, how configuration bridging works under the hood, and how to choose the right approach for your stack.

---

## Table of Contents

1. [SDK Comparison](#sdk-comparison)
2. [Flutter Setup](#flutter-setup)
3. [React Native Setup](#react-native-setup)
4. [Configuration Bridging](#config-bridging)
5. [React Native Symbolication](#rn-symbolication)
6. [Other Frameworks](#other-frameworks)
7. [Choosing the Right Approach](#choosing-approach)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail, with each mobile frontend created in Experience Vitals (RUM Classic frontends: RUM turned on, MOBL-02 §1) — the `user.events` queries here return nothing without it |
| **Permissions** | `Mobile app settings` write access; `storage:user.events:read`, `storage:user.sessions:read`, `storage:smartscape:read`, `storage:buckets:read` for the queries |
| **Flutter** | Flutter 3.24.0+ with Dart 3.0.0+ (for Flutter sections). Android builds: Gradle 8.14+, Android Gradle Plugin 8.1.1+, Java 17, Android API 23+. iOS builds: iOS 15+ |
| **React Native** | React Native 0.62+ on Android and 0.68+ on iOS from plugin release 353 (plugin 2.351.1 is the last release for iOS apps on older React Native), with Node.js 16+ (for RN sections) |
| **Mobile App** | At least one mobile application configured in Dynatrace |
| **Previous Notebooks** | MOBL-01 through MOBL-03 recommended |

> <sub>**Sources:** [Initial setup for Flutter frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/flutter/01-initial-setup) (Flutter minimum versions); [react-native-plugin README (unpkg)](https://unpkg.com/@dynatrace/react-native-plugin@2.351.1/README.md) — *"NodeJS 16.0.0+ since our dependencies require NodeJS 16.0.0"*; [Initial setup for React Native frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/react-native/01-initial-setup) — *"From release 353, iOS needs React Native 0.68 or newer."*, *"stay on the last release that uses the `Dynatrace` pod: plugin 2.351.1"*, *"Android-only apps can use release 353 on React Native 0.62 or newer."*</sub>

<a id="sdk-comparison"></a>

## 1. SDK Comparison

Dynatrace offers dedicated plugins for the most popular cross-platform frameworks. Each plugin wraps the native iOS and Android mobile SDKs, exposing framework-specific APIs and auto-instrumentation hooks.

![Cross-Platform SDK Comparison](images/cross-platform-sdk-comparison.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Framework | Auto-Instrumentation | Crash Reporting | Session Replay | Custom Actions | Maturity |
|-----------|---------------------|-----------------|----------------|----------------|----------|
| Flutter | Navigation, HTTP | Yes | Preview (Latest Dynatrace + DPS) | Yes | High |
| React Native | Navigation, Fetch/XHR | Yes | Preview (Latest Dynatrace + DPS) | Yes | High |
| Cordova | WebView | Yes | Not available | Yes | Moderate |
| Xamarin | Platform views | Yes | Not available | Yes | End of support (May 2025) |
| .NET MAUI | User actions, lifecycle events, web requests | Yes | Not available | Yes | Supported; successor to Xamarin |
For environments where SVG doesn't render
-->

| Feature | Flutter | React Native | Cordova | Xamarin | .NET MAUI |
|---------|---------|-------------|---------|----------|-----------|
| Auto-instrumentation | Navigation, HTTP | Navigation, Fetch/XHR | WebView | Platform views | User actions, lifecycle events, web requests |
| Crash reporting | Yes | Yes | Yes | Yes | Yes |
| Session replay | Preview (Latest Dynatrace + DPS) | Preview (Latest Dynatrace + DPS) | Not available | Not available | Not available |
| Custom actions | Yes | Yes | Yes | Yes | Yes |
| Maturity | High | High | Moderate | End of support (May 2025); migrate to .NET MAUI | Supported; successor to Xamarin |

> **Note:** Flutter and React Native are the most actively developed plugins with the broadest feature coverage. Cordova remains supported. **Xamarin is past end of support**: Dynatrace deprecated its Xamarin NuGet package in May 2024 and ended support in May 2025, and recommends the **.NET MAUI** NuGet package instead (§6).

> <sub>**Sources:** [Session Replay for Flutter (DT docs)](https://docs.dynatrace.com/latest/observe/session-replay/latest-session-replay-flutter) — *"Session Replay for Flutter is available as a preview."*, *"The preview is available to customers with latest and DPS licensing."*; [Session Replay for React Native (DT docs)](https://docs.dynatrace.com/latest/observe/session-replay/latest-session-replay-react-native) — *"Session Replay for React Native is available as a preview."*; [Session Replay Classic (DT docs)](https://docs.dynatrace.com/classic/observe/session-replay) — *"is not supported on Cordova, React Native, Flutter, Xamarin, and .NET MAUI"* (the Flutter and React Native preview pages above are newer); [.NET MAUI (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/cross-platform-frameworks/maui) — *"Supported features Auto-instrumentation User actions Lifecycle events Web requests Crashes Manual instrumentation Custom actions"*</sub>

<a id="flutter-setup"></a>

## 2. Flutter Setup

The Dynatrace Flutter plugin (`dynatrace_flutter_plugin`) integrates into your Flutter project via `pubspec.yaml`, is configured from `dynatrace.config.yaml` at the project root, and starts when you call `Dynatrace().start(...)` or `Dynatrace().startWithoutWidget()`.

### Step 1: Add the Dependency

In `pubspec.yaml`:

```yaml
dependencies:
  dynatrace_flutter_plugin: ^3.353.1   # current release on pub.dev, 12/17/2026
```

Run `flutter pub get` to install the plugin.

> **CocoaPods no longer works from plugin 3.353.1.** *"Removed CocoaPods support, iOS now requires Swift Package Manager."* Move your iOS project to Swift Package Manager before you upgrade the plugin.

### Step 2: Get and Apply the Configuration File

Download `dynatrace.config.yaml` from your mobile app's settings in Dynatrace (**Flutter configuration**, or the Frontend creation wizard in the New RUM Experience) and save it in the project root. Then run:

```bash
dart run dynatrace_flutter_plugin
```

This configures both the Android and iOS projects from `dynatrace.config.yaml`. The file carries each platform's native configuration as a string -- a Gradle `dynatrace { configurations { ... } }` block for Android and Info.plist keys for iOS -- for example (manual-startup variant from the plugin docs):

```yaml
android:
  config: "dynatrace { configurations { defaultConfig { autoStart.enabled false } } }"
ios:
  config: "<key>DTXAutoStart</key> <false/>"
```

### Step 3: Start the Plugin in `main.dart`

Replace `runApp(MyApp())` with `Dynatrace().start(...)`, and add the navigation observer for automatic view tracking:

```dart
// main.dart
import 'package:dynatrace_flutter_plugin/dynatrace_flutter_plugin.dart';

void main() => Dynatrace().start(MyApp());

// in MyApp's build():
MaterialApp(
  home: HomePage(),
  navigatorObservers: [
    DynatraceNavigationObserver(),
  ],
);
```

`Dynatrace().startWithoutWidget(); runApp(MyApp());` is the documented alternative when you cannot wrap the root widget. It is not equivalent: *"Initialization without a widget doesn't support automatic user interaction tracking, user actions, or Session Replay."*

> **User opt-in is off by default.** *"User opt-in mode is optional. Without it, the agent collects data and reports crashes by default, without requiring user consent."* If your app needs consent before it collects data, turn on user opt-in mode (*"Enabling user opt-in mode requires two steps"*: the tenant's data privacy setting and the opt-in flag in `dynatrace.config.yaml`: `userOptIn true` for Android, `DTXUserOptIn` for iOS), then apply the user's choice from your consent flow (**MOBL-09**).

> **Correction (09/28/2026).** Earlier revisions kept a plain `runApp()` ("SDK auto-starts based on dynatrace.config file") and showed a `dynatrace: configurations: android: applicationId:` YAML layout. Neither matches the plugin: the app must call `Dynatrace().start(...)`, and the config file holds per-platform `config:` strings.

> <sub>**Sources:** [dynatrace_flutter_plugin (pub.dev)](https://pub.dev/packages/dynatrace_flutter_plugin) — *"void main() => Dynatrace().start(MyApp());"*; [dynatrace_flutter_plugin changelog (pub.dev)](https://pub.dev/packages/dynatrace_flutter_plugin/changelog) — *"Removed CocoaPods support, iOS now requires Swift Package Manager."*; [04-privacy-and-data-collection (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/flutter/04-privacy-and-data-collection) — *"User opt-in mode is optional. Without it, the agent collects data and reports crashes by default, without requiring user consent."*, *"Enabling user opt-in mode requires two steps"*; [Initial setup for Flutter frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/flutter/01-initial-setup) — *"Replace your standard `main()` function with one of the following initialization methods"*, *"Use `Dynatrace().startWithoutWidget()` if you need to control `runApp()` yourself."*, *"Initialization without a widget doesn't support automatic user interaction tracking, user actions, or Session Replay."*</sub>

> **Tip:** The instrumentation wizard of your frontend shows the Application ID and Beacon URL for each platform. Use exactly what it gives you for the Android and iOS sections.

<a id="react-native-setup"></a>

## 3. React Native Setup

The Dynatrace React Native plugin (`@dynatrace/react-native-plugin`) provides auto-instrumentation for navigation transitions, Fetch/XHR network calls, and crash reporting.

### Step 1: Install and Instrument

```bash
npm install @dynatrace/react-native-plugin
npx instrumentDynatrace
```

The `instrumentDynatrace` command modifies your native project files (`build.gradle` for Android, `*.plist` for iOS) to integrate the Dynatrace mobile agent. **iOS with CocoaPods:** after `npm install`, run `pod install` in your `ios` directory. From plugin release 353 the iOS agent is part of the plugin package, so you don't add a `Dynatrace` pod, and you remove any `pod 'Dynatrace'` line left from an earlier setup.

**Register the Babel plugin.** The plugin README's recommended way to add auto-instrumentation is the Dynatrace Babel plugin in `babel.config.js`, which handles the auto-instrumentation of your React Native code at build time:

```javascript
// babel.config.js
module.exports = {
  // ...your existing presets
  plugins: [/* ...your existing plugins */ '@dynatrace/react-native-plugin/instrumentation/BabelPluginDynatrace'],
};
```

With Metro 0.72 or newer, or Expo 44 or newer (babel-preset-expo 9.0.0 or newer), the README also requires the Dynatrace jsx-runtime in `babel.config.js`; copy that block from the README's *React automatic runtime* section.

### Step 2: Configuration File

Create `dynatrace.config.js` at the project root (the instrumentation wizard of your mobile app generates it). The `android.config` string is a Dynatrace Android Gradle plugin block, so the IDs sit inside `autoStart { }` exactly as in MOBL-03 §3:

```javascript
// dynatrace.config.js
module.exports = {
  react: {
    autoStart: true,
    debug: false,
  },
  android: {
    config: `
      dynatrace {
        configurations {
          defaultConfig {
            autoStart {
              applicationId("YOUR_ANDROID_APP_ID")
              beaconUrl("YOUR_BEACON_URL")
            }
          }
        }
      }
    `,
  },
  ios: {
    config: `
      <key>DTXApplicationID</key>
      <string>YOUR_IOS_APP_ID</string>
      <key>DTXBeaconURL</key>
      <string>YOUR_BEACON_URL</string>
    `,
  },
};
```

### Key Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `autoStart` | Start monitoring automatically on app launch | `true` |
| `debug` | Enable verbose logging for troubleshooting | `false` |
| `lifecycle.includeUpdate` (inside `react`; `lifecycleUpdate` in a manual startup) | Also report update cycles on lifecycle actions (creates many more actions) | `false` |
| `userOptIn` (not in `react`: `userOptIn true` in the `android.config` block, `<key>DTXUserOptIn</key><true/>` in `ios.config`) | Privacy mode: user consent must be queried and set before data is collected | `false` |

> <sub>**Sources:** [@dynatrace/react-native-plugin README (npm)](https://www.npmjs.com/package/@dynatrace/react-native-plugin) — *"lifecycleUpdate boolean false Decide if you want to see update cycles on lifecycle actions as well."*; [react-native-plugin README (unpkg)](https://unpkg.com/@dynatrace/react-native-plugin@2.351.1/README.md) — *"Here is a list of all the counterparts for the options that can be used with a manual startup."* That table maps `lifecycleUpdate` to React `lifecycle.includeUpdate`, and `userOptIn` to Android `userOptIn` and iOS `DTXUserOptIn` with no React key. Same README — *"This plugin handles the auto-instrumentation of your React Native code at build time."*; *"The code shown above is the new and recommended way to add our auto-instrumentation to your project by adding the babel plugin directly."*; *"Whenever you change your configuration in dynatrace.config.js please use react-native start --reset-cache option."*; [Initial setup for React Native frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/react-native/01-initial-setup) — *"The iOS agent is part of the plugin package, so you don't add a `Dynatrace` pod to your Podfile."*, *"If your Podfile still contains `pod 'Dynatrace'` or a `pod 'Dynatrace/...'` line from an earlier setup, remove it."*</sub>

> **Important:** After changing `dynatrace.config.js`, re-run `npx instrumentDynatrace` to apply the updated configuration to native project files, and start Metro with `react-native start --reset-cache` so cached files don't mix old and new configuration.

<a id="config-bridging"></a>

## 4. Configuration Bridging

Cross-platform Dynatrace plugins do not implement their own monitoring logic. Instead, they act as **bridges** to the native iOS and Android mobile SDKs.

### How Bridging Works

| Layer | Component | Role |
|-------|-----------|------|
| 1 | Your cross-platform code (Dart / JavaScript) | Calls the plugin API; framework-level events (navigation, fetch/XHR, Dart/JS errors) |
| 2 | Dynatrace plugin (Flutter / React Native / Cordova / .NET MAUI) | Bridges calls and configuration to the native agents |
| 3 | OneAgent for iOS / OneAgent for Android | Native instrumentation, crash handling, beacon batching |
| 4 | Dynatrace beacon endpoint | Receives beacons; data lands in Grail `user.events` / `user.sessions` |

### What This Means in Practice

- **Per-platform configuration**: the Android and iOS sections of the config file are applied to different native agents, each with its Application ID and Beacon URL from the instrumentation wizard. Whether both platforms report under one frontend or two depends on how you set them up — the inventory query below shows what you have.
- **Platform-specific behavior**: Some features (like WebView monitoring or specific crash formats) differ between iOS and Android because the underlying native SDK handles them.
- **Native crashes**: Native crashes (Objective-C/Swift on iOS, Java/Kotlin on Android) are captured by the native SDK, not the cross-platform plugin.
- **Dart/JS crashes**: Unhandled exceptions in Dart (Flutter) or JavaScript (React Native) are caught by the plugin and forwarded to the native SDK for reporting.

> **Tip:** Always verify that both platform configurations (Android and iOS) are correct and that both Application IDs appear as active in the Dynatrace UI. A common mistake is configuring only one platform.

### Verify Your Mobile App Inventory

Query all configured mobile applications to confirm both Android and iOS entries exist for your cross-platform app:

```dql
// Full mobile app inventory
// PREFERRED -- Smartscape. Lists every mobile FRONTEND node; a cross-platform app
// appears once per frontend you created for it.
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| fields name, id, id_classic, tags
| sort name asc
| limit 50

// CORRECTION (07/30/2026): a previous revision claimed dt.entity.mobile_application had no
// Grail Smartscape equivalent. It does -- FRONTEND filtered on frontend.type == "mobile"
// (dt.smartscape.frontend). SaaS 1.344 (staged tenant rollout from 07/29/2026)
// makes Smartscape the primary surface for the Digital Experience apps; verify it has
// reached your tenant.
// Classic fallback: lists only apps whose entity lifetime overlaps the query window
// (default 2 h); add a wide from: and expect inactive apps to be missing. Use it to
// resolve a known app, not as an inventory.
// fetch dt.entity.mobile_application
// | fields entity.name, id, tags
// | sort entity.name asc
// | limit 50
```

You should see the frontend (or frontends) your cross-platform app reports to. To confirm **both** platforms are sending data, use the `os.name` breakdown in *Platform Distribution* (§6) — if one platform is missing there, revisit that platform's section of the config file.

<a id="rn-symbolication"></a>

## 5. React Native Symbolication

React Native apps ship with minified JavaScript bundles. When a crash or error occurs, the stack trace references obfuscated line and column numbers. **Source map upload** translates these back to your original source code.

### How It Works

1. Generate the source map with a **release** build (Hermes and JavaScriptCore are both supported) — see the React Native *debugging release builds* guide.
2. Upload it to Dynatrace: **Settings > Web and mobile monitoring > Source maps and symbol files** → **React Native** → **Upload files**. Select the application and platform, enter the JavaScript bundle's file name (Android default `index.android.bundle`, iOS default `main.jsbundle`), and the bundle name and version.
3. When a crash is reported, Dynatrace uses the uploaded source map to symbolicate the JavaScript stack trace. This applies on Latest Dynatrace only: *"In Dynatrace Classic, you can only upload a React Native symbol file. To use it further after uploading, you need to upgrade to the Latest Dynatrace"*.

Upload one source map per platform for every release you ship — a release without one stays minified. Source maps and symbol files share a **1 GiB** storage quota per SaaS environment; older files are deleted automatically when it fills, unless you **pin** the ones you need to keep.

> **Correction (10/02/2026).** Earlier revisions showed a `sourceMap: { android: true, ios: true }` option in `dynatrace.config.js` and a `POST /api/v2/rum/sourcemap` upload endpoint. Neither exists — the plugin README has no such option and points to the symbol-file upload instead.

> **Note (Flutter):** iOS symbol extract files and Android R8/ProGuard mapping files (MOBL-03 §6) do not cover obfuscated Dart code: *"Flutter release builds obfuscate Dart code by default, which previously left crash stack traces unreadable and forced you to run the Dart symbolizer locally against the exact build that produced the crash."* SaaS 1.353 (staged rollout from 12/14/2026; verify it has reached yours before relying on it) adds server-side symbolication in Error Inspector: *"To enable symbolication, upload the Dart symbol files generated during your obfuscated release build and associate them with your app version."* Until then, running the Dart symbolizer locally against the build that crashed remains the working path.

> <sub>**Sources:** [Upload and manage symbol files (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/analyze/upload-and-manage-symbol-files) — *"The Dynatrace platform lets you manage Android mapping files, iOS or tvOS symbol extract files and React Native source maps"*, *"For Dynatrace SaaS, the maximum storage size for source maps and symbol files is 1 GiB."*, *"In Dynatrace Classic, you can only upload a React Native symbol file. To use it further after uploading, you need to upgrade to the Latest Dynatrace"*; [@dynatrace/react-native-plugin README (npm)](https://www.npmjs.com/package/@dynatrace/react-native-plugin) — *"Once generated, upload your sourcemaps to Dynatrace."*; [What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) (Flutter note) — *"Rollout start: December 14, 2026"*, plus the two quotes above.</sub>

### Event Volume by Application

Check the volume of mobile events flowing into Dynatrace, grouped by application (`frontend.name`) in the Grail `user.events` store, with one count per event type taken from the `characteristics.has_*` flags. This helps confirm that your cross-platform instrumentation is actively reporting data. The flags can overlap (a failed request is both a request and an error), so the columns need not add up to the total.

> **Correction (11/11/2026).** Earlier revisions grouped by `characteristics.classifier`, which the User events dictionary page describes as *"Used for internal optimization when storing the data and not intended for query usage."* The same page lists it as `experimental` (Semantic Dictionary 1.354), so select with the stable `has_*` flags.

> <sub>**Sources:** [User events (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*. **Dictionary:** `characteristics.classifier` (`experimental`), `characteristics.has_*` (`stable`), read 12/09/2026.</sub>

```dql
// Event volume by application, one count per event characteristic
// (has_* flags, not characteristics.classifier -- corrected 11/11/2026)
fetch user.events, from:-1h
| filter in(dt.rum.agent.type, {"android", "ios"})
| summarize {total_events = count(),
    user_actions = countIf(characteristics.has_user_action == true),
    requests = countIf(characteristics.has_request == true),
    errors = countIf(characteristics.has_error == true),
    crashes = countIf(characteristics.has_crash == true),
    app_starts = countIf(characteristics.has_app_start == true)},
    by:{frontend.name}
| sort total_events desc
| limit 20
```

<a id="other-frameworks"></a>

## 6. Other Frameworks

### Cordova, Ionic and Capacitor

Cordova, Ionic and Capacitor apps run inside a WebView. The Dynatrace Cordova plugin covers both layers: OneAgent for the native part, and the RUM JavaScript for the WebView. A web frontend is added next to your mobile frontend, and both share the same session data.

| Framework | Install command |
|-----------|-----------------|
| Cordova | `cordova plugin add @dynatrace/cordova-plugin --save` |
| Ionic with Cordova | `ionic cordova plugin add @dynatrace/cordova-plugin --save` |
| Capacitor, with or without Ionic | `npm install @dynatrace/cordova-plugin --save` |

Download `dynatrace.config.js` from the frontend creation wizard and put it next to `package.json`. Two settings are easy to miss:

- **RUM JavaScript.** The plugin adds it to your web assets at build time. Dynatrace recommends OAuth client credentials (scopes `environment-api:rum:read` and `rum:manual-insertion-tags:read`), so each build gets the current version. You can use a local snippet file instead, but you must update it by hand. Never commit the client secret.
- **Backend domains.** List every backend domain the app calls, plus the local address that serves the app: `http://localhost` and `https://localhost` on Android; on iOS, `app://localhost` (Cordova), `ionic://localhost` (Ionic with Cordova) or `capacitor://localhost` (Capacitor).

Inside the WebView, the RUM JavaScript captures page loads and view changes, user actions, `XMLHttpRequest` and `fetch` requests, Core Web Vitals and JavaScript errors.

> **Hybrid apps on RUM on Grail (OneAgent for Mobile 8.353, rollout start December 15, 2026).** Starting with Mobile Agent 8.353 and RUM JavaScript 1.353.2, RUM on Grail supports Cordova, Ionic and Capacitor apps, and native apps that use a WebView. Verify that both versions have reached your app and tenant before relying on it. The support page also lists Cordova CLI 10 and Capacitor 6 as minimum versions.

> <sub>**Sources:** [What's new in OneAgent for Mobile 8.353 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-353) — *"Starting with Mobile Agent 8.353 and JavaScript Agent 1.353.2, RUM on Grail supports Cordova, Ionic, and Capacitor apps along with native apps using a WebView."*; [Initial setup for Cordova, Ionic, and Capacitor frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/cordova/01-initial-setup) — *"The plugin retrieves the RUM JavaScript and injects it into your web assets at build time."*, *"For hybrid frontends like Cordova, a web frontend is automatically added to your environment alongside the mobile frontend."*; [Support and limitations for Cordova, Ionic, and Capacitor (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/cordova/02-support-and-limitations)</sub>

### Xamarin (end of support)

Dynatrace **deprecated** its Xamarin NuGet package (`Dynatrace.OneAgent.Xamarin`) in May 2024, following Microsoft's end of support for the Xamarin SDKs, and **ended support in May 2025**. Existing Xamarin apps should be migrated to .NET and the Dynatrace .NET MAUI package.

### .NET MAUI

.NET MAUI is the successor to Xamarin.Forms and is supported:

1. Create the frontend and download `dynatrace.config.json`. **Latest Dynatrace:** go to **Experience Vitals**, select **Add Frontend**, select **MAUI** as the platform, and complete the wizard to generate the file. The Latest setup page lists .NET 8.0, Android API level 21 and iOS SDK 12 as minimums. **RUM Classic:** create a mobile app in Dynatrace and open **Instrumentation wizard > .NET MAUI**.
2. Add the `Dynatrace.OneAgent.MAUI` NuGet package (from nuget.org) to the native projects of your app.
3. Add `dynatrace.config.json` to your project as described on the MAUI page.
4. Start OneAgent: add `using Dynatrace.MAUI;` and call `Agent.Instance.Start();` on Android and iOS — *"The start method is required for OneAgent to start."* To instrument web requests, pass `Agent.Instance.GetHttpMessageHandler()` to your `HttpClient`.

```bash
dotnet add package Dynatrace.OneAgent.MAUI
```

> **Correction (09/28/2026).** Earlier revisions named the package `Dynatrace.Xamarin` (not a published package; nuget.org returns 404) and described Xamarin as supported and .NET MAUI as "preview". Both statuses were inverted.

> <sub>**Sources:** [Xamarin NuGet package (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/cross-platform-frameworks/xamarin-nuget) — *"we will end support for the Dynatrace Xamarin NuGet package in May 2025."*, [.NET MAUI (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/cross-platform-frameworks/maui), [Initial setup for .NET MAUI frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/maui/01-initial-setup) — *"Select Add Frontend in the upper-right corner."*, *"Complete the wizard to generate your dynatrace.config.json file."*</sub>

### Platform Distribution

Understand which operating systems your mobile users are on. `user.sessions` holds one record per session, so `count()` is a session count. This is especially useful for cross-platform apps to see the iOS-to-Android ratio:

```dql
// Platform distribution across mobile apps -- one user.sessions record per session
fetch user.sessions, from:-24h
| join [fetch user.events, from:-24h | filter in(dt.rum.agent.type, {"android", "ios"}) | summarize n = count(), by:{dt.rum.session.id}], on:{dt.rum.session.id}, fields:{n}
| summarize session_count = count(), by:{os.name}
| sort session_count desc
```

<a id="choosing-approach"></a>

## 7. Choosing the Right Approach

Use the following decision matrix to determine the best instrumentation path for your cross-platform project:

| Criteria | Flutter | React Native | Cordova | Xamarin / MAUI |
|----------|---------|-------------|---------|----------------|
| **New project (our recommendation)** | Recommended | Recommended | Only for an existing web app | .NET MAUI only |
| **Existing project** | If already Flutter | If already RN | If already Cordova | Xamarin: migrate to .NET MAUI |
| **Session replay needed** | Preview (Latest Dynatrace + DPS) | Preview (Latest Dynatrace + DPS) | Not available | Not available (MOBL-08) |
| **Team expertise** | Dart | JavaScript/TypeScript | Web technologies | C# / .NET |
| **Plugin status** | Supported | Supported | Supported; RUM on Grail from 8.353 (§ 6) | .NET MAUI supported; Xamarin end of support (May 2025) |
| **Auto-instrumentation depth** | Deep | Deep | WebView only | Moderate |

### Recommendations

- **Starting a new cross-platform project?** Choose Flutter or React Native. Both have first-class Dynatrace support with the broadest feature coverage.
- **Migrating from Cordova?** Move to React Native for a smoother transition since both use JavaScript. The Dynatrace plugin API is similar.
- **Migrating from Xamarin?** Move to .NET MAUI and the `Dynatrace.OneAgent.MAUI` package; the Xamarin package is past end of support.
- **Need the deepest auto-instrumentation?** Flutter and React Native offer the most comprehensive out-of-the-box instrumentation, including navigation tracking, HTTP call monitoring, and crash reporting. On Flutter some of it still takes code: navigation needs `DynatraceNavigationObserver` (Flutter Step 3), and HTTP calls go through the plugin's wrapper client. Taps need no extra code: the plugin *"automatically captures every tap and reports it as a user interaction event"*. For the data to reach Dynatrace, turn on **User Interactions** for the frontend: **Experience Vitals** > **Overview** > **Mobile** > your frontend > **Settings** > **Enablement and cost control**.

> <sub>**Sources:** [User interactions — Flutter (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/flutter/11-user-interactions) — *"automatically captures every tap and reports it as a user interaction event"*; [Configure user interaction capturing (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/additional-configuration/user-interactions) — *"Under Enablement and cost control, turn on User Interactions"*; [Web request performance — Flutter (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/flutter/06-web-request-performance) — *"a wrapper for Dart's http package that automatically instruments all requests"*</sub>

## Summary

In this notebook you learned:

- **SDK landscape**: Flutter and React Native plugins are the most mature; Cordova remains supported; Xamarin is past end of support (migrate to .NET MAUI).
- **Flutter integration**: Add the `dynatrace_flutter_plugin` dependency, apply `dynatrace.config.yaml` with `dart run dynatrace_flutter_plugin`, and start with `Dynatrace().start(MyApp())`.
- **React Native integration**: Install `@dynatrace/react-native-plugin` (then `pod install` on iOS), register the Dynatrace Babel plugin in `babel.config.js`, run `npx instrumentDynatrace`, and configure via `dynatrace.config.js`.
- **Configuration bridging**: Cross-platform plugins delegate to native iOS/Android SDKs. Each platform needs its own Application ID.
- **Symbolication**: React Native needs a source map upload for readable crash stack traces, and symbolication happens on Latest Dynatrace only (Classic stores the file).
- **Other frameworks**: Cordova and .NET MAUI are supported; Xamarin reached end of support in May 2025.
- **Decision matrix**: Choose your framework based on project status, team expertise, and required monitoring depth.

## Next Steps

Continue to **MOBL-05** to explore custom user actions, manual instrumentation APIs, and advanced tagging strategies for cross-platform mobile apps.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/docs).*</sub>
