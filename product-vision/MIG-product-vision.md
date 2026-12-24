# GPUaaS product vision — MIG-only v1

This is the product vision for a GPUaaS offering built on **MIG alone** — no DRA (no per-workload dynamic
carving) and no Kueue (no admission / quota / fair-share layer). It sets out the **MIG concepts** the
product rests on, then the **product vision** itself: what MIG makes possible, and where it stops.

> **One line:** Turn a fleet of MIG-capable GPU nodes (A100 / H100 / H200 / …) into a self-service menu of
> hardware-isolated GPU slices — sold in tiers, metered per slice, secure by silicon — so tenants who can't
> justify a whole GPU can still buy exactly the slice they need.

> **Grounded in:** [`MIG-concept.md`](MIG-concept.md) (the hardware model) and
> [`mig-operational-concept.md`](mig-operational-concept.md) (slice → telemetry → billing). The concepts were
> **validated on one 8×H100 node** (`ocp-h200-0`); that node is used throughout as the worked example, and
> the model generalizes to a **multi-node, mixed-GPU-class fleet** (see §3). **Personas:** Cloud Provider
> Admin, Cloud Infrastructure Admin, Tenant Admin, Tenant User.

---

# Part I — The concepts (what the product rests on)

## 1. What MIG does — slicing a MIG-capable GPU (H100 shown)

**MIG (Multi-Instance GPU)** physically partitions one GPU into **up to 7 isolated slices**. Each slice gets
its own fraction of compute (SMs), its own slice of the card's memory, and its own bandwidth path — enforced
in silicon. A slice is named `<compute>g.<memory>gb`. The **compute** fractions are the same across the
large data-center cards (`1g…7g` = 1/7…7/7 on A100 / H100 / H200 / Blackwell) — the maximum slice count equals
the GPU's compute-slice count, so the **A30 is the exception at `1g…4g` (max 4)**. The **memory** per slice
scales with the card's total (so the exact names differ by GPU class — see §3). The H100 80GB is shown here as the validated example.

```mermaid
flowchart LR
  CARD["1 x MIG-capable GPU (H100 80GB shown)<br/>7/7 compute + 80 GB"] --> MIG["MIG partition<br/>enforced in silicon"]
  MIG --> S1["1g.10gb<br/>1/7 . 10 GB"]
  MIG --> S2["2g.20gb<br/>2/7 . 20 GB"]
  MIG --> S3["3g.40gb / 4g.40gb<br/>40 GB"]
  MIG --> S4["7g.80gb<br/>whole card"]

  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef slice fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class CARD,MIG hw;
  class S1,S2,S3,S4 slice;
```

## 2. One node, many tenants — the tier layout

Worked example: one `gx3d-160x1792x8h100` node — 8 × H100, **640 GB** of GPU memory. Each card can be sliced
differently, so one node carries several tenant sizes at once (the `mixed` MIG strategy, which advertises
each profile as its own named resource, e.g. `nvidia.com/mig-1g.10gb`).

```mermaid
flowchart TB
  subgraph NODE["gx3d-160x1792x8h100 : 8 x H100, 640 GB GPU memory"]
    direction LR
    subgraph POOL_S["Small pool - card sliced x7"]
      A["1g.10gb x7<br/>7 small tenants"]
    end
    subgraph POOL_M["Medium pool - card sliced x2"]
      B["4g.40gb"]
      C["3g.40gb"]
    end
    subgraph POOL_L["Whole-card pool - no MIG"]
      D["7g.80gb<br/>1 large tenant / training"]
    end
  end

  classDef slice fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef whole fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class A,B,C slice;
  class D whole;
```

**The density/isolation lever** — on this 8×H100 node, the same 8 cards can be sold many ways (the absolute
counts are H100-80GB-specific; §3 shows how they change per GPU class):

| Packing | Sellable units on the node | Serves |
|---|---|---|
| All cards `1g.10gb` | 8 × 7 = **56** | 56 small-tier tenants (cheapest) |
| All cards `4g.40gb + 3g.40gb` | 8 × 2 = **16** | 16 medium-tier tenants |
| No MIG | **8 whole GPUs** | 8 large-tier tenants, or fewer multi-GPU jobs |
| Mixed (above) | **13 slices + 4 whole cards** | a realistic tiered fleet |

