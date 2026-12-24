# osac-gpuaas — Claude Context

## What this project is

Knowledgebase for the **GPUaaS prototype** on IBM Cloud VPC: provisioning guides, GPU research notes,
and runbooks for a self-managed OpenShift cluster with H100 GPU workers. Uses UPI (IPI is broken on
IBM Cloud VPC). Validates the three GPUaaS layers — **MIG (hardware isolation)**, **DRA (per-workload
selection)**, and **Kueue (entitlement: budgets/queue/borrow/fair-share)** — on top of the AI platform
stack (RHOAI 3.5), covering the I0–I4 isolation grades. Plain-language concept docs for each layer live
in `product-vision/`; the hands-on PoCs live in `mig/`, `dra/`, `kueue/`.

## Repository layout

```
ibmc/
  openshift-h200-provisioning.md  # UPI provisioning guide (Parts A–F) — primary reference
  ibmcloud-h200-env.example       # Env template → copy to ~/.ibmcloud-h200-env
  install-certificates.md         # Let's Encrypt TLS via cert-manager + IBM CIS webhook
  rhoai-3.5-deploy.md             # RHOAI 3.5 deployment guide (prerequisite for mig/poc.md)
  README.md                       # ibmc section index

mig/
  poc.md                          # MIG partitioning research notes (H100, all exercises validated)

dra/
  poc.md                          # DRA — single progressive guide (Stage 1 whole-GPU → Stage 2 gate-independent multi-tenant → Stage 3 MIG/DynamicMIG behind TechPreviewNoUpgrade)

kueue/
  deploy.md                       # Red Hat build of Kueue operator v1.5.1 install + RHOAI wiring (meta-operator delegation, cert-manager prereq)
  poc.md                          # Kueue admission/quota/queueing PoC — Track A (device-plugin) + Track B (whole-GPU DRA) + Track C (DynamicMIG counter-quota)

product-vision/                   # Plain-language concept docs (the "why" behind the three layers)
  MIG-concept.md                  # Concept: MIG hardware isolation — how one H100 serves many tenants
  MIG-product-vision.md           # PM product vision: GPUaaS on MIG alone (SKU tiers, 4 personas incl. Cloud Infrastructure Admin, advantages/constraints)
                                  #   Google Slides deck (v1, Red Hat-styled, maintained in place via the Slides connector — stable link):
                                  #   https://docs.google.com/presentation/d/1pavtlXVjAflnsGCHh9nW5N3KsfApRNyh8CLixf6cBXk/edit
  mig-operational-concept.md      # Concept: MIG end-to-end operations (slice → telemetry → billing)
  DRA-concept.md                  # Concept: DRA per-workload selection, rides on MIG
  DRA-product-vision.md           # PM product vision: GPUaaS on DRA (demand-shaped; GA-today vs when DynamicMIG is GA)
  Kueue-concept.md                # Concept: Kueue entitlement (per-tenant budgets / queue / borrow / fair-share)
  Kueue-product-vision.md         # PM product vision: GPUaaS on Kueue (entitlement over MIG + DRA; GA vs Tech Preview) — v3

archs/                            # Logic architectures (how the prototype maps onto a product/platform)
  gpuaas-mig-logic-architecture.md # GPUaaS-on-MIG delivered inside OSAC — control-plane alignment, pool model, isolation, metering, personas
```

## Current cluster state (as of 2026-12-07)

