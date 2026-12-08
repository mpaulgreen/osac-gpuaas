# GPUaaS product vision v3 — Kueue (entitlement)

This is **v3** of the GPUaaS product vision, continuing **v1 ([MIG](MIG-product-vision.md))** and **v2
([DRA](DRA-product-vision.md))**. MIG fences the silicon; DRA selects the device. Neither answers the two
questions a multi-tenant business actually runs on: *is this tenant allowed more GPU right now?* and *what
happens to the overflow?* Kueue is that **entitlement** layer — per-tenant budgets, queueing when over budget,
borrowing idle capacity, reclaiming it back, and weighted fair-sharing of a contested pool. It is installed
**once** and governs GPUs whichever way they reach a pod; only the quota **unit** changes.

> **One line:** **MIG fences, DRA selects, Kueue decides.** v1 sold hardware-isolated slices and v2 made the
> fabric demand-shaped; v3 puts a budget, a queue, and a fair-share policy in front of both — so a shared fleet
> can be sold to many tenants with real guarantees, not first-come-first-served.

> **Two backing worlds, one install.** This doc has the two sections you need to see: **Kueue over MIG** (the
> v1 device-plugin world) and **Kueue over DRA** (the v2 world). The line that divides what we can bill runs
> through maturity: budgets by **device count** are **GA** over both worlds today; **memory-granular** MIG
> entitlement rides **Tech Preview** DynamicMIG. That GA-vs-Tech-Preview split is called out in both sections
> and gathered in §11.

> **Grounded in:** [`Kueue-concept.md`](Kueue-concept.md) (the entitlement model),
> [`../kueue/poc.md`](../kueue/poc.md) (Tracks A/B/C, validated live on `ocp-h200-0`), and
> [`../kueue/deploy.md`](../kueue/deploy.md) (install + RHOAI wiring, Red Hat build of Kueue v1.5.1).
> **Personas:** Cloud Provider Admin, Tenant Admin, Tenant User.

---

# Part I — The concepts (what the product rests on)

## 1. What Kueue adds — entitlement above isolation and selection

By the time a GPU workload reaches the node, MIG has fenced the silicon and DRA has placed the pod on the exact
device it asked for. Two questions remain, and **neither MIG nor DRA answers them**: whether this tenant is
allowed more GPU right now, and what happens to the work that doesn't fit. Without an entitlement layer, whoever
submits first wins until the fleet is full, and the overflow is a bare `Pending` pod with no queue, no fairness,
and no reason a tenant can act on.

DRA makes this sharper: **DRA devices are not preemptible** — a high-priority tenant needing a busy GPU
**waits**, it never evicts a low-priority holder. So priority alone guarantees nothing. Kueue closes the gap by
working **above** device binding: it wraps each submitted Job in a **`Workload`** and holds it **suspended**
until the tenant's budget allows it. Arbitration, preemption, and fairness happen at the **admission** layer,
*before* a device is ever bound — Kueue preempts the **workload**, not the (non-preemptible) device.

**Six objects and one rule:**

| Object | Who writes it | What it is |
|---|---|---|
| **ResourceFlavor** | Provider Admin | a named *kind of capacity* a quota maps onto (device-plugin flavors select nodes by label; DRA flavors are empty) |
| **ClusterQueue** | Provider Admin | the **budget** — `nominalQuota` per resource, a `namespaceSelector` (who may use it), optional `cohortName` + `fairSharing.weight`. **This is the tenant GPU budget.** |
| **LocalQueue** | Admin / tenant | the per-namespace **submission handle** pointing at one ClusterQueue. Tenants only ever name their LocalQueue |
| **Workload** | Kueue (auto) | the wrapper Kueue creates for each gated Job; carries the computed request and the admission conditions |
| **Cohort** | Provider Admin | a lend/borrow group — ClusterQueues sharing a `cohortName` lend and borrow idle quota |
| **WorkloadPriorityClass** | Provider Admin | a tenant **tier** (a priority value) for queue ordering and preemption |

