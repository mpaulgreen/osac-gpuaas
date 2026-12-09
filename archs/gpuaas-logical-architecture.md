# GPU-as-a-Service — logical architecture for OSAC

This is the logical architecture for introducing **GPU-as-a-Service (GPUaaS)** into **OSAC** (Open Sovereign AI
Cloud). OSAC already delivers Cluster-as-a-Service (CaaS), Bare-Metal-as-a-Service (BMaaS), VM-as-a-Service
(VMaaS), and an emerging Model-as-a-Service (MaaS). GPUaaS is the tier that turns raw GPU hardware into a
metered, isolated, self-service product the other tiers — MaaS above all — build on.

It is a **logical** architecture: components, responsibilities, interfaces, the resource model, and the
data-flows between them. It is not an implementation spec — CRD field schemas, proto field names, and controller
internals belong in a design enhancement proposal (§18).

> **One line:** OSAC is the **control plane** (order, fulfill, entitle, meter, place) and the validated
> MIG/DRA/Kueue stack is the **data plane** (isolate, select, admit) — GPUaaS is the OSAC tier that binds the
> two, selling GPU capacity as reserved blocks, on-demand/burst pools, and hardware-isolated slices, metered per
> GPU-hour per tenant per pool.

> **Grounded in:** the validated layer work in [`../product-vision/MIG-product-vision.md`](../product-vision/MIG-product-vision.md),
> [`../product-vision/DRA-product-vision.md`](../product-vision/DRA-product-vision.md), and
> [`../product-vision/Kueue-product-vision.md`](../product-vision/Kueue-product-vision.md) (data plane), and on
> the OSAC platform (`github.com/osac-project/osac`): `fulfillment-service`, `osac-operator`
> (`osac.openshift.io/v1alpha1`), `osac-aap`, `osac-metering`, and the existing GPU work in
> `OSAC-2917-gpu-instance-types`. Strategic framing follows the Red Hat AI Enterprise / AI Grid model.
> **Personas:** Cloud Provider Admin, Cloud Infrastructure Admin, Tenant Admin, Tenant User.

> **Reading the labels.** Objects are tagged **(existing)** when OSAC ships them today, **(proposed)** when this
> architecture introduces them, and **(reused)** when GPUaaS leans on shared OSAC plumbing unchanged. OSAC has
> **no** GPUaaS tier today — the only GPU work that exists is VMaaS GPU passthrough (§3).

---

# Part I — Position and decision

## 1. Where GPUaaS sits — the layered view

GPUaaS is an **AI-as-a-Service** offering: the layer a provider *sells*. It consumes the OSAC tiers beneath it
and is consumed, in turn, by MaaS. The strategic references (Red Hat AI Enterprise, AI Grid) draw the same
stack; this maps it onto OSAC's own services.

```mermaid
flowchart TB
  subgraph AIAAS["AI-as-a-Service — what tenants buy"]
    direction LR
    GPUAAS["GPUaaS (proposed)<br/>GPU-hours, reserved blocks, isolated slices"]
    MAAS["MaaS (emerging)<br/>tokens, endpoints, fine-tuning"]
  end
  PAAS["Platform — RHOAI (existing add-on)<br/>serving runtimes, GPU + network operators"]
  CAAS["CaaS (existing)<br/>OpenShift clusters, lifecycle, pools"]
  IAAS["IaaS — VMaaS + BMaaS (existing)<br/>GPU VMs (KubeVirt) / bare-metal GPU nodes (Metal3)"]
  HW["Hardware & sites<br/>GPU servers (NVIDIA / AMD), fabric, power, jurisdictions"]
  GPUAAS --> PAAS
  MAAS --> GPUAAS
  PAAS --> CAAS --> IAAS --> HW

  classDef sell fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef plat fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef infra fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class GPUAAS,MAAS sell;
  class PAAS,CAAS plat;
  class IAAS infra;
  class HW hw;
```

