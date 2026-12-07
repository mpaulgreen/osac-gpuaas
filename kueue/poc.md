# Kueue for GPUs on OpenShift — GPUaaS admission & quota PoC

> **TL;DR:** Kueue adds the **admission / quota / queueing** layer that MIG and DRA lack. MIG gives
> hardware isolation; DRA gives attribute-based selection; **Kueue decides *whose* workload runs *when*
> under a shared GPU budget.** This single PoC covers two tracks that use the *same* Kueue machinery
> (`ResourceFlavor` → `ClusterQueue` → `LocalQueue` → `Workload`) over two different GPU backends:
>
> - **Track A — device-plugin** (`nvidia.com/gpu` quota): single-queue admission/quota/queueing, then the
>   multi-tenant primitives — cohorts & borrowing, preemption/reclaim, weighted fair sharing.
> - **Track B — DRA-in-Kueue** (`deviceClassMappings` + `ResourceClaimTemplate`): the same quota/queueing
>   machinery governing whole-GPU **DRA** workloads — closing the gap [`../dra/poc.md`](../dra/poc.md) §D flagged.
> - **Track C — DynamicMIG counter-based quota** (`sources: Counter` → `gpu-memory` in Gi): the same machinery
>   governing **MIG** slices, charged by GPU **memory** not device count (a slice bills a fraction of a chip).

**GPUaaS connection**: Kueue is the **entitlement + scheduling** layer of GPUaaS. ClusterQueues are tenant
GPU budgets; LocalQueues are the per-tenant submission handle; `WorkloadPriorityClass` encodes tenant
tiers; cohorts lend idle capacity; preemption/fair-share arbitrate contention; the admission webhook is
the enforcement point. This is the piece both DRA docs flagged as missing
([`../dra/poc.md`](../dra/poc.md) §D) — here it is runnable on both the device-plugin and DRA backends.

---

## The two GPU modes are mutually exclusive — Track A and Track B need different stacks

Kueue itself is installed once and is GPU-mode-agnostic. The **GPU backend** is not: a node is either in
**device-plugin mode** (`ClusterPolicy` → `nvidia.com/gpu: 8` + the GFD `nvidia.com/gpu.product` label) or
**DRA mode** (`GPUCluster`/`NvidiaDriver` → `gpu.nvidia.com` ResourceSlices; `nvidia.com/gpu` disappears).
The two CRs cannot coexist ([`../dra/poc.md`](../dra/poc.md) §3). So:

| Track | GPU backend | Quota key | Flip needed |
|---|---|---|---|
| **A** (device-plugin) | `ClusterPolicy` | `nvidia.com/gpu` (device count) | this is the default device-plugin state |
| **B** (DRA-in-Kueue) | `GPUCluster` whole-GPU DRA | `nvidia.com/gpu` **mapped** from `gpu.nvidia.com` (device count) | migrate device-plugin → DRA ([`../dra/poc.md`](../dra/poc.md) Stage 1), run, migrate back |
| **C** (DynamicMIG) | `GPUCluster` DRA + `DynamicMIG` | `gpu-memory` **counter** (Gi) from `consumesCounters` | Track B DRA + flip `DynamicMIG: true` (needs `TechPreviewNoUpgrade`, already set) |

> Run **Track A first on device-plugin**, then migrate to whole-GPU DRA for **Track B**, then flip
> `DynamicMIG` on for **Track C**. Revert to device-plugin (`../dra/poc.md` §12 Full Cleanup) to return to
> the Track-A baseline when done.

---

## Prerequisites

- Kueue installed per [`deploy.md`](./deploy.md): operator **v1.5.x**, CRDs `kueue.x-k8s.io/v1beta2`, config
  CR `Available=True` (`preemptionPolicy: Classical`; switch to `FairSharing` for §A9), RHOAI DSC
  `kueue` = `Unmanaged` (`KueueReady=True`). cert-manager present.
- **Track A** — device-plugin GPU mode: `nvidia.com/gpu: 8` allocatable, `ClusterPolicy` `ready`, GPU node
  `ocp-h200-0` labelled `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`, **no taints**.
- **Track B** — whole-GPU DRA mode: `GPUCluster`/`NvidiaDriver` up, a `gpu.nvidia.com` ResourceSlice with 8
  devices (DynamicMIG **off** — whole-GPU).
- **Track C** — DRA + `DynamicMIG: true`: partitionable inventory (9 `gpu.nvidia.com` slices, 1 header +
  8×26) with `consumesCounters`; `TechPreviewNoUpgrade` set (`DRAPartitionableDevices` on); `MPSSupport` off.

Session setup (every step):
```bash
source ~/.ibmcloud-h200-env && ibmcloud_login
export KUBECONFIG="$INSTALL_DIR/auth/kubeconfig"
```

---

## The Kueue mental model — four objects, one rule

