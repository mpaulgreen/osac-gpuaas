# Kueue Phase 2 — Multi-Tenant Fair-Share, Preemption, and the DRA Bridge

> **TL;DR:** Phase 1 ([`poc.md`](./poc.md)) proved single-queue admission/quota. Phase 2 builds the
> **multi-tenant** system: ClusterQueues grouped into a **cohort** that **borrow** each other's idle
> GPUs; **preemption/reclaim** that returns a lender's guaranteed capacity; **weighted fair sharing**
> that splits a contested pool by tenant weight; and the **DRA-in-Kueue bridge** — Kueue accounting for
> `ResourceClaim` (DRA) workloads — which **closes the gap** [`../dra/phase2.md`](../dra/phase2.md) §D
> called "upstream-pending". Everything here is validated live.

**GPUaaS connection**: Phase 1 answered "does a tenant fit its budget?". Phase 2 answers the operator
questions: "can idle capacity be **lent** between tenants and **reclaimed** on demand, can I enforce a
**weighted** split under contention, and does any of this survive the move from the device plugin to
**DRA**?" These are the fairness primitives a real GPUaaS control plane needs.

---

## Cluster under test

| | |
|---|---|
| OCP / K8s | **4.22.22 / v1.35.9** |
| FeatureSet | **default** (no TechPreviewNoUpgrade) |
| Kueue operator | **v1.5.0** — CRDs `kueue.x-k8s.io/v1beta2` |
| RHOAI | **3.5.4**, DSC `kueue` = `Unmanaged` |
| GPU node | 1 × `gx3d-160x1792x8h100` — 8 × H100 80GB |

> **Validated on:** 2026-12-01. Track A (cohort/preemption/fair-share) on device-plugin mode
> (`nvidia.com/gpu: 8`); Track B (DRA-in-Kueue) after migrating to GPUCluster/DRA, then reverted.

---

## A. Cohorts & borrowing

### A1. Two tenants, one cohort, idle-capacity borrowing ✅ (GA)

Two ClusterQueues joined by **`cohortName`** can borrow each other's unused `nominalQuota`. Each tenant
gets a guaranteed 4 GPUs (half the node); either may borrow up to 4 more from the cohort while the other
is idle.

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: team-a-cq }
spec:
  cohortName: gpu-cohort                         # ← v1beta2 field name (NOT "cohort")
  namespaceSelector: { matchLabels: { tenant: "a" } }
  preemption: { reclaimWithinCohort: Any, withinClusterQueue: LowerPriority }
  resourceGroups:
    - coveredResources: ["cpu","memory","nvidia.com/gpu"]
      flavors:
        - name: gpu-h100
          resources:
            - { name: cpu, nominalQuota: "80" }
            - { name: memory, nominalQuota: 896Gi }
            - { name: nvidia.com/gpu, nominalQuota: "4", borrowingLimit: "4" }
# team-b-cq is identical with tenant "b". LocalQueues team-a-lq / team-b-lq live in namespaces
# team-a / team-b (both labeled kueue.openshift.io/managed=true, tenant: a|b).
```

> **⚠️ v1beta2 gotcha:** the cohort field is **`cohortName`** (a string), not `cohort`. With the old name
> the apiserver rejects the CQ: `borrowingLimit must be nil when cohort is empty` — because `cohortName`
> was left empty, so `borrowingLimit` is illegal.

**Validated result:** team-b idle, team-a submits a **6-GPU** Job → **admitted**, with the ClusterQueue
reporting it is **borrowing 2** (4 own + 2 from the cohort):
```
team-a Workload: Admitted=True
team-a-cq nvidia.com/gpu: total=6 borrowed=2
```

### A2. Reclaim / preemption — a lender takes its guarantee back ✅ (GA)

While team-a borrows 2 of team-b's GPUs, team-b submits a Job for its **guaranteed** 4. With
`reclaimWithinCohort: Any`, Kueue **preempts** team-a's borrowing workload to return team-b's lent
capacity.

**Validated result:** team-a's Workload is evicted with an explicit cohort-reclamation reason; team-b is
admitted:
```
team-a Workload:
  Evicted=True   : Preempted
  Preempted=True : InCohortReclamation  Preempted to accommodate a workload … due to reclamation
                   within the cohort; preemptor path: /gpu-cohort/team-b-cq;
                   preemptee path: /gpu-cohort/team-a-cq
