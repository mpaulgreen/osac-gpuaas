# DRA for GPUs on OpenShift — Progressive PoC & Reference

> **TL;DR:** DRA provides attribute-based GPU scheduling; MIG provides hardware isolation. Together they enable fine-grained multi-tenant GPU allocation without node-level label management. The full DRA stack replaces `ClusterPolicy` with TWO CRs — `NvidiaDriver` (kernel driver, built in-cluster by the OCP Driver Toolkit, no NGC credentials) + `GPUCluster` (DRA driver + DCGM); switching `ClusterPolicy` → this stack is a **one-way migration**. This guide is a single progressive path on **this** cluster (OCP 4.22.22, GPU Operator v26.7.3): it is **already migrated to the DRA stack in whole-GPU mode**, so you start at Stage 1, run all the **gate-independent** multi-tenant work (Stage 2) on the still-upgradeable cluster, and cross the **irreversible `TechPreviewNoUpgrade` gate** only when you want MIG-on-DRA (Stage 3).

**GPUaaS connection**: DRA is the discovery and selection layer beneath the entitlement controller. ResourceSlices replace manual GPU counting; DeviceClasses map to SKU tiers; ResourceClaims are what workloads submit. Stage 1 answers "can the scheduler pick the right device?"; Stage 2 answers the operator questions — "can two tenants safely *share* one GPU, can I *cap* a tenant, can I allocate *multiple* GPUs with topology constraints, how does DRA coexist with the `nvidia.com/gpu` world Kueue/RHOAI still speak?"; Stage 3 adds MIG hardware isolation on top, carved on demand.

---

## Starting state (this cluster, as of 2026-12-04)

| Aspect | Value |
|---|---|
| OCP / K8s | **4.22.22 / 1.35.9** |
| GPU Operator | **v26.7.3** (channel `v26.7`) — already at the DRA-capable version |
| GPU stack now | **`GPUCluster` `gpu-cluster` + `NVIDIADriver` `gpu-driver` (DRA), whole-GPU mode** — migrated from ClusterPolicy 2026-12-04 |
| Inventory | `gpu.nvidia.com` ResourceSlice (8 × H100 devices) + `compute-domain.nvidia.com` (2, multi-node NVLink — unused on 1 node) |
| `nvidia.com/gpu` | **gone** in DRA mode (also no toolkit / GFD / MIG Manager / `nvidia` RuntimeClass) |
| Driver | 595.91.07, rebuilt in-cluster via OCP DTK |
| **FeatureSet** | **default (empty)** — `TechPreviewNoUpgrade` **NOT set** |
| `DynamicMIG` | **off** → no `mig.nvidia.com` slice yet |
| DeviceClasses | auto only: `gpu.nvidia.com`, `mig.nvidia.com`, `vfio.gpu.nvidia.com`, `compute-domain-*` |
| Node | 1 × `gx3d-160x1792x8h100` (`ocp-h200-0`), 8 × H100 80GB HBM3 |

> **Login:** `source ~/.ibmcloud-h200-env && export KUBECONFIG="$INSTALL_DIR/auth/kubeconfig"`

This means **Stage 1 (migration to whole-GPU DRA) is already done** — you resume at verifying it and
exercising claims. The decisive fact for ordering the rest: `TechPreviewNoUpgrade` is **purely additive**
(it enables `DRAPartitionableDevices` and permanently blocks upgrades — it removes no capability), so
**Stage 2 runs now** on the upgradeable cluster and only **Stage 3** needs the irreversible gate.

---

## 1. The DRA mental model

Five ideas carry the whole system.

