# DTM-15: Capacity and Scaling

> **Series:** DTM — Dynatrace Managed | **Reference:** 15 — Capacity and Scaling | **Created:** September 2026 | **Last Updated:** 12/29/2026

> **Dynatrace Classic only.** This series applies to **Dynatrace Managed**, the self-hosted, on-premises deployment. None of it applies to Dynatrace SaaS.

## Overview

A Managed cluster can have every node up, every store healthy and every link open, and still be failing its users because it can't keep up. This notebook is layer 3 of the DTM-10 health model: **capacity**. It covers how Dynatrace sizes a cluster, the three directions you can grow it in, how much headroom to keep for a node failure, the signals that say you've run out, and the settings that shape how much load reaches the cluster at all.

**What you'll learn:**

- How node size maps to host units, user actions and storage, and why Premium HA halves it
- When to scale out, up, or just add disk, and when the answer is more ActiveGates
- The headroom rule, and why it exists
- Which capacity events can email you, and which can't
- The environment-level settings that cap load, and the one to change after every hardware change when you use Log Monitoring

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [The Sizing Model](#sizing-model)
3. [Three Ways to Scale](#scaling)
4. [Headroom for a Node Failure](#headroom)
5. [Capacity Signals](#signals)
6. [Controls That Shape the Load](#controls)
7. [Adding and Removing Nodes — the Capacity View](#add-remove)
8. [What the Documentation Does Not Say](#doc-gaps)
9. [Recommended Approach](#recommendation)
10. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace deployment** | A self-hosted **Dynatrace Managed** cluster. Nothing in this series applies to Dynatrace SaaS. |
| **Access** | Cluster Management Console (CMC) administrator access; for the self-monitoring metrics, access to the environment where they're reported |
| **Query language** | None. Managed has no Grail, so this series has **no DQL cells**. Every check is a CMC view, a cluster event, a dashboard, or a classic metric |
| **Read first** | DTM-10 (health model), DTM-12 and DTM-13 (store sizing) |
| **Version basis** | Written against the Managed documentation read 09/29/2026 |

<a id="short-answer"></a>
## 1. Short Answer

- **Size by host units and peak user actions per node**, from the hardware guide's table, and plan to grow. The docs put it plainly: *"it's more important to be able to add capacity as your monitoring needs increase."*
- **Premium High Availability roughly halves per-node capacity**, so the same load needs about twice the nodes.
- **Keep one-third headroom:** *"Plan for a processing capacity one-third higher than typical utilization."* When a node fails, its traffic moves to the others.
- **Adaptive load reduction is the headline signal.** Occasional episodes are fine; *"consistent use for intervals of 15 minutes or longer"* costs data accuracy. It can email you; cluster traffic control and heap-memory pressure can't.
- **With Log Monitoring, every hardware change needs a configuration change.** The hardware guide's Log Monitoring recommendations add: *"Update the Managed Cluster ingest limit via Cluster Management Console or REST API whenever hardware changes."*

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability), [Adaptive traffic management for Managed (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-oneagent/adaptive-traffic-management-managed), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference).</sub>

<a id="sizing-model"></a>
## 2. The Sizing Model

**Start from the table, and expect to be wrong.** *"Exact sizing of a Managed Cluster isn't always possible, especially in environments with growing traffic. While upfront analysis is useful, it's more important to be able to add capacity as your monitoring needs increase."*

| Node size | Max host units (per node) | Max Full-Stack OneAgents (per node) | Peak user actions/min (per node) | Min spec | Disk IOPS |
|-----------|---------------------------|-------------------------------------|----------------------------------|----------|-----------|
| Micro | 50 | 25 | 1,000 | 4 vCPUs, 32 GB RAM | 500 |
| Small | 300 | 100 | 10,000 | 8 vCPUs, 64 GB RAM | 3,000 |
| Medium | 600 | 250 | 25,000 | 16 vCPUs, 128 GB RAM | 5,000 |
| Large | 1,250 | 500 | 50,000 | 32 vCPUs, 256 GB RAM | 7,500 |
| XLarge | 2,500 | 800 | 100,000 | 64 vCPUs, 512 GB RAM | 10,000 |

**Two limits, not one.** *"Both columns are limits, so check which one your environment reaches first. Hosts with a lot of memory usually reach the host units limit first, while many small hosts usually reach the OneAgent limit first."*

Storage per node size is in DTM-12 §3 (metrics) and DTM-13 §3 (Elasticsearch). The docs give three worked examples: *"To monitor up to 7,500 host units and up to 2,400 Full-Stack OneAgents with a peak load of 300,000 user actions per minute, you need three XLarge nodes"*; *"To monitor 500 host units and up to 300 Full-Stack OneAgents with a peak load of 25,000 user actions per minute, you need three Small nodes"*; and, for many small hosts, 900 hosts of 8 GiB need 4 Medium nodes, because *"Based on host units alone, three Small nodes would be enough, but they serve only 300 Full-Stack OneAgents."*

**What a host unit is.** Host units are sized by memory, not by what runs on the host: *"We use the amount of RAM on a monitored server as a measuring stick to determine the size of a host"* For full-stack monitoring, the licensing table counts a 16 GiB host as one host unit and smaller hosts fractionally (8 GiB is 0.50, 4 GiB is 0.25). Between the table's steps, *"the number is rounded up. For example, a host with 12 GiB RAM consumes 1 host unit because 12 GiB falls between 8 GiB and 16 GiB."* The environments page words it more coarsely (*"a host with 16 GB of RAM (or any portion thereof) equates to one host unit"*); the hardware guide's worked example uses the table: *"900 hosts with 8 GiB RAM each (450 host units"*.

**Premium HA sizes differently.** The Premium High Availability table gives a Large node 600 host units, 350 Full-Stack OneAgents and 25,000 user actions per minute (standard: 1,250, 500 and 50,000), and an XLarge node 1,250, 700 and 50,000 (standard: 2,500, 800 and 100,000), so roughly half for host units and user actions. Its worked example needs twice the nodes for the same load: *"you need six XLarge nodes. Place three nodes in one data center and three nodes in a second data center"*. DTM-06 §4 sizes both data centers end to end.

**Bigger isn't better.** *"Dynatrace Managed runs resiliently on instances with 1 TB+ RAM/128 cores (2XLarge) and lets you monitor more entities, but this setup doesn't use the hardware optimally. Instead, consider using smaller instances (Large or XLarge)."*

**In the cloud,** the docs list an instance family per provider: AWS `r6i`, Azure `E…as v6`, Google Cloud `n4-highmem`. The guidance is *"Maintain a vCPU to random access memory ratio of 1:8 to optimize performance."*

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Manage your monitoring environments (DT docs)](https://docs.dynatrace.com/managed/cluster/environments-and-licensing/manage-your-monitoring-environments), [Cloud requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/cloud-deployment/managed-cloud-requirements), [Application and Infrastructure Monitoring (Host Units) (DT docs)](https://docs.dynatrace.com/managed/administer/license/classic-licensing/application-and-infrastructure-monitoring). **Derived:** "roughly half" compares the standard and Premium HA rows for the Large and XLarge node sizes on the same page.</sub>

<a id="scaling"></a>
## 3. Three Ways to Scale

The hardware guide names three dimensions:

| Dimension | From the docs | What to watch |
|-----------|---------------|---------------|
| **Out** | *"Dynatrace Managed supports up to 42 Cluster nodes."* (from Managed 1.348; 30 before, and 21 / 15 per data center with Premium HA) | Every node must *"Have the same hardware configuration"* |
| **Up** | *"Vertical scaling : Add more random access memory (RAM) or central processing unit (CPU) capacity per node."* | Every node of a multi-node cluster must *"Have the same hardware configuration"*; with Log Monitoring, *"When adding CPUs or RAM, keep all nodes equally sized."* |
| **Storage** | *"Storage scaling: Use resizable disk volumes."* | *"Use resizable disk partitions, for example with Logical Volume Manager (LVM)."* and *"Use the same partition size on all Cluster nodes."* |

**Which one?** The docs state a preference in one case. For Log Monitoring: *"Add more Cluster nodes rather than increasing hardware per node for a more resilient configuration."* Scaling out also spreads the three replicas (DTM-12 §2) and the Elasticsearch store across more machines. Storage growth alone suits a cluster whose stores are filling while CPU and memory are comfortable.

Two storage rules make later growth possible: *"Store Dynatrace binaries and the data store on separate mount points so you can resize the data store independently."* and *"Don't store Dynatrace data on the root volume to avoid complexity when resizing later."*

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Managed 1.348 (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348) — *"Previously, a Managed Cluster was limited to 30 nodes (15 nodes per data center with Premium High Availability)."* **Derived:** "scaling out spreads the replicas" combines the scale-out dimension with replication across nodes (DTM-12 §2, DTM-13 §2).</sub>

### 3.1 Which lever? Start from what is constrained

The three dimensions answer different shortages, and one more lever sits outside the cluster: the Environment ActiveGates that carry OneAgent traffic to it. Match the signal you actually see to the lever. Don't start from the hardware you would like to buy.

![Which Lever? Start From What Is Constrained](images/15-scaling-decision-tree.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| If this is what you see | Reach for |
|-------------------------|-----------|
| An ActiveGate over 50% CPU / 80% memory with one ActiveGate of its pool down | Add Environment ActiveGates in the same zone, group and purpose (DTM-04 §8) |
| Adaptive load reduction for 15+ minutes, or the "should be scaled-out!" event | Scale out: add nodes, same hardware, one at a time, up to 42 nodes |
| Node count fixed, CPU or RAM short on every node alike | Scale up every node equally; keep nodes identical; 2XLarge is not optimal |
| Disk filling, CPU and memory comfortable | Grow storage: resizable volumes, same partition size on all nodes. Metrics store over 2 TB per node: scale out instead |
| Load you did not plan for (new hosts, raised capture settings, a noisy environment) | Shape the load first: quotas, overload prevention, OneAgent settings (§6) |
After any change: re-check one-third headroom; with Log Monitoring, update the ingest limit.
Deciding whether to keep growing Managed at all? The M2S series covers the move to SaaS.
For environments where SVG doesn't render
-->

**Why each branch points where it does:**

- **ActiveGates first, when only they are hot.** The ActiveGate guide's limit is per machine: *"It is recommended that the machine on which ActiveGate is running should not exceed 50% CPU and 80% memory."* A saturated ActiveGate pool is fixed by growing the pool, not the cluster (DTM-04 §8). Check that the cluster's own signals (§5) are quiet before adding nodes.
- **Sustained load reduction means nodes.** Brief episodes are tolerable, but *"consistent use for intervals of 15 minutes or longer can impact the accuracy of your monitoring data and metrics"*. The documented fixes are *"Adding hardware and a new Dynatrace Managed cluster node"* or *"Adjusting OneAgent settings to reduce the incoming traffic."* The *"Your Dynatrace Managed cluster should be scaled-out!"* event says the same thing, and it always emails.
- **Scale up only across the board.** *"Vertical scaling: Add more random access memory (RAM) or central processing unit (CPU) capacity per node."* Every node must still *"Have the same hardware configuration"*, so it means every node. At the top end, bigger stops paying: the 2XLarge note says such a setup *"doesn't use the hardware optimally."* With Log Monitoring, the docs prefer nodes: *"Add more Cluster nodes rather than increasing hardware per node for a more resilient configuration."*
- **Disk alone is a storage job, until the metrics store is too large per node.** *"Storage scaling: Use resizable disk volumes."* The metrics store has its own per-node ceiling: *"Keep the Long-term Metrics Store data below 2 TB per node."* More disk doesn't lower that figure, but more nodes do: *"For four or more nodes, the per-node storage requirement decreases."* (DTM-12 §3, §7).
- **Unplanned load is shaped before it is bought for.** Quotas, cluster overload prevention and adaptive capture control decide how much load reaches the cluster (§6).

**Whatever the lever,** re-check the one-third headroom at the new size (§4), and with Log Monitoring update the ingest limit after the hardware change (§6). If the question is whether to keep growing Managed at all, the **M2S** series (Managed to SaaS Migration) covers that path.

> <sub>**Sources:**</sub>
> - <sub>[Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements) — *"For four or more nodes, the per-node storage requirement decreases."*</sub>
> - <sub>[Adaptive traffic management for Managed (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-oneagent/adaptive-traffic-management-managed), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference)</sub>
> - <sub>[Linux ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-activegate/linux/linux-activegate-hardware-and-system-requirements)</sub>
> - <sub>**Derived:** the tree maps each documented signal to the documented lever for the resource it measures. "ActiveGates first, when only they are hot" and "shape before buying" are this notebook's ordering, not a documented sequence.</sub>

<a id="headroom"></a>
## 4. Headroom for a Node Failure

A three-node cluster survives losing a node (DTM-10 §4), but the survivors take the load: *"If a node fails, the NGINX load balancer automatically redirects all OneAgent traffic to the remaining working nodes."* If they were already near their limit, the failure turns a redundancy event into a capacity event. The docs' answer is a fixed margin: *"Plan for a processing capacity one-third higher than typical utilization."*

Read the margin against the whole cluster's processing capacity, not one node's: a cluster whose typical load already uses most of its capacity has no room for either a failure or a spike. In community practice, the sizing table's per-node figures (§2) are the reference for "capacity" here — verify with your own load, since the docs don't state how the one-third is measured.

### 4.1 Do the arithmetic for your node count

When a node fails, its share of the load moves to the others. If every node runs at a typical utilization *u*, the survivors run at about *u × n ÷ (n − 1)* after one loss. That assumes the load spreads evenly and grows in proportion, which the docs don't promise:

| Nodes | Survivors after one loss, at 75% typical | Highest typical load that keeps survivors at 100% |
|-------|------------------------------------------|---------------------------------------------------|
| 3 | about 113% | about 67% |
| 4 | 100% | 75% |
| 5 | about 94% | 80% |
| 6 | 90% | about 83% |

One-third headroom puts typical load at three-quarters of capacity (75%). That covers one lost node from four nodes up. **On a three-node cluster it doesn't:** the two survivors would carry half as much again as they do today. A three-node cluster needs typical load nearer two-thirds, or an accepted risk of load reduction (§5.1) until the failed node is back.

The same arithmetic applies to planning for two lost nodes on five or more (DTM-10 §4). Five nodes at 75% leave three survivors at 125%, so typical load would have to stay at or below 60%.

> <sub>**Sources:** [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/cluster/single-cluster-high-availability). **Derived:** §4.1 applies the one-third rule to a failed node's traffic moving to the survivors; the even-spread assumption is this notebook's.</sub>

<a id="signals"></a>
## 5. Capacity Signals

![Capacity: What Tells You, and What You Can Do](images/15-capacity-signals-and-levers.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Signal | Emailed |
|--------|---------|
| Adaptive load reduction activated | Configurable |
| Cluster traffic control | No |
| Cluster node undersized / cluster should be scaled out | Configurable / Yes |
| Heap memory emergency / cleanup | No |
| Capacity indicator (Cluster health self-monitoring dashboard) | — dashboard |
| Throughput drop (dsfm:server.*) | — metric |

| Lever |
|-------|
| Scale out — add nodes, up to 42 from Managed 1.348 (30 before), same hardware |
| Scale up — more CPU / RAM, keep nodes equal |
| Grow storage — resizable volumes, separate mounts |
| With Log Monitoring, update the ingest limit after every hardware change |
| Shape the load — quotas, overload prevention, capture control |
| Reduce incoming traffic — OneAgent settings |

Levers are not matched to the signal on the same row; the §3.1 decision table maps signals to levers.
Headroom rule: plan processing capacity one-third higher than typical utilization.
For environments where SVG doesn't render
-->

### 5.1 Adaptive load reduction

The main one. *"Because Dynatrace Managed environments can process a limited number of service calls per minute (depending on the node CPU amount and memory availability)"*, the cluster protects itself when an environment exceeds that: *"New incoming distributed traces are skipped in a random fashion, reducing gradually the number of processed distributed traces."* Brief episodes are fine. *"While occasional activation (for example, to cover spikes) will not harm the fidelity of your monitoring data, consistent use for intervals of 15 minutes or longer can impact the accuracy of your monitoring data and metrics because not all data is processed."*

The docs name the long-term fixes: *"Adding hardware and a new Dynatrace Managed cluster node to provide your Dynatrace Managed cluster with the necessary resources to process the additional data."* and *"Adjusting OneAgent settings to reduce the incoming traffic."*

### 5.2 The events

| Event | Severity | Emailed |
|-------|----------|---------|
| *"Server %d activated Adaptive Load Reduction."* | WARNING | Configurable |
| *"Your Dynatrace Managed cluster node {0} is undersized!"* | SEVERE | Configurable |
| *"Your Dynatrace Managed cluster should be scaled-out!"* | SEVERE | **Yes** |
| *"Cluster traffic control: OneAgent monitoring was disabled on recently connected hosts to avoid cluster overload."* | SEVERE | **No** |
| *"Heap memory: Server %d started memory emergency mode."* | SEVERE | **No** |
| *"Heap memory: Server %d triggered a hard memory cleanup action."* | SEVERE | **No** |

Don't assume a *Configurable* event emails. The events page contradicts itself on the default, and its own default example sets `adaptiveLoadReductionActivated` to `sendEmail: false` (DTM-10 §6.2), so set it explicitly. The one capacity event that always emails is *should be scaled-out!*. Traffic control is the most serious, since new hosts stop being monitored, and it never emails.

### 5.3 The dashboard and the metrics

- **Capacity indicator.** The *Cluster health self-monitoring* dashboard *"shows aggregated data for all environments in your Managed Cluster. It includes current utilization and an indicator of whether the Managed Cluster has sufficient capacity for the current load."* It lives in the local self-monitoring environment. Whether every cluster has one is contradicted between two pages (§8).
- **Reading the indicator.** A Dynatrace blog on Managed self-monitoring (Managed 1.230) explains the scale: *"a cluster utilization of 50% should allow you to roughly double the currently processed load before the cluster reaches its maximum capacity."* At the top end, *"Red status: When utilization reaches the red area, the cluster is at maximum capacity."* It adds a caution: *"cluster utilization might show healthy operation (green status) when only 80% of the service calls are captured"*. Read utilization together with the capture rate and adaptive load reduction (§5.1).
- **The built-in dashboard (Managed 1.348).** *"Starting with Dynatrace Managed version 1.348, a preset dashboard for Managed Cluster self-monitoring is built into your local self-monitoring environment."* It *"replaces the Dynatrace Self-Monitoring (Managed) extension, which is now end-of-life, and includes updated performance indicators that reflect current Managed Cluster scalability."* The notes advise: *"Disable the Dynatrace Self-Monitoring (Managed) extension in your local self-monitoring environment."* The extension's Hub listing is already gone (it returned 404 on 11/11/2026), as the notes forecast: *"The Dynatrace Self-Monitoring (Managed) extension will be removed from Hub in an upcoming release."* Until 1.348 reaches your cluster, an extension you already run remains the working path.
- **Throughput.** The self-monitoring metrics `dsfm:server.service_calls.received`, `dsfm:server.spans.received`, `dsfm:server.rum.action_count` and `dsfm:cluster.oneagent.agent_modules` track what reaches the cluster. *"A steady number of monitored hosts and modules, service calls received, and user sessions/actions per minute together indicate a healthy Dynatrace environment. A significant drop in these metrics might indicate a problem"*.

> <sub>**Sources:**</sub>
> - <sub>[Adaptive traffic management for Managed (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-oneagent/adaptive-traffic-management-managed)</sub>
> - <sub>[Configure Cluster event notifications (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/configure-cluster-event-notifications), [Event notification reference (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/cluster-event-notifications-reference)</sub>
> - <sub>[Proactive self-monitoring for Dynatrace Managed (Dynatrace blog)](https://www.dynatrace.com/news/blog/proactive-self-monitoring-ensures-seamless-operations-for-dynatrace-managed-at-scale/), [Managed 1.348 release notes (DT docs)](https://docs.dynatrace.com/managed/news/managed/sprint-348)</sub>
> - <sub>[Local self-monitoring (DT docs)](https://docs.dynatrace.com/managed/cluster/local-self-monitoring), [Self-monitoring metrics (DT docs)](https://docs.dynatrace.com/managed/observe/metrics-classic/self-monitoring-metrics)</sub>

<a id="controls"></a>
## 6. Controls That Shape the Load

Capacity is also a matter of how much load you let in. Three sets of controls live on each environment's configuration page in the CMC (**Environments** → an environment).

**Quotas.** You can set the total as well as the monthly and annual quotas for an environment: host units, custom metrics, user sessions, synthetic monitors, log volume and storage. They're hard limits: *"Once any one of these limits is consumed, the respective monitoring will no longer be available"*.

**Cluster overload prevention.** Here you set the environment quota of *"Number of newly monitored entry point traces captured per process/minute"*. *"The default value is 1,000, however, the environment quota can be increased to 100,000."* Within that, each environment's **Adaptive capture control** (Settings > Server-side service monitoring > Deep monitoring) tunes how much of the incoming traffic is captured. Raising both has a price: *"Setting the environment quota and adaptive capture control values too high can cause resource shortages and increase hardware expenditures."*

**The ingest limit, after every hardware change (Log Monitoring).** Under its Log Monitoring requirements, the hardware guide adds: *"Update the Managed Cluster ingest limit via Cluster Management Console or REST API whenever hardware changes."* The hardware guide places it in the same section: *"Go to Environments, select your environment, and adjust the limit in Cluster overload prevention settings."* If the cluster scales out but its limits stay where they were, the new capacity sits unused.

> <sub>**Sources:** [Manage your monitoring environments (DT docs)](https://docs.dynatrace.com/managed/cluster/environments-and-licensing/manage-your-monitoring-environments), [Adaptive traffic management for Managed (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-oneagent/adaptive-traffic-management-managed), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Cluster Management Console (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-management-console). **Derived:** "new capacity sits unused" follows from the instruction to update the limit whenever hardware changes.</sub>

<a id="add-remove"></a>
## 7. Adding and Removing Nodes — the Capacity View

DTM-11 §5 covers the operations and DTM-12 §7 what they do to Cassandra. From a capacity point of view:

**Before adding a node,** every node in a multi-node cluster must *"Have the same hardware configuration"*, *"Synchronize with NTP"*, *"Be in the same time zone"*, *"Communicate over a private network on the required ports"*, *"Have a network latency between nodes of 10 ms or less"*, and *"Have matching Dynatrace Managed system user and group identifiers on all nodes"*.

**Give the new node enough disk.** The docs show the arithmetic: in a two-node cluster whose disks are 9 TB full, *"a third node needs a minimum of 6 TB: (9 TB + 9 TB) / 3 = 6 TB. Anything below the calculated minimum is a misconfiguration."*

**Expect it to take time.** *"Full data synchronization can take a couple of hours."* *"You can't add more Cluster nodes until synchronization completes."* So scaling by several nodes takes several windows, and in a capacity emergency relief arrives node by node.

**Then finish the change:**

- From the 13th node (or the 7th node in a data center, on Premium HA), *"web UI traffic is by default turned off"* (DTM-14 §4).
- Update any load balancer: its target list: *"This list needs to be updated after node join or removal."*
- With Log Monitoring, update the ingest limit (§6).

**Removing a node** puts its load on the survivors. Check the one-third headroom against the smaller cluster first, and remember *"Remove no more than one node at a time."* (DTM-11 §5).

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/cluster/installation/add-cluster-node), [Configure cluster capabilities (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-settings/configure-cluster-capabilities), [Set up load balancer (DT docs)](https://docs.dynatrace.com/managed/cluster/network-and-endpoints/set-up-load-balancer), [Remove a cluster node (DT docs)](https://docs.dynatrace.com/managed/cluster/cluster-nodes/remove-a-cluster-node). **Derived:** "relief arrives node by node" follows from synchronization blocking the next addition; "check headroom against the smaller cluster" applies §4 to a removal.</sub>

<a id="doc-gaps"></a>
## 8. What the Documentation Does Not Say

**Not found**, in the Managed documentation read 09/29/2026:

| Gap | Working assumption in this notebook |
|-----|-------------------------------------|
| A numeric threshold behind the dashboard's "sufficient capacity" indicator, or behind adaptive load reduction | The blog's utilization scale (§5.3) is the closest; treat the events and the indicator as the thresholds |
| How the one-third headroom is measured (CPU, memory, host units, or service calls) | Keep typical load at no more than three-quarters of total capacity on every dimension you can see (§4) |
| Whether the hardware page's *"ingest limit"* is the same setting as the entry-point-traces quota in Cluster overload prevention | Review every setting in that section after a hardware change (§6) |

**One conflict.** Whether every cluster has a local self-monitoring environment. The hosted self-monitoring page says *"All Managed Clusters have a local self-monitoring environment with internal metrics."*; the local self-monitoring page says *"The environment is available only for Dynatrace Managed customers using Davis data units (DDUs) licensing."* A Dynatrace blog (2022, updated 2024) sides with the hosted page: *"A dedicated self-monitoring Dynatrace environment called Local self-monitoring is now enabled by default on all Dynatrace Managed Clusters."* DTM-10 §6.3 records both. Check your own CMC before planning around the capacity dashboard.

> <sub>**Sources:** [Hosted self-monitoring (DT docs)](https://docs.dynatrace.com/managed/cluster/hosted-self-monitoring), [Local self-monitoring (DT docs)](https://docs.dynatrace.com/managed/cluster/local-self-monitoring), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/cluster/prerequisites/managed-hardware-requirements), [Proactive self-monitoring for Dynatrace Managed (Dynatrace blog)](https://www.dynatrace.com/news/blog/proactive-self-monitoring-ensures-seamless-operations-for-dynatrace-managed-at-scale/), [Adaptive traffic management for Managed (DT docs)](https://docs.dynatrace.com/managed/ingest/dynatrace-oneagent/adaptive-traffic-management-managed). **Observed 09/29/2026:** the three gaps were searched for across the Managed cluster, self-monitoring and adaptive-traffic-management pages; none is filled.</sub>

<a id="recommendation"></a>
## 9. Recommended Approach

1. **Pick the lever from the constrained resource** (§3.1): ActiveGates, nodes, every node's CPU and RAM, storage, or the load itself.
2. **Size from the table, then plan the second step.** Know which dimension you'll grow in first, and keep the storage layout resizable (separate mounts, LVM).
3. **Keep one-third headroom**, and re-check it whenever load grows and before removing a node. On three nodes, keep typical load nearer two-thirds (§4.1).
4. **Treat repeated adaptive load reduction as a capacity finding**, not noise. Episodes of 15 minutes or more mean scaling or reducing load.
5. **Read CMC Events for traffic control and heap-memory events.** Neither emails.
6. **Watch the throughput metrics** (`dsfm:server.*`) for steady growth, and for drops.
7. **Make every hardware change a two-part change:** the hardware, then the load balancer and DNS — and, with Log Monitoring, the ingest limit.
8. **Keep Premium HA sizing separate.** It needs roughly twice the nodes for the same load.

<a id="summary"></a>
## 10. Summary and Next Steps

Size a Managed cluster from host units and peak user actions per node, expect to grow, and prefer growing out to growing up. Keep one-third headroom so a node failure doesn't become an overload. Adaptive load reduction is the signal that matters most: brief episodes are tolerable, sustained ones cost accuracy. Traffic control and heap pressure never email you. Environment quotas and overload-prevention settings decide how much load reaches the cluster; with Log Monitoring, the ingest limit has to be updated every time the hardware changes.

**Next in the series:**

| Notebook | Layer |
|----------|-------|
| DTM-16: Backup, Upgrade, and Disaster Recovery | 5 — Lifecycle |
| DTM-99: Best Practice Summary and Health-Check Checklist | All layers |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/managed).*</sub>
