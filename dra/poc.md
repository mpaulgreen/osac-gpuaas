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

> **Live cluster status (2026-12-06):** this cluster has since completed the full walkthrough — the
> `TechPreviewNoUpgrade` gate is crossed and DynamicMIG is on, with every stage validated live (see
> Validation provenance). The "starting state" above is the **Stage-1 entry point this guide assumes**; to
> reproduce from scratch, rebuild and begin here.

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
| `DRAExtendedResource` (classic limits ↔ DRA) | **Alpha** | ❌ **never on 4.22** | the Kueue bridge (§D2) |
| `DRAConsumableCapacity` (fractional share) | **Alpha** | ❌ **never on 4.22** | independent-pod sharing (§A3), `distinctAttribute` (§C4) |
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

- **`ClusterPolicy` and `GPUCluster` are mutually exclusive — one-way.** `oc delete clusterpolicy gpu-cluster-policy` before `GPUCluster` applies; both CRs are effectively irreversible once created (migrate back only via Full Cleanup, §12). *(Already done on this cluster.)*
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
- **`distinctAttribute` (device spread) is blocked here** — schema-present but apiserver-pruned; gated by `DRAConsumableCapacity` (alpha, never on 4.22). Only `matchAttribute` runs (§C4).
- **`DynamicMIG` required for all MIG+DRA** — MIG placements appear only when `DynamicMIG: true` (+ the gate); there is no separate "static MIG + DRA" mode. On this build they are published **inside the `gpu.nvidia.com` slices** (26 devices/chip, tagged `type == 'mig'`), **not** under a separate `mig.nvidia.com` driver — the `mig.nvidia.com` *DeviceClass* is name-only (selects `gpu.nvidia.com` devices with `type == 'mig'`). Verified live 2026-12-06.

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

> **Release semantics — why `.status.allocation` can read empty.** DRA allocates the device when the pod is **scheduled** and releases it when the **last pod using the claim stops**. With a short-lived pod (`restartPolicy: Never` + a few-second command), the claim deallocates the moment the pod `Completed`, so `.status.allocation`/`.status.reservedFor` snap back to empty (`{}`) — the claim object persists, empty and reusable. That is why the pod above holds with `sleep 300`: query **while Running**. A `ResourceClaimTemplate` instead gives one auto-generated claim per pod, GC'd with the pod (§C3).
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

**Prerequisite — enable the `TimeSlicingSettings` driver gate (once).** On v26.7.3 any `strategy: TimeSlicing` (default interval included) **fails preparation** without it (`"TimeSlicingSettings" feature gate is not enabled`). It is a *driver* gate — it coexists with everything (not in DynamicMIG's exclusivity set) and needs **no** K8s FeatureSet change (no `TechPreviewNoUpgrade`):

```bash
oc patch gpucluster gpu-cluster --type=merge \
  -p '{"spec":{"draDriver":{"featureGates":{"TimeSlicingSettings":true}}}}'
# driver pods roll; confirm:
oc get gpucluster gpu-cluster -o jsonpath='{.spec.draDriver.featureGates}{"\n"}'   # {"TimeSlicingSettings":true}
```

Then apply the claim and a two-container pod — **both containers reference the same request**, so they land on one device and share it:

```bash
cat <<'EOF' | oc apply -f -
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
apiVersion: v1
kind: Pod
metadata: { name: ts-test, namespace: poc-dra-phase2 }
spec:
  containers:
    - name: ca
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","echo [ca]; nvidia-smi -L; sleep 300"]
      resources: { claims: [{ name: gpu, request: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
    - name: cb
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","echo [cb]; nvidia-smi -L; sleep 300"]
      resources: { claims: [{ name: gpu, request: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: ts-shared-gpu }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib } }]
  restartPolicy: Never
EOF

oc wait pod/ts-test -n poc-dra-phase2 --for=condition=Ready --timeout=150s
oc get resourceclaim ts-shared-gpu -n poc-dra-phase2 \
  -o jsonpath='{range .status.allocation.devices.results[*]}device={.device} pool={.pool}{"\n"}{end}'
oc logs ts-test -n poc-dra-phase2 -c ca    # GPU 0: … (UUID: GPU-<X>)
oc logs ts-test -n poc-dra-phase2 -c cb    # GPU 0: … (UUID: GPU-<X>)  ← SAME UUID
```

**Validated live 2026-12-06:** both containers resolved to the **same** chip — device `gpu-4`, identical `GPU-…` UUID in `ca` and `cb` — proving one physical GPU is time-shared across the two containers. Teardown:

```bash
oc delete pod/ts-test resourceclaim/ts-shared-gpu -n poc-dra-phase2
```

**Isolation note:** time-slicing is *temporal* sharing of the full GPU — **no memory or fault isolation**. A density lever for cooperative/same-tenant work, not a multi-tenant boundary (that is MIG). It is a **no-op on MIG devices**.

#### A2. MPS — two containers, one GPU, partitioned threads & memory ✅ (`MPSSupport` driver gate; ⊥ DynamicMIG)

MPS gives *spatial* sharing: concurrent CUDA contexts with a per-client thread-% cap and pinned-memory limit. `MPSSupport` is a *driver* gate (**no** K8s FeatureSet / `TechPreviewNoUpgrade` needed) but is **⊥ DynamicMIG** — fine now because DynamicMIG is off. It **coexists with `TimeSlicingSettings`** at the gate level; the MPS-vs-time-slicing exclusivity is per *claim* (MPS needs `EXCLUSIVE_PROCESS` compute mode, time-slicing `DEFAULT`).

**Prerequisite — enable the `MPSSupport` driver gate:**

```bash
oc patch gpucluster gpu-cluster --type=merge \
  -p '{"spec":{"draDriver":{"featureGates":{"MPSSupport":true}}}}'
oc rollout status ds/nvidia-dra-driver-kubelet-plugin -n nvidia-gpu-operator --timeout=180s
# ResourceSlices stay at 8 whole-GPU devices (MPS is a whole-GPU mode — no new slice)
```

Then the claim (carrying the MPS `GpuConfig`) and a two-container pod sharing it:

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: mps-shared-gpu, namespace: poc-dra-phase2 }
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
              strategy: MPS
              mpsConfig:
                defaultActiveThreadPercentage: 50      # each client ≤ 50% of SMs
                defaultPinnedDeviceMemoryLimit: 10Gi   # each client ≤ 10Gi pinned
