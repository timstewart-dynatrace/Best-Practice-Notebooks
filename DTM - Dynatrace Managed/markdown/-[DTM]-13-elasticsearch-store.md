# DTM-13: Elasticsearch Store Health

> **Series:** DTM — Dynatrace Managed | **Reference:** 13 — Elasticsearch Store Health | **Created:** September 2026 | **Last Updated:** 12/29/2026

> **Dynatrace Classic only.** This series applies to **Dynatrace Managed**, the self-hosted, on-premises deployment. None of it applies to Dynatrace SaaS.

## Overview

Every Managed node runs Elasticsearch, and together those nodes form the **Elasticsearch store**. It holds RUM Classic user sessions and Log Monitoring events. On paper it's a sibling of the Cassandra metrics store (DTM-12), but it behaves very differently. Its two main kinds of data are kept in different numbers of copies, have separate retention settings, and are treated differently by adaptive retention and by the backup.

This notebook is layer 2 of the DTM-10 health model, for Elasticsearch. It covers what the store holds, how to size it, why retention is the main lever for keeping it in bounds, how to check its health, what log-ingest pressure looks like, and what its backup does and does not protect.

**What you'll learn:**

- Why log events survive only one node failure while user sessions survive the same failure with a copy to spare
- How big the store should be, and why RUM can dominate it
- The retention settings that actually shrink it, which Cassandra doesn't have
- How to read `_cluster/health`, and which Elasticsearch events never email you
- What the two-hourly incremental backup contains, and why its files must never be deleted

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [What the Store Holds](#what-it-holds)
3. [Sizing](#sizing)
4. [Retention Is the Size Lever](#retention)
5. [Health Checks](#health-checks)
6. [Log Ingest Pressure](#log-pressure)
7. [Disk and Storage Location](#disk)
8. [Backup — the Elasticsearch Part](#backup)
9. [Failover and Versions](#failover-versions)
10. [What the Documentation Does Not Say](#doc-gaps)
11. [Recommended Approach](#recommendation)
12. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace deployment** | A self-hosted **Dynatrace Managed** cluster. Nothing in this series applies to Dynatrace SaaS. |
| **Access** | Cluster Management Console (CMC) administrator access; root (or `sudo`) on the cluster nodes |
| **Query language** | None. Managed has no Grail, so this series has **no DQL cells**. Every check is a CMC view, a cluster event, or a node command |
| **Read first** | DTM-10 (health model), DTM-11 (the service start order), DTM-12 (the Cassandra store, for contrast) |
| **Version basis** | Written against the Managed documentation read 09/28/2026. The Elasticsearch version note is labeled with the Managed release that introduced it |

<a id="short-answer"></a>
## 1. Short Answer

- **Two kinds of data, two replication factors.** RUM Classic user sessions are kept in three copies. Log Monitoring events are kept in **two**, so *"the failure of two nodes makes some log events unavailable."*
- **RUM can dominate the store.** In heavy-RUM clusters, user sessions *"might take up to 99 percent of total Elasticsearch storage."*
- **Retention is the size lever here.** User-session retention (1–90 days from Managed 1.348, default 35; on an older cluster check the CMC) and log retention (up to 90 days) are set per environment. That is the opposite of Cassandra's fixed five years.
- **Healthy means `"status" : "green"`**, or `yellow` on a single-node cluster, in `_cluster/health`.
- **None of the Elasticsearch-specific events email you.** Overload, log-queue and backup problems appear only in CMC Events and Mission Control.
- **The backup is incremental, every two hours.** Never delete its files. Log events are backed up only if you opt in.

> <sub>**Sources:** [Data retention periods (DT docs)](https://docs.dynatrace.com/managed/administer/data-privacy/data-retention-periods), [Managed 1.348 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348), [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability), [Estimating cluster backup size (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/estimating-cluster-backup-size), [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/back-up-and-restore-a-cluster), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference).</sub>

<a id="what-it-holds"></a>
## 2. What the Store Holds

The retention docs name what lives in the store and how many copies each gets:

| Data | Where the docs put it | Copies |
|------|-----------------------|--------|
| **RUM Classic user sessions** | *"Data is stored in Elasticsearch store at DATASTORE_PATH/elasticsearch. Data is replicated across Managed Cluster nodes. Replication factor is set to three."* | 3 |
| **Log Monitoring events** | *"you already use Elasticsearch store at DATASTORE_PATH/elasticsearch to store log files on your Dynatrace Managed Cluster. Replication factor is set to two."* | 2 |
| **RUM Classic mobile crashes** | *"Crash data and stack traces of mobile and custom applications are stored for 35 days."* The section ends *"Data is stored in Elasticsearch store"* … *"Replication factor is set to three."* Crash *counts* shown on some other pages come from elsewhere: *"For these pages, it comes from different storage and has a different retention period."* | 3 |

![What Lives in the Elasticsearch Store](images/13-elasticsearch-data-map.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| | RUM Classic user sessions | Log Monitoring events |
|---|---|---|
| Share of the store | Up to 99% in heavy-RUM clusters | — |
| Copies | 3 | 2 — losing two nodes makes some unavailable |
| Retention | 1–90 days per environment (Managed 1.348+), default 35; custom retention limited by capacity | 1–90 days per environment (Managed 1.340+), optional GiB cap; custom retention limited by capacity |
| Adaptive retention | Not covered | Covered — trimmed when the disk is full or the environment exceeds its quota |
| In the backup | Yes, unless excluded (GDPR option) | Only if "Include backup of Log Monitoring events" is selected |
For environments where SVG doesn't render
-->

**Why two copies matters for logs.** *"Dynatrace Managed replicates Log Monitoring event data across the Elasticsearch store to two copies. With two copies, if one node fails, another node still holds the data. However, the failure of two nodes makes some log events unavailable. If the nodes come back up, the data becomes available again."* A cluster that tolerates one node loss for metrics and sessions has **no spare** for logs. Once one node is down, the next failure makes some logs unavailable.

**Not everything RUM goes here.** Session Replay has its own store (`DATASTORE_PATH/server/replayData`), and waterfall and JavaScript-error data *"is stored with distributed trace code-level insights and errors"*, which is the transaction store.

> <sub>**Sources:** [Data retention periods (DT docs)](https://docs.dynatrace.com/managed/administer/data-privacy/data-retention-periods), [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability). **Derived:** "no spare for logs" applies the two-copy rule to a cluster that has already lost one node.</sub>

<a id="sizing"></a>
## 3. Sizing

The hardware guide sizes the store per node for **35 days of retention**, which is the user-session default:

| Node size | Elasticsearch per node |
|-----------|------------------------|
| Micro | 50 GB |
| Small | 500 GB |
| Medium | 1.5 TB |
| Large | 1.5 TB |
| XLarge | 3 TB |

The table assumes that 35-day default. If you raise retention, size from your own measured growth instead (§5.2).

**RUM volume drives it.** *"In highly intensive real user monitoring environments (50,000 user sessions per minute), user sessions might take up to 99 percent of total Elasticsearch storage."* In those clusters, user-session retention and user-session volume *are* the store's size.

**Log Monitoring raises the bar:**

- *"All Cluster nodes must have at least 64 GB total RAM."*
- *"Add more Cluster nodes rather than increasing hardware per node for a more resilient configuration."*
- *"Distribute additional Elasticsearch storage equally across all Cluster nodes."*
- *"Plan custom log retention for environments according to the available hardware."*

**Managed 1.352 (rollout started 12/07/2026; verify your cluster's version)** moves log data to an optimized format: *"Load tests show a disk space reduction of up to 35 percent. CPU consumption of the Elasticsearch process might increase slightly."* *"The change applies only to data ingested after the upgrade, so savings build up gradually over the retention period."* "Up to" is a load-test ceiling, not a planning figure: keep sizing from measured usage (§5.2).

**Two storage types are ruled out.** *"High-latency remote volumes such as NFS or CIFS are not supported for primary storage"*, and specifically for this store, *"Amazon Elastic File System (EFS) is not supported as primary storage for Elasticsearch, because it might lead to index corruption."*

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Estimating cluster backup size (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/estimating-cluster-backup-size), [Managed 1.352 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-352).</sub>

<a id="retention"></a>
## 4. Retention Is the Size Lever

DTM-12 showed that Cassandra's five-year metric retention has no documented setting. The Elasticsearch store is the opposite: both of its main data types have retention you control.

| Data | Retention | Where to set it |
|------|-----------|-----------------|
| RUM Classic user sessions | *"User session data retention is configurable 1–90 days, with a default of 35 days."* | *"Cluster Management Console > Environments > Storage settings"*, per environment |
| Log Monitoring | *"Configurable, with maximum 90 days of retention time"*. Since Managed 1.340 (every supported release): *"Log retention can be set anywhere from 1 to 90 days"*, and *"storage can be capped at a specific GiB value or left unlimited"* | Per environment in the CMC, within the cluster's capacity (below) |
| RUM Classic mobile crashes | 35 days, fixed | — |

Custom log retention is rationed by capacity: *"Depending on the number and size of Managed Cluster nodes and the selected log retention times, only a certain number of environments can use custom log retention. The system reports when no more custom log retention settings are possible based on the predicted current usage."* User sessions are rationed the same way: *"only a certain number of environments can use custom User Session and Session Replay retention."*

**Managed 1.352 adds a second gate (rollout started 12/07/2026; verify your cluster's version before relying on it).** *"Starting with Dynatrace version 1.352, you can configure custom retention for logs and user sessions only for environments whose ID consists of lowercase letters and digits"*, *"or is a lowercase UUID"*. *"Custom retention is not supported for environments with uppercase or special characters in their ID."* *"Dynatrace does not change environments that already use custom retention."* Others *"keep the default retention."* Until your cluster runs 1.352, capacity is the only limit.

**Managed 1.348 and Session Replay.** The 1.348 release note puts both settings in one place: *"You can now configure retention periods of up to 90 days for RUM user sessions and Session Replay directly in Cluster Management Console > Environments."* *"You can also manage these settings via the Cluster API v2 environments endpoints (api/cluster/v2/environments)."* Two rules come with it: *"Default retention periods remain unchanged."* and *"Retention changes apply to new records going forward and do not affect existing data."* The note doesn't say what a cluster before 1.348 allows, so on an older cluster check the CMC rather than assuming 90 days. Session Replay recordings are not in this store — *"The Session Replay data storage directory is a dedicated file store at DATASTORE_PATH/server/replayData"* — but they still pull on it: *"Cluster Management Console (CMC) enforces that user sessions are retained at least as long as Session Replay recordings."* Raising replay retention can therefore force user-session retention, and Elasticsearch disk on every node, up with it.

**Adaptive retention treats the two differently.** Adaptive data retention shortens retention automatically when *"The disk is full"* or *"The environment uses more disk space than its quota allows"*, and it covers *"transaction storage, Session Replay storage, and Log Monitoring data"*. Logs are covered; **user sessions are not**. When the disk fills or an environment outgrows its quota, log history is trimmed automatically, while user sessions only shrink if someone lowers their retention. The per-environment storage quotas in CMC **Environments** are therefore a second lever.

**The practical rule.** Every environment that raises user-session retention above 35 days, or sets custom log retention, is spending Elasticsearch disk on every node. Review those settings before adding hardware. Note that lowering log retention may not free space at once: *"Retention changes apply to new log records going forward."*

> <sub>**Sources:** [Data retention periods (DT docs)](https://docs.dynatrace.com/managed/administer/data-privacy/data-retention-periods), [Adaptive data retention (DT docs)](https://docs.dynatrace.com/managed/administer/data-privacy/adaptive-data-retention), [Managed 1.340 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-340), [Managed 1.348 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348), [Managed 1.352 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-352). **Derived:** "logs trimmed automatically, sessions only by hand" combines the adaptive-retention scope with the per-environment session setting; "can force user-session retention up" combines the 1.348 enforcement rule with user sessions being held in this store.</sub>

<a id="health-checks"></a>
## 5. Health Checks

### 5.1 Cluster health

On any node:

```bash
curl -s -N -XGET 'http://localhost:9200/_cluster/health?pretty' | grep status
```

The docs' expected answer is *"status" : "green"*, or *"status" : "yellow"* on a one-node setup. In community practice, `yellow` on a multi-node cluster is read as some replica copies not being allocated — the docs don't say what it means here, so treat anything but `green` as a question for Dynatrace support. During a cluster start (DTM-11 §4), the gate is stricter: *"Verify that active_shards_percent_as_number is 100 percent and number_of_nodes equals the number of nodes in the Managed Cluster."*

### 5.2 Size, per node

```bash
du -sh /var/opt/dynatrace-managed/elasticsearch/
```

The backup-sizing guide expects *"The size should vary only slightly between nodes."* In community practice, a node that is much larger than its peers is raised with support before it fills — verify against your own trend. Trend the numbers weekly against the size table in §3.

A Dynatrace community KB article explains uneven sizes and gives the thresholds behind them: Elasticsearch does not rebalance data until its own disk watermarks are crossed, with the low, high and flood-stage watermarks at 85%, 90% and 95% ([Elasticsearch store usage differences (Dynatrace community)](https://community.dynatrace.com/t/why-there-is-difference-in-elasticsearch-store-usage-between-managed-cluster-nodes/37719), 2023). Those are Elasticsearch's upstream defaults; the article doesn't say whether Dynatrace changes them. In community practice, the 85% line is the one to alert on — verify against your own cluster.

### 5.3 Events

None of these email you. They appear only in CMC Events and Mission Control:

| Event | Severity |
|-------|----------|
| *"Elasticsearch storage service on your Dynatrace Managed cluster might be overloaded!"* | INFO |
| *"ElasticSearch update transient settings failed."* | WARNING |
| *"ElasticSearch backup problem."* | WARNING / SEVERE |

The **process** itself is covered by DTM-11: `dynatrace-elasticsearch.service` in `dynatrace.sh status`, and ports `9200` and `9300` in `dynatrace.sh check` and between nodes.

> <sub>**Sources:** [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/back-up-and-restore-a-cluster), [Start/stop/restart a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-nodes/start-stop-restart-cluster), [Estimating cluster backup size (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/estimating-cluster-backup-size), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference), [Cluster node ports (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/cluster-node-ports).</sub>

<a id="log-pressure"></a>
## 6. Log Ingest Pressure

When Log Monitoring sends more than the store can take, four events report it. All are WARNING, and none email you:

| Event |
|-------|
| *"Ingested log data is trimmed."* |
| *"Log ingest queue is full."* |
| *"Elasticsearch log queue is full."* |
| *"Elasticsearch log storing failed."* |

The Log Monitoring troubleshooting index has an article for each of the first three messages; start there. The events page itself publishes no response procedure. In community practice, these events are read as log data being delayed or lost, and the responses fall into two groups — verify against the troubleshooting articles for your case. Capacity: more nodes, or more disk spread evenly across them, which the hardware guide recommends for Log Monitoring (§3). Demand: less ingested and retained, through log storage rules and custom retention (§4).

**Measure it, not just the events.** Two self-monitoring metrics cover the ingest side, and self-monitoring metrics *"are available in every Dynatrace Managed and SaaS environment"* (in each environment's Data Explorer, not in the CMC):

| Metric | What the docs say it measures |
|--------|-------------------------------|
| `dsfm:server.log_and_events_monitoring.events_incoming_count` | *"The count of incoming log events"*, with `event.sender` and `event.type` dimensions |
| `dsfm:server.log_and_events_monitoring.events_rejected_count` | *"Count of log events that are rejected due to ingestion limit"*. *"If the metric is frequently above 0, then it may suggest that limits should be increased for that tenant."* |

In community practice, a rising incoming count is watched as the early warning for the pressure events above. A non-zero rejected count points at an environment's ingest limit rather than at the store.

> <sub>**Sources:** [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference), [Log Monitoring troubleshooting (DT docs)](https://docs.dynatrace.com/managed/ingest/log-monitoring-classic/lmc-troubleshooting), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Self-monitoring metrics (DT docs)](https://docs.dynatrace.com/managed/observe/metrics-classic/self-monitoring-metrics).</sub>

<a id="disk"></a>
## 7. Disk and Storage Location

**Where it lives.** `ELASTICSEARCH_DATASTORE_PATH` defaults to `DATASTORE_PATH/elasticsearch`, which is `/var/opt/dynatrace-managed/elasticsearch`. The storage-location table asks for **3 GB** free to install and **1 GB** to upgrade. Those are only install minimums; plan capacity from §3.

**Layout rules** (same as DTM-12 §6): give the store its own local volume, keep partition sizes equal on every node (*"Use the same partition size on all Cluster nodes."*), don't nest it inside another store (*"you cannot nest datastores within each other"*), and never put it on NFS, CIFS or EFS.

**Grow it in place first.** The storage-location page documents *"Extend the size of the storage volume"*; that is less risky than moving the store.

**Moving it** follows the documented change-storage-location procedure, with the Elasticsearch directory and `ELASTICSEARCH_DATASTORE_PATH` in place of Cassandra's:

0. Back up first: *"Back up your data. An error in this procedure can result in data loss."* The page advises copying all storage files to a safe location and rehearsing on a test deployment
1. Stop the node: `sudo /opt/dynatrace-managed/launcher/dynatrace.sh stop`
2. Copy the data, keeping permissions: `cp -pR /old_location/elasticsearch/* /new_location/elasticsearch`
3. Fix ownership: `chown -R dynatrace:dynatrace /new_location`
4. Point `ELASTICSEARCH_DATASTORE_PATH` at the new location in `/etc/dynatrace.conf`. The new path *"It must be a directory, and it cannot be a symlink."*
5. Apply it: `nohup <PRODUCT_PATH>/installer/reconfigure.sh --no-start &`
6. Start the node: `sudo /opt/dynatrace-managed/launcher/dynatrace.sh start`
7. *"Check the logs to make sure all services started without issues."*

In community practice, the move is done one node at a time, with `_cluster/health` checked before each node — the storage-move page doesn't say either.

> <sub>**Sources:** [Change storage location (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-nodes/change-storage-location), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements). **Derived:** the Elasticsearch-specific commands substitute the Elasticsearch directory into the documented procedure, whose worked example uses Cassandra.</sub>

<a id="backup"></a>
## 8. Backup — the Elasticsearch Part

DTM-16 covers backup and disaster recovery as a whole. This section covers what's specific to this store.

**How it works.** *"The snapshot is performed, by default, every two hours, and it's incremental. Initially, Dynatrace copies the entire data set and then creates snapshots of the differences. Older snapshots are removed gradually once they're five days old."* Replicas are not duplicated: *"the backup excludes the replicated data."*

**Never delete its files.** *"Elasticsearch backs up incrementally, so it needs to be able to append recent changes to the previous backup. Do not remove Elasticsearch backup files."* A cleanup job on the backup share that prunes old files will break the chain.

**It grows on its own schedule.** *"Since Dynatrace keeps some of the older snapshots, backup size grows regardless of the current size on disk."* Also, *"Elasticsearch merges data segments over time, which results in certain duplicates in the backup."* Lowering retention (§4) shrinks the store before it shrinks the backup.

**What's included.** The backup settings (CMC **Settings > Backup**) offer three choices:

| Setting | Effect on this store |
|---------|----------------------|
| *"Exclude user sessions from the backup to remain compliant with the General Data Protection Regulation."* | User sessions are backed up unless you tick this |
| *"Include backup of Log Monitoring events."* | Log events are backed up **only if** you tick this |
| Exclude timeseries metric data | No effect here (Cassandra) |

**How much space.** *"Although the Elasticsearch backup doesn't contain data replicas, you use the total storage for the estimation because of incremental snapshots."* Plan for the full on-disk size of the store across all nodes. In heavy-RUM clusters, excluding user sessions *"might remove Elasticsearch backup estimation from the overall formula."*

**When it fails.** *"ElasticSearch backup problem."* is **not emailed** (§5.3). Check CMC **Home** (last backup) and CMC Events.

**Restoring.** Elasticsearch is restored once, on the seed node, before Cassandra:

```bash
sudo /opt/dynatrace-managed/utils/restore-elasticsearch-data.sh <path-to-backup>/<UUID>
```

> <sub>**Sources:** [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/back-up-and-restore-a-cluster), [Estimating cluster backup size (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/estimating-cluster-backup-size), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference). **Derived:** "log events only if you opt in" and "user sessions unless excluded" read the option wording; the page doesn't state the defaults separately.</sub>

<a id="failover-versions"></a>
## 9. Failover and Versions

**Multi-data-center clusters.** Premium High Availability watches this store as closely as Cassandra: *"If Mission Control (MC) detects that two or more Elasticsearch or Cassandra nodes in a data center (DC) are down for 15 minutes, MC automatically stops the server processes in that DC. MC then marks the DC as unhealthy."* Elasticsearch logs for that investigation are under `/var/opt/dynatrace-managed/log/elasticsearch/`. Two limits matter for health checks. A *red* `_cluster/health` does not trigger failover: *"Does Elasticsearch in RED status trigger the PHA failover mechanism? No. Dynatrace reacts only to Elasticsearch down status."* — a red store needs manual action. And automatic recovery covers *"outages longer than 15 minutes and shorter than 72 hours"* (DTM-16 §7.3).

**Which Elasticsearch you're running (Managed 1.340+).** Elasticsearch is upgraded with Managed itself: *"The Elasticsearch nodes are upgraded to version 8.19 to provide bug and security fixes and leverage performance improvements introduced by this update."* Managed 1.350 moves it again: *"The Elasticsearch nodes are upgraded to version 8.19.18 to provide bug and security fixes and leverage performance improvements introduced by this update."* There's nothing to do by hand: *"No manual user intervention or downtime is required"*. As with Cassandra, staying within the supported Managed releases is how the store stays patched.

> <sub>**Sources:** [Multi-data center failover (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/failover), [Managed 1.340 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-340), [Managed 1.350 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-350).</sub>

<a id="doc-gaps"></a>
## 10. What the Documentation Does Not Say

Checked against the Managed documentation on 09/28/2026 and **not found**:

| Gap | Working assumption in this notebook |
|-----|-------------------------------------|
| Disk watermarks set by Dynatrace for the store | A community KB article cites Elasticsearch's upstream 85/90/95% watermarks (§5.2); rely on the *Insufficient disk space* event and your own trend |
| What *"might be overloaded"* means, or what to do about it | Treat it like the log-pressure events (§6) |
| Where Davis problems and events are stored | Not in the docs. A Dynatrace product manager's 2019 forum answer puts *events* and *problems* in Elasticsearch ([what are the different type of data (Dynatrace community)](https://community.dynatrace.com/t/what-are-the-different-type-of-data/21768)) |
| A `dsfm:` self-monitoring metric for the store's own disk or health | Measure on the node (§5). Only log-*ingest* metrics are documented (§6) |
| An environment's log ingest limit: its value | The hardware page says where it is set: *"Go to Environments, select your environment, and adjust the limit in Cluster overload prevention settings."* Its value isn't documented; watch the rejected-events metric (§6). The Log Monitoring troubleshooting page answers *"Who can increase the ingestion limit per tenant?"* by referring readers to a Dynatrace product expert |

**Two conflicts in the docs:**

- **Snapshot interval.** *Backup and restore a cluster* says *"every two hours"*. The *Pre-upgrade information* page's Managed-vs-SaaS comparison table says *"Elasticsearch snapshots every 2 days"*. This notebook follows the operational backup page. Confirm the interval your cluster actually runs in CMC **Settings > Backup**.
- **Copy counts.** The backup page says *"there are two replicas in addition to the primary shard"*, which fits user sessions (three copies) but not log events (two). The retention and HA pages are the more specific source per data type (§2).

> <sub>**Sources:** [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/back-up-and-restore-a-cluster), [Pre-upgrade information (DT docs)](https://docs.dynatrace.com/managed/best-practices/up-information), [Data retention periods (DT docs)](https://docs.dynatrace.com/managed/administer/data-privacy/data-retention-periods), [Log Monitoring troubleshooting (DT docs)](https://docs.dynatrace.com/managed/ingest/log-monitoring-classic/lmc-troubleshooting), [Manage your monitoring environments (DT docs)](https://docs.dynatrace.com/managed/cluster/environments-and-licensing/manage-your-monitoring-environments), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements). **Observed 10/29/2026:** the environments page lists log quotas and Log Monitoring storage, but no per-minute ingest limit. **Observed 09/28/2026:** none of the four gaps is filled anywhere in the 2,681 pages under `/managed/` (crawled and searched for Elasticsearch disk thresholds and watermarks, the overload event, event-store statements, and `dsfm:` metric names — the only Elasticsearch-related `dsfm:` metrics found are the two log-ingest counters in §6).</sub>

<a id="recommendation"></a>
## 11. Recommended Approach

1. **Check `_cluster/health` on every node check.** `green` is the answer the docs give for a healthy multi-node cluster; raise anything else with support.
2. **Trend `du -sh /var/opt/dynatrace-managed/elasticsearch/` weekly on every node**, and watch for one node pulling away from the others.
3. **Audit retention before buying hardware.** List every environment with user-session retention above 35 days or with custom log retention, and confirm each one is worth its disk.
4. **Remember logs have one spare, not two.** When a node is down, treat the next failure as a log-availability incident, and bring the node back first.
5. **Read CMC Events for log-pressure and overload events, and chart the two log-ingest metrics.** None of the events email you.
6. **Protect the backup chain.** Size the target at the store's full on-disk size, exclude it from any file-pruning job, and decide deliberately whether log events are included.

<a id="summary"></a>
## 12. Summary and Next Steps

The Elasticsearch store holds RUM Classic user sessions in three copies and Log Monitoring events in two. Heavy RUM can make user sessions almost the whole store. Unlike Cassandra, its size is governed by retention settings you control per environment, although adaptive retention trims logs and leaves user sessions alone. It's healthy when `_cluster/health` is `green`, sizes stay even across nodes, and no log-pressure events appear. Its incremental backup protects user sessions by default, protects log events only on request, and depends on every earlier file staying in place.

**Next in the series:**

| Notebook | Layer |
|----------|-------|
| DTM-14: Cluster ActiveGates and Mission Control Connectivity | 4 — Connectivity |
| DTM-15: Capacity and Scaling | 3 — Capacity (node sizing and scale-out) |
| DTM-16: Backup, Upgrade, and Disaster Recovery | 5 — Lifecycle (full backup and restore) |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/managed).*</sub>
