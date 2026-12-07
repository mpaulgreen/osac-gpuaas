# MIG operational concept — one H100 node, end to end

How MIG operates on the cluster, from slicing a card to billing a tenant: how slices are *named* to
Kubernetes (the MIG strategy, §1), how you *trigger* partitioning (the config labels, §2), who
*advertises* slices so pods can schedule (the device plugin, §3), where the profile catalog lives (the
ConfigMap, §4), and a live two-tenant test that proves hardware isolation (§5–6). Then the operational
realities: custom per-card layouts and the propagation-delay gotcha (§7), why re-slicing is disruptive
to running tenants (§8), per-slice telemetry for tenant billing (§9), and how slices reach data
scientists through RHOAI (§10).

> Values in this doc are from the validated run on `ocp-h200-0` (8 × H100-80GB HBM3,
> OCP 4.22.22 / K8s 1.35.9, GPU Operator v26.7.3, `mig.strategy=mixed`).

---

## 1. MIG strategy — how slices are named to Kubernetes

The strategy does **not** partition hardware. It only decides **what the device plugin calls the
resources** it advertises to the scheduler. Three values:

| Strategy | Node assumption | How resources are advertised | Pod requests |
|---|---|---|---|
| `none` | MIG ignored entirely | `nvidia.com/gpu: 8` (whole cards) | `nvidia.com/gpu: 1` |
| `single` | Every slice on the node is the **same** profile | `nvidia.com/gpu: 56` (slices, plain name) | `nvidia.com/gpu: 1` |
| `mixed` | Slices of **different** profiles may coexist | `nvidia.com/mig-1g.10gb: 56`, `nvidia.com/mig-2g.20gb: …` | `nvidia.com/mig-1g.10gb: 1` |

### `none`
MIG is not considered at all — the plugin reports whole GPUs even if the hardware *could* do MIG.
This is the mode the node is in when `mig.config=all-disabled` → `nvidia.com/gpu: 8`. Use it for
training / large models that want a full card.

### `single`
The whole node is **one uniform profile**. Label every card `all-1g.10gb` and you get 56 identical
slices, but they're still advertised as plain `nvidia.com/gpu: 56`. A pod just asks for
`nvidia.com/gpu: 1` and lands on a slice without naming the size.

- **Pro:** manifests stay portable — the same `nvidia.com/gpu: 1` request works whether the node is
  whole-GPU or sliced.
- **Con:** no mixing. You can't have `1g.10gb` on one card and `4g.40gb` on another; the whole node
  is homogeneous.

### `mixed`
Each profile becomes its **own named resource**, so one node can carry several sizes at once. This
is what enables a tiered layout:

```
Card 1: 7g.80gb          → nvidia.com/mig-7g.80gb
Card 2: 4g.40gb + 3g.40gb → nvidia.com/mig-4g.40gb + nvidia.com/mig-3g.40gb
Card 4: 1g.10gb x7        → nvidia.com/mig-1g.10gb
```

A pod must request a **specific** size (`nvidia.com/mig-1g.10gb: 1`).

- **Pro:** multiple tenant tiers on the same physical node — the GPUaaS cost-tier model.
- **Con:** manifests are size-specific; a pod pinned to `mig-1g.10gb` won't schedule if only
  `mig-2g.20gb` is free.

### How to pick

| Goal | Strategy |
|---|---|
| Whole-GPU workloads / training | `none` |
| A uniform fleet of identical small slices (simplest multi-tenant) | `single` |
| Mixed tenant sizes on one node (the full GPUaaS tiering story) | `mixed` ← what this PoC uses |

---

## 2. Turning MIG on — the config labels

Partitioning is declarative: you set a **desired-state label** and MIG Manager reconciles the
hardware to it.

```bash
# 1. clear the old status so a wait loop can't read a stale success
oc label node ${GPU_NODE} nvidia.com/mig.config.state-

# 2. set the desired geometry (--overwrite because the label already exists)
oc label node ${GPU_NODE} nvidia.com/mig.config=all-1g.10gb --overwrite
```

