# GPUaaS product vision v2 — DRA (demand-shaped allocation)

This is **v2** of the GPUaaS product vision, continuing **v1 ([the MIG product
vision](MIG-product-vision.md))**. MIG sells **pre-carved, static** slices: the Provider Admin fixes a
node's geometry up front, and tenants buy the fixed SKUs that geometry exposes. DRA changes the shape of the
offer — tenants **describe the capability they need** and the platform binds the right device on demand,
across a heterogeneous fleet, without anyone pre-planning a fixed slice layout. The catch that governs this
whole doc: the part of DRA that reaches **down to sub-GPU slices on demand (DynamicMIG) is Tech Preview**,
while the part that selects and schedules **whole GPUs is GA today**. So the doc is organized around what we
can ship on GA now and what becomes feasible when the Tech-Preview pieces graduate.

> **One line:** MIG gives a fixed menu carved in advance; DRA makes the menu **made-to-order** — the tenant
> states what they need, the platform selects or carves it on demand. Whole-GPU made-to-order is GA today;
> sub-GPU made-to-order waits on DynamicMIG reaching GA.

> **Grounded in:** [`DRA-concept.md`](DRA-concept.md) (the scheduling model) and
> [`../dra/poc.md`](../dra/poc.md) (the Stage 1→3 PoC, validated on `ocp-h200-0`). Continues
> [`MIG-product-vision.md`](MIG-product-vision.md) — this realizes the DRA/DynamicMIG seam flagged there (§12).
> **Personas:** Cloud Provider Admin, Tenant Admin, Tenant User.

---

# Part I — The concepts (what the product rests on)

## 1. What DRA adds — from fixed resource names to capability requests

With the device plugin (the MIG product vision), a tenant asks for a **fixed resource name** —
`nvidia.com/mig-1g.10gb: 1` — and gets a slice only if the node was already carved that way. DRA (Dynamic
Resource Allocation) replaces the name with a **description of what's needed**. Four Kubernetes objects and
one rule:

| Object | Who writes it | What it is |
|---|---|---|
| **ResourceSlice** | the NVIDIA DRA driver | live inventory — one entry per device, with attributes (architecture, product, UUID, MIG `profile`, NUMA, PCIe) and capacity (memory, engines) |
| **DeviceClass** | the Provider Admin | a named category defined by a CEL query over those attributes — "any Hopper GPU", "memory ≥ 40 GB". The **SKU / tier definition** |
| **ResourceClaim / ResourceClaimTemplate** | the tenant | a request: "1 device from DeviceClass X (+ optional CEL), count N". The tenant never names hardware |
| **Pod** | the tenant | references the claim; the allocated device is wired in via CDI |

**The one rule — allocation is atomic, delayed, and not preemptible.** At scheduling time the scheduler
evaluates the claim's CEL against the ResourceSlices, picks a node that satisfies **all** of the pod's claims
at once, and records the allocation. It does **not** evict a device already in use — a higher-priority tenant
simply waits. That fairness fact shapes the entitlement design (§10, §12).

```mermaid
flowchart TB
  ADMIN["Provider Admin"] -->|"defines (CEL)"| DC["DeviceClass<br/>'Hopper GPU' / 'memory >= 40Gi'"]
  DRIVER["NVIDIA DRA driver<br/>(on the GPU node)"] -->|"publishes"| RS["ResourceSlice<br/>devices + attributes + capacity"]
  TENANT["Tenant workload"] -->|"submits"| RC["ResourceClaim<br/>DeviceClass + count + CEL"]
  DC --> SCHED
  RS --> SCHED
  RC --> SCHED
  SCHED["kube-scheduler<br/>evaluate CEL, pick a node<br/>satisfying ALL claims (atomic)"]
  SCHED -->|"allocated device"| KUBELET["kubelet + DRA driver<br/>prepare device via CDI"]
  KUBELET --> POD["Pod runs on the exact device"]

  classDef admin fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class ADMIN,DC admin;
  class DRIVER,RS,KUBELET drv;
  class TENANT,RC ten;
  class SCHED,POD sch;
```

## 2. The maturity line that divides DRA — and where MIG and DRA meet

DRA has a GA core and one Tech-Preview capability that together decide what the product can offer. The line
runs through **granularity**:

- **Whole-GPU DRA is GA** (DRA core is GA in Kubernetes 1.34 / OpenShift 4.21, enabled by default). Selecting,
  scheduling, and binding **whole cards** by capability — plus flexible fallback, live inventory, quota, and
  multi-GPU co-location — all run on the **default FeatureSet, no irreversible gate**.