GPUaaS **composes on existing OSAC tiers** rather than replacing them: a GPU workload lands on a CaaS OpenShift
cluster, a VMaaS GPU VM, or a BMaaS GPU node (§7). It does not own the hardware or the cluster — it owns the
*entitlement, isolation, and metering* of the GPU capacity those tiers expose.

## 2. What GPUaaS sells

Four product shapes, each realized by a concrete data-plane mechanism (§6) and sold as a catalog item (§5):

| Offer | What the tenant gets | Isolation grade | Realized by |
|---|---|---|---|
| **Isolated slice** | a hardware-fenced fraction of a GPU (e.g. a MIG `1g.10gb`) | I0 | MIG partition |
| **Whole GPU** | one dedicated GPU | I1 | whole-GPU allocation (device-plugin or DRA) |
| **Multi-GPU block** | several GPUs, co-located by topology | I2 | multi-GPU claim (NVLink within a node) |
| **Reserved pool** | dedicated node pool or dedicated GPU cluster | I3 / I4 | reserved node pool / dedicated CaaS cluster |

All four are **metered per GPU-hour, per tenant, per pool** (§10) and **entitled** through per-tenant budgets
with queueing and fair-share (§9). The isolation grades are the repo's I0–I4 scale (§11).

## 3. The core decision — a new tier, reusing the pipeline

OSAC already has GPU support, and getting the next step right starts with being precise about it.

- **What exists (existing):** `OSAC-2917-gpu-instance-types` makes a GPU an **attribute of a VMaaS instance
  type** — a `GpuSpec` (`pci_device_selector`, `resource_name`, `count`) on an `InstanceType`, flowing to a
  `ComputeInstance` and out to a KubeVirt `hostDevices` passthrough. It **explicitly defers** MIG/vGPU, GPU
  quotas, multi-node/InfiniBand, and discovery, and adds **no new CRD or service**.
- **What GPUaaS needs:** an isolated *slice* as the unit of sale, *per-slice GPU-hour* metering, and
  *entitlement* (queue / borrow / fair-share). None of these fit inside "a VM instance type."

So the recommendation is a **new first-class OSAC tier** (`--enable-gpuaas`), **not** a parallel stack and **not**
a pure instance-type extension. The new tier **reuses** the universal OSAC pipeline — the instance-type →
template → catalog-item → order triad, plus `Tenant`, the quota subsystem, metering, and networking — and
**builds on** the `OSAC-2917` GpuSpec passthrough as one of its consumption modes (§7). What is genuinely
net-new is small and specific: a GPU catalog/claim/pool resource set, per-slice metering, and the GPU-quota
wiring (§16).

```mermaid
flowchart LR
  subgraph REUSE["Reuse (existing OSAC plumbing)"]
    direction TB
    R1["Instance-type to template to<br/>catalog-item to order triad"]
    R2["Tenant / Project / Role"]
    R3["Quota subsystem (OSAC-4500)"]
    R4["osac-metering + billing adapters"]
    R5["GpuSpec passthrough (OSAC-2917)"]
  end
  subgraph NEW["Net-new (the GPUaaS tier)"]
    direction TB
    N1["GPU catalog / claim / pool resources"]
    N2["Per-slice GPU-hour metering source"]
    N3["GPU-quota wiring + Kueue binding"]
    N4["GPU AAP roles (MIG / DRA / Kueue / RHOAI)"]
  end
  REUSE --> TIER["GPUaaS tier"]
  NEW --> TIER

  classDef reuse fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef new fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef tier fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class R1,R2,R3,R4,R5 reuse;
  class N1,N2,N3,N4 new;
  class TIER tier;
```

---

# Part II — The architecture

## 4. GPUaaS in the OSAC control plane

OSAC services are feature-gated tiers of **one** control plane, each threading the same layers: protos →
`fulfillment-service` → `osac-operator` → `osac-aap`. GPUaaS follows that pattern exactly.