- `nvidia.com/mig.config` — the **desired** geometry (a profile name from the ConfigMap).
- `nvidia.com/mig.config.state` — MIG Manager's **status** output: `success`, `pending`, or
  `failed` for the last reconfiguration. Deleting it first (the trailing `-`) guarantees the next
  `success` a wait loop sees is from the *new* config, not a leftover from the old one.

### The mechanism these set in motion

```mermaid
flowchart TB
  A["you set label<br/>mig.config=all-1g.10gb<br/>(desired state)"] --> B["MIG Manager wakes up<br/>watching that label"]
  B --> C["drains / stops GPU clients on the node"]
  C --> D["reconfigures the 8 x H100 into 1g.10gb slices"]
  D --> E["writes mig.config.state=success<br/>(status)"]
  E --> F["device plugin re-advertises<br/>mig-1g.10gb: 56"]

  classDef trigger fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef work fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef done fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  class A trigger;
  class B,C,D work;
  class E,F done;
```

---

## 3. The device plugin — making slices schedulable

### The problem it solves

Kubernetes natively understands only CPU and memory. It has no idea what an "H100" or a "MIG slice"
is. GPUs are **extended resources** — hardware the kubelet can't discover on its own. The device
plugin is the adapter that bridges that gap.

### What it actually does

It implements Kubernetes' **Device Plugin API** and does three things:

1. **Discovers** the GPU hardware on the node (talks to the NVIDIA driver / NVML).
2. **Advertises** it to the kubelet as a named, countable resource — e.g. `nvidia.com/gpu: 8` or,
   after MIG, `nvidia.com/mig-1g.10gb: 56`. That count is what lands in `node.status.allocatable`
   (exactly the field a wait loop reads).
3. **Allocates** — when a pod requests `nvidia.com/mig-1g.10gb: 1`, the plugin injects the right
   device files/env so the container can see **that specific slice and nothing else**.

```mermaid
flowchart LR
  HW["NVIDIA driver / NVML<br/>sees the hardware"] --> DP["device plugin pod<br/>DaemonSet on the GPU node"]
  DP -->|advertises| KUBE["kubelet"]
  KUBE --> ALLOC["node.status.allocatable<br/>mig-1g.10gb: 56"]
  ALLOC --> SCHED["scheduler places the pod"]
  SCHED --> DP
  DP -->|on schedule: injects the slice| POD["container sees only its slice"]

  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef k8s fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  class HW,DP hw;
  class KUBE,ALLOC,SCHED,POD k8s;
```

### The key distinction in this whole exercise

- **MIG Manager** = changes the **hardware geometry** (makes the slices exist).
- **Device plugin** = makes those slices **visible and schedulable** to Kubernetes (gives them
  resource names and counts).

`mig.config.state=success` means *hardware ready*; `allocatable mig-1g.10gb: 56` means
*schedulable*. The two wait loops in the procedure distinguish exactly these two phases.

---

## 4. The MIG profile catalog (ConfigMap)

The built-in profiles (`all-disabled`, `all-1g.10gb`, `all-2g.20gb`, `all-3g.40gb`, `all-7g.80gb`,
`all-balanced`, …) live in a ConfigMap the GPU Operator owns:

```bash
# the ConfigMap itself
oc get cm default-mig-parted-config -n nvidia-gpu-operator

# the full profile catalog
oc get cm default-mig-parted-config -n nvidia-gpu-operator -o jsonpath='{.data.config\.yaml}'
```

The ClusterPolicy field `migManager.config.name` points at this ConfigMap. To define a layout the
built-ins can't express (per-card heterogeneity), create a **separate** ConfigMap and repoint
`migManager.config.name` at it — never edit `default-mig-parted-config` in place, the operator
overwrites it on reconcile.

---

## 5. Live test — two tenants, two slices

With the node sliced into `1g.10gb`, launch two independent Jobs that each claim one slice.

```bash
oc create namespace poc3-mig

for N in 1 2; do
cat <<EOF | oc apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: mig-workload-${N}
  namespace: poc3-mig
spec:
  template:
    spec:
      containers:
        - name: cuda-test
          image: nvcr.io/nvidia/cuda:12.6.3-base-ubi9
          command: ["sh", "-c", "nvidia-smi && nvidia-smi -L && sleep 120"]
          resources:
            requests:
              nvidia.com/mig-1g.10gb: "1"
            limits:
              nvidia.com/mig-1g.10gb: "1"
      restartPolicy: Never
      nodeSelector:
        nvidia.com/gpu.present: "true"
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
EOF
done

oc logs -n poc3-mig job/mig-workload-1 | grep -E 'GI|UUID|MIG'
oc logs -n poc3-mig job/mig-workload-2 | grep -E 'GI|UUID|MIG'
```

