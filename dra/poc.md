# DRA for GPUs on OpenShift — PoC Runbook

> **TL;DR:** DRA provides attribute-based GPU scheduling; MIG provides hardware isolation. Together they enable fine-grained multi-tenant GPU allocation without node-level label management. The full DRA stack replaces `ClusterPolicy` with TWO CRs — `NvidiaDriver` (kernel driver, built in-cluster by the OCP Driver Toolkit, no NGC credentials) + `GPUCluster` (DRA driver + DCGM). Switching `ClusterPolicy` → this stack is a **one-way migration**. This cluster is already at the DRA-capable baseline (OCP 4.22.22, GPU Operator v26.7.3) and currently runs `ClusterPolicy` (device plugin) — so the PoC starts by migrating.

**GPUaaS connection**: DRA is the discovery and selection layer beneath the entitlement controller. ResourceSlices replace manual GPU counting. DeviceClasses map to SKU tiers. ResourceClaims are what workloads submit. MIG + DRA together replace the global node-label management that makes MIG operationally painful at scale.

---

## Starting state (this cluster, as of 2026-12-04)

| Aspect | Value |
|---|---|
| OCP / K8s | **4.22.22 / 1.35.9** |
| GPU Operator | **v26.7.3** (channel `v26.7`) — **already at the DRA-capable version; no upgrade step needed** |
| GPU stack now | **`ClusterPolicy` `gpu-cluster-policy` — `ready`** (device-plugin mode), `nvidia.com/gpu: 8`, driver **595.91.07** |
| GPUCluster / NvidiaDriver | none |
| DeviceClasses / ResourceSlices | **0 / 0** (DRA driver not running yet) |
| FeatureSet | **default (empty)** — `TechPreviewNoUpgrade` **NOT** set |
| DRA API | present: `deviceclasses`, `resourceclaims`, `resourceclaimtemplates`, `resourceslices` (`resource.k8s.io/v1`, GA) |
| Also installed | cert-manager (TLS) + RHOAI 3.5.4 — independent of DRA; note that RHOAI/KServe also consume GPUs if you run model serving during the PoC |
| Node | 1× `gx3d-160x1792x8h100` (`ocp-h200-0`), 8 × H100 80GB HBM3 |

**What this means:** the old guide's "upgrade GPU Operator to v26.7" step does **not** apply — we're already there. The PoC begins directly at the `ClusterPolicy` → `GPUCluster`+`NvidiaDriver` migration.

> The mechanics in this runbook were validated on prior OCP 4.21/4.22 clusters (since deleted). They are
> being re-run here from the clean baseline above. The carve/destroy **continuity** experiment lives in
> [`phase2.md`](./phase2.md).

---

## Key constraints & gotchas (read before you start)

- **`ClusterPolicy` and `GPUCluster` are mutually exclusive — one-way.** You must `oc delete clusterpolicy gpu-cluster-policy` before `GPUCluster` can apply. Both CRs are effectively irreversible once created; migrating back means deleting the DRA CRs and recreating `ClusterPolicy` (see Full Cleanup).
- **Always extract `GPUCluster` / `NvidiaDriver` from the CSV `alm-examples`** — do not hand-write them (image digests will be wrong). On this CSV the CR names are **`GPUCluster/gpu-cluster`** and **`NVIDIADriver/gpu-driver`**.
- **`NvidiaDriver` needs no NGC credentials** — it builds the kernel driver in-cluster via the OCP Driver Toolkit from `quay.io/openshift-release-dev` (already in the OCP pull secret). Do **not** point it at `nvcr.io/nvidia/driver`.
- **MIG + DRA requires `DynamicMIG: true` in `GPUCluster` AND the `DRAPartitionableDevices` K8s feature gate.** On OCP 4.22 that gate only comes with **`TechPreviewNoUpgrade`**, which is **irreversible and blocks minor/major upgrades**. There is **no "static MIG + DRA" mode** — `mig.nvidia.com` ResourceSlices appear only when `DynamicMIG: true`.
- **CEL attribute access — all NVIDIA attributes are domain-keyed under `gpu.nvidia.com`, and K8s 1.35 auto-unwraps the value.** Correct form (runtime-verified on this cluster): `device.attributes["gpu.nvidia.com"].architecture == "Hopper"`. Two traps, both leave the pod `Pending` with a scheduler error:
  - A **bare attribute key** — `device.attributes["architecture"]` — is read as a (non-existent) *domain*, so it resolves to a map; `== "Hopper"` fails to compile (`no matching overload for '_==_' applied to '(map(string, any), string)'`) and `["architecture"].string` fails at schedule time (`CEL runtime error: no such key: string`). This is what bit Phase A; the flat-key/`.string` form only worked on K8s 1.34 (OCP 4.21).
  - A trailing **`.string` / `.int` / `.version`** type accessor — K8s 1.35 already auto-unwraps the value, so the suffix errors. Omit it.
  - **Capacity is the exception** — it is flat (not domain-keyed) and keeps `.value`: `device.capacity["memory"].value.compareTo(quantity("40000Mi")) >= 0`.
  - MIG uses the same domain-keyed form plus a **mandatory `has()` guard**: `has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '1g.10gb'` — whole-GPU devices in the same slice have no `.profile`.