**The one rule — admission by suspension.** A Job carrying `kueue.x-k8s.io/queue-name: <lq>` in a namespace
labelled `kueue.openshift.io/managed=true` is intercepted by the Kueue webhook and created **suspended**. Kueue
makes a `Workload` and flips `suspend: false` only once the LocalQueue → ClusterQueue has free quota. Over
budget, the Workload stays `QuotaReserved=False (Pending)` with a precise, actionable reason, e.g. `insufficient
unused quota for nvidia.com/gpu in flavor gpu-h100, 2 more needed`.

> **The namespace label is a hard gate.** Without `kueue.openshift.io/managed=true`, the webhook never
> intercepts the Job — it schedules straight to the node, bypassing all quota. This is the Provider Admin's
> responsibility (§7, §10).

```mermaid
flowchart TB
  TENANT["Tenant: submit Job<br/>label queue-name = team-a-lq"] -->|"webhook intercepts"| WL["Workload created<br/>suspend = true"]
  WL --> CHECK{"LocalQueue to ClusterQueue<br/>has free quota?"}
  LQ["LocalQueue (team-a-lq)"] --> CHECK
  CQ["ClusterQueue (team-a budget)<br/>nominalQuota via ResourceFlavor"] --> CHECK
  CHECK -->|"yes"| ADMIT["Admitted: suspend = false<br/>pod schedules + device binds"]
  CHECK -->|"no"| QUEUE["Queued: QuotaReserved = false<br/>precise reason, waits"]
  QUEUE -. "capacity frees (release / borrow / preempt)" .-> CHECK

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class TENANT,WL ten;
  class LQ,CQ ctrl;
  class CHECK,ADMIT,QUEUE sch;
```

Admission drains automatically: when an admitted Workload finishes (or is preempted, or a borrow frees up), the
freed quota re-triggers the check and the head-of-queue Workload admits — the admit → queue → drain cycle
validated in [`../kueue/poc.md`](../kueue/poc.md) A1–A3.

## 2. The multi-tenant primitives — budgets that flex

A single budget is only the floor. Kueue's multi-tenant value is in how budgets **share, reclaim, and
arbitrate**. All four primitives are **GA** and were validated live in Track A.

| Primitive | Mechanism | What it buys | Validated |
|---|---|---|---|
| **Cohort borrowing** | ClusterQueues share a `cohortName`; `borrowingLimit` caps the overage | a tenant bursts into another's **idle** quota | A6 — team-a (nominal 4) ran a 6-GPU job, `borrowed=2` |
| **Reclaim** | `preemption.reclaimWithinCohort: Any` | the lender gets its **guaranteed** quota back by evicting the borrower, regardless of priority | A7 — team-b's claim preempted team-a (`InCohortReclamation`) |
| **Weighted fair sharing** | operator `preemptionPolicy: FairSharing` + per-CQ `fairSharing.weight` | a **contested** pool splits by weight, not first-come | A8 — 3:1 weights converged to **6:2 GPUs** |
| **Tenant tiers** | `WorkloadPriorityClass` | higher-tier workloads admit first and preempt lower within a queue | A4 — high-prio admitted, low-prio stayed Pending |

> **The lever that makes guarantees real.** Nominal quota is a *floor*, `borrowingLimit` is a *ceiling* for
> bursting, and `reclaimWithinCohort: Any` is the enforcement that snaps a tenant back to its floor when the
> idle capacity it lent is needed again. Two tenants each nominal-4 on an 8-GPU node can each burst to 8 while
> the other is idle, yet neither can be starved below 4.

Two preemption axes, kept straight: **`reclaimWithinCohort`** acts *across* the cohort (a ClusterQueue taking
its nominal quota back from borrowers), while **`withinClusterQueue`** acts *inside* one ClusterQueue (whether a
pending workload may bump an admitted one of the **same** tenant).

## 3. One install, mode-agnostic — the quota unit is what changes

