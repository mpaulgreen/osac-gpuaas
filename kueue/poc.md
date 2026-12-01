# Kueue for GPUs on OpenShift — Research Notes (Phase 1)

> **TL;DR:** Kueue adds the **admission / quota / queueing** layer that MIG and DRA lack. MIG gives
> hardware isolation; DRA gives attribute-based selection; **Kueue decides *whose* workload runs *when*
> under a shared GPU budget.** A `ResourceFlavor` maps quota to the GPU nodes, a `ClusterQueue` holds the
> `nvidia.com/gpu` budget, a `LocalQueue` exposes it per namespace, and jobs are **suspended by a webhook
> until quota is free**. All validated on the device-plugin GPU path (`nvidia.com/gpu: 8`), where Kueue
> GPU quota is GA today.

**GPUaaS connection**: Kueue is the **entitlement + scheduling** layer of GPUaaS. ClusterQueues are
tenant GPU budgets; LocalQueues are the per-tenant submission handle; `WorkloadPriorityClass` encodes
tenant tiers; the admission webhook is the enforcement point. This is the piece both DRA docs flagged as
missing ([`../dra/poc.md`](../dra/poc.md) Finding 7, [`../dra/phase2.md`](../dra/phase2.md) §D) — here it
is runnable because the cluster is in device-plugin mode and `nvidia.com/gpu` is a real quota resource.

---

## Prerequisites

- Kueue installed + RHOAI wired per [`deploy.md`](./deploy.md): operator **v1.5.0**, CRDs
  `kueue.x-k8s.io/v1beta2`, RHOAI DSC `kueue` = `Unmanaged`, config `preemptionPolicy: Classical`.
- **Device-plugin GPU mode** — `nvidia.com/gpu: 8` allocatable, ClusterPolicy `ready`. (DRA mode removes
  `nvidia.com/gpu`; Kueue-over-DRA is [`phase2.md`](./phase2.md) Track B.)
- GPU node `ocp-h200-0`: 160 vCPU / 1792Gi / 8×H100 80GB, **no taints**, label
  `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`.

> **Validated on:** OCP 4.22.22 / K8s 1.35.9, Kueue operator v1.5.0, 2026-12-01.

---

## The Kueue mental model

Four objects carry the whole system:

1. **`ResourceFlavor` — what kind of node a quota applies to.** A named class selected by `nodeLabels`
   (and optional `nodeTaints`/`tolerations`). For GPUs, select the GPU nodes by the GPU-Operator label
   `nvidia.com/gpu.product`. Our node has no taints, so no toleration is needed.
2. **`ClusterQueue` — the quota pool (cluster-scoped).** `resourceGroups[].coveredResources` lists the
   resources it governs (`cpu`, `memory`, `nvidia.com/gpu`); each flavor gives a `nominalQuota` per
   resource. A workload is admitted only if its requests fit the unused quota (plus cohort borrowing —
   [`phase2.md`](./phase2.md)).
3. **`LocalQueue` — the namespaced handle.** Points at one ClusterQueue; tenants submit to it via the
   `kueue.x-k8s.io/queue-name` label. Namespaces must opt in with `kueue.openshift.io/managed=true`.
4. **`Workload` — the admission unit.** Auto-created per Job; the webhook sets `suspend: true`, Kueue
   holds it until the LocalQueue→ClusterQueue has quota, then flips `suspend: false` to run it.

```
  Admin ──▶ ResourceFlavor (node class)   +   ClusterQueue (nvidia.com/gpu budget)
                                                     │  cohort / preemption (phase2)
  Tenant ──▶ LocalQueue (namespace) ──────────────────┘
       submit Job (label kueue.x-k8s.io/queue-name) ──▶ webhook suspends ──▶ Workload
                                                              │ fits quota?
                                              Pending ◀───────┴──────▶ Admitted (suspend:false → runs)
```

---

## Setup — flavor, ClusterQueue, LocalQueue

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

---

## Findings

### Finding 1 — GPU quota admission (the happy path) ✅

A Job carrying the `kueue.x-k8s.io/queue-name` label is suspended by the webhook, admitted when quota
fits, then resumed. A 4-GPU request against an 8-GPU ClusterQueue is admitted immediately.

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
```

**Validated result:** the Workload shows `Admitted=True`, reserved in `poc-cq`, pod `Running`. No
`suspend: true` was set by hand — the webhook did it and then resumed the Job on admission.

```
NAME              QUEUE    ADMITTED   RESERVED
job-job-a-98de7   poc-lq   True       poc-cq
```

### Finding 2 — Queueing: over-budget workloads wait, with a precise reason ✅

With 4 of 8 GPUs used, a 6-GPU Job cannot fit (4 used + 6 = 10 > 8) and — with no cohort to borrow from —
**stays Pending** rather than being rejected or force-scheduled.

**Validated result** (`job-b`, 6 GPU):
```
QuotaReserved=False: couldn't assign flavors to pod set main:
  insufficient unused quota for nvidia.com/gpu in flavor gpu-h100, 2 more needed