- **Account**: Ecosystem AI workloads (IBM Cloud 3179756), `ca-tor` / `ca-tor-3`
- **Cluster**: OCP **4.22.22** (K8s 1.36→**1.35.9**), 3 masters (bx2-8x32) + 1 H100 worker (gx3d-160x1792x8h100) — freshly provisioned via UPI 2026-12-04 (`ibmc/openshift-h200-provisioning.md`, targeted with `OCP_CHANNEL=stable-4.22`). All 4 nodes Ready, 0 cluster operators degraded. **The H100 worker `ocp-h200-0` is deleted overnight to stop GPU billing and recreated+rejoined each morning** — day-2 UPI worker add (guide Part C): recreate the VSI with `worker.ign`, approve CSRs, relabel; the control-plane GPU Operator/NFD then auto-reconcile the node (Parts D/E not re-run). Last cycle: deleted 2026-12-06 night, recreated+rejoined **2026-12-07** (new VSI id, node Ready in ~3 min, `nvidia.com/gpu: 8` back in ~7 min, CUDA vectoradd `Test PASSED`). The IBM Cloud instance id changes each cycle (persisted to `H200_0_ID` via `sed`); masters/`ocp-cis`/`ocp-cos`/`~/ocp-h200-install` are left running.
- **GPU**: 8 × H100 80GB HBM3, GPU Operator v26.7.3, **default driver 595.91.07 — no pin** (the OCP 5.0/RHCOS 10 driver-crash gotcha does not apply here; 4.22 ships RHCOS 9 and the default driver loads cleanly). CUDA vectoradd smoke test passed (under ClusterPolicy at install).
- **GPU stack mode**: **DRA + DynamicMIG (`GPUCluster gpu-cluster` + `NVIDIADriver gpu-driver`) as of 2026-12-07** — left in this mode after Kueue Track C. Inventory = **9 `gpu.nvidia.com` ResourceSlices** (1 header with 0 devices + per-chip `sharedCounters`, + 8 chips × 26 partitionable devices); `nvidia.com/gpu` is **gone** (DRA mode). Kueue operator config carries a **`gpu-memory` counter-based `deviceClassMappings`** (`sources: Counter`, `memory` counter over `gpu.nvidia.com`+`mig.nvidia.com`). **History:** device-plugin `ClusterPolicy` was the baseline through Track A (reverted to it 2026-12-06); migrated to whole-GPU DRA for Track B (2026-12-07); flipped `DynamicMIG: true` for Track C (2026-12-07) and left on. **To return to the device-plugin baseline** (`nvidia.com/gpu: 8`, GFD label): `dra/poc.md` §12 Full Cleanup (delete `GPUCluster`/`NVIDIADriver`, re-apply `ClusterPolicy gpu-cluster-policy`), and remove the Kueue `resources` mapping. MIG placements are published **under the `gpu.nvidia.com` driver** (tagged `type=='mig'`), **not** a separate `mig.nvidia.com` driver. The `TechPreviewNoUpgrade` gate is **permanent regardless of GPU mode**. **NB:** the morning node recreate (Part C) auto-reconciles whatever GPU CR is present — in DRA mode that is `GPUCluster`, not `ClusterPolicy`.
- **Stack**: NFD + NVIDIA GPU Operator + **cert-manager** (TLS) + **RHOAI 3.5.4** (`default-dsc` Ready) + **Red Hat build of Kueue operator v1.5.1** (`openshift-kueue-operator`, config CR `Available`, RHOAI DSC `kueue=Unmanaged` → `KueueReady=True`, `preemptionPolicy: Classical`). RHCL, COO, OTel **not** deployed yet.
- **TLS**: Let's Encrypt certs active on the router (`api` + `*.apps`) via cert-manager v1.20 (`stable-v1.20`) + IBM CIS DNS-01 webhook (`ibmc/install-certificates.md`), installed 2026-12-04. `router-certs` valid through 2027-03-04, auto-renews ~30d before expiry. Challenge self-validated with the CNAMEs intact (Steps 5 + 7b–7d skipped on 4.22). The `api:6443` kube-apiserver keeps its OpenShift-managed cert.
- **FeatureSet**: **`TechPreviewNoUpgrade` SET (2026-12-06, IRREVERSIBLE)** — enables `DRAPartitionableDevices`→DynamicMIG. **Active now** (cluster is in DynamicMIG DRA mode as of 2026-12-07); it is inert only when the GPU stack is device-plugin or whole-GPU DRA. The cluster can no longer be upgraded; changing OCP version now means a full rebuild.
- **Preserved shared resources**: `ocp-cis` (DNS) and `ocp-cos` (object storage) service instances; `~/.ibmcloud-h200-env` holds the API key and all current resource IDs (persisted via `sed`).
- **MIG / DRA PoCs**: validated on **prior, now-deleted** clusters (whole-GPU on OCP 4.21; DynamicMIG + the Phase-2 multi-tenant matrix + carve/destroy continuity on OCP 4.22). `dra/poc.md` was merged (2026-12-04) into ONE progressive guide for THIS cluster (`dra/phase2.md` folded in and deleted): **Stage 1 (whole-GPU DRA) validated here 2026-12-06** (GPUCluster/NvidiaDriver, `gpu.nvidia.com` slice — since reverted to device-plugin); **Stage 2 (gate-independent sharing/quota/multi-GPU) validated live 2026-12-06** (A1 time-slicing, A2 MPS, B1 quota, B2 admin-access, B3 no-preemption, C1/C2/C3 multi-GPU); **Stage 3 (MIG/DynamicMIG) crossed 2026-12-06** — gate set, DynamicMIG on, 8×26 partitionable devices present under `gpu.nvidia.com`; **MIG exercises validated live here 2026-12-06: 1g.10gb I0 Sandbox, C4 co-location (parentUUID), B5 carve/destroy continuity (incumbent untouched, 1.01 s max heartbeat gap, ~3 s carve), §8 counter model + whole-GPU⊥MIG negative**. **Kueue POC** (`kueue/poc.md`, Track A device-plugin + Track B DRA + **Track C DynamicMIG**; `phase2.md` folded in and deleted) validated live with Kueue operator v1.5.1 — **Track A** A1–A8 (admit/queue/drain/priority/cohort-borrow/reclaim/fair-share, 2026-12-06), **Track B** whole-GPU DRA-claim quota (2026-12-07), **Track C** (2026-12-07) counter-based `gpu-memory` quota over DynamicMIG: a `1g.10gb` slice bills 9984Mi vs a whole H100 81152Mi against one memory budget; admit/queue/drain validated. **Track C caveat:** the Kueue config CR shows `Degraded=True (MissingDependencies: DRAPartitionableDevices)` despite the gate being enabled and charging working — a cosmetic operator self-check false-negative on OCP's bundled gate (`Available=True`, CQ `Active`, charging correct). Cluster left in **DynamicMIG DRA** mode. `mig/poc.md` not yet re-run here.