1. **`ResourceFlavor` — what kind of node a quota applies to.** A named class selected by `nodeLabels`
   (+ optional `nodeTaints`/`tolerations`). For device-plugin GPUs, select GPU nodes by
   `nvidia.com/gpu.product`; for DRA, the flavor is empty (devices aren't node-label-selected).
2. **`ClusterQueue` — the quota pool (cluster-scoped).** `resourceGroups[].coveredResources` lists the
   resources it governs (`cpu`, `memory`, `nvidia.com/gpu`); each flavor gives a `nominalQuota`. A workload
   is admitted only if its requests fit unused quota (plus cohort borrowing).
3. **`LocalQueue` — the namespaced handle.** Points at one ClusterQueue; tenants submit via the
   `kueue.x-k8s.io/queue-name` label. Namespaces must opt in with `kueue.openshift.io/managed=true`.
4. **`Workload` — the admission unit.** Auto-created per Job; the webhook sets `suspend: true`, Kueue holds
   it until the LocalQueue→ClusterQueue has quota, then flips `suspend: false` to run it.

```
  Admin ──▶ ResourceFlavor (node class)   +   ClusterQueue (nvidia.com/gpu budget)
                                                     │  cohort / preemption / fair-share
  Tenant ──▶ LocalQueue (namespace) ──────────────────┘
       submit Job (label kueue.x-k8s.io/queue-name) ──▶ webhook suspends ──▶ Workload
                                                              │ fits quota?
                                              Pending ◀───────┴──────▶ Admitted (suspend:false → runs)
```

---

# Track A — device-plugin GPU quota (`nvidia.com/gpu`)

## A0. Setup — flavor, ClusterQueue, LocalQueue

```bash
oc apply -f - <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: kueue-poc
  labels:
    kueue.openshift.io/managed: "true"     # opt-in — REQUIRED or the webhook ignores the namespace
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: gpu-h100
spec:
  nodeLabels:
    nvidia.com/gpu.product: NVIDIA-H100-80GB-HBM3
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: poc-cq
spec:
  namespaceSelector: {}                      # all opted-in namespaces may use it
  queueingStrategy: BestEffortFIFO
  resourceGroups:
    - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
      flavors:
        - name: gpu-h100
          resources:
            - { name: cpu,            nominalQuota: "160" }
            - { name: memory,         nominalQuota: 1792Gi }
            - { name: nvidia.com/gpu, nominalQuota: "8" }
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  name: poc-lq
  namespace: kueue-poc
spec:
  clusterQueue: poc-cq
EOF

oc get clusterqueue poc-cq -o jsonpath='{.status.conditions[?(@.type=="Active")].status}{"\n"}'  # True
```

**How the four objects bind — a Job only ever names its LocalQueue, and that single reference chains
all the way down to a labelled H100:**

```mermaid
flowchart TD
    Job([Job / Pod]):::ext -->|"references poc-lq"| LQ
    subgraph NS["Namespace · kueue-poc  —  opt-in: kueue.openshift.io/managed=true (REQUIRED, or the webhook ignores it)"]
        LQ["LocalQueue · poc-lq<br/><i>tenant-facing door</i>"]:::queue
    end
    LQ -->|"spec.clusterQueue"| CQ["ClusterQueue · poc-cq<br/><i>quota pool — 8 gpu · 160 cpu · 1792Gi</i>"]:::queue
    CQ -->|"resourceGroups.flavors[].name"| RF["ResourceFlavor · gpu-h100<br/><i>selects nodes by label</i>"]:::flavor
    RF -->|"nodeLabels match"| NODE["H100 worker node<br/><i>nvidia.com/gpu.product (set by GFD)</i>"]:::node
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef queue fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef flavor fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef node fill:#FAEEDA,stroke:#854F0B,color:#412402
```

Reading it: the arrows are **reference fields, not data flow** — `poc-lq` doesn't hold quota, it borrows
`poc-cq`'s pool by name, so many LocalQueues across many namespaces can share one 8-GPU budget. The
`ResourceFlavor` is the *only* place hardware is named: if the node's GFD label doesn't match, admission
hangs at the ClusterQueue even though quota "exists" (no flavor can place the pods). And the namespace
label is a hard gate — drop it and the webhook never intercepts the Job, so it schedules straight to the
node, bypassing all quota. **LocalQueue is namespaced (per-tenant); ClusterQueue is cluster-scoped (shared
budget); ResourceFlavor is the bridge to hardware.**

## A1. GPU quota admission — the happy path ✅

**Proves:** a Job labelled `kueue.x-k8s.io/queue-name` is **suspended by the webhook**, then **admitted and
resumed only when its request fits** the ClusterQueue budget — no hand-set `suspend`. A 4-GPU request against
the 8-GPU pool admits immediately and the pod runs.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: job-a
  namespace: kueue-poc
  labels:
    kueue.x-k8s.io/queue-name: poc-lq
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources:
            requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "4" }
            limits:   { nvidia.com/gpu: "4" }
EOF
oc wait --for=condition=Ready pod -l job-name=job-a -n kueue-poc --timeout=120s
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,QUEUE:.spec.queueName,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'
oc get clusterqueue poc-cq \
  -o jsonpath='reserved={.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].total} admitted={.status.admittedWorkloads}{"\n"}'
oc get pod -l job-name=job-a -n kueue-poc -o jsonpath='{.items[0].metadata.name}={.items[0].status.phase}{"\n"}'
```

**Validated live 2026-12-06** — captured output:
```
NAME              QUEUE    ADMITTED
job-job-a-de01a   poc-lq   True
reserved=4 admitted=1
job-a-26rxv=Running
```
The webhook set and cleared `suspend` itself; the Job admitted the instant it fit the 8-GPU budget and its
pod reached `Running`.

## A2. Queueing — over-budget workloads wait, with a precise reason ✅

**Proves:** an over-budget Job is held as a `Workload`, **not rejected or force-scheduled**, and the reason is
explicit. With 4 of 8 GPUs used, a 6-GPU Job can't fit (4 + 6 > 8) and — no cohort to borrow from — stays
Pending. Quota is charged **at admission**, so a tenant can't over-commit speculatively.

```bash
# job-a from A1 still holds 4 GPUs — now submit a 6-GPU job-b (4 + 6 > 8, so it can't fit):
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: job-b
  namespace: kueue-poc
  labels:
    kueue.x-k8s.io/queue-name: poc-lq
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources:
            requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "6" }
            limits:   { nvidia.com/gpu: "6" }
EOF
sleep 5
# counts: one admitted (job-a), one pending (job-b); and the precise reason on job-b's Workload:
oc get clusterqueue poc-cq -o jsonpath='admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
oc get workloads -n kueue-poc \
  -o jsonpath='{range .items[*]}{.metadata.name} {.status.conditions[?(@.type=="QuotaReserved")].message}{"\n"}{end}'
```

**Validated live 2026-12-06** — captured output:
```
admitted=1 pending=1
job-job-b-0a102 couldn't assign flavors to pod set main: insufficient unused quota for nvidia.com/gpu in flavor gpu-h100, 2 more needed
```

## A3. Queue drains on release — FIFO admission ✅

**Proves:** the queue **drains automatically** — freeing quota re-admits a waiter with no manual nudge.
Deleting `job-a` frees 4 GPUs; the pending `job-b` (6 GPU) admits on its own.

```bash
oc delete job job-a -n kueue-poc
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'
oc get clusterqueue poc-cq -o jsonpath='reserved={.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].total} admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
```

**Validated live 2026-12-06** — captured output:
```
NAME              ADMITTED
job-job-b-0a102   True
reserved=6 admitted=1 pending=0
```
The Kueue controller re-evaluated the queue the moment quota freed and admitted `job-b`.

## A4. `WorkloadPriorityClass` — tenant-tier admission order ✅

**Proves:** workload-level priority (independent of pod `PriorityClass`) sets **admission order** under
contention — the higher tier jumps the queue. It does **not** by itself preempt an already-running lower tier
(that needs §A6/A7 preemption).

```bash
cat <<'EOF' | oc apply -f -
apiVersion: kueue.x-k8s.io/v1beta2
kind: WorkloadPriorityClass
metadata: { name: high-prio }
value: 1000
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: WorkloadPriorityClass
metadata: { name: low-prio }
value: 100
EOF

# blocker (8 GPU, no priority label) — fills the whole pool:
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: blocker, namespace: kueue-poc, labels: { kueue.x-k8s.io/queue-name: poc-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "8" }, limits: { nvidia.com/gpu: "8" } }
EOF
sleep 5
# two 6-GPU waiters (only one can fit once the blocker frees) — written out explicitly so the block is
# copy-paste-safe in zsh and bash alike (an earlier `for … set -- $pair` form relied on word-splitting,
# which zsh does not do by default):
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: waiter-high, namespace: kueue-poc, labels: { kueue.x-k8s.io/queue-name: poc-lq, kueue.x-k8s.io/priority-class: high-prio } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "6" }, limits: { nvidia.com/gpu: "6" } }
---
apiVersion: batch/v1
kind: Job
metadata: { name: waiter-low, namespace: kueue-poc, labels: { kueue.x-k8s.io/queue-name: poc-lq, kueue.x-k8s.io/priority-class: low-prio } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "6" }, limits: { nvidia.com/gpu: "6" } }
EOF
sleep 8
echo "--- blocker holds 8; both waiters queued: ---"
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,PRIO:.spec.priority,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'

