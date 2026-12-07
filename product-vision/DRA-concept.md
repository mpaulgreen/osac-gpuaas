# DRA concept — how workloads ask for the right GPU, and how it rides on MIG

A ground-up explanation of **Dynamic Resource Allocation (DRA)**: the Kubernetes-native way a MIG
layout can **change per workload, on demand** — carving and destroying slices without re-slicing the
whole node or draining the tenants already on it — and how MIG + DRA together become the scheduling
spine of the GPUaaS prototype.

> **One line:** MIG decides *how the silicon is cut and fenced*; DRA decides *who gets which piece —
> and, crucially, lets that cut change on demand, per workload, without re-slicing the whole node or
> draining its tenants.* The device plugin can already hand out a **named** MIG slice; what it
> **cannot** do is reshape a node's slicing without a disruptive, node-wide re-slice. **That gap is
> DRA's real benefit** — not "selecting a slice." They stay orthogonal: MIG is the hardware isolation
> layer, DRA the selection-and-scheduling layer on top.

> **Companion to [`MIG-concept.md`](./MIG-concept.md).** That doc explains the hardware (what a slice
> *is*). This one explains the software that hands slices to tenants. Proof/validation lives in
> [`../dra/poc.md`](../dra/poc.md) — the progressive Stage 1→3 PoC guide.

---

## 1. The problem DRA solves — static slicing, not "selecting a slice"

Before DRA, GPUs reached pods through the **device plugin**. It advertises each MIG slice the node has
*already been carved into* as a named integer resource:

```
nvidia.com/gpu: 8                 # whole cards (MIG off)
nvidia.com/mig-1g.10gb: 56        # when MIG is on — one name per profile
```

A pod can absolutely target a profile: `resources.limits: { nvidia.com/mig-1g.10gb: 1 }` schedules it
onto a `1g.10gb` slice. **So "picking a slice" is *not* what DRA adds** — the device plugin already
does that (it is exactly what [`../mig/poc.md`](../mig/poc.md) Finding 1 relies on). The catch is
hidden in the word *already*:

> **The device plugin is a vending machine stocked in advance.** It only hands out slices that **MIG
> Manager carved beforehand from one node-global label** (`nvidia.com/mig.config`). It never *creates*
> a slice on demand. Finding 1 works only because the node was pre-sliced into `1g.10gb` first.

That static dependency — not the ability to name a profile — is the real bottleneck for a multi-tenant
service:

1. **Geometry is node-global and slow to change.** The MIG layout of the whole node is set by one
   label. Changing it re-slices every card and **orphans/stops the tenants already there**
   ([`../mig/poc.md`](../mig/poc.md) Finding 3/4). If a node is all-`1g.10gb` and one tenant now needs
   a `3g.40gb`, there is no way to create that slice without a node-wide re-slice that disrupts
   everyone else. The device plugin *can* serve a heterogeneous layout — but only a **static** one,
   fixed until the next disruptive relabel.
2. **Stranded capacity.** A node pre-carved into 56 × `1g.10gb` cannot satisfy a whole-GPU request even
   if cards sit idle — the silicon is committed to the wrong shape until you drain and re-slice.
3. **Counts, not attributes (the minor one).** A fixed resource *name* can't express "≥ 40 GB" or
   "H100, else any" — range queries and fallback need real attributes.

> **The shift DRA makes — the slice is created on demand, not pre-stocked:**
> - Device plugin: *"give me a `1g.10gb`"* → served **only if the node was already sliced that way**.
> - DRA + DynamicMIG: *"give me a `mig.nvidia.com` device where `profile == '1g.10gb'`"* → the driver
>   **carves it on demand** from a free card and destroys it on release — **no node-global label, no
>   drain, the other tenants untouched.**

> **"On release" = when the last pod using the claim stops** (validated 2026-12-03, `../dra/poc.md`
> §B5). The pod terminating empties the claim's `reservedFor` → the claim is deallocated → the driver
> destroys the MIG instance. A `ResourceClaimTemplate` claim is then garbage-collected with the pod; a
> **standalone** `ResourceClaim` object persists but **empty and reusable** — only the *hardware* is
> reclaimed on pod completion, and a new pod referencing that claim gets a freshly carved slice.

DRA is GA in Kubernetes 1.34 / OCP 4.21 (`resource.k8s.io/v1`). It is built into the API server — not
a CRD — and needs no feature gate for the core framework.

