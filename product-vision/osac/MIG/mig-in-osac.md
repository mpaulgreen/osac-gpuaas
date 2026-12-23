# MIG in OSAC — a cloud-agnostic, hardware-agnostic product definition

This defines the product vision for integrating **NVIDIA Multi-Instance GPU (MIG)** into **OSAC** (the Open
Sovereign AI Cloud). MIG is treated as a **capability of the platform**, not a feature of any one cloud or GPU:
it must work identically whether the hardware sits in a sovereign enclave, a hyperscaler region (AWS, Azure,
GCP), or an on-premises hall, and whether the silicon is an A100, A30, H100, H200, B200, GB200, an RTX PRO
card, or a future MIG-capable GPU. The analysis evaluates MIG against each OSAC service and states, per service,
whether MIG applies and how it would be exposed, isolated, provisioned, and kept cloud-neutral.

> **One line:** MIG lets OSAC sell a fraction of a GPU as a hardware-isolated, metered unit. It plugs into the
> existing Template → CatalogItem → provisioning path — no new service — and the portable contract that keeps it
> cloud- and hardware-agnostic is the Kubernetes device-plugin resource name (and its RHOAI HardwareProfile),
> which is identical on every cloud and every MIG-capable card.

> **Grounded in the OSAC codebase** (`osac-project/osac`, branch `3.5_rhoai_ocp_4.21.22`): the service set,
> the catalog model, the current whole-GPU path, and the metering/quota/persona gaps are all read from the
> source so the net-new work is stated honestly.

---

## 1. Vision

OSAC's value is selling cloud resources — bare metal, VMs, clusters, models — to many tenants with isolation and
metering at every layer. GPUs are the scarce, expensive resource in an AI cloud, and today OSAC can only sell a
GPU **whole**. MIG changes the unit of sale: one physical GPU becomes up to seven hardware-fenced slices, each
sellable, each isolated in silicon, each metered. The product goal is to make a MIG slice a **first-class,
portable unit of capacity** in OSAC — offered through the same catalog machinery as every other resource, priced
and metered per slice, and defined so the same catalog entry works on any cloud and any MIG-capable GPU.

The product does **not** aim to add a new service or a new control plane. MIG rides the primitives OSAC already
has: a Template (an Ansible role) provisions it, a CatalogItem exposes it as a tier, and the tenant consumes it
through whichever service fits — a VM, a cluster node, or a model endpoint.

---

## 2. MIG primer (hardware-agnostic)

MIG physically partitions one GPU into **up to 7 isolated instances**. Each instance gets a fixed fraction of
the compute engines (SMs), a fixed slice of the card's memory, and its own memory-bandwidth path, enforced by
the GPU's memory controller and SM partitioning — not by software. One tenant's instance cannot address another
instance's memory, so there is no shared process or address space to leak across.

Two facts make MIG describable independently of any specific card:

- **Compute fractions are constant across MIG-capable GPUs.** Every MIG GPU slices into the same steps —
  `1g, 2g, 3g, 4g, 7g` = 1/7 … 7/7 of the card, maximum seven instances. This is the stable, hardware-agnostic
  axis: a "1g" instance is "one-seventh of a card" on an A100, an H100, an H200, or a B200.
- **Memory scales with the card.** The memory per instance tracks the card's total, so the resource *name*
  differs per model — `1g.5gb` on a 40 GB A100, `1g.10gb` on an 80 GB card, `1g.18gb` on a 141 GB H200. The
  abstract tier is constant; the concrete name is a per-model realization.

**MIG-capable GPUs** are data-center and workstation-class parts: A100, A30, H100, H200, B200, GB200, RTX PRO
server GPUs, and future MIG-supported silicon. Cards without MIG (for example L4, L40S, T4, V100, consumer GeForce)
can only be sold whole or coarsely time-sliced — never as hardware-fenced slices. This is a hardware property,
not a cloud property, so it holds the same everywhere.

---

## 3. The MIG capability abstraction for OSAC

The design turns MIG into two layers: an **abstract tier** that the catalog and pricing speak, and a **concrete
resource name** that the hardware and the scheduler speak. Keeping these separate is what makes MIG both
hardware-agnostic (one tier maps to many cards) and cloud-agnostic (the concrete name is a Kubernetes contract,
identical on every cloud).

