# GPUaaS on MIG — logic architecture for OSAC

This is the logical architecture for delivering **GPU-as-a-Service (GPUaaS)** inside **OSAC** (Open Sovereign
AI Cloud), scoped to the **MIG** layer — hardware-partitioned GPU slices sold as self-service tiers with
hardware-enforced tenant isolation. It positions GPUaaS as a first-class OSAC service alongside CaaS, BMaaS,
VMaaS and MaaS, and maps every logical component onto an OSAC primitive that already exists, so the new service
follows the same control-plane, catalog, quota and metering patterns as the rest of the platform.

> **Scope.** MIG only. DRA (per-workload selection) and Kueue (entitlement) are named as roadmap seams (§12)
> but are not part of this architecture. The GPU capability OSAC ships today is whole-GPU PCI passthrough to
> VMs (`OSAC-2917-gpu-instance-types`), which explicitly excludes MIG — so this is new ground for the platform.

> **Grounded in:** the MIG concept and operational docs ([`../product-vision/MIG-concept.md`](../product-vision/MIG-concept.md),
> [`../product-vision/mig-operational-concept.md`](../product-vision/mig-operational-concept.md)), the MIG
> product vision ([`../product-vision/MIG-product-vision.md`](../product-vision/MIG-product-vision.md)), OSAC's
> architecture (`fulfillment-service`, `osac-operator`, the AAP template/catalog model, the `OSAC-4500` quota
> foundation), and the AI Grid strategic model (GPUaaS is the layer a provider sells; partitioning and hard
> isolation per tenant; metered per GPU-hour, per tenant, per pool). **Personas:** Cloud Provider Admin, Cloud
> Infrastructure Admin, Tenant Admin, Tenant User.

---

# Part I — Placement and product

## 1. Where GPUaaS sits — the layered placement

The AI Grid model separates **what a provider sells** (the service layer) from **what the provider operates**
(everything beneath). GPUaaS is a service in the top layer; OSAC is the control plane that sells and operates
it. The data plane is a MIG-partitioned GPU pool running on OpenShift with the NVIDIA GPU Operator and RHOAI.

```mermaid
flowchart TB
  subgraph SELL["What the provider sells (OSAC service layer)"]
    direction LR
    GPUAAS["GPUaaS<br/>MIG slice tiers, metered per GPU-hour"]
    MAAS["MaaS<br/>token endpoints"]
    CAAS["CaaS / VMaaS / BMaaS"]
  end
  subgraph OPERATE["What the provider operates"]
    direction TB
    RHOAI["RHOAI (PaaS)<br/>HardwareProfiles, serving runtimes"]
    OCP["OpenShift (CaaS)<br/>GPU Operator, MIG Manager, device plugin, DCGM"]
    HW["GPU pools by site / hardware class / jurisdiction<br/>MIG-capable nodes (H100 / A100 / H200)"]
  end
  CP["OSAC control plane<br/>fulfillment-service + osac-operator + AAP + metering"]
  CP -.->|sells + meters| SELL
  CP -.->|provisions + operates| OPERATE
  GPUAAS --> RHOAI --> OCP --> HW

  classDef sell fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef op fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef cp fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class GPUAAS,MAAS,CAAS sell;
  class RHOAI,OCP op;
  class HW hw;
  class CP cp;
```

GPUaaS is consumed the way the AI Grid model describes — as Kubernetes (a tenant namespace with slice quota and
HardwareProfiles), and later as VMs (MIG passthrough) — on GPU pools organized by site, hardware class and
jurisdiction. This doc takes the **Kubernetes/RHOAI consumption surface** as the primary one for MIG.

## 2. What a tenant buys — the MIG slice-tier catalog

The product is a menu of **cost tiers**, each a MIG profile, sold as a self-service SKU. The tier is defined
abstractly by compute fraction and realized as a GPU-class-specific profile (the H100 realization shown).