The crux of the product: **Kueue is installed once and is GPU-mode-agnostic.** The
ClusterQueue/LocalQueue/admission machinery is identical across the ways a GPU reaches a pod; only what the
quota *counts* changes. That single fact is why one entitlement layer covers both the v1 (MIG) and v2 (DRA)
worlds, and it is the spine of the two product sections (§5, §6).

```mermaid
flowchart TB
  subgraph K["One Kueue install (GPU-mode-agnostic)"]
    CQ["ClusterQueue / LocalQueue<br/>admission by suspension"]
  end
  CQ --> U1["Unit 1: device count<br/>nvidia.com/gpu<br/>device-plugin MIG (v1)"]
  CQ --> U2["Unit 2: device count (mapped)<br/>deviceClassMappings<br/>whole-GPU DRA (v2)"]
  CQ --> U3["Unit 3: memory counter<br/>gpu-memory (Gi)<br/>DynamicMIG DRA (v2)"]

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef ga fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef tp fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class CQ ctrl;
  class U1,U2 ga;
  class U3 tp;
```

**How it ships on OpenShift.** Kueue is **not** embedded in RHOAI. It is the standalone **Red Hat build of
Kueue** operator (`openshift-kueue-operator`, v1.5.1); RHOAI's `rhods-operator` is a meta-operator that
*delegates* to it via the DSC component `kueue=Unmanaged` (which yields `KueueReady=True`). Embedded Kueue was
**removed in RHOAI 3.0** — setting the component to `Managed` is rejected at runtime — and **cert-manager is a
hard prerequisite** for the admission webhooks (full mechanics in [`../kueue/deploy.md`](../kueue/deploy.md)).

---

# Part II — The product vision

## 4. Vision statement

Sell **entitlement** on a shared GPU fleet: every tenant gets a budget, every over-budget workload gets a queue
with a reason (not a silent `Pending`), idle capacity is borrowable and reclaimable, guaranteed floors are real,
and contested capacity splits by weighted tier — all from **one install** that sits above whichever GPU backend
the fleet runs. Ship the **device-count** budget over both the MIG (v1) and whole-GPU DRA (v2) worlds on **GA**
today; extend to **memory-granular** MIG budgets when DynamicMIG reaches GA, at which point v1, v2, and v3 are a
single control plane.

## 5. Section A — Kueue over MIG (the v1 device-plugin world)

On the v1 product, GPUs reach pods as **device-plugin counts**: a tenant asks for `nvidia.com/gpu: 1` or, in the
`mixed` MIG strategy, for a named slice resource such as `nvidia.com/mig-1g.10gb: 1`. Kueue budgets those counts
directly — the `ClusterQueue` holds a `nominalQuota` of the named resource, and the Workload charges the pod's
`resources.requests`.

**What this adds over MIG-only v1.** v1 alone had just `ResourceQuota` — a hard count that sends an over-quota
pod to `Pending`, never queued: no burst, no gold/silver/bronze, no reclaim (v1 §11). Dropping Kueue in front
turns that hard cap into a real entitlement model: budgets **with** queueing and precise reasons, cohort
**borrowing** of idle slices, **reclaim** to a guaranteed floor, weighted **fair-share**, and priority **tiers**
— the Track A primitives (§2), unchanged, over the device-plugin fleet.

```mermaid
flowchart TB
  TEN["Tenant Job<br/>requests nvidia.com/mig-1g.10gb: 1"] --> LQ["LocalQueue"]
  LQ --> CQ["ClusterQueue<br/>nominalQuota: nvidia.com/mig-1g.10gb: N<br/>flavor selects node by gpu.product label"]
  CQ --> ADM["Admit when count fits;<br/>else queue / borrow / reclaim / fair-share"]
  ADM --> DP["Device plugin binds the named slice"]
  DP --> ISO["MIG hardware-fenced slice"]

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class TEN ten;
  class LQ,CQ ctrl;
  class ADM,DP sch;
  class ISO hw;
```