```mermaid
flowchart TB
  CLI["Tenant / admin<br/>osac CLI · REST · UI"] -->|"public gRPC"| FS
  subgraph CP["OSAC control plane (hub / management cluster)"]
    direction TB
    FS["fulfillment-service (existing)<br/>gRPC + REST + PostgreSQL (source of truth) + OPA<br/>+ GPUaaS gRPC services (proposed) · --enable-gpuaas"]
    REC["internal reconciler (existing)<br/>projects DB rows into hub CRs"]
    OP["osac-operator (existing)<br/>+ GPU controllers (proposed)<br/>primary + feedback (Signal RPC)"]
    QUOTA["quota subsystem (existing, OSAC-4500)"]
    MET["osac-metering (existing)<br/>event stream to CloudEvents to Kafka"]
    FS --> REC --> OP
    FS -.-> QUOTA
    FS -.-> MET
  end
  OP -->|"triggers"| AAP["osac-aap (existing)<br/>+ GPU roles (proposed)<br/>configure MIG / DRA / Kueue / RHOAI"]
  AAP -->|"on the GPU cluster"| DP["Data plane (per cluster)"]
  OP -.->|"places via"| ACM["RHACM + HyperShift HCP (existing)<br/>hub scheduler picks a cluster / pool"]

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  class FS,REC,OP,QUOTA,MET,ACM ctrl;
  class AAP,DP drv;
  class CLI ten;
```

The plug-in work, by layer:
- **protos (proposed):** public + private gRPC service and type files for the GPU triad and order (§5).
- **fulfillment-service (existing + proposed):** register the GPU gRPC services, add DB-backed resources and an
  `internal/controllers/gpu` reconciler that projects DB rows to hub CRs, gated by `--enable-gpuaas`.
- **osac-operator (existing + proposed):** new CRDs under `osac.openshift.io/v1alpha1` with the standard
  **primary + feedback controller** pair (feedback via the `Signal` RPC), env-gated.
- **osac-aap (existing + proposed):** GPU roles that configure the data plane (MIG geometry, the DRA driver,
  Kueue queues, RHOAI serving).
- **enablement + Capabilities (reused):** `global.services.gpuaas.enabled` plus a `Capabilities` entry so clients
  discover the tier.
- **reuse (reused):** `Tenant`, the quota subsystem, `osac-metering`, catalog, and networking — unchanged.

## 5. Resource / API model

GPUaaS uses OSAC's universal **instance-type → template → catalog-item → order** triad, adds a provider-side
**pool**, and reuses tenancy, quota, and metering. Proposed names below follow OSAC conventions; final Kinds and
fields are a design-EP concern.

```mermaid
flowchart TB
  GIT["GpuInstanceType (proposed)<br/>hardware class x partition profile<br/>e.g. h100-1g.10gb, h100-whole, mi300x-cpx<br/>extends OSAC-2917 GpuSpec"]
  GTM["GpuTemplate (proposed)<br/>realization: device-plugin / whole-GPU DRA /<br/>MIG geometry · target pool · serving runtime"]
  GCI["GpuCatalogItem (proposed)<br/>published tenant SKU + price + isolation grade<br/>Sandbox / Serve / Train"]
  GCL["GpuClaim (proposed)<br/>the provisioned unit (the order)<br/>reserved block / on-demand-burst / slice<br/>Spec = desired, Status = phase + conditions"]
  GPL["GpuPool (proposed)<br/>provider capacity keyed by<br/>site x hardware-class x jurisdiction"]
  TEN["Tenant / quota_* / metering (reused)"]

  GIT --> GTM --> GCI -->|"tenant orders"| GCL
  GPL -->|"supplies capacity to"| GCL
  GCL --> TEN

  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef order fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef reuse fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  class GIT,GTM,GCI,GPL prov;
  class GCL order;
  class TEN reuse;
```