1. **Drivers publish inventory; the scheduler shops from it.** The NVIDIA DRA driver (`gpu.nvidia.com` + `mig.nvidia.com`) enumerates hardware per node into **`ResourceSlice`** objects — one logical *device* per entry, each with structured **attributes** (architecture, product, UUID, MIG `profile`, …) and **capacity** (memory, engines). This is the *only* place the scheduler learns what exists — no node labels, no device-plugin counts.
2. **Admins define categories; CEL is the query language.** A **`DeviceClass`** is a named category with CEL *selectors* over device attributes ("any `Hopper` GPU", "a `mig.nvidia.com` device whose `profile == '1g.10gb'`"). DeviceClasses are cluster-scoped, authored by admin/driver.
3. **Workloads request; they never name hardware.** A **`ResourceClaim`** asks for devices by `DeviceClass` (+ optional per-request CEL), with a `count` or `allocationMode: All`. A **`ResourceClaimTemplate`** stamps one claim *per pod* (GC'd with the pod) — the right choice for Deployments/Jobs; a standalone `ResourceClaim` is shared and lives until deleted.
4. **Allocation happens at pod-scheduling time, atomically, and is not preemptible.** The scheduler picks a node satisfying *all* of a pod's claims at once (delayed / `WaitForFirstConsumer`), writes `status.allocation`, and records the pod in `status.reservedFor` (max **256** consumers). **The scheduler does not preempt DRA devices** — a higher-priority pod needing a busy GPU stays `Pending` until it frees. The single most important fairness fact for multi-tenant design (§B3).
5. **Vendor knobs ride in opaque config.** Anything Kubernetes doesn't understand — sharing strategy, MPS thread %, MIG hints — travels in a `config[].opaque` block keyed to the driver (`driver: gpu.nvidia.com`, `kind: GpuConfig`); kube passes it through, the driver wires the device into the container via CDI.

```
  Admin ──defines──▶ DeviceClass (CEL)           Driver ──publishes──▶ ResourceSlice (devices+attrs)
                          │                                                   │
  Tenant ──submits──▶ ResourceClaim ──┐                                       ▼
       (DeviceClass + CEL + count)    ▼                 ┌──────── kube-scheduler ────────┐
                                                        │ evaluate CEL over slice devices │
                                                        │ pick node satisfying ALL claims │
                                                        │ write allocation + reservedFor  │
                                                        └───────────────┬─────────────────┘
                                                                        ▼
                                        kubelet + DRA driver prepare device (CDI) ─▶ Pod runs
```

**Lifecycle corollaries.** Template-generated claims are deleted when the pod ends; a standalone claim persists until the last reservation clears. When draining the node, **drain the DRA driver last** — drained before the claim-holding pods, it cannot *un-prepare* devices.

---

## 2. Feature-gate maturity — and what is actually on *this* cluster

DRA is a GA *core* plus a dozen sub-features at different maturities, split across **two gate systems**:
Kubernetes feature gates (set by the OCP FeatureSet) and **NVIDIA DRA driver** gates (set via
`GPUCluster.spec.draDriver.featureGates`, rendered as the driver's `FEATURE_GATES` env).

**This cluster is on the default FeatureSet — `DRAPartitionableDevices` is NOT on yet.** The table's
middle column is what that costs you today:

| K8s gate / capability | Stage in 1.35 | Reachable here | Notes |
|---|---|---|---|
| `DynamicResourceAllocation` (core `resource.k8s.io/v1`) | **GA, locked-on** | ✅ now | the whole framework |
| `DRAAdminAccess` (privileged inspect) | **Beta, on** | ✅ now | operator troubleshooting (§B2) |
| `DRAPrioritizedList` (`firstAvailable`) | **Beta, on** | ✅ now | graceful degradation (§A5) |
| `DRAResourceClaimDeviceStatus` | **Beta, on** | ✅ now | observability |
| `DRAPartitionableDevices` (counters → DynamicMIG) | **Alpha** | ⏳ **only after the gate** | MIG-on-DRA (Stage 3); bundled into `TechPreviewNoUpgrade` |
| `DRADeviceTaints` / `DRADeviceTaintRules` | **Alpha** | ❌ **never on 4.22** | would drain one GPU/slice (§B4) |
| `DRAExtendedResource` (classic limits ↔ DRA) | **Alpha** | ❌ **never on 4.22** | the Kueue bridge (§D1) |
| `DRAConsumableCapacity` (fractional share) | **Alpha** | ❌ **never on 4.22** | independent-pod sharing (§A3), `distinctAttribute` (§C2) |
| `DRADeviceBindingConditions` | **Alpha** | ❌ never on 4.22 | fabric-attached devices (N/A for local GPUs) |

> **"Never on 4.22" vs "after the gate":** enabling an individual alpha gate needs the `CustomNoUpgrade`
> FeatureSet. `TechPreviewNoUpgrade` bundles exactly **one** DRA alpha gate — `DRAPartitionableDevices` —
> and is **irreversible**: once set it **cannot** be switched to `CustomNoUpgrade`
> (`spec.featureSet ... may not be changed`). So the other alpha gates can **never** be turned on here —
> they are documented with manifests + roadmap, not executed. Setting `TechPreviewNoUpgrade` is the
> Stage-3 gate; until then even `DRAPartitionableDevices` is off:
> ```bash
> oc get featuregate cluster -o jsonpath='{.spec.featureSet}'                 # (empty today)
> oc get featuregate cluster -o jsonpath='{.status.featureGates[0].enabled[*].name}' | tr ' ' '\n' | grep DRA
> #   (no DRAPartitionableDevices today; appears only after the gate)
> ```

### NVIDIA DRA driver gates (`GPUCluster.spec.draDriver.featureGates`) — independent of the K8s FeatureSet

| Driver gate | Stage | Needs K8s gate? | Notes / exclusivity |
|---|---|---|---|
| (base) whole-GPU + existing-MIG allocation | **GA** | no | always on |
| time-slicing via shared claim | **GA** | no | whole-GPU only; **no-op on MIG** |
| `TimeSlicingSettings` (custom/any interval on v26.7.3) | alpha driver gate | **no** | runnable now — see §A1 |
| `MPSSupport` | alpha driver gate | **no** | runnable now; **⊥ DynamicMIG**, **⊥ time-slicing** |
| `DynamicMIG` | alpha driver gate | **yes — `DRAPartitionableDevices`** | Stage 3; **⊥ MPSSupport** |
| `ConsumableShares` | alpha driver gate | yes — `DRAConsumableCapacity` (never here) | blocked (§A3) |
| `PassthroughSupport` (VFIO), `NVMLDeviceHealthCheck` | alpha | — | both ⊥ DynamicMIG; out of scope |

**Mutual-exclusivity map:** `DynamicMIG ⊥ {MPSSupport, PassthroughSupport, NVMLDeviceHealthCheck}` ·
`MPS ⊥ time-slicing` (MPS needs `EXCLUSIVE_PROCESS`, time-slicing needs `DEFAULT`) · time-slicing is a
no-op on MIG · MPS rejected under `ConsumableShares`. A node is therefore **one mode at a time** —
*DynamicMIG* **or** *MPS* **or** plain whole-GPU (+time-slicing): a node-pool design decision, not per-pod (§10).

**Why this orders the guide:** the two driver gates that need no K8s gate (`TimeSlicingSettings`,
`MPSSupport`) plus all the GA/Beta features are **Stage 2 — runnable now**. Only `DynamicMIG` needs the
irreversible `DRAPartitionableDevices`, so it is **Stage 3 — after the gate**.

---

## 3. Key constraints & gotchas (read before you start)

- **`ClusterPolicy` and `GPUCluster` are mutually exclusive — one-way.** `oc delete clusterpolicy gpu-cluster-policy` before `GPUCluster` applies; both CRs are effectively irreversible once created (migrate back only via Full Cleanup, §15). *(Already done on this cluster.)*
- **Always extract `GPUCluster` / `NvidiaDriver` from the CSV `alm-examples`** — don't hand-write them (image digests will be wrong). CR names on this CSV: **`GPUCluster/gpu-cluster`**, **`NVIDIADriver/gpu-driver`**.
- **`NvidiaDriver` needs no NGC credentials** — it builds the kernel driver in-cluster via the OCP Driver Toolkit from `quay.io/openshift-release-dev`. Do **not** point it at `nvcr.io/nvidia/driver-rhel9`.
- **CEL attribute access is domain-keyed and auto-unwrapped on K8s 1.35** (this is the #1 trap). NVIDIA attributes live under the `gpu.nvidia.com` domain; standard ones under `resource.kubernetes.io`:
  - Correct: `device.attributes["gpu.nvidia.com"].architecture == "Hopper"` — runtime-verified. A **bare key** (`device.attributes["architecture"]`) is read as a non-existent *domain* (fails to compile / `no such key: string` at schedule time); a trailing **`.string` / `.int` / `.version`** also fails (1.35 already unwrapped). This differs from the *raw ResourceSlice JSON*, which is flat (`.attributes.architecture.string`) — JSON is flat, **CEL is always domain-split**.
  - **Capacity is the exception** — flat, keeps `.value`: `device.capacity["memory"].value.compareTo(quantity("40000Mi")) >= 0`.
  - **MIG** uses the same domain-keyed form plus a **mandatory `has()` guard** (whole-GPU devices in the same slice have no `.profile`): `has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'`.
  - **Standard attributes are domain-split too**, and `has()` must guard the **field**, not the map index: `has(device.attributes['resource.kubernetes.io'].numaNode) && device.attributes['resource.kubernetes.io'].numaNode == 0` (guarding `['resource.kubernetes.io/numaNode']` is a compile error).
- **DRA mode drops device-plugin conveniences:** no `nvidia.com/gpu` extended resource, no `nvidia` RuntimeClass, no toolkit, no GFD, no MIG Manager. Pods needing `nvidia-smi`/NVML mount the driver libs manually: `hostPath: /run/nvidia/driver/usr/lib` → `/usr/local/nvidia/lib` + `LD_LIBRARY_PATH`.
- **SCC gotcha for controller-created pods:** admin-applied standalone pods can use the `privileged` SCC (so the `hostPath` lib mount works). **Deployment/Job pods** run as the namespace default ServiceAccount and are rejected (`hostPath volumes are not allowed`). For those, drop the mount (CUDA-runtime images that `LD_LIBRARY_PATH` into injected CDI libs don't need it) or grant the SA an SCC (`oc adm policy add-scc-to-user hostmount-anyuid -z <sa>`).
- **No DRA preemption** — priority does not evict DRA holders (§B3); fairness needs quota/admission + reserved capacity.
- **`distinctAttribute` (device spread) is blocked here** — schema-present but apiserver-pruned; gated by `DRAConsumableCapacity` (alpha, never on 4.22). Only `matchAttribute` runs (§C2).
- **`DynamicMIG` required for all MIG+DRA** — `mig.nvidia.com` ResourceSlices appear only when `DynamicMIG: true`; there is no separate "static MIG + DRA" mode.

---

# Step-by-step PoC

The stages are ordered so everything **gate-free** happens before the **irreversible** gate.

---

## Stage 0 — verify the starting point

```bash
source ~/.ibmcloud-h200-env; export KUBECONFIG="$INSTALL_DIR/auth/kubeconfig"
oc api-resources | grep resource.k8s.io          # deviceclasses, resourceclaims, resourceclaimtemplates, resourceslices (v1)
oc get gpucluster gpu-cluster  -o jsonpath='{.status.state}{"\n"}'   # ready
oc get nvidiadriver gpu-driver -o jsonpath='{.status.state}{"\n"}'   # ready
oc get resourceslices            # gpu.nvidia.com (8) + compute-domain.nvidia.com (2); NO mig.nvidia.com yet
oc create namespace poc4-dra --dry-run=client -o yaml | oc apply -f -
```

---

## Stage 1 — Whole-GPU DRA  *(migration already done on this cluster)*

The `ClusterPolicy → NVIDIADriver + GPUCluster` migration is **already complete** here. If you ever need
to redo it (e.g. after a Full Cleanup), the one-way migration is:

```bash
CSV=$(oc get csv -n nvidia-gpu-operator --no-headers | grep gpu-operator | awk '{print $1}')
oc delete clusterpolicy gpu-cluster-policy
oc get csv -n nvidia-gpu-operator "$CSV" -o jsonpath='{.metadata.annotations.alm-examples}' | jq 'map(select(.kind=="NVIDIADriver"))[0]' | oc apply -f -
oc get csv -n nvidia-gpu-operator "$CSV" -o jsonpath='{.metadata.annotations.alm-examples}' | jq 'map(select(.kind=="GPUCluster"))[0]' | oc apply -f -
until oc get nvidiadriver gpu-driver -o jsonpath='{.status.state}' | grep -q ready; do sleep 15; done
until oc get gpucluster  gpu-cluster  -o jsonpath='{.status.state}' | grep -q ready; do sleep 15; done
```
> If the operator errors `cannot find RESTMapping for GPUCluster`, delete the gpu-operator pod to force a REST-mapping reload.

### Verify ResourceSlices + DeviceClasses

```bash
oc get deviceclass                 # gpu.nvidia.com, mig.nvidia.com, vfio.gpu.nvidia.com, compute-domain-*
# Select the GPU slice BY DRIVER — not .items[0]: the compute-domain slice sorts first and would show IMEX channels.
RS=$(oc get resourceslices -o jsonpath='{.items[?(@.spec.driver=="gpu.nvidia.com")].metadata.name}')
oc get resourceslice "$RS" -o json | jq '{node: .spec.nodeName, driver: .spec.driver, deviceCount: (.spec.devices|length), firstDevice: .spec.devices[0] | {name, attributes, capacity}}'
# Expect deviceCount=8; architecture="Hopper"; productName="NVIDIA H100 80GB HBM3"; capacity.memory≈81559Mi
```
In raw JSON, attributes are **bare keys** with a typed wrapper (`architecture: {"string":"Hopper"}`); in **CEL** they are grouped under the `gpu.nvidia.com` domain and auto-unwrap (§3).

### Custom DeviceClasses (GPUaaS tiers)

```bash
# I1 Serve — whole H100 (Hopper). NOTE domain-keyed, no .string (§3).
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata: {name: nvidia-h100}
spec:
  selectors:
    - cel:
        expression: >
          device.driver == "gpu.nvidia.com" &&
          device.attributes["gpu.nvidia.com"].architecture == "Hopper"
EOF

# Any GPU with >= 40GB (capacity is flat, keeps .value)
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata: {name: gpu-large-memory}
spec:
  selectors:
    - cel:
        expression: >
          device.driver == "gpu.nvidia.com" &&
          device.capacity["memory"].value.compareTo(quantity("40000Mi")) >= 0
EOF
```

### ResourceClaim + pod (whole H100)

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: {name: h100-claim, namespace: poc4-dra}
spec:
  devices:
    requests:
      - name: gpu
        exactly: {deviceClassName: nvidia-h100, count: 1}
---
apiVersion: v1
kind: Pod
metadata: {name: dra-test, namespace: poc4-dra}
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      # hold the GPU so the allocation is observable (see release note)
      command: ["sh","-c","nvidia-smi -L; echo 'DRA allocation SUCCESS'; sleep 300"]
      resources: {claims: [{name: gpu}]}
      volumeMounts: [{name: nvidia-libs, mountPath: /usr/local/nvidia/lib}]
      env: [{name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib}]
  resourceClaims: [{name: gpu, resourceClaimName: h100-claim}]
  volumes: [{name: nvidia-libs, hostPath: {path: /run/nvidia/driver/usr/lib}}]
  restartPolicy: Never
EOF

oc wait pod/dra-test -n poc4-dra --for=condition=Ready --timeout=120s
oc logs -n poc4-dra dra-test            # GPU 0: NVIDIA H100 80GB HBM3 (UUID …) / DRA allocation SUCCESS
oc get resourceclaim h100-claim -n poc4-dra -o jsonpath='{.status.allocation.devices.results[0].device} reservedFor={.status.reservedFor[0].name}{"\n"}'
# Expect: gpu-3 (or similar) reservedFor=dra-test   ← inspect WHILE Running
oc delete pod/dra-test resourceclaim/h100-claim -n poc4-dra     # cleanup when done (slash form: mixed kinds in one command)
```

> **Release semantics — why `.status.allocation` can read empty.** DRA allocates the device when the pod is **scheduled** and releases it when the **last pod using the claim stops**. With a short-lived pod (`restartPolicy: Never` + a few-second command), the claim deallocates the moment the pod `Completed`, so `.status.allocation`/`.status.reservedFor` snap back to empty (`{}`) — the claim object persists, empty and reusable. That is why the pod above holds with `sleep 300`: query **while Running**. A `ResourceClaimTemplate` instead gives one auto-generated claim per pod, GC'd with the pod (§C5).
> The library mount is required in DRA mode — without it `nvidia-smi` fails with "couldn't find libnvidia-ml.so" (no `nvidia` RuntimeClass to inject libs). Validated host path: `/run/nvidia/driver/usr/lib`.

### A5. `firstAvailable` — graceful degradation (O1 flex)

```bash
# Flat entries: name + deviceClassName + count (no 'exactly' nesting). Allocation happens when a pod
# consumes the claim, so apply a pod too and read which subrequest won.
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: {name: preferred-gpu, namespace: poc4-dra}
spec:
  devices:
    requests:
      - name: gpu
        firstAvailable:
          - {name: prefer-h100,  deviceClassName: nvidia-h100,     count: 1}
          - {name: fallback-any, deviceClassName: gpu-large-memory, count: 1}
---
apiVersion: v1
kind: Pod
metadata: {name: fa-test, namespace: poc4-dra}
spec:
  containers:
    - {name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 60"], resources: {claims: [{name: gpu}]}}
  resourceClaims: [{name: gpu, resourceClaimName: preferred-gpu}]
  restartPolicy: Never
EOF
sleep 10
oc get resourceclaim preferred-gpu -n poc4-dra -o jsonpath='{range .status.allocation.devices.results[*]}request={.request} device={.device}{"\n"}{end}'
# Expect (validated 2026-12-04): request=gpu/prefer-h100 device=gpu-N
oc delete pod/fa-test resourceclaim/preferred-gpu -n poc4-dra
```
The allocation records `request=gpu/prefer-h100` — the scheduler took the first subrequest — the O1 "want H100, accept a fallback" contract, no tenant hardware awareness. (A consumer-only pod like this needs **no** library mount; use the `nvidia-smi`/hostPath form only when the workload actually calls NVML.) On this homogeneous 8×H100 node both options resolve to H100s, so this proves the **priority mechanism**; a true cross-SKU downgrade needs heterogeneous hardware or H100 exhaustion.

**Stage 1 proves:** I1 Serve (whole-GPU attribute scheduling), O1 flex, structured inventory. All on the **default FeatureSet** — nothing irreversible.

---

## Stage 2 — gate-independent multi-tenant work (runnable NOW, no irreversible change)

Everything here runs on the current cluster. Create the test namespace (privileged, for hostPath pods):

```bash
oc create namespace poc-dra-phase2 2>/dev/null || true
oc label namespace poc-dra-phase2 pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/warn=privileged pod-security.kubernetes.io/audit=privileged --overwrite
```

### A. GPU sharing

The dividing line: **time-slicing and MPS share a device only across containers of the *same* `ResourceClaim`**; the only way *independent* claims/pods share one GPU is consumable capacity (blocked — §A3).

#### A1. Time-slicing — two containers, one GPU ✅ (GA mechanism; `TimeSlicingSettings` driver gate on v26.7.3)

A single whole-GPU claim carries a `GpuConfig`; two containers reference the same request and are multiplexed by the time-sliced CUDA context.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: ts-shared-gpu, namespace: poc-dra-phase2 }
spec:
  devices:
    requests:
      - name: gpu
        exactly: { deviceClassName: gpu.nvidia.com, count: 1 }
    config:
      - requests: ["gpu"]
        opaque:
          driver: gpu.nvidia.com
          parameters:
            apiVersion: resource.nvidia.com/v1beta1
            kind: GpuConfig
            sharing:
              strategy: TimeSlicing
              timeSlicingConfig: { interval: Medium }   # Default | Short | Medium | Long
---
# Pod: two containers, each resources.claims:[{name: gpu, request: gpu}]  (same request → same device)
```

> **On v26.7.3 you must enable the `TimeSlicingSettings` driver gate** — any `strategy: TimeSlicing` (default interval included) fails preparation without it (`"TimeSlicingSettings" feature gate is not enabled`). It coexists with everything (not in DynamicMIG's exclusivity set) and needs **no** K8s FeatureSet change:
> ```bash
> oc patch gpucluster gpu-cluster --type=merge -p '{"spec":{"draDriver":{"featureGates":{"TimeSlicingSettings":true}}}}'
> ```

**Isolation note:** time-slicing is *temporal* sharing of the full GPU — **no memory or fault isolation**. A density lever for cooperative/same-tenant work, not a multi-tenant boundary (that is MIG). It is a **no-op on MIG devices**.

#### A2. MPS — two containers, one GPU, partitioned threads & memory ✅ (`MPSSupport` driver gate; ⊥ DynamicMIG)

MPS gives *spatial* sharing: concurrent CUDA contexts with a thread-% cap and pinned-memory limit per client. `MPSSupport` is a driver gate (no K8s gate needed) but is **⊥ DynamicMIG** — which is fine now because DynamicMIG is off on this cluster:

```bash
oc patch gpucluster gpu-cluster --type=merge -p '{"spec":{"draDriver":{"featureGates":{"MPSSupport":true}}}}'
# ResourceSlices stay at 1 slice / 8 whole-GPU devices (MPS is a whole-GPU mode)
```
```yaml
config:
  - requests: ["gpu"]
    opaque:
      driver: gpu.nvidia.com
      parameters:
        apiVersion: resource.nvidia.com/v1beta1
        kind: GpuConfig
        sharing:
          strategy: MPS
          mpsConfig:
            defaultActiveThreadPercentage: 50      # each client ≤ 50% of SMs
            defaultPinnedDeviceMemoryLimit: 10Gi   # each client ≤ 10Gi pinned
```
The driver spins up a **per-claim MPS control daemon** (`mps-control-daemon-…` in `nvidia-gpu-operator`). `MPSSupport` is settable through the operator-managed GPUCluster — no hand-rolled Helm. The DynamicMIG exclusivity is enforced at the driver, so a node is *either* an MPS node *or* a DynamicMIG node — a scheduling-pool decision. **Turn `MPSSupport` back off before Stage 3** (it blocks DynamicMIG).

#### A3. Consumable capacity — independent pods sharing one GPU ⛔ blocked on 4.22

The only mechanism by which **separate** pods/claims share one physical GPU (driver publishes `allowMultipleAllocations: true`; each claim requests a slice of capacity). Requires the NVIDIA `ConsumableShares` driver gate, which needs the Kubernetes `DRAConsumableCapacity` gate — **alpha, not in `TechPreviewNoUpgrade`, never reachable here** (§2). It is accounting-only (no isolation beyond MIG). **Roadmap:** `DRAConsumableCapacity` → Beta in **K8s 1.36**.

### B. Multi-tenant quota & isolation

#### B1. ResourceQuota — cap a tenant's GPU consumption ✅ (GA)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: { name: tenant-gpu-quota, namespace: poc-dra-phase2 }
spec:
  hard:
    gpu.nvidia.com.deviceclass.resource.k8s.io/devices: "2"   # ≤ 2 whole GPUs
    count/resourceclaims.resource.k8s.io: "3"                 # ≤ 3 claim objects
```
A `count: 2` claim is admitted; `count: 3` is **rejected at admission** (`exceeded quota … used: …=2, limited: …=2`) — validated live 2026-12-04. The device count is charged **at claim creation** (before any pod binds — confirmed: `used` reads `2` with no pod scheduled), so a tenant can't over-request even speculatively.

> **⚠️ The quota key's DeviceClass must match the DeviceClass the claim uses.** The key is
> `<deviceclass-name>.deviceclass.resource.k8s.io/devices` (the dotted key works verbatim even though
> `gpu.nvidia.com` itself contains dots). A quota keyed on `gpu.nvidia.com` does **not** count claims that
> request a custom class like `nvidia-h100` — they slip through and `used` stays `0`. Key the quota on the
> exact class your tenants claim (e.g. `nvidia-h100.deviceclass.resource.k8s.io/devices`), or cap each
> class you expose. `count/resourceclaims.resource.k8s.io` caps claim *objects* regardless of class.

#### B2. Admin access — privileged inspection, namespace-gated ✅ (Beta, on)

`adminAccess: true` grants access to **in-use** devices (health/inspection) without blocking the tenant workload, gated on a namespace **label** so tenants can't self-grant:

```yaml
# namespace must carry: resource.kubernetes.io/admin-access: "true"
spec:
  devices:
    requests:
      - name: gpu
        exactly: { deviceClassName: gpu.nvidia.com, allocationMode: All, adminAccess: true }
```
Accepted in a labeled namespace, rejected in an unlabeled one. RBAC follows: admins own cluster-scoped `DeviceClass`/`ResourceSlice`; tenants are confined to namespaced claims; only an admin-labeled namespace mints privileged claims.

#### B3. No preemption — the fairness fact that shapes multi-tenancy ✅

DRA devices are **not preemptible**. A `dra-low` (prio 100) pod grabbing all 8 GPUs via `allocationMode: All` is **not** evicted when a `dra-high` (prio 100000) pod requests 1 GPU — the latter stays `Pending` (`Preemption is not helpful for scheduling`). **GPUaaS implication:** priority alone does not guarantee a high-tier tenant can seize a GPU; guarantees need an admission/quota layer (§B1, or Kueue §D) plus, for hard guarantees, **reserved capacity** (dedicated nodes / pre-provisioned MIG for I3).

#### B4. Device taints / tolerations — drain one GPU or slice ⛔ blocked on 4.22

Cordon/evict workloads off a *single* unhealthy device (the DRA analogue of node taints, via `DeviceTaintRule`). `DRADeviceTaints` is **alpha, not in `TechPreviewNoUpgrade`, unreachable here** (§2). **Roadmap:** Beta in **K8s 1.36**, GA in **1.37**. Until then, device maintenance means draining the whole node (DRA driver last).

### C. Multi-GPU allocation & constraints

#### C1. `count: 2` — two whole GPUs in one claim ✅ (GA)

`requests: [{ name: gpus, exactly: { deviceClassName: gpu.nvidia.com, count: 2 }}]` → the pod sees two distinct chips. `allocationMode: All` grabs all 8.

#### C4. Topology constraints on real node attributes — `numaNode` & `pcieRoot` ✅ (GA)

On `ocp-h200-0` the 8 chips split **4 per NUMA node** (gpu-0..3 → numaNode=1, gpu-4..7 → numaNode=0), **every chip on its own PCIe root**.

- **C4a** `matchAttribute: resource.kubernetes.io/numaNode` (count:2) → both GPUs on one NUMA node (NUMA-local multi-GPU). ✅
- **C4b** CEL selector pinning NUMA 0 (count:2) → both from numaNode=0. ✅ (CEL form per §3: `has(device.attributes['resource.kubernetes.io'].numaNode) && … == 0`.)
- **C4c** `matchAttribute: resource.kubernetes.io/pcieRoot` (count:2) → **unschedulable** (no two chips share a root) — a clean negative result.

> **C3 note — NVLink/clique is N/A on a single node.** There is no `nvlink`/`clique`/`board` attribute; "same NVLink domain" is a multi-node fabric (GB200, ComputeDomain driver) or NVSwitch/Fabric-Manager (`partitionN`, alpha) property. On this node the topology levers are `parentUUID` (MIG co-location, §C2 — Stage 3) and PCI/NUMA attributes.

#### C5. ResourceClaimTemplate at Deployment scale — per-pod claim + GC ✅ (GA)

A `Deployment, replicas: 3` with each pod requesting one GPU via `resourceClaimTemplateName` auto-generates **3 distinct claims**, each owner-referenced to its pod, each allocated a distinct chip. `oc scale deploy … --replicas=0` → all three claims **garbage-collected**. The production shape for Deployments/Jobs. (Mind the **SCC gotcha** in §3 — controller pods can't use the `hostPath` lib mount.)

> **C2 (co-locate MIG slices) and `distinctAttribute` need MIG / the gate** — C2 is in **Stage 3**; `distinctAttribute` (spread) is **blocked** (§3, gated by `DRAConsumableCapacity`).

### D. Kueue / extended-resource bridge

#### D2. What works today — ResourceQuota (GA) ✅

The per-DeviceClass `ResourceQuota` (§B1) is the GA substitute for the *quota* half of the Kueue gap — per-tenant GPU caps at admission without Kueue and without any alpha gate. It does **not** provide Kueue's queueing/borrowing/fair-sharing — only hard caps.

#### D1. `DRAExtendedResource` — the clean bridge ⛔ blocked on 4.22

A DeviceClass advertising a classic `extendedResourceName: nvidia.com/gpu` would let legacy pods keep `resources.limits` while DRA satisfies them underneath (the migration lever, and how existing Kueue/autoscaler accounting keeps working). `DRAExtendedResource` is **alpha, not in `TechPreviewNoUpgrade`, unreachable here**. **Roadmap:** Beta in **K8s 1.36** — the piece to validate first on a future 4.23+/`CustomNoUpgrade` cluster.

#### D3. True DRA-in-Kueue — still upstream-pending

Native Kueue management of `ResourceClaim` workloads (queueing, cohorts, borrowing) has no downstream ETA. Until it ships: **(a)** device-plugin + Kueue for full quota/queueing, or **(b)** DRA for attribute-based allocation + `ResourceQuota` caps. RHOAI 3.5 is camp (a) — its `HardwareProfile` maps to `nvidia.com/gpu` device-plugin resources, **not** DRA claims, so a DRA-native serving path runs through hand-authored DRA manifests today, not RHOAI.

**Stage 2 cleanup:** `oc delete namespace poc-dra-phase2` and turn off any driver gates you flipped (`MPSSupport`, and `TimeSlicingSettings` if you want a clean slate) before Stage 3.

---

## ⚠️ GATE — `TechPreviewNoUpgrade` (IRREVERSIBLE)

> **Stage 3 (MIG on DRA) requires the `DRAPartitionableDevices` feature gate, which on OCP 4.22 comes
> only via `TechPreviewNoUpgrade`.** Once set it **cannot be reverted** and it **blocks all
> minor/major upgrades** (it is what pins the cluster at 4.22 — changing OCP version then means a
> rebuild). `CustomNoUpgrade` is equally irreversible and cannot be switched to afterward. **Cross this
> gate only when you want MIG slicing.** Everything in Stages 1–2 is better done first, while the
> cluster is still upgradeable — nothing there is lost by setting the gate later.

| OCP | K8s | `DRAPartitionableDevices` | Enable via |
|---|---|---|---|
| 4.22 | 1.35 | In `TechPreviewNoUpgrade` | `oc patch featuregate cluster --type=merge -p '{"spec":{"featureSet":"TechPreviewNoUpgrade"}}'` |
| 5.0+ | 1.36+ | Default-on | no gate needed (but RHOAI not yet served on 5.0) |

---

## Stage 3 — MIG + DynamicMIG DRA (after the gate)

### Enable the gate, then DynamicMIG

```bash
oc patch featuregate cluster --type=merge -p '{"spec":{"featureSet":"TechPreviewNoUpgrade"}}'
# kube-apiserver + scheduler roll (~5–10 min)
until oc get clusteroperator kube-apiserver -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status}' | grep -q True;  do sleep 5;  done
until oc get clusteroperator kube-apiserver -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status}' | grep -q False; do sleep 15; done

# DynamicMIG ⊥ MPSSupport — ensure MPS is off first
oc patch gpucluster gpu-cluster --type=merge -p '{"spec":{"draDriver":{"featureGates":{"DynamicMIG":true,"MPSSupport":false},"gpus":{}}}}'
oc logs -n nvidia-gpu-operator -l app=nvidia-dra-driver-kubelet-plugin --tail=10 | grep -i "dropped\|DRAPartition" || echo "no 'fields dropped' — good"
oc get resourceslices -o json | jq -r '.items[] | select(.spec.driver=="mig.nvidia.com") | "\(.spec.nodeName): \(.spec.devices|length) devices"'
# Expect ~26 devices per chip (whole GPU + every MIG placement + consumesCounters) — see §8
```

### MIG DeviceClass + on-demand `1g.10gb` (I0 Sandbox)

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata: {name: nvidia-mig-1g10gb}
spec:
  selectors:
    - cel:
        expression: >
          device.driver == "mig.nvidia.com" &&
          has(device.attributes['gpu.nvidia.com'].profile) &&
          device.attributes['gpu.nvidia.com'].profile == '1g.10gb'
EOF
# Claim + pod as in Stage 1 (deviceClassName: nvidia-mig-1g10gb) → nvidia-smi shows MIG mode, ~9.5 GB;
# driver carves e.g. gpu-N-mig-1g10gb-19-0 on demand. No node-label change, no drain.
```

### C2. Co-locate two MIG slices on the same chip — `matchAttribute: parentUUID` ✅ (GA, needs MIG)

One claim, two MIG requests of different profiles, constrained to share a physical GPU:

```yaml
spec:
  devices:
    requests:
      - name: small
        exactly:
          deviceClassName: mig.nvidia.com
          selectors: [{ cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'" }}]
      - name: big
        exactly:
          deviceClassName: mig.nvidia.com
          selectors: [{ cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '2g.20gb'" }}]
    constraints:
      - requests: ["small","big"]
        matchAttribute: "gpu.nvidia.com/parentUUID"
```
`nvidia-smi -L` shows **one** parent GPU hosting both slices. **Pod-form gotcha:** reference the claim **once** in `pod.spec.resourceClaims`; the *container* names each request under `resources.claims: [{name:<claim>, request: small}, {name:<claim>, request: big}]` (referencing the claim twice → `reservedFor[1]: Duplicate value`). `distinctAttribute` (the spread inverse) is **blocked** here (§3).

### B5. Carve/destroy next to a running tenant does not disturb it — DynamicMIG continuity ✅

The operational claim that matters most for multi-tenancy: carving or destroying one tenant's slice does **not** disturb a *different* tenant mid-workload. Method: Tenant **A** = long-running `1g.10gb` pod emitting a 1/sec heartbeat; while A runs, Tenant **B** (`3g.40gb`) is created-then-deleted, once on a different chip and once **pinned to A's chip** via a `parentUUID` CEL selector. A disturbance would show as a heartbeat gap > ~1 s, a restart, or a changed MIG UUID.

**Validated (prior cluster, 2026-12-03):** A untouched in both variants — max heartbeat gap **~1.00 s**, 0 restarts, unchanged MIG UUID, **no `mig.config` relabel, no drain**. The same-chip carve (`1g`+`3g` = 4/7 compute, 50/80 GB — fits §8's counter model) cost the *new* tenant ~**77 s** provisioning latency, borne entirely by B; A never flinched.

> **What "destroy on release" means:** the MIG instance is torn down when the **pod completes**, not when the claim object is deleted (pod ends → `reservedFor` empties → claim deallocates → driver destroys the slice). A standalone claim's object persists empty/reusable; a `ResourceClaimTemplate` claim is GC'd with the pod.

**GPUaaS implication:** this closes the "re-slicing is disruptive" limitation from [`../mig/poc.md`](../mig/poc.md) Finding 3 — the entitlement controller can add/remove a tenant's slice, even on silicon another tenant is using, without evicting or stalling the incumbent. Isolation stays MIG's (hardware) guarantee; DRA supplies the non-disruptive lifecycle.

### §8. Partitionable-device counter model — how overlap is prevented ✅

With `DRAPartitionableDevices` + `DynamicMIG`, the `gpu.nvidia.com` pool publishes **9 ResourceSlices**: 1 "header" slice with **0 devices** whose `spec.sharedCounters` defines **8 counter sets** (`gpu-0-counter-set` … `gpu-7-counter-set`, one per chip), plus **8 device slices of 26 logical devices each** (208 total). Each per-chip set holds (verified live): `memory 81152Mi · multiprocessors 132 · copy-engines 8 · decoders 7 · jpeg-engines 7 · ofa-engines 1 · memory-slice-0..7`. Every logical device declares what it draws via `consumesCounters`. The **whole-GPU device `gpu-N` consumes the entire set**, so allocating it exhausts the chip and **no MIG slice can coexist on it**, and vice-versa — pure counter arithmetic in the scheduler; the driver carves hardware only once a claim is prepared.

**The 26 logical devices per chip** (= 1 whole-GPU + 25 MIG placements):

| | whole GPU | 1g.10gb | 1g.10gb+me | 1g.20gb | 2g.20gb | 3g.40gb | 4g.40gb | 7g.80gb | total |
|---|---|---|---|---|---|---|---|---|---|
| count | 1 | 7 | 7 | 4 | 3 | 2 | 1 | 1 | **26** |

(`+me` = the media-engine variant of the 1g slice.) These are *all possible* placements advertised at once; counters make overlapping ones mutually exclusive.

**Stage 3 proves:** I0 Sandbox (hardware-isolated `1g.10gb`), density, on-demand carve/destroy with no relabel/drain, and the counter model behind whole-GPU ⊥ MIG exclusion.

---

## Blocked / future (alpha — unreachable even after the gate)

`TechPreviewNoUpgrade` bundles only `DRAPartitionableDevices`; these stay off and can't be enabled on 4.22:

| Capability | Gate | Status | Roadmap |
|---|---|---|---|
| Independent-pod GPU sharing | `DRAConsumableCapacity` (`ConsumableShares`) | ⛔ §A3 | Beta K8s 1.36 |
| Device taints / drain one GPU | `DRADeviceTaints` | ⛔ §B4 | Beta 1.36, GA 1.37 |
| Device spread (anti-affinity) | `distinctAttribute` (gated by `DRAConsumableCapacity`) | ⛔ §C2 | Beta 1.36 |
| Classic ↔ DRA resource bridge (Kueue) | `DRAExtendedResource` | ⛔ §D1 | Beta 1.36 |

**Graduation path:** these all reach **Beta in K8s 1.36** (taints/device-status GA in **1.37**). So a locked `TechPreviewNoUpgrade` 4.22 cluster is a *validation* cluster; the production grade of these multi-tenant controls arrives with **OCP 4.23+ (K8s 1.36)** where the gates move to Beta/default-on and no `TechPreviewNoUpgrade` lock is required.

---

## 9. Monitoring DRA allocations

- **DCGM exporter** is deployed by GPUCluster (`nvidia-dcgm-exporter-dra`). Classic 1-GPU-per-pod attribution breaks under DRA (shared/MIG), so enable ResourceSlice-based pod attribution: `dcgmExporter.enablePodLabels: true` / `enablePodUID: true` — metrics then carry pod name/UID/namespace (the metering foundation).
- **Kubelet-plugin health**: gRPC probes report plugin availability only (GPU port **51516**, ComputeDomain **51515**) — not allocation/NVML health (that is the alpha `NVMLDeviceHealthCheck`, ⊥ DynamicMIG).
- **Inspection idioms:**
  ```bash
  oc get resourceslices
  oc get resourceclaim <c> -o jsonpath='{.status.allocation.devices.results}'
  oc describe resourceclaim -n <ns> | grep -E 'Name:|Device:|State:'
  ```

---

## 10. Negative / mutual-exclusivity matrix (first-class results)

| Boundary | Status | Evidence |
|---|---|---|
| `MPSSupport` ⊥ `DynamicMIG` | **enforced** | must flip DynamicMIG off to enable MPS (§A2); one `FEATURE_GATES` set |
| `MPS` ⊥ time-slicing | by design | MPS needs `EXCLUSIVE_PROCESS`, time-slicing `DEFAULT` |
| time-slicing is a **no-op on MIG** | by design | whole-GPU temporal sharing only |
| `TimeSlicing` requires `TimeSlicingSettings` on v26.7.3 | **validated** | prepare fails without the gate even at default interval (§A1) |
| `DynamicMIG` ⊥ `PassthroughSupport`, `NVMLDeviceHealthCheck` | by design | driver exclusivities; out of scope |
| `distinctAttribute` unavailable | **validated** | schema-present but apiserver-pruned; gated by `DRAConsumableCapacity` (§C2) |
| ComputeDomain / IMEX, Fabric-Manager `partitionN` | **N/A** single node | multi-node NVLink / NVSwitch only |

A node is **one mode at a time**: *DynamicMIG* **or** *MPS* **or** plain whole-GPU (+time-slicing) — a **node-pool** design decision for GPUaaS, not a per-pod toggle.

---

## 11. GPUaaS mapping & graduation roadmap

| Isolation grade | Mechanism | DRA capability | Runnable here |
|---|---|---|---|
| **I0 Sandbox** | MIG `1g.10gb` | `mig.nvidia.com` + CEL `profile`; DynamicMIG on-demand | ✅ after the gate (Stage 3) |
| **I0+ density** | time-slice / MPS share | `GpuConfig` sharing (same-claim) | ✅ now (Stage 2 §A1/§A2) |
| **I1 Serve** | whole GPU | `gpu.nvidia.com` + product/memory CEL | ✅ now (Stage 1) |
| **I2 Multi-GPU** | 2+ chips / co-located slices | `count`/`All` + `matchAttribute: parentUUID`/`numaNode`; CEL topology | ✅ (whole-GPU now; MIG co-location after the gate; NVLink-clique N/A on 1 node) |
| **I3 Reserved** | dedicated capacity | per-tenant node pool + `ResourceQuota`; no-preemption makes reservation necessary | ✅ quota now; node-pool is design |
| **tenant caps** | per-namespace quota | `ResourceQuota` per DeviceClass | ✅ now |
| **fair-share/queueing** | Kueue over DRA | `DRAExtendedResource` / DRA-in-Kueue | ⛔ alpha/pending |
| **device drain** | taint one GPU | `DRADeviceTaints` | ⛔ alpha |
| **fractional / spread** | sub-slice / anti-affinity | `DRAConsumableCapacity` / `distinctAttribute` | ⛔ alpha |

---

## 12. Full Cleanup — restore ClusterPolicy

> Reverses the GPU stack to device-plugin (`nvidia.com/gpu: 8`). **Note:** `TechPreviewNoUpgrade`, once set in Stage 3, **cannot** be undone — cleanup restores the device plugin but the cluster stays on the tech-preview FeatureSet.

```bash
oc delete pods,jobs,resourceclaims,resourceclaimtemplates --all -n poc4-dra 2>/dev/null || true
oc delete namespace poc4-dra poc-dra-phase2 --ignore-not-found
oc delete deviceclass nvidia-h100 nvidia-mig-1g10gb gpu-large-memory --ignore-not-found
oc delete gpucluster gpu-cluster 2>/dev/null || true
oc delete nvidiadriver gpu-driver 2>/dev/null || true
sleep 10
cat <<'EOF' | oc apply -f -
apiVersion: nvidia.com/v1
kind: ClusterPolicy
metadata: {name: gpu-cluster-policy}
spec:
  operator: {defaultRuntime: crio, use_ocp_driver_toolkit: true}
  daemonsets: {}
  nodeStatusExporter: {enabled: true}
  driver: {enabled: true}
  toolkit: {enabled: true}
  devicePlugin: {enabled: true}
  dcgm: {enabled: true}
  dcgmExporter: {enabled: true, serviceMonitor: {enabled: true}}
  gfd: {enabled: true}
  migManager: {enabled: true, config: {name: default-mig-parted-config}}
  validator: {plugin: {env: [{name: WITH_WORKLOAD, value: "false"}]}}
EOF
until oc get clusterpolicy gpu-cluster-policy -o jsonpath='{.status.state}' 2>/dev/null | grep -q ready; do echo "  restoring…"; sleep 15; done
oc get node ocp-h200-0 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}{"\n"}'   # 8
```
Matches the base ClusterPolicy in [`../ibmc/openshift-h200-provisioning.md`](../ibmc/openshift-h200-provisioning.md) Part D (no driver-version pin needed on RHCOS 9). **Stopped ≠ free** — the H100 node bills in either mode; only **deleting the instance** stops cost.

---

## Validation provenance

**Stage 1 and all of Stage 2 (everything before the GATE) were re-run live on THIS cluster on 2026-12-04**
(GPU Operator v26.7.3, DRA driver v0.5.1) and pass end-to-end:
- **Stage 1** — by-driver slice select (8 Hopper devices), `nvidia-h100`/`gpu-large-memory` DeviceClasses, whole-H100 claim+pod (`DRA allocation SUCCESS`), `firstAvailable` (`request=gpu/prefer-h100`).
- **Stage 2A** — time-slicing (both containers same GPU UUID, needs `TimeSlicingSettings`) and MPS (same chip + `mps-control-daemon`, needs `MPSSupport` with DynamicMIG off).
- **Stage 2B** — ResourceQuota (`count:2` admitted / `count:3` rejected, charged at creation — key must match the claim's DeviceClass), admin-access (labeled accept / unlabeled reject), no-preemption (all-8 hog not evicted, high-prio stays Pending).
- **Stage 2C** — `count:2` (2 distinct chips), `matchAttribute numaNode` + domain-split `numaNode` CEL (both NUMA-0), `pcieRoot` match unschedulable (negative), ResourceClaimTemplate at Deployment `replicas:3` (3 owner-referenced claims, GC'd on scale-to-0). The node splits NUMA 4/4 with distinct PCIe roots exactly as documented.
- **Blocked items** A3/B4/D1 confirmed non-functional here (gate off): `DeviceTaintRule` CRD absent; `extendedResourceName` / consumable `capacity` fields accepted-but-pruned.

**Stage 3 (post-GATE: DynamicMIG, MIG co-location, continuity, counter model) was NOT run** — it needs the
irreversible gate. Its figures (specific device names, the ~1.0 s heartbeat gap, ~77 s same-chip carve,
driver `595.91.7`) are **prior-cluster** results, to be re-confirmed after the gate.

---

## References

- [DRA concepts](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/) ·
  [feature gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) ·
  [quota for DRA](https://kubernetes.io/docs/concepts/policy/resource-quotas/) ·
  [device taints](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/device-taints/)
- [DRA GA — K8s 1.34 blog](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/) ·
  [consumable capacity — K8s 1.34 blog](https://kubernetes.io/blog/2025/09/18/kubernetes-v1-34-dra-consumable-capacity/)
- NVIDIA DRA driver: [gpu-allocation](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/concepts/gpu-allocation/) ·
  [time-slicing](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/time-slicing/) ·
  [MPS](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/mps/) ·
  [MIG](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/mig/) ·
  [feature-gates](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/reference/feature-gates/)
- NVIDIA on OpenShift: [dra-gpu-ocp](https://docs.nvidia.com/datacenter/cloud-native/openshift/latest/dra-gpu-ocp.html)
- Red Hat: [DRA GA in OCP 4.21](https://developers.redhat.com/articles/2026/03/25/dynamic-resource-allocation-goes-ga-red-hat-openshift-421-smarter-gpu) ·
  [Multitenant AI inference with DRA](https://developers.redhat.com/articles/2026/08/03/multitenant-ai-inference-dynamic-resource-allocation-openshift)
- MIG partitioning: [`../mig/poc.md`](../mig/poc.md) · Cluster provisioning: [`../ibmc/openshift-h200-provisioning.md`](../ibmc/openshift-h200-provisioning.md) · RHOAI: [`../ibmc/rhoai-3.5-deploy.md`](../ibmc/rhoai-3.5-deploy.md)