**Maturity: GA.** Every piece of this section is GA and was validated in Track A on the Red Hat build of Kueue
v1.5.1 — the core objects, `nvidia.com/gpu` quota, borrowing, reclaim, priority, and fair-sharing.

> **The one caveat.** Device-count quota cannot tell slice **sizes** apart within a single budget — a `1g.10gb`
> and a `7g.80gb` each count as "1" of their respective named resources. To price tiers differently you budget
> **per named profile resource** (a line per `mig-<profile>` in the ClusterQueue), not one generic GPU count.
> Billing proportional to *silicon* within one budget is what the DRA counter unit adds (§6).

## 6. Section B — Kueue over DRA (the v2 world)

On the v2 product, GPUs reach pods as **DRA claims**, and Kueue accounts them through `deviceClassMappings` in
the operator config — no change to the ClusterQueue/LocalQueue machinery. There are two quota units here, and
the maturity line runs between them.

**(i) Whole-GPU DRA — device count, GA/shipped.** A tenant's `ResourceClaimTemplate` asks for `count: N` from a
DeviceClass; a `deviceClassMapping` ties that class to a Kueue resource (`nvidia.com/gpu`, mapped from the
`gpu.nvidia.com` driver), and the ClusterQueue budgets the **count**. This is GA (Kueue 0.19+ / RHBoK 1.4+) and
was validated in Track B.

**(ii) DynamicMIG — memory counter, the capability leap.** Device count cannot express MIG: a `1g.10gb` slice
and a whole H100 would each charge "1 device." **Counter-based** quota charges the **real GPU memory** the
claim's slices draw, via `sources: Counter` over the driver's `consumesCounters`. Validated headline (Track C):

> On one `gpu-memory` budget, a **`1g.10gb` slice charged 9984Mi** while a **whole H100 charged 81152Mi** — ~8×,
> proportional to silicon, both billed to the same budget (`2g.20gb` = 20096Mi). Admit → queue → drain worked
> exactly as in Track A, but denominated in GPU memory.

That is memory-granular entitlement: one budget that prices every slice size correctly, so a tenant's "40 GB of
H100" means the same whether they take it as four `1g` slices or part of a whole card.

```mermaid
flowchart TB
  subgraph GA["Whole-GPU DRA (GA / shipped)"]
    T1["Tenant claim: count: 1<br/>DeviceClass = Hopper GPU"] --> CQ1["ClusterQueue<br/>nominalQuota: nvidia.com/gpu: N<br/>(deviceClassMappings)"]
  end
  subgraph TP["DynamicMIG (Tech Preview gate)"]
    T2["Tenant claim: profile == 1g.10gb"] --> CQ2["ClusterQueue<br/>nominalQuota: gpu-memory: X Gi<br/>(sources: Counter)"]
    CQ2 --> NOTE["1g.10gb charges 9984Mi<br/>whole H100 charges 81152Mi"]
  end

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ga fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef tp fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class T1,T2 ten;
  class CQ1 ga;
  class CQ2,NOTE tp;
```

**Maturity split, inside this section:**

- **Whole-GPU DRA quota — GA/shipped.** Ship it now; it needs no feature gate.
- **DynamicMIG memory-counter quota — Tech Preview.** The counter *mode* is Beta and default-on in Kueue, but
  it only does useful work with **DynamicMIG** (`DRAPartitionableDevices`), which rides the **irreversible
  `TechPreviewNoUpgrade`** gate. So memory-granular MIG entitlement is a Tech-Preview capability today.
- **Cosmetic caveat.** With the gate on and charging correct, the Kueue config still reports `Degraded=True
  (MissingDependencies: DRAPartitionableDevices)` — the operator self-check doesn't detect OpenShift's bundled
  gate — and that propagates to RHOAI `KueueReady=False`. It is cosmetic: `Available=True`, the ClusterQueue is
  `Active`, charging is correct (Track C).

> **Not to be conflated.** Kueue accounting DRA claims **today** via `deviceClassMappings` (Tracks B and C) is a
> *different* path from `DRAExtendedResource` — the "classic-name bridge" that lets a plain `resources.requests:
> nvidia.com/gpu` transparently consume a DRA device. The bridge is Beta in K8s 1.36 / OCP 4.23+; the mappings
> work now. Only the bridge is blocked.