Across a fleet, total capacity is the **sum of these over every node**, and the per-node numbers vary with
node size (4- vs 8-GPU) and GPU class (§3).

## 3. MIG across GPU classes & multi-node fleets

The validated node is one 8×H100, but the product runs on a **fleet of MIG-capable GPU nodes**, and those
nodes may be different GPU classes. Three facts shape how the concepts scale.

**1. Only MIG-capable GPUs serve slices.** MIG exists on data-center GPUs — A100, A30, H100, H200, and the
Blackwell line (B200, B300, GB200, GB300). It does **not** exist on L4, L40 / L40S, T4, V100, or consumer cards. A node with a non-MIG GPU can only sell
whole GPUs (or coarse time-slices), never hardware-fenced slices — so slice SKUs live only on MIG-capable
nodes.

**2. Compute fractions are constant; memory scales with the card.** Every MIG GPU slices into the same
compute steps up to its ceiling (`1g…7g` = 1/7…7/7, max 7 — **except the A30, which is `1g…4g`, max 4**), but
the memory per slice tracks the card's total — so the same tier has a different name on each class:

| GPU class | 1g | 2g | 3g | 4g | 7g (whole) |
|---|---|---|---|---|---|
| A100 40GB | `1g.5gb` | `2g.10gb` | `3g.20gb` | `4g.20gb` | `7g.40gb` |
| A100 80GB / **H100 80GB** | `1g.10gb` | `2g.20gb` | `3g.40gb` | `4g.40gb` | `7g.80gb` |
| H200 141GB | `1g.18gb` | `2g.35gb` | `3g.71gb` | `4g.71gb` | `7g.141gb` |
| B200 180GB (Blackwell) | `1g.23gb` | `2g.45gb` | `3g.90gb` | `4g.90gb` | `7g.180gb` |

(H100 also offers `1g.20gb`; 94/96 GB H100 variants and `+me` media-engine profiles exist — confirm per card
with `nvidia-smi mig -lgip`.) So `1g.10gb` is **not** a universal "Small" — it is the H100/A100-80GB
realization of the Small tier. The **A30 is the outlier** — only 4 compute slices, so its profiles are
`1g.6gb` / `2g.12gb` / `4g.24gb` (no `3g` or `7g`; the whole card is `4g.24gb`).

**3. The fleet is organized into pools by (GPU class × geometry).** A node is pinned to one geometry (§2); a
pool is a set of same-class, same-geometry nodes. The scheduler places a slice pod on any node advertising
that exact resource name; a tenant pins to a class with the `nvidia.com/gpu.product` node label (published by
NFD/GFD). Fleet capacity is the sum across pools.

```mermaid
flowchart TB
  subgraph FLEET["GPUaaS fleet - MIG-capable nodes, grouped into pools"]
    direction LR
    subgraph P1["Pool A - H100 80GB, all-1g.10gb"]
      N1["node h100-0<br/>56 x 1g.10gb"]
      N2["node h100-1<br/>56 x 1g.10gb"]
    end
    subgraph P2["Pool B - A100 40GB, mixed"]
      N3["node a100-0<br/>1g.5gb / 3g.20gb"]
    end
    subgraph P3["Pool C - H200 141GB, whole-card"]
      N4["node h200-0<br/>8 x 7g.141gb"]
    end
  end

  classDef h100 fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef a100 fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef h200 fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class N1,N2 h100;
  class N3 a100;
  class N4 h200;
```

> **The catch, amplified (see §11 Constraints):** because each slice is a *named* resource, a tenant pinned
> to `mig-1g.10gb` won't schedule on a free A100 or H200 slice even if the H100 pool is full. MIG-only can't
> express "a small slice on whatever GPU is free" — that cross-class flexibility needs DRA (§12 roadmap).

## 4. The core guarantee — hardware isolation

Two tenants can share one physical card and still be **mutually invisible**: tenant A's slice literally
cannot address tenant B's GPU memory. The fence is the MIG memory-controller / SM partition in silicon,
not software — so there is no shared process or address space to leak across (no KV-cache / prefix-cache
bleed). This holds identically on every MIG-capable GPU and on every node in the fleet. This is the whole
security basis of the offering.