team-b Workload: Admitted=True
```
**GPUaaS meaning:** a tenant can safely lend idle GPUs knowing its *nominal* quota is recoverable on
demand — the basis for over-subscription without starving a paying tenant. (DRA alone could **not** do
this: [`../dra/phase2.md`](../dra/phase2.md) §B3 showed DRA devices are non-preemptible; Kueue adds the
admission-layer preemption DRA lacks.)

---

## B. Weighted fair sharing

### B1. Split a contested pool by tenant weight ✅ (GA)

Classical reclaim only returns *nominal* quota. **Fair sharing** divides the whole **borrowable** pool by
`fairSharing.weight` using Dominant-Resource-Share ordering — the lever for "gold gets 3×, bronze gets
1×" when both want more than their nominal.

Enable it globally on the operator config, then model a shared pool with a **`Cohort`** object holding
the 8 GPUs and two nominal-0 ClusterQueues weighted 3:1:

```bash
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=merge \
  -p '{"spec":{"config":{"preemption":{"preemptionPolicy":"FairSharing"}}}}'
```
```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: Cohort
metadata: { name: gpu-cohort }
spec:
  resourceGroups:                                 # the shared pool (on top of member CQs)
    - coveredResources: ["nvidia.com/gpu"]
      flavors: [{ name: gpu-h100, resources: [{ name: nvidia.com/gpu, nominalQuota: "8" }] }]
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: team-a-cq }
spec:
  cohortName: gpu-cohort
  namespaceSelector: { matchLabels: { tenant: "a" } }
  fairSharing: { weight: "3" }                     # gold
  preemption: { reclaimWithinCohort: Any, withinClusterQueue: LowerPriority }
  resourceGroups:
    - coveredResources: ["cpu","memory","nvidia.com/gpu"]
      flavors:
        - name: gpu-h100
          resources: [{ name: cpu, nominalQuota: "80" }, { name: memory, nominalQuota: 896Gi },
                      { name: nvidia.com/gpu, nominalQuota: "0" }]
# team-b-cq identical with weight "1" (bronze).
```

**Validated result:** both tenants burst 4×2-GPU jobs (16 GPU of demand, 8 available). Fair sharing
converged to the **3:1** weighted split and equalized the weighted share:
```
team-a  gpu=6  (3 jobs)   weightedShare=250
team-b  gpu=2  (1 job)    weightedShare=250
```

> **⚠️ Gotcha (validated):** `preemptionPolicy: FairSharing` on the operator config is **necessary but
> not sufficient** — each ClusterQueue still needs `preemption.reclaimWithinCohort: Any` for fair-share
> preemption to actually evict the over-share tenant. Without it, whoever submits first keeps all 8 and
> the shares never converge. Also note `borrowWithinCohort` is **incompatible** with fair sharing.

---

## C. DRA-in-Kueue — closing [`../dra/phase2.md`](../dra/phase2.md) §D

[`../dra/phase2.md`](../dra/phase2.md) §D concluded DRA-in-Kueue was "upstream work-in-progress with no
downstream ETA." **That is now obsolete.** DRA-in-Kueue has shipped (upstream Kueue 0.19+, Red Hat build
of Kueue 1.4+; our operator is **v1.5.0**), and it works here on **K8s 1.35 whole-GPU DRA** — no
`TechPreviewNoUpgrade`, no K8s `DRAExtendedResource` gate.

### C1. Wire the mapping ✅

Migrate to the DRA stack ([`../dra/poc.md`](../dra/poc.md): delete ClusterPolicy → `NVIDIADriver` +
`GPUCluster`, whole-GPU, DynamicMIG off). `nvidia.com/gpu` disappears; a `gpu.nvidia.com` ResourceSlice
with 8 devices appears. Then map the DeviceClass to a Kueue quota name on the operator config:

```bash
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=merge -p '{
  "spec":{"config":{"resources":{"deviceClassMappings":[
    {"name":"nvidia.com/gpu","deviceClassNames":["gpu.nvidia.com"]}
  ]}}}}'