## 7. Personas & operating model (3 roles)

Kueue concentrates the entitlement controls in the **Cloud Provider Admin**, who owns the Kueue install and the
budget objects; the Tenant Admin and Tenant User interact only through a LocalQueue and a label.

```mermaid
flowchart TB
  subgraph PROV["Cloud Provider Admin - owns install + budgets + meter"]
    direction LR
    P1["Kueue operator<br/>+ cert-manager + RHOAI DSC"]
    P2["ClusterQueues + Cohorts<br/>ResourceFlavors"]
    P3["WorkloadPriorityClass<br/>gold / silver / bronze"]
    P4["managed=true namespaces<br/>+ DCGM -> billing"]
  end
  subgraph TADM["Tenant Admin - one org only"]
    direction LR
    T1["LocalQueues<br/>sub-allocate org budget"]
    T2["Org users & RBAC"]
  end
  subgraph TUSR["Tenant User - own workloads"]
    direction LR
    U1["Submit Job<br/>queue-name label"]
    U2["Run & manage<br/>workloads"]
  end
  PROV -->|"publishes budgets + tiers"| TADM
  TADM -->|"grants self-service"| TUSR

  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef tadm fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef tusr fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class P1,P2,P3,P4 prov;
  class T1,T2 tadm;
  class U1,U2 tusr;
```

The managed-namespace hard gate (§1) is the Provider Admin's responsibility: a tenant namespace missing
`kueue.openshift.io/managed=true` silently bypasses every budget. Tenants never see a ClusterQueue; they name a
LocalQueue and attach a label.

## 8. The value chain — install to audit

```mermaid
flowchart LR
  V1["1. Install once<br/>operator + cert-manager + RHOAI DSC"] --> V2["2. Define budgets<br/>ClusterQueues, cohorts, flavors, tiers"]
  V2 --> V3["3. Publish<br/>LocalQueues per tenant"]
  V3 --> V4["4. Consume<br/>submit gated Jobs"]
  V4 --> V5["5. Meter & audit<br/>Workload conditions + CQ usage"]

  classDef prov fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef both fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef user fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class V1,V2,V5 prov;
  class V3 both;
  class V4 user;
```

Provider Admin owns stages 1, 2, 5; publishing LocalQueues (3) is shared with the Tenant Admin; the Tenant User
drives stage 4 by submitting a labelled Job. Entitlement audit is built in — `Workload` conditions
(`QuotaReserved`, `Admitted`) and `ClusterQueue` usage are the record of who was granted what, when.

## 9. Advantages of the entitlement layer

- **Does what the GPU layer can't.** Per-tenant budgets, queueing, borrowing, reclaim, weighted fair-share, and
  tiers — none of which MIG or DRA provide on their own. **GA** over the device-plugin and whole-GPU DRA worlds.
- **Resolves DRA's "not preemptible" limit.** Kueue preempts the **Workload at admission**, before a device
  binds — so guaranteed floors, tiers, and weighted splits become real even though the device itself can't be
  evicted. **GA**.
- **One install, every backend.** The same machinery covers device-plugin counts, whole-GPU DRA counts, and
  DynamicMIG memory counters — the fleet's GPU mode can change underneath without re-teaching the budget layer.
- **Proportional, memory-granular billing.** Over DynamicMIG, a budget prices every slice size by real silicon
  (9984Mi vs 81152Mi) instead of a flat per-device count. **Tech Preview** (needs DynamicMIG).
- **Actionable back-pressure.** Over-budget work queues with a precise reason, not a silent `Pending` — a
  signal tenants and automation can act on. **GA**.
- **Isolation and selection unchanged.** Kueue adds nothing to, and takes nothing from, the MIG fence or the
  DRA selection beneath it; it only meters access.

## 10. Constraints of the entitlement layer