- **DRA mode drops device-plugin conveniences:** no `nvidia.com/gpu` extended resource, no `nvidia` RuntimeClass, no container toolkit, no GFD, no MIG Manager. Pods needing `nvidia-smi`/NVML must mount the driver libs manually (see A4).
- **DRA-in-Kueue gap:** Kueue counts `nvidia.com/gpu` (device-plugin units); it cannot account for DRA `ResourceClaim` allocations. Until DRA-in-Kueue ships, you either keep `ClusterPolicy` (for Kueue quota) **or** run `GPUCluster`+DRA — not both.

---

## Architecture

```
  ┌─────────────────────────────────────────────────────────────┐
  │                        DRA Data Flow                          │
  │  GPU Operator v26.7 (GPUCluster + NvidiaDriver)               │
  │  ┌──────────────────┐    publishes    ┌───────────────────┐   │
  │  │  NVIDIA DRA       │───────────────▶│   ResourceSlice    │   │
  │  │  kubelet plugin   │                │   (per node;       │   │
  │  │  gpu.nvidia.com / │                │    devices =       │   │
  │  │  mig.nvidia.com   │                │    GPUs / MIG)     │   │
  │  └──────────────────┘                │  - uuid, product,  │   │
  │                                       │    arch, memory,   │   │
  │  DeviceClasses (admin CEL)            │    profile …       │   │
  │  ┌──────────────────┐                └────────┬──────────┘   │
  │  │ gpu.nvidia.com   │◀───selector─────────────┘               │
  │  │ mig.nvidia.com   │                                          │
  │  └──────────────────┘        ┌───────────────────┐            │
  │  ResourceClaim (workload) ──▶│ Scheduler evals CEL│──▶ Pod gets │
  │                              │ against slices     │    device   │
  │                              └───────────────────┘            │
  └─────────────────────────────────────────────────────────────┘

  DeviceClasses auto-created by GPU Operator v26.7:
    gpu.nvidia.com   — whole H100 chips
    mig.nvidia.com   — MIG slice instances (profile + parentUUID)
    vfio.gpu.nvidia.com, compute-domain-*.nvidia.com

  Key shift:
    Device Plugin: "I need 1 nvidia.com/gpu"          — count-based
    DRA:           "I need 1 GPU where memory>=40Gi and arch==Hopper" — attribute-based
```

---

# Step-by-step PoC

Run everything with:

```bash
source ~/.ibmcloud-h200-env
export KUBECONFIG="$INSTALL_DIR/auth/kubeconfig"
```

The PoC is in two phases. **Phase A (whole-GPU DRA)** needs no irreversible change and is reversible via
Full Cleanup. **Phase B (MIG + DynamicMIG)** sits behind the irreversible `TechPreviewNoUpgrade` gate —
only cross it if you need MIG slicing.

---

## Phase 0 — Verify the starting point