## Key facts

- **API key**: Account-scoped — create from within Ecosystem AI workloads account in browser
- **Env file**: `~/.ibmcloud-h200-env` (never committed). Always start from `ibmcloud-h200-env.example`
- **Login**: `source ~/.ibmcloud-h200-env && ibmcloud_login` in every new terminal
- **GPU profile**: `gx3d-160x1792x8h100` (H100; H200 available in ca-tor-3 but H100 chosen)
- **Base domain**: `ibmc.kni.syseng.devcluster.openshift.com` (CIS instance `ocp-cis`)

## Documentation style (all docs)

Applies to every doc in this repo, new or edited:

- **Owner's voice, owner's accountability.** Docs are written on the repo owner's behalf and must read as
  the owner's own writing. Claude drafts and maintains them, but final accountability for the content is
  the owner's — never frame a doc as an assistant's or agent's deliverable.
- **No meta framing of the author or tool.** Don't open with lines like "A product-manager's view of…",
  "As an AI…", or "Here's a doc that…". Start with the substance. Thinking like a PM/engineer is fine;
  saying so in the doc is not.
- **No decorative status emojis.** Don't use ✅ / ❌ / 🟢 ticks in tables or prose. State status in plain
  words (GA, Tech Preview, Not GA, Yes / No).