```mermaid
flowchart TB
  TA["Tenant A workload"] --> SA["slice A<br/>own memory + SMs"]
  TB["Tenant B workload"] --> SB["slice B<br/>own memory + SMs"]
  subgraph CARD["one shared MIG GPU"]
    SA
    FENCE["silicon fence<br/>A cannot address B's memory"]
    SB
    SA --- FENCE
    FENCE --- SB
  end

  classDef tenant fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef slice fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef fence fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class TA,TB tenant;
  class SA,SB slice;
  class FENCE fence;
```

## 5. From silicon to invoice — the operational lifecycle

A slice becomes a *sellable, metered* unit through a chain of components: the Cloud Infrastructure Admin sets
the geometry, **MIG Manager** repartitions the hardware, the **device plugin** makes slices schedulable, the
**scheduler** binds one to a tenant pod, and **DCGM** emits per-slice telemetry that becomes the bill.

```mermaid
flowchart LR
  ADMIN["Cloud Infrastructure Admin<br/>sets mig.config label"] --> MM["MIG Manager<br/>repartitions the hardware"]
  MM --> DP["Device plugin<br/>advertises mig-1g.10gb: N"]
  DP --> SCHED["Scheduler binds a slice<br/>to a tenant pod"]
  SCHED --> DCGM["DCGM exporter<br/>per-slice telemetry<br/>(GPU_I_PROFILE, UUID, util)"]
  DCGM --> BILL["GPU-seconds per tier<br/>tenant invoice"]

  classDef admin fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef k8s fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef out fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class ADMIN admin;
  class MM,DCGM hw;
  class DP,SCHED k8s;
  class BILL out;
```

> **The catch (see §11 Constraints):** that geometry is **static and node-level**. Changing it is a
> node-wide, destructive reslice that the operator does **not** gate on running tenants — so the layout is
> fixed per node pool, not a live tuning knob.

Across a mixed fleet, the billing key is `(tenant, node, gpu.product, profile)`, not profile alone — the same
`1g` tier on an H100 is worth more than on an A100 (more SMs, different memory), so price is per GPU class.
DCGM already labels each series by GPU, so this needs no new instrumentation.

---

# Part II — The product vision

## 6. Vision statement

Turn a fleet of MIG-capable GPU nodes into hardware-isolated, self-service slice SKUs. As a worked example,
one `gx3d-160x1792x8h100` node (8× H100, 640 GB GPU memory, ~$30–40/hr) yields **up to 56 sellable units**;
fleet capacity is the sum across all nodes, and the per-node count varies by GPU class and geometry. Tenants
self-serve a tier from the RHOAI dashboard; we bill the GPU-seconds they consume.

## 7. What we're selling — the cost-tier catalog

Tiers are defined **abstractly by compute fraction** and realized as a GPU-class-specific profile. The
Kubernetes resource name encodes the per-card memory, so a tenant SKU = a tier **on a chosen GPU class**:

| Tier | Compute | Memory by card (A100-40 / A100-80·H100-80 / H200-141) | Target workload |
|---|---|---|---|
| **Sandbox / Small** | 1g (1/7) | 5 / 10 / 18 GB | dev/test, tiny models (I0 entry unit) |
| **Standard / Medium** | 2g (2/7) | 10 / 20 / 35 GB | mid-size inference |
| **Large** | 3g (3/7) | 20 / 40 / 71 GB | larger models |
| **Compute-Large** | 4g (4/7) | 20 / 40 / 71 GB | compute-bound (more SMs, same memory as Large) |
| **Whole-card** | 7g (7/7) / no-MIG | 40 / 80 / 141 GB | large models, or whole cards for 70B+ training |

So "Small" is `mig-1g.5gb` on an A100-40GB, `mig-1g.10gb` on an A100-80GB or H100-80GB, and `mig-1g.18gb` on
an H200 — same tier, different resource name and price per class (§3).

## 8. Personas & operating model (4 roles)

Two provider-side roles run GPUaaS, and MIG draws a hard line between them. The **Cloud Infrastructure Admin**
owns the hardware: the GPU fleet, the enablement stack (NFD, GPU Operator, driver, device plugin, DCGM), and
the **MIG partitioning itself** — setting a node's geometry and carrying the one genuinely risky operation, the
node-wide reslice. The **Cloud Provider Admin** owns the product: the slice-tier catalog (HardwareProfiles),
per-tenant quotas, and the rating / billing pipeline that turns the Infra Admin's telemetry into invoices. The
seam between them is the MIG constraint made visible: because geometry is static and node-level, the catalog is
**bounded by the geometry the Infrastructure Admin has provisioned** — adding or changing a tier mix means the
Provider Admin **requests a reslice**, a scheduled, disruptive operation, not a self-service catalog edit.
(DRA / DynamicMIG collapses this handoff — §12.)