| Layer | What it is | Who speaks it |
|---|---|---|
| **MIG profile tier** | an abstract compute fraction — Small (`1g`), Medium (`2g`/`3g`), Large (`4g`), Whole (`7g`) | the CatalogItem, pricing, the tenant |
| **Realized profile** | the per-model MIG name — `1g.10gb`, `2g.20gb`, `3g.40gb`, … | the InstanceType / cluster template, per GPU model |
| **Consumption contract** | the Kubernetes device-plugin resource (`nvidia.com/mig-<profile>`) or the RHOAI HardwareProfile that exposes it | the scheduler, the pod / VM / model runtime |

OSAC already has the machinery to carry this. Provisioning is **catalog-driven**: a **Template** is an Ansible
role (the "how"); a **CatalogItem** wraps a template with `field_definitions` that expose, lock, or default
fields (the "what"); a tenant creates a **Resource** from a catalog item, and the fields flow to the Ansible
role as extra-vars. MIG slots in as: a Template (or an extension of the GPU Template) that configures the MIG
geometry and attaches a slice, plus CatalogItem field definitions that expose the tier. No new service, no new
control loop.

```mermaid
flowchart TB
  CAT["CatalogItem<br/>field: MIG tier (Small/Medium/Large)"] --> TMPL["Template (Ansible role)<br/>realizes tier -> nvidia.com/mig-&lt;profile&gt;"]
  TMPL --> FUL["fulfillment-service<br/>projects desired state"]
  FUL --> OP["osac-operator<br/>drives provisioning via AAP"]
  OP --> BE["Service backend<br/>KubeVirt VM / cluster node set / model runtime"]
  BE --> HW["MIG-capable GPU<br/>slice fenced in silicon"]

  classDef cat fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef ctrl fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef be fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class CAT,TMPL cat;
  class FUL,OP ctrl;
  class BE be;
  class HW hw;
```

**The cloud-agnostic contract.** The one interface every service shares is the Kubernetes device-plugin resource
name — `nvidia.com/mig-1g.10gb` and its kin — produced by the NVIDIA GPU Operator and consumed by pods, VMs
(through the virtualization layer), and model runtimes (through RHOAI HardwareProfiles). That name is a property
of the GPU driver and Kubernetes, not of the cloud. OSAC's job is to abstract **host procurement** (which is the
only genuinely cloud-specific step) behind its inventory, and to let the catalog speak tiers; everything below
the resource name is identical on any cloud.

---

## 4. Service-taxonomy reconciliation

The analysis brief names five services: BMaaS, VMaaS, MaaS, CLaaS, CaaS. Read against the OSAC source, the real
taxonomy is four services, and two of the brief's labels need reconciling:

- **BMaaS** — Bare Metal as a Service (`BareMetalInstance`, Metal3).
- **VMaaS** — Virtual Machine as a Service (`ComputeInstance`, KubeVirt). This is the only service with a GPU
  path today.
- **CaaS** — **Cluster** as a Service (`ClusterOrder`, Hosted Control Planes). In OSAC "CaaS" means *cluster*,
  not *container*.
- **MaaS** — **Models** as a Service (OpenShift AI / RHOAI). The newest service, partly in-flight.
- **CLaaS** — does not exist in the codebase. It is the brief's name for OSAC's CaaS (Cluster); it is analyzed
  there.
- **Container as a Service** — does not exist as a distinct OSAC service. OSAC offers no raw-container,
  namespace, or serverless tenant product. MIG at container granularity is real, but it lives *inside* a
  provisioned cluster or a model runtime, so it is analyzed under CaaS and MaaS rather than as its own service.

The sections below cover all five of the brief's labels, with the two reconciled labels stated plainly.

---

## 5. Service-by-service analysis

Each service is evaluated on five dimensions: **Relevance**, **Integration model**, **Tenancy & isolation**,
**Lifecycle**, and **Cloud-agnostic considerations**.

### 5.1 BMaaS — Bare Metal as a Service

- **Relevance: indirect.** Bare metal hands a tenant a whole physical host, single-tenant. MIG partitions *within*
  a GPU, so on BMaaS it is not a cross-tenant slice-selling product — the provider is not sharing one card
  between tenants. MIG is relevant to BMaaS in two narrower ways: advertising a host as MIG-capable, and
  optionally pre-partitioning the host's GPUs before handing it over.
- **Integration model.** Extend the bare-metal accelerator inventory (today a descriptive
  `BareMetalAcceleratorSpec` of type/model/vendor/memory) with a **MIG-capable flag** and an optional **default
  MIG geometry** the host boots with, applied during host provisioning (day-0 config). The tenant then owns
  slicing inside their host using the GPU Operator they run.