---
apiVersion: v1
kind: Pod
metadata: { name: mps-test, namespace: poc-dra-phase2 }
spec:
  containers:
    - name: ca
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","echo [ca]; nvidia-smi -L; env | grep -i CUDA_MPS | sort; sleep 300"]
      resources: { claims: [{ name: gpu, request: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
    - name: cb
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","echo [cb]; nvidia-smi -L; env | grep -i CUDA_MPS | sort; sleep 300"]
      resources: { claims: [{ name: gpu, request: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: mps-shared-gpu }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib } }]
  restartPolicy: Never
EOF

oc wait pod/mps-test -n poc-dra-phase2 --for=condition=Ready --timeout=180s
oc logs mps-test -n poc-dra-phase2 -c ca   # same UUID + CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps
oc logs mps-test -n poc-dra-phase2 -c cb   # same UUID + CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps
oc get pods -n nvidia-gpu-operator | grep mps-control-daemon   # per-claim MPS daemon, Running
oc delete pod/mps-test resourceclaim/mps-shared-gpu -n poc-dra-phase2
```

**Validated live 2026-12-06:** both containers resolved to the **same** chip (device `gpu-0`, identical `GPU-d613b2f6-…` UUID), each with `CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps` injected, and the driver spun up a **per-claim MPS control daemon** (`mps-control-daemon-…` in `nvidia-gpu-operator`). The thread-% and pinned-memory caps are enforced by that daemon (registered per client), **not** surfaced as container env. `MPSSupport` is settable through the operator-managed GPUCluster — no hand-rolled Helm. The DynamicMIG exclusivity is enforced at the driver, so a node is *either* an MPS node *or* a DynamicMIG node — a scheduling-pool decision. **Turn `MPSSupport` back off before Stage 3** (it blocks DynamicMIG):

```bash
oc patch gpucluster gpu-cluster --type=merge \
  -p '{"spec":{"draDriver":{"featureGates":{"MPSSupport":false}}}}'
```

**Isolation note:** MPS is *spatial* sharing — concurrent CUDA contexts on one GPU, **stronger than time-slicing**. On Hopper each client runs in its **own GPU address space** (Volta+ memory protection), so one client cannot read or corrupt another's memory, and it gets a *soft* pinned-memory cap plus an SM thread-% limit. Fault **containment** is also improved — a client's own fatal fault terminates just that client, not its neighbours. But the caps are **limits, not guaranteed reservations** (no hard QoS — an idle neighbour's share isn't held for it), and **GPU-wide errors** (ECC, a GPU reset, some XIDs) still take down **all** co-resident clients — there is no hardware fault domain. A density-with-soft-QoS lever for *trusted/cooperative* tenants, **not** a hardware multi-tenant boundary (that is MIG). Like time-slicing, MPS is a **whole-GPU mode — ⊥ DynamicMIG**.

> **Sharing spectrum:** time-slicing = *no* isolation (turns) · MPS = *soft* isolation (caps + per-client address space, shared fault domain) · MIG = *hard* isolation (hardware partition).

#### A3. Consumable capacity — independent pods sharing one GPU ⛔ blocked on 4.22

The only mechanism by which **separate** pods/claims share one physical GPU (driver publishes `allowMultipleAllocations: true`; each claim requests a slice of capacity). Requires the NVIDIA `ConsumableShares` driver gate, which needs the Kubernetes `DRAConsumableCapacity` gate — **alpha, not in `TechPreviewNoUpgrade`, never reachable here** (§2). It is accounting-only (no isolation beyond MIG). **Roadmap:** `DRAConsumableCapacity` → Beta in **K8s 1.36**.

### B. Multi-tenant quota & isolation

#### B1. ResourceQuota — cap a tenant's GPU consumption ✅ (GA)

`ResourceQuota` is a core-K8s per-namespace ceiling — here **namespace = tenant**. It enforces **two independent caps**: (a) total **devices** of a *named DeviceClass* (key `<class>.deviceclass.resource.k8s.io/devices`), and (b) total **ResourceClaim objects** regardless of class (`count/resourceclaims.resource.k8s.io`). Both are **hard** — the offending create is rejected at admission — and the device count is charged **at claim creation**, before any pod binds, so a tenant can't over-reserve even speculatively.

```bash
# 1) the tenant's quota: ≤ 2 whole gpu.nvidia.com GPUs, ≤ 3 claim objects
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: ResourceQuota
metadata: { name: tenant-gpu-quota, namespace: poc-dra-phase2 }
spec:
  hard:
    gpu.nvidia.com.deviceclass.resource.k8s.io/devices: "2"   # ≤ 2 whole GPUs of this class
    count/resourceclaims.resource.k8s.io: "3"                 # ≤ 3 claim objects (any class)
EOF

# 2) a count:2 claim is ADMITTED and charged immediately — note there is NO pod
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: q-pair, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 2 }}] }
EOF
oc describe resourcequota tenant-gpu-quota -n poc-dra-phase2   # devices: used 2 / hard 2 — with no pod

# 3) one MORE device is REJECTED at admission
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: q-extra, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 1 }}] }
EOF
#  -> Error ... forbidden: exceeded quota: tenant-gpu-quota, requested: …/devices=1, used: …=2, limited: …=2

# 4) GOTCHA — a claim on a DIFFERENT class the quota didn't name slips through:
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: q-h100, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: nvidia-h100, count: 2 }}] }
EOF
oc describe resourcequota tenant-gpu-quota -n poc-dra-phase2   # gpu.nvidia.com still 2; only resourceclaims moves 1->2

# cleanup
oc delete resourcequota/tenant-gpu-quota resourceclaim/q-pair resourceclaim/q-h100 -n poc-dra-phase2
```

**Validated live 2026-12-06:** step 2 showed `gpu.nvidia.com.deviceclass.resource.k8s.io/devices  2  2`
(used = hard) **with no pod scheduled** — the charge lands at claim creation; step 3 was rejected verbatim
with the `exceeded quota … used: …=2, limited: …=2` error; step 4's `nvidia-h100` claim was **admitted**
despite the `gpu.nvidia.com` device cap being full, with `used` for `gpu.nvidia.com` unchanged at 2 (only
`count/resourceclaims` rose 1→2).

> **⚠️ The quota key's DeviceClass must match the class the claim actually uses** (step 4 is why). The key
> is `<deviceclass-name>.deviceclass.resource.k8s.io/devices` — the dotted form works verbatim even though
> `gpu.nvidia.com` itself contains dots (K8s splits the key only at the `/`). A quota keyed on
> `gpu.nvidia.com` silently counts **zero** against a tenant claiming a custom class like `nvidia-h100`.
> So **key the quota on the exact class your tenants claim** (e.g.
> `nvidia-h100.deviceclass.resource.k8s.io/devices`), or cap every class you expose;
> `count/resourceclaims.resource.k8s.io` is the catch-all that caps claim *objects* regardless of class.

#### B2. Admin access — privileged inspection of in-use devices, namespace-gated ✅ (`DRAAdminAccess`, Beta/on)

**What this proves.** A cloud operator sometimes has to look at a GPU a tenant is *actively running on* — read
health/ECC/temperature, run diagnostics, attach a monitoring agent — **without** evicting the tenant, waiting
for the device to free, or burning a normal allocation slot (which would count against quota and block real
work). Normal DRA allocation is **exclusive**: a device already in a claim's `reservedFor` cannot be handed to
another claim (that is exactly why the greedy control below stays `Pending`). `adminAccess: true` is the
escape hatch — such a claim is allocated *onto in-use devices* and is **not** counted as a normal consumer, so
it neither blocks nor is blocked by the tenant. The danger is obvious: if any tenant could set it, they'd peek
at or attach to other tenants' GPUs. So it is gated at the **namespace** level by the label
`resource.kubernetes.io/admin-access: "true"`, which only a cluster-admin can apply — a tenant confined to
their own (unlabelled) namespace literally cannot create such a claim; admission rejects it. **GPUaaS:** the
operator's observability / maintenance plane is separated from tenant workloads by **RBAC + a namespace
label**, not by trust.

```bash
# 1) A tenant in their own UNLABELLED namespace cannot self-grant admin access -> REJECTED at admission
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: admin-inspect, namespace: poc-dra-phase2 }
spec:
  devices:
    requests:
      - name: gpu
        exactly: { deviceClassName: gpu.nvidia.com, allocationMode: All, adminAccess: true }