```bash
# DRA API is built into OCP core (not CRDs) — use api-resources, not `oc get crd`
oc api-resources | grep resource.k8s.io
# Expect: deviceclasses, resourceclaims, resourceclaimtemplates, resourceslices (all resource.k8s.io/v1)

oc get clusterpolicy gpu-cluster-policy -o jsonpath='{.status.state}{"\n"}'   # ready
oc get resourceslices        # No resources found (device plugin, not DRA, is active)
oc get node ocp-h200-0 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}{"\n"}'  # 8

oc create namespace poc4-dra
```

---

## Phase A — Whole-GPU DRA (no irreversible change)

### A1. Migrate `ClusterPolicy` → `NvidiaDriver` + `GPUCluster`

> One-way migration. `nvidia.com/gpu` disappears once `ClusterPolicy` is gone. Reversible only via Full Cleanup.

```bash
CSV=$(oc get csv -n nvidia-gpu-operator --no-headers | grep gpu-operator | awk '{print $1}')
echo "Using CSV: $CSV"

# 1) Delete ClusterPolicy (required — cannot co-exist with GPUCluster)
oc delete clusterpolicy gpu-cluster-policy

# 2) NvidiaDriver CR (kernel driver via OCP DTK — no NGC credentials). Extract from CSV for correct digests.
oc get csv -n nvidia-gpu-operator "$CSV" \
  -o jsonpath='{.metadata.annotations.alm-examples}' \
  | jq 'map(select(.kind == "NVIDIADriver")) | .[0]' | oc apply -f -

# 3) GPUCluster CR (DRA driver + DCGM)
oc get csv -n nvidia-gpu-operator "$CSV" \
  -o jsonpath='{.metadata.annotations.alm-examples}' \
  | jq 'map(select(.kind == "GPUCluster")) | .[0]' | oc apply -f -

# 4) Wait for both ready (DTK driver build ~5–10 min)
until oc get nvidiadriver gpu-driver -o jsonpath='{.status.state}' 2>/dev/null | grep -q ready; do echo "  NvidiaDriver…"; sleep 15; done
until oc get gpucluster  gpu-cluster  -o jsonpath='{.status.state}' 2>/dev/null | grep -q ready; do echo "  GPUCluster…";  sleep 15; done
echo "DRA stack ready ✅"
```

> If the operator errors `cannot find RESTMapping for GPUCluster`, delete the gpu-operator pod to force a REST-mapping reload: `oc delete pod -n nvidia-gpu-operator -l app.kubernetes.io/name=gpu-operator`.

**What `GPUCluster` manages:** DRA kubelet plugin (publishes `gpu.nvidia.com` / `mig.nvidia.com`), DCGM + DCGM Exporter.
**What it does NOT manage:** kernel driver (→ `NvidiaDriver`), container toolkit, GFD, MIG Manager, `nvidia.com/gpu`, `nvidia` RuntimeClass.

### A2. Verify ResourceSlices + auto DeviceClasses

```bash
oc get resourceslices
# Expect (whole-GPU mode) TWO slices on this node:
#   00000-gpu.nvidia.com-ocp-h200-0-...             ← your 8 H100 chips (what you claim)
#   00000-compute-domain.nvidia.com-ocp-h200-0-...  ← multi-node NVLink/IMEX fabric (ignore on 1 node)

oc get deviceclass
# Auto-created: gpu.nvidia.com, mig.nvidia.com, vfio.gpu.nvidia.com, compute-domain-*.nvidia.com

# Select the GPU slice BY DRIVER — do NOT use .items[0]: the compute-domain slice sorts
# first (00000-compute-domain… < 00000-gpu…), so .items[0] would show IMEX channels, not GPUs.
RS=$(oc get resourceslices -o jsonpath='{.items[?(@.spec.driver=="gpu.nvidia.com")].metadata.name}')
oc get resourceslice "$RS" -o json | jq '{
  node: .spec.nodeName, driver: .spec.driver,
  deviceCount: (.spec.devices|length),
  firstDevice: .spec.devices[0] | {name, attributes, capacity}
}'
# Expect driver="gpu.nvidia.com"; deviceCount=8; architecture="Hopper"; productName="NVIDIA H100 80GB HBM3"; capacity.memory≈81559Mi
```