- **The managed-namespace hard gate.** A tenant namespace without `kueue.openshift.io/managed=true` bypasses all
  quota — budgets are only as good as the labelling discipline (enforce via policy; §14).
- **A ClusterQueue must cover every resource its pods request.** A GPU-only `coveredResources` fails admission
  with `resource memory unavailable`, because the holder pod also requests cpu/memory. Budget cpu/memory
  alongside the GPU or `gpu-memory` resource.
- **Memory-granular MIG entitlement needs Tech-Preview DynamicMIG.** It rides the irreversible
  `TechPreviewNoUpgrade` gate and carries the cosmetic `Degraded=True` / `KueueReady=False` self-check
  false-negative. Device-count budgets have neither issue.
- **Shared cohorts are not Red Hat-supported in RHOAI.** The operator implements cross-tenant cohort borrowing,
  but it is a *capability* demo here, not a supported configuration.
- **Policy incompatibilities.** `borrowWithinCohort` is incompatible with fair sharing; the old `cohort` field
  is rejected on v1beta2 (use `cohortName`); and fair-sharing needs **per-CQ `reclaimWithinCohort`** to
  converge — the global `FairSharing` flag alone does not.
- **The classic-name bridge is still Beta.** `DRAExtendedResource` (transparent `resources.requests` ↔ DRA) is
  Beta in K8s 1.36 / OCP 4.23+ — not available on this 4.22 cluster. Until then, DRA budgeting goes through
  `deviceClassMappings` + ResourceClaimTemplates.

## 11. Feature maturity — GA today vs Tech Preview / future

The central section: what we can ship on GA now, and what each graduation unlocks. Validated with the Red Hat
build of Kueue v1.5.1 on OCP 4.22.22 / K8s 1.35.9.

**Ship on GA now (RHBoK Kueue is GA on OCP 4.18+):**

| Capability | Status | Product impact |
|---|---|---|
| `ClusterQueue` / `LocalQueue` / `ResourceFlavor` + `nvidia.com/gpu` quota | GA | the per-tenant budget and submission spine |
| Admission by suspension (queueing + precise reasons) | GA | actionable back-pressure instead of silent Pending |
| Cohort borrowing, reclaim, `WorkloadPriorityClass` | GA | burst into idle capacity; guaranteed floors; tenant tiers |
| Weighted fair sharing (`FairSharing` + `fairSharing.weight`) | GA | contested pool split by weight (gold/silver/bronze) |
| Whole-GPU DRA quota (`deviceClassMappings` + ResourceClaimTemplate) | GA / shipped | budget the v2 whole-GPU fabric (Kueue 0.19+ / RHBoK 1.4+) |

**Feasible when it graduates (not on the default FeatureSet today):**

| Capability | Status today | Unlocks | Timeline |
|---|---|---|---|
| MIG memory-counter quota (`sources: Counter` over DynamicMIG) | counter mode Beta/default-on, **but gated by Tech-Preview DynamicMIG** | memory-granular MIG budgets — one budget prices every slice size | with DynamicMIG GA; the convergence point |
| Classic-name bridge (`DRAExtendedResource`) | alpha, blocked on 4.22 | plain `resources.requests: nvidia.com/gpu` consumes a DRA device transparently | Beta K8s 1.36 (OCP 4.23+) |

> **The irreversibility caveat.** Memory-granular MIG entitlement depends on DynamicMIG, which depends on
> `TechPreviewNoUpgrade` — a gate that cannot be undone and blocks all cluster upgrades. Keep production
> entitlement on GA device-count / whole-GPU DRA budgets; prove memory-counter quota on a throwaway cluster
> until DynamicMIG ships without the irreversible flag.

```mermaid
flowchart LR
  GA["v3 - GA today<br/>device-count budgets over<br/>MIG (v1) + whole-GPU DRA (v2)<br/>queue / borrow / reclaim / fair-share"] -->|"DynamicMIG reaches GA"| FULL["v3 - full<br/>memory-granular MIG budgets<br/>one budget prices every slice size"]
  FULL -->|"4.23+ / 1.36"| EXT["+ classic-name bridge<br/>transparent resources.requests"]

  classDef now fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef next fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class GA now;
  class FULL,EXT next;
```

