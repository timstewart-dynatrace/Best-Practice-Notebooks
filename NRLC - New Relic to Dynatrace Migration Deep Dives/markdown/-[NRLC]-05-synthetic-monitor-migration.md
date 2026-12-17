# NRLC-05: Synthetic Monitor Migration

> **Series:** NRLC — New Relic to Dynatrace Migration Deep Dives | **Notebook:** 5 of 9 | **Created:** April 2026 | **Last Updated:** 12/16/2026

## Overview

New Relic has seven synthetic monitor types: Ping, Simple Browser, Step, Scripted Browser, Scripted API, Certificate Check, and Broken Links. Dynatrace offers HTTP, Browser, and Multi-step HTTP monitors. This deep dive maps the NR types to their DT equivalents, covers locations (the transformer does not map them), and flags the scripted-browser caveat that drives most of the manual migration effort.

**What `migrate` does with synthetics:** at tool commit 78cbfce the default (Gen3) import skips synthetic tests (reason: *Gen3 synthetic emission requires per-facet settings objects*). The transformer still writes each monitor to `transformed/dynatrace_config.json`; create the monitors by hand from that output. Ping and Simple Browser are transformed by `synthetic_transformer` (Phase 11). The engine also ships `synthetic_specialized_transformer` (Phase 24: **Certificate Check** → HTTP Monitor with a certificate-expiry rule, **Broken Links** → Multi-step HTTP Monitor), but `migrate.py migrate` does not call it: `migrate` sends Certificate Check and Broken Links monitors through `synthetic_transformer`, which emits a plain HTTP monitor. Scripted API and Scripted Browser remain manual: the transformer emits a shell and a warning.

---

## Table of Contents