| Tier | MIG profile (H100) | Compute / memory | OSAC catalog object |
|---|---|---|---|
| **Sandbox / Small** | `1g.10gb` | 1/7 · 10 GB | a slice-tier CatalogItem |
| **Standard / Medium** | `2g.20gb` | 2/7 · 20 GB | a slice-tier CatalogItem |
| **Large** | `3g.40gb` | 3/7 · 40 GB | a slice-tier CatalogItem |
| **Compute-Large** | `4g.40gb` | 4/7 · 40 GB | a slice-tier CatalogItem |
| **Whole-card** | `7g.80gb` / no-MIG | 7/7 · 80 GB | a slice-tier CatalogItem |

Each tier is an OSAC **CatalogItem** (tenant-scoped, published) that wraps a **Template** (an Ansible role) and
a slice-type definition. A tenant orders a tier; the control plane binds a slice of that profile from a pool
that carries the matching geometry (§6). The catalog is per GPU class — `1g` is `1g.10gb` on H100/A100-80,
`1g.5gb` on A100-40, `1g.18gb` on H200 — so price is per (class, tier).

---

# Part II — OSAC alignment

## 3. The OSAC control plane and where GPUaaS slots in

OSAC is a declarative, catalog-driven control plane with two decoupled loops: `fulfillment-service` (gRPC/REST
over PostgreSQL, OPA authz, Keycloak authn) stores desired state and projects it into Kubernetes CRs on a
management cluster; `osac-operator` watches those CRs and drives provisioning through **Ansible Automation
Platform (AAP)**, reporting status back via a `Signal` RPC. A **Template** is an Ansible role (the "how"); a
**CatalogItem** wraps it with defaults, visibility and tenant scope (the "what"). GPUaaS slots into exactly
these seams — it adds a catalog, a Template, a quota dimension and a metering stream, not a new control plane.

```mermaid
flowchart LR
  TEN["Tenant User<br/>orders a slice tier"] --> PUB["Public API<br/>fulfillment-service"]
  PUB --> DB[("PostgreSQL<br/>desired state + quota")]
  DB --> REC["fulfillment-service reconciler<br/>projects DB rows into CRs"]
  REC --> CR["GPUaaS CR on the<br/>management cluster"]
  CR --> OP["osac-operator<br/>primary + feedback controllers"]
  OP --> AAP["AAP role (Template)<br/>MIG geometry + RHOAI profiles + tenant quota"]
  AAP --> POOL["GPU pool (OpenShift)<br/>GPU Operator, MIG Manager, device plugin, DCGM"]
  POOL -. "Signal RPC: status" .-> OP
  POOL --> MET["osac-metering<br/>GPU-hours per tenant/pool/tier"]

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef work fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class TEN ten;
  class PUB,DB,REC,CR,OP ctrl;
  class AAP,MET work;
  class POOL hw;
```

**Delivery model — layer on CaaS, mirror MaaS.** OSAC delivers MaaS not as a new CRD but as a curated cluster
recipe: a `ClusterCatalogItem` (`ocp-4-20-ai-maas-cluster`) backed by an AAP role (`ocp_4_20_ai_maas`) that
wires RHOAI + vLLM + Kueue onto a managed cluster. GPUaaS-on-MIG follows the same discipline: a GPU pool is a
curated cluster/node-pool recipe (an AAP role that configures MIG geometry, the device plugin and RHOAI
HardwareProfiles), and the slice tiers are catalog items over it. This honors the platform's reuse-first bias
(the GPU EP `OSAC-2917` deliberately avoided a new `GpuProfile` CRD) and reaches a working service without a new
vertical slice. A dedicated GPU allocation CRD/service is an option only if pool lifecycle outgrows the catalog
model (§13).

## 4. The logical components of GPUaaS-on-MIG

Five logical components, each mapped to an OSAC primitive and to the validated MIG mechanism beneath it.

```mermaid
flowchart TB
  subgraph PLANE["GPUaaS logical components"]
    direction TB
    C1["1. Pool provisioning<br/>MIG geometry per node pool"]
    C2["2. Slice catalog<br/>tier SKUs + RHOAI HardwareProfiles"]
    C3["3. Allocation / consumption<br/>tenant project + slice quota"]
    C4["4. Entitlement / quota<br/>per-tenant slice budgets"]
    C5["5. Metering / billing<br/>per-slice GPU-hours"]
  end
  C1 --> C2 --> C3
  C4 --> C3
  C3 --> C5

  classDef comp fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class C1,C2,C3,C4,C5 comp;
```