```mermaid
flowchart TB
  subgraph INFRA["Cloud Infrastructure Admin - owns the hardware"]
    direction LR
    I1["GPU nodes +<br/>enablement stack"]
    I2["MIG partitioning<br/>+ node geometry"]
    I3["Node pools by<br/>class x geometry"]
    I4["DCGM telemetry<br/>(the raw signal)"]
  end
  subgraph PROV["Cloud Provider Admin - owns the product"]
    direction LR
    P1["HardwareProfile<br/>tier catalog"]
    P2["Per-tenant<br/>ResourceQuota"]
    P3["Rating + billing"]
  end
  subgraph TADM["Tenant Admin - one org only"]
    direction LR
    T1["Org users & RBAC"]
    T2["Sub-allocate<br/>org quota"]
  end
  subgraph TUSR["Tenant User - own workloads"]
    direction LR
    U1["Pick a tier<br/>in RHOAI"]
    U2["Run & manage<br/>workloads"]
  end
  INFRA -->|"publishes geometry + capacity"| PROV
  PROV -->|"publishes tiers + quota"| TADM
  TADM -->|"grants self-service"| TUSR

  classDef infra fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef tadm fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef tusr fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class I1,I2,I3,I4 infra;
  class P1,P2,P3 prov;
  class T1,T2 tadm;
  class U1,U2 tusr;
```

## 9. The value chain — provision to invoice

Five product stages, and who owns each:

```mermaid
flowchart LR
  V1["1. Provision<br/>fixed geometry per pool"] --> V2["2. Publish<br/>HardwareProfile tiers"]
  V2 --> V3["3. Entitle<br/>ResourceQuota per tenant"]
  V3 --> V4["4. Consume<br/>self-service tier"]
  V4 --> V5["5. Meter<br/>GPU-seconds, invoice"]

  classDef infra fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef both fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef user fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class V1 infra;
  class V2,V5 prov;
  class V3 both;
  class V4 user;
```