---

## 2. What DRA is — four objects and one rule

The whole system is four Kubernetes objects and one scheduling rule. If these click, every manifest in
the PoC docs reads naturally.

| Object | Who writes it | What it is |
|---|---|---|
| **ResourceSlice** | the **driver** (NVIDIA DRA driver) | the *inventory*. One entry per logical device, each carrying **attributes** (architecture, product, UUID, MIG `profile`, NUMA node, PCIe root) and **capacity** (memory, engines). The only place the scheduler learns what hardware exists. |
| **DeviceClass** | the **admin** | a named *category* defined by a **CEL** query over device attributes — "any Hopper GPU", "a MIG device whose `profile == '1g.10gb'`". Cluster-scoped. Think **SKU / tier definition**. |
| **ResourceClaim** (or **ResourceClaimTemplate**) | the **tenant** | a *request*: "1 device from DeviceClass X (+ optional extra CEL), count N". The tenant **never names hardware** — only the category. A template stamps out one claim *per pod* (GC'd with the pod); a standalone claim is shared and persists. |
| **Pod** | the tenant | references the claim; the allocated device is wired in via CDI. |

**The one rule — allocation is atomic, delayed, and not preemptible.** At pod-scheduling time the
scheduler evaluates the claim's CEL against the ResourceSlice devices, picks a node that satisfies
**all** of the pod's claims at once, writes `status.allocation` on the claim, and records the pod in
`status.reservedFor`. It does **not** preempt a device that is already in use — a higher-priority pod
simply waits (this fairness fact shapes the whole multi-tenant design — §7).

> **Vendor knobs ride in opaque config.** Anything Kubernetes doesn't model — MIG hints, time-slicing
> interval, MPS thread % — travels in a `config[].opaque` block keyed to the driver
> (`driver: gpu.nvidia.com`, `kind: GpuConfig`). Kube passes it through untouched; the driver
> interprets it.

---

## 3. Picture — the DRA control flow

Admins define categories; the driver publishes inventory; tenants request; the scheduler matches.

```mermaid
flowchart TB
  ADMIN["Admin"] -->|"defines (CEL)"| DC["DeviceClass<br/>'Hopper GPU' / 'profile==1g.10gb'"]
  DRIVER["NVIDIA DRA driver<br/>(on the GPU node)"] -->|"publishes"| RS["ResourceSlice<br/>devices + attributes + capacity"]
  TENANT["Tenant workload"] -->|"submits"| RC["ResourceClaim<br/>DeviceClass + count + CEL"]

  DC --> SCHED
  RS --> SCHED
  RC --> SCHED
  SCHED["kube-scheduler<br/>evaluate CEL over slice devices<br/>pick node satisfying ALL claims (atomic)<br/>write allocation + reservedFor"]
  SCHED -->|"allocated device"| KUBELET["kubelet + DRA driver<br/>prepare device via CDI"]
  KUBELET --> POD["Pod runs on the exact device"]

  classDef admin fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef drv fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef sch fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class ADMIN,DC admin;
  class DRIVER,RS,KUBELET drv;
  class TENANT,RC ten;
  class SCHED,POD sch;
```

On this cluster, a whole-GPU ResourceSlice device looks like this (one of 8 H100 chips):

```json
{
  "name": "gpu-3",
  "attributes": {
    "architecture": {"string": "Hopper"},
    "productName":  {"string": "NVIDIA H100 80GB HBM3"},
    "uuid":         {"string": "GPU-77459654-..."},
    "resource.kubernetes.io/numaNode":  {"int": 0},
    "resource.kubernetes.io/pciBusID":  {"string": "0000:c1:00.0"}
  },
  "capacity": { "memory": {"value": "81559Mi"} }
}
```

A DeviceClass for the "whole H100" SKU is just a CEL selector over that:

```yaml
spec:
  selectors:
    - cel:
        expression: >
          device.driver == "gpu.nvidia.com" &&
          device.attributes["architecture"].string == "Hopper"
```

---

## 4. How DRA ties to MIG — the two layers meet

This is the crux. **MIG and DRA answer different questions and do not overlap:**

| | MIG (`MIG-concept.md`) | DRA (this doc) |
|---|---|---|
| **Question answered** | *How is one H100 physically divided and fenced?* | *How does a tenant ask for a piece and get exactly it?* |
| **Layer** | GPU silicon (memory controller + SM partitioning) | Kubernetes scheduling / API |
| **Unit** | a hardware-isolated slice (`1g.10gb` … `7g.80gb`) | a `ResourceClaim` matched to a `mig.nvidia.com` device |
| **Isolation** | **yes — enforced in hardware** | none of its own; it *selects* the MIG slice that provides it |
| **Granularity of change** | node-global geometry (slow) with the device plugin | **per-workload, per-claim** |

> **Cake analogy:** MIG is the knife that cuts one cake into fenced slices nobody can reach across.
> The **device plugin** is a display case of slices *already cut* — you can pick one, but only the
> shapes the kitchen pre-cut, and re-cutting means clearing the whole case. **DRA + DynamicMIG** is a
> counter that **cuts a fresh slice to order on the spot**, then re-cuts for the next customer without
> disturbing the diners already eating.

**Concrete:** a node sliced all-`1g.10gb` is serving 55 tenants; a 56th now needs a `3g.40gb`.

- *Device plugin:* `nvidia.com/mig-3g.40gb` doesn't exist on the node. Creating it means relabeling the
  node → MIG Manager re-slices → **the 55 running tenants are disrupted** ([`../mig/poc.md`](../mig/poc.md)
  Finding 3/4). Node-wide, all-or-nothing.
- *DRA + DynamicMIG:* the tenant's claim carves a `3g.40gb` from a free card on demand; **the other 55
  are never touched.**

This is the benefit — not "selecting a profile" (both can), but **changing the mix without a drain.**

### Before DRA — device plugin + MIG (the operational pain)

MIG geometry is one node-global label; the device plugin advertises the resulting slices as opaque
counts; changing the layout re-slices the node and disrupts its tenants.

```mermaid
flowchart LR
  subgraph OLD["Device plugin + MIG"]
    direction TB
    L["Node label<br/>nvidia.com/mig.config = all-1g.10gb"] --> MM["MIG Manager<br/>re-slices EVERY card"]
    MM --> ADV["Advertises counts<br/>nvidia.com/mig-1g.10gb: 56"]
    ADV --> P["Pods request a COUNT<br/>(no attributes)"]
    MM -. "change layout = node-wide<br/>re-slice, tenants disrupted" .-> MM
  end
  classDef old fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class L,MM,ADV,P old;
```

### With DRA + MIG — per-claim selection, no relabel, no drain

Each tenant's `ResourceClaim` selects its profile by CEL. With **DynamicMIG** on, the DRA driver carves
the requested slice **on demand** from a free card and tears it down when the claim is released — so
two tenants can hold *different* profiles on the same node simultaneously, and a tenant's tier can
change without touching anyone else.

```mermaid
flowchart LR
  subgraph NEW["DRA + MIG (DynamicMIG)"]
    direction TB
    T1["Tenant A claim<br/>profile == 1g.10gb"] --> SC["kube-scheduler<br/>+ DRA driver"]
    T2["Tenant B claim<br/>profile == 3g.40gb"] --> SC
    SC --> C1["carves 1g.10gb<br/>on a free card, on demand"]
    SC --> C2["carves 3g.40gb<br/>on a free card, on demand"]
    C1 -. "release = slice destroyed<br/>no node label, no drain" .-> C1
  end
  classDef new fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class T1,T2,SC,C1,C2 new;
```

**Validated on this cluster** ([`../dra/poc.md`](../dra/poc.md) §C4): `mig-pod-1g` got
`gpu-7-mig-1g10gb-19-0` (~9.5 GB) and `mig-pod-2g` got `gpu-7-mig-2g20gb-14-2` (~19.5 GB)
simultaneously — different GPU-instance IDs, hardware-isolated, **no node label changes during the
entire test.** This directly removes the "re-slicing is disruptive" limitation from `../mig/poc.md`.

> **Honest scope — when DRA actually earns its keep.** For a node that is statically pre-sliced into
> one uniform profile whose tenants all want exactly that profile (the shape of `../mig/poc.md`
> Finding 1), DRA adds **little** over the device plugin — the vending machine is fine when the shelf
> never needs restocking, and the device plugin is simpler. DRA's value is entirely about **what
> happens when the slicing must change**: heterogeneous profiles that weren't pre-planned, a tenant's
> tier changing, idle capacity stuck in the wrong shape. For a multi-tenant GPUaaS that is the normal
> case, not the exception (§7).

### How the scheduler guarantees MIG and whole-GPU never collide — the counter model

With `DynamicMIG`, each H100 chip publishes **26 logical devices** in its ResourceSlice: 1 whole-GPU
placement + 25 possible MIG placements. They are not all real at once — each device declares which
slots of a per-chip **counter set** (memory slices, SMs, engines) it consumes. The whole-GPU device
consumes the *entire* set, so allocating it leaves no counters for any MIG slice on that chip, and
vice-versa. **That mutual exclusion is pure counter arithmetic in the scheduler**; the driver only
carves real hardware once a claim is prepared.

```mermaid
flowchart TB
  subgraph CHIP["One H100 chip = one counter set (memory slices, SMs, engines)"]
    direction LR
    WHOLE["gpu-7 (whole)<br/>consumes ALL counters"]
    MIGSET["25 MIG placements<br/>1g.10gb x7, 2g.20gb x3,<br/>3g.40gb x2, 4g.40gb, 7g.80gb ..."]
  end
  WHOLE -. "mutually exclusive:<br/>allocate one, the other's<br/>counters are exhausted" .- MIGSET
  classDef c fill:#eef0f3,stroke:#5b6472,color:#1f242b;
  class WHOLE,MIGSET c;
```

**Where the 26 comes from — our `gx3d-160x1792x8h100` node.** The 26 is *not* 26 slices you can run
at once; it is every **(profile × position)** the chip can offer. A placement is one position a slice
of a given width can legally sit in on the chip's 7 compute slots — a narrow slice fits many
positions, a wide one fits few. Each of our 8 H100 80GB chips publishes exactly these (validated —
[`../dra/poc.md`](../dra/poc.md) §8):

| Profile | Width (compute slots) | Placements | Why |
|---|---|---|---|
| whole GPU | all 7 | 1 | one way to take the whole card |
| `1g.10gb` | 1 | 7 | a width-1 slice fits in any of the 7 slots |
| `1g.10gb+me` (adds the media/JPEG engine) | 1 | 7 | same, the media-engine flavor |
| `1g.20gb` (1 compute slot, **double** memory) | 1 | 4 | the double-memory flavor fits 4 ways |
| `2g.20gb` | 2 | 3 | a width-2 block fits 3 ways |
| `3g.40gb` | 3 | 2 | a width-3 block fits only 2 ways |
| `4g.40gb` | 4 | 1 | a width-4 block fits 1 way |
| `7g.80gb` | 7 | 1 | fills the card |
| **Total** | | **26** | 1 whole-GPU + 25 MIG placements |

Two things make the number larger than first expected: **`1g` has three flavors** (plain, `+me`,
and `1g.20gb`) which alone contribute `7 + 7 + 4 = 18`; and **position counts**, so one `3g.40gb`
appears twice (slots 1–3 or 5–7). None are carved in silicon — they are a **menu**, all drawing on
the same per-chip counter set, so booking any one erases every menu item whose slots overlap it.

---

## 5. Using DRA *alongside* MIG — sharing modes and node pools

DRA also exposes NVIDIA's three ways to let more than one workload use a card. They are **not
interchangeable**, and the sharing/isolation choice is a **node-pool decision, not a per-pod one**:

| Mechanism | What it gives | Isolation | Scope |
|---|---|---|---|
| **MIG (DynamicMIG)** | hardware-fenced slices | **strong — silicon** | multi-tenant isolation boundary |
| **MPS** | spatial share: thread-% cap + pinned-memory limit per client | soft (process) | same-claim containers; alpha gate |
| **Time-slicing** | temporal share of a whole card | **none** (no memory/fault isolation) | same-claim containers; density only |

Two hard constraints proven in `../dra/poc.md`:

- **A node is one mode at a time.** `DynamicMIG` and `MPSSupport` are **mutually exclusive** at the
  driver — flipping to MPS collapses the ResourceSlices from 26-per-chip back to 8 whole-GPU devices.
  So you design **node pools** (a DynamicMIG pool, an MPS pool, a plain whole-GPU pool), not per-pod
  toggles.
- **Sharing ≠ isolation.** Time-slicing and MPS share one *unfenced* card and only across containers
  of the *same* claim — use them for cooperative/same-tenant density, never as a tenant boundary.
  That boundary is **always MIG**.

> **Why this matters for GPUaaS:** the isolation guarantee a tenant pays for comes from MIG; DRA is
> what lets you *sell and schedule* those guarantees per request. "Independent pods sharing one card"
> (`DRAConsumableCapacity`) is still alpha and blocked on this locked 4.22 cluster — so today, cross
> -tenant sharing of a single card means MIG, full stop.

---

## 6. Picture — the GPUaaS stack with DRA as the spine

```mermaid
flowchart TB
  subgraph CTRL["GPUaaS control plane"]
    ENT["Entitlement controller"]
    ENT -->|"reads live inventory"| RSI["ResourceSlices<br/>(what capacity exists)"]
    ENT -->|"defines SKU tiers"| DCS["DeviceClasses<br/>I0 1g.10gb / I1 whole GPU / ..."]
    ENT -->|"caps per tenant"| RQ["ResourceQuota<br/>devices + claim count"]
  end
  subgraph TENANT["Tenant"]
    REQ["ResourceClaim<br/>(or Template) : pick a tier"]
  end
  REQ --> SCHED["kube-scheduler + NVIDIA DRA driver"]
  DCS --> SCHED
  RSI --> SCHED
  RQ -. "admission cap" .-> REQ
  SCHED --> MIG["MIG slice / whole GPU<br/>hardware-isolated, carved on demand"]

  classDef ctrl fill:#eeedfe,stroke:#534ab7,color:#26215c;
  classDef ten fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef hw fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  class ENT,RSI,DCS,RQ ctrl;
  class REQ,TENANT ten;
  class SCHED,MIG hw;
```

The mapping from DRA objects to GPUaaS concepts is one-to-one and clean:

| GPUaaS concept | DRA object |
|---|---|
| **Live capacity inventory** (no polling node labels) | `ResourceSlice` |
| **SKU / tier catalog** | `DeviceClass` (CEL per tier) |
| **A tenant's request for a tier** | `ResourceClaim` / `ResourceClaimTemplate` |
| **Per-tenant consumption cap** | `ResourceQuota` keyed on the DeviceClass |
| **"Prefer H100, accept A100"** | `firstAvailable` (prioritized list) |

---

## 7. How DRA ties to GPUaaS — isolation & obtainability grades

DRA is the **discovery and selection layer beneath the entitlement controller**. Each GPUaaS grade
maps to a DRA capability (validated status from `../dra/poc.md` §11 GPUaaS mapping):

| Isolation grade | Mechanism | DRA capability | Runnable on this cluster |
|---|---|---|---|
| **I0 Sandbox** | MIG `1g.10gb` (~9.5 GB, fenced) | `mig.nvidia.com` + CEL `profile`; **requires `DynamicMIG`** (carves on-demand, or allocates from existing geometry — no static-MIG-on-DRA mode) | ✅ |
| **I0+ density** | time-slice / MPS (same tenant) | `GpuConfig` opaque sharing | ✅ |
| **I1 Serve** | whole GPU | `gpu.nvidia.com` + product/memory CEL | ✅ |
| **I2 Multi-GPU** | 2+ chips, co-located slices | `count` / `All` + `matchAttribute: parentUUID` / `numaNode` | ✅ (NVLink-clique N/A on 1 node) |
| **I3 Reserved** | dedicated capacity | per-tenant node pool + `ResourceQuota` (no-preemption *forces* reservation) | ✅ (quota); node-pool is design |
| **I4 Cluster** | separate cluster | out of DRA scope | — |

**Obtainability (O-grades)** map to *how* the claim is written, not which device:

- **O1 flex/queued** → `firstAvailable` prioritized list: "H100, else any ≥40 GB" — the scheduler tries
  in order, the tenant needs no hardware awareness. Validated: `prefer-h100` chosen over fallback.
- **O3 reserved** → dedicated node pool + `ResourceQuota`, because of the one fairness fact below.

> **The fairness fact that shapes everything (validated, `../dra/poc.md` §B3):** DRA devices are
> **not preemptible**. A high-priority tenant needing a busy GPU **waits** — it does not evict a
> low-priority holder. So priority alone never guarantees a premium tenant gets hardware. Hard
> guarantees (I3) need **reserved capacity** (dedicated node pool / pre-provisioned MIG) plus an
> **admission/quota layer** (`ResourceQuota` per tenant, §6). Over-subscription relies on tenants
> *releasing* devices, not on eviction.

---

## 8. What's GA today vs. what's still alpha (so expectations are right)

DRA is a GA *core* plus a dozen sub-features at different maturities. On this **locked OCP 4.22
`TechPreviewNoUpgrade`** cluster:

| Capability | Status here | GPUaaS impact |
|---|---|---|
| Core framework, DeviceClass/CEL, ResourceClaim, `firstAvailable`, ResourceQuota | **GA / Beta — works** | tiers, caps, flex fallback all usable now |
| DynamicMIG (on-demand MIG via DRA) | **Alpha, enabled** (in TechPreview) | the I0 sandbox path works today |
| **Kueue over DRA** via `deviceClassMappings` (+ ResourceClaimTemplate) | **✅ validated — works today** | Kueue **does** account DRA claims now — quota/queue/borrow/fair-share over DRA ([`Kueue-concept.md`](./Kueue-concept.md), [`../kueue/poc.md`](../kueue/poc.md) Tracks B/C) |
| `DRAExtendedResource` (classic `resources.requests` ↔ DRA bridge) | ⛔ alpha, blocked | only the *transparent classic-name* path waits for K8s 1.36 — **not** Kueue-over-DRA, which already works via `deviceClassMappings` |
| `DRADeviceTaints` (drain one GPU) | ⛔ alpha, blocked | device-level maintenance = drain whole node |
| `DRAConsumableCapacity` (independent pods share a card) + `distinctAttribute` (anti-affinity spread) | ⛔ alpha, blocked | fractional sharing / spread not yet |

> **Graduation path:** the blocked gates (device taints, consumable capacity, the `DRAExtendedResource`
> classic-name bridge) reach **Beta in K8s 1.36** (OCP 4.23+), taints/device status **GA in 1.37**. Note
> **Kueue-over-DRA is *not* among them** — it already works on this 4.22 cluster via `deviceClassMappings`
> (validated, [`Kueue-concept.md`](./Kueue-concept.md)); only the transparent `resources.requests`↔DRA
> bridge waits for 4.23+.
>
> **Today's integration gap:** RHOAI 3.5 `HardwareProfile` maps to `nvidia.com/gpu` **device-plugin**
> resources, not DRA claims (`../dra/poc.md` §D3). So a DRA-native serving path runs through
> hand-authored DRA manifests today — the RHOAI and DRA paths don't yet meet. Also note DRA
> (`GPUCluster`) and the device plugin (`ClusterPolicy`) are **mutually exclusive** — a cluster is in
> one world or the other.

---

## 9. One-screen summary

- **MIG** cuts and **fences** the silicon. The device plugin can hand out a *pre-cut* slice; only
  **DRA + DynamicMIG** lets the cut **change on demand, per workload, without a node-wide re-slice and
  drain.** That — not "selecting a slice" — is DRA's benefit.
- DRA's four objects: **ResourceSlice** (inventory), **DeviceClass** (SKU/tier via CEL),
  **ResourceClaim** (tenant request), matched atomically by the **scheduler**.
- **DRA + MIG (DynamicMIG)** replaces the node-global `mig.config` label: slices carved on demand per
  claim, **no relabel, no drain** — two tenants, two different profiles, same node, changing over time.
- **Honest scope:** on a statically pre-sliced, uniform node DRA adds little over the device plugin; it
  earns its keep exactly when the *mix* is heterogeneous or *changes* — the GPUaaS norm.
- For GPUaaS, DRA *is* the selection spine: DeviceClasses are the SKU catalog, ResourceSlices are the
  live inventory the entitlement controller reads, ResourceQuota caps tenants, `firstAvailable` is the
  flex contract. **Isolation is still MIG's job**; DRA schedules it.
- **Not preemptible** → hard tenant guarantees need reserved capacity *or* an admission layer on top:
  **Kueue preempts the workload before the device binds** ([`Kueue-concept.md`](./Kueue-concept.md)).
- **Kueue-over-DRA works today** on 4.22 via `deviceClassMappings` (quota/queue/borrow/fair-share over DRA
  and DynamicMIG — [`../kueue/poc.md`](../kueue/poc.md) Tracks B/C). Only fractional sharing
  (`DRAConsumableCapacity`) and the `DRAExtendedResource` classic-name bridge remain alpha/blocked until
  OCP 4.23+ (K8s 1.36+).