| Component | OSAC primitive | MIG mechanism (validated) |
|---|---|---|
| **1. Pool provisioning** | AAP Template (role) + ClusterCatalogItem; `osac-operator` drives it | GPU Operator + **MIG Manager** sets node geometry via the `mig.config` label + ConfigMap |
| **2. Slice catalog** | CatalogItem per tier + InstanceType-style slice-type (extend the GPU `InstanceType` model) | device plugin advertises `nvidia.com/mig-<profile>`; **RHOAI HardwareProfile** turns each tier into a selectable option |
| **3. Allocation / consumption** | Tenant → Project → namespace; `ComputeInstance`-style order, or a tenant workspace | pod requests `nvidia.com/mig-1g.10gb: 1`; the device plugin injects exactly that slice |
| **4. Entitlement / quota** | `OSAC-4500` quota foundation — extend the "GPUs by type" dimension to "MIG slices by profile" | Kubernetes `ResourceQuota` on the slice resource (hard counts) |
| **5. Metering / billing** | `osac-metering` (CloudEvents → Kafka) + `billing_accounts` + `provider_rate_card_items` | **DCGM** per-slice telemetry (`GPU_I_PROFILE`, `GPU_I_ID`, `UUID`) joined to pod/tenant |

## 5. The key architectural constraint — static geometry drives the pool model

The single most important constraint MIG imposes on the architecture: **slice geometry is a slow, node-level
property, not a per-request knob.** Re-slicing a node is node-wide and destructive — the GPU Operator does not
evict running tenants, so a live reslice orphans their slices and breaks real CUDA workloads
([`../product-vision/mig-operational-concept.md`](../product-vision/mig-operational-concept.md) §8). The
architecture must therefore treat geometry as **fixed per pool** and never reconfigure a shared pool on demand.

This is why GPUaaS models capacity as **geometry-pinned pools**, keyed — as the AI Grid model frames it — by
**(site, hardware class, jurisdiction, MIG profile)**. The provider provisions pools of a chosen geometry;
a tenant order binds a slice **within a matching pool**; changing the tier mix is a day-2 pool operation under
maintenance, not part of the order path.

```mermaid
flowchart TB
  ORDER["Tenant order: Small tier (1g.10gb)<br/>in jurisdiction EU, class H100"] --> MATCH{"match a pool by<br/>(site, class, jurisdiction, profile)"}
  subgraph POOLS["Geometry-pinned GPU pools"]
    direction LR
    P1["Pool A - H100, all 1g.10gb<br/>EU site"]
    P2["Pool B - H100, 3g.40gb + 4g.40gb<br/>EU site"]
    P3["Pool C - H100, whole-card<br/>US site"]
  end
  MATCH --> P1
  P1 --> BIND["bind one 1g.10gb slice<br/>no reslice, no tenant disruption"]

  classDef order fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef pool fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef sch fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class ORDER order;
  class P1,P2,P3 pool;
  class MATCH,BIND sch;
```

Per-request carving without a node-wide reslice is precisely the DRA/DynamicMIG capability — out of MIG scope,
noted as the roadmap seam (§12).

## 6. Control and data flow — order to running slice to invoice

End to end, an order traverses the OSAC loops and lands on a pre-partitioned pool.