EOF
#  -> The ResourceClaim "admin-inspect" is invalid: spec.devices.requests[0].adminAccess: Forbidden:
#     admin access to devices requires the `resource.kubernetes.io/admin-access: true` label on the namespace

# 2) An admin creates a LABELLED operator namespace; the identical claim is now ACCEPTED (stays unallocated)
oc create ns poc-dra-admin
oc label  ns poc-dra-admin resource.kubernetes.io/admin-access=true
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: admin-inspect, namespace: poc-dra-admin }
spec:
  devices:
    requests:
      - name: gpu
        exactly: { deviceClassName: gpu.nvidia.com, allocationMode: All, adminAccess: true }
EOF

# 3) Non-blocking proof. A tenant holds ONE real GPU; a normal greedy claim is then starved, but the admin
#    claim overlaps the in-use GPU anyway — the ONLY difference between greedy and admin is adminAccess:true.
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: tenant-gpu, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 1 }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: tenant-wl, namespace: poc-dra-phase2 }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; echo TENANT-UP; sleep 600"]
      resources: { claims: [{ name: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: tenant-gpu }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib }}]
  restartPolicy: Never
EOF
oc wait pod/tenant-wl -n poc-dra-phase2 --for=condition=Ready --timeout=180s
TEN_UUID=$(oc logs tenant-wl -n poc-dra-phase2 | sed -n 's/.*UUID: \(GPU-[0-9a-f-]*\).*/\1/p')
oc get resourceclaim tenant-gpu -n poc-dra-phase2 \
  -o jsonpath='tenant device={.status.allocation.devices.results[0].device} UUID='"$TEN_UUID"'{"\n"}'

# 3a) NEGATIVE CONTROL — a NORMAL allocationMode:All claim can't touch the in-use GPU -> stays Pending
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: greedy, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, allocationMode: All }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: greedy-wl, namespace: poc-dra-phase2 }
spec:
  containers:
    - { name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpu }] } }
  resourceClaims: [{ name: gpu, resourceClaimName: greedy }]
  restartPolicy: Never
EOF

# 3b) ADMIN — a pod references the adminAccess claim; it is allocated ALL 8 incl the tenant's in-use GPU
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Pod
metadata: { name: admin-wl, namespace: poc-dra-admin }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; echo ADMIN-UP; sleep 600"]
      resources: { claims: [{ name: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: admin-inspect }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib }}]
  restartPolicy: Never
EOF
oc wait pod/admin-wl -n poc-dra-admin --for=condition=Ready --timeout=180s

# the payoff: admin pod sees the tenant's exact UUID; tenant still Running; greedy still Pending
oc logs admin-wl -n poc-dra-admin | grep "$TEN_UUID"                 # same chip the tenant holds
oc get resourceclaim admin-inspect -n poc-dra-admin \
  -o jsonpath='admin devices={range .status.allocation.devices.results[*]}{.device} {end}{"\n"}'  # 8, incl tenant's
oc get pod tenant-wl greedy-wl -n poc-dra-phase2                     # tenant-wl Running, greedy-wl Pending
oc get event -n poc-dra-phase2 --field-selector involvedObject.name=greedy-wl | grep FailedScheduling

# cleanup (deleting the operator ns takes the admin claim+pod+label with it)
oc delete pod/tenant-wl pod/greedy-wl resourceclaim/tenant-gpu resourceclaim/greedy -n poc-dra-phase2
oc delete ns poc-dra-admin
```

**Validated live 2026-12-06:** step 1 was rejected verbatim with
`spec.devices.requests[0].adminAccess: Forbidden: admin access to devices requires the`
`resource.kubernetes.io/admin-access: true label on the containing namespace`; the identical claim in the
labelled `poc-dra-admin` was **accepted** (unallocated, no pod). In step 3 the tenant landed on `gpu-5`
(`GPU-72b6f739-…-5084d6b4712a`); the normal `greedy` All-claim stayed **Pending**
(`FailedScheduling … cannot allocate all claims … Preemption is not helpful`); the `adminAccess` claim was
allocated **all 8** devices **including `gpu-5`**, and `admin-wl`'s `nvidia-smi -L` listed the tenant's exact
UUID — while `tenant-wl` stayed **Running** (`reservedFor=tenant-wl` intact) and `greedy-wl` stayed Pending.
The *only* difference between the starved `greedy` and the admitted admin claim is `adminAccess: true`.

> **⚠️ `adminAccess` is namespace-scoped, not RBAC-scoped.** The gate is the `resource.kubernetes.io/admin-access`
> label on the *claim's* namespace — **anyone who can create a ResourceClaim in a labelled namespace gets
> admin access**. So treat the label as a privilege boundary: apply it only to operator-owned namespaces and
> keep tenant RBAC out of them (tenants own namespaced claims in their *own* unlabelled namespaces; admins own
> the cluster-scoped `DeviceClass`/`ResourceSlice` and the labelled operator namespaces). An adminAccess claim
> also **does not release the device** from the tenant — it overlaps read-wise; it is for inspection, not for
> running a second competing workload on the chip.

#### B3. No preemption — the fairness fact that shapes multi-tenancy ✅

**What this proves.** Kubernetes pod priority lets a high-priority pod **evict** lower-priority pods to free
*node-level* resources — CPU, memory, and classic `nvidia.com/gpu` device-plugin counts. **DRA devices are
not in that set.** The scheduler cannot free a `resource.k8s.io` device by killing its holder, so a
higher-priority claim that needs a busy GPU simply stays `Pending` — even when its PriorityClass carries the
default `PreemptLowerPriority` policy. The scheduler says so explicitly: `Preemption is not helpful for
scheduling`. **GPUaaS implication:** priority alone **never** guarantees a high-tier tenant can *seize* a GPU
from a lower tier; guarantees need an **admission/quota** layer (§B1, or Kueue §D) that stops the low tier
grabbing the capacity in the first place, plus — for hard guarantees — **reserved capacity** (dedicated node
pools / pre-provisioned MIG for I3). This is the single most important fairness fact for multi-tenant design
(first flagged at §1).

```bash
# two tiers: low=100, high=100000 (high keeps the default PreemptLowerPriority policy)
cat <<'EOF' | oc apply -f -
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: dra-low }
value: 100
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: dra-high }
value: 100000
EOF