Observed output (the identity-revealing lines):

```
# workload-1
GPU 0: NVIDIA H100 80GB HBM3 (UUID: GPU-cca5e2ff-ee0c-48a2-b4e0-0500f901772d)
  MIG 1g.10gb     Device  0: (UUID: MIG-f872c6df-3728-5429-a2d1-301208a11228)

# workload-2
GPU 0: NVIDIA H100 80GB HBM3 (UUID: GPU-1206716c-bd71-2f20-ff1f-191678bc3577)
  MIG 1g.10gb     Device  0: (UUID: MIG-dd99201b-e86b-5896-b467-051bc45386da)
```

`GI` = GPU Instance, `CI` = Compute Instance — MIG's two-level hierarchy. A `1g.10gb` slice is one
GI holding one CI. The header lines `nvidia-smi` prints (MIG M., GPU GI CI MIG) are just column
titles; the lines that carry meaning are the `GPU …` (parent card) and `MIG …` (the slice) UUIDs.

---

## 6. What the output proves — hardware isolation

### Each job landed on a different physical card

The two **parent GPU UUIDs differ** (`GPU-cca5e2ff` vs `GPU-1206716c`), so the scheduler spread the
two tenants across two separate H100s; the two **MIG UUIDs differ** too, so they're distinct slices.

```mermaid
flowchart TB
  J1["mig-workload-1<br/>requests mig-1g.10gb: 1"]
  J2["mig-workload-2<br/>requests mig-1g.10gb: 1"]
  subgraph NODE["ocp-h200-0 : 8 x H100, sliced 1g.10gb"]
    subgraph CA["H100 card A - GPU-cca5e2ff"]
      SA["slice MIG-f872c6df<br/>1 of 7"]
    end
    subgraph CB["H100 card B - GPU-1206716c"]
      SB["slice MIG-dd99201b<br/>1 of 7"]
    end
  end
  J1 --> SA
  J2 --> SB

  classDef job fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef slice fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class J1,J2 job;
  class SA,SB slice;
```

### Each container sees only its own slice

Inside either pod, `nvidia-smi -L` lists exactly one `GPU 0` with a single 10 GB device. The node
has 32 slices in total (on a balanced layout) or 56 (all `1g.10gb`); each container sees **one**.

```mermaid
flowchart LR
  subgraph W1["inside workload-1 container"]
    V1["GPU 0: H100 80GB<br/>Device 0: MIG 1g.10gb<br/>10 GB visible<br/>MIG-f872c6df"]
  end
  subgraph W2["inside workload-2 container"]
    V2["GPU 0: H100 80GB<br/>Device 0: MIG 1g.10gb<br/>10 GB visible<br/>MIG-dd99201b"]
  end

  classDef view fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class V1,V2 view;
```

> **The fence is hardware, not software.** workload-1 *cannot* address workload-2's GPU memory — the
> boundary is the MIG memory-controller / SM partition in silicon. Neither container can see the
> other's slice, nor any of the node's other slices.

### What this demonstrates

- **Two tenants, two slices** — each Job asked for `mig-1g.10gb: 1` and got exactly one.
- **Spread across cards** — different `GPU-…` UUIDs = different physical H100s.
- **Each sees only its own** — both report `GPU 0` / `Device 0` / 10 GB, blind to everything else.
- **Isolation in silicon** — the core GPUaaS guarantee: one physical node safely shared by
  mutually-invisible tenants.

### Cleanup (the test)

```bash
oc delete namespace poc3-mig
```

---

## 7. Custom layouts and the propagation-delay gotcha

Every built-in profile applies `devices: all` — the same recipe to all 8 cards. To give **different
cards different geometry** (card 1 whole, card 4 sliced seven ways), you need a **custom ConfigMap**:
a separate ConfigMap with `migManager.config.name` in the ClusterPolicy repointed at it. It must
define **every** profile you will label with, including `all-disabled` for toggling back. Never edit
`default-mig-parted-config` in place — the operator overwrites it on reconcile.