The Cloud Infrastructure Admin owns stage 1 (provisions the fixed geometry per pool); the Cloud Provider Admin
owns stages 2 and 5 (publishes the catalog, and rates the telemetry the Infra Admin emits into invoices);
entitlement (3) is shared with the Tenant Admin (who sub-allocates the org's quota); the Tenant User drives
stage 4.

## 10. Advantages of a MIG-only solution

- **Hardware-enforced isolation.** One tenant *literally cannot address* another's GPU
  memory (§4). No KV-cache / prefix leakage. Strong multi-tenant security story out of the box.
- **Density economics.** On the 8×H100 example, up to **56 units from one node** (vs 8 whole GPUs) → monetize
  small / dev / test tenants and dramatically lower price-per-tenant. This is the core business case; it
  scales across the fleet.
- **Scales across a fleet.** Density adds up over every MIG-capable node; organizing nodes into pools by GPU
  class and geometry also spreads tenants across fault domains and eases fragmentation (more placement bins).
- **Predictable QoS, no noisy neighbor.** Each slice is a dedicated spatial partition → deterministic
  performance → clean SLAs.
- **Mature and low-risk.** MIG + GPU Operator are **GA** across A100 / H100 / H200 — no tech-preview gates,
  no irreversible feature flags. Already validated on our cluster (two-tenant isolation test passed).
- **Metering signal is built in.** Per-slice DCGM telemetry is the billing foundation — it exists today, no
  new instrumentation (§5). *(The signal is GA; the billing pipeline itself is a custom integration — see §13.)*
- **Self-service + standard Kubernetes.** HardwareProfiles give a dashboard menu; slices are ordinary
  extended resources, so ResourceQuota, namespaces, RBAC, and the scheduler all "just work."
- **Clean SKU story.** Compute fractions (1g … 7g) map naturally to small / medium / large tiers — easy to
  price and explain, once realized per GPU class (§7).

## 11. Constraints of a MIG-only solution

- **Geometry is static and node-level.** Slice layout is fixed at provisioning. **Re-slicing is node-wide
  and destructive** — the operator does *not* evict running tenants, so a live reslice leaves dangling GPU
  handles and breaks real CUDA workloads. → Geometry must be **pinned per node pool**; capacity planning is
  up-front, not elastic.
- **Only MIG-capable GPUs serve slices.** A100 / A30 / H100 / H200 / Blackwell (B200 / B300 / GB200 / GB300)
  can; L4 / L40S / T4 / V100 / consumer cannot. Non-MIG nodes in the fleet are whole-GPU or time-slice only — no slice SKUs on them.
- **Catalog is per-GPU-class and coarse.** There is no universal slice name — `1g` means 5 / 10 / 18 GB on
  A100-40 / H100-80 / H200-141. Memory comes in fixed steps only; **max 7 slices/card (4 on the A30)**.
  Arbitrary sizes can't be sold.
- **Stranded capacity / fragmentation.** A pool sliced `all-1g.10gb` can't serve a Large request without a
  disruptive reslice. A workload pinned to `mig-1g.10gb` stays **Pending even if `2g.20gb` slices — or free
  A100 / H200 slices — sit idle** (no cross-size *or cross-class* substitution without DRA).
- **No entitlement layer.** Without Kueue, the GPU layer does **not** do quotas-with-queueing, priorities,
  fair-share, borrowing idle capacity, or preemption. Our only lever is ResourceQuota (a hard count) →
  over-quota pods just go **Pending, never queued**; no burst, no gold/silver/bronze, no reclaim.
- **No oversubscription within a slice.** A slice is a dedicated partition — we can't overbook one slice
  across many low-use tenants, so intra-slice utilization depends entirely on the single tenant holding it.
- **Not for big / multi-GPU jobs.** Slices can't span cards; whole cards combine over NVLink **only within a
  node**. Cross-node multi-GPU (70B+ training across machines) needs RoCE/RDMA + the Network Operator, which
  this prototype deliberately dropped — so it's out of scope here.
- **Operational burden + a cross-role handoff.** Custom layouts require custom ConfigMap → MIG-Manager restart
  → the 30–60s propagation gotcha → cordon/evict discipline — multiplied across pools and GPU classes, all
  owned by the **Cloud Infrastructure Admin**. And because the catalog is bounded by that geometry, every tier
  change the **Cloud Provider Admin** wants is a request for a disruptive reslice by the Infra Admin — a
  scheduled cross-role handoff, not a self-service edit.
- **Isolation ceiling.** MIG gives **slice-level** isolation on a **shared host** (shared CPU, PCIe, NVLink
  fabric, driver). It is an I0/I1-grade guarantee — not dedicated-node or confidential-compute. Higher
  grades need separate mechanisms.

## 12. What v1 defers — the roadmap seam

These are not failures of MIG; they are the seams where the next layers plug in.

```mermaid
flowchart TB
  subgraph NOW["v1 - MIG only (GA, today)"]
    direction LR
    M1["Hardware isolation"]
    M2["Static tier catalog"]
    M3["ResourceQuota<br/>(hard counts)"]
  end
  subgraph NEXT["Roadmap - next layers"]
    direction LR
    D1["DRA / DynamicMIG<br/>elastic + cross-class selection"]
    K1["Kueue<br/>quota + queue + fair-share + borrow"]
  end
  NOW -->|"adds elasticity"| D1
  NOW -->|"adds entitlement"| K1

  classDef now fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef next fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class M1,M2,M3 now;
  class D1,K1 next;
```

| Deferred capability | Why MIG-only can't | Future layer |
|---|---|---|
| Elastic, per-workload carving | geometry is static / node-level | **DRA / DynamicMIG** |
| "Any GPU ≥ X memory" / cross-class selection | slice is a fixed named resource | **DRA** (CEL attribute selection) |
| Quotas-with-queue, priority, fair-share, borrow | no admission layer | **Kueue** |
| Burst / overcommit | hard slice counts only | Kueue + DRA |

## 13. Feature maturity / GA status

Nothing in the MIG-only v1 as scoped requires a non-GA feature — with two caveats (below).

**GA on our stack (OCP 4.22, GPU Operator v26.7.3, RHOAI 3.5.4), across A100 / H100 / H200:**

| Capability | Status | Note |
|---|---|---|
| MIG hardware partitioning (static slices) | GA | NVIDIA hardware feature (A100 / A30 / H100 / H200 / Blackwell B200–GB300); max 7 slices/card, 4 on the A30 |
| GPU Operator MIG stack — MIG Manager, `mixed`/`single`, device plugin, custom ConfigMap layouts | GA | v26.7.3 |
| Hardware isolation between slices | GA | enforced in silicon |
| Per-slice DCGM telemetry | GA | the raw billing signal (labeled per GPU) |
| ResourceQuota on slice resources | GA | core Kubernetes |
| RHOAI HardwareProfiles (`infrastructure.opendatahub.io/v1`) | GA since RHOAI 3.0 | Tech Preview in 2.x; GA for us on 3.5.4 |

**Not GA (and how much it matters):**

- **Elastic / per-workload reslicing and cross-class selection — DRA + DynamicMIG → Tech Preview.** The only
  genuine GA gap; sits behind the irreversible `TechPreviewNoUpgrade` gate. The vision defers it correctly
  (out of v1). We cannot offer elastic carving — or "a small slice on any free GPU" — on GA terms today.
- **The metering → invoice pipeline → not a GA product (a custom build).** The telemetry source (DCGM) is
  GA, but there is no turnkey GPU-chargeback product; the DCGM → OTel → tenant-ledger join is our
  integration, and the OTel/COO components have mixed support levels and are not yet deployed. The signal
  is built in; the billing system is ours to build.

> **Scoping note:** the entitlement layer parked under "roadmap" — **Kueue — is itself GA** (Red Hat
> build of Kueue, GA on OCP 4.18+; we run v1.5.1). Per-tenant quota/queue/fair-share is therefore **not
> blocked by GA status**; deferring it was a scope choice. Only DRA elasticity is truly pre-GA, so real
> budgeting can be pulled into v1 on fully GA terms if desired.

## 14. Success metrics (v1)

- **Density:** avg sellable slices per node and **per GPU class** (vs the whole-GPU baseline)
- **Revenue per node** vs whole-GPU leasing
- **Utilization per slice** (DCGM `PROF_*` ratios) and **stranded-capacity %**
- **Time-to-provision** a new tenant (self-service)
- **Isolation incidents:** target **0**
- **Reslice disruption events:** target **0** on shared live pools

## 15. Top risks & mitigations

| Risk | Mitigation |
|---|---|
| Wrong tier mix → stranded capacity | Data-driven geometry per pool; accept as a known v1 limit; revisit on demand signal |
| Reslice breaks running tenants | The Infra Admin never reslices shared live nodes; maintenance windows + cordon/evict first; reserved tenants get fixed-geometry nodes |
| Catalog change blocked on an infra reslice | Schedule geometry changes with the Infra Admin ahead of demand; name DRA / DynamicMIG as the fix that removes the Infra↔Provider handoff |
| No spend control / noisy quota | ResourceQuota per namespace as interim; name Kueue as the fix |
| Large-model tenants unserved | Carve a dedicated Whole-card / no-MIG pool |
| Mixed-fleet catalog sprawl | Define tiers abstractly (1g … 7g); generate per-class HardwareProfiles + quotas from one template |

## 16. Open decisions (to finalize before build)

- **GPU classes at launch** — which to support (A100 40/80, H100 80, H200 141, …), and do we expose the class
  to tenants or hide it behind an abstract tier?
- **Tier model** — abstract tiers (Small / Medium / Large) mapped per class, or explicit per-chip SKUs?
- **Tier count for v1** — launch all 5 tiers, or a lean 3 (Small / Medium / Whole-card) to limit fragmentation?
- **Whole-card / training** — in scope for this product, or explicitly out (slices only)?
- **Entitlement honesty** — position ResourceQuota as the v1 stand-in and openly name Kueue as the roadmap,
  or have v1 claim no multi-tenant budgeting at all?
- **Isolation grades** — map SKUs onto the I0–I4 grades explicitly, or keep grades out of this doc?
- **Role split** — keep MIG partitioning with the **Cloud Infrastructure Admin** (the infra act, OSAC-canonical)
  and the catalog with the **Cloud Provider Admin**, or fold both into the Provider Admin for operational
  simplicity on a small deployment?