- **Sub-GPU DRA is Tech Preview.** Carving MIG slices on demand needs **DynamicMIG**, which rides the alpha
  `DRAPartitionableDevices` gate, bundled into the irreversible `TechPreviewNoUpgrade` FeatureSet. There is
  **no static-MIG-on-DRA mode** — so on GA DRA you serve whole GPUs only; MIG slices through DRA require the
  Tech-Preview gate.

Two facts about how MIG and DRA coexist follow from this, and they drive the product strategy:

1. **MIG hardware and the DRA scheduler do combine — that combination is DynamicMIG.** DRA does not replace
   MIG; it schedules it. DRA + DynamicMIG carves MIG slices on demand. But that is the Tech-Preview path.
2. **The two management stacks do not coexist on one cluster.** The device-plugin stack (`ClusterPolicy` +
   MIG Manager — what the MIG product vision runs on) and the DRA stack (`NVIDIADriver` + `GPUCluster`) are
   **mutually exclusive, cluster-wide**, and the switch is a **one-way migration**. A cluster lives in one
   world or the other.

So, today on GA terms, offering **sub-GPU MIG slices** and the **DRA whole-GPU fabric** means **two separate
clusters**. When DynamicMIG reaches GA, a single DRA cluster serves both granularities and the MIG and DRA
product visions **converge into one demand-shaped fabric**.

```mermaid
flowchart LR
  subgraph TODAY["Today (GA)"]
    direction TB
    C1["Cluster A - device-plugin<br/>static MIG slices (MIG vision)"]
    C2["Cluster B - DRA<br/>whole-GPU demand fabric"]
  end
  subgraph FUTURE["When DynamicMIG is GA"]
    direction TB
    C3["One DRA cluster<br/>whole GPU + on-demand MIG<br/>MIG and DRA visions merged"]
  end
  C1 --> C3
  C2 --> C3

  classDef now fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef future fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class C1,C2 now;
  class C3 future;
```

## 3. How DRA answers the MIG constraints

The MIG product vision listed hard constraints (static geometry, stranded capacity, fixed resource names, no
cross-class substitution). DRA addresses each — some fixes are GA, others arrive with DynamicMIG:

| MIG constraint | DRA answer | Maturity |
|---|---|---|
| Fixed resource name — can't ask for "any GPU ≥ 40 GB" | CEL selection over attributes; `firstAvailable` fallback ("prefer H100, accept any ≥ 40 GB") | **GA** |
| No cross-class substitution — pinned to one profile | capability request binds on any matching class in the fleet | **GA** (whole-GPU) |
| Poll node labels for capacity | live `ResourceSlice` inventory the control plane reads directly | **GA** |
| Static geometry — reslicing is node-wide and destructive | slices carved **per claim** on demand, destroyed on release — **no node-global label, no drain** | **Tech Preview** (DynamicMIG) |
| Stranded capacity — silicon stuck in the wrong shape | per-chip counter model: whole-GPU and MIG placements draw on one counter set, booked only when claimed | **Tech Preview** (DynamicMIG) |

```mermaid
flowchart LR
  subgraph OLD["Device plugin + MIG (static)"]
    direction TB
    L["Node label mig.config=all-1g.10gb"] --> MM["MIG Manager re-slices EVERY card"]
    MM --> ADV["Advertises counts<br/>mig-1g.10gb: 56"]
    MM -. "change layout = node-wide<br/>reslice, tenants disrupted" .-> MM
  end
  subgraph NEW["DRA + DynamicMIG (on demand)"]
    direction TB
    T1["Tenant A claim: profile==1g.10gb"] --> SC["scheduler + DRA driver"]
    T2["Tenant B claim: profile==3g.40gb"] --> SC
    SC --> CARVE["carves each slice on a free card<br/>release = destroyed, no label, no drain"]
  end
  OLD --> NEW

  classDef old fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef new fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class L,MM,ADV old;
  class T1,T2,SC,CARVE new;
```

Validated on this cluster ([`../dra/poc.md`](../dra/poc.md) §C4): two tenants held a `1g.10gb` and a `3g.40gb`
slice on the same node at once, hardware-isolated, with no node-label change during the test.

## 4. From claim to bind to invoice — the lifecycle