- **Tenancy & isolation.** Whole-host, single tenant. MIG here is **intra-tenant** isolation — the tenant fencing
  their own workloads from each other on their own hardware — not isolation between OSAC tenants.
- **Lifecycle.** Allocate a host from a pool → provision (optionally with a MIG geometry) → the tenant reslices
  within the host as they wish → reclaim the whole host to the pool on release. OSAC does not reslice a
  bare-metal host under a running tenant.
- **Cloud-agnostic considerations.** Metal3/Ironic provisioning is cloud-neutral; a MIG geometry is applied
  through the host's first-boot configuration, which carries no cloud-specific assumptions. The only variable is
  which MIG-capable SKUs a given site stocks, which OSAC already abstracts as inventory.

### 5.2 VMaaS — Virtual Machine as a Service

- **Relevance: high.** This is the natural home for a cross-tenant MIG product, and it extends the GPU path OSAC
  already has. Today `ComputeInstance` supports **whole-GPU PCI passthrough** (`GpuSpec` with a PCI selector, a
  device-plugin resource name, and an integer count, attached to the VM through the KubeVirt host-device
  mechanism). MIG makes the attached device a **slice** instead of a whole card.
- **Integration model.** Extend `GpuSpec` with a **MIG profile** (the tier). The provisioning role realizes the
  tier to a concrete slice resource name (`nvidia.com/mig-<profile>`) and attaches that slice to the VM — either
  as a MIG device passed through, or as a MIG-backed vGPU profile. One physical GPU on a KubeVirt host then backs
  several VMs, each holding a different slice.
- **Tenancy & isolation.** VM-level isolation plus the MIG silicon fence between slices. This is the **strongest
  cross-tenant story**: two different OSAC tenants' VMs can share one physical card and remain mutually
  invisible, because the boundary is enforced in hardware.
- **Lifecycle.** Create a `ComputeInstance` requesting a slice tier → the role attaches the slice → the VM runs.
  `GpuSpec` is immutable today, so changing slice size is a recreate, not an in-place resize. The available slice
  sizes on a host are bounded by the host's MIG geometry, so "which tiers a VM can get" is a host-pool decision,
  not a per-VM free choice.
- **Cloud-agnostic considerations.** KubeVirt/OpenShift Virtualization is portable across clouds; MIG device and
  vGPU passthrough are GPU-driver features, not cloud features. The catalog speaks the tier; the role maps it to
  the per-model resource name; nothing in the path assumes a particular cloud.

### 5.3 CaaS (Cluster) — Cluster as a Service [the brief's "CLaaS"]

- **Relevance: high.** A provisioned cluster is where MIG slices are *natively* consumed in Kubernetes. A GPU
  node set in the cluster is partitioned by the NVIDIA GPU Operator (driver, MIG Manager, device plugin), which
  advertises `nvidia.com/mig-<profile>` resources that the tenant's pods request directly.
- **Integration model.** The cluster template declares a **MIG geometry** for the GPU node set (the MIG strategy
  and the per-node profile layout); the GPU Operator applies it; pods consume slices as extended resources, and
  RHOAI HardwareProfiles expose the tiers as selectable options in the dashboard. This reuses the existing
  `ClusterOrder` node-set model (a node set already pins to a GPU host type) with a geometry field added.
- **Tenancy & isolation.** A cluster is provisioned per order, so the cluster is single-tenant from OSAC's point
  of view. MIG here is **intra-tenant** isolation — fencing the tenant's own namespaces and workloads from each
  other inside their cluster — not isolation between OSAC tenants. Cross-tenant sharing of one card belongs to
  VMaaS (§5.2) or MaaS (§5.5), where OSAC owns the shared host.
- **Lifecycle.** The MIG geometry is set when the GPU node set is provisioned from the template. Changing it is a
  **day-2 node-pool operation**: MIG geometry is static and node-level, and reslicing a live node is disruptive,
  so a geometry change is a scheduled pool operation, not a live tuning knob. The slices are reclaimed when the
  cluster (or the node set) is deleted.
- **Cloud-agnostic considerations.** OpenShift plus the GPU Operator is cloud-neutral, and the MIG geometry lives
  in the cluster template, which is portable. The GPU node set binds to a GPU host type, which OSAC's inventory
  abstracts per site; the geometry and the resource names are identical on any cloud.