In the raw ResourceSlice JSON the attributes appear as **bare keys** with a typed wrapper (`architecture: {"string":"Hopper"}`). But in **CEL** these NVIDIA attributes are grouped under the `gpu.nvidia.com` **domain** and auto-unwrap, so you reference them as `device.attributes["gpu.nvidia.com"].architecture` (no bare key, no `.string`). Memory is a **capacity** entry (flat, keeps `.value`), not an attribute:

```json
{
  "name": "gpu-3",
  "attributes": {
    "architecture": {"string": "Hopper"},
    "productName":  {"string": "NVIDIA H100 80GB HBM3"},
    "cudaComputeCapability": {"version": "9.0.0"},
    "type": {"string": "gpu"},
    "uuid": {"string": "GPU-…"}
  },
  "capacity": { "memory": {"value": "81559Mi"} }
}
```

### A3. Custom DeviceClasses (GPUaaS tiers)

```bash
# I1 Serve — whole H100 (Hopper)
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

# Any GPU with >= 40GB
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

> Always verify attribute keys against `oc get resourceslice <name> -o json | jq '.spec.devices[0]'` before writing CEL — keys/types are driver-version dependent.

### A4. ResourceClaim + pod (whole H100)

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
      command: ["sh","-c","nvidia-smi -L && echo 'DRA allocation SUCCESS'"]
      resources: {claims: [{name: gpu}]}
      volumeMounts: [{name: nvidia-libs, mountPath: /usr/local/nvidia/lib}]
      env: [{name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib}]
  resourceClaims: [{name: gpu, resourceClaimName: h100-claim}]
  volumes: [{name: nvidia-libs, hostPath: {path: /run/nvidia/driver/usr/lib}}]
  restartPolicy: Never
EOF

sleep 30
oc logs -n poc4-dra dra-test            # GPU 0: NVIDIA H100 80GB HBM3 (UUID …) / DRA allocation SUCCESS
oc get resourceclaim h100-claim -n poc4-dra -o jsonpath='{.status.allocation}' | jq .
```

> The library mount is required in DRA mode — without it `nvidia-smi` fails with "couldn't find libnvidia-ml.so" (no `nvidia` RuntimeClass to inject libs). Validated host path: `/run/nvidia/driver/usr/lib`.

### A5. `firstAvailable` — graceful degradation (O1 flex)

```bash
# Flat structure: each item needs name + deviceClassName + count (no 'exactly' nesting)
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
EOF
```

Scheduler picks `prefer-h100` first (confirmed in kubelet-plugin logs: `[gpu/prefer-h100] ocp-h200-0 gpu-N`). Maps to the O1 "want H100, accept fallback" tenant contract — no hardware awareness needed by the tenant.

**Phase A proves:** I1 Serve (whole-GPU attribute scheduling), O1 flex (prioritized fallback), structured inventory (ResourceSlices). All on the **default FeatureSet** — nothing irreversible.

---

## ⚠️ GATE — `TechPreviewNoUpgrade` (IRREVERSIBLE)

> **Everything below (MIG + DynamicMIG) requires the `DRAPartitionableDevices` feature gate, which on
> OCP 4.22 comes only via `TechPreviewNoUpgrade`.** Once set it **cannot be reverted** and it **blocks
> all minor/major version upgrades** (it is what pinned prior clusters at 4.22). `CustomNoUpgrade` is
> equally irreversible and cannot be switched to afterward. **Only cross this gate if you need MIG
> slicing on this cluster.** Phase A does not require it.

| OCP | K8s | `DRAPartitionableDevices` | Enable via |
|---|---|---|---|
| 4.22 | 1.35 | In TechPreviewNoUpgrade | `oc patch featuregate cluster --type=merge -p '{"spec":{"featureSet":"TechPreviewNoUpgrade"}}'` |
| 5.0+ | 1.36+ | Default-on | no gate needed (but RHOAI not yet served on 5.0) |

---

## Phase B — MIG + DynamicMIG DRA (after the gate)

### B1. Enable the feature gate