A claim becomes a running, metered workload through the driver, the scheduler, and DCGM. DRA has **no
isolation of its own** — it selects the whole GPU or MIG slice that provides it; the hardware fence is still
MIG's job (see [`MIG-product-vision.md`](MIG-product-vision.md) §4).

```mermaid
flowchart LR
  DRIVER["NVIDIA DRA driver<br/>publishes ResourceSlices"] --> SCHED["Scheduler<br/>matches claim CEL, allocates"]
  SCHED --> PREP["kubelet + driver<br/>prepare device via CDI"]
  PREP --> RUN["Pod runs on the exact device<br/>(whole GPU or MIG slice)"]
  RUN --> DCGM["DCGM exporter<br/>per-device telemetry"]
  DCGM --> BILL["GPU-seconds per tier<br/>tenant invoice"]

  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef k8s fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class DRIVER,DCGM drv;
  class SCHED,PREP k8s;
  class RUN,BILL sch;
```

---

# Part II — The product vision

## 5. Vision statement

Offer GPUs as a **demand-shaped fabric**: tenants describe the capability they need and the platform binds
the right device on demand, across a heterogeneous fleet, with no pre-planned slice geometry. Ship the
**whole-GPU made-to-order** fabric on GA today; extend it to **sub-GPU made-to-order** when DynamicMIG reaches
GA, at which point this vision and the MIG product vision become one.

## 6. What we're selling — a capability-based catalog

MIG sells fixed-profile SKUs (`1g.10gb`, `2g.20gb`, …). DRA sells **capabilities**: a tier is a DeviceClass
defined by a CEL query, and a tenant's SKU is "a device matching this class", optionally with a flexible
fallback.

**GA today (whole-GPU tiers + flexible fallback):**

| Tier (DeviceClass) | CEL selector (capability) | Flexible fallback |
|---|---|---|
| **Hopper GPU** | `architecture == "Hopper"` | — |
| **≥ 40 GB GPU** | `capacity.memory >= 40Gi` | — |
| **Prefer H100, accept any ≥ 40 GB** | prioritized list | `firstAvailable`: H100, else any ≥ 40 GB |
| **Co-located pair** | `count: 2` + `matchAttribute: numaNode` | — |

**When DynamicMIG is GA (sub-GPU made-to-order added):**

| Tier (DeviceClass) | CEL selector | Carved |
|---|---|---|
| **Sandbox** | `profile == "1g.10gb"` | on demand, destroyed on release |
| **Standard / Large** | `profile == "2g.20gb"` / `"3g.40gb"` | on demand |

The tenant never names hardware or pre-plans geometry — they request a capability and get a device. The
provider changes the catalog by editing DeviceClasses, not by re-slicing nodes.

## 7. Personas & operating model (3 roles)

The three personas are unchanged; DRA shifts what the **Cloud Provider Admin** operates. Instead of setting
static MIG labels and restarting MIG Manager, they run the **DRA driver** (`NVIDIADriver` + `GPUCluster`) and
define the catalog as **DeviceClasses** (CEL). Tenants request via a **ResourceClaimTemplate**; entitlement is
`ResourceQuota` on the DeviceClass (or Kueue, §12). Under DynamicMIG, the single riskiest MIG operation — the
node-wide reslice that disrupts running tenants — **goes away**, because slices are carved per claim.

```mermaid
flowchart TB
  subgraph PROV["Cloud Provider Admin - owns driver + catalog + meter"]
    direction LR
    P1["DRA driver<br/>GPUCluster / NVIDIADriver"]
    P2["DeviceClasses<br/>(catalog as CEL)"]
    P3["Per-tenant<br/>ResourceQuota / Kueue"]
    P4["DCGM -> billing"]
  end
  subgraph TADM["Tenant Admin - one org only"]
    direction LR
    T1["Org users & RBAC"]
    T2["Sub-allocate<br/>org quota"]
  end
  subgraph TUSR["Tenant User - own workloads"]
    direction LR
    U1["ResourceClaimTemplate<br/>(describe the need)"]
    U2["Run & manage<br/>workloads"]
  end
  PROV -->|"publishes classes + quota"| TADM
  TADM -->|"grants self-service"| TUSR

  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef tadm fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef tusr fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class P1,P2,P3,P4 prov;
  class T1,T2 tadm;
  class U1,U2 tusr;
```

## 8. The value chain — provision to invoice