### Why a restart is mandatory after editing the ConfigMap

The ConfigMap is **mounted as a file** inside the MIG Manager pod, and the kubelet refreshes that
mounted copy only on its periodic sync (~30-60s). Right after you `oc apply` an edit, `oc get
configmap` shows the new content while the file *inside the pod* is still stale. Label the node with a
just-added profile in that window and MIG Manager reads its stale copy and fails:

```
Error selecting MIG config: selected mig-config not present: <profile>
```

A freshly created pod mounts the **current** ConfigMap at startup — no stale cache. So restart MIG
Manager after every ConfigMap edit, **before** changing the label:

```mermaid
flowchart TB
  A["edit the custom ConfigMap<br/>add or change a profile"] --> B["point ClusterPolicy<br/>migManager.config.name at it"]
  B --> C["restart the MIG Manager pod<br/>mounts the current ConfigMap"]
  C --> D["change the node label<br/>mig.config=custom-mixed"]
  D --> E["MIG Manager finds the profile<br/>reconfigures, state=success"]

  classDef cfg fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef fix fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef done fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class A,B cfg;
  class C,D fix;
  class E done;
```

Skip the restart and you gamble on the sync landing first; the restart makes it deterministic.
Built-in profiles are immune — they already exist in `default-mig-parted-config`, so there is nothing
new to propagate.

---

## 8. Re-slicing is disruptive — it orphans running tenants

Changing a node's MIG geometry is **node-wide and destructive**, and — the surprise — the GPU Operator
does **not** evict user workloads to do it. It shuts down only its *own* components (device plugin,
GFD, DCGM) and repartitions the hardware underneath whatever is running.

If a tenant pod holds a slice when you re-slice:

1. The pod is **never evicted** — it stays `Running`.
2. Its GPU instance is destroyed and recreated under it, leaving a **dangling GPU handle**. A pod that
   is only `sleep`ing never notices; a real CUDA workload fails on its next GPU call.
3. `mig.config.state=success` arrives fast (~90s — the hardware is done), but the device plugin's
   **advertised count does not re-stabilize** while the orphaned pod lingers on its dead slice.
4. Capacity settles only when that workload **exits on its own** — the wait is dominated by the pod's
   lifetime, not the reconfiguration.

```mermaid
flowchart TB
  R["you re-slice the node<br/>mig.config changes"] --> O["operator stops its OWN pods<br/>user pod is NOT evicted"]
  O --> H["hardware repartitions under the pod<br/>state=success in ~90s"]
  H --> D["pod keeps Running on a dead slice<br/>allocatable stays unsettled"]
  D --> X["pod finally exits on its own<br/>capacity re-stabilizes"]

  classDef act fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef bad fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef ok fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class R act;
  class O,H,D bad;
  class X ok;
```

**Why this matters.** MIG geometry is a **slow, node-level property, not a live tuning knob**. The
platform must treat it as fixed per node and own the disruption:

- Pin geometry per node pool, by profile — don't re-slice a shared node on demand.
- The control plane must **cordon + evict GPU pods before** a reconfig; the operator won't.
- Reserved tenants → dedicated, fixed-geometry nodes.
- This is the core motivation for the **DRA / DynamicMIG** track, which changes geometry *per claim*
  without a node-wide, tenant-breaking reconfiguration.

---

## 9. Per-slice telemetry — metering each tenant

The DCGM exporter (part of the GPU Operator) emits **one metric row per MIG instance**, labeled with
the slice's identity — which is what makes per-tenant metering possible:

```
DCGM_FI_DEV_FB_USED_BYTES{gpu="2", UUID="GPU-1206716c…", GPU_I_ID="10", GPU_I_PROFILE="MIG 1g.10gb"} …
```

Two naming facts (GPU Operator v26.7.3):

- **Unit-suffixed names.** `DCGM_FI_DEV_GPU_TEMP_CELSIUS`, `..._FB_USED_BYTES`, `..._SM_CLOCK_HERTZ`,
  `..._BOARD_POWER_WATTS`. The old unsuffixed names (`DCGM_FI_DEV_GPU_TEMP`) return an **empty** result
  — a valid query with zero series and no error, which looks like a failure but is just a wrong name.
