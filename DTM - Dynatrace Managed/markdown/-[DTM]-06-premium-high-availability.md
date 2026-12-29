# DTM-06: Premium High Availability Across Two Data Centers

> **Series:** DTM — Dynatrace Managed | **Reference:** 06 — Premium High Availability | **Created:** December 2026 | **Last Updated:** 12/29/2026

> **Dynatrace Classic only.** This series applies to **Dynatrace Managed**, the self-hosted, on-premises deployment. None of it applies to Dynatrace SaaS.

## Overview

Premium High Availability (PHA) stretches one Managed cluster across two data centers, so the cluster survives losing a whole site. Other notebooks in this series each cover the part of PHA that fits their layer: choosing it (DTM-01), sizing it (DTM-15), failing over (DTM-16) and routing traffic (DTM-04). This notebook brings those parts together. It also covers what none of them does: the one-way migration to PHA, and running a cluster across two sites day to day.

**What you'll learn:**

- When PHA is the right answer, and when a smaller model is enough
- What PHA requires, and how to size both data centers
- Where your data lives in each site, and what is not copied
- The order of a migration to PHA, and what to settle before you start
- How failover works, and what you must do yourself
- How to grow, update and back up a cluster that spans two sites

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [When PHA Is the Right Answer](#when-pha)
3. [Requirements](#requirements)
4. [Sizing Both Data Centers](#sizing)
5. [Where the Data Lives](#data-layout)
6. [Migrating to PHA](#migration)
7. [Network Zones and ActiveGates Across Two Sites](#zones-activegates)
8. [Failover and Recovery](#failover)
9. [Day-2 Operations](#day-2)
10. [Readiness Checklist](#readiness)
11. [What the Documentation Does Not Say](#doc-gaps)
12. [Recommended Approach](#recommendation)
13. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace deployment** | A Dynatrace Managed cluster connected to Mission Control (PHA is not available offline) |
| **Access** | Cluster Management Console administrator; a Cluster API token for the migration procedure |
| **Query language** | None. Managed has no Grail, so this series has **no DQL cells** |
| **Version basis** | Written against the Managed documentation read 12/08/2026. Node limits are as of Managed 1.348 |

<a id="short-answer"></a>
## 1. Short Answer

Choose PHA when the cluster must survive losing a **whole data center**. A single cluster survives a node, and rack awareness survives a rack, or one of three sites under 10 ms apart (§2). PHA keeps an active copy of metrics, configuration and user sessions in a second site (raw transaction data is shared between the sites, §5) and fails over automatically through Mission Control.

It costs a matched second site. You need at least three nodes in each data center, the same number and hardware in both, and an online cluster within 100 ms round-trip time. The second site is redundancy, not extra capacity, so size for twice the nodes. **The migration is one-way**: there is no going back to one data center.

Grow it in **matched steps of three nodes per data center** (3, 6, 9 … 21 in each). Add nodes one at a time across the whole cluster, using the PHA installer flags.

> <sub>**Sources:** [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers) — *"You cannot reverse a migration to PHA."*, [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [PHA with rack awareness (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/pha-rack-aware).</sub>

<a id="when-pha"></a>
## 2. When PHA Is the Right Answer

Decide by **what you must survive**:

| You must survive | Model | Where it's covered |
|------------------|-------|--------------------|
| One node | A single cluster of 3+ nodes | DTM-01 §3, §4 |
| One rack, a room, or one of three sites under 10 ms apart | Rack awareness: three racks of three or more nodes | DTM-01 §4 |
| A whole data center | **PHA** | This notebook |
| A data center **and** a rack in the surviving one | PHA with rack awareness in each data center | §9 |
| A data center, with recovery from backup accepted | A restore into the same or a new site | DTM-16 §4, §8 |

For two sites, PHA is the documented mechanism that keeps a cluster running when one is lost: *"Use PHA for two locations that need geographic redundancy and automatic failover."* With three sites under 10 ms apart, the same page names rack awareness instead: *"Use rack awareness for three low-latency locations."* PHA *"is a self-contained solution that keeps monitoring running with no data loss and minimal downtime when a DC fails."* (§11 notes what "no data loss" leaves out.) A single cluster stretched across two sites doesn't get the same protection, because the nodes of one cluster must stay within 10 ms of each other. PHA lifts that limit: *"Asynchronous synchronization eliminates the 10 ms latency requirement that applies to Managed Clusters that span DCs."*

**A second, independent cluster is not PHA.** The documentation describes no standby arrangement between independent clusters. DTM-16 §8.1 covers what such a cluster can and can't do, and DTM-16 §8.2 sizes one to carry production.

> <sub>**Sources:** [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers), [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability), [Rack awareness (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/overview).</sub>

<a id="requirements"></a>
## 3. Requirements

| Requirement | What the docs say |
|-------------|-------------------|
| **Data centers** | Two: *"Premium High Availability (PHA) extends Dynatrace Managed high availability across two data centers (DC)."* |
| **Nodes** | *"Deploy at least six nodes, with three nodes per DC."* At most *"42 nodes, with no more than 21 nodes per DC."* |
| **Symmetry** | *"Size both data centers symmetrically, with the same number of nodes and the same hardware, including disk storage, in each."* |
| **Node hardware** | As for any node: *"CPU and RAM must be exclusively available for Dynatrace."* *"Turn off CPU power-saving mode."* |
| **Latency** | *"Keep round-trip network latency at 100 ms or less."* |
| **Network** | *"Open the same ports between nodes in one DC and in a Managed Cluster that spans two DCs."* *"All nodes in both data centers must be able to communicate with each other."* |
| **Encryption** | *"Encrypt the connections between nodes in different DCs. Dynatrace Managed doesn't create or install the required certificates."* |
| **Mission Control** | *"PHA is available only for online Managed Clusters."* It also drives failover: *"Mission Control controls the PHA multi-data center failover mechanism and instructs Nodekeepers on what to do."* (§8) |
| **Operating system** | *"cgroups version 1.0 and systemd version 219 or later"* |
| **Licence** | *"Use a license model that supports PHA"*. Confirm the entitlement with your Dynatrace account team before you plan. |
| **Commitment** | *"You cannot reverse a migration to PHA."* |

**The node limit counts both sites.** Managed 1.348 raised it: *"You can now scale out your Managed Cluster to 42 nodes (21 nodes per data center with Premium High Availability)"*. Before 1.348 the limit was 30 nodes, 15 per data center. Check your cluster's version before you plan past 15 nodes per site.

**Encryption is yours to arrange.** Dynatrace doesn't create the certificates, so put the certificate work on the project plan, with an owner and lead time.

> <sub>**Sources:**</sub>
> - <sub>[Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers)</sub>
> - <sub>[Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements)</sub>
> - <sub>[Add a data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/add-data-center)</sub>
> - <sub>[Multi-data center failover (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/failover)</sub>
> - <sub>[Managed 1.348 (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348) — *"Previously, a Managed Cluster was limited to 30 nodes (15 nodes per data center with Premium High Availability)."*</sub>

<a id="sizing"></a>
## 4. Sizing Both Data Centers

**A PHA node carries less than the same node in one site.** *"The second data center holds a copy of the data. As a result, a node of a given size serves fewer host units than the same node size in a Managed Cluster with one data center."* The hardware page gives PHA figures only for Large and XLarge nodes:

| Node size (PHA) | Max host units | Max Full-Stack OneAgents | Peak user actions/min | Same node in one site |
|-----------------|----------------|--------------------------|-----------------------|-----------------------|
| Large | 600 | 350 | 25,000 | 1,250 / 500 / 50,000 |
| XLarge | 1,250 | 700 | 50,000 | 2,500 / 800 / 100,000 |

**Multiply by every node in both sites.** *"Multiply them by the total number of nodes, not by the nodes in one data center."* The page's own example: *"To monitor 7,500 host units and up to 4,200 Full-Stack OneAgents with a peak load of 300,000 user actions per minute in a Premium High Availability deployment, you need six XLarge nodes. Place three nodes in one data center and three nodes in a second data center"*. That's 7,500 ÷ 1,250 = 6 nodes in total, three per site.

**Count the second site as redundancy.** *"For capacity planning in a PHA deployment, treat the nodes in the additional DC as redundant rather than as expanded capacity."* Headroom still applies inside each site. Plan for the one-third margin in DTM-15 §4, because *"Deployments operating at full capacity can drop data during a node failure."*

DTM-15 §2 sets these figures beside the single-site table, and DTM-15 §3 covers the levers for growing.

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers). **Derived:** the 7,500 ÷ 1,250 division restates the page's example against its own XLarge row.</sub>

<a id="data-layout"></a>
## 5. Where the Data Lives

| Data | In each data center | Source wording |
|------|---------------------|----------------|
| Metrics, configuration, user sessions (Cassandra) | Three copies | *"PHA stores three copies of all configuration data, metrics, and user sessions in each DC."* |
| Metric and event data, overall | All of it, in each site | *"The replication factor of three ensures that each location has all the metric and event data."* |
| Raw transaction data (traces, call stacks, database statements) | **A share, not a copy** | *"PHA distributes raw transaction data, such as distributed traces, call stacks, and database statements, across all DCs."* |
| Transaction storage, in any cluster | Not redundant | *"distributes transaction storage across all nodes and doesn't store it redundantly."* |

**Synchronization is asynchronous.** *"PHA synchronizes data asynchronously between DCs."* That is what lets the sites sit 100 ms apart instead of 10 ms.

**What a lost site takes with it.** Metrics, configuration and sessions survive in the other site. The raw transaction data held in the lost site does not, because it was distributed, not copied. Tell trace-heavy teams this before go-live: after a failover, the surviving site still has a representative share of the traces, but not all of them.

**The pages disagree on copy counts.** §11 records the conflict, and DTM-10 §8 records it for the architecture view.

> <sub>**Sources:** [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements). **Derived:** "a lost site takes its share of raw transaction data with it" combines the distribution sentence with the transaction-storage sentence.</sub>

<a id="migration"></a>
## 6. Migrating to PHA

**The documented path is an extension, not a fresh install.** *"To extend your Managed Cluster into a second data center for a Premium High Availability (PHA) deployment, follow the steps below."* Data center 1 is the cluster you already run. For a new deployment, the rack-aware guidance is to *"Install DC-1 rack-aware from the start, then add DC-2"* (§9).

The *Add a data center* page is the procedure, and its commands are not repeated here. This section covers what to decide and settle before you begin, and the order the procedure follows.

### 6.1 Before you start

- **Accept that it is one-way.** *"Plan the migration. You cannot reverse a migration to PHA."* Rehearse on a non-production cluster if you have one.
- **Take a fresh backup, then turn backup off.** The cluster *"must have backup turned off before you start the migration procedure."* *"Create a fresh Managed Cluster backup"* first.
- **Freeze updates.** The cluster *"must have automatic update turned off before you start the migration procedure. Do not upgrade the Managed Cluster during migration."*
- **Build data center 2 to match.** *"DC-2 replicates the data of DC-1, so designate the same number of nodes with the same hardware, including disk storage."*
- **Prove the network.** *"All nodes in both data centers must be able to communicate with each other."* Check latency and encryption against §3.
- **Review network zones first.** *"When you migrate and restart a Cluster node, Dynatrace changes the Embedded ActiveGate network zone from default to the node's data center name."* That *"can reroute OneAgent and Environment ActiveGate traffic that currently uses the default network zone."* Design the zones (§7) before the first node restarts.
- **Prepare a Cluster API token** with the `ServiceProviderAPI` scope that the procedure names.

### 6.2 The order of the procedure

*"Complete these steps in order"*. In outline:

1. Prepare data center 1's Elasticsearch for PHA, one node after another.
2. Stage the installer on data center 2's hosts, without running the script the console offers: *"Ignore this command, and do not run the provided script."*
3. Define the data center topology, and open the firewall rules between sites.
4. Install the data center 2 nodes. *"Run this command on every node in DC-2"*.
5. Replicate Cassandra into data center 2. This *"can take minutes to hours"*, and the rebuild step *"can take several hours"*.
6. Replicate Elasticsearch.
7. Migrate the server and the Nodekeeper.
8. Enable data center 2: turn on OneAgent traffic, then *"Enable backup in one of the data centers. Your backup is disabled after migration."* Confirm the deployment status page *"lists both data centers with all nodes healthy."*

**Plan the window around step 5.** Cassandra replication is the long pole, and backup stays off until step 8. Keep the gap between the fresh backup and re-enabling backup as short as the replication allows.

> <sub>**Sources:** [Add a data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/add-data-center), [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers), [PHA with rack awareness (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/pha-rack-aware). **Derived:** "plan the window around step 5" combines the replication durations with backup being off from the start to step 8.</sub>

<a id="zones-activegates"></a>
## 7. Network Zones and ActiveGates Across Two Sites

![Premium High Availability across two data centers](images/06-pha-two-data-centers.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Element | Data center 1 | Data center 2 |
|---------|---------------|---------------|
| Cluster nodes | 3+ nodes, same hardware, 3 copies of metrics and configuration | The same number and hardware |
| Network zone | dc-1 (alternative: dc-2) | dc-2 (alternative: dc-1) |
| Environment ActiveGates | 2+ in zone dc-1 | 2+ in zone dc-2 |
| Cluster ActiveGates | 2+ behind the load balancer | 2+ behind the load balancer |
| Between sites | Asynchronous sync, 100 ms RTT or less, encrypted links | |
| Mission Control | Health check every minute from each node; fails a site over when 2+ Cassandra or Elasticsearch nodes are down for 15 minutes | |
| Beyond the failover | No manual failover; disconnections up to 72 hours repair automatically, beyond that rebuild the site or recover from backup | |
-->

**Zones keep traffic local and give it somewhere to go.** *"PHA uses network zones to route telemetry to Cluster nodes in different DCs. Network zones let OneAgents and ActiveGates prefer local routes while retaining the ability to fail over to another DC during an outage."* Give each site its own zone, and make the other site's zone its alternative: *"For each network zone, you can configure one or more alternative zones—network zones that OneAgents should use when no ActiveGate from the primary zone is available."*

**ActiveGates must reach both sites.** *"Although PHA optimizes traffic between the data centers, ActiveGates should send data to both data centers for redundancy."* Where an application runs active-passive, *"keep ActiveGates active in the passive portions of the deployment"*. Run at least two of each ActiveGate job in each site, sized so the survivors carry the load (DTM-04 §4). DTM-04 §8 covers adding an ActiveGate to a pool.

**Put a load balancer in front of the web UI.** *"For Managed Clusters deployed in two data centers (using the Premium High Availability feature), Dynatrace recommends adding a load balancer that can optimize user access and handle failover across data centers."* Its target list must follow every node change: *"This list needs to be updated after node join or removal"* (DTM-14 §3).

> <sub>**Sources:**</sub>
> - <sub>[Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers)</sub>
> - <sub>[Network zones basic info (DT docs)](https://docs.dynatrace.com/managed/administer/network-zones-classic/network-zones-basic-info)</sub>
> - <sub>[Add a data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/add-data-center)</sub>
> - <sub>[Load balancing explained (DT docs)](https://docs.dynatrace.com/managed/cluster/network-and-endpoints/managed-load-balancing-explained)</sub>
> - <sub>[Set up a load balancer (DT docs)](https://docs.dynatrace.com/managed/cluster/network-and-endpoints/set-up-load-balancer)</sub>
> - <sub>**Derived:** "two of each job per site" applies DTM-04 §4's rule to each data center.</sub>

<a id="failover"></a>
## 8. Failover and Recovery

| Fact | Source wording |
|------|----------------|
| Mission Control controls failover; nothing local replaces it | *"There is no manual or local failover option that bypasses MC."* |
| Trigger: 2+ Elasticsearch or Cassandra nodes in one site down for 15 minutes | *"The Elasticsearch or Cassandra nodes must be down for 15 minutes for the failover mechanism to start."* |
| Elasticsearch RED status alone doesn't trigger it | *"No. Dynatrace reacts only to Elasticsearch down status."* |
| Automatic recovery covers outages between 15 minutes and 72 hours | Mission Control *"detects Elasticsearch or Cassandra node outages longer than 15 minutes and shorter than 72 hours."* |
| Network zones route telemetry between the sites | §7 |

**Mission Control decides, and only Mission Control.** *"Every minute, each Nodekeeper sends a health check to Mission Control."* *"If Mission Control (MC) detects that two or more Elasticsearch or Cassandra nodes in a data center (DC) are down for 15 minutes, MC automatically stops the server processes in that DC. MC then marks the DC as unhealthy."* There is no button to press: *"There is no manual or local failover option that bypasses MC."* The other site must be fit to take over: *"To transfer responsibility to another DC, it must be healthy at the time of failover."*

**If Mission Control can't be reached,** *"Without access to MC, the secondary DC doesn't autonomously detect that it needs to take over."* The surviving site can still serve, but only if the failed one is fully down: *"Shut down any nodes that are still running in the failed DC."* Write that into the runbook as a step with an owner.

**Up to 72 hours, it heals itself.** *"PHA automatically repairs network disconnections of up to 72 hours between DCs."* Where Cassandra was down for three hours or more, Nodekeepers also run Cassandra repairs (DTM-12 §8). The repair runs once: *"The repair process runs only once, even if it fails."* After the repair, *"After 30 minutes, Mission Control requests the Nodekeepers to change the responsibility override"*, and the cluster returns to normal.

**Past 72 hours, rebuild.** *"After 72 hours, Mission Control marks the Managed Cluster as not repaired after failover. Such a Managed Cluster is not reliable."* You then *"must restore or recreate the failed DC from either an operational DC or a backup."*

| Path | When | What it costs |
|------|------|---------------|
| **Rebuild from the surviving site** | The other site is healthy | The Cassandra rebuild step alone: *"Depending on the size of your Cassandra database, the rebuild can take several hours."* The rebuilt site keeps the lost site's name: *"During recovery to Target-DC, use the same name as the lost data center."* |
| **Recover from backup** | No healthy site to rebuild from | A full outage: *"Uninstall Dynatrace Managed on the nodes that still run, and then restore the data center from the backup."* |

DTM-16 §7 covers the failover sequence from the backup and disaster-recovery side.

> <sub>**Sources:**</sub>
> - <sub>[Multi-data center failover (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/failover)</sub>
> - <sub>[Recover from another data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/recover-from-data-center)</sub>
> - <sub>[Rebuild data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/rebuild-data-center)</sub>
> - <sub>[Recover from a backup (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/recover-from-backup)</sub>
> - <sub>**Derived:** "a full outage" follows from the backup path's uninstalling the nodes that still run.</sub>

<a id="day-2"></a>
## 9. Day-2 Operations

### 9.1 Grow in matched steps of three per data center

Keep both sites the same size at every planned stopping point, and grow each site by three nodes at a time: 3, 6, 9 … up to 21 nodes per data center. This is the node table on the PHA rack-awareness page. *"Each data center holds exactly three racks, matching the replication factor of Dynatrace data storage."* Its rows run from three nodes per data center (*"Not recommended, because rack awareness adds no failover tolerance"*) up to 21 (*"Maximum—21 nodes per DC"*). Steps of three keep the racks even, if you add rack awareness now or later. *"Dynatrace doesn't enforce a specific number of nodes per rack"*, so holding to this plan is yours to do.

| Nodes per data center | Total nodes | Notes |
|-----------------------|-------------|-------|
| 3 | 6 | The PHA minimum |
| 6 | 12 | |
| 9 | 18 | *"Dynatrace recommends three nodes per rack for production deployments—nine nodes per DC, 18 total."* |
| 12, 15, 18 | 24, 30, 36 | Growing for capacity |
| 21 | 42 | The maximum, from Managed 1.348 |

**Add one node at a time, across the whole cluster.** *"Only one node operation runs at a time across the whole Managed Cluster, so plan the two data centers sequentially."* Each node must finish joining first: *"You can't add more Cluster nodes until synchronization completes."* The sites are briefly unequal while a step is under way. Finish the step before you treat the cluster as done, and *"run the cleanup only after you add all the nodes you plan to add."* FAQ-29 walks through the single-site procedure.

**Use the PHA installer flags.** The generic add-node command is for a single site. On PHA, a node needs its data center: *"Without --datacenter and --datacenter-topology, the node joins with no data center assigned, which breaks Elasticsearch discovery"*. And *"--datacenter requires --premium-ha on"*. Managed 1.350 fixed an issue in which *"adding a new node to a Premium High Availability (PHA) cluster failed due to incorrect selection of a seed node"*. On an older cluster, check that fix before you grow.

### 9.2 Removing nodes

The rules for a single site apply across both: *"Remove no more than one node at a time. To avoid data loss, allow 24 hours before removing any subsequent nodes."* Shrink in the same matched steps, so the sites stay symmetric.

### 9.3 Updates and backups

- **Updates** run node by node: *"Run the update script for each node in sequence, one node at a time."* The update page says nothing specific to PHA (§11).
- **Backups** are taken from one site you choose: *"This step applies only if you have a multi-data center deployment (Premium High Availability deployment)."* Re-enable backup after every migration or rebuild, which turns it off: *"Turn on backup in one of the data centers. Migration turns off backup."*

### 9.4 Web UI from the seventh node

*"web UI traffic is by default turned off when installing the thirteenth and subsequent nodes (or the seventh and subsequent nodes in a data center for Premium High Availability)."* From a step to nine nodes per site onward, decide which nodes serve the UI, and update the load balancer to match (DTM-14 §4).

> <sub>**Sources:**</sub>
> - <sub>[PHA with rack awareness (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/pha-rack-aware)</sub>
> - <sub>[Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/cluster/installation/add-cluster-node)</sub>
> - <sub>[Managed 1.350 (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-350)</sub>
> - <sub>[Remove a cluster node (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-nodes/remove-a-cluster-node)</sub>
> - <sub>[Update a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/updates/update-cluster)</sub>
> - <sub>[Back up and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/cluster/backup-and-restore/back-up-and-restore-a-cluster)</sub>
> - <sub>[Rebuild data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/rebuild-data-center)</sub>
> - <sub>[Configure cluster capabilities (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/configure-cluster-capabilities)</sub>
> - <sub>**Derived:** "shrink in matched steps" applies the symmetry rule (§3) to removals.</sub>

<a id="readiness"></a>
## 10. Readiness Checklist

Work through rows 1–8 before the migration, rows 9–11 as acceptance after it, and rows 12–14 as standing operations.

| # | Area | Check | Good looks like | § |
|---|------|-------|-----------------|---|
| 1 | Sites | Two data centers, each with 3+ nodes | The same node count and hardware in both, disk included | §3 |
| 2 | Hardware | Resources dedicated to Dynatrace | *"CPU and RAM must be exclusively available for Dynatrace."* *"Turn off CPU power-saving mode."* | §3 |
| 3 | Capacity | The whole load fits with one site counted as redundancy | PHA figures × every node; a one-third margin within each site | §4 |
| 4 | Network | Latency, reachability and encryption between sites | 100 ms RTT or less; every node reaches every node; certificates in place with an owner | §3 |
| 5 | Mission Control | Every node reaches Mission Control | *"All Cluster nodes must be able to communicate with Mission Control to receive software updates and exchange data."* | §3, §8 |
| 6 | Licence | The PHA entitlement | Confirmed with your Dynatrace account team | §3 |
| 7 | Network zones | One zone per site, the other as its alternative | Designed before the first node restart | §6.1, §7 |
| 8 | Migration readiness | Backup, updates, token, decision | Fresh backup taken, then backup and automatic update off; Cluster API token ready; irreversibility signed off | §6.1 |
| 9 | Migration complete | Both sites healthy | The deployment status page *"lists both data centers with all nodes healthy."* | §6.2 |
| 10 | Backup | Backup back on | Enabled in one data center after the migration | §6.2, §9.3 |
| 11 | ActiveGates and load balancer | Traffic reaches both sites | 2+ ActiveGates per job in each site sending to both; load balancer lists only nodes that serve the UI | §7, §9.4 |
| 12 | Runbooks | Failover, unreachable Mission Control, and past 72 hours | An owner for shutting down a failed site; the rebuild and backup paths written up | §8 |
| 13 | Growth | Matched steps of three per data center | One node operation at a time, with the PHA installer flags | §9.1 |
| 14 | Monitoring | Both sites watched as one cluster | Cassandra and Elasticsearch node health in each site, inter-site latency, Mission Control connectivity, certificate expiry | §8 |

**Failover can't be triggered on demand.** There is no manual failover, so a failover rehearsal means creating the real trigger: two or more Cassandra or Elasticsearch nodes in one site down for 15 minutes. In a rack-aware site they must be in different racks: *"If two or more Cassandra nodes fail in the same rack, Dynatrace considers the DC healthy."* The page gives the same rule for Elasticsearch: *"If two or more Elasticsearch nodes fail in the same rack, Dynatrace considers the DC healthy."* In community practice, teams rehearse this on a non-production PHA cluster, or plan it with Dynatrace support. Confirm with support before you take nodes down on purpose in production.

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Cluster node ports (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/cluster-node-ports), [Add a data center (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/add-data-center), [Multi-data center failover (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/failover). **Derived:** rows 1, 3, 4 and 6–13 restate the sections named in the last column. Row 14 and the rehearsal paragraph are community practice, not documented steps.</sub>

<a id="doc-gaps"></a>
## 11. What the Documentation Does Not Say

Read 12/08/2026. Treat each item as a question for Dynatrace support before you rely on an answer.

**Conflicts between pages**

- **Copy counts.** The multi-data-center page says in one section that *"The Managed Cluster maintains two copies of this data"*. Elsewhere it says *"PHA stores three copies of all configuration data, metrics, and user sessions in each DC."* The single-cluster page says *"The Managed Cluster maintains three copies of this data"*. This notebook uses three per site, from the PHA-specific sentence.
- **Full copy or share?** The page says *"PHA keeps a full, active copy of your data in the second DC."* It also says *"PHA distributes raw transaction data, such as distributed traces, call stacks, and database statements, across all DCs."* This notebook follows the second for raw transaction data (§5).
- **"No data loss."** The same page says PHA runs *"with no data loss"*, but also that it *"distributes raw transaction data"* across sites instead of copying it (§5), and that *"Deployments operating at full capacity can drop data during a node failure."*
- **Which nodes Cassandra repairs.** The failover page says the repair runs on *"all nodes in the unhealthy DC"*, and in its FAQ that *"Dynatrace repairs only the nodes that were down."* (DTM-12 §11).
- **The add-node command.** The generic add-node page gives no PHA flags. The PHA rack-awareness page warns that a node added without them *"joins with no data center assigned"* (§9.1).

**Not stated anywhere read**

- Whether nodes must be added in pairs. The docs state symmetry and one operation at a time, but no order between sites beyond *"plan the two data centers sequentially."*
- Any PHA-specific order for updates across the two sites.
- How many Cluster ActiveGates to run per site, and any DNS guidance for two sites.
- A bandwidth figure between sites, or a recovery-point figure for the raw transaction data in a lost site.
- Whether the migration in §6 needs downtime.

> <sub>**Sources:**</sub>
> - <sub>[Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/multi-data-centers)</sub>
> - <sub>[Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability)</sub>
> - <sub>[Multi-data center failover (DT docs)](https://docs.dynatrace.com/managed/cluster/premium-high-availability/failover) — *"If Cassandra was down for three hours or more, Nodekeepers also run Cassandra repairs, one by one, on all nodes in the unhealthy DC."*</sub>
> - <sub>[Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/cluster/installation/add-cluster-node)</sub>
> - <sub>[PHA with rack awareness (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/pha-rack-aware)</sub>

<a id="recommendation"></a>
## 12. Recommended Approach

1. **Choose PHA only to survive a whole data center.** For a node or a rack, a single cluster or rack awareness is enough. With three sites under 10 ms apart, rack awareness also survives losing one of them (§2).
2. **Confirm the entitlement, the latency, the certificates and Mission Control connectivity** before anything else. Each one can block the project (§3).
3. **Size for twice the nodes**, with PHA figures multiplied by every node in both sites, and a one-third margin within each site (§4).
4. **Tell trace-heavy teams** that raw transaction data is shared between sites, not copied (§5).
5. **Design network zones before the migration**, because the first node restart renames the embedded ActiveGate zones (§6.1, §7).
6. **Migrate in one planned window**, with a fresh backup, updates frozen, and data center 2 built to match. Plan the window around Cassandra replication, and re-enable backup at the end (§6).
7. **Write the failover runbook for an unreachable Mission Control**: who shuts down the failed site, and how (§8).
8. **Grow and shrink in matched steps of three nodes per data center**, one node at a time across the cluster, using the PHA installer flags (§9.1, §9.2).
9. **Re-enable backup after every migration or rebuild**, and update the load balancer after every node change (§9.3, §9.4).
10. **Sign off the readiness checklist** before the migration, again after it, and keep its operating rows current (§10).

<a id="summary"></a>
## 13. Summary and Next Steps

PHA protects a Managed cluster against losing a data center, at the cost of a matched second site and a one-way migration. Size both sites for redundancy rather than capacity, and design network zones before you migrate. Grow in matched steps of three nodes per data center, and know which parts of failover are automatic and which are yours.

**Related in the series:**

| Notebook | Covers |
|----------|--------|
| DTM-01: Cluster Design Best Practices | Choosing an availability model (§4) |
| DTM-15: Capacity and Scaling | PHA sizing beside the single-site figures, and the levers for growing |
| DTM-16: Backup, Upgrade, and Disaster Recovery | Failover from the disaster-recovery side (§7), and second clusters (§8), including sizing one to carry production (§8.2) |
| DTM-04: ActiveGate Deployment on Managed | ActiveGates per data center, network zones, and adding ActiveGates to a pool (§8) |
| DTM-12: Cassandra Metrics Store Health | Automatic repair after a failover |

**Series map:** DTM-00: The Dynatrace Managed Journey routes every notebook in this series.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/managed).*</sub>