```
The operator **auto-detects** the DRA capability and enables the matching Kueue DRA feature gates
(`KueueDRAIntegration` for the ResourceClaimTemplate path; `KueueDRAIntegrationExtendedResource`,
`KueueDRAIntegrationPartitionableDevices` for MIG — all default-on since Kueue 0.19).

### C2. Quota accounting over DRA claims ✅

A ClusterQueue covers the **mapped** resource; workloads request GPUs via a **`ResourceClaimTemplate`**
(not `resources.requests`), and Kueue charges the claim against the quota.

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: dra-cq }
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["nvidia.com/gpu"]
      flavors: [{ name: dra-flavor, resources: [{ name: nvidia.com/gpu, nominalQuota: "4" }] }]
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata: { name: dra-flavor }          # empty — DRA devices aren't node-label-selected
spec: {}
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata: { name: gpu3-template, namespace: kueue-dra }
spec:
  spec:
    devices:
      requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 3 } }]
---
# Job pod template references the claim (no resources.requests for GPU):
#   resourceClaims: [{ name: gpu, resourceClaimTemplateName: gpu3-template }]
#   containers[].resources.claims: [{ name: gpu }]
```

**Validated result:**
- `dra-a` (claim count 3) → **Admitted**; ClusterQueue **`gpu-used=3`** — Kueue charged the DRA claim via
  the mapping.
- `dra-b` (another count 3) → **Pending**: `insufficient unused quota for nvidia.com/gpu in flavor
  dra-flavor, 2 more needed` — DRA-aware **enforcement**, 3+3 > 4 nominal.
- delete `dra-a` → `dra-b` **admits**. Quota drains over DRA claims exactly as over device-plugin units.

**This is the concrete closure of the Kueue gap** both DRA docs flagged: the same ClusterQueue/LocalQueue
machinery (quota, queueing, cohorts, preemption, fair share) now governs **DRA** workloads.

### C3. What still needs a newer stack (roadmap)

| Capability | Needs | Status here (K8s 1.35 / default FeatureSet) |
|---|---|---|
| Whole-GPU DRA quota in Kueue | Kueue DRA integration (op auto-enables) | ✅ **validated** |
| MIG **counter-based** DRA quota | `DynamicMIG` → `DRAPartitionableDevices` (TechPreview) | ⛔ needs TechPreviewNoUpgrade (deliberately avoided) |
| Classic-name bridge (`resources.requests` ↔ DRA) | K8s `DRAExtendedResource` gate | ⛔ **Beta in K8s 1.36** (we are 1.35) |

---

## D. Maturity matrix (as of 2026-12-01)

| Capability | Status |
|---|---|
| `ClusterQueue`/`LocalQueue`/`ResourceFlavor`, `nvidia.com/gpu` quota | **GA** (validated) |
| Cohort **borrowing** (`cohortName`, `borrowingLimit`/`lendingLimit`) | **GA** (validated) |
| **Preemption / reclaim** (`reclaimWithinCohort`, `withinClusterQueue`) | **GA** (validated) |
| **Weighted fair sharing** (`preemptionPolicy: FairSharing` + `fairSharing.weight`) | **GA** (validated) |
| `WorkloadPriorityClass` | **GA** (validated — [`poc.md`](./poc.md) F4) |
| **DRA-in-Kueue** whole-GPU quota (`deviceClassMappings` + ResourceClaimTemplate) | **GA / shipped**, Kueue 0.19+/RHBoK 1.4+ (validated) |
| MIG counter-based DRA quota | shipped upstream; needs `DRAPartitionableDevices` (TechPreview) |
| K8s `DRAExtendedResource` classic-name bridge | **Beta K8s 1.36** |
| RHOAI embedded Kueue (`Managed`) | **removed in 3.0 / rejected at runtime** — use `Unmanaged` |
| `nvidia.com/mig-*` as a *static* (device-plugin) Kueue quota key | works via the extended-resource mechanism but **no published RH example** — prefer DRA counter-based |

---

## E. Negative / caveat matrix (first-class results)

| Boundary | Status | Note |
|---|---|---|
| `cohort` (old field) on v1beta2 CQ | **rejected** | use `cohortName`; else "borrowingLimit must be nil when cohort is empty" |
| Framework without its operator (JobSet/Ray/PyTorch) | **config Degraded** | `MissingDependencies`; enable only installed frameworks ([`deploy.md`](./deploy.md)) |
| Fair sharing without per-CQ `reclaimWithinCohort` | **no convergence** | global `FairSharing` is necessary-not-sufficient |
| `borrowWithinCohort` + fair sharing | **incompatible** | documented exclusivity |
| **Shared cohorts in RHOAI** | **not Red Hat-supported** | the operator implements them; cross-tenant cohorts here are a *capability* demo, not an RHOAI-supported config |
| DRA device preemption by priority (without Kueue) | **not possible** | DRA devices non-preemptible ([`../dra/phase2.md`](../dra/phase2.md) §B3) — Kueue adds admission-layer preemption |
| MIG-on-DRA Kueue quota on this cluster | **blocked** | needs `DRAPartitionableDevices`/TechPreview (avoided) |

