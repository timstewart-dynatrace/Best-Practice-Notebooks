# S2D-02: Locating Logs in Dynatrace

> **Series:** S2D — Splunk to Dynatrace Migration | **Notebook:** 2 of 9 | **Created:** January 2026 | **Last Updated:** 12/09/2026

## Overview

Before migrating Splunk objects such as dashboards, alerts, or reports, it is essential to verify that the log data referenced in these objects is available in Dynatrace.

This notebook describes the process of determining where the required logs can be found, then validating whether they are present in Dynatrace.

![Log Discovery Process](images/02-log-discovery-process.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Action | Output |
|---|--------|--------|
| 1 | Establish Scope | Hosts, clusters, namespaces |
| 2 | Determine Specifics | SPL discovery queries |
| 3 | Locate in Dynatrace | DQL validation queries |
| 4 | Configure Ingest | Ingest rules if needed |
| 5 | Resolve Issues | Custom sources, timestamps |

Quick reference queries shown in the diagram:

| Purpose | Query line |
|---|---|
| VM logs | `filter matchesPhrase(host.name, "server")` |
| K8s logs | `filter matchesPhrase(k8s.cluster.name, "prod")` |
| By source | `filter matchesPhrase(log.source, "/var/log")` |
| Compare | `summarize count = count(), by:{host.name}` |
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [Step 1: Establishing Scope](#step-1-establishing-scope)
2. [Step 2: Determining Specifics in Splunk](#step-2-determining-specifics-in-splunk)
3. [Step 3: Locating Logs in Dynatrace](#step-3-locating-logs-in-dynatrace)
4. [Step 4: Configuring Log Ingest](#step-4-configuring-log-ingest)
5. [Step 5: Resolving Discrepancies](#step-5-resolving-discrepancies)
6. [Troubleshooting Checklist](#troubleshooting-checklist)
7. [Validation Query Template](#validation-query-template)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS or Managed with Grail |
| **Permissions** | `storage:logs:read`, `storage:buckets:read`, `settings:objects:read`, `storage:system:read` (log-source coverage query) |
| **Splunk Access** | Ability to run queries against source indexes |
| **Infrastructure Knowledge** | Understanding of application deployment topology |

## Learning Objectives

By the end of this notebook, you will be able to:

1. Establish the infrastructure scope for log migration
2. Use Splunk queries to identify specific log sources
3. Validate log availability in Dynatrace using DQL
4. Configure log ingest rules when data is missing
5. Troubleshoot common log ingestion issues

<a id="step-1-establishing-scope"></a>
## Step 1: Establishing Scope
When approaching a new application for migration, the first task is determining where the logs required for monitoring are located. This often coincides with the application's infrastructure, but not always.

### Common Log Locations

| Environment Type | Log Location Identifier |
|-----------------|------------------------|
| Virtual Machines | Host or host group |
| Kubernetes | Cluster, namespace, deployment |
| Cloud Functions | Cloud provider, function name |
| Containers | Container name, image |

### Gathering Scope Information

Information about application scope can come from:

1. **Management Zones** - If configured, these often define application boundaries
2. **Application Teams** - Direct knowledge of deployment topology
3. **CMDB/Inventory** - Infrastructure documentation
4. **Existing Splunk Queries** - Filters used in current dashboards

<a id="step-2-determining-specifics-in-splunk"></a>
## Step 2: Determining Specifics in Splunk
Not all logs within an application's footprint are required for every dashboard and alert. Conversely, dashboards and alerts may reference logs outside the expected footprint.

### Splunk Discovery Queries

Run these queries in Splunk to understand the specific log sources being used:

#### Record Count by Host
```spl
index=[your_index] | stats count by host
```

#### Record Count by Source
```spl
index=[your_index] | stats count by source, sourcetype
```

#### Record Count by Kubernetes Attributes
```spl
index=[your_index] | stats count by kubernetes_cluster, kubernetes_namespace, kubernetes_deployment_name
```

> **Tip:** If your Splunk environment doesn't use index-based organization, substitute the filters from your actual queries before the `stats` command.

<a id="step-3-locating-logs-in-dynatrace"></a>
## Step 3: Locating Logs in Dynatrace
To determine whether required logs are present in Dynatrace, use DQL queries with the relevant filters from your Splunk discovery.

### Search by Host Name

```dql
// Search logs by host name
// Replace 'your-host-name' with the actual host from Splunk
fetch logs, from:-1h
| filter matchesPhrase(host.name, "your-host-name")
| summarize count = count(), by:{log.source}
| sort count desc
```

### Search by Log Source Path

```dql
// Search by specific log file path
// Replace path with your application's log location
fetch logs, from:-1h
| filter matchesPhrase(log.source, "/var/log/application")
| summarize count = count(), by:{host.name}
| sort count desc
```

### Search by Kubernetes Attributes

```dql
// Search by Kubernetes cluster and namespace
fetch logs, from:-1h
| filter matchesPhrase(k8s.cluster.name, "production-cluster")
| filter matchesPhrase(k8s.namespace.name, "ecommerce")
| summarize count = count(), by:{k8s.deployment.name, k8s.pod.name}
| sort count desc
```

### Compare Counts with Splunk

Run equivalent time-bounded queries in both platforms to compare log volumes.

> **Exact names for exact counts.** `matchesPhrase(host.name, "app-server-01")` also matches `my-app-server-01`, which Splunk `host=app-server-01` does not. It is fine for discovery; for a like-for-like count, switch to `host.name == "your-exact-host-name"` once you know the name.

```dql
// Total log count for the last hour (compare with Splunk)
fetch logs, from:now()-1h
| filter host.name == "your-exact-host-name"
| summarize total_count = count()
```

<a id="step-4-configuring-log-ingest"></a>
## Step 4: Configuring Log Ingest
If the required logs are not available in Dynatrace, you need to configure log ingest rules.

### Ingest Rule Hierarchy

| Level | Scope | Best For |
|-------|-------|----------|
| Environment | All hosts | Organization-wide policies |
| Host Group | Specific host groups | Application-specific rules |
| Kubernetes cluster | One cluster | K8s-wide policies |
| Host | Single host | Special cases |

> **Recommendation:** Use host group-level rules for application granularity without per-host overhead.

### Log Ingest Rule Properties

The log ingest rules page states: *"Four hierarchy scopes are supported: host, Kubernetes cluster, host group, and environment."* (An earlier sentence on the same page still says three.)

Rules can filter logs based on:
- Host tag (key=value, set via `oneagentctl` or remote configuration). There is no host-name matcher.
- Log source (file name or path) and log source origin
- Kubernetes attributes: container name, namespace name and deployment name; with the OneAgent Log Module managed by Dynatrace Operator (or the *Collect all container logs* feature flag), also pod annotation, pod label, workload name and workload kind. There is no pod-name matcher, and the deployment-name matcher *"is deprecated for the OneAgent Log Module managed by Dynatrace Operator or when the Collect all container logs feature flag is enabled."*
- Log record level
- Process group
- Journald unit
- Log content (wildcards)

### Documentation Reference

See [Log Ingest Rules](https://docs.dynatrace.com/docs/shortlink/lma-log-ingest-rules) for complete configuration options.

<a id="step-5-resolving-discrepancies"></a>
## Step 5: Resolving Discrepancies
If logs are still not appearing after configuring ingest rules, investigate these common issues:

### Custom Log Sources

If your application writes to non-standard log locations, you may need to configure [Custom Log Sources](https://docs.dynatrace.com/docs/shortlink/lma-custom-log-source).

### OneAgent Log Monitoring

Verify that log content access is enabled on the OneAgent. The `oneagentctl` command can check this:

```bash
oneagentctl --get-app-log-content-access
```

To enable it, run `oneagentctl --set-app-log-content-access=true`. The OneAgent CLI page says: *"Use the --get-app-log-content-access parameter to check whether Log Monitoring is enabled"* and *"Set the --set-app-log-content-access parameter to true or false"*.

> **Note:** Check the host scope as well as the environment scope. The [log ingestion page (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-log-ingestion/lma-log-ingestion-via-oa) says to *"check if Dynatrace Log Monitoring is enabled at environment or host scope"*. If log monitoring is disabled on the OneAgent, environment-level rules will not apply.

### Timestamp and Splitting Issues

If logs appear but counts differ or content seems incorrect, you may need [Timestamp and Splitting Rules](https://docs.dynatrace.com/docs/shortlink/lma-timestamp-configuration) to properly parse multi-line logs or custom timestamp formats.

### Check what OneAgent discovered first

> **Coverage vs. volume — the log-module self-monitoring events.** Before assuming a missing Splunk log needs a custom source or a new ingest rule, check what OneAgent already discovered — the gap is often a source detected but not yet configured for ingest, not a discovery miss. The log module emits a `log_source.status` event per discovered source into `dt.system.events`, carrying `log.source.file_status` and `log.source.ingest_status` — so it reveals sources OneAgent **detected but is not ingesting**, which a `fetch logs` count cannot show (no stored records means nothing to count). It scans events, not raw logs, and needs `storage:system:read` (with `storage:buckets:read` on the `dt_system_events` bucket) rather than logs-table read.
>
> Log-module self-monitoring is enabled by default for Grail environments since SaaS 1.340 (*"Log module self-monitoring enabled by default for Grail"*), and it remains opt-in for Log Monitoring Classic. The built-in *Log ingest Overview* dashboard visualizes it. Verify the events are flowing in your tenant before relying on them. See **FAQ-08** (Recommended Approach) for the full file-status × ingest-status coverage matrix and the `fetch logs` fallback for tenants where the events are not available.
>
> **Quiet a warning you have already accepted, and only that one.** A migration surfaces SFM warnings for sources you have investigated and decided to leave as they are. Suppression rules are set through the Settings API with the `builtin:logmonitoring.log-sfm-settings` schema, at tenant, host-group, Kubernetes-cluster or host scope. Keep each rule narrow, for example one event type on one log source, so the same warning still fires elsewhere. Rolling out in **SaaS 1.351** (released with a staged tenant rollout from 11/11/2026): a UI for the same rules under **Settings > Collect and capture > Log monitoring > Configure log module > Advanced settings > SFM Events**. Until it reaches your tenant, the Settings API is the working path.
>
> <sub>**Sources:**</sub>
> - <sub>[SaaS 1.340 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-340)</sub>
> - <sub>[Monitor log source health with SFM events (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-log-ingestion/lma-log-ingestion-via-oa/lma-log-agent-sfm) — *"To customize this functionality, update your configuration via the Settings API. Use the builtin:logmonitoring.log-sfm-settings schema ID."*; *"Keep the suppression scope as narrow as needed."*</sub>
> - <sub>[SaaS 1.351 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-351) — *"Rollout start: November 11, 2026"*; *"You can configure self-monitoring event suppression without working directly with the configuration API."*</sub>

```dql
// Log-source coverage from the OneAgent log-module self-monitoring events.
// Unlike `fetch logs` (which sees only sources that produced records), this
// surfaces sources OneAgent DETECTED but is NOT ingesting. Scans events, not raw logs.
fetch dt.system.events, from: now() - 24h
| filter event.provider == "Log Module" and event.type == "log_source.status"
| dedup event.id, sort:{ timestamp desc }
| filter event.status == "Active"
| fieldsAdd coverage =
    if(log.source.file_status == "FILE_STATUS_OK" and log.source.ingest_status == "Ingested", "Available | Ingesting", else:
    if(log.source.file_status == "FILE_STATUS_OK" and log.source.ingest_status == "Not ingested", "Available | NOT ingesting", else:
    if(log.source.ingest_status == "Partially ingested", "Partial ingestion",
    else: "Unsupported or issue")))
| summarize sources = count(), by:{coverage}
| sort sources desc
```

<a id="troubleshooting-checklist"></a>
## Troubleshooting Checklist
| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| No logs from host | Ingest rule missing | Add ingest rule for host/host group |
| No logs from file | Custom log source needed | Configure custom log source |
| Some logs missing | OneAgent disabled | Enable log content access |
| Wrong log count | Timestamp parsing | Configure timestamp rules |
| Multi-line broken | Splitting rules | Configure splitting rules |

<a id="validation-query-template"></a>
## Validation Query Template
Use this template to create a comprehensive validation query for your application:

```dql
// Comprehensive log validation template
// Modify filters to match your application
fetch logs, from:now()-24h
| filter matchesPhrase(host.name, "app-server") or matchesPhrase(k8s.namespace.name, "app-namespace")
| summarize {
    total_count = count(),
    error_count = countIf(status == "ERROR"),
    warn_count = countIf(loglevel == "WARN")
  }, by:{log.source}
| sort total_count desc
```

## Next Steps

Once you've validated that required logs are available in Dynatrace, proceed to **S2D-03: SPL to DQL Translation** to begin converting your Splunk queries.

## References

- [Log Ingest Rules](https://docs.dynatrace.com/docs/shortlink/lma-log-ingest-rules)
- [Custom Log Sources](https://docs.dynatrace.com/docs/shortlink/lma-custom-log-source)
- [OneAgent CLI — log content access (DT docs)](https://docs.dynatrace.com/docs/ingest-from/dynatrace-oneagent/oneagent-configuration-via-command-line-interface#check-if-log-monitoring-is-enabled)
- [SaaS 1.340 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-340)
- [Timestamp Configuration](https://docs.dynatrace.com/docs/shortlink/lma-timestamp-configuration)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