# 1) LOW-priority tenant grabs ALL 8 GPUs and holds them
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: hog, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, allocationMode: All }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: hog-wl, namespace: poc-dra-phase2 }
spec:
  priorityClassName: dra-low
  containers:
    - { name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpu }] } }
  resourceClaims: [{ name: gpu, resourceClaimName: hog }]
  restartPolicy: Never
EOF
oc wait pod/hog-wl -n poc-dra-phase2 --for=condition=Ready --timeout=120s
oc get resourceclaim hog -n poc-dra-phase2 \
  -o jsonpath='hog holds={range .status.allocation.devices.results[*]}{.device} {end}{"\n"}'   # all 8

# 2) HIGH-priority tenant asks for just ONE GPU -> stays Pending, hog is NOT evicted
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: vip, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 1 }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: vip-wl, namespace: poc-dra-phase2 }
spec:
  priorityClassName: dra-high
  containers:
    - { name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpu }] } }
  resourceClaims: [{ name: gpu, resourceClaimName: vip }]
  restartPolicy: Never
EOF
sleep 15
oc get pod hog-wl vip-wl -n poc-dra-phase2 \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,PRIO:.spec.priority'   # hog Running/100, vip Pending/100000
oc get event -n poc-dra-phase2 --field-selector involvedObject.name=vip-wl | grep FailedScheduling

# cleanup
oc delete pod/hog-wl pod/vip-wl resourceclaim/hog resourceclaim/vip -n poc-dra-phase2
oc delete priorityclass dra-low dra-high
```

**Validated live 2026-12-06:** `hog-wl` (priority **100**) was allocated all 8 devices
(`gpu-0 … gpu-7`) and ran. `vip-wl` (priority **100000** — 1000× higher, for a *single* GPU) stayed
**`Pending`** with `0/4 nodes are available: 4 cannot allocate all claims … preemption: … Preemption is not
helpful for scheduling.`, and `hog-wl` **kept Running** — the far-lower-priority holder was **never evicted**.
Note the message is `Preemption is not helpful`, not a plain `Insufficient` capacity miss: the scheduler
considered preemption and found it useless, because DRA devices can't be freed by eviction.

#### B4. Device taints / tolerations — drain one GPU or slice ⛔ blocked on 4.22

Cordon/evict workloads off a *single* unhealthy device (the DRA analogue of node taints, via `DeviceTaintRule`). `DRADeviceTaints` is **alpha, not in `TechPreviewNoUpgrade`, unreachable here** (§2). **Roadmap:** Beta in **K8s 1.36**, GA in **1.37**. Until then, device maintenance means draining the whole node (DRA driver last).

### C. Multi-GPU allocation & constraints

**What this section proves.** A GPUaaS tenant rarely wants "a GPU" — they want *N* GPUs with a **placement
guarantee**: NUMA-local for memory bandwidth, or spread across failure domains. DRA lets the claim state that
*declaratively* (`count` + `constraints`), the scheduler enforces it against the node's **real hardware
attributes**, and an impossible constraint yields a clean `Pending` instead of a bad placement. C1 is the bare
multi-GPU request; C2 adds topology constraints; C3 is the production shape (per-pod claims, auto-GC). All
three are **GA — no gate**. (C4, MIG co-location, needs the Stage-3 gate.)

#### C1. `count: 2` — two whole GPUs in one claim ✅ (GA)

**Proves:** one request with `count: 2` hands the pod **two distinct physical chips** (not two time-slices of
one). This is the baseline 2-GPU training/inference ask. (`allocationMode: All` instead grabs all 8.)

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: twins, namespace: poc-dra-phase2 }
spec:
  devices: { requests: [{ name: gpus, exactly: { deviceClassName: gpu.nvidia.com, count: 2 }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: twins-wl, namespace: poc-dra-phase2 }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; sleep 600"]
      resources: { claims: [{ name: gpus }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpus, resourceClaimName: twins }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib }}]
  restartPolicy: Never
EOF
oc wait pod/twins-wl -n poc-dra-phase2 --for=condition=Ready --timeout=180s
oc logs twins-wl -n poc-dra-phase2 | grep "NVIDIA H100"          # two GPU lines, two distinct UUIDs
oc get resourceclaim twins -n poc-dra-phase2 \
  -o jsonpath='devices={range .status.allocation.devices.results[*]}{.device} {end}{"\n"}'   # two distinct gpu-N
oc delete pod/twins-wl resourceclaim/twins -n poc-dra-phase2
```

**Validated live 2026-12-06:** allocated `gpu-5 gpu-4`; `nvidia-smi -L` listed two chips with distinct UUIDs
(`GPU-72b6f739-…` and `GPU-202473e9-…`).

#### C2. Topology constraints on real node attributes — `numaNode` & `pcieRoot` ✅ (GA)