- **Plain, factual tone.** Avoid chatty or assistant-ish phrasing ("Good news", "the headline", "honest
  limits", "let me", "I'll"). State facts directly.

## Gotchas (provisioning)

- **Wrong account after SSO login**: `ibmcloud login --sso` defaults to Markets-Segments. Fix: create API key from within the target account in browser — the key is account-scoped.
- **Stale IBMCLOUD_REGION in shell**: `${IBMCLOUD_REGION:-ca-tor}` only falls back when unset. `unset IBMCLOUD_REGION` before login if `~/.zshrc` sources an old env file.
- **SSH keys are region-scoped**: Upload a new key per region (`ibmcloud is key-create`).
- **Presigned URLs expire in 4h**: Regenerate `bootstrap-shim.ign` before B8 if B3 was done earlier.
- **H100 hardware init takes 60-90 min**: Serial console is blank during this period — normal.
- **`COS_IGN_BUCKET`/`COS_IMAGE_BUCKET` missing**: Env file must be started from the example or sed silently fails in B3/B5.
- **OCP 5.0 / RHCOS 10 GPU driver crash**: GPU Operator's default driver `595.91.07` (built 2026-08-17) CrashLoopBackOffs on RHEL 10 — its start script `modprobe`s the now-builtin `i2c_core` under `set -e`, so `nvidia-driver-ctr` dies before `nvidia.ko` loads (DTK build itself succeeds). Pin a post-2026-10-30 driver (`595.112.07`) via `driver.version` in ClusterPolicy; if the roll wedges behind the old pod, `oc delete pod -n nvidia-gpu-operator -l app.kubernetes.io/component=nvidia-driver`. See guide Part D2.

## Gotchas (MIG)

- **ConfigMap propagation delay (30-60s)**: After updating a MIG ConfigMap, restart the MIG Manager pod before changing the node label — otherwise MIG Manager reads stale content and fails with `mig-config not present`.
- **State label trick**: Delete `nvidia.com/mig.config.state` before changing the config label to avoid stale `success` signals in wait loops.
- **Custom ConfigMap must include all profiles**: Every profile used as a node label must exist in the active ConfigMap — including `all-disabled` for toggle cycles.
- **ClusterPolicy switch first**: Always switch `migManager.config.name` in ClusterPolicy before changing the node label.
- **RHOAI HardwareProfile**: Use `infrastructure.opendatahub.io/v1` (not v1alpha1 — rejected). `spec.scheduling.type: Node` is required. `AcceleratorProfile` CRD removed in RHOAI 3.5.

## Gotchas (DRA)

- **TechPreviewNoUpgrade is permanent**: Once set, it cannot be changed back and blocks minor/major version upgrades (it is what pinned the prior cluster at 4.22, forcing a rebuild to reach 5.0). Apply only on a cluster intended for tech preview work — the fresh 5.0 cluster deliberately does NOT set it.
- **ClusterPolicy and GPUCluster are mutually exclusive**: Cannot coexist. Delete ClusterPolicy before applying GPUCluster. The switch is effectively one-way (both CRs are irreversible once created).
- **NvidiaDriver uses OCP DTK — no NGC credentials needed**: The `NvidiaDriver` CR builds the kernel driver in-cluster from `quay.io/openshift-release-dev` (included in OCP pull secret). Do NOT use `nvcr.io/nvidia/driver-rhel9` — that requires NGC credentials.
- **DynamicMIG required for all MIG+DRA**: MIG placements only appear when `featureGates.DynamicMIG: true` (and `TechPreviewNoUpgrade` for `DRAPartitionableDevices`). Without it, only whole-GPU devices appear. **Observed 2026-12-06 on THIS driver (DRA v0.5.1 / GPU Operator v26.7.3): the MIG placements are published INSIDE the `gpu.nvidia.com` ResourceSlices — 26 devices/chip (whole GPU + all placements + consumesCounters) — NOT under a separate `mig.nvidia.com` driver.** So `dra/poc.md` Stage-3 verification that filters `select(.spec.driver=="mig.nvidia.com")` returns nothing here; filter `gpu.nvidia.com` and count 26/chip instead (per §8). (Prior-cluster notes assuming a `mig.nvidia.com` driver reflect a different driver build.)
- **CEL syntax in K8s 1.35 (OCP 4.22) is domain-keyed**: MIG profile selectors use `device.attributes['gpu.nvidia.com'].profile == '1g.10gb'` (NOT `device.attributes["profile"].string`). The old flat-key syntax fails with "no such key" at runtime.
- **`has()` guard required for profile**: Whole-GPU devices in the same ResourceSlice have no `.profile` attribute. Without `has(device.attributes['gpu.nvidia.com'].profile)`, CEL panics when evaluated against whole-GPU devices.
- **Restart GPU Operator controller after ClusterPolicy → GPUCluster switch**: If the operator errors "cannot find RESTMapping for GPUCluster", delete the gpu-operator pod to force a REST mapping reload.
- **Always extract GPUCluster/NvidiaDriver CR from CSV `alm-examples`**: Do not hand-write the spec — image digests will be wrong. Use `oc get csv ... -o jsonpath='{.metadata.annotations.alm-examples}' | jq 'map(select(.kind=="GPUCluster"))[0]'`.
- **MIG Manager `ERROR_IN_USE`**: If MIG Manager fails reconfiguring with `ERROR_IN_USE`, a previous DynamicMIG session left compute instances attached. Clear the node label to stop MIG Manager, then use GPUCluster + DynamicMIG to let the DRA driver manage geometry instead.