- **`GpuInstanceType` (proposed)** — the hardware profile: a GPU hardware class crossed with a partition profile
  (`h100-1g.10gb`, `h100-whole`, `a100-3g.40gb`, `mi300x-cpx`). This is where the `OSAC-2917` `GpuSpec`
  (`resource_name`, `count`, selector) is extended to carry a partition profile and isolation grade.
- **`GpuTemplate` (proposed)** — how to realize it: device-plugin vs whole-GPU DRA vs MIG geometry, the target
  pool, and (for serving) the RHOAI runtime. The template is what the AAP roles act on.
- **`GpuCatalogItem` (proposed)** — the published, tenant-selectable SKU, carrying price and the I0–I4 isolation
  grade. The Provider Admin curates these; the Tenant Admin controls which the Tenant User sees.
- **`GpuClaim` (proposed)** — the order/provisioned unit, with `Spec` (desired) and `Status` (observed:
  conditions + phase `PROGRESSING` / `READY` / `FAILED`), exactly like `ClusterOrder` / `ComputeInstance`. One
  claim is one reserved block, one burst lease, or one slice.
- **`GpuPool` (proposed)** — provider-side capacity keyed by **site × hardware-class × jurisdiction**, the unit
  the hub scheduler places against (§12).
- **Reused (reused):** `Tenant` (+ the `osac.openshift.io/tenant` annotation), the quota subsystem, and
  `osac-metering` — no GPU-specific reinvention.

## 6. The data plane — the mechanism on the GPU cluster

What the AAP roles configure on the GPU cluster is exactly the three-layer stack validated in this repo, plus
RHOAI serving and DCGM metering. OSAC drives it; it does not replace it.

```mermaid
flowchart TB
  subgraph DP["Data plane — one GPU cluster (configured by osac-aap)"]
    direction TB
    KUEUE["Kueue — entitlement<br/>per-tenant budgets, queue, borrow, fair-share"]
    DRA["DRA — selection<br/>bind the right device / slice on demand"]
    MIG["MIG — isolation (the unit of sale)<br/>hardware-fenced slice"]
    RHOAI["RHOAI — serving (optional)<br/>vLLM runtime for MaaS workloads"]
    DCGM["DCGM — metering signal<br/>per-slice GPU-hours to osac-metering"]
    KUEUE --> DRA --> MIG
    MIG --> RHOAI
    MIG --> DCGM
  end

  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef k8s fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  class KUEUE,DRA sch;
  class MIG,DCGM hw;
  class RHOAI k8s;
```

- **MIG — isolation / unit of sale.** The hardware fence that makes a slice sellable to a tenant
  ([`../product-vision/MIG-product-vision.md`](../product-vision/MIG-product-vision.md)).
- **DRA — selection.** Binds the right device or slice on demand, by capability
  ([`../product-vision/DRA-product-vision.md`](../product-vision/DRA-product-vision.md)).
- **Kueue — entitlement.** Per-tenant budgets, queueing, borrowing, reclaim, and weighted fair-share
  ([`../product-vision/Kueue-product-vision.md`](../product-vision/Kueue-product-vision.md)).
- **RHOAI — serving.** When the GPU capacity backs MaaS, the vLLM runtime runs here.
- **DCGM — metering.** Per-slice telemetry is the billing signal into `osac-metering` (§10).

## 7. Consumption modes

A GPU order is fulfilled onto one of the existing OSAC substrates. GPUaaS composes on them; the mode is a
property of the `GpuCatalogItem`.

| Mode | Substrate (existing OSAC tier) | How GPUaaS uses it |
|---|---|---|
| **Kubernetes** | CaaS OpenShift cluster | the full MIG/DRA/Kueue data plane; the richest mode |
| **VM** | VMaaS GPU VM (KubeVirt) | GPU passthrough via the `OSAC-2917` `GpuSpec` path |
| **Bare metal** | BMaaS GPU node (Metal3) | whole-node lease, imaged per tenant; I3/I4 grades |
| **SLURM** | HPC scheduler on a reserved pool | future; a reserved-pool consumption option |