**Proves:** the 8 chips are **not interchangeable**, and a tenant (or the platform) can constrain *where* the
2 GPUs land. On `ocp-h200-0` the chips split **4 per NUMA node** (gpu-0..3 → `numaNode=1`, gpu-4..7 →
`numaNode=0`), and **every chip sits on its own PCIe root**. Two tools: `constraints.matchAttribute` ("all
devices in this request must share this attribute value") and a per-request CEL `selector` ("only devices
matching this predicate are eligible"). An unsatisfiable constraint is a clean negative — `Pending`, never a
silent bad placement.

DRA uses **delayed allocation** (`WaitForFirstConsumer`): a claim with no pod sits unallocated, so each claim
below carries a `ubi-micro` sleep pod to trigger scheduling (these pods only *hold* the GPUs — no `nvidia-smi`,
so no driver-lib mount is needed).

```bash
# C2a — matchAttribute numaNode: the two GPUs must share a NUMA node (NUMA-local multi-GPU)
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: numa-local, namespace: poc-dra-phase2 }
spec:
  devices:
    requests: [{ name: gpus, exactly: { deviceClassName: gpu.nvidia.com, count: 2 }}]
    constraints: [{ requests: [gpus], matchAttribute: resource.kubernetes.io/numaNode }]
---
apiVersion: v1
kind: Pod
metadata: { name: numa-local-wl, namespace: poc-dra-phase2 }
spec:
  containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpus }] } }]
  resourceClaims: [{ name: gpus, resourceClaimName: numa-local }]
  restartPolicy: Never
EOF

# C2b — CEL selector pinning numaNode == 0 (only gpu-4..7 are eligible)
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: numa-zero, namespace: poc-dra-phase2 }
spec:
  devices:
    requests:
      - name: gpus
        exactly:
          deviceClassName: gpu.nvidia.com
          count: 2
          selectors:
            - cel: { expression: "has(device.attributes['resource.kubernetes.io'].numaNode) && device.attributes['resource.kubernetes.io'].numaNode == 0" }
---
apiVersion: v1
kind: Pod
metadata: { name: numa-zero-wl, namespace: poc-dra-phase2 }
spec:
  containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpus }] } }]
  resourceClaims: [{ name: gpus, resourceClaimName: numa-zero }]
  restartPolicy: Never
EOF

# C2c — matchAttribute pcieRoot: NEGATIVE. No two chips share a root, so count:2 can never satisfy it.
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: same-root, namespace: poc-dra-phase2 }
spec:
  devices:
    requests: [{ name: gpus, exactly: { deviceClassName: gpu.nvidia.com, count: 2 }}]
    constraints: [{ requests: [gpus], matchAttribute: resource.kubernetes.io/pcieRoot }]
---
apiVersion: v1
kind: Pod
metadata: { name: same-root-wl, namespace: poc-dra-phase2 }
spec:
  containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpus }] } }]
  resourceClaims: [{ name: gpus, resourceClaimName: same-root }]
  restartPolicy: Never
EOF

oc wait pod/numa-local-wl pod/numa-zero-wl -n poc-dra-phase2 --for=condition=Ready --timeout=120s

# which chips did each satisfiable claim get?
oc get resourceclaim numa-local numa-zero -n poc-dra-phase2 \
  -o jsonpath='{range .items[*]}{.metadata.name}: {range .status.allocation.devices.results[*]}{.device} {end}{"\n"}{end}'
# cross-check those names against each GPU's NUMA node (gpu-0..3=numa1, gpu-4..7=numa0):
oc get resourceslice -o json | jq -r '[.items[].spec.devices[]
  | select(.attributes["resource.kubernetes.io/numaNode"])
  | "\(.name)=numa\(.attributes["resource.kubernetes.io/numaNode"].int)"] | sort | join("  ")'

# the pcieRoot claim can't be satisfied -> its pod stays Pending
oc get pod same-root-wl -n poc-dra-phase2 -o jsonpath='same-root-wl={.status.phase}{"\n"}'
oc get event -n poc-dra-phase2 --field-selector involvedObject.name=same-root-wl | grep FailedScheduling

# cleanup
oc delete pod/numa-local-wl pod/numa-zero-wl pod/same-root-wl \
  resourceclaim/numa-local resourceclaim/numa-zero resourceclaim/same-root -n poc-dra-phase2
```

**Validated live 2026-12-06:** **C2a** (`numa-local`) landed `gpu-5 gpu-4` — both `numaNode=0`, constraint
held. **C2b** (`numa-zero`) landed `gpu-7 gpu-6` — a different pair, but both from the `numaNode=0` set
{gpu-4..7}, exactly as the CEL demanded (the scheduler is free to pick *which* two in the set). **C2c**
(`same-root`) stayed **`Pending`** with `0/4 nodes are available: 4 cannot allocate all claims` — no pair
shares a PCIe root, the clean negative. (The NUMA map printed `gpu-0..3=numa1`, `gpu-4..7=numa0`.)

> **NVLink/clique is N/A on a single node.** There is no `nvlink`/`clique`/`board` attribute; "same NVLink
> domain" is a multi-node fabric (GB200, ComputeDomain driver) or an NVSwitch/Fabric-Manager (`partitionN`,
> alpha) property. On this node the only topology levers are `numaNode`/`pcieRoot` (above) and `parentUUID`
> (MIG co-location, §C4 — Stage 3).

#### C3. ResourceClaimTemplate at Deployment scale — per-pod claim + GC ✅ (GA)

**Proves:** you don't hand-author one `ResourceClaim` per replica. A `ResourceClaimTemplate` referenced by a
Deployment auto-mints **one claim per pod**, each **owner-referenced** to its pod, each on a **distinct**
chip — and scaling the Deployment to 0 **garbage-collects** all of them via the owner-ref cascade. This is the
production shape for Deployments/Jobs.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata: { name: one-gpu-tmpl, namespace: poc-dra-phase2 }
spec:
  spec:
    devices: { requests: [{ name: gpu, exactly: { deviceClassName: gpu.nvidia.com, count: 1 }}] }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: fleet, namespace: poc-dra-phase2 }
spec:
  replicas: 3
  selector: { matchLabels: { app: fleet } }
  template:
    metadata: { labels: { app: fleet } }
    spec:
      containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpu }] } }]
      resourceClaims: [{ name: gpu, resourceClaimTemplateName: one-gpu-tmpl }]
EOF
oc rollout status deploy/fleet -n poc-dra-phase2 --timeout=180s
oc get resourceclaim -n poc-dra-phase2 \
  -o jsonpath='{range .items[*]}{.metadata.name}  dev={.status.allocation.devices.results[0].device}  owner={.metadata.ownerReferences[0].kind}{"\n"}{end}'
oc scale deploy/fleet -n poc-dra-phase2 --replicas=0      # wait for pods to terminate -> claims GC to 0
oc delete deploy/fleet resourceclaimtemplate/one-gpu-tmpl -n poc-dra-phase2
```

**Validated live 2026-12-06:** `replicas: 3` produced **3** template-generated claims
(`fleet-…-gpu-…`), each `ownerReferences.kind=Pod`, on **3 distinct chips** (`gpu-5`, `gpu-4`, `gpu-3`). After
`--replicas=0` and the pods finished terminating, `oc get resourceclaim` returned **0** — all three GC'd by
the owner-ref cascade. (**SCC gotcha, §3:** controller-managed pods can't mount the `hostPath` driver-lib dir,
so these use `ubi-micro` and skip `nvidia-smi`.)

> **C4 (co-locate MIG slices) and `distinctAttribute` need MIG / the gate** — C4 is in **Stage 3**;
> `distinctAttribute` (device spread, the inverse of `matchAttribute`) is **blocked** (§3, gated by
> `DRAConsumableCapacity`).

### D. Kueue / extended-resource bridge

**What this section is about.** [Kueue](../kueue/) is a job-queueing + fair-share layer that admits whole
workloads against tenant quotas (see its own guide). DRA and Kueue don't yet compose — Kueue accounts in
classic `nvidia.com/gpu` device-plugin units, not DRA `ResourceClaim`s. This section is the **gap map**: D1 is
the quota half you *can* have today, D2 is the classic↔DRA bridge that's **blocked**, and D3 is the real
integration that's **upstream-pending**.

#### D1. ResourceQuota — the quota half you can have today ✅ (GA)

**Proves:** you can enforce **hard per-tenant GPU caps at admission, with no Kueue and no gate** — this is the
*quota* half of what Kueue would give you. What it does **not** give: Kueue's **queueing, borrowing, and
fair-share** (a rejected claim just fails; it doesn't wait in an ordered line). For hard tenant caps today,
this is the whole story. It is already written and live-tested as **§B1** — a `count:2` claim admitted, a 3rd
device rejected at admission, validated 2026-12-06 — so use that runnable block directly; there is nothing
extra to run here.

#### D2. `DRAExtendedResource` — the classic↔DRA bridge ⛔ blocked on 4.22

**Would prove:** a DeviceClass advertising `extendedResourceName: nvidia.com/gpu` lets a legacy pod keep its
classic `resources.limits: { nvidia.com/gpu: 1 }` while **DRA satisfies it underneath** — the migration lever,
and how existing Kueue/cluster-autoscaler accounting (which counts `nvidia.com/gpu`) keeps working during a
move to DRA. `DRAExtendedResource` is **alpha, not in `TechPreviewNoUpgrade`, unreachable here**. The field is
in the schema but is **silently pruned on write** while the gate is off — a clean negative:

```bash
# the field exists in the DeviceClass schema...
oc explain deviceclass.spec.extendedResourceName | head -2
# ...but is dropped on write while DRAExtendedResource is off (dry-run persists nothing):
cat <<'EOF' | oc apply --dry-run=server -o json -f - | jq -c '.spec'
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata: { name: gpu-extres }
spec:
  extendedResourceName: nvidia.com/gpu
  selectors:
    - cel: { expression: "device.driver == 'gpu.nvidia.com'" }