### 5.4 CaaS (Container) — Container as a Service [the brief's "CaaS"]

- **Relevance: none as a distinct OSAC service.** OSAC has no container, namespace, or serverless offering that a
  tenant consumes directly — there is no Container-as-a-Service product, and no Knative/serverless tenant surface
  in the source. MIG at the granularity of a single container is real and important, but it is expressed
  *inside* a service OSAC already offers: a pod in a **CaaS cluster** requesting `nvidia.com/mig-<profile>`
  (§5.3), or a model server in a **MaaS** runtime bound to a slice (§5.5). There is nothing to integrate, isolate,
  or meter at a separate "container service" layer, because that layer does not exist as a product. If OSAC ever
  adds a direct container/namespace offering, MIG would attach to it exactly as it does to cluster pods — through
  the device-plugin resource name — so no new MIG design would be required.

### 5.5 MaaS (Models) — Models as a Service

- **Relevance: high, and the most natural commercial fit.** A model-serving endpoint is the ideal MIG consumer:
  most inference endpoints do not need a whole GPU, and a small model served on a `1g` slice is exactly the
  cost-tier MIG was built for. MIG gives MaaS both its isolation story and its cost-tier story at once.
- **Integration model.** The model-serving runtime (vLLM/KServe on RHOAI) requests a MIG slice through a RHOAI
  HardwareProfile; the MaaS catalog maps **model sizes to slice tiers** (small model → `1g`, mid-size → `2g`/`3g`,
  large → `4g`/whole). A tenant subscribing to a model gets an endpoint backed by a slice. Note MaaS on this
  branch is partly in-flight (its reconciler projects desired state to Git and Argo CD rather than to a local
  CRD), so the MIG hooks land as the model-serving path matures.
- **Tenancy & isolation.** Multiple tenants' model endpoints share physical GPUs, each on its own hardware-fenced
  slice. Combined with token metering at the endpoint, this is the strongest end-to-end commercial MIG story:
  per-tenant endpoints, hardware-isolated, billed by use.
- **Lifecycle.** Subscribe to a model → an endpoint is deployed onto a MIG slice sized to the model → the endpoint
  scales within its slice → the slice is reclaimed when the subscription ends. Slice size is chosen from the
  catalog's model-to-tier mapping.
- **Cloud-agnostic considerations.** RHOAI, vLLM, and KServe are portable, and the HardwareProfile is the
  portable interface between the model runtime and the slice. The model-to-tier mapping is expressed in the
  catalog, independent of cloud and of the specific GPU model backing the slice.

---

## 6. Cross-service concerns

### 6.1 Isolation grades — cross-tenant vs intra-tenant

MIG always provides hardware isolation; what differs per service is *whose* workloads it separates.

| Service | Shared card owned by | MIG isolates | Grade |
|---|---|---|---|
| BMaaS | the tenant (whole host) | the tenant's own workloads | intra-tenant |
| VMaaS | OSAC (shared KubeVirt host) | different OSAC tenants | **cross-tenant** |
| CaaS (Cluster) | the tenant (their cluster) | the tenant's own namespaces | intra-tenant |
| MaaS | OSAC (shared serving host) | different OSAC tenants' endpoints | **cross-tenant** |

The cross-tenant services (VMaaS, MaaS) are where MIG earns its keep as a multi-tenant *product*; the
intra-tenant services (BMaaS, CaaS) are where MIG is a *capability* the tenant uses on capacity they already own.

### 6.2 Metering — net-new per-slice resource type

OSAC meters only two resource types today (`compute_instance` and `cluster_order`); GPU usage is implicit in
those lifecycle events. Selling slices requires a **per-slice metering signal** — slice-seconds per tier, keyed
by (tenant, GPU model, profile), since a `1g` slice on one model is worth less than a `3g` slice on another. The
raw signal exists at the hardware (per-instance GPU telemetry); the net-new work is a metering resource type and
the rating that turns slice-seconds into charges.

### 6.3 Quota — net-new GPU/slice dimension

Quota today is project/tenant-scoped with no accelerator dimension. Selling slices needs a **MIG-slice-by-profile
quota dimension** (how many slices of each tier a tenant may hold), enforced at order time like any other quota.

### 6.4 Personas — a net-new infrastructure role