Kubernetes is the mode where the entitlement and isolation story is complete; VM and bare metal are where the
higher isolation grades (dedicated VM / dedicated node) are sold.

## 8. Order → fulfill → consume → meter

A GPU order follows OSAC's standard data flow; the GPU-specific work is the AAP step that programs the data
plane, and the DCGM-fed metering tail.

```mermaid
flowchart LR
  A["1. Order<br/>tenant selects a GpuCatalogItem<br/>via CLI / REST / UI"] --> B["2. Authorize<br/>private API stamps tenant,<br/>quota check (OSAC-4500)"]
  B --> C["3. Record + place<br/>DB row; hub scheduler picks<br/>a GpuPool / cluster (RHACM)"]
  C --> D["4. Project<br/>reconciler writes a GpuClaim CR"]
  D --> E["5. Fulfill<br/>osac-operator -> osac-aap:<br/>configure MIG / DRA / Kueue / RHOAI"]
  E --> F["6. Signal<br/>feedback controller -> READY;<br/>status persisted to DB"]
  F --> G["7. Consume<br/>tenant runs workload on the<br/>slice / GPU / pool"]
  G --> H["8. Meter<br/>DCGM per-slice -> osac-metering<br/>-> CloudEvents -> Kafka -> billing"]

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef out fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class A,G ten;
  class B,C,D,F ctrl;
  class E drv;
  class H out;
```

## 9. Entitlement & quota — the two-level model

GPUaaS entitlement is enforced at **two levels**, and keeping them distinct is the central design tension.

- **Control-plane quota (reused — OSAC-4500).** The OSAC quota subsystem holds each tenant's GPU budget
  *across pools* and gates the **order** at admission: a `GpuClaim` that would exceed the tenant's quota is
  rejected before anything is provisioned. This is where cross-pool, cross-site tenant budgets live.
- **Data-plane entitlement (Kueue).** Inside a cluster, **Kueue** `ClusterQueue` enforces the budget at **run
  time** — queueing over-budget work with a precise reason, borrowing idle capacity, reclaiming a guaranteed
  floor, and splitting a contested pool by weighted tier.

The binding: **OSAC quota authorizes the order; Kueue enforces the running workload.** A `GpuCatalogItem`'s
entitlement policy (nominal budget, tier weight, borrow limits) is realized as Kueue objects by the AAP role, so
the control-plane SKU and the data-plane queue stay in step. The honest limit carried over from the Kueue work:
DRA devices are not preemptible, so hard guarantees come from reserved pools or Kueue admission preemption, not
priority alone.

## 10. Metering & billing

Per-GPU-hour billing is the part with the most net-new work, and it reuses OSAC's metering spine.

- **Source (net-new).** DCGM per-slice telemetry (`GPU_I_PROFILE` / `GPU_I_ID`) is the raw signal — the billing
  key is **(tenant, pool, hardware-class, profile)**, not profile alone, because the same tier is worth more on
  an H100 than an A100.
- **Pipeline (reused).** That signal feeds the `osac-metering` event contract → CloudEvents → Kafka → billing
  adapters, the same path BMaaS, storage, networking, and bandwidth metering already follow (per-domain metering
  EPs). GPUaaS adds a `metering_type` of **GPU-hour** and a per-domain mapping; it does not build a new billing
  system.
- **The hard part.** A reliable per-slice GPU-hour source — reconciling DCGM utilization with claim lifetime, and
  (for AMD) the weaker per-partition telemetry — is the genuinely new engineering, not the plumbing downstream.

## 11. Tenancy & isolation grades

Tenancy reuses OSAC's model (the `Tenant` CRD, the `osac.openshift.io/tenant` annotation, namespace + Role
grants). The GPUaaS-specific layer is **isolation grade**, mapped to the repo's I0–I4 scale and sold as distinct
catalog items:

| Grade | Guarantee | Realized by | Catalog shape |
|---|---|---|---|
| **I0** | hardware-fenced slice on a shared host | MIG slice | Sandbox / Serve-Small SKU |
| **I1** | a whole dedicated GPU | whole-GPU allocation | Serve SKU |
| **I2** | several co-located GPUs | multi-GPU claim (NVLink in-node) | Train / multi-GPU SKU |
| **I3** | a dedicated node pool | reserved `GpuPool` of nodes | Reserved SKU |
| **I4** | a dedicated cluster | a dedicated CaaS cluster | Dedicated / sovereign SKU |

The provider sells the grade that matches the tenant's trust and performance needs; the mechanism differs, the
ordering experience does not. Hard per-tenant isolation (I0/I1) rests on the MIG silicon fence — the security
basis of the slice offering.

## 12. Placement, pools & residency

`GpuPool` (proposed) is the unit of placement, keyed by **site × hardware-class × jurisdiction**. The OSAC hub
scheduler (existing, RHACM + HyperShift) picks a pool/cluster per order; GPUaaS adds the GPU-aware selection
rules:
- **Capacity** — does the pool have a free slice/GPU of the requested class?
- **Hardware class** — H100 vs A100 vs MI300X; the SKU may pin a class or accept a fallback.
- **Jurisdiction / residency** — the sovereign-cloud requirement: a tenant's workload is placed only in pools in
  an allowed jurisdiction. This is a first-class placement input, not an afterthought.

## 13. Personas & operating model

```mermaid
flowchart TB
  subgraph CIA["Cloud Infrastructure Admin (existing persona)"]
    direction LR
    I1["Install GPU nodes + the GPU stack<br/>(prerequisite, outside OSAC)"]
  end
  subgraph CPA["Cloud Provider Admin"]
    direction LR
    P1["Define GpuPools + catalog + price"]
    P2["Set per-tenant GPU quota"]
  end
  subgraph TA["Tenant Admin — one org"]
    direction LR
    T1["Sub-allocate org GPU quota"]
    T2["Curate which SKUs users see"]
  end
  subgraph TU["Tenant User"]
    direction LR
    U1["Order a GpuCatalogItem"]
    U2["Run & manage workloads"]
  end
  CIA --> CPA --> TA --> TU

  classDef infra fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef tadm fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef tusr fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class I1 infra;
  class P1,P2 prov;
  class T1,T2 tadm;
  class U1,U2 tusr;
```

The one persona boundary to hold firmly: **installing GPU nodes and the GPU operator/driver stack is the Cloud
Infrastructure Admin's job and sits outside OSAC** (OSAC consumes a GPU-ready cluster). GPUaaS begins at the
Provider Admin defining pools and catalog on top of that ready capacity.

## 14. Single cluster now, fleet later

The Red Hat AI Enterprise framing scopes GPUaaS as **single-cluster** first and the fleet story (MaaS-style
multi-cluster) as the next step. This architecture is correct for one cluster now and extends without redrawing.

```mermaid
flowchart LR
  subgraph NOW["v1 — single cluster (GA-first)"]
    direction TB
    A1["One GPU cluster"]
    A2["GpuPools, catalog, Kueue budgets"]
    A3["Per-slice metering"]
  end
  subgraph FLEET["Next — fleet (AI Grid trajectory)"]
    direction TB
    B1["Many clusters / sites via RHACM"]
    B2["Placement by capacity / cost / jurisdiction"]
    B3["One catalog + one usage stream across sites"]
  end
  NOW -->|"hub scheduler + RHACM + residency rules"| FLEET

  classDef now fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef next fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class A1,A2,A3 now;
  class B1,B2,B3 next;
```

The fleet step is largely OSAC plumbing GPUaaS inherits — the hub scheduler, RHACM, and `Hub` objects already
exist. GPUaaS adds GPU-aware placement (hardware class, jurisdiction) and a cross-site GPU usage stream.

## 15. Feeding MaaS

