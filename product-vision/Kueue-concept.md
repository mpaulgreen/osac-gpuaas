# Kueue concept — who runs when, under a shared GPU budget

A ground-up explanation of **Kueue**: the admission / quota / queueing layer that decides **whose**
workload runs **when** on a shared GPU fleet. MIG fences the silicon and DRA hands a tenant the right
device — but neither answers *"this tenant has used their 4-GPU budget; queue the 5th"* or *"gold tenants
get 3× the contested pool."* Kueue is that **entitlement** layer, and it rides unchanged on top of both.

> **One line:** MIG is *isolation*, DRA is *selection*, **Kueue is *entitlement*** — per-tenant budgets,
> queueing when over budget, borrowing idle capacity, reclaiming it back, and weighted fair-sharing of a
> contested pool. It is installed **once** and governs GPUs whether they reach pods as device-plugin
> counts, whole-GPU DRA claims, or on-demand MIG slices — the same `ClusterQueue`/`LocalQueue` machinery,
> only the quota *unit* changes.

> **Companion to [`MIG-concept.md`](./MIG-concept.md) and [`DRA-concept.md`](./DRA-concept.md).** Those
> explain the hardware boundary and the device-selection layer. This one explains the layer that meters and
> arbitrates access to them. Proof/validation lives in [`../kueue/poc.md`](../kueue/poc.md) (Tracks A/B/C,
> validated live 2026-12-06/07) and the install mechanics in [`../kueue/deploy.md`](../kueue/deploy.md).

---

## 1. The problem Kueue solves — entitlement, not isolation or selection

By the time a GPU workload reaches the node, MIG has fenced the silicon and DRA has placed the pod on the
exact device it asked for. Two questions remain, and **neither MIG nor DRA answers them**:

1. **Is this tenant allowed more GPUs right now?** A shared 8-GPU node has no notion of "team A's budget is
   4." Without a budget layer, whoever submits first wins until the node is full.
2. **What happens to the overflow?** The native behaviour is a `Pending` pod with an opaque
   `Insufficient nvidia.com/gpu` scheduler event — no queue, no fairness, no reason a tenant can act on.

DRA makes this sharper, not softer. As [`DRA-concept.md`](./DRA-concept.md) §7 establishes:

> **DRA devices are not preemptible.** A high-priority tenant needing a busy GPU **waits** — it never
> evicts a low-priority holder. So priority alone never guarantees a premium tenant gets hardware, and
> over-subscription relies on tenants *releasing* devices, not on eviction.

That is exactly the gap Kueue fills. Kueue works **above** device binding: it wraps each submitted Job in a
**`Workload`** object and holds it **suspended** until the tenant's budget allows it — so arbitration,
preemption and fairness happen at the **admission** layer, *before* a device is ever bound. Kueue doesn't
preempt the (non-preemptible) DRA device; it preempts the **workload**.

---

## 2. What Kueue is — six objects and one rule