---

## F. GPUaaS mapping

| GPUaaS control | Kueue mechanism | Validated |
|---|---|---|
| Per-tenant GPU budget | `ClusterQueue` nominalQuota | ✅ |
| Elastic sharing of idle GPUs | cohort borrowing | ✅ |
| Guaranteed floor per tenant | nominal + `reclaimWithinCohort` reclaim | ✅ |
| Weighted tiers (gold/silver/bronze) | `fairSharing.weight` + `WorkloadPriorityClass` | ✅ |
| Back-pressure vs over-commit | admission webhook / queueing | ✅ ([`poc.md`](./poc.md)) |
| Works under DRA (attribute-based) selection | `deviceClassMappings` + ResourceClaimTemplate | ✅ |
| Hard isolation of a slice | **MIG** ([`../mig/poc.md`](../mig/poc.md)) + DRA MIG counter-quota | ⛔ TechPreview here |
| Fractional / device-spread | DRA `ConsumableCapacity` / `distinctAttribute` | ⛔ alpha ([`../dra/phase2.md`](../dra/phase2.md)) |

**The three dimensions together:** **MIG** = hardware isolation boundary; **DRA** = attribute-based
device selection + inventory; **Kueue** = multi-tenant admission, quota, borrowing, preemption and
fair-share. A production GPUaaS entitlement plane uses all three — Kueue is the layer that turns raw GPU
capacity into tenant-fair, queued, metered **service**.

---

## G. Cleanup & end state

```bash
# Track A/B test objects
oc delete namespace kueue-poc team-a team-b kueue-dra --ignore-not-found
oc delete clusterqueue poc-cq team-a-cq team-b-cq dra-cq --ignore-not-found
oc delete cohort gpu-cohort --ignore-not-found
oc delete resourceflavor gpu-h100 dra-flavor --ignore-not-found
oc delete workloadpriorityclass high-prio low-prio --ignore-not-found
# Remove the DRA mapping if reverting to device-plugin
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=json \
  -p '[{"op":"remove","path":"/spec/config/resources"}]'
```
Revert the GPU stack to ClusterPolicy/device-plugin per [`../dra/poc.md`](../dra/poc.md) Full Cleanup
(confirm `nvidia.com/gpu: 8`). The **Kueue operator + RHOAI `Unmanaged` wiring are left installed** —
idle Kueue has no cost and is the GPUaaS admission substrate.

> **Stopped ≠ free.** The H100 node bills in any GPU mode; only deleting the instance saves cost.

---

## References

- Kueue: [cohort](https://kueue.sigs.k8s.io/docs/concepts/cohort/) ·
  [preemption](https://kueue.sigs.k8s.io/docs/concepts/preemption/) ·
  [fair sharing](https://kueue.sigs.k8s.io/docs/concepts/fair_sharing/) ·
  [DRA](https://kueue.sigs.k8s.io/docs/concepts/dynamic_resource_allocation/) ·
  [setup DRA](https://kueue.sigs.k8s.io/docs/tasks/manage/setup_dra/)
- Red Hat: [GPUaaS with Kueue (2026-06-29)](https://developers.redhat.com/articles/2026/06/29/implement-gpu-as-a-service-kueue) ·
  [Kueue + DRA (2026-10-02)](https://developers.redhat.com/articles/2026/10/02/smarter-gpu-sharing-how-red-hat-build-of-kueue-works-with-dynamic-resource-allocation) ·
  [RHBoK 4.22 docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ai_workloads/red-hat-build-of-kueue)
- K8s: [DRA v1.36 updates (DRAExtendedResource beta)](https://kubernetes.io/blog/2026/05/07/kubernetes-v1-36-dra-136-updates/)
- In-repo: Install [`deploy.md`](./deploy.md) · Phase 1 [`poc.md`](./poc.md) ·
  DRA [`../dra/poc.md`](../dra/poc.md), [`../dra/phase2.md`](../dra/phase2.md) · MIG [`../mig/poc.md`](../mig/poc.md)
