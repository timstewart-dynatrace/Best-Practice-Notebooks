# K8S-02: DynaKube Operator Deployment

> **Series:** K8S — Kubernetes Monitoring | **Notebook:** 2 of 14 | **Created:** January 2026 | **Last Updated:** 12/29/2026

## Installing and Configuring the Dynatrace Operator
The DynaKube operator is the recommended way to deploy Dynatrace monitoring in Kubernetes. This notebook covers installation via Helm, configuration options, and the deployment flavors — with a diagram of the components and data paths for each one.

---

## Table of Contents

1. [Operator Overview](#operator-overview)
2. [Prerequisites Setup](#prerequisites-setup)
3. [Helm Chart Installation](#helm-chart-installation)
4. [DynaKube Custom Resource](#dynakube-custom-resource)
5. [Deployment Modes Explained](#deployment-modes-explained)
6. [Configuration Options](#configuration-options)
7. [Verification and Validation](#verification-and-validation)
8. [Upgrading the Operator](#upgrading-the-operator)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS tenant with API tokens |
| **Kubernetes Cluster** | v1.32+ (the oldest version in the Dynatrace support matrix of *"verified and tested Kubernetes and OpenShift release versions"*, read 12/03/2026: Kubernetes 1.32–1.37, OpenShift 4.19+) with admin access |
| **Permissions (DQL cells)** | `storage:entities:read`, `storage:smartscape:read`, `storage:events:read` and `storage:buckets:read` (*"Required additionally to a table permission"*, [IAM policy reference (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |
| **Helm** | v3.x installed |
| **kubectl** | Configured for your cluster |
| **API Tokens** | Operator token (Platform Token recommended) + Data ingest token |

> **Operator token type:** new automation should use **Platform Tokens** (`dt0s16`) with `Authorization: Bearer` for the Operator token — note that **the Operator itself accepts platform tokens only from Operator 1.10.0** (released July 15, 2026): *"No immediate action is required and existing access tokens continue to be accepted."* ([Dynatrace Operator 1.10.0 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-0)) On clusters running an earlier Operator, keep the classic access (API) token — it remains the working path. The OneAgent installer download path still uses Classic API Tokens (`dt0c01` with `Authorization: Api-Token`); this is expected and supported. See the IAM series (IAM Administration) for parameterized policy patterns and the ONBRD-99 Recommended Defaults card for the canonical token / configuration / extension stack.

> **Version Support Policy:** OneAgent and ActiveGate versions are supported for **9 months (Standard)** or **12 months (Enterprise)** from release. The Operator is not in that table — for Operator versions, follow the upgrade path in each release's notes (Operator 1.11.0: *"Minimum operator version required for direct upgrade: 1.6.0"*). Operator support is not tied to the Kubernetes calendar: *"Each Dynatrace Operator version follows its own lifecycle regardless of when upstream or vendor Kubernetes versions reach end of life."* ([Dynatrace Operator support (DT docs)](https://docs.dynatrace.com/latest/reference/technology-support/support-model-and-issues)). The Operator has its own support window: *"Each Dynatrace Operator version is supported for 1 year after its release."* The same page lists 1.10.x as supported until July 1, 2027 and 1.11.x until November 1, 2027 ([Dynatrace Operator end of support (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/dynatrace-operator)). See [Support Policy (Dynatrace)](https://www.dynatrace.com/company/trust-center/support-policy/).

<a id="operator-overview"></a>
## 1. Operator Overview

The Dynatrace Operator manages the complete lifecycle of Dynatrace monitoring components.

### What the Operator Manages

| Component | Description | Managed By |
|-----------|-------------|------------|
| **OneAgent DaemonSet** | Node-level monitoring | Operator |
| **ActiveGate StatefulSet** | Routing and K8s API access | Operator |
| **Webhook** | Code module injection | Operator |
| **CSI Driver** | Volume-based code modules, cached per node | Operator — on by default with Helm; absent from the plain `kubernetes.yaml` manifest (`kubernetes-csi.yaml` adds it) |
| **Image volumes** | Code modules from a node-shared image volume — no CSI DaemonSet (Operator 1.11.0+, Kubernetes 1.35+) | Kubernetes, configured by the Operator |

### Operator Architecture

![DynaKube Operator Architecture](images/02-dynakube-operator-architecture.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Type | Function |
|-----------|------|----------|
| Dynatrace Operator | Deployment | Watches DynaKube CR, manages components |
| DynaKube | Custom Resource | Defines desired monitoring state |
| OneAgent | DaemonSet | Full-stack monitoring on each node |
| ActiveGate | StatefulSet | Routing and K8s API monitoring |
| Webhook | Service | Code module injection |
| CSI Driver | DaemonSet | Volume-based code modules |
For environments where SVG doesn't render
-->

<a id="prerequisites-setup"></a>
## 2. Prerequisites Setup
### Required API Tokens

> **Platform tokens — available now (Dynatrace Operator 1.10.0, released 07/15/2026):** the Operator accepts a **platform token** in the `apiToken` field as the successor to the classic access token. Platform tokens carry fine-grained, user-permission-based scoping, can be rotated or temporarily disabled without deletion, and support configurable expiry. Supplying one also turns on **public-registry image resolution** — [Migrate to public registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-to-public-registry): *"When your DynaKube uses a platform token, Dynatrace Operator enables public registry resolution automatically. No annotation is required."* Without a platform token, the same feature is opted into with the `feature.dynatrace.com/use-public-registry: "true"` DynaKube annotation. Three points from that page:
>
> - It requires **Dynatrace SaaS 1.343 or later**.
> - *"All managed component pods restart when the feature is first enabled."* — so moving an existing DynaKube to a platform token restarts its managed component pods (ActiveGate, OneAgent). Schedule it as a change window, not as a routine credential rotation.
> - **Not every component resolves on Operator 1.10.** *"Container images for Extension Execution Controller, Dynatrace Log Module and the SQL Extension Executor are supported from Dynatrace SaaS 1.350 and Dynatrace Operator 1.11. In older versions, these components always require a image specified in the respective spec.templates field."* Operator 1.11.0 was released 10/01/2026, and SaaS releases roll out to tenants in stages, so until both versions reach your estate, keep setting those three images in `spec.templates`. The 1.11.0 notes extend resolution to the Node Configuration Collector, OTel Collector and EdgeConnect, which *"requires a newer Dynatrace SaaS version, currently planned for 1.352"*; ActiveGate, OneAgent and code-module images resolve from Operator 1.10.0. The Operator 1.10.0 release notes (updated 10/05/2026) still list EEC, the Log Module and SQL Extension Executor among the auto-resolved images — the how-to is the more specific page, so follow it and verify on your versions.
>
> Any `image` or `codeModulesImage` field already set on the DynaKube takes precedence over the resolved image — remove them when you want resolution to apply.
>
> **Not with `classicFullStack` (§ 5).** [DynaKube parameters (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters): *"Classic Full-Stack mode is not supported when using a platform token as well as in Latest Dynatrace environments."*
>
> **Access tokens remain fully supported**; Dynatrace has committed to lead time before platform tokens become mandatory, so the access-token scopes below stay the working path. Separately, `spec.tokens.paasToken` is deprecated in favour of `apiToken` — new deployments should not set it.

Create two tokens. The current documentation describes **platform tokens** assigned to a dedicated service user — the **Operator token** with the *Kubernetes Operator* policy, the **Data Ingest token** with the *Kubernetes Ingest* policy — and the Kubernetes onboarding flow creates both automatically:

**Operator token (platform token):**

| Scope | Purpose |
|-------|---------|
| `fleet-management:activegate.connection-info:read` | ActiveGate lifecycle information |
| `fleet-management:activegate.tokens:create` | ActiveGate authentication tokens |
| `fleet-management:container-images:read` | Image information for managed components |
| `fleet-management:oneagent.connection-info:read` | OneAgent lifecycle information |
| `fleet-management:oneagents:download` | OneAgent lifecycle |
| `settings:objects:read` / `settings:objects:write` | Kubernetes API monitoring, KSPM and log-monitoring settings |

**Data Ingest token (platform token):**

| Scope | Purpose |
|-------|---------|
| `openpipeline:logs:ingest` | Ingest logs |
| `openpipeline:metrics:ingest` | Ingest metrics |
| `openpipeline:traces:ingest` | Ingest traces |
| `storage:metrics:write` | Write metrics |

Classic access tokens remain accepted (*"existing access tokens continue to be accepted"*), and Operators before 1.10.0 accept only them. If a token is missing a scope, the DynaKube status **Tokens** condition names it — check it with `kubectl -n dynatrace describe dynakube` rather than guessing.

> <sub>**Sources:** [Tokens and permissions (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/tokens-permissions) — *"Operator token —assigned the Kubernetes Operator policy. Manages the lifecycle of all Dynatrace components in the cluster."*</sub>

### Create Namespace and Secret

```bash
# Create namespace
kubectl create namespace dynatrace

# Create secret with tokens
kubectl create secret generic dynakube \
  --namespace dynatrace \
  --from-literal=apiToken=<OPERATOR_TOKEN> \
  --from-literal=dataIngestToken=<DATA_INGEST_TOKEN>
```

<a id="helm-chart-installation"></a>
## 3. Helm Chart Installation
### Chart Reference: OCI (documented) or Classic Repository

Dynatrace documents the operator chart as an **OCI reference** on a public registry:

```bash
# Documented form — OCI registry, version pinned explicitly
# Helm 4.0+: replace --atomic with --rollback-on-failure
helm upgrade dynatrace-operator oci://public.ecr.aws/dynatrace/dynatrace-operator \
  --version 1.10.4 \
  --create-namespace \
  --namespace dynatrace \
  --install \
  --atomic
```

> <sub>**Sources:** [full-stack-observability (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability) — *"If you're using Helm version 4.0+, replace --atomic with --rollback-on-failure"*.</sub>

`--install` makes the same command serve a first install and an upgrade; `--atomic` rolls the release back automatically if any component fails to start.

The classic `helm repo add` index is still served and still works, so automation built on it is **stale, not broken** — there is no urgency to rewrite it, and it is not the long-deprecated `dynatrace/helm-charts` repository. Prefer the OCI form for new automation; the classic form remains useful for `helm search repo` version discovery:

```bash
# Classic form — still functional
helm repo add dynatrace https://raw.githubusercontent.com/Dynatrace/dynatrace-operator/main/config/helm/repos/stable
helm repo update

# View available versions
helm search repo dynatrace/dynatrace-operator --versions

# Install operator only (DynaKube CR applied separately)
helm install dynatrace-operator dynatrace/dynatrace-operator \
  --namespace dynatrace \
  --create-namespace \
  --wait
```

> **Always pass `--version`.** An unpinned install silently takes whatever is newest at run time, which is how a cluster ends up on a release its own notes tell you to skip. §8 covers how to choose the version.

### What the Install Creates

| Component | Kind | Role |
|-----------|------|------|
| `dynatrace-operator` | Deployment | Reconciles DynaKube CRs |
| `dynatrace-webhook` | Deployment | Admission webhook — performs code-module injection |
| `dynatrace-oneagent-csi-driver` | DaemonSet | Serves OneAgent code modules to pods as volumes (when `csidriver.enabled: true`) |
| `webhook-cert-generator` | init container | Creates the `dynatrace-webhook-certs` secret the webhook needs before it can start (Operator 1.10.0+). *"webhook-cert-generator is skipped on OpenShift and OLM marketplace installations"* |
| `crd-storage-migrator` | init container | Migrates stored DynaKube objects to the current CRD storage version (Operator 1.10.0+) |

Naming the two init containers matters during triage: an operator pod stuck at `Init:0/1` is waiting on one of them, and

```bash
kubectl -n dynatrace get pod -l app.kubernetes.io/name=dynatrace-operator,app.kubernetes.io/component=operator \
  -o jsonpath='{.items[*].spec.initContainers[*].name}'
```

tells you which is present. The `component=operator` selector matters: the CSI driver and webhook pods carry the same `app.kubernetes.io/name` label, and without it the output also lists each CSI pod's `csi-init`. K8S-09 §2 maps each to its failure mode.

> <sub>**Sources:** [Operator 1.10.0 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-0) — *"webhook-cert-generator is skipped on OpenShift and OLM marketplace installations"*, [kubernetes-csi.yaml v1.10.4 (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/releases/download/v1.10.4/kubernetes-csi.yaml). **Derived:** pod labels and init containers read from the release manifest.</sub>

### Install with Custom Values

```bash
# Create values file
cat > dt-values.yaml << 'EOF'
# Operator image — top-level chart values, not under "operator:".
# Leave empty for the chart default; set only for a private mirror.
imageRef:
  repository: ""
  tag: ""
customPullSecret: ""  # Required only when pulling from a private registry

# Platform-specific settings
platform: "kubernetes"  # or "openshift"

# Webhook configuration
webhook:
  hostNetwork: false

# CSI driver
csidriver:
  enabled: true
EOF

# Install with values
# Helm 4.0+: replace --atomic with --rollback-on-failure
helm upgrade dynatrace-operator oci://public.ecr.aws/dynatrace/dynatrace-operator \
  --version 1.10.4 \
  --namespace dynatrace \
  --create-namespace \
  --values dt-values.yaml \
  --install \
  --atomic
```

> <sub>**Sources:** [full-stack-observability (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability) — *"If you're using Helm version 4.0+, replace --atomic with --rollback-on-failure"*.</sub>

> **Private mirror vs. public-registry auto-update (Operator 1.10.0+).** The chart's top-level `imageRef` (or the older `image`, which the chart's [values.yaml (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/blob/v1.10.4/config/helm/chart/default/values.yaml) marks *"OBSOLETE -> use imageref instead!"*) and `customPullSecret` set only the Operator's own image. Component images (ActiveGate, OneAgent, code modules) are resolved from the public registry when the DynaKube uses a **platform token** or carries the `feature.dynatrace.com/use-public-registry: "true"` annotation, and no `image` / `codeModulesImage` field overrides them (see §2 and [Migrate to public registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-to-public-registry)). That is what enables component **auto-update with multi-architecture image support** — **ARM64, x86-64, s390x, and PPC64le** — so a mixed-architecture node pool resolves the right image per node with no per-arch configuration. Mirroring into a private registry is fully supported, but you then own re-mirroring every architecture you run, and auto-update can only pick up what you have mirrored. Decide this before a mixed-arch rollout, not during one. Operator 1.10.0 was released July 15, 2026 and estates adopt it on their own schedule — on earlier Operators the pre-1.10 pull behavior remains the working path, unchanged.

### Choosing How Images Reach Your Nodes

Decide this per cluster before the first rollout. The choice settles who moves component versions, who carries public-registry rate limits, and what your team has to operate.

| Approach | Who moves component versions | Fits when | What you own |
|----------|------------------------------|-----------|--------------|
| **Public-registry resolution** (platform token, or the `feature.dynatrace.com/use-public-registry` annotation; SaaS 1.343+, Operator 1.10+) | The tenant's target version; the Operator checks every 15 minutes | Nodes can reach `public.ecr.aws` or Docker Hub | Nothing per component — but every node pulls from a public registry (rate limits below) |
| **Public-registry resolution with `spec.publicRegistryOverride`** | Same | You need one specific public registry | Only `public.ecr.aws` or `registry-1.docker.io` are accepted |
| **Pull-through cache in front of the public registry** | Same — resolution still names public images; the node's runtime fetches them through your cache | Egress exists but you want fewer, cached public pulls | The cache and the node-level runtime mirror configuration |
| **Mirror and pin** (`image`, `codeModulesImage`, `spec.templates.*.imageRef`) | You — setting `image` turns auto-update off for that component | No egress (air-gapped), or change control requires pinned images | Re-mirroring every architecture you run, moving the tags, and pull credentials for injected pods (ONBRD-05 § 5) |

Three points hold whichever row you pick:

- **Pinning stops auto-update.** The auto-update guide: *"To disable auto-update, set the image field in the DynaKube. Omit the field to keep auto-update enabled."* Explicit fields also win over resolution — *"their values take precedence over automatically resolved images for the affected component."*
- **The Operator is never in the auto-update set.** The guide lists what it updates — OneAgent, ActiveGate, CodeModules, Extension Execution Controller, the standalone log module, SQL Extension Executor and EdgeConnect. The Operator itself moves only when you upgrade the chart or manifests (§8), so a private registry needs a process for re-mirroring it too.
- **Public registries rate-limit, and the whole fleet pulls at once.** Dynatrace recommends a private registry *"for optimal performance and no rate limiting risks in high-demand and dynamic environments"*. A fleet-wide OneAgent update has every node pull the new image, and nodes behind a shared NAT or egress address share one limit. The registries' own figures, checked 11/03/2026 (they change — re-read the pages):
  - [Docker Hub usage and limits (Docker docs)](https://docs.docker.com/docker-hub/usage/pulls/): unauthenticated, *"100 per IPv4 address or IPv6 /64 subnet"* per 6 hours; authenticated Personal accounts 200; and *"A pull for a multi-arch image will count as one pull for each different architecture."*
  - [Amazon ECR Public service quotas (AWS docs)](https://docs.aws.amazon.com/AmazonECR/latest/public/public-service-quotas.html): 1 unauthenticated image pull per second per Region, 10 per second authenticated, and *"For unauthenticated customers, Amazon ECR Public supports up to 500GB of data per month."*

In community practice, a pull-through cache with node-level mirroring is the usual middle ground: it keeps tenant-driven updates and cuts public pulls to one per image. Verify that your container runtime and registry support it before you depend on it.

Sources: [Configure auto-update for Dynatrace Operator managed components (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/update-and-maintain/auto-update-components), [Use a public registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/container-registries/use-public-registry), [DynaKube parameters (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters) — `publicRegistryOverride`: *"Supported values: public.ecr.aws (Amazon ECR Public) or registry-1.docker.io (Docker Hub)."*, [Store Dynatrace images in private registries (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/container-registries/prepare-private-registry).

<a id="dynakube-custom-resource"></a>
## 4. DynaKube Custom Resource
The DynaKube CR defines how monitoring is deployed.

### Minimal DynaKube (cloudNativeFullStack)

```yaml
apiVersion: dynatrace.com/v1beta6
kind: DynaKube
metadata:
  name: dynakube
  namespace: dynatrace
spec:
  # Your Dynatrace environment URL
  apiUrl: https://ENVIRONMENT_ID.live.dynatrace.com/api
  
  # OneAgent deployment mode
  oneAgent:
    cloudNativeFullStack:
      tolerations:
        - effect: NoSchedule
          key: node-role.kubernetes.io/master
          operator: Exists
        - effect: NoSchedule
          key: node-role.kubernetes.io/control-plane
          operator: Exists
  
  # ActiveGate for Kubernetes monitoring
  activeGate:
    capabilities:
      - kubernetes-monitoring
      - routing
      - dynatrace-api   # the docs require a custom certificate (tlsSecretName) for this capability
```

> <sub>**Sources:** [DynaKube parameters (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters) — *"A custom certificate is required for this capability."*</sub>

> **API Version Note.** `v1beta6` is the current DynaKube API version (introduced in Operator 1.8.0) and is what the examples in this notebook use — the production CR in K8S-14 is written against it too. `v1beta5` is still *served*, but since Operator 1.10.0 it is flagged `deprecated: true` in the CRD — treat it as the next migration, not a resting place.
>
> The deprecation train is what makes this load-bearing at upgrade time:
>
> Read from the shipped CRDs rather than from prose (verified 08/27/2026 and, for 1.11.0, 10/02/2026, against the
> `kubernetes.yaml` released with each version):
>
> | API version | 1.9.0 | 1.10.0 – 1.10.4 | 1.11.0 | What it means |
> |---|---|---|---|---|
> | `v1beta6` | served, **storage** | served, **storage** | served, **storage** | Current — use for new DynaKubes |
> | `v1beta5` | served | served, **deprecated** | served, **deprecated** | Still applies, but on the deprecation train |
> | `v1beta4` | served, deprecated | **NOT served** | **removed from the CRD** | **Breaking at 1.10.0**; gone entirely in 1.11.0 |
> | `v1beta3` | absent | absent | absent | Removed in 1.9.0 |
>
> **`v1beta4` is not a "migrate at your convenience" case.** It was deprecated in **1.9.0** (not 1.10.x) and
> **stopped being served in 1.10.0** — so a cluster still applying `v1beta4` manifests breaks on the 1.10.x
> upgrade exactly as `v1beta3` broke on 1.9.0. Migrate off it *before* the upgrade, not after.
>
> Audit before crossing a version that removes one. Check what the cluster currently serves:
>
> ```bash
> kubectl get dynakube -A -o jsonpath='{.items[*].apiVersion}'
> ```
>
> That reports the version the API server serves, which is not necessarily the string in your committed YAML — so also grep the manifests your GitOps controller applies (`grep -r "apiVersion: dynatrace.com/" .`). A manifest pinned to a removed version fails at apply time, which in a GitOps setup surfaces as a sync error rather than an obvious upgrade failure. §8 folds this into the pre-upgrade checklist.


### Apply the DynaKube

```bash
# Apply DynaKube CR
kubectl apply -f dynakube.yaml

# Watch deployment progress
kubectl -n dynatrace get dynakube -w
```

<a id="deployment-modes-explained"></a>
## 5. Deployment Modes Explained

Dynatrace documents three ways to observe a cluster, each one adding to the last: *"Kubernetes platform monitoring only"*, *"Kubernetes platform monitoring + Application observability, without host monitoring"* and *"Kubernetes platform monitoring + Full-Stack monitoring, including host and VM observability."* The DynaKube also has a `hostMonitoring` mode, and the deprecated `classicFullStack`. The map shows how the five relate and which components each one deploys. Each flavor below has its own diagram of what runs where and which way the data flows.

![Kubernetes deployment flavors and how they relate](images/02-deployment-flavors-map.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component / data | Platform monitoring | + Application observability | + Full-Stack (cloudNativeFullStack) | hostMonitoring | classicFullStack (deprecated) |
|---|---|---|---|---|---|
| DynaKube | `activeGate` with `kubernetes-monitoring`, no `oneAgent` | `oneAgent.applicationMonitoring` | `oneAgent.cloudNativeFullStack` | `oneAgent.hostMonitoring` | `oneAgent.classicFullStack` |
| Operator + webhook | yes | yes | yes | yes | yes |
| CSI driver | no | optional | optional | yes | no |
| ActiveGate | yes | yes | yes | yes | yes |
| OneAgent DaemonSet | no | no | yes | yes | yes |
| Code modules in app pods | no | by the webhook | by the webhook | no | by the OneAgent pod |
| Host and process metrics | no | no | yes | yes | yes |
| Kubernetes API monitoring | yes | yes | yes | add the `kubernetes-monitoring` capability | yes |
| Path | start here | add code modules | add the OneAgent DaemonSet | separate mode | migrate to cloudNativeFullStack |
For environments where SVG doesn't render
-->

| Flavor | Secret keys | DPS licensing |
|--------|-------------|---------------|
| Platform monitoring | `apiToken` | Pod-hours |
| + Application observability | `apiToken`, `dataIngestToken` | Pod-hours, plus container-hours (Container Application Monitoring). Existing customers can stay on application-only Full-Stack GiB-hours |
| + Full-Stack | `apiToken`, `dataIngestToken` | Sum of host memory (GiB-hours) |

Choose per cluster, and mix flavors across clusters. The application-observability guide warns against one combination: *"Don't combine `hostMonitoring` and `applicationMonitoring` in the same cluster."* Its containers would be licensed twice.

> <sub>**Sources:**</sub>
> - <sub>[Deploy Dynatrace Operator on Kubernetes (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment) — *"There are three ways to observe your Kubernetes deployments"*</sub>
> - <sub>[Kubernetes platform monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/platform-observability)</sub>
> - <sub>[Platform monitoring + Application observability (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/application-observability) — *"Don't combine hostMonitoring and applicationMonitoring in the same cluster."*</sub>
> - <sub>[Platform monitoring + Full-Stack monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability)</sub>
> - <sub>[How it works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works) and its per-mode pages, for the components each flavor deploys</sub>
> - <sub>**Derived:** the map combines the component lists of the how-it-works pages.</sub>

### Kubernetes platform monitoring (ActiveGate only)

```yaml
apiVersion: dynatrace.com/v1beta6
kind: DynaKube
metadata:
  name: dynakube
  namespace: dynatrace
spec:
  apiUrl: https://ENVIRONMENT_ID.live.dynatrace.com/api
  metadataEnrichment:
    enabled: true
  # No oneAgent section: no OneAgent DaemonSet and no code modules
  activeGate:
    capabilities:
      - kubernetes-monitoring
```

The guide installs the Operator with `--set "csidriver.enabled=false"`, and the `dynakube` secret holds only `apiToken`. Expect four pods in `dynatrace`: the ActiveGate, the Operator and two webhook replicas. The ActiveGate *"collects metrics from the Kubernetes API server and telemetry from the Kubelets"*. *"This setup does not include OneAgent or application-level monitoring by default, but it can be combined with other monitoring and injection approaches."*

![Flavor 1 — Kubernetes platform monitoring](images/02-flavor-platform-monitoring.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Where | Role in this flavor |
|---|---|---|
| Dynatrace Operator | dynatrace namespace | Reconciles the DynaKube |
| Webhook | dynatrace namespace | Validates DynaKube definitions; metadata enrichment |
| CSI driver | — | Not deployed (`csidriver.enabled=false`) |
| ActiveGate | dynatrace namespace | `kubernetes-monitoring`: queries the API server and Kubelets, sends data to the tenant |
| OneAgent / code modules | — | Not deployed |
| Data path | | Kubelet and API server → ActiveGate → Dynatrace tenant |
For environments where SVG doesn't render
-->

| Pros | Cons |
|------|------|
| Smallest footprint, no privileged workload | No traces, services or code-level data |
| Cluster health, topology, events in the Kubernetes app | No host or process detail |

Adding application monitoring later? The platform guide installs without the CSI driver. That guide says the CSI driver *"becomes mandatory"* if you expand to cloud-native full-stack, but the newer full-stack guide also offers image volumes with `csidriver.enabled=false` on Kubernetes 1.35+ and Operator 1.11+. Follow the full-stack guide.

> <sub>**Sources:** [Kubernetes platform monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/platform-observability) — *"If you plan to expand towards cloud-native full-stack mode, installation of the CSI driver becomes mandatory."*, [How Kubernetes platform monitoring works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works), [Full-Stack monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability) — *"Image volumes: Requires Kubernetes 1.35+ and Dynatrace Operator version 1.11+."*</sub>

### cloudNativeFullStack (Recommended)

```yaml
oneAgent:
  cloudNativeFullStack:
    # Injected via webhook — CSI driver volumes (Helm default), ephemeral volumes (no CSI driver) or image volumes (Operator 1.11.0+)
```

| Pros | Cons |
|------|------|
| No privileged containers for apps | CSI driver by default with Helm (ephemeral volumes without it; image volumes from Operator 1.11.0 — see below and K8S-12 §2) |
| Best for multi-tenant clusters | Slightly more complex |
| Independent app/infra monitoring | |

![Flavor 3 — Platform monitoring + Full-Stack (cloudNativeFullStack)](images/02-flavor-cloud-native-full-stack.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Where | Role in this flavor |
|---|---|---|
| Dynatrace Operator | dynatrace namespace | Reconciles the DynaKube, deploys the OneAgent DaemonSet |
| Webhook | dynatrace namespace | Injects code modules into application pods |
| CSI driver | dynatrace namespace | Optional: serves code modules from a node cache; not needed with image volumes |
| ActiveGate | dynatrace namespace | `kubernetes-monitoring` + `routing`: API server and Kubelets; routes OneAgent data |
| OneAgent pod (DaemonSet) | every node | Host module: host, process, network and disk |
| Code module | application pod | Traces, services, code-level data |
| Data path | | OneAgent pod, code modules and Kubelet → ActiveGate → Dynatrace tenant |
For environments where SVG doesn't render
-->

> <sub>**Sources:** [How cloud-native full-stack works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works/cloud-native-fullstack) — *"Uses mutating webhooks to inject code modules into application Pods."*</sub>

> **Image volumes (Operator 1.11.0+, released 10/01/2026).** Per the 1.11.0 release notes, image volume-based code-module injection *"replaces the CSI driver as the recommended approach"*: each node pulls the code-modules image once and shares it with every instrumented pod, with no CSI DaemonSet and no per-pod copy. Prerequisites: **Kubernetes 1.35+**, **containerd 2.2+ or CRI-O 1.33+**, and a code-modules image from the public registry or a private mirror of it — *"Image volume injection is not compatible with the Dynatrace built-in tenant registry."* Enable it with the DynaKube annotation `feature.dynatrace.com/mount-code-modules-via-image-volume: "true"` (mutually exclusive with `feature.dynatrace.com/node-image-pull`), test first on single pods with `oneagent.dynatrace.com/volume-type: "image"`, and plan a rolling restart: *"A full migration requires a rolling restart of all injected workloads."* On older clusters or Operators, the CSI driver or ephemeral volumes remain the working path.
>
> The full-stack guide installs the Operator for image volumes with the CSI driver off. The guide's command installs the latest chart; the `--version 1.11.1` pin is this notebook's addition (image volumes need Operator 1.11+):
>
> ```bash
> helm install dynatrace-operator oci://public.ecr.aws/dynatrace/dynatrace-operator \
>   --version 1.11.1 \
>   --set "csidriver.enabled=false" \
>   --create-namespace \
>   --namespace dynatrace \
>   --atomic
> ```
>
> <sub>**Sources:** [Operator 1.11.0 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-11-0), [Use image volumes for code modules injection (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/configure-monitoring/use-image-volumes), [Migrate to image volumes (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-to-image-volume), [Full-Stack monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability).</sub>

#### How code modules reach the pod

`cloudNativeFullStack` and `applicationMonitoring` share three delivery modes. The webhook picks one per pod from the DynaKube and the Operator install.

![How code modules reach application pods](images/02-code-module-delivery-paths.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Delivery mode | When it applies | Storage | Private-registry credentials |
|---|---|---|---|
| Image volume (recommended) | `feature.dynatrace.com/mount-code-modules-via-image-volume: "true"`; Kubernetes 1.35+, Operator 1.11+, containerd 2.2+ or CRI-O 1.33+ | Node-level cache in the container runtime; no CSI driver | Node credentials or pod `imagePullSecrets` |
| CSI volume | CSI driver installed (Helm default) | Node-level cache in the CSI DaemonSet | `customPullSecret` (or node credentials with `node-image-pull`) |
| Ephemeral volume | No CSI driver (default since Operator 1.10) | One copy per pod | Node credentials or pod `imagePullSecrets` |
Pods on different modes can coexist during a migration.
For environments where SVG doesn't render
-->

The delivery-modes page documents one more mode, ZIP download, which the Operator picks with no CSI driver and no code-modules image: *"Dynatrace Operator uses this mode automatically when no code modules image is set and the CSI driver is not enabled"*. It is *"Deprecated as of Dynatrace Operator version 1.11"* and *"Not supported on Latest Dynatrace environments"*.

> <sub>**Sources:** [Code modules delivery modes (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/code-modules-delivery-modes) — *"Since Dynatrace Operator version 1.10, Node Image Pull via ephemeral volumes is the default when no CSI driver is enabled."*</sub>

### classicFullStack (Legacy — Migrate Existing Clusters, Not Just New Ones)

```yaml
oneAgent:
  classicFullStack:
    # OneAgent DaemonSet provides code modules via host mounts
```

| Pros | Cons |
|------|------|
| Simpler architecture | All pods share OneAgent |
| Single component | Requires hostPath mounts |
| | **Not a ready state for the latest Dynatrace** — see below |

> **"Avoid for new deployments" understates this.** The ready-made *Check your upgrade readiness* dashboard treats a DynaKube using `classicFullStack` as **not ready** for the latest Dynatrace — the check is on the cluster's current state, not on when it was created. A cluster that has been running `classicFullStack` happily for two years is flagged exactly like a new one.
>
> So this is migration work with a deadline attached, not a style preference. Move existing clusters to `cloudNativeFullStack` (or `applicationMonitoring` / `hostMonitoring` where those fit) as part of upgrade preparation rather than waiting for a rebuild. The readiness check also covers Operator ≥ 1.10, the connecting ActiveGate ≥ 1.343, and the image source — see §3 and the Classic → Gen3 doorway in the `-START-HERE-` playbook.
>
> **Platform tokens can't be used with `classicFullStack`.** The DynaKube parameters reference states: *"Classic Full-Stack mode is not supported when using a platform token as well as in Latest Dynatrace environments."*
>
> **Deprecated, with an end-of-life date.** *"Classic full-stack monitoring is deprecated because Dynatrace provides its OneAgent image only through the Dynatrace built-in registry, not through public registries."* *"End of Life (EoL): July 1, 2028. On this date, the Dynatrace built-in registry shuts down."* After that date, *"Classic full-stack deployments can no longer pull the OneAgent image."*
>
> <sub>**Sources:** [DynaKube parameters (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters), [End-of-life announcements (DT docs)](https://docs.dynatrace.com/latest/news/end-of-life-announcements).</sub>

![Flavor 5 — classicFullStack (deprecated)](images/02-flavor-classic-full-stack.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Where | Role in this flavor |
|---|---|---|
| Dynatrace Operator | dynatrace namespace | Reconciles the DynaKube, deploys the OneAgent DaemonSet |
| Webhook | dynatrace namespace | Validates DynaKube definitions |
| CSI driver | — | Not used |
| ActiveGate | dynatrace namespace | API server and Kubelets; routes OneAgent data |
| OneAgent pod (DaemonSet) | every node | Injects into new containers through the node file system (needs write access) |
| Code module | application pod | Injected by the OneAgent pod, not by the webhook |
| Status | | Deprecated; built-in registry EoL July 1, 2028; not with platform tokens; migrate to cloudNativeFullStack |
For environments where SVG doesn't render
-->

> <sub>**Sources:** [How classic full-stack works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works/classic-fullstack) — *"Classic full-stack injection requires write access from the OneAgent Pod to the Kubernetes node file system to detect and inject into newly deployed containers."*</sub>

### applicationMonitoring

```yaml
spec:
  # Opt in to Container Application Monitoring (container-hour) billing.
  # Omit if the tenant-wide setting builtin:billing.container-application-monitoring.optin
  # is already on, or to stay on application-only GiB-hour licensing.
  resourceAttributes:
    dt.has_container_application_monitoring: "true"
  oneAgent:
    applicationMonitoring:
      namespaceSelector:
        matchLabels:
          container_application_monitoring-oneagent: "true"   # adjust to your namespaces
  activeGate:
    capabilities:
      - routing
      - kubernetes-monitoring   # the platform-monitoring half of this flavor
# Whether the CSI driver is used is set when installing the Operator (§3), not here.
```

> **Licensing decides the DynaKube here (guide updated 12/10/2026).** Application observability is licensed as Container Application Monitoring, by container-hours, which is *"The default for new customers."* For OneAgent workloads, *"you need the resource attribute only if the tenant-wide setting builtin:billing.container-application-monitoring.optin isn't enabled."* Existing customers on GiB-hours can stay: *"remove the resourceAttributes block from the OneAgent samples, because the attribute opts workloads in to container-hour billing."* Container Application Monitoring does not include profiling.
>
> <sub>**Sources:** [Platform monitoring + Application observability (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/application-observability), [Deploy Dynatrace Operator on Kubernetes (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment) — *"Container Application Monitoring doesn’t include Profiling."*</sub>

![Flavor 2 — Platform monitoring + Application observability](images/02-flavor-application-observability.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Where | Role in this flavor |
|---|---|---|
| Dynatrace Operator | dynatrace namespace | Reconciles the DynaKube |
| Webhook | dynatrace namespace | Injects code modules into application pods |
| CSI driver | dynatrace namespace | Optional; not needed with image volumes |
| ActiveGate | dynatrace namespace | `kubernetes-monitoring` + `routing`: API server and Kubelets; routes code-module data |
| OneAgent pod (DaemonSet) | — | Not deployed: no host metrics |
| Code module | application pod | Traces, services, code-level data |
| Data path | | Code modules and Kubelet → ActiveGate → Dynatrace tenant |
For environments where SVG doesn't render
-->

> <sub>**Sources:** [How application observability works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works/application-monitoring) — *"Host metrics are not monitored. Without Kubernetes Platform Monitoring, topology is limited to Pods and containers."*</sub>

> **`useCSIDriver` is not a field on current DynaKube API versions.** The parameters reference lists it under `applicationMonitoring` only for `v1beta2` and `v1beta1`, and `v1beta2` is gone from Operator 1.7.0 onward. On `v1beta3` and later, whether code modules come from the CSI driver is decided when the Operator is installed: the install guide has a CSI variant and a *Without CSI driver* variant, and the Helm values in §3 carry a `csidriver` block.
>
> <sub>**Sources:** [DynaKube parameters (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters) — *"DynaKube API version v1beta2 is no longer available with Dynatrace Operator version 1.7.0"*; [Application observability setup (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/application-observability) — *"The CSI driver is optional. If enabled, it gets deployed as a DaemonSet and results in a CSI driver pod on each node."*</sub>

| Pros | Cons |
|------|------|
| Minimal footprint | No host metrics (no OneAgent DaemonSet) |
| No node-level access needed | |
| Good for managed K8s | |

### hostMonitoring

```yaml
oneAgent:
  hostMonitoring: {}
```

| Pros | Cons |
|------|------|
| Infrastructure only | No application tracing |
| Lightweight | No code-level insight |

![Flavor 4 — Host monitoring](images/02-flavor-host-monitoring.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Where | Role in this flavor |
|---|---|---|
| Dynatrace Operator | dynatrace namespace | Reconciles the DynaKube, deploys the OneAgent DaemonSet |
| Webhook | dynatrace namespace | Validates DynaKube definitions |
| CSI driver | dynatrace namespace | Writable storage for OneAgent binaries |
| ActiveGate | dynatrace namespace | Routes OneAgent data; add `kubernetes-monitoring` for the platform view |
| OneAgent pod (DaemonSet) | every node | Host metrics and process data |
| Code module | — | None: no application-level monitoring |
| Data path | | OneAgent pod → ActiveGate → Dynatrace tenant |
For environments where SVG doesn't render
-->

Host monitoring is not one of the three documented options, and it does not mix with `applicationMonitoring` in one cluster (see the top of this section).

> <sub>**Sources:** [How host monitoring works (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/how-it-works/host-monitoring) — *"This mode does not include application-level monitoring."*</sub>

<a id="configuration-options"></a>
## 6. Configuration Options
### Resource Limits

```yaml
spec:
  oneAgent:
    cloudNativeFullStack:
      oneAgentResources:      # resources of the OneAgent DaemonSet pods
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 300m
          memory: 512Mi
```

### Node Selectors and Tolerations

```yaml
spec:
  oneAgent:
    cloudNativeFullStack:
      nodeSelector:
        kubernetes.io/os: linux
      tolerations:
        - key: "dedicated"
          operator: "Equal"
          value: "monitoring"
          effect: "NoSchedule"
```

### Namespace Selectors

Control which namespaces get injection. The selector belongs to the **injection mode**, not to `spec` — a top-level `spec.namespaceSelector` is not a DynaKube field and is ignored:

```yaml
spec:
  oneAgent:
    cloudNativeFullStack:
      namespaceSelector:
        matchLabels:
          dynatrace-injection: enabled
```

Or exclude specific namespaces:

```yaml
spec:
  oneAgent:
    cloudNativeFullStack:
      namespaceSelector:
        matchExpressions:
          - key: dynatrace-injection
            operator: NotIn
            values:
              - disabled
```

`applicationMonitoring` takes the same `namespaceSelector`, and `spec.metadataEnrichment.namespaceSelector` scopes metadata enrichment separately. Field paths checked against the `v1beta6` schema in the Operator 1.11.0 CRD, 10/02/2026.

### Custom ActiveGate Configuration

```yaml
spec:
  activeGate:
    capabilities:
      - kubernetes-monitoring
      - routing
    replicas: 2
    resources:
      requests:
        cpu: 500m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 1Gi
    topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app.kubernetes.io/name: activegate
            app.kubernetes.io/created-by: <dynakube-name>
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app.kubernetes.io/name: activegate
            app.kubernetes.io/created-by: <dynakube-name>
```

A `topologySpreadConstraints` list you set **replaces** the Operator's defaults: one zone and one hostname constraint, both `ScheduleAnyway`, both selecting the ActiveGate's own `app.kubernetes.io/name` and `app.kubernetes.io/created-by` labels ([ActiveGate StatefulSet builder v1.10.4 (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/blob/v1.10.4/pkg/controllers/dynakube/activegate/internal/statefulset/statefulset.go)). Set the `labelSelector` on each constraint: *"Pods that match this label selector are counted to determine the number of Pods in their corresponding topology domain"* ([Topology spread constraints (kubernetes.io)](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)), and a constraint without one counts no pods, so it spreads nothing (a nil selector converts to `labels.Nothing()` in [helpers.go (Kubernetes GitHub)](https://github.com/kubernetes/apimachinery/blob/master/pkg/apis/meta/v1/helpers.go), which the scheduler's [PodTopologySpread plugin (Kubernetes GitHub)](https://github.com/kubernetes/kubernetes/blob/master/pkg/scheduler/framework/plugins/podtopologyspread/common.go) uses to build its selector). Replace `<dynakube-name>` with your DynaKube's `metadata.name`.

### Feature Flags and Annotations

Control injection at the pod level:

| Annotation | Effect |
|------------|--------|
| `oneagent.dynatrace.com/inject: "false"` | Disable injection for pod |
| `oneagent.dynatrace.com/inject: "true"` | Opts the pod in when the DynaKube sets `feature.dynatrace.com/automatic-injection: "false"` (*"Pods that should be injected have to be annotated with oneagent.dynatrace.com/inject: "true""*); otherwise inclusion comes from the namespace selector. The *"setting it to true will have no effect"* rule applies to the generic `dynatrace.com/inject` annotation |
| `oneagent.dynatrace.com/technologies: "java,nodejs"` | Limit the code modules downloaded — *"Ignored if the CSI volume is used."* (the page marks this annotation section *"deprecated with Dynatrace Operator version 1.5.0"*). The feature-flags reference now says *"Due to a known issue, please refrain from using this feature flag."* |

> <sub>**Sources:** [Annotate pods (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/configure-monitoring/annotate), [DynaKube feature flags (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-feature-flags).</sub>

DynaKube feature flags:

```yaml
spec:
  oneAgent:
    cloudNativeFullStack:
      # The docs ask for ONEAGENT_ENABLE_VOLUME_STORAGE only "If you deploy Dynatrace
      # in classicFullStack or hostMonitoring without Dynatrace Operator CSI driver"
```

> <sub>**Sources:** [supported-technologies (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/supported-technologies).</sub>

### Templates Configuration

Configure OTel Collector and Log Monitoring via `spec.templates`:

```yaml
spec:
  templates:
    otelCollector:
      # ⚠️ Always pin to specific version - avoid 'latest'.
      # Example pin (0.56.0, Sept 2026) — check the releases before installing:
      # https://github.com/Dynatrace/dynatrace-otel-collector/releases
      imageRef:
        repository: public.ecr.aws/dynatrace/dynatrace-otel-collector
        tag: "0.56.0"
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
    
    logMonitoring:
      # Required by the DynaKube reference. The Operator resolves the Log Module image
      # itself only from SaaS 1.350 with Operator 1.11 (see §2); until then, set it here.
      imageRef:
        repository: public.ecr.aws/dynatrace/dynatrace-logmodule
        tag: <tag>
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
      tolerations:
        - effect: NoSchedule
          key: node-role.kubernetes.io/control-plane
          operator: Exists
```

> **Note:** Log monitoring is enabled with `spec.logMonitoring: {}` but resource configuration goes under `spec.templates.logMonitoring`. That template configures the standalone **Kubernetes Log module**: *"The Kubernetes Log module is used in combination with Kubernetes platform monitoring or Application observability, whereas the OneAgent Log module is used as part of Full-Stack observability."* With `cloudNativeFullStack`, *"The OneAgent running on the node already includes the OneAgent Log module. To enable log monitoring, you only need to add the spec.logMonitoring: {} section to your DynaKube custom resource."*

> <sub>**Sources:** [Kubernetes log monitoring (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/k8s-log-monitoring).</sub>

### OTel Collector and Log Monitoring Sizing Guide

| Environment | CPU Limit | Memory Limit | Notes |
|-------------|-----------|--------------|-------|
| Dev/Test | 200m | 256Mi | Low telemetry volume |
| Staging | 500m | 512Mi | Medium volume |
| Production | 1000m | 1Gi | High volume |

<a id="verification-and-validation"></a>
## 7. Verification and Validation
### Check Operator Status

```bash
# Operator pods
kubectl -n dynatrace get pods -l app.kubernetes.io/name=dynatrace-operator

# DynaKube status
kubectl -n dynatrace get dynakube

# Detailed status
kubectl -n dynatrace describe dynakube dynakube
```

### Check OneAgent Deployment

```bash
# OneAgent DaemonSet
kubectl -n dynatrace get daemonset -l app.kubernetes.io/name=oneagent

# OneAgent pods on each node
kubectl -n dynatrace get pods -l app.kubernetes.io/name=oneagent -o wide
```

### Check ActiveGate

```bash
# ActiveGate StatefulSet
kubectl -n dynatrace get statefulset -l app.kubernetes.io/component=activegate

# ActiveGate pods
kubectl -n dynatrace get pods -l app.kubernetes.io/component=activegate
```

### DynaKube Status Phases

| Phase | Meaning |
|-------|----------|
| `Running` | All components healthy |
| `Deploying` | Components being created |
| `Error` | Check events for details |

```dql
// Verify Kubernetes cluster is reporting to Dynatrace
fetch dt.entity.kubernetes_cluster
| fields entity.name, tags
| sort entity.name asc

// Smartscape equivalent (dt.entity.* is deprecated but still functional):
//   smartscapeNodes "K8S_CLUSTER"
//   | fields name, tags
//   | sort name asc
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer entities than
// the classic entity store; for a pre-migration inventory keep the classic query above.
// Note: on Smartscape, `tags` is a record of tag key -> value (dictionary: "Note that rule-based
// tags do not exist in the new model."). Classic rule-based tags such as dt.owner:... do not appear
// there, so the legacy query and the Smartscape query above do not return the same tags.
```

```dql
// Check Dynatrace component health via Kubernetes events in the dynatrace namespace
// (Kubernetes events are events, not logs — see K8S-01 §6). BackOff / Unhealthy / Killing
// here point at OneAgent, ActiveGate, webhook or CSI pods that are not settling.
fetch events, from:-1h
| filter event.provider == "KUBERNETES_EVENT" and k8s.namespace.name == "dynatrace"
| dedup event.id, sort:{timestamp desc}
| fields timestamp, k8s.pod.name, dt.kubernetes.event.reason, dt.kubernetes.event.message
| sort timestamp desc
| limit 20
```

<a id="upgrading-the-operator"></a>
## 8. Upgrading the Operator
### Pre-Upgrade Checks

An operator upgrade is not only a version bump — it can change **chart defaults** and it can **remove a DynaKube API version**. Both are silent in a values diff. Run these three checks before every upgrade.

**1. Will a changed chart default alter my deployment?**

`--reuse-values` preserves *the values you set*. It does **not** shield you from a changed default for a value you never set, because there is nothing of yours to reuse. Render the incoming chart and diff it against what is live:

```bash
# Render the target version with your current values
helm get values dynatrace-operator -n dynatrace > current-values.yaml

helm template dynatrace-operator oci://public.ecr.aws/dynatrace/dynatrace-operator \
  --version 1.10.4 \
  --namespace dynatrace \
  --values current-values.yaml > new.yaml

# Compare against the rendered manifests currently deployed
helm get manifest dynatrace-operator -n dynatrace > live.yaml
diff live.yaml new.yaml
```

The concrete case this catches: **Operator 1.10.0 flipped the ActiveGate `TopologySpreadConstraint` default from `DoNotSchedule` to `ScheduleAnyway`.** Expect an **ActiveGate restart on upgrade** — the pod spec changes, so the StatefulSet rolls. Nothing is broken; plan for the brief gap in ActiveGate-served capabilities (Kubernetes API monitoring, routing, metrics ingest) rather than being surprised by it.

If your DynaKube sets `whenUnsatisfiable` explicitly, **your value wins** and the default flip does not apply to you. The ActiveGate example in §6 already sets `ScheduleAnyway` explicitly, which is the recommended posture: an explicit constraint makes the behavior independent of chart defaults across upgrades. Because a custom list replaces the Operator's default zone and hostname constraints, keep the `labelSelector` and the hostname constraint the example carries.

**2. Does my DynaKube declare an API version the target Operator still serves?**

```bash
# What the cluster serves today
kubectl get dynakube -A -o jsonpath='{.items[*].apiVersion}'

# What your committed manifests declare
grep -r "apiVersion: dynatrace.com/" .
```

`v1beta3` was **removed in Operator 1.9.0**, `v1beta4` **stopped being served in 1.10.0** and was **removed from the CRD in 1.11.0** — against either, an apply fails outright once you cross that version. The 1.11.0 notes add that *"depending on your current version, upgrading directly to 1.11 may not be possible until the migration is done"*. `v1beta4` was deprecated back in 1.9.0, so a cluster that took the deprecation as advisory is the one that breaks here. `v1beta5` is still served but is flagged deprecated from 1.10.0. Target `v1beta6` for anything you are rewriting anyway. Full table in §4.

**3. Will the new injected pod spec still be admitted?**

On OpenShift, and on any cluster with restrictive admission policy, an operator upgrade changes injected pod specs — and those specs are re-validated on admission. **FAQ-13 §6 ("Assessing Impact Before You Upgrade")** generalizes this into a pre-upgrade assessment checklist; run it before an OpenShift upgrade rather than after.

### Helm Upgrade Process

```bash
# Check current version
helm list -n dynatrace

# Upgrade to a specific, validated version (OCI — documented form)
# Helm 4.0+: replace --atomic with --rollback-on-failure
helm upgrade dynatrace-operator oci://public.ecr.aws/dynatrace/dynatrace-operator \
  --version 1.10.4 \
  --namespace dynatrace \
  --reuse-values \
  --atomic \
  --wait

# Classic-repo equivalent (still functional)
helm repo update
helm upgrade dynatrace-operator dynatrace/dynatrace-operator \
  --version 1.10.4 \
  --namespace dynatrace \
  --reuse-values \
  --wait
```

> <sub>**Sources:** [full-stack-observability (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/full-stack-observability) — *"If you're using Helm version 4.0+, replace --atomic with --rollback-on-failure"*.</sub>

> **Pin the target, do not upgrade to "latest".** Omitting `--version` takes whatever is newest at run time — which is how a cluster lands on a release its GitHub release notes advise skipping.

### Version Compatibility

Dynatrace publishes Kubernetes compatibility per **Kubernetes version**, not per Operator line. [Dynatrace Operator support and known issues (DT docs)](https://docs.dynatrace.com/latest/reference/technology-support/support-model-and-issues) says *"The table below lists the verified and tested Kubernetes and OpenShift release versions and the minimum versions of OneAgent, ActiveGate, and Dynatrace Operator required for each"*: it gives a minimum Dynatrace Operator version for each Kubernetes and OpenShift version, and no maximum, and adds *"We recommend that you always run the latest Dynatrace Operator version."* Look up your Kubernetes version there before choosing an Operator release.

| Operator Version | Notes |
|------------------|-------|
| 1.11.x | **Newest line: v1.11.x.** v1.11.1 is the newest release with docs release notes; a v1.11.2 chart was published to the Dynatrace Helm repository on 12/22/2026 ([Operator Helm index (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/blob/main/config/helm/repos/stable/index.yaml)), without docs release notes yet. v1.11.1 (released 10/22/2026; it fixes CVE-2026-111943, and its [release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-11-1) say *"We recommend that you upgrade to this version."*). v1.11.0 (released 10/01/2026) removes `v1beta4` from the CRD; adds image-volume injection, `spec.kubernetesMonitoring` (size the two ActiveGate StatefulSets inside one DynaKube — when you consolidate onto it, *"cluster registration is not configured automatically. Add registration: {} to keep your cluster registered in Dynatrace"*; a custom name set by the `automatic-kubernetes-api-monitoring-cluster-name` annotation moves to `kubernetesMonitoring.registration.clusterName`; delete the old Kubernetes-monitoring DynaKube only after the `KubernetesMonitoringAvailable` condition returns `True`, per [Consolidate Kubernetes monitoring into a single DynaKube (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/double-dynakube-to-single); known issue in 1.11.x, per the [Operator 1.11.1 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-11-1): *"If your DynaKube configures both spec.kubernetesMonitoring and spec.trustedCAs, Kubernetes monitoring doesn't use the custom CA certificates from spec.trustedCAs"* — if you set `spec.trustedCAs`, *"Configure Kubernetes monitoring with the kubernetes-monitoring capability in spec.activeGate instead of spec.kubernetesMonitoring"* (K8S-09 §2)), and workload/pod labels and annotations as enrichment sources. Minimum version for a direct upgrade: 1.6.0. Review the release notes for every minor version you cross before adopting it. |
| 1.10.x | **Validated pin in this series: v1.10.4** (October 22, 2026). It carries every 1.10.x fix. **1.10.3** (October 15, 2026) fixed the CSI driver cleanup that could delete OneAgent code modules still in use by running pods (K8S-09 §2; the Helm chart enables the CSI driver by default), and **1.10.4** fixes CVE-2026-111943 — its release notes say *"We recommend that you upgrade to this version."* [1.10.4 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-4) is *"released only on GitHub (Helm and manifests)"*; OperatorHub and cloud-marketplace installs get the same fix in 1.11.1. Chart defaults (`values.yaml`) and the served DynaKube API versions are the same as in 1.10.2. **v1.10.2** (July 30, 2026) fixed a workload/namespace **tagging-precedence regression** (now only the first matching rule per key applies — a behaviour change, see K8S-10), `dynatrace-webhook` `CrashLoopBackOff` on gVisor nodes, and injected pods hanging on the OneAgent-binary download (timeout raised to 15 min); it also logs metadata-enrichment rules it cannot apply instead of dropping them silently. **Earlier 1.10.x pins keep running** until you upgrade — estates adopt on their own schedule — but lack the CSI cleanup and CVE fixes; v1.10.1 is also subject to the OpenShift-manifest caveat in K8S-09 §2. **Skip 1.10.0** — its GitHub release notes advise skipping it (auto-update defect) and it is flagged `prerelease: true` on the GitHub releases page. Release notes per tag: [Operator releases (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/releases) |

> **Older lines got the same CVE fix — GitHub only.** CVE-2026-111943 is also fixed in [**1.9.2** (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-9-2) (October 22, 2026), [**1.8.2** (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-8-2) (October 28, 2026) and [**1.7.4** (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-7-4) (November 3, 2026). Each *"will not be published to OperatorHub or supported cloud marketplaces"* — installs from those get the fix in 1.11.1. 1.7.4 has no FIPS-compliant image (*"If you need a FIPS-compliant image, upgrade to version 1.9.2 instead."*). 1.8.2 and 1.7.4 also exclude the CRD storage migration job's pods from code-module injection. A cluster pinned to one of these lines can take the patch without crossing a minor version. Moving up to 1.10.4 or 1.11.1 still means reading the breaking changes of every minor version on the way.

> **Operator support window:** the trust-center support table covers OneAgents and ActiveGates (9 / 12 months), not the Operator. For the Operator, the release notes state the upgrade floor — *"Minimum operator version required for direct upgrade: 1.6.0"* in 1.11.0 — so a cluster below 1.6.0 has to upgrade in steps. Coming from 1.7.x or earlier, go through 1.8.x or 1.9.x first ([Operator 1.10.0 (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-0): *"If you upgrade from Dynatrace Operator 1.7.x or earlier, first upgrade to 1.8.x or 1.9.x before moving to 1.10.0."* — *"skipping the intermediate version leaves stale StatefulSet, Service, and Secret resources in the cluster"*). The Operator's own support window is separate: *"Each Dynatrace Operator version is supported for 1 year after its release."* **Starting a new install?** 1.10.x support ends July 1, 2027, four months before 1.11.x (November 1, 2027), per [Dynatrace Operator end of support (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/dynatrace-operator). The [Dynatrace Operator support page (DT docs)](https://docs.dynatrace.com/latest/reference/technology-support/support-model-and-issues) recommends 1.11.x (its changelog, 11/02/2026). Validate 1.11.1 on a non-production cluster first; 1.10.4 stays the version validated in this series.

### Rollback if Needed

```bash
# View history
helm history dynatrace-operator -n dynatrace

# Rollback to previous version
helm rollback dynatrace-operator 1 -n dynatrace
```

## Next Steps

Now that the operator is deployed, proceed to:

| Next Notebook | Topic |
|---------------|-------|
| **K8S-03: GitOps for DynaKube** | Manage DynaKube with ArgoCD/Flux |
| **K8S-04: Cluster Health Monitoring** | Deep-dive into cluster metrics |
| **K8S-05: Workload Monitoring** | Application-level observability |

---

## Summary

In this notebook, you learned:

- Dynatrace Operator architecture and components
- Prerequisites: API tokens and namespace setup
- Helm chart installation with custom values
- DynaKube CR structure and configuration
- Deployment modes and when to use each
- Configuration options for resources, selectors, and features
- Verification commands and status phases
- Upgrade and rollback procedures

---

## References

- [Setup on Kubernetes — deployment (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment) — application-observability, full-stack-observability, platform-observability deployment paths
- [DynaKube parameters reference (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-parameters) — full CRD spec (renamed from `dynakube-crd`)
- [DynaKube feature flags (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-reference/dynakube-feature-flags) — reference list of supported feature-flag annotations
- [Helm chart values.yaml (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/blob/main/config/helm/chart/default/values.yaml) — every Helm install option
- [Dynatrace Operator releases (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator/releases) — recommended pin is **v1.10.4** (October 22, 2026); earlier 1.10.x pins keep running until you upgrade but lack the CSI cleanup and CVE fixes. Skip 1.10.0 (auto-update defect; flagged `prerelease: true`). Check before each install
- [Operator 1.10.2 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-2)
- [Operator 1.10.3 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-3)
- [Operator 1.10.4 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-10-4)
- [Configure auto-update for Dynatrace Operator managed components (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/update-and-maintain/auto-update-components)
- [Use a public registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/container-registries/use-public-registry)
- [Use a private registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/container-registries/use-private-registry)
- [Store Dynatrace images in private registries (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/container-registries/prepare-private-registry)
- [Operator 1.11.0 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-11-0) — *"Removed DynaKube API version v1beta4"*; image volumes; `spec.kubernetesMonitoring`
- [Operator 1.11.1 release notes (DT docs)](https://docs.dynatrace.com/latest/news/dynatrace-operator/version-1-11-1) — *"Fixed a security vulnerability (CVE-2026-111943) by updating the Go version used to build Dynatrace Operator to 1.27.3."*
- [Consolidate Kubernetes monitoring into a single DynaKube (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/double-dynakube-to-single) — *"Dynatrace Operator does not migrate annotation values automatically."*
- [Dynatrace Operator support and known issues (DT docs)](https://docs.dynatrace.com/latest/reference/technology-support/support-model-and-issues)
- [Tokens and permissions (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s/deployment/tokens-permissions)
- [Support policy (Dynatrace)](https://www.dynatrace.com/company/trust-center/support-policy/) — 9 / 12 months for OneAgents & ActiveGates
- [Migrate to public registry (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/migration/migrate-to-public-registry) — prerequisites include SaaS 1.343+; component pods restart when first enabled

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