| Object | Who writes it | What it is |
|---|---|---|
| **ResourceFlavor** | admin | a named *kind of capacity* a quota maps onto. Device-plugin flavors select nodes by label (`nvidia.com/gpu.product`); DRA flavors are empty (devices aren't node-label-selected). |
| **ClusterQueue** | admin | the **budget**. Cluster-scoped. Holds `nominalQuota` per resource per flavor, a `namespaceSelector` (which tenants may use it), and optional `cohortName` + `fairSharing.weight`. **This is the tenant GPU budget.** |
| **LocalQueue** | admin/tenant | the per-namespace **submission handle** that points at one ClusterQueue. Tenants only ever name their LocalQueue. |
| **Workload** | Kueue (auto) | the wrapper Kueue creates for each gated Job/Pod/Deployment; carries the computed resource request and the admission conditions (`QuotaReserved`, `Admitted`). |
| **Cohort** | admin | a lend/borrow group — ClusterQueues sharing a `cohortName` lend idle quota to and borrow it from each other. |
| **WorkloadPriorityClass** | admin | a tenant **tier** (a priority value) used for queue ordering and preemption decisions. |

**The one rule — admission by suspension.** A Job carrying the label `kueue.x-k8s.io/queue-name: <lq>` in a
namespace labelled `kueue.openshift.io/managed=true` is **intercepted by the Kueue webhook and created
suspended**. Kueue makes a `Workload`, and only flips `suspend: false` (letting the pod schedule) once the
LocalQueue → ClusterQueue has free quota. Over budget → the Workload stays `QuotaReserved=False (Pending)`
with a **precise, actionable reason**, e.g. (validated, [`../kueue/poc.md`](../kueue/poc.md) A2):

```
insufficient unused quota for nvidia.com/gpu in flavor gpu-h100, 2 more needed
```

> **The namespace label is a hard gate.** Without `kueue.openshift.io/managed=true` the webhook never
> intercepts the Job — it schedules straight to the node, bypassing all quota. (Validated the hard way in
> `../kueue/poc.md` — an unlabelled namespace let burst jobs skip Kueue entirely.)

---

## 3. Picture — the admission control flow

A tenant names only their LocalQueue; that single reference chains through the shared budget to the
hardware. Kueue gates the Job *before* the scheduler ever sees a runnable pod.

```mermaid
flowchart TB
  TENANT["Tenant: submit Job<br/>label queue-name = team-a-lq"] -->|"webhook intercepts"| WL["Workload created<br/>suspend = true"]
  WL --> CHECK{"LocalQueue to ClusterQueue<br/>has free quota?"}
  LQ["LocalQueue (team-a-lq)"] --> CHECK
  CQ["ClusterQueue (team-a budget)<br/>nominalQuota via ResourceFlavor"] --> CHECK
  CHECK -->|"yes"| ADMIT["Admitted: suspend = false<br/>pod schedules + runs"]
  CHECK -->|"no"| QUEUE["Queued: QuotaReserved = false<br/>precise reason, waits"]
  QUEUE -. "capacity frees (release / borrow / preempt)" .-> CHECK

  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class TENANT,WL ten;
  class LQ,CQ ctrl;
  class CHECK,ADMIT,QUEUE sch;
```

Admission drains automatically: when an admitted Workload finishes (or is preempted, or borrows, §5), the
freed quota re-triggers the check and the head-of-queue Workload admits — validated as the
admit → queue → drain cycle ([`../kueue/poc.md`](../kueue/poc.md) A1–A3).

---

## 4. How Kueue ships on OpenShift — meta-operator delegation

Kueue on OpenShift is **not** embedded in RHOAI. It is the standalone **Red Hat build of Kueue** operator;
RHOAI's `rhods-operator` is a **meta-operator** that *delegates* to it (full detail in
[`../kueue/deploy.md`](../kueue/deploy.md)).

```mermaid
flowchart TB
  DSC["RHOAI DSC<br/>components.kueue = Unmanaged"] -->|"checks external operator,<br/>then creates config + RBAC"| WRAP["kueues.components.platform<br/>.opendatahub.io (RHOAI wrapper)"]
  OP["Red Hat build of Kueue operator<br/>ns openshift-kueue-operator"] -->|"owns Kueue/cluster config CR"| OPERAND["kueue-controller-manager<br/>(the operand)"]
  OPERAND -->|"serves CRDs kueue.x-k8s.io/v1beta2"| CRDS["ResourceFlavor / ClusterQueue /<br/>LocalQueue / Cohort / Workload /<br/>WorkloadPriorityClass"]
  CM["cert-manager (hard prerequisite)"] -.->|"webhook certs"| OP
  DSC -->|"KueueReady = True"| WRAP

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class DSC,WRAP ctrl;
  class OP,OPERAND,CM drv;
  class CRDS sch;
```

Facts that matter (all from `../kueue/deploy.md`, validated with operator **v1.5.1**):

- **Embedded Kueue was removed in RHOAI 3.0.** Setting the DSC component to `Managed` is **rejected at
  runtime**; `Unmanaged` is the supported "on" state and yields `KueueReady=True`.