oc delete job blocker -n kueue-poc    # free 8 GPUs
sleep 8
echo "--- after freeing blocker (high-prio admits, low-prio still waits): ---"
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,PRIO:.spec.priority,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'
```

**Validated live 2026-12-06** — while the blocker held all 8, both waiters were queued; freeing it admitted
the high-prio waiter and left low-prio Pending:
```
NAME                    PRIO   ADMITTED      (blocker holding 8)
job-blocker-24cd4       0      True
job-waiter-high-6d0d2   1000   <none>
job-waiter-low-2759d    100    <none>

NAME                    PRIO   ADMITTED      (after deleting blocker)
job-waiter-high-6d0d2   1000   True
job-waiter-low-2759d    100    <none>
```

## A5. Observability ✅

**Proves:** every admission decision is a queryable `Workload` condition + ClusterQueue counter — the audit
trail a GPUaaS metering/entitlement layer reads.

```bash
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,QUEUE:.spec.queueName,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'
oc get clusterqueue poc-cq -o jsonpath='admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
oc get clusterqueue poc-cq \
  -o jsonpath='{.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].total}{"\n"}'  # GPUs reserved
```

**Validated live 2026-12-06** — captured against the A4 end-state (high-prio admitted, low-prio waiting):
```
job-waiter-high-6d0d2   poc-lq   True
job-waiter-low-2759d    poc-lq   <none>
admitted=1 pending=1
6                       # nvidia.com/gpu reserved
```
Each decision carries a `Workload` condition (`QuotaReserved`/`Admitted`/`Evicted`/`Finished`) with a
human-readable message.

## A6. Cohorts & borrowing — two tenants share idle capacity ✅ (GA)

**Proves:** idle capacity is **lent across tenants** — two ClusterQueues joined by `cohortName` borrow each
other's unused `nominalQuota`. Each tenant gets a guaranteed 4 GPUs (half the node); either may borrow up to 4
more while the other is idle.

Setup — two tenant namespaces, two cohort ClusterQueues (guaranteed 4 each, may borrow 4), two LocalQueues.
This replaces the single-queue `poc-cq`/`kueue-poc` from A0–A5 (delete those first:
`oc delete namespace kueue-poc; oc delete clusterqueue poc-cq`; keep the `gpu-h100` flavor):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata: { name: team-a, labels: { kueue.openshift.io/managed: "true", tenant: "a" } }
---
apiVersion: v1
kind: Namespace
metadata: { name: team-b, labels: { kueue.openshift.io/managed: "true", tenant: "b" } }
---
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
          resources: [{ name: cpu, nominalQuota: "80" }, { name: memory, nominalQuota: 896Gi }, { name: nvidia.com/gpu, nominalQuota: "4", borrowingLimit: "4" }]
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: team-b-cq }
spec:
  cohortName: gpu-cohort
  namespaceSelector: { matchLabels: { tenant: "b" } }
  preemption: { reclaimWithinCohort: Any, withinClusterQueue: LowerPriority }
  resourceGroups:
    - coveredResources: ["cpu","memory","nvidia.com/gpu"]
      flavors:
        - name: gpu-h100
          resources: [{ name: cpu, nominalQuota: "80" }, { name: memory, nominalQuota: 896Gi }, { name: nvidia.com/gpu, nominalQuota: "4", borrowingLimit: "4" }]
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata: { name: team-a-lq, namespace: team-a }
spec: { clusterQueue: team-a-cq }
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata: { name: team-b-lq, namespace: team-b }
spec: { clusterQueue: team-b-cq }
EOF
```

> **⚠️ v1beta2 gotcha:** the cohort field is **`cohortName`** (a string), not `cohort`. With the old name
> the apiserver rejects the CQ: `borrowingLimit must be nil when cohort is empty`.

```bash
# team-a submits a 6-GPU Job while team-b is idle (4 own + borrow 2 from the cohort):
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: a-big, namespace: team-a, labels: { kueue.x-k8s.io/queue-name: team-a-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "6" }, limits: { nvidia.com/gpu: "6" } }
EOF
sleep 10
oc get workloads -n team-a -o jsonpath='team-a admitted={.items[0].status.conditions[?(@.type=="Admitted")].status}{"\n"}'
oc get clusterqueue team-a-cq -o jsonpath='total={.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].total} borrowed={.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].borrowed}{"\n"}'
```

**Validated live 2026-12-06** — captured output (team-a admitted, borrowing 2 = 4 own + 2 from the cohort):
```
team-a admitted=True
total=6 borrowed=2
```

## A7. Reclaim / preemption — a lender takes its guarantee back ✅ (GA)

**Proves:** a lender **gets its guaranteed quota back on demand** — while team-a borrows 2 of team-b's GPUs,
team-b submits a Job for its guaranteed 4 and `reclaimWithinCohort: Any` makes Kueue **preempt** team-a's
borrowing workload.

```bash
# while team-a holds 6 (2 borrowed), team-b submits a 4-GPU Job (its guaranteed nominal):
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: b-claim, namespace: team-b, labels: { kueue.x-k8s.io/queue-name: team-b-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "4" }, limits: { nvidia.com/gpu: "4" } }
EOF
sleep 10
oc get workloads -n team-b -o jsonpath='team-b admitted={.items[0].status.conditions[?(@.type=="Admitted")].status}{"\n"}'
oc get workloads -n team-a -o jsonpath='team-a evicted={.items[0].status.conditions[?(@.type=="Evicted")].status}{"\n"}'
oc get workloads -n team-a -o jsonpath='{range .items[0].status.conditions[?(@.type=="Preempted")]}{.reason}: {.message}{end}{"\n"}'
```

**Validated live 2026-12-06** — captured output:
```
team-b admitted=True
team-a evicted=True
InCohortReclamation: Preempted to accommodate a workload (UID: 8e775b48-…, JobUID: 41204a12-…) due to
reclamation within the cohort; preemptor path: /gpu-cohort/team-b-cq; preemptee path: /gpu-cohort/team-a-cq
```
**GPUaaS meaning:** a tenant can safely lend idle GPUs knowing its *nominal* quota is recoverable on demand
— the basis for over-subscription without starving a paying tenant. (DRA alone could **not** do this:
[`../dra/poc.md`](../dra/poc.md) §B3 showed DRA devices are non-preemptible; Kueue adds the admission-layer
preemption DRA lacks.)

## A8. Weighted fair sharing — split a contested pool by tenant weight ✅ (GA)

**Proves:** a contested pool is **split by tenant weight**, not first-come. Classical reclaim only returns
*nominal* quota; fair sharing divides the whole **borrowable** pool by `fairSharing.weight` (Dominant-Resource
-Share) — the "gold 3×, bronze 1×" lever when both want more than nominal. Enable globally, then model a
shared pool with a **`Cohort`** holding the 8 GPUs and two nominal-0 ClusterQueues weighted 3:1:

```bash
# 1) switch the operator to FairSharing (restarts the controller):
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=merge \
  -p '{"spec":{"config":{"preemption":{"preemptionPolicy":"FairSharing"}}}}'
oc rollout status deploy/kueue-controller-manager -n openshift-kueue-operator --timeout=120s

# 2) a Cohort holds the 8-GPU pool; reconfigure both CQs to nominal-0, weighted 3:1
#    (this re-applies the A6/A7 team-a-cq/team-b-cq in place — the namespaces/LQs persist):
cat <<'EOF' | oc apply -f -
apiVersion: kueue.x-k8s.io/v1beta2
kind: Cohort
metadata: { name: gpu-cohort }
spec:
  resourceGroups:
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
      flavors: [{ name: gpu-h100, resources: [{ name: cpu, nominalQuota: "80" }, { name: memory, nominalQuota: 896Gi }, { name: nvidia.com/gpu, nominalQuota: "0" }] }]
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: team-b-cq }
spec:
  cohortName: gpu-cohort
  namespaceSelector: { matchLabels: { tenant: "b" } }
  fairSharing: { weight: "1" }                     # bronze
  preemption: { reclaimWithinCohort: Any, withinClusterQueue: LowerPriority }
  resourceGroups:
    - coveredResources: ["cpu","memory","nvidia.com/gpu"]
      flavors: [{ name: gpu-h100, resources: [{ name: cpu, nominalQuota: "80" }, { name: memory, nominalQuota: 896Gi }, { name: nvidia.com/gpu, nominalQuota: "0" }] }]
EOF

# 3) both tenants burst 4×2-GPU jobs (16 GPU demand, 8 available):
for i in 1 2 3 4; do for t in a b; do
  cat <<EOF | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: ${t}${i}, namespace: team-${t}, labels: { kueue.x-k8s.io/queue-name: team-${t}-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi, nvidia.com/gpu: "2" }, limits: { nvidia.com/gpu: "2" } }
EOF
done; done
sleep 25

# 4) read the converged split:
oc get clusterqueue team-a-cq -o jsonpath='team-a gpu={.status.flavorsUsage[0].resources[?(@.name=="nvidia.com/gpu")].total} weightedShare={.status.fairSharing.weightedShare}{"\n"}'
oc get clusterqueue team-b-cq -o jsonpath='team-b gpu={.status.flavorsUsage[0].resources[?(@.name=="nvidia.com/gpu")].total} weightedShare={.status.fairSharing.weightedShare}{"\n"}'
```

**Validated live 2026-12-06** — captured output (converged to the 3:1 split, weighted shares equalized):
```
team-a gpu=6 weightedShare=250
team-b gpu=2 weightedShare=250
```

> **⚠️ Gotcha (validated):** `preemptionPolicy: FairSharing` on the operator config is **necessary but not
> sufficient** — each ClusterQueue still needs `preemption.reclaimWithinCohort: Any` for fair-share
> preemption to evict the over-share tenant. Also `borrowWithinCohort` is **incompatible** with fair sharing.

---

# Track B — DRA-in-Kueue (`ResourceClaim` quota)

[`../dra/poc.md`](../dra/poc.md) §D concluded DRA-in-Kueue was "upstream work-in-progress." **That is now
obsolete.** DRA-in-Kueue has shipped (upstream Kueue 0.19+, Red Hat build of Kueue 1.4+; our operator is
**v1.5.x**), and it works on **K8s 1.35 whole-GPU DRA** — no `TechPreviewNoUpgrade`, no K8s
`DRAExtendedResource` gate.

## B1. Wire the DeviceClass→quota mapping ✅

**Proves:** one operator-config field turns a DRA `DeviceClass` into a Kueue-countable resource — the
controller starts watching DeviceClasses and maps `gpu.nvidia.com` devices onto the classic
`nvidia.com/gpu` quota name, with **no** `TechPreviewNoUpgrade` and no K8s `DRAExtendedResource` gate.

Migrate to the DRA stack ([`../dra/poc.md`](../dra/poc.md) Stage 1: delete `ClusterPolicy` →
`NVIDIADriver` + `GPUCluster`, whole-GPU, DynamicMIG off). `nvidia.com/gpu` disappears; a `gpu.nvidia.com`
ResourceSlice with 8 devices appears. Then map the DeviceClass to a Kueue quota name on the operator config:

```bash
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=merge -p '{
  "spec":{"config":{"resources":{"deviceClassMappings":[
    {"name":"nvidia.com/gpu","deviceClassNames":["gpu.nvidia.com"]}
  ]}}}}'
oc rollout status deploy/kueue-controller-manager -n openshift-kueue-operator --timeout=120s
```
Patching `config` **restarts the controller**, which **auto-detects** the DRA capability — no feature-gate
editing. The Kueue DRA gates are default-on since Kueue 0.19 (`KueueDRAIntegration` for the
ResourceClaimTemplate path; `KueueDRAIntegrationExtendedResource`, `KueueDRAIntegrationPartitionableDevices`
for the extended/MIG paths).

**Validated live 2026-12-07** — the mapping landed in `config`, the controller came back
`Available=True Degraded=False`, loaded the DRA gates, and connected the DRA reconcile channel + a
DeviceClass informer:
```
# config now carries the mapping:
{"integrations":{"frameworks":["BatchJob","Pod","Deployment"]},"preemption":{"preemptionPolicy":"Classical"},
 "resources":{"deviceClassMappings":[{"deviceClassNames":["gpu.nvidia.com"],"name":"nvidia.com/gpu"}]}}

# controller log (debug):
msg="DRA mapper initialized from configuration"
msg="DRA reconcile channel connected"
msg="Caches populated"  type="*v1.DeviceClass"

# loaded feature gates (excerpt):
KueueDRAIntegration:true   KueueDRAIntegrationExtendedResource:true
KueueDRAIntegrationPartitionableDevices:true   KueueDRARejectWorkloadsWhenDRADisabled:true
```

## B2. Quota accounting over DRA claims ✅

**Proves:** the same ClusterQueue/LocalQueue machinery admits, queues, and drains workloads that request
GPUs through a **`ResourceClaimTemplate`** (not `resources.requests`) — Kueue translates the claim's device
`count` into the mapped `nvidia.com/gpu` quota and enforces it exactly as in Track A A1–A3 (admit →
over-budget queues with a precise reason → drains on release).

Setup — a tenant namespace, an **empty** `ResourceFlavor` (DRA devices aren't node-label-selected), a
ClusterQueue over the mapped resource, a LocalQueue, and a `ResourceClaimTemplate` for 3 whole GPUs:

> **⚠️ Gotcha (hit during validation):** a ClusterQueue must cover **every** resource its pods request, not
> only `nvidia.com/gpu`. A holder pod also requests cpu/memory, so a GPU-only `coveredResources` fails
> admission with `couldn't assign flavors to pod set main: resource memory unavailable in ClusterQueue` —
> the DRA mapping is correct (the workload shows `nvidia.com/gpu: 3`), the quota group is just incomplete.
> Cover `cpu`/`memory` alongside the mapped GPU resource, as in A0.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata: { name: kueue-dra, labels: { kueue.openshift.io/managed: "true" } }
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata: { name: dra-flavor }          # empty — DRA devices aren't node-label-selected
spec: {}
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: dra-cq }
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["cpu","memory","nvidia.com/gpu"]   # MUST cover cpu/memory too (see gotcha)
      flavors:
        - name: dra-flavor
          resources:
            - { name: cpu,            nominalQuota: "160" }
            - { name: memory,         nominalQuota: 1024Gi }
            - { name: nvidia.com/gpu, nominalQuota: "4" }    # the mapped DRA quota (4 whole GPUs)
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata: { name: dra-lq, namespace: kueue-dra }
spec: { clusterQueue: dra-cq }
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata: { name: gpu3-template, namespace: kueue-dra }
spec:
  spec:
    devices:
      requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 3 } }]