## 12. What this completes — the three-layer synthesis

The three product visions compose into one GPUaaS control plane. Each answers a different question:

| | **MIG (v1)** | **DRA (v2)** | **Kueue (v3)** |
|---|---|---|---|
| **Question answered** | how is a GPU cut and *fenced*? | how does a tenant *get* the right device? | is this tenant *allowed* it now, and if not, what then? |
| **Layer** | GPU silicon | Kubernetes scheduling / API | admission / quota, above both |
| **Unit** | a hardware-isolated slice | a `ResourceClaim` matched to a device | a `Workload` charged against a `ClusterQueue` |
| **Isolation** | yes — hardware | none (selects the slice that provides it) | none (meters access to it) |
| **Contention** | n/a | waits — devices not preemptible | **queues / borrows / preempts / fair-shares** |

The last row is the synthesis: DRA's honest limit (devices are not preemptible, so priority alone guarantees
nothing) is resolved not by changing DRA but by adding Kueue **above** it, while MIG still supplies the hardware
boundary underneath. **MIG fences, DRA selects, Kueue decides.**

**Where the three converge.** Today the v1 MIG-slice product (a device-plugin cluster) and the v2 DRA fabric are
separate clusters (v2 §12), and Kueue governs each in its own quota unit. When DynamicMIG reaches GA, a single
DRA cluster serves both whole GPUs and on-demand MIG, Kueue bills it with the memory counter, and v1 + v2 + v3
become one demand-shaped, entitled fabric at every granularity.

## 13. Success metrics (v3)

- **Admission latency** — submit to admit for in-budget work (target: low and stable under load)
- **Queue depth and wait time** — per tenant, per tier
- **Borrow hit-rate and utilization lift** — idle capacity reused via cohort borrowing vs the hard-quota baseline
- **Fair-share convergence** — contested pool reaches the weighted split (e.g. 3:1 → 6:2)
- **Guaranteed-floor honored** — reclaim events that restore a lender to its nominal quota
- **Quota-bypass incidents:** target **0** (every GPU namespace carries the managed label)

## 14. Top risks & mitigations

| Risk | Mitigation |
|---|---|
| Unlabelled namespace silently bypasses all quota | Enforce `kueue.openshift.io/managed=true` by policy / admission; audit namespaces for the label |
| ClusterQueue misses cpu/memory → admission fails | Always budget cpu/memory alongside the GPU / `gpu-memory` resource |
| Relying on memory-counter MIG quota in production | Keep production on GA device-count / whole-GPU DRA budgets; pilot counter quota on a throwaway cluster until DynamicMIG is GA |
| Cross-tenant cohorts not Red Hat-supported in RHOAI | Treat shared cohorts as a capability demo; scope supported configs to single-tenant budgets or confirm support before launch |
| Fair sharing doesn't converge | Set per-CQ `reclaimWithinCohort` — the global `FairSharing` flag alone is not sufficient |

## 15. Open decisions (to finalize before build)

- **Budget unit per backend** — device-count everywhere (GA, simple), or adopt the `gpu-memory` counter for the
  DRA/MIG world to bill proportional to silicon (needs the Tech-Preview gate)?
- **Tier exposure** — expose weighted tiers (gold / silver / bronze) to tenants, or keep budgets flat per tenant?
- **Cohort / borrowing policy** — offer cross-tenant borrowing (and accept the RHOAI support caveat), or keep
  budgets isolated with no lend/borrow?
- **The DynamicMIG gate** — take `TechPreviewNoUpgrade` for memory-granular MIG entitlement, or wait for GA?
- **Classic-name bridge** — wait for `DRAExtendedResource` (OCP 4.23+) for transparent `resources.requests`, or
  stay on `deviceClassMappings` + ResourceClaimTemplates?