```mermaid
flowchart LR
  V1["1. Provision<br/>DRA driver + DeviceClasses"] --> V2["2. Publish<br/>claim templates per tier"]
  V2 --> V3["3. Entitle<br/>ResourceQuota / Kueue"]
  V3 --> V4["4. Consume<br/>submit a claim"]
  V4 --> V5["5. Meter<br/>GPU-seconds, invoice"]

  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef both fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef user fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class V1,V2,V5 prov;
  class V3 both;
  class V4 user;
```

Provider Admin owns stages 1, 2, 5; entitlement (3) is shared with the Tenant Admin; the Tenant User drives
stage 4 by describing a need rather than naming hardware.

## 9. Advantages of the DRA model

- **Made-to-order catalog.** Tiers are capabilities (CEL), not fixed names — the provider changes the menu by
  editing DeviceClasses, with no node reslice. **GA** for whole-GPU tiers.
- **Flexible fallback.** `firstAvailable` lets a tenant say "prefer H100, accept any ≥ 40 GB" and schedule on
  whatever is free — the cross-class flexibility MIG couldn't express. **GA**.
- **Live inventory.** The control plane reads `ResourceSlice` directly instead of polling node labels. **GA**.
- **Multi-GPU by topology.** `count` + `matchAttribute` co-locates cards by NUMA / PCIe for larger jobs. **GA**
  (within a node).
- **No drain when the mix changes.** Under DynamicMIG, a tenant's tier changes without touching neighbors —
  the MIG static-geometry pain disappears. **Tech Preview** until DynamicMIG is GA.
- **Entitlement works today.** Kueue accounts DRA claims via `deviceClassMappings` — quota, queueing,
  borrowing, and fair-share over DRA (and DynamicMIG) are validated now ([`Kueue-concept.md`](Kueue-concept.md)).
- **Isolation unchanged.** Tenants still get the MIG / whole-GPU hardware fence; DRA only schedules it.

## 10. Constraints of the DRA model

- **Not preemptible.** A higher-priority tenant waiting on a busy device **waits** — DRA never evicts a
  holder. Hard guarantees need reserved capacity or an admission layer (Kueue), not priority alone.
- **GA DRA is whole-GPU only.** There is no static-MIG-on-DRA mode; sub-GPU slices through DRA need
  DynamicMIG (Tech Preview). Until then, sub-GPU slices come from the device-plugin MIG cluster.
- **DynamicMIG is behind an irreversible gate.** `TechPreviewNoUpgrade` enables it and **permanently blocks
  cluster upgrades** — a cluster that takes the gate can't be upgraded, only rebuilt.
- **The two stacks don't coexist.** `ClusterPolicy` (device-plugin MIG) and `GPUCluster` (DRA) are mutually
  exclusive, cluster-wide, one-way. Offering both MIG slices and the DRA fabric today means **two clusters**.
- **RHOAI serving gap.** `HardwareProfile` maps to device-plugin `nvidia.com/gpu`, not DRA claims — so a
  DRA-native serving path runs through hand-authored manifests until the two meet.
- **Node-pool mode exclusivity.** DynamicMIG, MPS, and time-slicing are mutually exclusive per node — sharing
  modes are a node-pool decision, not a per-pod one.
- **Several features still blocked.** Per-GPU maintenance drain, transparent classic-name requests, and
  fractional single-card sharing are alpha and not reachable on 4.22 (see §11).

## 11. Feature maturity — GA today vs feasible when Tech Preview reaches GA

This is the spine of the vision: what we can ship on GA now, and what each Tech-Preview graduation unlocks.

**Ship on GA now (default FeatureSet; DRA GA since OpenShift 4.21 / Kubernetes 1.34):**

| Capability | Status | Product impact |
|---|---|---|
| Core DRA framework (`resource.k8s.io/v1`) | GA | the whole selection/scheduling spine |
| DeviceClass + CEL, ResourceClaim/Template | GA | capability-based catalog and requests |
| `firstAvailable` prioritized list | Beta, on | flexible fallback ("prefer H100, accept any ≥ 40 GB") |
| ResourceQuota on DeviceClass | GA | per-tenant caps |
| Live ResourceSlice inventory | GA | control plane reads capacity directly |
| NVIDIA DRA driver — whole-GPU + existing-MIG allocation | GA | binds whole cards (and pre-existing MIG) |
| Kueue over DRA (`deviceClassMappings`) | GA | quota / queue / borrow / fair-share over DRA |

**Feasible when it graduates (not on the default FeatureSet today):**