OSAC's persona model is Cloud Provider Admin (the platform admin), Tenant Admin, and Tenant User, plus IdP and
project roles. MIG introduces an infrastructure responsibility that none of these cleanly own: running the GPU
fleet and setting MIG geometry (a disruptive, node-level operation). The product proposes a **Cloud
Infrastructure Admin** persona for that job:

| Role | Owns, for MIG |
|---|---|
| **Cloud Infrastructure Admin** (net-new) | the GPU fleet and the GPU-enablement stack; the MIG geometry on hosts and node pools; the per-slice telemetry source |
| **Cloud Provider Admin** | the slice-tier catalog (Templates, CatalogItems), pricing, per-tenant quota, the rating/billing pipeline |
| **Tenant Admin** | the tenant org — users, projects, sub-allocation of the tenant's slice quota |
| **Tenant User** | consuming a slice tier through a VM, a cluster workload, or a model subscription |

The seam between the Infrastructure Admin and the Provider Admin is the MIG constraint made visible: because
geometry is static and node-level, the catalog a Provider Admin can offer is bounded by the geometry the
Infrastructure Admin has provisioned — a new tier mix is a scheduled reslice, not a self-service catalog edit.

---

## 7. Cloud-agnostic and hardware-agnostic design principles

1. **Speak tiers, realize names.** The catalog and pricing use abstract MIG tiers (Small/Medium/Large/Whole); the
   provisioning role realizes a tier to the per-model resource name. One catalog entry then covers A100, H100,
   H200, B200, and future cards without change.
2. **The device-plugin resource name is the portable contract.** `nvidia.com/mig-<profile>` (and its RHOAI
   HardwareProfile) is a Kubernetes/GPU-driver fact, identical on every cloud. Build every service's MIG
   integration on that name, never on a cloud-specific API.
3. **Abstract host procurement, not slice consumption.** The only cloud-specific step is acquiring MIG-capable
   hosts; OSAC already abstracts that as inventory. Everything from the host upward is cloud-neutral.
4. **One provisioning role per backend, one tier vocabulary across all.** An Ansible role per backend (VM, cluster
   node, model runtime) handles the mechanics; all of them consume the same tier vocabulary, so the product is
   coherent across services and portable across clouds.
5. **No new service.** MIG is a catalog + template + role extension of existing services, which keeps it
   hardware-agnostic (tiers), cloud-agnostic (resource-name contract), and cheap to adopt.

---

## 8. What is net-new versus reused

| Capability | Reused OSAC primitive | Net-new for MIG |
|---|---|---|
| Order / lifecycle / tenancy | fulfillment-service, tenant model, catalog | — |
| Provisioning | osac-operator + AAP roles | a role (or role extension) that sets MIG geometry and attaches a slice |
| Catalog / SKUs | Template + CatalogItem + `field_definitions` | a MIG-tier field; `GpuSpec` extended with a profile |
| GPU attach to a VM | `GpuSpec` + KubeVirt host-device passthrough | slice (MIG) attach instead of whole-card |
| GPU on a cluster | GPU node set + host type | a MIG geometry on the node set |
| Metering | osac-metering (CloudEvents → Kafka) | a per-slice resource type + slice-tier rating |
| Quota | project/tenant quota | a MIG-slice-by-profile dimension |
| Personas | Provider Admin / Tenant Admin / Tenant User | a Cloud Infrastructure Admin role |
| Isolation | tenant namespaces / VM boundary | the MIG silicon fence (the new guarantee) |

---

## 9. Open decisions

- **Which services to launch first.** VMaaS and MaaS carry the cross-tenant slice product; BMaaS and CaaS carry
  the intra-tenant capability. Launch the cross-tenant pair first, or lead with MaaS as the clearest commercial
  fit?
- **Tier exposure.** Expose abstract tiers (Small/Medium/Large) and hide the GPU model, or let tenants pick a
  model-specific profile?
- **Slice resize.** `GpuSpec` is immutable (resize = recreate). Accept recreate-only for v1, or invest in in-place
  slice resize where the host geometry allows it?
- **Geometry ownership.** Keep MIG geometry a Cloud Infrastructure Admin operation (static, pool-level,
  OSAC-canonical shape), or expose a self-service geometry request to the Provider Admin with scheduled
  reslicing?
- **Metering granularity.** Bill slice-seconds per tier directly, or bill per model endpoint (MaaS) and leave
  slice-seconds as an internal utilization metric?
- **MIG-capable inventory.** How to represent MIG capability and available geometries in the host inventory so
  the catalog can offer only tiers a site can actually realize.
