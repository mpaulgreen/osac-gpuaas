# osac-gpuaas

> **DRAFT — work in progress.** This knowledgebase is actively evolving; contents may be incomplete or change.

Knowledgebase for the **GPU-as-a-Service (GPUaaS) prototype** on IBM Cloud VPC. Documents the provisioning, GPU partitioning, and AI platform stack needed to validate the hardware isolation model for multi-tenant LLM serving on OpenShift.

---

## Repository layout

| Path | Purpose |
|---|---|
| `ibmc/openshift-h200-provisioning.md` | Full UPI provisioning guide — OCP 4.22 on IBM Cloud VPC with H100 GPU worker (Parts A–F) |
| `ibmc/ibmcloud-h200-env.example` | Environment template → copy to `~/.ibmcloud-h200-env` |
| `ibmc/install-certificates.md` | Let's Encrypt TLS via cert-manager + IBM CIS DNS-01 webhook |
| `ibmc/rhoai-3.5-deploy.md` | RHOAI 3.5 deployment guide (prerequisite for MIG exercises 3.4+) |
| `mig/poc.md` | MIG partitioning research notes — isolation, telemetry, reconfiguration, RHOAI integration (all validated on H100) |
| `dra/poc.md` | Dynamic Resource Allocation (DRA) — single progressive guide: whole-GPU DRA → gate-independent multi-tenant work (sharing, quota, multi-GPU, Kueue bridge) → MIG/DynamicMIG behind the irreversible `TechPreviewNoUpgrade` gate |
| `kueue/deploy.md` | Install the Red Hat build of Kueue operator v1.5.1 + wire into RHOAI (meta-operator delegation, cert-manager prereq) |
| `kueue/poc.md` | Kueue admission / quota / queueing PoC — Track A (device-plugin), Track B (whole-GPU DRA), Track C (DynamicMIG counter-quota); all validated on H100 |
| `product-vision/MIG-concept.md` | Concept: MIG hardware isolation — how one H100 serves many tenants |
| `product-vision/MIG-product-vision.md` | PM product vision: GPUaaS on MIG alone — SKU tiers, 4 personas (incl. Cloud Infrastructure Admin), advantages & constraints |
| `product-vision/mig-operational-concept.md` | Concept: MIG end-to-end operations — slicing, telemetry, billing |
| `product-vision/DRA-concept.md` | Concept: DRA selection — per-workload GPU/MIG allocation on demand, riding on MIG |
| `product-vision/DRA-product-vision.md` | PM product vision: GPUaaS on DRA — demand-shaped allocation, GA-today vs when DynamicMIG reaches GA |
| `product-vision/Kueue-concept.md` | Concept: Kueue entitlement — per-tenant budgets, queueing, borrowing, weighted fair-share |
| `product-vision/Kueue-product-vision.md` | PM product vision: GPUaaS on Kueue (entitlement) — per-tenant budgets / queue / borrow / fair-share over MIG and DRA, GA vs Tech Preview |
| `archs/gpuaas-mig-logic-architecture.md` | Logic architecture: delivering GPUaaS on MIG inside OSAC — placement, OSAC control-plane alignment, geometry-pinned pool model, isolation, metering, personas |

---

## Current cluster

| | |
|---|---|
| **Account** | Ecosystem AI workloads (IBM Cloud 3179756) |
| **Region / Zone** | `ca-tor` / `ca-tor-3` |
| **OCP version** | 4.22.22 (K8s 1.35.9) |
| **Control plane** | 3 × `bx2-8x32` masters |
| **GPU worker** | 1 × `gx3d-160x1792x8h100` — 8 × H100 80GB HBM3 (deleted overnight to stop billing, recreated + rejoined each morning) |
| **GPU Operator** | v26.7.3 — **DynamicMIG DRA mode** (`GPUCluster` + `NVIDIADriver`); device-plugin baseline also documented |
| **RHOAI** | 3.5.4, DSC `Ready` |
| **Kueue** | Red Hat build of Kueue v1.5.1 (`openshift-kueue-operator`), RHOAI `kueue=Unmanaged` → `KueueReady` |
| **TLS** | Let's Encrypt via cert-manager + IBM CIS webhook |
| **FeatureSet** | `TechPreviewNoUpgrade` SET — irreversible; `DRAPartitionableDevices` → DynamicMIG active |

---

## Quick start

**Provision from scratch** → `ibmc/openshift-h200-provisioning.md`  
**Install RHOAI 3.5** → `ibmc/rhoai-3.5-deploy.md`  
**MIG research** → `mig/poc.md`  
**DRA research** → `dra/poc.md`  
**Kueue quota / admission** → `kueue/deploy.md` (install) → `kueue/poc.md` (PoC)  
**Concept docs (the why)** → `product-vision/`

**Login to existing cluster:**
```bash
source ~/.ibmcloud-h200-env && ibmcloud_login
export KUBECONFIG=~/ocp-h200-install/auth/kubeconfig
oc get nodes
```

**Console:** `https://console-openshift-console.apps.ocp-h200.ibmc.kni.syseng.devcluster.openshift.com`

---

## GPUaaS connection

The prototype validates **three layers** that together make an H100 node sellable to many tenants —
**isolation, selection, entitlement**. Each has a research PoC and a plain-language concept doc:

**1. MIG — isolation (the unit of sale).** `mig/poc.md` · `product-vision/MIG-concept.md` · `product-vision/mig-operational-concept.md`
- MIG provides hardware-enforced memory and compute isolation between tenants
- `nvidia.com/mig-1g.10gb` (~9.5 GB) is the smallest H100 slice — the Sandbox/Serve-Small SKU unit (I0)
- DCGM reports per-slice telemetry via `GPU_I_PROFILE` + `GPU_I_ID` labels — the billing telemetry foundation
- RHOAI 3.5 `HardwareProfile` exposes MIG slices as selectable accelerators in the dashboard

**2. DRA — selection (carve on demand).** `dra/poc.md` · `product-vision/DRA-concept.md`
- Dynamic Resource Allocation lets a workload request the right device/slice per claim, carving and
  destroying MIG geometry without re-slicing the whole node or draining the tenants already on it
- DynamicMIG publishes 8 chips × 26 partitionable devices under the `gpu.nvidia.com` driver

**3. Kueue — entitlement (whose workload runs when).** `kueue/poc.md` · `product-vision/Kueue-concept.md`
- Per-tenant budgets (`ClusterQueue`), self-service submission (`LocalQueue`), queueing, cohort
  borrowing, reclaim/preemption, and weighted fair-share (gold / silver / bronze)
- Counter-based quota is proportional to silicon: a `1g.10gb` slice bills **9984Mi** against a tenant's
  memory budget vs **81152Mi** for a whole H100 (validated, Kueue Track C over DynamicMIG)