- **cert-manager is a hard prerequisite** — the operator's admission webhooks need it.
- **Two CRs are both named `kueue`** — the operator *config* (`kueue.kueue.openshift.io/v1`, name `cluster`,
  where frameworks + `preemptionPolicy` + DRA mappings live) and the RHOAI *wrapper*
  (`kueue.components.platform.opendatahub.io`, name `default-kueue`). Always patch the fully-qualified
  operator config.
- Enabled frameworks here: `BatchJob`, `Pod`, `Deployment`. Enabling a framework whose operator is absent
  (JobSet/Ray/PyTorch) drives the config `Degraded (MissingDependencies)`.

---

## 5. The multi-tenant primitives — budgets that flex

A single budget (§2–3) is only the floor. Kueue's multi-tenant value is in how budgets **share, reclaim,
and arbitrate** — all validated live in Track A ([`../kueue/poc.md`](../kueue/poc.md)).

| Primitive | Mechanism | What it buys | Validated |
|---|---|---|---|
| **Cohort borrowing** | ClusterQueues share a `cohortName`; `borrowingLimit` caps the overage | a tenant bursts into another's **idle** quota | A6 — team-a (nominal 4) ran a 6-GPU job, `borrowed=2` |
| **Reclaim** | `preemption.reclaimWithinCohort: Any` | the lender gets its **guaranteed** quota back by evicting the borrower, regardless of the borrower's priority | A7 — team-b's claim preempted team-a (`InCohortReclamation`) |
| **Weighted fair sharing** | operator `preemptionPolicy: FairSharing` + per-CQ `fairSharing.weight` | a **contested** pool splits by weight (Dominant-Resource-Share), not first-come | A8 — 3:1 weights converged to **6:2 GPUs**, `weightedShare` equalized at **250:250** |
| **Tenant tiers** | `WorkloadPriorityClass` | higher-tier workloads admit first and preempt lower within a queue | A4 — high-prio (1000) admitted, low-prio (100) stayed Pending |

**Preemption has two independent axes** — keep them straight:

- **`reclaimWithinCohort`** — *across* the cohort: when a ClusterQueue wants its nominal quota back from
  tenants who borrowed it. `Any` reclaims regardless of the borrower's priority (this is what makes a
  guarantee real); alternatives `LowerPriority` / `Never`.
- **`withinClusterQueue`** — *inside* one ClusterQueue: whether a pending workload may bump an admitted one
  of the **same** tenant. `LowerPriority` = only evict lower-priority admitted work.

> **The lever that makes guarantees real:** nominal quota is a *floor*, `borrowingLimit` is a *ceiling* for
> bursting, and `reclaimWithinCohort: Any` is the enforcement that snaps a tenant back to its floor when the
> idle capacity it borrowed is needed again. Two tenants each nominal-4 on an 8-GPU node can each burst to 8
> while the other is idle, yet neither can be starved below 4.

---

## 6. Kueue over all three GPU backends — same machinery, different quota unit

The crux: **Kueue is installed once and is GPU-mode-agnostic.** The ClusterQueue/LocalQueue/admission
machinery is identical across the three ways a GPU reaches a pod; only what the quota *counts* changes.
All three validated on this cluster ([`../kueue/poc.md`](../kueue/poc.md) Tracks A/B/C).

| Track | GPU backend | Quota key | How Kueue charges |
|---|---|---|---|
| **A** | device-plugin (`ClusterPolicy`) | `nvidia.com/gpu` | **device count** — the pod's `resources.requests` |
| **B** | whole-GPU DRA (`GPUCluster`) | `nvidia.com/gpu` **mapped** from `gpu.nvidia.com` | **device count** — the claim's device `count`, via `deviceClassMappings` + `ResourceClaimTemplate` |
| **C** | DynamicMIG DRA | `gpu-memory` (Gi) | **counter** — GPU memory the claim's slices draw, via `sources: Counter` over the driver's `consumesCounters` |

The jump from B to C is the important one. Device-count quota cannot express MIG: a `1g.10gb` slice and a
whole H100 would each charge "1 device." **Counter-based quota** (Beta, default-on since Kueue 0.19) charges
the real memory instead — validated headline (Track C C3):