GPUaaS and MaaS are adjacent AI-as-a-Service tiers with a clean boundary:
- **GPUaaS sells** GPU-hours, pools, and isolation — the capacity and entitlement layer.
- **MaaS sells** tokens, endpoints, and fine-tuning on top, and **consumes** GPUaaS entitlement to run its vLLM
  serving and tuning (the RHOAI data plane, §6).

So MaaS model deployments (being built via `OSAC-6912` / `OSAC-7024`) draw on GPUaaS pools and quota rather than
provisioning GPUs themselves. A tenant buying MaaS tokens is billed per token; the GPU-hours underneath are
GPUaaS's concern — one usage stream, two products.

---

# Part III — Maturity, decisions, and next steps

## 16. Feature maturity — GA, Tech Preview, net-new

| Capability | Status | Note |
|---|---|---|
| VMaaS GPU passthrough (`GpuSpec`) | GA / shipped | `OSAC-2917`; one GPUaaS consumption mode |
| Device-plugin whole-GPU + MIG slices | GA | the data-plane baseline |
| Whole-GPU DRA selection | GA | capability-based binding |
| Kueue entitlement (budgets / queue / borrow / fair-share) | GA | the data-plane entitlement engine |
| RHOAI serving (CUDA / ROCm vLLM) | GA | when GPUaaS backs MaaS |
| OSAC quota subsystem | existing (enforcement gated) | `OSAC-4500`; GPU quota wires into it |
| OSAC metering + billing adapters | existing | GPUaaS adds a GPU-hour `metering_type` |
| DynamicMIG — on-demand slice carving | Tech Preview | irreversible `TechPreviewNoUpgrade` gate; sub-GPU elasticity |
| **The GPUaaS tier itself** | **Net-new (proposed)** | protos, CRDs, controllers, AAP roles, enablement |
| **Per-slice GPU-hour metering source** | **Net-new (proposed)** | DCGM → osac-metering mapping; the hard part |
| **GPU catalog + GPU-quota wiring + Kueue binding** | **Net-new (proposed)** | control-plane ↔ data-plane entitlement |

The data plane is mostly GA (one Tech-Preview item, DynamicMIG, for elastic sub-GPU slices); the net-new work is
the OSAC tier that productizes it — ordering, metering, and the two-level entitlement binding.

## 17. Open architecture decisions

- **New tier vs extend instance types.** Recommended: a new tier that reuses the triad (§3). Confirm before the
  design EP.
- **`GpuClaim` granularity.** One claim per slice, or one claim per pool-lease that then sub-allocates? Affects
  metering and quota accounting.
- **Kueue ↔ OSAC-quota binding.** How tightly does the control-plane quota (OSAC-4500) mirror the data-plane
  Kueue budget — generated from one source, or reconciled?
- **Per-slice metering source.** DCGM utilization vs claim-lifetime GPU-hours; and the AMD per-partition
  telemetry gap if AMD is in scope.
- **v1 consumption modes.** Kubernetes only first, or Kubernetes + VM passthrough together?
- **The DynamicMIG gate.** Whether/when to take the irreversible `TechPreviewNoUpgrade` gate for elastic
  sub-GPU slices, given it blocks cluster upgrades.
- **Multi-cluster timing.** Single-cluster v1 then fleet, or design the pool/placement model for multi-cluster
  from the start.

## 18. Relationship to the enhancement-proposal process

This logical architecture is the input to OSAC's two-document EP flow, not a replacement for it. It feeds:
- a **PRD** (`prd.md`) — what GPUaaS does and why, per persona, in/out of scope;
- a **design EP** (`design.md`) — the CRD schemas, proto fields, controller and AAP design;

under `enhancements/OSAC-NNNN-gpu-as-a-service/`. It should reference `OSAC-2917` (GPU instance types),
`OSAC-4500` (quota foundation), the metering EPs (e.g. `OSAC-2506` / `OSAC-6056`), and the MaaS EPs
(`OSAC-6912` / `OSAC-7024` / `OSAC-6488`) as dependencies and adjacencies.