```mermaid
flowchart TB
  A["Tenant User orders a slice tier<br/>public API / osac CLI / UI"] --> B["fulfillment-service<br/>authn (Keycloak) + authz (OPA)"]
  B --> C{"quota check<br/>tenant + project (OSAC-4500)"}
  C -->|over quota| Q["rejected with reason"]
  C -->|ok| D["record desired state in PostgreSQL"]
  D --> E["reconciler -> GPUaaS CR on mgmt cluster"]
  E --> F["osac-operator -> AAP role"]
  F --> G["ensure: pool geometry present,<br/>RHOAI HardwareProfile for the tier,<br/>tenant namespace + ResourceQuota"]
  G --> H["Tenant self-serves the tier in RHOAI<br/>(workbench / serving) -> pod binds a slice"]
  H --> I["DCGM meters the slice<br/>GPU_I_PROFILE / GPU_I_ID / UUID"]
  I --> J["osac-metering -> GPU-hours per<br/>(tenant, pool, profile) -> rate card -> invoice"]
  G -. "Signal RPC: status back" .-> E

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef work fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef bad fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class A,B,C,D,E,F ctrl;
  class G,H work;
  class I,J hw;
  class Q bad;
```

## 7. Persona ownership

The four OSAC personas map cleanly onto GPUaaS responsibilities. The one genuinely privileged, out-of-band step
— installing GPU nodes and the GPU Operator and partitioning the hardware — belongs to the Cloud Infrastructure
Admin and sits **outside** the tenant-facing order path, exactly as OSAC treats infrastructure bring-up today.

```mermaid
flowchart TB
  subgraph INFRA["Cloud Infrastructure Admin (platform-wide)"]
    I1["Install GPU nodes + GPU Operator + MIG"]
    I2["Provision geometry-pinned pools (day-1/2)"]
  end
  subgraph PROV["Cloud Provider Admin (platform-wide)"]
    P1["Define slice-tier catalog<br/>(InstanceType + CatalogItem)"]
    P2["Set per-tenant GPU quota + rate card"]
  end
  subgraph TADM["Tenant Admin (one org)"]
    T1["Sub-allocate project quota"]
    T2["Publish tiers to projects"]
  end
  subgraph TUSR["Tenant User (one project)"]
    U1["Order / self-serve a slice tier"]
    U2["Run workloads, view usage"]
  end
  INFRA --> PROV --> TADM --> TUSR

  classDef infra fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef tadm fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef tusr fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class I1,I2 infra;
  class P1,P2 prov;
  class T1,T2 tadm;
  class U1,U2 tusr;
```

## 8. Isolation and tenancy

GPUaaS satisfies OSAC's "tenant isolation at every layer" by stacking the MIG hardware fence under OSAC's
tenancy model. OSAC isolates a tenant as `Tenant` → `Project` → namespace (resources annotated
`osac.openshift.io/tenant`, OPA policy and DB filtering above). MIG adds the layer OSAC cannot provide on its
own: two tenants can share one physical card and remain **mutually invisible** — tenant A's slice literally
cannot address tenant B's GPU memory, enforced by the MIG memory-controller / SM partition in silicon, not
software. That is the "hard isolation per tenant" the AI Grid model calls for, and it places the MIG tiers at
the **I0/I1 isolation grade** (slice-level isolation on a shared host). Higher grades (I3 reserved node pool,
I4 separate cluster) are expressed as pool and jurisdiction choices, not new mechanisms.

## 9. Metering and entitlement

**Metering.** DCGM emits one metric row per MIG instance, labeled with `GPU_I_PROFILE` (the billing tier),
`GPU_I_ID` and `UUID` (the unique slice key). Kubernetes knows which pod/namespace holds which slice; joining
the two yields **GPU-hours per (tenant, pool, profile)** — exactly the AI Grid metering key. That stream feeds
`osac-metering` (CloudEvents → Kafka) and prices against `provider_rate_card_items` per the catalog-pricing
integration. The signal exists today with no new instrumentation; the join-and-rate pipeline is the build.

**Entitlement.** Per-tenant slice budgets map onto the `OSAC-4500` quota foundation, which already reserves a
"GPUs by type" VMaaS dimension — GPUaaS extends it to "MIG slices by profile," enforced per tenant and per
project at order time. On the cluster, the enforcement is a Kubernetes `ResourceQuota` on the slice resource —
a hard count: an over-quota request is rejected, not queued. Queueing, borrowing and weighted fair-share are
the Kueue entitlement layer, out of MIG scope (§12).

---

# Part III — Delivery and seams