> On one `gpu-memory` budget, a **`1g.10gb` slice charged 9984Mi** while a **whole H100 charged 81152Mi** —
> ~8× difference, proportional to silicon, both billed to the same quota. (`2g.20gb` = 20096Mi.) Admit →
> queue → drain worked exactly as in Track A, but denominated in GPU memory.

> **Factual correction to [`DRA-concept.md`](./DRA-concept.md) §8.** Kueue **can** account DRA claims
> **today on this locked OCP 4.22 cluster** — via `deviceClassMappings` (Tracks B and C). That is a
> *different* path from the `DRAExtendedResource` "classic-name bridge" (making a plain
> `resources.requests: nvidia.com/gpu` transparently consume a DRA device), which **is** still Beta in K8s
> 1.36 / OCP 4.23+. The two were previously conflated; only the latter is blocked.

---

## 7. How Kueue completes MIG + DRA — the three-layer synthesis

The three concept docs describe three orthogonal layers that compose into one GPUaaS control plane:

| | **MIG** ([`MIG-concept.md`](./MIG-concept.md)) | **DRA** ([`DRA-concept.md`](./DRA-concept.md)) | **Kueue** (this doc) |
|---|---|---|---|
| **Question answered** | how is one H100 cut and *fenced*? | how does a tenant *get* the right device, on demand? | is this tenant *allowed* it now, and if not, what happens? |
| **Layer** | GPU silicon | Kubernetes scheduling / API | admission / quota, above both |
| **Unit** | a hardware-isolated slice | a `ResourceClaim` matched to a device | a `Workload` charged against a `ClusterQueue` |
| **Isolation** | **yes — hardware** | none (selects the MIG slice that provides it) | none (meters access to it) |
| **Contention** | n/a | **waits** — devices not preemptible | **queues / borrows / preempts / fair-shares** |

The last row is the synthesis. DRA's honest limitation — devices are not preemptible, so priority alone
guarantees nothing — is resolved not by changing DRA but by adding Kueue **above** it:

> Kueue preempts at the **admission layer**: it evicts or queues the *Workload* before its device binds. So
> the guaranteed floor (nominal + `reclaimWithinCohort`), the tenant tier (`WorkloadPriorityClass`) and the
> weighted split (`FairSharing`) that DRA cannot provide on its own become real — while MIG still supplies
> the hardware boundary underneath. **MIG fences, DRA selects, Kueue decides.**

---

## 8. How Kueue ties to GPUaaS — the entitlement plane

Kueue is the **entitlement + scheduling** layer of GPUaaS; the mapping from Kueue objects to GPUaaS
controls is one-to-one (`../kueue/poc.md` GPUaaS mapping):

| GPUaaS control | Kueue mechanism | Track |
|---|---|---|
| Per-tenant GPU budget | `ClusterQueue` nominalQuota | A / B / C |
| Self-service submission | `LocalQueue` + `kueue.x-k8s.io/queue-name` | A / B / C |
| Back-pressure vs over-commit | admission webhook / queueing (suspend until quota) | A |
| Elastic sharing of idle GPUs | cohort borrowing (`cohortName`, `borrowingLimit`) | A |
| Guaranteed floor per tenant | nominal quota + `reclaimWithinCohort: Any` | A |
| Weighted tiers (gold/silver/bronze) | `fairSharing.weight` + `WorkloadPriorityClass` | A |
| Hard isolation of a slice, metered by memory | `gpu-memory` counter quota over **MIG** + DRA DynamicMIG | C |
| Metering / entitlement audit | `Workload` conditions + ClusterQueue usage | A / B / C |

```mermaid
flowchart TB
  subgraph CTRL["GPUaaS entitlement plane = Kueue"]
    CQ["ClusterQueue<br/>per-tenant budget + cohort"]
    LQ["LocalQueue<br/>tenant submission handle"]
    PRIO["WorkloadPriorityClass<br/>gold / silver / bronze"]
  end
  TEN["Tenant Job<br/>queue-name label"] --> LQ --> CQ
  PRIO -. "ordering + preemption" .-> CQ
  CQ --> SEL["DRA: select + place the device"]
  SEL --> ISO["MIG: hardware-fenced slice / whole GPU"]

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class CQ,LQ,PRIO ctrl;
  class TEN ten;
  class SEL sch;
  class ISO hw;
```