| Capability | Status today | Unlocks | Timeline |
|---|---|---|---|
| DynamicMIG (`DRAPartitionableDevices`) | Tech Preview (irreversible gate) | sub-GPU made-to-order — slices carved on demand, no drain | productization tracked for OCP 4.22+; the convergence point |
| Per-GPU maintenance drain (`DRADeviceTaints`) | alpha, blocked on 4.22 | drain one GPU instead of the whole node | Beta K8s 1.36 (OCP 4.23+), GA 1.37 |
| Transparent classic-name requests (`DRAExtendedResource`) | alpha, blocked on 4.22 | `resources.requests` maps straight to DRA; classic Kueue bridge | Beta K8s 1.36 (OCP 4.23+) |
| Fractional single-card sharing (`DRAConsumableCapacity`) | alpha, blocked on 4.22 | independent tenants share one unfenced card | future |

> **The irreversibility caveat.** `TechPreviewNoUpgrade` cannot be undone and blocks all upgrades, so
> DynamicMIG cannot be piloted on a cluster you need to keep upgradeable. Prove it on a throwaway cluster;
> don't gate production on it until it ships without the irreversible flag.

```mermaid
flowchart LR
  GA["v2 - GA today<br/>whole-GPU demand fabric<br/>(CEL, flex, quota, Kueue)"] -->|"DynamicMIG reaches GA"| FULL["v2 - full<br/>sub-GPU made-to-order<br/>MIG + DRA converged"]
  FULL -->|"4.23+ / 1.36-1.37"| EXT["+ per-GPU drain<br/>+ transparent requests<br/>+ fractional sharing"]

  classDef now fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef next fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class GA now;
  class FULL,EXT next;
```

## 12. What this unlocks — and where MIG and DRA converge

- **Entitlement is available now.** Kueue (GA) accounts DRA claims through `deviceClassMappings`, so per-tenant
  budgets, queueing, borrowing, and weighted fair-share work over the DRA fabric today
  ([`Kueue-concept.md`](Kueue-concept.md)) — the answer to DRA's "not preemptible" limit is to preempt the
  *workload* at admission, before the device binds.
- **The convergence.** Today the MIG-slice product (a device-plugin cluster) and the DRA whole-GPU fabric are
  **separate clusters**. When DynamicMIG reaches GA, a single DRA cluster serves both whole GPUs and on-demand
  MIG — and the MIG and DRA product visions **merge into one demand-shaped fabric** at both granularities.
- **Then the later graduations** (per-GPU drain, transparent requests, fractional sharing) tidy the operational
  edges — maintenance without node drains, classic resource requests, and sub-slice sharing.

## 13. Success metrics

- **Fulfilment rate** — claims bound without manual intervention (vs device-plugin pre-planning)
- **Flex hit rate** — share of claims served by a `firstAvailable` fallback rather than the first choice
- **Stranded-capacity %** — idle GPU memory/compute not bindable to pending claims (target: lower than MIG static)
- **Time-to-bind** — claim submission to pod running
- **No-drain reconfigurations** — tier changes served with zero tenant disruption (DynamicMIG)
- **Isolation incidents:** target 0

## 14. Top risks & mitigations

| Risk | Mitigation |
|---|---|
| Taking the irreversible DynamicMIG gate on a cluster you must upgrade | Keep production on GA whole-GPU DRA; pilot DynamicMIG on a throwaway cluster only |
| One-way `ClusterPolicy` → `GPUCluster` migration | Treat it as a deliberate cluster-mode decision; plan a clean migration or a separate DRA cluster |
| Offering sub-GPU slices today | Serve them from the device-plugin MIG cluster (MIG vision) until DynamicMIG is GA; run the two fleets side by side |
| "Not preemptible" breaks premium SLAs | Reserved node pools + ResourceQuota, or Kueue preemption at admission |
| RHOAI serving gap (HardwareProfile ≠ DRA) | Hand-authored DRA manifests for the DRA-native path until RHOAI maps to DRA |

## 15. Open decisions (to finalize before build)

- **Launch timing** — ship GA whole-GPU DRA now, or wait for DynamicMIG GA to launch sub-GPU and whole-GPU together?
- **Interim topology** — run **two clusters** today (device-plugin MIG for sub-GPU slices + DRA for whole-GPU),
  or DRA-whole-GPU-only until convergence?
- **Catalog shape** — expose capabilities (CEL tiers + flex) to tenants, or hide them behind fixed named tiers?
- **The irreversible gate** — when, if ever, do we take `TechPreviewNoUpgrade` for DynamicMIG, given it blocks upgrades?