## 10. Delivery model — repo-level touchpoints

Mirroring the MaaS recipe and the `OSAC-2917` GPU slice, the v1 delivery touches these OSAC seams, in
dependency order, without a new control plane:

1. **Catalog + Template** — an AAP role that ensures MIG geometry on a pool, publishes RHOAI HardwareProfiles
   per tier, and creates the tenant namespace + `ResourceQuota`; registered as a (Cluster)CatalogItem per tier.
   Mirror `ocp_4_20_ai_maas` and the catalog-item examples.
2. **Slice-type model** — extend the GPU `InstanceType` model (`instance_type_type.proto` + the operator's
   `GpuSpec`) with a MIG profile, rather than a new resource, consistent with `OSAC-2917`.
3. **Quota dimension** — add "MIG slices by profile" to the `OSAC-4500` quota foundation.
4. **Metering** — a DCGM → GPU-hours lifecycle stream into `osac-metering`, priced via the rate card.
5. **Per-service enablement + Capabilities** — register GPUaaS in the `OSAC-3046` enablement model so the CLI/UI
   advertise it and dependent provisioning gates on it.
6. **UI** — tenant views over the public API (the order flow, tier catalog, quota/usage).

A dedicated GPU allocation CRD/service (a full vertical slice — proto, `fulfillment-service`, `osac-operator`
CRD + controllers, AAP role) is reserved for the case where pool lifecycle, reserved blocks or burst pools
outgrow the catalog model (§13).

## 11. What this reuses vs. what is new

| Capability | Reused OSAC primitive | New for GPUaaS |
|---|---|---|
| Order / lifecycle / tenancy | fulfillment-service, Tenant/Project, OPA, Keycloak | — |
| Provisioning | osac-operator + AAP | a MIG + RHOAI pool role |
| Catalog / SKUs | Template + CatalogItem + InstanceType | slice-tier items; MIG profile on the slice type |
| Quota | OSAC-4500 ("GPUs by type") | "MIG slices by profile" dimension |
| Metering / billing | osac-metering, rate card | DCGM → GPU-hours join |
| Isolation | Tenant namespace + OPA/DB | MIG silicon fence (the new guarantee) |

## 12. What MIG defers — the seam to DRA and Kueue

Consistent with the product-vision roadmap seams, two capabilities are deliberately out of this MIG
architecture and plug in later as separate layers:

- **Static geometry → DRA / DynamicMIG.** Per-request slice carving without a node-wide reslice, and
  cross-class selection ("a small slice on any free GPU"), need the DRA layer; sub-GPU DRA (DynamicMIG) is Tech
  Preview behind the irreversible `TechPreviewNoUpgrade` gate.
- **Hard quota → Kueue.** Budgets with queueing, cohort borrowing, reclaim and weighted fair-share are the
  Kueue entitlement layer, which rides unchanged over the same pools. `ResourceQuota` is the MIG-era stand-in.

## 13. Open architecture decisions

- **Catalog extension vs new service** — ship v1 as a catalog/Template extension (reuse-first, mirrors MaaS and
  `OSAC-2917`), or commit to a dedicated GPU allocation CRD/service for richer pool lifecycle (reserved blocks,
  on-demand/burst pools)?
- **Consumption surface** — Kubernetes namespace + RHOAI HardwareProfile (this doc's primary), VM with MIG
  passthrough (extends the `OSAC-2917` passthrough path), or both?
- **Pool keying** — how finely to key pools: (site, hardware class, jurisdiction, profile) as the AI Grid model
  suggests, and whether tenants see the class or only an abstract tier.
- **Quota unit** — slice count per profile (simple, maps to `ResourceQuota`) or GPU-hours (matches the billing
  key but needs a consumption meter at admission)?
- **HardwareProfile ownership** — generated and reconciled by the GPUaaS AAP role per tier, or authored by the
  Cloud Provider Admin and referenced by the catalog?
- **Where pools live** — dedicated GPUaaS clusters, or GPU node pools inside the managed clusters OSAC already
  operates for CaaS/MaaS.