1. [Synthetic Type Mapping](#type-map)
2. [Ping → HTTP Monitor](#ping)
3. [Simple Browser → Browser Monitor](#browser)
4. [API (Multi-step) → Multi-step HTTP Monitor](#api)
5. [Scripted Browser → Browser Monitor](#step)
6. [Location Mapping](#locations)
7. [Authentication & Secrets](#auth)
8. [Validation Pattern](#validation)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Audience** | Engineers migrating synthetic monitors |
| **Standalone** | This notebook is self-contained for synthetic migration. No required prerequisite reading. |
| **Optional depth** | NRLC-08 (validation), NRLC-09 (toolchain) |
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

The transformer assigns every monitor one default public location (`GEOLOCATION-9999453BE4BDB3CD`) and does not query this list. Use it to remap `locations[]` by hand (§6).

> **Platform alternative (early adopter):** `GET https://<tenant>.apps.dynatrace.com/platform/synthetic/v1/locations?type=PUBLIC` with a platform token holding `synthetic:locations:read` — Dynatrace recommends migrating to it, and documents all of its endpoints as Early Adopter — they *"can change in non-compatible ways"*. The classic call keeps working.
>
> <sub>**Sources:** [GET locations — platform API (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api/platform-api/platform-synthetic-v1/locations-get) — *"The response includes all matching public and private locations available for your environment."*; [Access control — Synthetic (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-access-control) — *"Dynatrace recommends migrating to the Synthetic platform permissions and the Synthetic Platform API"*; *"All Synthetic Platform API endpoints are currently in Early Adopter maturity."*; *"can change in non-compatible ways"*</sub>

> <sub>**Sources:** [GET all locations (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api/environment-api/synthetic-v2/synthetic-locations-v2/get-all-locations) — *"To execute this request, you need an access token with `syntheticLocations.read` scope."*</sub>

### Credential migration checklist

Every synthetic monitor that uses authentication needs its secrets re-entered in DT — not migrated:

| Auth Type | NR Storage | DT Storage |
|-----------|-----------|------------|
| Bearer token | Inline in script | DT credentials vault |
| Basic auth | Inline | DT credentials vault |
| OAuth client secret | Inline | DT credentials vault |
| API key in header | Inline | DT credentials vault |

The transformer does not capture authentication: the request it emits carries no headers, credentials or placeholders ([transformers/synthetic_transformer.py @ 78cbfce (tool repo, GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/transformers/synthetic_transformer.py)), so rebuild each monitor's authentication by hand from the New Relic monitor or script.

<a id="type-map"></a>
## 1. Synthetic Type Mapping

| NR Type | DT Type | Transformer | Manual Effort |
|---------|---------|-------------|---------------|
| Ping | HTTP Monitor | `synthetic_transformer` (Phase 11) | Create by hand from the transformed output |
| Simple Browser | Browser Monitor | `synthetic_transformer` (Phase 11) | Create by hand from the transformed output |
| Scripted API | Multi-step HTTP Monitor | `synthetic_transformer` (Phase 11): shell + warning | **High — rebuild the script logic by hand (§4)** |
| **Certificate Check** | HTTP Monitor w/ `certificateExpiryDateConstraint` rule | `migrate` sends these through `synthetic_transformer`, which emits a plain HTTP monitor (`synthetic_specialized_transformer` is not called by `migrate`) | Create by hand and add the certificate-expiry rule yourself. If you call `synthetic_specialized_transformer` directly, rename its rule type: it emits `certificateExpiryDate` (`main` branch, read 10/14/2026), which is not one of the documented values (`patternConstraint`, `regexConstraint`, `httpStatusesList`, `certificateExpiryDateConstraint`) — [http_monitor resource (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/http_monitor.md) |
| **Broken Links** | Multi-step HTTP Monitor (50-link cap) | `migrate` sends these through `synthetic_transformer`, which emits a plain HTTP monitor (`synthetic_specialized_transformer` is not called by `migrate`) | Create by hand as a Multi-step HTTP Monitor with the link list |
| Scripted Browser | Browser Monitor (clickpath) | Stub + manual | **High — 30–60 min per script** |
| Step | No branch in the transformer (`STEP_MONITOR`): it falls through to the HTTP monitor default | None | Review each one: the output is an HTTP monitor, not a browser monitor |

Ping, Simple Browser, Certificate Check and Broken Links are transformed (Certificate Check and Broken Links as plain HTTP monitors), but the default (Gen3) import skips every synthetic test, so create the monitors by hand from `transformed/dynatrace_config.json`. For Scripted Browser monitors, the engine emits a navigate event plus a JavaScript TODO event, with a warning; the original NR script is not attached.

<a id="ping"></a>
## 2. Ping → HTTP Monitor

| NR Field | DT Field |
|----------|----------|
| `name` | `name` |
| `uri` | `requests[0].url` |
| `period` (NR: 1, 5, 10, 15, 30 min; 1, 6, 12, 24 h) | `frequencyMin` (classic HTTP monitor, the shape the migration tool emits): every 1, 2, 5, 10, 15, 30 or 60 min in the UI, while the Synthetic API v1 (`POST /api/v1/synthetic/monitors`) accepts 5, 10, 15, 30 and 60; the Early Adopter v2 endpoint (`POST /api/v2/synthetic/monitors`) defaults HTTP monitors to 1 minute. The Synthetic app offers 5, 10, 15 and 30 min and 1, 2 and 4 h. Remap 6-hour, 12-hour and daily monitors by hand on either surface; a 1-minute monitor maps to a classic monitor set in the UI or created through the v2 API |
| `locations[]` | `locations[]` (one default location; remap by hand, §6) |
| `verifyName`, `verifySSL` | `requests[0].validation.rules`. **Not migrated:** the tool emits one status-code rule (`>=200, <400`) and `acceptAnyCertificate: false` on every monitor, so add a content-match rule for `verifyName` and set certificate handling by hand |
| `bypassHEADRequest` | `requests[0].requestBody`/method config. **Not migrated:** the tool always emits `method: GET` |

**Output:** a single-request HTTP monitor that runs from the locations you set on the mapped frequency.

> <sub>**Sources:** [newrelic_synthetics_monitor (New Relic GitHub)](https://github.com/newrelic/terraform-provider-newrelic/blob/main/website/docs/r/synthetics_monitor.html.markdown) — *"Valid values are EVERY_MINUTE, EVERY_5_MINUTES, EVERY_10_MINUTES, EVERY_15_MINUTES, EVERY_30_MINUTES, EVERY_HOUR, EVERY_6_HOURS, EVERY_12_HOURS, or EVERY_DAY."*; [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"You can choose a frequency of every 5, 10, 15, or 30 minutes; or 1, 2, or 4 hours."*; [Configure HTTP monitors (DT docs, Classic)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/synthetic-monitoring-classic/http-monitors-classic/configure-http-monitors-classic) — *"every 1, 2, 5, 10, 15, 30, or 60 minutes"*; [Add Monitor — Synthetic API v1 (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v1/synthetic/synthetic-monitors-post) — *"You can use one of the following values: 5, 10, 15, 30, and 60."*; [Create Monitor — v2 (DT docs)](https://docs.dynatrace.com/latest/reference/api-environment-v2/synthetic/synthetic-monitors-post) — *"Default value depends on the monitor type (1 minute for MULTI_PROTOCOL and HTTP, 15 minutes for BROWSER)."*; [transformers/synthetic_transformer.py @ 78cbfce (tool repo, GitHub)](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities/blob/78cbfcec7cab6564103fbd6c23b915b46599dc56/transformers/synthetic_transformer.py)</sub>

<a id="browser"></a>
## 3. Simple Browser → Browser Monitor

Same structure as Ping but `type: BROWSER`. The browser engine differences:

| Aspect | NR | DT |
|--------|----|----|
| Browser engine | Chromium-based | Chrome user agent on public and private locations ([browser monitors (DT docs)](https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-configure-browser-monitors)) |
| Page load metrics | first-paint, DCL, LCP, etc. | LCP, FCP, TBT, CLS, page load (DT W3C-aligned) |
| RUM injection | optional | optional (separate from synthetic; DT RUM is its own module) |

Migration is structural; the metrics are roughly equivalent but not bit-identical (different timing methodologies). Document this for any dashboard that compared NR/DT browser timings during dual-run.

<a id="api"></a>
## 4. API (Multi-step) → Multi-step HTTP Monitor

NR API monitors are JS scripts with multiple `$http.get/post/...` calls and chained variable extraction. DT Multi-step HTTP monitors use a declarative request chain.

**The transformer does not convert the script.** It emits an HTTP monitor shell and a warning: *"The script logic needs manual recreation in Dynatrace."* The steps below are yours:

1. Read the NR JS script statement by statement
2. Rebuild each `$http.*` call as a DT request step
3. Rebuild response parsing and chained variables (e.g., `var token = response.body.token; ...next request uses token`) with pre- and post-execution scripts, which allow *"parsing the response, modifying the request URL, or skipping requests under certain conditions"*

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor).</sub>

<a id="step"></a>
## 5. Scripted Browser → Browser Monitor

**This is the migration's biggest manual cost.**

NR Scripted Browsers use a Selenium-style JS DSL with arbitrary code:

```javascript
$browser.get('https://example.com/login')
  .then(() => $browser.findElement($driver.By.name('username')).sendKeys('user'))
  .then(() => $browser.findElement($driver.By.name('password')).sendKeys('pass'))
  .then(() => $browser.findElement($driver.By.name('submit')).click())
  .then(() => $browser.waitForAndFindElement($driver.By.id('dashboard'), 5000));
```

DT Browser Monitors use a **clickpath** model: a sequence of typed actions (navigate, click, type, validate).

**Migration approach:**

1. The transformer emits a stub DT Browser Monitor with the target URL; it does not attach the original NR script
2. Engineer rebuilds the user journey using DT's clickpath recorder or DSL
3. Validation: confirm the new clickpath catches the same regressions during a 1-week dual-run

**Effort estimate:** ~30–60 min per scripted browser monitor, depending on complexity.

<a id="locations"></a>
## 6. Location Mapping

The transformer does not map NR locations. It assigns every monitor one default public location (`GEOLOCATION-9999453BE4BDB3CD`). Remap `locations[]` by hand from `GET /api/v2/synthetic/locations`.

**Private locations:**

| NR Private Location | DT Private Location |
|--------------------|--------------------|
| Minion installation in your VPC | ActiveGate with synthetic capability |

Private locations require DT ActiveGate setup (see Dynatrace docs). Private locations are not mapped either: assign them by hand.

<a id="auth"></a>
## 7. Authentication & Secrets

**Credentials never auto-migrate.** This includes:

- Bearer tokens / API keys in headers
- Basic auth username + password
- Cookie values
- OAuth client secrets

The transformer does not capture authentication, so there are no placeholders to fill in. Engineers re-enter secrets in the DT credentials vault and reference them from the migrated monitor.

Document every secret in the migration's secret-rotation runbook so nothing gets missed during cutover.

<a id="validation"></a>
## 8. Validation Pattern

After migration, validate synthetics with this pattern:

1. **Run-level:** confirm each monitor you created from the transformed output executes successfully on its first scheduled run
2. **Frequency match:** verify DT runs at the same cadence as NR (no gaps, no double-runs)
3. **Location coverage:** confirm all remapped locations are reporting
4. **Failure detection:** intentionally break the target (in a non-prod env) and confirm DT detects the failure within the same window NR would have
5. **SLA continuity:** during dual-run, confirm DT's availability % matches NR's within ±0.5%

## Summary

Ping and Simple Browser monitors are transformed mechanically, but the default (Gen3) import skips synthetic tests, so every monitor is created by hand from the transformed output. Scripted API monitors are rebuilt by hand, and Scripted Browser monitors are the long pole — budget 30–60 min per script. Locations are remapped by hand for every monitor. Plan for credential re-entry as a coordinated event.

Continue to **NRLC-06 SLO & Workload Migration** for service-level migration.

<a id="tooling-synthetics"></a>
## Tooling for Synthetic-Only Migration

```bash
# 1. Inventory NR synthetic monitors (Ping, Browser, API, Step)
python3 migrate.py migrate --export-only --components synthetics --output ./synthetics-run

# 2. Transform (transforms Ping/Simple Browser; emits shells for scripted monitors; Step monitors become HTTP monitors) and write a report — nothing is imported
python3 migrate.py migrate --dry-run --report --components synthetics --output ./synthetics-run

# 3. Create the monitors by hand from ./synthetics-run/transformed/dynatrace_config.json:
#    the default (Gen3) import marks synthetic tests SKIPPED (tool commit 78cbfce), so a full run creates none

# 4. Re-enter credentials in the DT credentials vault
# 5. Validate via DT UI: confirm first scheduled run executes successfully
```

> **Flags checked against `migrate.py` on the tool's `main` branch (10/05/2026).** There is no `--transform-only`: `--dry-run` runs export and transform, writes `<output>/transformed/dynatrace_config.json`, and skips the import. `--diff` takes effect only on a full or dry run — with `--import-only` it is ignored, and without `--dry-run` it is computed *after* the import. `--import-only` needs `--input <dir>` and does not write a rollback manifest; a full run writes `<output>/rollback-manifest.json`. Run `python3 migrate.py migrate --help` against your checkout before relying on a flag.

`--diff` is left out here because it matches only dashboards and management zones by name — synthetic tests are not listed in the diff at all, so it cannot find synthetics that already exist. Check for them in the Synthetic app before step 3.

**Scripted browser monitors** require manual rebuild as DT clickpaths — budget 30–60 min per script.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources, including the open-source [NewRelic-to-Dynatrace-Migration-Utilities](https://github.com/timstewart-dynatrace/NewRelic-to-Dynatrace-Migration-Utilities), [nrql-engine](https://github.com/timstewart-dynatrace/nrql-engine) (planned future home: the [`dynatrace-dma`](https://github.com/dynatrace-dma) Dynatrace Migration Assistant organization), and [nrql-translator](https://github.com/timstewart-dynatrace/nrql-translator) projects. This notebook series is not officially supported by Dynatrace or New Relic. Always verify information against the official [Dynatrace documentation](https://docs.dynatrace.com/docs) and [New Relic documentation](https://docs.newrelic.com).*</sub>