```bash
oc patch featuregate cluster --type=merge -p '{"spec":{"featureSet":"TechPreviewNoUpgrade"}}'
# Triggers kube-apiserver + kube-scheduler rolling restart (~5–10 min).
until oc get clusteroperator kube-apiserver -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status}' | grep -q True;  do sleep 5;  done
until oc get clusteroperator kube-apiserver -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status}' | grep -q False; do sleep 15; done
echo "kube-apiserver rollout complete"

# DRA driver should stop dropping partitionable-device fields
oc logs -n nvidia-gpu-operator -l app=nvidia-dra-driver-kubelet-plugin --tail=10 | grep -i "dropped\|DRAPartition" || echo "no 'fields dropped' — good"
```

### B2. Enable DynamicMIG in GPUCluster

```bash
oc patch gpucluster gpu-cluster --type=merge -p \
  '{"spec":{"draDriver":{"featureGates":{"DynamicMIG":true},"gpus":{}}}}'
# DRA driver pod restarts (~30s), then publishes mig.nvidia.com ResourceSlices

oc get resourceslices -o json | jq -r '.items[] | select(.spec.driver=="mig.nvidia.com") |
  "\(.spec.nodeName): \(.spec.devices|length) devices"'
# Expect ~26 devices per chip (whole GPU + every MIG placement + consumesCounters)
```

### B3. MIG DeviceClass + on-demand `1g.10gb` (I0 Sandbox)

```bash
# Label ns privileged (DRA + hostPath need it)
oc label namespace poc4-dra \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/warn=privileged \
  pod-security.kubernetes.io/audit=privileged --overwrite

# DeviceClass: domain-keyed CEL + has() guard (whole-GPU devices have no .profile)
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

cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: {name: mig-pod-1g, namespace: poc4-dra}
spec:
  devices:
    requests:
      - name: mig-slice
        exactly: {deviceClassName: nvidia-mig-1g10gb, count: 1}
---
apiVersion: v1
kind: Pod
metadata: {name: mig-pod-1g, namespace: poc4-dra}
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi && echo 'POD-1G SUCCESS'"]
      resources: {claims: [{name: mig-slice}]}
      volumeMounts: [{name: nvidia-libs, mountPath: /usr/local/nvidia/lib}]
      env: [{name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib}]
  resourceClaims: [{name: mig-slice, resourceClaimName: mig-pod-1g}]
  volumes: [{name: nvidia-libs, hostPath: {path: /run/nvidia/driver/usr/lib}}]
  restartPolicy: Never
EOF

oc logs -n poc4-dra mig-pod-1g   # MIG mode, ~9.5 GB, POD-1G SUCCESS; driver carved e.g. gpu-N-mig-1g10gb-19-0
```

### B4. Two-pod simultaneous isolation (`1g.10gb` + `2g.20gb`)

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata: {name: mig-pod-2g, namespace: poc4-dra}
spec:
  devices:
    requests:
      - name: mig-slice
        exactly:
          deviceClassName: mig.nvidia.com
          selectors:
            - cel:
                expression: "has(device.attributes['gpu.nvidia.com'].profile) && device.attributes['gpu.nvidia.com'].profile == '2g.20gb'"
          count: 1
---
apiVersion: v1
kind: Pod
metadata: {name: mig-pod-2g, namespace: poc4-dra}
spec:
  containers:
    - name: cuda
      image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
      command: ["sh","-c","nvidia-smi && echo 'POD-2G SUCCESS'"]
      resources: {claims: [{name: mig-slice}]}
      volumeMounts: [{name: nvidia-libs, mountPath: /usr/local/nvidia/lib}]
      env: [{name: LD_LIBRARY_PATH, value: /usr/local/nvidia/lib}]
  resourceClaims: [{name: mig-slice, resourceClaimName: mig-pod-2g}]
  volumes: [{name: nvidia-libs, hostPath: {path: /run/nvidia/driver/usr/lib}}]
  restartPolicy: Never
EOF