EOF
```

**Validated live 2026-12-06:** the returned `spec` was `{"selectors":[{"cel":{"expression":"device.driver ==
'gpu.nvidia.com'"}}]}` — `extendedResourceName` **pruned**, so no legacy `nvidia.com/gpu: 1` pod can be
satisfied by DRA on this cluster. **Roadmap:** Beta in **K8s 1.36** — the piece to validate first on a future
4.23+ / `CustomNoUpgrade` cluster.

#### D3. True DRA-in-Kueue — upstream-pending

**Would give:** native Kueue management of `ResourceClaim` workloads — queueing, cohorts, borrowing, fair-share
over DRA devices (the full picture the [Kueue diagram](../kueue/) describes, but keyed on claims instead of
`nvidia.com/gpu` counts). There is **no downstream ETA**, and nothing to run. Until it ships, pick a camp:
**(a)** device-plugin + Kueue for full quota/queueing, or **(b)** DRA for attribute-based allocation +
`ResourceQuota` caps (§D1). RHOAI 3.5 is camp **(a)** — its `HardwareProfile` maps to `nvidia.com/gpu`
device-plugin resources, **not** DRA claims, so a DRA-native serving path runs through hand-authored DRA
manifests today, not RHOAI.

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
# MIG placements are published UNDER the gpu.nvidia.com driver — there is NO separate mig.nvidia.com
# driver slice on this build (v26.7.3 / DRA v0.5.1). Filter gpu.nvidia.com, not mig.nvidia.com:
oc get resourceslices -o json | jq -r '.items[] | select(.spec.driver=="gpu.nvidia.com") | "\(.spec.nodeName): \(.spec.devices|length) devices"'
# Expect 9 gpu.nvidia.com slices: one 0-device "header" (holds sharedCounters) + 8 chips × 26 devices
# (whole GPU + every MIG placement + consumesCounters) — see §8
```

**Validated live 2026-12-06 on THIS cluster:** setting the gate rolled the control-plane cleanly (all
operators healthy, 4 nodes Ready, OCP still 4.22.22); the `DynamicMIG` patch restarted the kubelet-plugin
(no "fields dropped") and it announced the MIG placements. Inventory became **9 `gpu.nvidia.com` slices —
1 header (0 devices) + 8 × 26** (208 logical devices). **There is no `mig.nvidia.com` *driver* slice** — the
`mig.nvidia.com` *DeviceClass* exists (below) but selects `gpu.nvidia.com`-driver devices by
`attributes['gpu.nvidia.com'].type == 'mig'`.

### MIG DeviceClass + on-demand `1g.10gb` (I0 Sandbox)

The DeviceClass. **Select on the `profile` attribute, not on `device.driver`** — MIG devices are published
under the `gpu.nvidia.com` driver (not `mig.nvidia.com`), so a `device.driver == "mig.nvidia.com"` check would
match **nothing**. The `has()` guard skips whole-GPU devices (which have no `profile`):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata: {name: nvidia-mig-1g10gb}
spec:
  selectors:
    - cel:
        expression: >
          has(device.attributes['gpu.nvidia.com'].profile) &&
          device.attributes['gpu.nvidia.com'].profile == '1g.10gb'
EOF
```

Then the claim + pod (same shape as Stage 1, `deviceClassName: nvidia-mig-1g10gb`; `poc4-dra` is the Stage-1 privileged namespace — create it if needed):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: mig-1g10gb-claim, namespace: poc4-dra }
spec:
  devices:
    requests:
      - name: gpu
        exactly: { deviceClassName: nvidia-mig-1g10gb, count: 1 }
---
apiVersion: v1
kind: Pod
metadata: { name: mig-test, namespace: poc4-dra }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; echo 'MIG DRA SUCCESS'; sleep 300"]
      resources: { claims: [{ name: gpu, request: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: mig-1g10gb-claim }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib } }]
  restartPolicy: Never
EOF

oc wait pod/mig-test -n poc4-dra --for=condition=Ready --timeout=180s
oc logs mig-test -n poc4-dra            # nvidia-smi shows a MIG device, ~9.5 GB (e.g. gpu-N-mig-1g10gb-19-0)
oc delete pod/mig-test resourceclaim/mig-1g10gb-claim -n poc4-dra
```

> **Validated live 2026-12-06 on THIS cluster (gate crossed).** With `DynamicMIG` on, the `nvidia-mig-1g10gb`
> class allocated a real `1g.10gb` slice: the claim resolved to `gpu-2-mig-1g10gb-19-0`, and `nvidia-smi -L`
> inside the pod reported `GPU 0: NVIDIA H100 80GB HBM3 … MIG 1g.10gb Device 0: (UUID: MIG-1734c078-…)` with
> `MIG DRA SUCCESS` — an **on-demand carve, no node-label change / no drain**. (The earlier dry-run-only note
> and the prior-cluster figure are superseded by this live run.)

### C4. Co-locate two MIG slices on the same chip — `matchAttribute: parentUUID` ✅ (GA, needs MIG)

**Proves:** you can *deliberately pack* two differently-sized tenant slices onto **one physical GPU** — a
`1g.10gb` and a `2g.20gb` sharing a chip — the bin-packing / co-tenancy lever (the inverse of spread). One
claim carries two MIG requests of different profiles; `constraints.matchAttribute` on `parentUUID` forces the
scheduler to place both on the same silicon.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: mig-pair, namespace: poc4-dra }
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
---
apiVersion: v1
kind: Pod
metadata: { name: mig-pair-wl, namespace: poc4-dra }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; sleep 600"]
      # reference the claim ONCE; name each request in the container's claims list:
      resources: { claims: [{ name: pair, request: small }, { name: pair, request: big }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: pair, resourceClaimName: mig-pair }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib } }]
  restartPolicy: Never
EOF
oc wait pod/mig-pair-wl -n poc4-dra --for=condition=Ready --timeout=180s
oc get resourceclaim mig-pair -n poc4-dra \
  -o jsonpath='{range .status.allocation.devices.results[*]}{.request}={.device} {end}{"\n"}'   # both gpu-N-mig-*
oc logs mig-pair-wl -n poc4-dra | grep -E "GPU |MIG "          # one parent GPU, two MIG devices
oc delete pod/mig-pair-wl resourceclaim/mig-pair -n poc4-dra
```

**Pod-form gotcha:** reference the claim **once** in `pod.spec.resourceClaims`; the *container* names each
request under `resources.claims: [{name:<claim>, request: small}, {name:<claim>, request: big}]`
(referencing the claim twice → `reservedFor[1]: Duplicate value`). `distinctAttribute` (the spread inverse)
is **blocked** here (§3).

**Validated live 2026-12-06 (gate crossed):** `small` → `gpu-7-mig-1g10gb-19-0`, `big` →
`gpu-7-mig-2g20gb-14-2` — both on **gpu-7**, the `parentUUID` constraint held. `nvidia-smi -L` showed **one**
parent `GPU-b8384b96-…` hosting both `MIG 2g.20gb` (`MIG-94f2c0c2-…`) and `MIG 1g.10gb` (`MIG-365bb455-…`).

### B5. Carve/destroy next to a running tenant does not disturb it — DynamicMIG continuity ✅

**Proves** the operational claim that matters most for multi-tenancy: carving or destroying one tenant's
slice does **not** disturb a *different* tenant mid-workload — even when the new slice is carved on the **same
physical chip** the incumbent is running on. Method: Tenant **A** = long-running `1g.10gb` pod emitting a
1/sec heartbeat; while A runs, Tenant **B** (`3g.40gb`) is created-then-deleted, once on a different chip and
once **pinned to A's chip** via a `parentUUID` CEL selector. A disturbance would show as a heartbeat gap
≫ 1 s, a restart, or a changed MIG UUID.

```bash
# Tenant A — 1g.10gb, 1/sec heartbeat. Note its MIG UUID + chip (parentUUID) once Running.
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: tenant-a, namespace: poc4-dra }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: mig.nvidia.com,
    selectors: [{ cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'" }}] }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: tenant-a, namespace: poc4-dra }
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi -L; while true; do echo HB $(date +%s.%N); sleep 1; done"]
      resources: { claims: [{ name: gpu }] }
      volumeMounts: [{ name: nvidia-libs, mountPath: /usr/local/nvidia/lib }]
      env: [{ name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib }]
  resourceClaims: [{ name: gpu, resourceClaimName: tenant-a }]
  volumes: [{ name: nvidia-libs, hostPath: { path: /run/nvidia/driver/usr/lib } }]
  restartPolicy: Never
EOF
oc wait pod/tenant-a -n poc4-dra --for=condition=Ready --timeout=180s
A_DEV=$(oc get resourceclaim tenant-a -n poc4-dra -o jsonpath='{.status.allocation.devices.results[0].device}')
A_PARENT=$(oc get resourceslice -o json | jq -r --arg d "$A_DEV" '.items[].spec.devices[]?|select(.name==$d)|.attributes.parentUUID.string')

# Tenant B, variant 1 (any chip) and variant 2 (pinned to A's chip): create -> Ready -> delete, while A runs.
for pin in "" " && device.attributes['gpu.nvidia.com'].parentUUID == '$A_PARENT'"; do
  cat <<EOF | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: tenant-b, namespace: poc4-dra }
spec:
  devices: { requests: [{ name: gpu, exactly: { deviceClassName: mig.nvidia.com,
    selectors: [{ cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '3g.40gb'$pin" }}] }}] }
---
apiVersion: v1
kind: Pod
metadata: { name: tenant-b, namespace: poc4-dra }
spec:
  containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 600"], resources: { claims: [{ name: gpu }] } }]
  resourceClaims: [{ name: gpu, resourceClaimName: tenant-b }]
  restartPolicy: Never
EOF
  time oc wait pod/tenant-b -n poc4-dra --for=condition=Ready --timeout=240s   # create->Ready = carve latency
  oc get resourceclaim tenant-b -n poc4-dra -o jsonpath='B on {.status.allocation.devices.results[0].device}{"\n"}'
  oc delete pod/tenant-b resourceclaim/tenant-b -n poc4-dra
done

# A undisturbed? restarts, unchanged MIG UUID, max heartbeat gap
oc get pod tenant-a -n poc4-dra -o jsonpath='A phase={.status.phase} restarts={.status.containerStatuses[0].restartCount}{"\n"}'
oc logs tenant-a -n poc4-dra | grep '^HB ' | awk '{print $2}' | awk 'NR>1{d=$1-p;if(d>m)m=d}{p=$1}END{printf "beats=%d max_gap=%.2fs\n",NR,m}'
oc delete pod/tenant-a resourceclaim/tenant-a -n poc4-dra
```

**Validated live 2026-12-06 on THIS cluster:** A ran on `gpu-2` (`MIG-1734c078-…`). B variant 1 landed on a
**different** chip (`gpu-7-mig-3g40gb-9-0`); B variant 2 landed on **A's own chip** (`gpu-2-mig-3g40gb-9-4`).
Across both carve+destroys A was **untouched** — `Running`, **0 restarts**, MIG UUID unchanged, **max
heartbeat gap 1.01 s** over 112 beats, **no `mig.config` relabel, no drain**. Each carve (incl. the same-chip
one — `1g`+`3g` = 5/8 memory-slices, fits §8's counter model) completed in **~3 s** here (the prior cluster's
~77 s figure was a slower driver build); the latency is borne entirely by the *new* tenant, never the incumbent.

> **What "destroy on release" means:** the MIG instance is torn down when the **pod completes**, not when the claim object is deleted (pod ends → `reservedFor` empties → claim deallocates → driver destroys the slice). A standalone claim's object persists empty/reusable; a `ResourceClaimTemplate` claim is GC'd with the pod.

**GPUaaS implication:** this closes the "re-slicing is disruptive" limitation from [`../mig/poc.md`](../mig/poc.md) Finding 3 — the entitlement controller can add/remove a tenant's slice, even on silicon another tenant is using, without evicting or stalling the incumbent. Isolation stays MIG's (hardware) guarantee; DRA supplies the non-disruptive lifecycle.

### §8. Partitionable-device counter model — how overlap is prevented ✅

With `DRAPartitionableDevices` + `DynamicMIG`, the `gpu.nvidia.com` pool publishes **9 ResourceSlices**: 1 "header" slice with **0 devices** whose `spec.sharedCounters` defines **8 counter sets** (`gpu-0-counter-set` … `gpu-7-counter-set`, one per chip), plus **8 device slices of 26 logical devices each** (208 total). Each per-chip set holds (verified live): `memory 81152Mi · multiprocessors 132 · copy-engines 8 · decoders 7 · jpeg-engines 7 · ofa-engines 1 · memory-slice-0..7`. Every logical device declares what it draws via `consumesCounters`. The **whole-GPU device `gpu-N` consumes the entire set**, so allocating it exhausts the chip and **no MIG slice can coexist on it**, and vice-versa — pure counter arithmetic in the scheduler; the driver carves hardware only once a claim is prepared.

**The 26 logical devices per chip** (= 1 whole-GPU + 25 MIG placements):

| | whole GPU | 1g.10gb | 1g.10gb+me | 1g.20gb | 2g.20gb | 3g.40gb | 4g.40gb | 7g.80gb | total |
|---|---|---|---|---|---|---|---|---|---|
| count | 1 | 7 | 7 | 4 | 3 | 2 | 1 | 1 | **26** |

(`+me` = the media-engine variant of the 1g slice.) These are *all possible* placements advertised at once; counters make overlapping ones mutually exclusive.

**Inspect the counters, and prove the exclusion:**

```bash
# the per-chip shared counter set (on the 0-device "header" slice):
oc get resourceslice -o json | jq '[.items[]|select(.spec.driver=="gpu.nvidia.com" and (.spec.devices|length)==0)][0].spec.sharedCounters[0].counters'
# what one 2g.20gb placement draws from its chip's set:
oc get resourceslice -o json | jq '[.items[].spec.devices[]?|select(.name|test("mig-2g20gb"))][0].consumesCounters'

# NEGATIVE — a whole-GPU and a MIG slice pinned to the SAME chip can never co-exist:
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: { name: overlap, namespace: poc4-dra }
spec:
  devices:
    requests:
      - name: whole
        exactly:
          deviceClassName: gpu.nvidia.com
          selectors: [{ cel: { expression: "device.attributes['gpu.nvidia.com'].type == 'gpu'" }}]
      - name: slice
        exactly:
          deviceClassName: mig.nvidia.com
          selectors: [{ cel: { expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'" }}]
    constraints:
      - requests: ["whole","slice"]
        matchAttribute: "gpu.nvidia.com/parentUUID"
---
apiVersion: v1
kind: Pod
metadata: { name: overlap-wl, namespace: poc4-dra }
spec:
  containers: [{ name: c, image: registry.access.redhat.com/ubi9/ubi-micro, command: ["sh","-c","sleep 300"], resources: { claims: [{ name: o, request: whole }, { name: o, request: slice }] } }]
  resourceClaims: [{ name: o, resourceClaimName: overlap }]
  restartPolicy: Never
EOF
oc get event -n poc4-dra --field-selector involvedObject.name=overlap-wl | grep FailedScheduling   # cannot allocate
oc delete pod/overlap-wl resourceclaim/overlap -n poc4-dra
```

**Validated live 2026-12-06:** each chip's set is `copy-engines:8 · decoders:7 · jpeg-engines:7 · encoders:0 ·
memory:81152Mi · multiprocessors:132 · ofa-engines:1 · memory-slice-0..7`; a `2g.20gb` placement consumes
`2 memory-slices + 32 multiprocessors + 20096Mi` of it. The whole-GPU + same-chip-MIG claim stayed **`Pending`**
(`cannot allocate all claims`) — the whole-GPU device draws the **entire** set, leaving nothing for any MIG on
that chip. Pure counter arithmetic; the driver carves hardware only once a claim is prepared.

**Stage 3 proves:** I0 Sandbox (hardware-isolated `1g.10gb`), density, on-demand carve/destroy with no relabel/drain, and the counter model behind whole-GPU ⊥ MIG exclusion.

---

## Blocked / future (alpha — unreachable even after the gate)

`TechPreviewNoUpgrade` bundles only `DRAPartitionableDevices`; these stay off and can't be enabled on 4.22:

| Capability | Gate | Status | Roadmap |
|---|---|---|---|
| Independent-pod GPU sharing | `DRAConsumableCapacity` (`ConsumableShares`) | ⛔ §A3 | Beta K8s 1.36 |
| Device taints / drain one GPU | `DRADeviceTaints` | ⛔ §B4 | Beta 1.36, GA 1.37 |
| Device spread (anti-affinity) | `distinctAttribute` (gated by `DRAConsumableCapacity`) | ⛔ §C4 | Beta 1.36 |
| Classic ↔ DRA resource bridge (Kueue) | `DRAExtendedResource` | ⛔ §D2 | Beta 1.36 |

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
| `distinctAttribute` unavailable | **validated** | schema-present but apiserver-pruned; gated by `DRAConsumableCapacity` (§C4) |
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
- **Stage 2B** — ResourceQuota (`count:2` admitted / `count:3` rejected, charged at creation — key must match the claim's DeviceClass), admin-access (§B2, re-run live **2026-12-06**: unlabelled reject / labelled accept, and the non-blocking proof — tenant on `gpu-5`, a normal All-claim starved `Pending` while the `adminAccess` All-claim overlapped all 8 incl `gpu-5` with the tenant still Running), no-preemption (§B3, re-run live **2026-12-06**: low-prio `hog-wl` [100] held all 8 and was **not** evicted; high-prio `vip-wl` [100000] requesting 1 GPU stayed `Pending` — `Preemption is not helpful for scheduling`).
- **Stage 2C** (§C, re-run live **2026-12-06**) — C1 `count:2` → `gpu-5 gpu-4`, two distinct UUIDs; C2a `matchAttribute numaNode` → `gpu-5 gpu-4` both `numaNode=0`; C2b `numaNode==0` CEL → same pair from the NUMA-0 set; C2c `pcieRoot` match → `Pending`/`cannot allocate all claims` (negative); C3 ResourceClaimTemplate at Deployment `replicas:3` → 3 owner-referenced claims on `gpu-5/4/3`, all GC'd to 0 on scale-to-0. The node splits NUMA 4/4 (gpu-0..3=1, gpu-4..7=0) with distinct PCIe roots exactly as documented.
- **Blocked items** A3/B4/D2 confirmed non-functional here (gate off): `DeviceTaintRule` CRD absent; `extendedResourceName` / consumable `capacity` fields accepted-but-pruned.

**Stage 3 — gate crossed live on THIS cluster 2026-12-06.** `featureSet: TechPreviewNoUpgrade` set
(irreversible; control-plane rolled clean, OCP still 4.22.22), `DynamicMIG` driver gate on. Inventory became
**9 `gpu.nvidia.com` slices = 1 header (0 devices) + 8 × 26** (208 logical devices) — MIG placements under
`gpu.nvidia.com`, **not** a separate `mig.nvidia.com` driver. The `nvidia-mig-1g10gb` DeviceClass allocated a
real slice (`gpu-2-mig-1g10gb-19-0`, `MIG 1g.10gb`, `MIG DRA SUCCESS`, on-demand, no node-label/drain). **C4,
B5 and §8 re-run live here the same day:** C4 co-located `1g.10gb`+`2g.20gb` on `gpu-7` (one parent,
`matchAttribute parentUUID`); B5 carved a `3g.40gb` neighbour on a different chip **and on the incumbent's own
chip** while a `1g.10gb` tenant kept running (0 restarts, MIG UUID unchanged, max heartbeat gap **1.01 s**,
carve ~3 s each); §8 confirmed the per-chip counter set and that a whole-GPU + same-chip MIG claim is
`Pending` (`cannot allocate`). `mig/poc.md` not yet re-run here.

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
