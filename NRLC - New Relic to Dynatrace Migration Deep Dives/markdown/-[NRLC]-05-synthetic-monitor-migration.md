# NRLC-05: Synthetic Monitor Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 5 of 9 | **Created:** April 2026 | **Last Updated:** 12/23/2026

## Overview

New Relic has seven synthetic monitor types: Ping, Simple Browser, Step, Scripted Browser, Scripted API, Certificate Check, and Broken Links. Dynatrace offers HTTP, Browser, and Multi-step HTTP monitors. This deep dive maps the NR types to their DT equivalents, covers locations and credentials, and flags the scripted monitors that drive most of the manual migration effort.

**Where the effort goes:** Ping, Simple Browser and Certificate Check monitors are quick to re-create from their settings. Broken Links monitors have no direct equivalent and become a fixed list of requests. Step monitors are re-recorded. Scripted API and Scripted Browser monitors are rebuilt by hand, script by script. Locations and secrets are re-entered for every monitor.

---

## Table of Contents

1. [Synthetic Type Mapping](#type-map)
2. [Ping → HTTP Monitor](#ping)
3. [Simple Browser → Browser Monitor](#browser)
4. [API (Multi-step) → Multi-step HTTP Monitor](#api)
5. [Scripted Browser and Step → Browser Monitor](#step)
6. [Location Mapping](#locations)
7. [Authentication & Secrets](#auth)
8. [Validation Pattern](#validation)
9. [Runbook: Synthetic-Only Migration](#runbook-synthetics)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers migrating synthetic monitors |
| **Standalone** | This notebook is self-contained for synthetic migration. No required prerequisite reading. |
| **Optional depth** | NRLC-08 (validation), NRLC-09 (end-to-end runbook, configuration as code) |
| **NR access** | Read scope on Synthetics |
| **DT access** | Synthetic create permission; private location IDs if used |

<a id="embedded-context"></a>
## Embedded Context — Location & Credential Resolution

Synthetic monitors don't contain NRQL queries, so there's no translation context. The standalone considerations are **location mapping** and **credential re-entry**.

### Public location lookup (run at migration time)

```bash
# List the DT location IDs to remap monitors to.
# Classic Environment API v2 endpoint: access token (dt0c01.*) with
# the syntheticLocations.read scope, sent as Api-Token — not a platform token.
curl -H "Authorization: Api-Token $DT_API_TOKEN" \
  https://<tenant>.live.dynatrace.com/api/v2/synthetic/locations
```

Use the returned IDs to fill in `locations[]` for each monitor (§6).

> **Platform alternative (early adopter):** `GET https://<tenant>.apps.dynatrace.com/platform/synthetic/v1/locations?type=PUBLIC` with a platform token holding `synthetic:locations:read` — Dynatrace recommends migrating to it, and documents all of its endpoints as Early Adopter — they *"can change in non-compatible ways"*. The classic call keeps working.
>
> <sub>**Sources:** [GET locations — platform API (DT docs)](https://docs.dynatrace.com/latest/reference/platform-synthetic-v1/locations-get) — *"The response includes all matching public and private locations available for your environment."*; [Access control — Synthetic (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-access-control) — *"Dynatrace recommends migrating to the Synthetic platform permissions and the Synthetic Platform API"*; *"All Synthetic Platform API endpoints are currently in Early Adopter maturity."*; *"can change in non-compatible ways"*</sub>

> <sub>**Sources:** [GET all locations (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/synthetic/synthetic-locations-get) — *"To execute this request, you need an access token with `syntheticLocations.read` scope."*</sub>

### Credential migration checklist

Every synthetic monitor that uses authentication needs its secrets re-entered in DT — not migrated:

| Auth Type | NR Storage | DT Storage |
|-----------|-----------|------------|
| Bearer token | Inline in script | DT credentials vault |
| Basic auth | Inline | DT credentials vault |
| OAuth client secret | Inline | DT credentials vault |
| API key in header | Inline | DT credentials vault |

Read each monitor's authentication from the New Relic monitor settings or script, and rebuild it in Dynatrace (§7).

<a id="type-map"></a>
## 1. Synthetic Type Mapping

| NR Type | DT Type | Manual Effort |
|---------|---------|---------------|
| Ping | HTTP Monitor | Low — copy the settings (§2) |
| Simple Browser | Browser Monitor, single URL | Low — copy the settings (§3) |
| Scripted API | Multi-step HTTP Monitor | **High — rebuild the script logic by hand (§4)** |
| **Certificate Check** | HTTP Monitor with certificate-expiry verification (`certificateExpiryDateConstraint` in script mode) | Low — but it alerts differently, see below |
| **Broken Links** | Multi-step HTTP Monitor with one request per link | Medium — no direct equivalent, see below |
| Step | Browser Monitor (clickpath) | Medium — re-record the steps (§5) |
| Scripted Browser | Browser Monitor (clickpath) | **High — 30–60 min per script (§5)** |

**Certificate Check.** New Relic's `certificate_expiration` is the number of remaining days that triggers a monitor *failure*. In Dynatrace, the option **Generate a problem if the SSL certificate expires within the next n days** opens a problem, but *"this problem is generated without failing the monitor or affecting monitor availability"*. So the alert still arrives, and the availability figure no longer drops. The number of days must be 100 or less.

**Broken Links.** A New Relic Broken Links monitor takes one URL and tests the links it finds there. A Dynatrace HTTP monitor checks the requests you list, so export the current link list from the NR results, keep the links that matter, and add one request for each. New links on the page are not picked up: review the list when the page changes, or move link checking into your release pipeline.

> <sub>**Sources:**</sub>
> - <sub>[Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"this problem is generated without failing the monitor or affecting monitor availability"*</sub>
> - <sub>[newrelic_synthetics_cert_check_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_cert_check_monitor.html.markdown) — *"The desired number of remaining days until the certificate expires to trigger a monitor failure."*</sub>
> - <sub>[newrelic_synthetics_broken_links_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_broken_links_monitor.html.markdown), [http_monitor resource (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/http_monitor.md) for the rule type name</sub>
> - <sub>**Derived:** the Broken Links approach follows from the HTTP monitor's fixed request list</sub>

<a id="ping"></a>
## 2. Ping → HTTP Monitor

| NR Field | DT Field |
|----------|----------|
| `name` | `name` |
| `uri` | `requests[0].url` |
| `period` (NR: 1, 5, 10, 15, 30 min; 1, 6, 12, 24 h) | `frequencyMin` (classic HTTP monitor): every 1, 2, 5, 10, 15, 30 or 60 min in the UI, while the Synthetic API v1 (`POST /api/v1/synthetic/monitors`) accepts 5, 10, 15, 30 and 60; the Early Adopter v2 endpoint (`POST /api/v2/synthetic/monitors`) defaults HTTP monitors to 1 minute. The Synthetic app offers 5, 10, 15 and 30 min and 1, 2 and 4 h. Remap 6-hour, 12-hour and daily monitors by hand on either surface; a 1-minute monitor maps to a classic monitor set in the UI or created through the v2 API |
| `locations[]` | `locations[]` (map each one, §6) |
| Validation string (`validation_string`) | A **Text contains** constraint, set to **Pass if** (`patternConstraint` rule). Checks the first 50 KB of the response body, case-sensitive |
| Verify SSL (`verify_ssl`) | On in NR: leave **Accept any SSL certificate** off, which is the default. Off in NR: turn it on |
| Bypass HEAD request (`bypass_head_request`) | The request's HTTP method. NR sends a HEAD request first unless this is on; a Dynatrace request uses the one method you choose. Use `GET` unless the target needs `HEAD` |
| Redirect is failure (`treat_redirect_as_failure`) | Turn **Follow redirects** off, and validate the response status code so that a 3xx fails |
| Custom headers (`custom_header`) | **Set additional HTTP headers**; put secret values in the credential vault (§7) |

**Output:** a single-request HTTP monitor that runs from the locations you set on the mapped frequency.

> <sub>**Sources:** [newrelic_synthetics_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_monitor.html.markdown) — *"Monitor should skip default HEAD request and instead use GET verb in check."*, *"Valid values are EVERY_MINUTE, EVERY_5_MINUTES, EVERY_10_MINUTES, EVERY_15_MINUTES, EVERY_30_MINUTES, EVERY_HOUR, EVERY_6_HOURS, EVERY_12_HOURS, or EVERY_DAY."*; [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"You can choose a frequency of every 5, 10, 15, or 30 minutes; or 1, 2, or 4 hours."*; [Configure HTTP monitors (DT docs, Classic)](https://docs.dynatrace.com/classic/observe/synthetic/http-monitors/configure-http-monitors-classic) — *"every 1, 2, 5, 10, 15, 30, or 60 minutes"*; [Add Monitor — Synthetic API v1 (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v1/synthetic/synthetic-monitors-post) — *"You can use one of the following values: 5, 10, 15, 30, and 60."*; [Create Monitor — v2 (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/synthetic/synthetic-monitors-post) — *"Default value depends on the monitor type (1 minute for MULTI_PROTOCOL and HTTP, 15 minutes for BROWSER)."*</sub>

<a id="browser"></a>
## 3. Simple Browser → Browser Monitor

Create a browser monitor with a single Navigate step. Name, URL, frequency and locations map as in §2, and the NR validation string becomes a content validation rule on the step. If the NR monitor runs on several browsers or devices, create one Dynatrace monitor per **Device profile** you still need. The browser engine differences:

| Aspect | NR | DT |
|--------|----|----|
| Browser engine | Chromium-based | Chrome user agent on public and private locations ([browser monitors (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-configure-browser-monitors)) |
| Page load metrics | first-paint, DCL, LCP, etc. | LCP, FCP, TBT, CLS, page load (DT W3C-aligned) |
| RUM injection | optional | optional (separate from synthetic; DT RUM is its own module) |

Migration is structural; the metrics are roughly equivalent but not bit-identical (different timing methodologies). Document this for any dashboard that compared NR/DT browser timings during dual-run.

> <sub>**Sources:** [Create and configure a browser monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-configure-browser-monitors), [Browser clickpath steps (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/browser-clickpath-steps) — *"To create a browser monitor, it's enough to provide a single Navigate step"*, [newrelic_synthetics_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_monitor.html.markdown).</sub>

<a id="api"></a>
## 4. API (Multi-step) → Multi-step HTTP Monitor

NR API monitors are JS scripts with multiple `$http.get/post/...` calls and chained variable extraction. DT Multi-step HTTP monitors use a declarative request chain.

There is no import for the script, so rebuild it:

1. Read the NR JS script statement by statement
2. Rebuild each `$http.*` call as a DT request step
3. Rebuild response parsing and chained variables (e.g., `var token = response.body.token; ...next request uses token`) with pre- and post-execution scripts, which allow *"parsing the response, modifying the request URL, or skipping requests under certain conditions"*
4. Turn each `assert` into a response constraint (status code, text or regular expression). Where the check needs logic, use `api.fail()` in a post-execution script, which also sets the failure message
5. Move every secret in the script to the credential vault (§7)

**Check these scripts first,** because they take the longest: scripts that import npm modules, and scripts that decide at run time how many requests to send. A Dynatrace HTTP monitor runs the requests you list, and its scripts work around those requests. Where the logic doesn't fit that model, split the script into several monitors, or keep it as a scheduled job of your own.

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor).</sub>

<a id="step"></a>
## 5. Scripted Browser and Step → Browser Monitor

**This is the migration's biggest manual cost.**

NR Scripted Browsers use a Selenium-style JS DSL with arbitrary code:

```javascript
$browser.get('https://example.com/login')
  .then(() => $browser.findElement($driver.By.name('username')).sendKeys('user'))
  .then(() => $browser.findElement($driver.By.name('password')).sendKeys('pass'))
  .then(() => $browser.findElement($driver.By.name('submit')).click())
  .then(() => $browser.waitForAndFindElement($driver.By.id('dashboard'), 5000));
```

DT Browser Monitors use a **clickpath** model: a sequence of typed steps (Navigate, Click, Tap, Keystroke, Select option, JavaScript, Cookie).

**Migration approach:**

1. Write down what the script proves, not how it does it. Drop steps that only work around old page behavior.
2. Record the user journey with the Dynatrace Synthetic Recorder, a Chrome extension, or add the steps by hand.
3. Turn each assertion in the script into a **Validate content** rule on the matching step.
4. Replace `waitFor…` calls with the step's **Condition to consider this step as done**.
5. Use a JavaScript step for what the recorder can't express, such as generated input values.
6. During a 1-week dual-run, confirm that the new clickpath catches the same regressions.

**Effort estimate:** ~30–60 min per scripted browser monitor, depending on complexity.

### Step monitors

A New Relic Step monitor is already a list of typed steps, so it is quicker to rebuild than a script:

| NR step type | DT clickpath |
|--------------|--------------|
| `NAVIGATE` | Navigate |
| `CLICK_ELEMENT` | Click (Tap on a mobile device profile) |
| `TEXT_ENTRY` | Keystroke |
| `SECURE_TEXT_ENTRY` | Keystroke with **Type credentials**, from the credential vault |
| `SELECT_ELEMENT` | Select option |
| `ASSERT_TEXT`, `ASSERT_ELEMENT` | **Validate content** rule on the step |
| `ASSERT_TITLE`, `ASSERT_MODAL`, `DISMISS_MODAL`, `DOUBLE_CLICK_ELEMENT`, `HOVER_ELEMENT` | No step type of its own. Use a JavaScript step, or leave it out if the journey works without it |

> <sub>**Sources:**</sub>
> - <sub>[Browser clickpath steps (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/browser-clickpath-steps)</sub>
> - <sub>[Record a browser clickpath (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/clickpath-synthetic-app-browser-monitor)</sub>
> - <sub>[Steps: waiting time, validation, thresholds (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/steps-waiting-time-validation-thresholds)</sub>
> - <sub>[newrelic_synthetics_step_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_step_monitor.html.markdown)</sub>
> - <sub>**Derived:** the step table pairs the two documented lists of step types</sub>

<a id="locations"></a>
## 6. Location Mapping

There is no one-to-one table between New Relic and Dynatrace public locations. Build your own before you create the first monitor:

1. List the NR locations your monitors use, and how many monitors use each.
2. Get the Dynatrace location IDs from `GET /api/v2/synthetic/locations` (see the embedded context above).
3. For each NR location, choose the nearest Dynatrace location that serves the same users. Write the pair down and use it for every monitor.
4. Expect response times to shift when the location or its cloud provider changes. Take a new baseline instead of comparing the numbers with New Relic's.

**Private locations:**

| NR Private Location | DT Private Location |
|--------------------|--------------------|
| Minion installation in your VPC | ActiveGate with synthetic capability |

Private locations require DT ActiveGate setup (see Dynatrace docs). Set them up first, so that their IDs exist when you create the monitors.

<a id="auth"></a>
## 7. Authentication & Secrets

**Credentials never auto-migrate.** This includes:

- Bearer tokens / API keys in headers
- Basic auth username + password
- Cookie values
- OAuth client secrets

Store each secret in the DT credentials vault and reference it from the monitor. In an HTTP monitor's URL, header value or request body, the reference looks like `{CREDENTIALS_VAULT-0000000000000000|token}` (or `|username`, `|password`). HTTP monitors support Basic, NTLM and Kerberos authentication as a setting; a bearer token goes in a header.

**Check who owns the credential.** A credential you create inside a monitor is *owner-only*: colleagues can't edit the parts of the monitor that use it. For monitors a team maintains, create a shared credential in the vault first.

Document every secret in the migration's secret-rotation runbook so nothing gets missed during cutover.

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"Use HTTP headers to implement bearer or token authentication"*.</sub>

<a id="validation"></a>
## 8. Validation Pattern

After migration, validate synthetics with this pattern:

1. **Run-level:** confirm each monitor executes successfully on its first scheduled run
2. **Frequency match:** verify DT runs at the same cadence as NR (no gaps, no double-runs)
3. **Location coverage:** confirm all remapped locations are reporting
4. **Failure detection:** intentionally break the target (in a non-prod env) and confirm DT detects the failure within the same window NR would have
5. **SLA continuity:** during dual-run, confirm DT's availability % matches NR's within ±0.5%

## Summary

Ping, Simple Browser and Certificate Check monitors are quick to re-create from their settings. Broken Links monitors become a fixed request list, and Step monitors are re-recorded as clickpaths. Scripted API monitors are rebuilt by hand, and Scripted Browser monitors are the long pole — budget 30–60 min per script. Map locations once and reuse the table. Plan for credential re-entry as a coordinated event.

Continue to **NRLC-06 SLO & Workload Migration** for service-level migration.

<a id="runbook-synthetics"></a>
## 9. Runbook: Synthetic-Only Migration

1. **Inventory.** List every NR monitor with its type, URL, frequency, locations, authentication and owner. Drop monitors for targets that no longer exist.
2. **Check the Synthetic app** for monitors that already test the same URL.
3. **Agree the location table** (§6) and set up private locations.
4. **Create the credentials** in the vault (§7).
5. **Create the simple monitors first:** Ping, Certificate Check, then Simple Browser. Use the route that fits:

| Route | Use it when |
|-------|-------------|
| Synthetic app | A few monitors, and every clickpath you record |
| Synthetic API | Many HTTP monitors with the same settings. §2 lists the frequency values each API version accepts |
| Terraform `dynatrace_http_monitor` and `dynatrace_browser_monitor` | You want monitors in version control and reviewed as code. NRLC-09 covers configuration as code |

6. **Rebuild the scripted and Step monitors** (§4, §5), most important journeys first.
7. **Set Outage handling** on each monitor: global outage, local outage, and the number of consecutive failures.
8. **Confirm the first scheduled run** of every monitor, then work through §8 during the dual-run.
9. **Disable the NR monitors** when the dual-run matches, and delete them only after sign-off. To roll back, enable them again.

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-and-configure-an-http-monitor), [dynatrace_http_monitor (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/http_monitor.md), [dynatrace_browser_monitor (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/browser_monitor.md).</sub>

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