EOF
oc get clusterqueue dra-cq -o jsonpath='dra-cq Active={.status.conditions[?(@.type=="Active")].status}{"\n"}'  # True
```

Each Job references the claim via `spec.resourceClaims` + `containers[].resources.claims` — **no**
`resources.requests` GPU and **no** `hostPath` lib mount (a Job pod runs as the namespace default SA, which
the `privileged`/`hostmount` SCC would reject for a hostPath — see [`../dra/poc.md`](../dra/poc.md) §3; the
claim is what Kueue charges, so the sleeper need not run CUDA):

```bash
# dra-a: claim count 3 (fits the 4-GPU quota) → admits
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: dra-a, namespace: kueue-dra, labels: { kueue.x-k8s.io/queue-name: dra-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - name: gpu
          resourceClaimTemplateName: gpu3-template
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources:
            requests: { cpu: "1", memory: 2Gi }
            claims: [{ name: gpu }]
EOF
sleep 20
oc get clusterqueue dra-cq -o jsonpath='dra-cq gpu-used={.status.flavorsUsage[0].resources[?(@.name=="nvidia.com/gpu")].total} admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'

# dra-b: another count 3 (3+3 > 4) → queues with a precise reason (identical Job, renamed dra-b)
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: dra-b, namespace: kueue-dra, labels: { kueue.x-k8s.io/queue-name: dra-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - name: gpu
          resourceClaimTemplateName: gpu3-template
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources:
            requests: { cpu: "1", memory: 2Gi }
            claims: [{ name: gpu }]
EOF
sleep 15
WLB=$(oc get workloads -n kueue-dra -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | grep dra-b)
oc get workload "$WLB" -n kueue-dra -o jsonpath='{range .status.conditions[?(@.type=="QuotaReserved")]}dra-b QuotaReserved={.status} ({.reason}) {.message}{"\n"}{end}'

# drain: delete dra-a → dra-b admits immediately
oc delete job dra-a -n kueue-dra --wait=true
sleep 15
oc get workloads -n kueue-dra -o jsonpath='{range .items[*]}{.metadata.name} Admitted={.status.conditions[?(@.type=="Admitted")].status}{"\n"}{end}'
oc get clusterqueue dra-cq -o jsonpath='dra-cq gpu-used={.status.flavorsUsage[0].resources[?(@.name=="nvidia.com/gpu")].total} admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
```

**Validated live 2026-12-07** — admit → queue → drain, identical semantics to A1–A3 but over DRA claims
(Kueue mapped the RCT `count 3` → `nvidia.com/gpu: 3` on the workload podSet):
```
# admit — dra-a (count 3) admits; the DRA claim is allocated and bound to the pod:
job-dra-a-3f4dd  Admitted=True  QuotaReserved=True
dra-cq gpu-used=3 admitted=1 pending=0
pod dra-a-k4dq5  Running
resourceclaim dra-a-k4dq5-gpu-zsplz  reservedFor=dra-a-k4dq5

# queue — dra-b (another count 3) cannot fit (3+3 > 4):
dra-b QuotaReserved=False (Pending) couldn't assign flavors to pod set main: insufficient unused quota
  for nvidia.com/gpu in flavor dra-flavor, 2 more needed
dra-cq gpu-used=3 admitted=1 pending=1

# drain — delete dra-a → dra-b admits immediately:
job-dra-b-619ac  Admitted=True
dra-cq gpu-used=3 admitted=1 pending=0
```

**This is the concrete closure of the Kueue gap** both DRA docs flagged: the same ClusterQueue/LocalQueue
machinery (quota, queueing, cohorts, preemption, fair share) now governs **DRA** workloads.

## B3. What still needs a newer stack (roadmap)

| Capability | Needs | Status here (K8s 1.35) |
|---|---|---|
| Whole-GPU DRA quota in Kueue | Kueue DRA integration (op auto-enables) | ✅ **validated** |
| MIG **counter-based** DRA quota | `DynamicMIG` → `DRAPartitionableDevices` (TechPreview, **set here**) | ✅ **validated — see Track C below** |
| Classic-name bridge (`resources.requests` ↔ DRA) | K8s `DRAExtendedResource` gate | ⛔ **Beta in K8s 1.36** (we are 1.35) |

---

# Track C — DynamicMIG counter-based quota (MIG-on-DRA)

Track B charged quota by **device count** (one whole GPU = one unit). That model breaks for MIG: a
`1g.10gb` slice and a whole H100 are not interchangeable units. Track C closes that with Kueue's
**counter-based partitionable-device quota** — quota denominated in **GPU memory (Gi)**, charged from the
`consumesCounters` the NVIDIA DRA driver publishes once `DynamicMIG` is on. A slice then charges its real
memory, a whole GPU charges the whole chip, against one shared budget.

**Prerequisites (all satisfied on this cluster):** K8s ≥1.35 with the `DRAPartitionableDevices` feature
gate (here via the irreversible `TechPreviewNoUpgrade`, already set), a DRA driver in `DynamicMIG` mode
publishing `consumesCounters`, and Kueue's `KueueDRAIntegrationPartitionableDevices` gate (Beta, default-on
since Kueue 0.19 / our operator v1.5.1). `DynamicMIG` is **⊥ MPSSupport / time-slicing** — a node is one
mode at a time.

## C1. Enable DynamicMIG → the counter inventory appears ✅

**Proves:** flipping one driver gate re-publishes the GPU inventory as **partitionable devices** — each
physical chip advertises every possible MIG placement at once, linked by shared **counters** so overlapping
placements are mutually exclusive by arithmetic (no pre-carved static MIG geometry).

```bash
# gate already crossed; just flip the driver gate (MPS must be off — mutually exclusive)
oc patch gpucluster gpu-cluster --type=merge \
  -p '{"spec":{"draDriver":{"featureGates":{"DynamicMIG":true,"MPSSupport":false},"gpus":{}}}}'
# wait for the kubelet-plugin to re-announce, then inspect:
oc get resourceslices -o json | jq -r '.items[]|select(.spec.driver=="gpu.nvidia.com")|"\(.spec.devices|length) devices"'
# the per-chip shared counter set (on the 0-device "header" slice):
oc get resourceslice -o json | jq '[.items[]|select(.spec.driver=="gpu.nvidia.com" and (.spec.devices|length)==0)][0].spec.sharedCounters[0].counters'
# what a 1g.10gb vs a whole-GPU device each draw:
oc get resourceslice -o json | jq -r '[.items[].spec.devices[]?|select(.name|test("mig-1g10gb"))][0].consumesCounters[0].counters.memory.value'
```

**Validated live 2026-12-07** — inventory flipped from 8 whole-GPU devices to **9 `gpu.nvidia.com` slices**
(1 header with 0 devices + `sharedCounters`, + 8 chips × 26 logical devices). Per-chip counter set and the
memory each placement draws:
```
# header sharedCounters (per chip):
memory 81152Mi · multiprocessors 132 · copy-engines 8 · decoders 7 · jpeg-engines 7 · encoders 0 ·
ofa-engines 1 · memory-slice-0..7 (=1 each)

# consumesCounters.memory per placement:
whole GPU  = 81152Mi   (draws the ENTIRE set → no MIG can co-exist on that chip)
1g.10gb    =  9984Mi
2g.20gb    = 20096Mi
```
(The MIG placements are published **under the `gpu.nvidia.com` driver**, tagged `type == 'mig'`, not a
separate `mig.nvidia.com` driver slice — see [`../dra/poc.md`](../dra/poc.md) §8 for the full counter model
and the whole-GPU⊥MIG exclusion proof.)

## C2. Wire counter-based quota (`gpu-memory`) ✅

**Proves:** the operator maps a DRA **counter** (not a DeviceClass device-count) onto a Kueue quota name, so
`gpu.nvidia.com` and `mig.nvidia.com` claims both charge one **memory** budget.

```bash
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=merge -p '{
  "spec":{"config":{"resources":{"deviceClassMappings":[
    {
      "name":"gpu-memory",
      "deviceClassNames":["gpu.nvidia.com","mig.nvidia.com"],
      "sources":[
        {"type":"Counter","counter":{
          "name":"memory","driver":"gpu.nvidia.com",
          "deviceSelector":{"type":"CEL","cel":{"expression":"true"}}
        }}
      ]
    }
  ]}}}}'
oc rollout status deploy/kueue-controller-manager -n openshift-kueue-operator --timeout=120s
```

The schema (verified against the installed CRD, v1.5.1) is a **`sources[].{type: Counter, counter}`** shape
where `counter` requires all three of `name` (the counter key in `consumesCounters` — must match what the
driver publishes, here `memory`), `driver` (`gpu.nvidia.com`), and `deviceSelector` (`type: CEL`; `"true"`
= all devices under the mapped classes). `Capacity` is the other source type (flat device capacity).

> **⚠️ Caveat (validated):** after this patch the operator config reports **`Degraded=True
> (MissingDependencies): DRA Partitionable Devices requires the DRAPartitionableDevices K8s feature gate to
> be enabled`** — even though the gate **is** enabled (`oc get featuregate cluster -o
> jsonpath='{.status.featureGates[0].enabled[*].name}'` lists `DRAPartitionableDevices`) and quota
> accounting works end-to-end. On OpenShift the gate arrives bundled in `TechPreviewNoUpgrade`, and the
> operator's dependency self-check does not detect it, so `Degraded` is a **cosmetic false-negative** here.
> `Available=True`, the ClusterQueue goes `Active=True`, and charging is correct (C3) — do not block on the
> `Degraded` flag. It **does propagate** to the RHOAI DSC as **`KueueReady=False`** (same
> `MissingDependencies` message), so expect that while the counter mapping is in place; removing the mapping
> clears both. (Do **not** also expose the same DeviceClass through an ExtendedResource mapping — Kueue
> warns that overlapping accounting paths double-count.)

## C3. Admit / queue / drain — by memory, and proportional to silicon ✅

**Proves:** the same admit→queue→drain machinery (A1–A3 / B2) now runs over **memory counters**, and a MIG
slice charges a *fraction* of what a whole GPU does against the **same** `gpu-memory` budget — the thing
device-count quota cannot express.

Setup — namespace, empty flavor, a `gpu-memory` ClusterQueue budgeted at **30Gi** (cpu/memory covered too,
per the B2 gotcha), a LocalQueue, and ResourceClaimTemplates that select MIG profiles via CEL on the
`mig.nvidia.com` DeviceClass (plus a whole-GPU template):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata: { name: kueue-mig, labels: { kueue.openshift.io/managed: "true" } }
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata: { name: mig-flavor }          # empty — DRA devices aren't node-label-selected
spec: {}
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata: { name: mig-cq }
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["cpu","memory","gpu-memory"]   # cover cpu/memory too (B2 gotcha)
      flavors:
        - name: mig-flavor
          resources:
            - { name: cpu,        nominalQuota: "160" }
            - { name: memory,     nominalQuota: 1024Gi }
            - { name: gpu-memory, nominalQuota: 30Gi }   # the counter budget — GPU memory, not devices
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata: { name: mig-lq, namespace: kueue-mig }
spec: { clusterQueue: mig-cq }
---
apiVersion: resource.k8s.io/v1                           # 3 × 1g.10gb slices
kind: ResourceClaimTemplate
metadata: { name: mig-3g, namespace: kueue-mig }
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: mig.nvidia.com
            count: 3
            selectors:
              - cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'" }
---
apiVersion: resource.k8s.io/v1                           # 1 × 1g.10gb slice
kind: ResourceClaimTemplate
metadata: { name: mig-1g, namespace: kueue-mig }
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: mig.nvidia.com
            count: 1
            selectors:
              - cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'" }
---
apiVersion: resource.k8s.io/v1                           # 1 × whole GPU
kind: ResourceClaimTemplate
metadata: { name: whole-gpu, namespace: kueue-mig }
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: gpu.nvidia.com
            count: 1
            selectors:
              - cel: { expression: "device.attributes['gpu.nvidia.com'].type == 'gpu'" }
EOF
oc get clusterqueue mig-cq -o jsonpath='mig-cq Active={.status.conditions[?(@.type=="Active")].status}{"\n"}'  # True
```

Each Job is the B2 sleeper shape — references the claim via `resourceClaims` + `containers[].resources.claims`,
no GPU `resources.requests`, no `hostPath` (SA/SCC trap). Submit the three Jobs in order; each block's read
produces one line of the capture below.

```bash
# --- admit: mig-a = 3 × 1g.10gb (29952Mi ≤ 30Gi) ---
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: mig-a, namespace: kueue-mig, labels: { kueue.x-k8s.io/queue-name: mig-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      resourceClaims: [{ name: gpu, resourceClaimTemplateName: mig-3g }]
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi }, claims: [{ name: gpu }] }
EOF
sleep 20
oc get workloads -n kueue-mig -o jsonpath='{range .items[*]}{.metadata.name} Admitted={.status.conditions[?(@.type=="Admitted")].status}{"\n"}{end}'
oc get clusterqueue mig-cq -o jsonpath='mig-cq gpu-memory used={.status.flavorsUsage[0].resources[?(@.name=="gpu-memory")].total} admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'

# --- queue: mig-b = 1 × 1g.10gb (29952 + 9984 > 30720Mi → Pending) ---
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: mig-b, namespace: kueue-mig, labels: { kueue.x-k8s.io/queue-name: mig-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      resourceClaims: [{ name: gpu, resourceClaimTemplateName: mig-1g }]
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi }, claims: [{ name: gpu }] }
EOF
sleep 15
WLB=$(oc get workloads -n kueue-mig -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | grep mig-b)
oc get workload "$WLB" -n kueue-mig -o jsonpath='mig-b QuotaReserved={.status.conditions[?(@.type=="QuotaReserved")].status} ({.status.conditions[?(@.type=="QuotaReserved")].reason}) {.status.conditions[?(@.type=="QuotaReserved")].message}{"\n"}'

# --- proportional headline: a WHOLE GPU charges the full chip (81152Mi) against the SAME quota ---
cat <<'EOF' | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: wholegpu-x, namespace: kueue-mig, labels: { kueue.x-k8s.io/queue-name: mig-lq } }
spec:
  parallelism: 1
  completions: 1
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      resourceClaims: [{ name: gpu, resourceClaimTemplateName: whole-gpu }]
      containers:
        - name: hold
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command: ["sh","-c","sleep 1200"]
          resources: { requests: { cpu: "1", memory: 2Gi }, claims: [{ name: gpu }] }
EOF
sleep 15
WLW=$(oc get workloads -n kueue-mig -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | grep wholegpu)
oc get workload "$WLW" -n kueue-mig -o jsonpath='wholegpu-x QuotaReserved={.status.conditions[?(@.type=="QuotaReserved")].status} ({.status.conditions[?(@.type=="QuotaReserved")].reason}) {.status.conditions[?(@.type=="QuotaReserved")].message}{"\n"}'

# --- drain: delete mig-a → mig-b admits, usage back to one slice ---
oc delete job mig-a -n kueue-mig --wait=true
sleep 15
oc get workloads -n kueue-mig -o jsonpath='{range .items[*]}{.metadata.name} Admitted={.status.conditions[?(@.type=="Admitted")].status}{"\n"}{end}'
oc get clusterqueue mig-cq -o jsonpath='mig-cq gpu-memory used={.status.flavorsUsage[0].resources[?(@.name=="gpu-memory")].total} admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
```

**Validated live 2026-12-07:**
```
# admit — mig-a (3 × 1g.10gb) → charged 3 × 9984Mi:
job-mig-a-16e13  Admitted=True
mig-cq gpu-memory used=29952Mi admitted=1 pending=0

# queue — mig-b (1 × 1g.10gb) cannot fit (29952 + 9984 > 30720Mi):
mig-b QuotaReserved=False (Pending) couldn't assign flavors to pod set main:
  insufficient unused quota for gpu-memory in flavor mig-flavor, 9Gi more needed

# proportional headline — a WHOLE GPU charges the full chip against the SAME quota:
wholegpu-x QuotaReserved=False (Pending) couldn't assign flavors to pod set main:
  insufficient quota for gpu-memory in flavor mig-flavor, current podset request (81152Mi) > maximum capacity (30Gi)
#   → 1g.10gb = 9984Mi vs whole H100 = 81152Mi (~8×), both billed to gpu-memory. Device-count quota
#     would have charged each "1 device" — the whole point of counters.

# drain — delete mig-a → mig-b admits, usage back to one slice:
job-mig-b-f3ce4  Admitted=True
mig-cq gpu-memory used=9984Mi admitted=1 pending=1   # (wholegpu-x stays pending — 81152Mi can't fit 30Gi)
```

**This is the MIG-on-DRA closure:** Kueue turns on-demand, hardware-isolated MIG slices
([`../dra/poc.md`](../dra/poc.md) Stage 3) into a **metered, memory-budgeted, multi-tenant** service — the
I-grade isolation boundary (MIG) governed by the same quota/queue/borrow/preempt plane as whole GPUs.

---

## Maturity matrix

| Capability | Status |
|---|---|
| `ClusterQueue`/`LocalQueue`/`ResourceFlavor`, `nvidia.com/gpu` quota | **GA** |
| Cohort **borrowing** (`cohortName`, `borrowingLimit`/`lendingLimit`) | **GA** |
| **Preemption / reclaim** (`reclaimWithinCohort`, `withinClusterQueue`) | **GA** |
| **Weighted fair sharing** (`preemptionPolicy: FairSharing` + `fairSharing.weight`) | **GA** |
| `WorkloadPriorityClass` | **GA** |
| **DRA-in-Kueue** whole-GPU quota (`deviceClassMappings` + ResourceClaimTemplate) | **GA / shipped**, Kueue 0.19+/RHBoK 1.4+ |
| **MIG counter-based DRA quota** (`sources: Counter` → memory Gi) | **validated here (Track C)** — Beta/default-on Kueue 0.19+; needs `DRAPartitionableDevices` (set) |
| K8s `DRAExtendedResource` classic-name bridge | **Beta K8s 1.36** |
| RHOAI embedded Kueue (`Managed`) | **removed in 3.0 / rejected at runtime** — use `Unmanaged` |

## Negative / caveat matrix (first-class results)

| Boundary | Status | Note |
|---|---|---|
| `cohort` (old field) on v1beta2 CQ | **rejected** | use `cohortName`; else "borrowingLimit must be nil when cohort is empty" |
| Framework without its operator (JobSet/Ray/PyTorch) | **config Degraded** | `MissingDependencies`; enable only installed frameworks ([`deploy.md`](./deploy.md)) |
| Fair sharing without per-CQ `reclaimWithinCohort` | **no convergence** | global `FairSharing` is necessary-not-sufficient |
| `borrowWithinCohort` + fair sharing | **incompatible** | documented exclusivity |
| **Shared cohorts in RHOAI** | **not Red Hat-supported** | the operator implements them; cross-tenant cohorts here are a *capability* demo |
| DRA device preemption by priority (without Kueue) | **not possible** | DRA devices non-preemptible ([`../dra/poc.md`](../dra/poc.md) §B3) — Kueue adds admission-layer preemption |
| MIG-on-DRA Kueue quota without the gate | **blocked** | needs `DRAPartitionableDevices`/TechPreview — **validated *with* the gate: Track C** |
| Counter-quota config CR shows `Degraded` | **cosmetic (works)** | `MissingDependencies: DRAPartitionableDevices` self-check false-negatives on OCP's bundled gate; `Available=True`, CQ `Active`, charging correct (Track C C2) |

## GPUaaS mapping

| GPUaaS control | Kueue mechanism | Track |
|---|---|---|
| Per-tenant GPU budget | `ClusterQueue` nominalQuota | A / B |
| Self-service submission | `LocalQueue` + `kueue.x-k8s.io/queue-name` | A / B |
| Back-pressure vs over-commit | admission webhook / queueing | A |
| Elastic sharing of idle GPUs | cohort borrowing | A |
| Guaranteed floor per tenant | nominal + `reclaimWithinCohort` reclaim | A |
| Weighted tiers (gold/silver/bronze) | `fairSharing.weight` + `WorkloadPriorityClass` | A |
| Works under DRA (attribute-based) selection | `deviceClassMappings` + ResourceClaimTemplate | B |
| Hard isolation of a slice, metered by memory | **MIG** ([`../mig/poc.md`](../mig/poc.md)) + DRA `DynamicMIG` + `gpu-memory` counter quota | **C** |
| Metering/entitlement audit | `Workload` conditions + ClusterQueue usage | A / B / C |

**The three dimensions together:** **MIG** = hardware isolation boundary; **DRA** = attribute-based device
selection + inventory; **Kueue** = multi-tenant admission, quota, borrowing, preemption and fair-share. A
production GPUaaS entitlement plane uses all three — Kueue turns raw GPU capacity into tenant-fair, queued,
metered **service**.

---

## Validation provenance

**Track A re-validated end-to-end live on 2026-12-06**, and **Track B re-run live on 2026-12-07** (on the
recreated H100 node), on OCP 4.22.22 / K8s 1.35.9 with the **Red Hat build of Kueue operator v1.5.1** (CRDs
`kueue.x-k8s.io/v1beta2`), RHOAI 3.5.4 wired `Unmanaged` (`KueueReady=True`), cert-manager v1.20.1.
(Originally validated 2026-12-01 on operator v1.5.0; subsequent re-runs reproduced every result identically
— only per-run object-name hashes differ.)

- **Track A** (device-plugin, `nvidia.com/gpu: 8`): A1 admit (`job-a` 4-GPU → reserved 4), A2 queue (`job-b`
  6-GPU → Pending, "insufficient unused quota … 2 more needed"), A3 drain (delete `job-a` → `job-b` admits,
  reserved 6), A4 priority (high-prio 1000 admits, low-prio 100 stays Pending), A6 cohort borrow (team-a 6-GPU
  → `borrowed=2`), A7 reclaim (team-b's guaranteed claim preempts team-a, `InCohortReclamation`), A8 weighted
  fair-share (both burst, converged **6:2**, `weightedShare` 250:250).
- **Track B** (whole-GPU DRA, `deviceClassMappings` `nvidia.com/gpu ← gpu.nvidia.com`) — **re-run live
  2026-12-07** on the recreated H100 node: migrated device-plugin → whole-GPU DRA (8 `gpu.nvidia.com`
  devices, `nvidia.com/gpu` gone), B1 mapping accepted (controller `Available=True`, `KueueDRAIntegration`
  on, "DRA reconcile channel connected", DeviceClass informer up), B2 `dra-a` (RCT count 3) → Admitted
  `gpu-used=3` with the claim `reservedFor` the pod, `dra-b` → Pending (`insufficient unused quota … 2 more
  needed`), delete `dra-a` → `dra-b` admits. Fixed a doc bug in passing: `dra-cq` must cover `cpu`/`memory`
  as well as the mapped `nvidia.com/gpu` (a GPU-only group fails admission with `resource memory
  unavailable`). Then reverted to device-plugin (`nvidia.com/gpu: 8`), mapping removed.
- **Track C** (DynamicMIG counter-based quota) — **validated live 2026-12-07**: flipped `DynamicMIG: true`
  → inventory became **9 `gpu.nvidia.com` slices** (1 header + 8×26) with per-chip `sharedCounters`
  (`memory 81152Mi`, `multiprocessors 132`, `memory-slice-0..7`, …) and `consumesCounters` (`1g.10gb`
  9984Mi, `2g.20gb` 20096Mi, whole-GPU 81152Mi). Wired a `gpu-memory` counter mapping
  (`sources: [{type: Counter, counter:{name: memory, driver: gpu.nvidia.com, deviceSelector CEL}}]`, both
  `gpu.nvidia.com` + `mig.nvidia.com`). On a 30Gi `gpu-memory` budget: `mig-a` (3×`1g.10gb`) → Admitted,
  `used 29952Mi`; `mig-b` (1×`1g.10gb`) → Pending (`insufficient unused quota for gpu-memory … 9Gi more
  needed`); `wholegpu-x` (whole GPU) → Pending (`request (81152Mi) > maximum capacity (30Gi)`) — proving a
  slice bills 9984Mi vs a whole chip 81152Mi against the **same** quota; delete `mig-a` → `mig-b` admits.
  **Caveat:** the config CR reports `Degraded=True (MissingDependencies: DRAPartitionableDevices)` despite
  the gate being enabled and charging working — a cosmetic operator self-check false-negative on OCP's
  bundled gate. Left the cluster in **DynamicMIG DRA mode** with the `gpu-memory` mapping in place.

## Cleanup

```bash
# Track A / B / C test objects
oc delete namespace kueue-poc team-a team-b kueue-dra kueue-mig --ignore-not-found
oc delete clusterqueue poc-cq team-a-cq team-b-cq dra-cq mig-cq --ignore-not-found
oc delete cohort gpu-cohort --ignore-not-found
oc delete resourceflavor gpu-h100 dra-flavor mig-flavor --ignore-not-found
oc delete workloadpriorityclass high-prio low-prio --ignore-not-found
# Remove the Kueue DRA/counter mapping (reverting to device-plugin or whole-GPU)
oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator --type=json \
  -p '[{"op":"remove","path":"/spec/config/resources"}]' 2>/dev/null || true
# Track C only: turn DynamicMIG back off (back to whole-GPU DRA)
oc patch gpucluster gpu-cluster --type=merge \
  -p '{"spec":{"draDriver":{"featureGates":{"DynamicMIG":false},"gpus":{}}}}' 2>/dev/null || true
```
The **Kueue operator + RHOAI `Unmanaged` wiring are left installed** — idle Kueue has no cost and is the
GPUaaS admission substrate. Revert the GPU stack to device-plugin per [`../dra/poc.md`](../dra/poc.md) §12
(confirm `nvidia.com/gpu: 8`). **Stopped ≠ free** — the H100 node bills in any GPU mode; only deleting the
instance saves cost.

## References

- Kueue: [ClusterQueue](https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/) ·
  [ResourceFlavor](https://kueue.sigs.k8s.io/docs/concepts/resource_flavor/) ·
  [LocalQueue](https://kueue.sigs.k8s.io/docs/concepts/local_queue/) ·
  [cohort](https://kueue.sigs.k8s.io/docs/concepts/cohort/) ·
  [preemption](https://kueue.sigs.k8s.io/docs/concepts/preemption/) ·
  [fair sharing](https://kueue.sigs.k8s.io/docs/concepts/fair_sharing/) ·
  [DRA](https://kueue.sigs.k8s.io/docs/concepts/dynamic_resource_allocation/)
- Red Hat: [GPUaaS with Kueue (2026-06-29)](https://developers.redhat.com/articles/2026/06/29/implement-gpu-as-a-service-kueue) ·
  [Kueue + DRA (2026-10-02)](https://developers.redhat.com/articles/2026/10/02/smarter-gpu-sharing-how-red-hat-build-of-kueue-works-with-dynamic-resource-allocation) ·
  [RHBoK 4.22 docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ai_workloads/red-hat-build-of-kueue)
- In-repo: Install [`deploy.md`](./deploy.md) · DRA [`../dra/poc.md`](../dra/poc.md) · MIG [`../mig/poc.md`](../mig/poc.md)
</content>