```
ClusterQueue: `admitted=1 pending=1`. The quota is charged **at admission**, not at pod creation, so a
tenant cannot over-commit speculatively.

### Finding 3 — Queue drains on release (FIFO admission) ✅

Deleting `job-a` frees 4 GPUs; the pending `job-b` is admitted automatically.

**Validated result:** after `oc delete job job-a`, `job-b` flips to `Admitted=True`, ClusterQueue
`gpu-reserved=6 admitted=1 pending=0`. No manual nudge — the Kueue controller re-evaluates the queue when
quota frees.

### Finding 4 — `WorkloadPriorityClass` — tenant-tier admission order ✅

Workload-level priority (independent of pod `PriorityClass`) decides **admission order** when workloads
compete for scarce quota.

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
# Jobs carry: labels: { kueue.x-k8s.io/queue-name: poc-lq, kueue.x-k8s.io/priority-class: high-prio }
```

**Validated result:** with an 8-GPU blocker holding the queue and two 6-GPU waiters queued (only one can
fit at a time), freeing the blocker admitted the **high-prio (1000)** waiter and left the **low-prio
(100)** one Pending:
```
NAME                    PRIO   ADMITTED
job-waiter-high-54c3a   1000   True
job-waiter-low-1354b    100    <none>
```
Priority orders the queue; it does **not** by itself preempt an already-running lower-tier workload —
that needs preemption config ([`phase2.md`](./phase2.md) §preemption).

### Finding 5 — Observability ✅

```bash
oc get workloads -n kueue-poc \
  -o custom-columns='NAME:.metadata.name,QUEUE:.spec.queueName,ADMITTED:.status.conditions[?(@.type=="Admitted")].status'
oc get clusterqueue poc-cq \
  -o jsonpath='admitted={.status.admittedWorkloads} pending={.status.pendingWorkloads}{"\n"}'
oc get clusterqueue poc-cq \
  -o jsonpath='{.status.flavorsReservation[0].resources[?(@.name=="nvidia.com/gpu")].total}{"\n"}'  # GPUs reserved
```
Every admission decision is a `Workload` condition (`QuotaReserved`, `Admitted`, `Evicted`,
`Finished`) with a human-readable message — the audit trail for a GPUaaS metering/entitlement layer.

---

## Validation Summary (2026-12-01)

| Check | Result | Evidence |
|---|---|---|
| Operator install + RHOAI `Unmanaged` delegation | ✅ | `KueueReady=True`, config CR `Available=True` ([`deploy.md`](./deploy.md)) |
| ResourceFlavor + ClusterQueue + LocalQueue | ✅ | ClusterQueue `Active=True` |
| GPU quota admission (4 GPU) | ✅ | `job-a` Admitted, pod Running |
| Queueing (6 GPU over remaining quota) | ✅ | Pending: "insufficient unused quota … 2 more needed" |
| Quota charged at admission, not pod create | ✅ | `pending=1` before any pod binds |
| Queue drains on release | ✅ | delete `job-a` → `job-b` admits, `gpu-reserved=6` |
| Suspend→resume via webhook | ✅ | no manual `suspend`; webhook set+cleared it |
| `WorkloadPriorityClass` ordering | ✅ | high-prio(1000) admits before low-prio(100) under contention |

---

## Implications for GPUaaS

| GPUaaS need | Kueue mechanism (Phase 1) |
|---|---|
| **Per-tenant GPU budget** | `ClusterQueue` `nominalQuota` for `nvidia.com/gpu` |
| **Self-service submission** | `LocalQueue` + `kueue.x-k8s.io/queue-name` label |
| **Back-pressure instead of over-commit** | admission webhook suspends over-budget jobs |
| **Tenant tiers (gold/silver/bronze)** | `WorkloadPriorityClass` values |
| **Metering/entitlement audit** | `Workload` conditions + ClusterQueue usage status |

Phase 1 proves the single-queue fundamentals. **[`phase2.md`](./phase2.md)** builds the multi-tenant
system on top: cohorts & borrowing, preemption/reclaim, weighted fair sharing, and the **DRA-in-Kueue**
bridge that closes [`../dra/phase2.md`](../dra/phase2.md) §D.

## Cleanup

```bash
oc delete namespace kueue-poc
oc delete clusterqueue poc-cq ; oc delete resourceflavor gpu-h100
oc delete workloadpriorityclass high-prio low-prio
```

## References

- [Kueue — ClusterQueue](https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/) ·
  [ResourceFlavor](https://kueue.sigs.k8s.io/docs/concepts/resource_flavor/) ·
  [LocalQueue](https://kueue.sigs.k8s.io/docs/concepts/local_queue/) ·
  [WorkloadPriorityClass](https://kueue.sigs.k8s.io/docs/concepts/workload_priority_class/) ·
  [Run a Job](https://kueue.sigs.k8s.io/docs/tasks/run/jobs/)
- [Implement GPU-as-a-Service with Kueue (Red Hat, 2026-06-29)](https://developers.redhat.com/articles/2026/06/29/implement-gpu-as-a-service-kueue)
- Install: [`deploy.md`](./deploy.md) · Deep dive: [`phase2.md`](./phase2.md) ·
  DRA: [`../dra/poc.md`](../dra/poc.md) · MIG: [`../mig/poc.md`](../mig/poc.md)