- **Only per-instance metrics carry the MIG labels.** `FB_*_BYTES` and the `DCGM_FI_PROF_*_UTIL_RATIO`
  metrics are per slice (they have `GPU_I_PROFILE` / `GPU_I_ID`). Device-level sensors (temperature,
  power, clocks) report one row per physical chip, with no MIG labels.

```
# PromQL via Thanos — list names first, then query a per-slice metric:
count by (__name__)({job="nvidia-dcgm-exporter"})
DCGM_FI_DEV_FB_USED_BYTES            # per-slice memory used  (GPU_I_PROFILE/GPU_I_ID present)
DCGM_FI_PROF_GR_ENGINE_UTIL_RATIO    # per-slice compute utilization
```

### From telemetry to an invoice

DCGM knows the *slice*, not the *tenant*. Kubernetes knows which pod holds which slice. An OTel
Collector joins them on the slice identity to produce per-tenant **GPU-seconds**:

- `GPU_I_PROFILE` → the **billing tier** (`1g.10gb` = small, `3g.40gb` = large).
- `UUID` + `GPU_I_ID` → the **unique slice key**.

```mermaid
flowchart LR
  DCGM["DCGM telemetry<br/>profile, UUID, GI-id, util"] --> OTEL["OTel Collector<br/>join on slice identity"]
  K8S["Kubernetes<br/>pod + namespace to slice"] --> OTEL
  OTEL --> BILL["Tenant ledger<br/>GPU-seconds per tier"]

  classDef hw fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef k8s fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef out fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class DCGM hw;
  class K8S,OTEL k8s;
  class BILL out;
```

Temperature and power are device-level, so they bill nothing per tenant; memory and the `PROF_*`
utilization ratios are the per-slice signals that attribute to a tenant.

---

## 10. Exposing slices to tenants — RHOAI HardwareProfiles

A raw slice (`nvidia.com/mig-1g.10gb`) is just a Kubernetes extended resource — a data scientist in the
RHOAI dashboard can't request it by hand. A **HardwareProfile** (`infrastructure.opendatahub.io/v1`,
RHOAI 3.5) is the **catalog entry** that turns one slice tier into a selectable, self-service option.
Two parts:

- **`identifiers`** — the resource it hands out: the slice, as an `Accelerator`, with min / max /
  default counts.
- **`scheduling`** — how pods are placed: `type: Node` with the `mig.capable` nodeSelector and the
  `nvidia.com/gpu` toleration.

Nothing *references* a HardwareProfile the way a pod references a PVC — **RHOAI consumes it**. When a
user picks it in the dashboard, RHOAI generates the workbench / model-server pod and injects the
`identifiers` as resource requests plus the `scheduling` block. A raw `oc apply` pod bypasses all of
this and just requests the slice directly:

```mermaid
flowchart TB
  HP["HardwareProfile<br/>catalog entry, not a pod"] --> RH["RHOAI dashboard<br/>user picks it, builds a pod"]
  RH --> GP["generated pod<br/>mig-1g.10gb:1 + scheduling"]
  GP --> SL["scheduler binds a 1g.10gb slice"]
  RP["raw pod via oc apply<br/>requests the slice directly"] --> SL

  classDef cat fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef rhoai fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef raw fill:#f1efe8,stroke:#5f5e5a,color:#2c2c2a;
  classDef slice fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class HP cat;
  class RH,GP rhoai;
  class RP raw;
  class SL slice;
```

One HardwareProfile per MIG tier is how the **cost-tier menu** reaches tenants as self-service:
`1g.10gb` = small, `2g.20gb` = medium, `3g.40gb` = large. A `ServingRuntime` annotation
(`opendatahub.io/recommended-accelerators`) just pre-selects the matching tier for a given model
runtime — a UI hint, not a scheduling step.

> **RHOAI 3.5 note:** the `AcceleratorProfile` CRD was removed; use `infrastructure.opendatahub.io/v1`
> HardwareProfiles, and `spec.scheduling.type: Node` is required (`v1alpha1` is rejected).
