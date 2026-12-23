# MOBL-03: Android SDK Setup (Kotlin & Jetpack Compose)

> **Series:** MOBL — Mobile Monitoring | **Notebook:** 3 of 12 | **Created:** February 2026 | **Last Updated:** 12/23/2026

## Overview

This notebook walks through setting up Dynatrace Mobile RUM (Real User Monitoring) for Android applications using the Gradle plugin. It covers both traditional View-based architectures and modern Jetpack Compose UIs, including auto-instrumentation, manual action tracking, and data verification via DQL.

---

## Table of Contents

1. [Creating a Mobile App in Dynatrace](#creating-mobile-app)
2. [Gradle Plugin Setup](#gradle-plugin)
3. [build.gradle Configuration](#build-gradle-config)
4. [Auto-Instrumentation](#auto-instrumentation)
5. [Jetpack Compose Integration](#jetpack-compose)
6. [ProGuard & R8 Configuration](#proguard-r8)
7. [Verifying Data in Dynatrace](#verifying-data)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail, with a mobile frontend created in Experience Vitals (RUM Classic frontends: RUM turned on for the frontend; Section 1) |
| **Minimum versions** | Android API level 23, Gradle 8.0, Android Gradle Plugin 8.1.1, Java 17, Kotlin Gradle plugin 2.2.10 (support page, read 12/15/2026; the 8.351 release note gives 2.2) |
| **Jetpack Compose** | 1.4 – 1.12 (1.12 from OneAgent for Mobile 8.351) |
| **Permissions** | Dynatrace admin access to create mobile applications; `storage:user.events:read`, `storage:smartscape:read` and `storage:buckets:read` for the verification queries |
| **Prior Knowledge** | MOBL-01 and MOBL-02 recommended |

> **OneAgent for Mobile 8.351 (staged rollout from 11/18/2026 — check which agent version your build pulls in).** Breaking change: *"OneAgent for Android requires the Kotlin Gradle plugin minimum version 2.2. Projects using older Kotlin compiler versions must update their Kotlin Gradle plugin to 2.2 or higher."* The same release adds that the Dynatrace Android Gradle plugin *"now supports auto-instrumentation for Jetpack Compose version 1.12"*. The support page now lists Kotlin Gradle plugin 2.2.10 and Compose 1.4 – 1.12 (read 12/15/2026). Builds on agents before 8.351 were documented against Kotlin 2.1.0 until the page changed; if you stay on such an agent, verify your toolchain against its release notes.

> <sub>**Sources:** [Support and limitations — Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/02-support-and-limitations) — *"Android API level 23 Gradle 8.0 Android Gradle Plugin 8.1.1 Java 17 Kotlin Gradle plugin 2.2.10"*, *"Jetpack Compose 1.4 - 1.12"* (minimum versions, read 12/15/2026); [What's new in OneAgent for Mobile 8.351 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-351) — *"OneAgent for Android requires the Kotlin Gradle plugin minimum version 2.2."*, *"The Dynatrace Android Gradle plugin now supports auto-instrumentation for Jetpack Compose version 1.12."*, read 11/11/2026.</sub>

<a id="creating-mobile-app"></a>
## 1. Creating a Mobile App in Dynatrace

Before instrumenting your Android project, you need to register the application in Dynatrace to obtain the **Application ID** and **Beacon URL**.

### Steps

1. **Create the frontend:** open **Experience Vitals**, select **Frontend** in the upper-right corner, select the **Mobile** type, and follow the Frontend creation wizard with **Android** as the platform and a meaningful name (e.g., `My Android App - Production`).
2. From the instrumentation wizard, note:

| Property | Description | Example |
|----------|-------------|----------|
| **Application ID** | Unique identifier for your mobile app in Dynatrace | `abcd1234-5678-efgh-ijkl-mnopqrstuvwx` |
| **Beacon URL** | Endpoint where the agent sends monitoring data | `https://{your-env-id}.bf.dynatrace.com/mbeacon` |

> **Tip:** Keep the Application ID and Beacon URL in a secure location. You will paste them into your `build.gradle.kts` in a later step.

### Optional Configuration

While in the Dynatrace UI, review these settings:

| Setting | Recommendation |
|---------|----------------|
| **Crash reporting** | Enable (captures unhandled exceptions) |
| **User action naming** | Configure meaningful rules for key screens |
| **Session replay** | Enable if you need visual session data (increases data volume) |
| **Data privacy** | Configure according to your organization's requirements |

> **Upgrading a RUM Classic Android frontend?** Turn RUM on for it: **Experience Vitals > Overview > Mobile** → select the frontend → **Settings** → under **Enablement and cost control**, turn on **RUM**. For all mobile frontends at once: **Settings > Collect and capture > Real User Monitoring > Enablement and cost control > Mobile** → **RUM**. The `user.events` / `user.sessions` queries in this series read the data RUM sends to Grail. RUM requires OneAgent for Android 8.329+, and user actions require 8.343+: on an older agent, the user-action queries return no rows.

> <sub>**Sources:** [Initial setup for Android frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/01-initial-setup) — *"Select Frontend in the upper-right corner. Select the Mobile type of frontend."*; [Enable RUM for Android frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/enable-rum-for-android-frontends) — *"If you already monitor your Android frontends with RUM Classic, upgrading to RUM requires only a configuration change."*, *"Under Enablement and cost control , turn on RUM ."*, *"The OneAgent for Mobile version is OneAgent for Android version 8.329+."*, *"user actions require OneAgent for Android version 8.343+"*</sub>

<a id="gradle-plugin"></a>
## 2. Gradle Plugin Setup

The Dynatrace Android Gradle plugin handles bytecode instrumentation at build time. It automatically instruments Activity lifecycle events, network requests, and UI interactions without requiring code changes.

![Android Gradle Plugin](images/android-gradle-plugin.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
**Dynatrace Android Gradle Plugin Build Flow:**
| Step | Component | Description |
|------|-----------|-------------|
| 1 | App Source Code | Your Kotlin/Java source files |
| 2 | Gradle Build | Compilation and resource processing |
| 3 | Dynatrace Plugin | Bytecode instrumentation at build time |
| 4 | Instrumented APK/AAB | Final build artifact with monitoring |
| 5 | Runtime Agent | Sends beacons to Dynatrace cluster |
For environments where SVG doesn't render
-->

### Plugin Management (settings.gradle.kts)

Add the Dynatrace plugin repository to your `settings.gradle.kts`:

```kotlin
// settings.gradle.kts (Plugin Management)
pluginManagement {
    repositories {
        gradlePluginPortal()
        google()
        mavenCentral()
    }
}
```

### Top-Level build.gradle.kts

Apply the Dynatrace plugin in the **top-level** build file (the one in the root project directory), not in the app module. From there the plugin configures the Android subprojects:

```kotlin
// build.gradle.kts (top-level, root project directory)
plugins {
    id("com.android.application") version "8.5.0" apply false
    id("com.dynatrace.instrumentation") version "8.+" apply true
}

dynatrace {
    configurations {
        create("sampleConfig") {
            autoStart {
                applicationId("<YourApplicationID>")
                beaconUrl("<ProvidedBeaconURL>")
            }
        }
    }
}
```

> **Important:** Copy the `applicationId` and `beaconUrl` values from the instrumentation wizard of your mobile app in Dynatrace. The docs recommend `8.+` so Gradle picks up new minor versions automatically; upgrade across a major version by hand, because a new major can contain breaking changes. If your build needs reproducible versions, pin an exact `8.x.y` instead and bump it deliberately.

> **Correction (09/28/2026).** Earlier revisions applied the plugin in the app-level build file and configured it with a `defaultConfig { applicationId(...) }` block plus `variants { register(...) }` overrides. That DSL does not exist. The documented shape is the top-level `dynatrace { configurations { ... } }` block shown here, with the IDs inside `autoStart { }`.

> <sub>**Sources:** [Instrumentation via Dynatrace Android Gradle plugin (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin) — *"You should apply the Dynatrace Android Gradle to the top-level build file"*, [Configure multi-module projects (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/configure-multi-module-projects).</sub>

> **Gradle 9.7 is supported (OneAgent for Mobile 8.345, rollout from 08/11/2026).** The Dynatrace Android Gradle plugin adds *"Support for Gradle version 9.7"*. If your project is pinned below that in `gradle-wrapper.properties`, this removes the plugin as a reason not to move; if you are already on 9.7, use the 8.345 plugin or later. Build 8.345.1 also resolves two ANRs in **Jetpack Compose** instrumentation — one in Compose with Session Replay, one in Compose user-interaction monitoring — worth knowing if Compose instrumentation was deferred on those grounds.

> <sub>**Sources:** [What's new in OneAgent for Mobile 8.345 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-345) — Gradle 9.7 support and the Android 8.345.1 fixes, read 08/28/2026.</sub>

> **Breaking (OneAgent for Mobile 8.349, rollout start 10/06/2026).** *"The debug-only certificate validation option that disabled SSL certificate checks has been removed from the Dynatrace Android Gradle plugin (the certificateValidation property) and the OneAgent for Android SDK ( ConfigurationBuilder#withCertificateValidation )."* *"Builds that still reference it will fail to compile."* Remove `certificateValidation` / `withCertificateValidation` before you upgrade; for trust rules and certificate handling the release note points to Android's Network Security Configuration.

> <sub>**Sources:** [What's new in OneAgent for Mobile 8.349 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-349) — *"Remove all references to this option from your Gradle plugin configuration and OneAgent initialization code before upgrading"*, read 10/29/2026.</sub>

<a id="build-gradle-config"></a>
## 3. build.gradle Configuration

The plugin is configured through **named, variant-specific configurations**. Each configuration is matched to Android build variants by the regex in `variantFilter`, and the plugin cancels the build if a variant has no matching configuration (switch that protection off with `strictMode`).

A typical setup sends debug builds and release builds to two separate mobile apps in Dynatrace:

```kotlin
// build.gradle.kts (top-level)
configure<com.dynatrace.tools.android.dsl.DynatraceExtension> {
    configurations {
        create("debug") {
            variantFilter("[dD]ebug")
            autoStart {
                applicationId("<DebugApplicationID>")
                beaconUrl("<ProvidedBeaconURL>")
            }
        }
        create("prod") {
            variantFilter("[rR]elease")
            autoStart {
                applicationId("<ProductionApplicationID>")
                beaconUrl("<ProvidedBeaconURL>")
            }
        }
    }
}
```

To stop monitoring debug builds entirely, set `enabled(false)` on the debug configuration instead of giving it IDs.

### Configuration Properties

| Property | Where | Description |
|----------|-------|-------------|
| `variantFilter` | configuration | Regex matched (case-sensitive) against the build-variant name; the first matching configuration wins |
| `autoStart { applicationId, beaconUrl }` | configuration | IDs from the instrumentation wizard; OneAgent starts automatically with them |
| `enabled` | configuration | `false` disables monitoring for the variants the configuration matches |
| `userOptIn` | configuration | `true` starts OneAgent in user opt-in mode (see MOBL-09 §4) |
| `crashReporting` | configuration | Crash reporting is **on by default**; `crashReporting(false)` turns it off |
| `hybridWebView { enabled }` | configuration | Hybrid (WebView) monitoring properties live in the `hybridWebView` block |
| `agentBehavior { startupWithGrailEnabled }`, `autoStart { environmentId }` | configuration | RUM on Grail: `startupWithGrailEnabled(true)` routes data through Grail. With it and `hybridWebView { enabled(true) }` set, the Gradle plugin rejects the build if `environmentId` is missing |
| `strictMode` | extension | Controls whether an unmatched variant fails the build |

```kotlin
// RUM Classic: opt-in mode, crash reporting off, hybrid WebView monitoring on -- each is a documented sample
configure<com.dynatrace.tools.android.dsl.DynatraceExtension> {
    configurations {
        create("sampleConfig") {
            userOptIn(true)
            crashReporting(false)
            hybridWebView {
                enabled(true)
                domains(".<domain1>", ".<domain2>")
            }
        }
    }
}
```

For hybrid WebView monitoring on **RUM on Grail** (minimum agent versions: § 4), also add the `autoStart` and `agentBehavior` blocks:

```kotlin
configure<com.dynatrace.tools.android.dsl.DynatraceExtension> {
    configurations {
        create("defaultConfig") {
            autoStart {
                applicationId("YOUR_APPLICATION_ID")
                beaconUrl("YOUR_BEACON_URL")
                environmentId("YOUR_ENVIRONMENT_ID")
            }
            hybridWebView {
                enabled(true)
                domains("http://<your-domain>", "http://localhost")
                httpsDomains("https://<your-domain>", "https://localhost")
            }
            agentBehavior {
                startupWithGrailEnabled(true)
            }
        }
    }
}
```

> <sub>**Sources:** [WebView instrumentation for Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/11-webview-instrumentation) — *"Specify enabled true and list all domains your WebView loads, including localhost if you serve local content. Also add the agentBehavior and autoStart blocks that RUM requires"*</sub>

> **Warning:** Never commit real Application IDs or Beacon URLs to public repositories. Use environment variables or a `local.properties` file excluded from version control.

> <sub>**Sources:** [Configure plugin for instrumentation processes (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/configure-plugin-for-instrumentation), [Adjust OneAgent configuration (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/adjust-oneagent-configuration) — *"All properties related to hybrid application monitoring are part of HybridWebView DSL, so configure them via the hybridWebView block."*, [Configure monitoring capabilities (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/monitoring-capabilities) — *"You can deactivate crash reporting with the crashReporting property."*; [Migrate hybrid Android apps from RUM Classic (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/12-migration) — *"Set startupWithGrailEnabled in the agentBehavior block and environmentId in the autoStart block. The Dynatrace Android Gradle plugin rejects the build if environmentId is missing when startupWithGrailEnabled and hybridWebView.enabled are set to true."*</sub>

<a id="auto-instrumentation"></a>
## 4. Auto-Instrumentation

The Dynatrace Gradle plugin automatically instruments the following interactions at build time -- no code changes required:

### Automatically Detected

| Category | What Is Captured | Notes |
|----------|------------------|-------|
| **Activity lifecycle** | `onCreate`, `onStart`, `onResume`: the time of each lifecycle state until the Activity is visible (app start, activity display, activity redisplay) | Shown as lifecycle events in the user action waterfall |
| **Fragments** | Not auto-instrumented yet. For the plugin's `fragment` lifecycle sensor: *"The default value is false (will be changed when Fragment instrumentation is available)."* | In the New RUM Experience, *"For Fragments, Jetpack Compose screens, or other UI components, views can be captured manually"* with `Dynatrace.startView(...)` |
| **Button clicks** | `View.OnClickListener` events | Captured with view ID and text |
| **Jetpack Compose** | `Modifier.clickable`, `combinedClickable`, `toggleable`, `swipeable`, `pullRefresh`, `Slider`/`RangeSlider`, `HorizontalPager` | Enabled by default from plugin 8.271 |
| **RecyclerView taps** | Item click events in lists | Requires standard click listeners |
| **OkHttp requests** | HTTP/HTTPS calls via OkHttp 3, 4 and 5 | Headers injected for distributed tracing |
| **HttpURLConnection** | Standard Java HTTP calls | Auto-correlated to user actions |
| **WebView actions** | Page loads and JS interactions | Requires `hybridWebView { enabled(true) }` |

> **RUM on Grail:** hybrid WebView monitoring on RUM on Grail needs Mobile Agent 8.353+ and JavaScript Agent 1.353.2+ (OneAgent for Mobile 8.353, rollout from 12/15/2026; verify both have reached your app and tenant), and the RUM JavaScript must be present in the HTML the WebView loads. On Android, also add the `agentBehavior` and `autoStart` blocks that RUM requires. Until then, the hybrid setup above remains the working path.
>
> <sub>**Sources:** [What's new in OneAgent for Mobile 8.353 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-353) — *"Starting with Mobile Agent 8.353 and JavaScript Agent 1.353.2, RUM on Grail supports Cordova, Ionic, and Capacitor apps along with native apps using a WebView."*; [WebView instrumentation for Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/11-webview-instrumentation) — *"The RUM JavaScript must be present in the HTML your WebView loads to monitor web requests, JavaScript errors, and user interactions."*; *"Also add the agentBehavior and autoStart blocks that RUM requires"*</sub>

### How It Works

1. **Build time:** The Gradle plugin applies bytecode instrumentation to compiled classes.
2. **Runtime:** The Dynatrace agent initializes automatically on `Application.onCreate()`.
3. **User actions:** Each Activity load or tap generates a user action with child events (network calls, errors).
4. **Beacons:** Collected data is sent to the Dynatrace cluster via the beacon URL.

> **Note:** Auto-instrumentation covers both `View`-based layouts (XML layouts and Activities) and Jetpack Compose. Fragments are not auto-instrumented (see the table above). Jetpack Compose auto-instrumentation is enabled by default from Dynatrace Android Gradle plugin 8.271. See the next section for when manual actions still help.

> <sub>**Sources:** [Configure monitoring capabilities (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/monitoring-capabilities) — Activity lifecycle row: *"For activities, Dynatrace reports the time of each entered lifecycle state until the activity is visible."* and *"If available, the timestamps of lifecycle callbacks are displayed in the user action waterfall analysis and are marked as a lifecycle event."* Fragments row: [LifecycleSensors (DT Android Gradle plugin DSL reference)](https://docs.dynatrace.com/javadoc/oneagent/android/gradle-plugin/dsl/com.dynatrace.tools.android.dsl.LifecycleSensors.html) — *"Specifies if the sensor for the class Fragment is enabled."*; [App performance for Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/05-app-performance) — *"For Fragments, Jetpack Compose screens, or other UI components, views can be captured manually"*</sub>

<a id="jetpack-compose"></a>
## 5. Jetpack Compose Integration

**Jetpack Compose is auto-instrumented.** From Dynatrace Android Gradle plugin 8.271, the plugin instruments Compose interactions by default -- `Modifier.clickable`, `Modifier.combinedClickable`, `Modifier.toggleable`, `Modifier.swipeable`, `Modifier.pullRefresh`, `Slider` / `RangeSlider` and `HorizontalPager` -- so ordinary taps, toggles and swipes are captured without code. Session Replay supports Jetpack Compose 1.4+ from OneAgent for Android 8.325.

> **Correction (09/28/2026).** Earlier revisions said Compose taps and navigation could not be detected automatically and told readers to wrap every `onClick` in `enterAction` / `leaveAction`. On plugin 8.271+ that duplicates the automatically captured actions. Use manual actions only for the business-level pattern below.

> <sub>**Sources:** [Instrument Android apps (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-android-app) — *"Jetpack Compose auto-instrumentation is enabled by default starting with Dynatrace Android Gradle plugin version 8.271."*, [Configure monitoring capabilities (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/monitoring-capabilities), [Session Replay on Android (DT docs)](https://docs.dynatrace.com/classic/observe/session-replay/session-replay-android) — *"Jetpack Compose version 1.4+ is supported starting with OneAgent for Android version 8.325."*</sub>

### Business-Level Actions Spanning Several Interactions

Manual actions are still the right tool when one **business step** spans several interactions or asynchronous work -- a checkout, a search that fans out, a multi-screen form. Use `Dynatrace.enterAction()` and `action.leaveAction()` around the whole step:

> **New RUM experience:** the Android API reference marks `enterAction` and `DTXAction` (including action-scoped `reportValue` / `reportEvent` / `reportError`) *"only supported for RUM Classic"*. To start an API-triggered user action on the New RUM experience, use `Dynatrace.createUserAction(UserActionConfiguration)` (Android) or `Dynatrace.createUserAction(configuration:)` (Swift). The samples below are the RUM Classic calls.
>
> <sub>**Sources:** [Dynatrace class (Android Javadoc)](https://docs.dynatrace.com/javadoc/oneagent/android/agent/com/dynatrace/android/agent/Dynatrace.html) — *"Note: This feature is only supported for RUM Classic."*; [DTXAction (Android Javadoc)](https://docs.dynatrace.com/javadoc/oneagent/android/agent/com/dynatrace/android/agent/DTXAction.html) — *"This interface provides functionality to create (child) actions, report events/values/errors and tracing web requests in RUM Classic."*; [User actions — Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/10-user-actions) — *"Pass a UserActionConfiguration with a custom name that describes the workflow you are tracking."*; [User actions — iOS (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/ios/10-user-actions) — *"Pass a DTXUserActionConfiguration with a custom name that describes the workflow you track."*</sub>

```kotlin
import com.dynatrace.android.agent.Dynatrace

@Composable
fun ProductListScreen() {
    LazyColumn {
        items(products) { product ->
            ProductCard(
                product = product,
                onClick = {
                    // Manual action for Compose interactions
                    val action = Dynatrace.enterAction("Tap on ${product.name}")
                    navigateToDetail(product.id)
                    action.leaveAction()
                }
            )
        }
    }
}
```

### When a Manual Action Adds Value

| Pattern | Example | Why manual |
|---------|---------|------------|
| **Multi-step flow** | `enterAction("Checkout flow")` | One action for a flow that spans screens |
| **Async business step** | `enterAction("Search: $query")` | Duration should include the coroutine, not just the tap |
| **Named business outcome** | `enterAction("Submit Order")` | A stable business name for dashboards, independent of UI labels |

### Nested Actions with Network Calls

If an action triggers a network request, the Dynatrace agent automatically correlates the HTTP call as a child of the open action:

```kotlin
@Composable
fun CheckoutButton(cartId: String) {
    Button(onClick = {
        val action = Dynatrace.enterAction("Tap Checkout")
        viewModel.submitOrder(cartId) // OkHttp call auto-linked
        action.leaveAction()
    }) {
        Text("Checkout")
    }
}
```

### Coroutine-Safe Pattern

When using Kotlin coroutines, ensure `leaveAction()` is called after the async work completes:

```kotlin
fun onSearchClicked(query: String) {
    val action = Dynatrace.enterAction("Search: $query")
    viewModelScope.launch {
        try {
            val results = repository.search(query)
            _state.value = SearchState.Success(results)
        } catch (e: Exception) {
            action.reportError("Search failed", e)
            _state.value = SearchState.Error(e.message)
        } finally {
            action.leaveAction()
        }
    }
}
```

> **Tip:** Always call `leaveAction()` in a `finally` block to avoid orphaned actions that can skew session data.

<a id="proguard-r8"></a>
## 6. ProGuard & R8 Configuration

**With R8 (the default), you add nothing.** OneAgent for Android and its transitive dependencies ship their own keep rules for R8, and R8 applies them. Two cases need attention:

| Situation | What to do |
|-----------|-----------|
| A **third-party obfuscator** instead of R8 | Configure it to honor OneAgent's keep rules — otherwise you can get runtime errors from incorrectly obfuscated classes |
| AGP features that **filter dependency keep rules** (for example `ignoreFrom`) | Make sure OneAgent's rules are not filtered out |

A blanket `-keep class com.dynatrace.** { *; }` is not required with R8; add it only if a third-party tool cannot read the shipped rules.

> **R8 full mode needs the newest OneAgent for Mobile 8.349 build or later.** The 8.349 release notes list the fix: *"Resolved an issue with the Room library (androidx.room:room-runtime) that prevents OneAgent for Android from recording events when apps are built with R8 full mode (android.enableR8.fullMode=true). R8 full mode is enabled automatically with Android Gradle Plugin 9.0 or higher."* The note names no build, and Maven Central lists two 8.349 builds (8.349.1 and 8.349.2), so take the newest 8.349 build or a later release. An app moved to AGP 9 on an older agent can therefore build cleanly and send nothing. Check the agent version before you upgrade AGP; on AGP 8 with full mode off, earlier agents are unaffected.

### Mapping Files for Crash Deobfuscation

Readable Android stack traces need the build's `mapping.txt` in Dynatrace. Upload it for **every released version** — through the UI, or from CI with the Mobile Symbolication API:

```bash
# token scope: DssFileManagement
curl -X PUT "https://{your-environment-id}.live.dynatrace.com/api/config/v1/symfiles/{applicationId}/{packageName}/ANDROID/{versionCode}/{versionName}" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: text/plain" \
  --data-binary @app/build/outputs/mapping/release/mapping.txt
```

**On the latest Dynatrace RUM, use the Deobfuscation API instead.** The Mobile Symbolication API page now says *"To manage symbol and mapping files for the new RUM experience, see the Deobfuscation API."* That platform API takes a platform token or OAuth token with `deobfuscation:symbol-files:write`, and puts the platform first in the path:

```bash
# platform token scope: deobfuscation:symbol-files:write
curl -X PUT "https://{your-environment-id}.apps.dynatrace.com/platform/rum/deobfuscation/v1/symbol-files/mobile/ANDROID/{dtRumAppId}/{packageName}/{versionCode}/{versionName}" \
  -H "Authorization: Bearer {platform-token}" \
  -H "Content-Type: text/plain" \
  --data-binary @app/build/outputs/mapping/release/mapping.txt
```

The same API lists, pins and deletes symbol files, reports the storage quota, and returns the deobfuscated stack trace of a stored event. The classic call above still serves RUM Classic frontends.

The classic upload limit is 100 MiB per file (500 MiB uncompressed). A crash from a version with no mapping file stays obfuscated, so make the upload part of the release pipeline rather than a manual step. MOBL-06 covers crash analysis.

> <sub>**Sources:** [agent-android versions (Maven Central)](https://repo1.maven.org/maven2/com/dynatrace/agent/agent-android/); [Support and limitations — Android (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/02-support-and-limitations) — *"OneAgent for Android and its transitive dependencies provide ProGuard rules designed for R8. If you use third-party obfuscation tools instead of R8, you are responsible for configuring them to honor the required keep rules."*; [Mobile Symbolication API — PUT upload file (DT docs)](https://docs.dynatrace.com/latest/reference/api-config-v1/rum/symfiles-application-id-package-name-os-version-code-version-name-put) — *"you need an access token with DssFileManagement scope"*; [Mobile Symbolication API (DT docs)](https://docs.dynatrace.com/latest/reference/api-config-v1/rum) — *"The Mobile Symbolication API enables you to manage the Android mapping and iOS/tvOS symbol extract files needed to interpret the mobile stack traces when they arrive to Dynatrace."*, and the pointer quoted above; [Upload a mobile symbol file — Deobfuscation API (DT docs)](https://docs.dynatrace.com/latest/reference/platform-services/platform-rum-deobfuscation-v1/symbol-files-mobile-platform-dt-rum-app-id-package-name-version-code-version-name-put) — *"you need a platform token or OAuth access token with deobfuscation:symbol-files:write scope"*, *"the accepted content types depend on the platform, such as plain text or a zip archive for Android."*; [Deobfuscation API (DT docs)](https://docs.dynatrace.com/latest/reference/platform-services/platform-rum-deobfuscation-v1); [What's new in OneAgent for Mobile 8.349 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent-mobile/sprint-349) — the R8 full mode fix quoted above; all re-read 11/11/2026, and the symbol-file quotes re-read 12/10/2026.</sub>

<a id="verifying-data"></a>
## 7. Verifying Data in Dynatrace

After building and running your instrumented Android app, use the following DQL queries to verify that monitoring data is arriving in Dynatrace.

```dql
// Find Android mobile applications
// PREFERRED -- Smartscape. FRONTEND carries both mobile and web apps, so the
// frontend.type filter is what narrows this to mobile.
smartscapeNodes "FRONTEND"
| filter frontend.type == "mobile"
| filter contains(name, "Android", caseSensitive: false)
    or contains(toString(tags), "Android", caseSensitive: false)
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
// | filter contains(toString(entity.name), "Android") or contains(toString(tags), "Android")
// | fields entity.name, id, tags
// | sort entity.name asc
```

The query above searches for mobile application entities with "Android" in their name or tags. If your app appears in the results, the Dynatrace environment is aware of it.

Next, check whether the app is sending user action data:

```dql
// Recent Android user actions (last hour)
fetch user.events, from:-1h
| filter in(dt.rum.agent.type, {"android", "ios"}) and os.name == "Android"
| filter characteristics.has_user_action
| summarize action_count = count(), by:{frontend.name, ui_element.detected_name, interaction.type}
| sort action_count desc
| limit 20
```

This query shows the most frequent user actions reported from Android devices in the last hour. Look for:

- **Load actions** from Activity lifecycle (auto-instrumented)
- **Tap actions** from button clicks or Compose `enterAction()` calls (RUM Classic)
- **Custom actions** from your manual instrumentation

Finally, verify the full range of event types being captured:

```dql
// Android app event-type inventory -- one count per event characteristic.
// Select event types with the stable characteristics.has_* flags, not characteristics.classifier
// (corrected 11/11/2026): the dictionary calls classifier "not intended for query usage" and
// lists it as experimental (User events page, Semantic Dictionary 1.353). The flags can overlap
// (a failed request is both a request and an error), so the columns need not add up to total_events.
fetch user.events, from:-1h
| filter in(dt.rum.agent.type, {"android", "ios"}) and os.name == "Android"
| summarize {total_events = count(),
    user_actions = countIf(characteristics.has_user_action == true),
    requests = countIf(characteristics.has_request == true),
    errors = countIf(characteristics.has_error == true),
    crashes = countIf(characteristics.has_crash == true),
    anrs = countIf(characteristics.has_anr == true),
    app_starts = countIf(characteristics.has_app_start == true)}
```

### What the Data Looks Like

Mobile RUM data is stored in the Grail `user.events` and `user.sessions` stores, not in `bizevents`. Each `user.events` record carries `characteristics.*` flags that name its event type -- for example `characteristics.has_user_action`, `has_request`, `has_crash`, `has_anr`, `has_app_start`, and `has_error` (with `characteristics.is_api_reported` for errors reported through the SDK). The inventory query above counts each flag. The flags can overlap -- a failed request carries both `has_request` and `has_error` -- so the counts need not add up to the total.

> **Correction (11/11/2026).** Earlier revisions grouped by `characteristics.classifier`. The User events dictionary page describes it as *"Used for internal optimization when storing the data and not intended for query usage."*, and lists it as `experimental` (Semantic Dictionary 1.353). The field is populated (on the validation tenant on 11/11/2026 it was set on every user event), but the page does not intend it for queries, so select with the stable `has_*` flags.

> <sub>**Sources:** [User events (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/rum/user-events) — *"Used for internal optimization when storing the data and not intended for query usage."*. **Dictionary:** `characteristics.classifier` (`experimental`), `characteristics.has_user_action`, `has_request`, `has_error`, `has_crash`, `has_anr`, `has_app_start` (`stable`), read 12/09/2026.</sub>

> **Correction (09/28/2026).** Earlier revisions listed `com.dynatrace.mobile.*` event types. Those do not exist; mobile events are typed by the `characteristics.*` flags above (semantic dictionary models `rum_mobile_user_action`, `rum_request`, `rum_crash`, `rum_anr`, `rum_app_start`, `rum_api_reported_error`, read 09/28/2026).

### Troubleshooting Checklist

If no data appears:

| Check | Action |
|-------|--------|
| **RUM on the frontend** | Frontend created in Experience Vitals; a RUM Classic frontend needs RUM turned on (Section 1) — with it off, `user.events` stays empty for this app; RUM needs OneAgent for Android 8.329+, and user actions 8.343+ — on an older agent the user-action query above returns no rows |
| **Application ID** | Verify it matches the Dynatrace mobile app configuration |
| **Beacon URL** | Confirm the URL is reachable from the device/emulator |
| **Network access** | Ensure the device has internet connectivity |
| **Plugin applied** | Verify `com.dynatrace.instrumentation` appears in Gradle sync output |
| **Build variant** | Confirm the correct variant config (debug vs. release) is active |
| **userOptIn** | If set to `true`, OneAgent collects nothing until the app calls `Dynatrace.applyUserPrivacyOptions(UserPrivacyOptions.builder().withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)...build())` after the user consents (MOBL-09 §3) |

> <sub>**Sources:** [enable-rum-for-android-frontends (DT docs)](https://docs.dynatrace.com/latest/observe/mobile/android/enable-rum-for-android-frontends) — *"The OneAgent for Mobile version is OneAgent for Android version 8.329+."* and *"user actions require OneAgent for Android version 8.343+"*</sub>

---

## Summary

In this notebook, you learned:

- How to create and configure a mobile application in the Dynatrace UI
- How to apply the Dynatrace Android Gradle plugin in the top-level `build.gradle.kts` and configure variant-specific configurations
- The full range of auto-instrumented interactions (Activities, clicks, HTTP requests)
- That Jetpack Compose is auto-instrumented from plugin 8.271, and when a manual business-level action still helps
- That R8 keep rules ship with the agent, and that mapping files must be uploaded for every release
- How to verify Android monitoring data using DQL queries

---

## Next Steps

| Next Notebook | Topic |
|---------------|-------|
| **MOBL-04** | Cross-Platform Frameworks |
| **MOBL-05** | User Action Tracking |

---

## References

- [Instrument Android apps (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/instrument-android-app)
- [Dynatrace Mobile RUM Overview](https://docs.dynatrace.com/latest/observe/mobile/mobile-frontends)
- [Instrumentation via Dynatrace Android Gradle plugin (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin)
- [Configure plugin for instrumentation processes (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-gradle-plugin/configure-plugin-for-instrumentation)
- [OneAgent SDK for Android (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-oneagent-sdk/oneagent-sdk-for-android)
- [Manual instrumentation with OneAgent SDK for Android (DT docs)](https://docs.dynatrace.com/classic/observe/mobile/android-oneagent-sdk/manual-instrumentation)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