oc get pods -n poc4-dra -w
# Expect both Completed; different GI IDs / memory (~9.5 GB vs ~19.5 GB); NO node-label change, NO drain
```

### B5. Teardown check

```bash
DRIVER_POD=$(oc get pods -n nvidia-gpu-operator -l app=nvidia-driver-daemonset -o jsonpath='{.items[0].metadata.name}')
oc exec -n nvidia-gpu-operator "$DRIVER_POD" -c nvidia-driver-ctr -- nvidia-smi mig -lgi
# Expect: empty after the claims are released — DRA driver destroyed the partitions on release
```

**Phase B proves:** I0 Sandbox (hardware-isolated `1g.10gb`), density, and on-demand carve/destroy with no
node relabel or drain. For the **"other tenants untouched while re-slicing"** continuity measurement, see
[`phase2.md`](./phase2.md) §B5.

> **What "destroy on release" means:** the MIG instance is destroyed when the **last pod using the claim stops**
> (the claim's `reservedFor` empties → the claim deallocates → the driver tears down the partition). A
> `ResourceClaimTemplate` claim is garbage-collected with its pod; a standalone `ResourceClaim` persists but
> empty and reusable.

---

## Full Cleanup — restore ClusterPolicy

> Reverses the GPU stack. **Note:** `TechPreviewNoUpgrade`, once set in Phase B, **cannot** be undone —
> cleanup restores the device plugin but the cluster stays on the tech-preview FeatureSet.

```bash
oc delete pods,jobs,resourceclaims,resourceclaimtemplates --all -n poc4-dra 2>/dev/null || true
oc delete namespace poc4-dra --ignore-not-found
oc delete deviceclass nvidia-h100 nvidia-mig-1g10gb gpu-large-memory --ignore-not-found

# Remove DRA CRs, recreate ClusterPolicy (restores nvidia.com/gpu, toolkit, GFD, MIG Manager)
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

> This matches the base ClusterPolicy from [`../ibmc/openshift-h200-provisioning.md`](../ibmc/openshift-h200-provisioning.md) Part D (no driver-version pin needed on RHCOS 9).

---

## Implications for GPUaaS

| Isolation grade | Mechanism | DRA role |
|---|---|---|
| **I0 Sandbox** | MIG `1g.10gb` (~9.5 GB, hardware-isolated) | `mig.nvidia.com` DeviceClass, CEL `profile == '1g.10gb'` — **requires DynamicMIG** |
| **I1 Serve** | Whole GPU | `gpu.nvidia.com` DeviceClass, product/memory CEL |
| **I2 Multi-GPU** | Multi-chip / co-located slices | `count > 1` + `matchAttribute: parentUUID` / `numaNode` |
| **I3 Reserved** | Dedicated capacity | per-tenant node pool + `ResourceQuota` (DRA devices are not preemptible) |
| **I4 Cluster** | Separate cluster | out of DRA scope |

**Operational wins over device-plugin + MIG:**

1. **No global node-label changes for MIG sizing** — tenants select profiles via CEL in their ResourceClaim; different sizes coexist on one node with no drain.
2. **DynamicMIG** eliminates the drain-reconfigure-drain cycle — the driver carves/destroys geometry on demand.
3. **`firstAvailable`** gives tenant-transparent graceful degradation (O1 flex).
4. **Structured inventory** — ResourceSlices give the entitlement controller real capacity data, no node-label polling.

**Gap: DRA-in-Kueue** — quota accounting for DRA workloads needs Kueue integration not yet shipped downstream; until then it's ClusterPolicy+device-plugin (for Kueue quota) **or** GPUCluster+DRA, not both.

---

## References

- [DRA concepts — Kubernetes docs](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)
- [DRA GA in Kubernetes 1.34](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)
- [NVIDIA DRA Driver (kubernetes-sigs)](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu) · [MIG guide](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/mig/)
- [Red Hat Developer — DRA GA in OCP 4.21](https://developers.redhat.com/articles/2026/03/25/dynamic-resource-allocation-goes-ga-red-hat-openshift-421-smarter-gpu) · [Multitenant AI inference with DRA](https://developers.redhat.com/articles/2026/08/03/multitenant-ai-inference-dynamic-resource-allocation-openshift)
- MIG partitioning: [`../mig/poc.md`](../mig/poc.md) · DRA Phase 2 (constraints, topology, continuity): [`phase2.md`](./phase2.md) · Cluster provisioning: [`../ibmc/openshift-h200-provisioning.md`](../ibmc/openshift-h200-provisioning.md)