---

## 9. What's GA today vs. the caveats (so expectations are right)

Maturity, as validated with the Red Hat build of Kueue **v1.5.1** on OCP 4.22.22 / K8s 1.35.9:

| Capability | Status |
|---|---|
| `ClusterQueue`/`LocalQueue`/`ResourceFlavor`, `nvidia.com/gpu` quota | **GA** |
| Cohort borrowing, preemption/reclaim, `WorkloadPriorityClass` | **GA** |
| Weighted fair sharing (`FairSharing` + `fairSharing.weight`) | **GA** |
| DRA-in-Kueue whole-GPU quota (`deviceClassMappings` + ResourceClaimTemplate) | **GA / shipped**, Kueue 0.19+ / RHBoK 1.4+ |
| MIG counter-based DRA quota (`sources: Counter`) | **validated (Track C)** — Beta/default-on Kueue 0.19+; needs `DRAPartitionableDevices` (set here) |
| `DRAExtendedResource` classic-name bridge (`resources.requests` ↔ DRA) | **Beta in K8s 1.36** (not 1.35) |

Caveats proven first-class in the PoC (each will bite if ignored):

- **A ClusterQueue must cover *every* resource its pods request**, not just the GPU — a GPU-only
  `coveredResources` fails admission with `resource memory unavailable` because the holder pod also requests
  cpu/memory (Track B/C gotcha). Cover `cpu`/`memory` alongside the GPU/`gpu-memory` resource.
- **Counter mode reports `Degraded=True (MissingDependencies: DRAPartitionableDevices)` even though the gate
  is enabled and charging works** — the operator's self-check doesn't detect OpenShift's bundled gate. It
  propagates to RHOAI `KueueReady=False`. **Cosmetic** (Track C): `Available=True`, the ClusterQueue is
  `Active`, charging is correct; it clears if the mapping is removed.
- **Fair sharing is necessary-but-not-sufficient without per-CQ `reclaimWithinCohort`** — the global
  `FairSharing` flag alone does not converge; each ClusterQueue still needs the reclaim policy.
- **`borrowWithinCohort` is incompatible with fair sharing**; the old `cohort` field is rejected on v1beta2
  (use `cohortName`); **shared cohorts are not Red Hat-supported in RHOAI** (the operator implements them —
  cross-tenant cohorts here are a *capability* demo).

---

## 10. One-screen summary

- **MIG fences, DRA selects, Kueue decides.** Kueue is the **entitlement** layer — per-tenant budgets,
  queueing, borrowing, reclaim, weighted fair-share — and it adds nothing to isolation or device selection.
- **Six objects, one rule:** `ResourceFlavor` / `ClusterQueue` (budget) / `LocalQueue` (handle) / `Workload`
  / `Cohort` / `WorkloadPriorityClass`; a gated Job is **suspended until its ClusterQueue has quota**, else
  queued with a precise reason. The `kueue.openshift.io/managed=true` namespace label is a hard gate.
- **It resolves DRA's "not preemptible" limitation** by preempting the *Workload* at admission (before the
  device binds) — so guaranteed floors, tiers and weighted splits become real.
- **One install, three backends:** device-plugin (`nvidia.com/gpu` count), whole-GPU DRA (count, mapped),
  DynamicMIG (`gpu-memory` **counter** in Gi — a `1g.10gb` bills 9984Mi vs a whole H100's 81152Mi).
- **Kueue-over-DRA works today on 4.22** via `deviceClassMappings` (Tracks B/C); only the
  `DRAExtendedResource` classic-name bridge waits for K8s 1.36 / OCP 4.23+.
- **On OpenShift:** standalone Red Hat build of Kueue operator (v1.5.1), RHOAI delegates via DSC
  `kueue=Unmanaged`; embedded Kueue was removed in RHOAI 3.0; cert-manager is required.
- **Validated end-to-end** in [`../kueue/poc.md`](../kueue/poc.md): A1–A8 (admit/queue/drain/priority/
  borrow/reclaim/fair-share), Track B (whole-GPU DRA quota), Track C (MIG counter quota).
