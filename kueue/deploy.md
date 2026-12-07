# Deploy the Red Hat build of Kueue on IBM Cloud VPC OpenShift

A step-by-step guide for installing **Kueue** on the `ocp-h200` cluster (OCP 4.22.22 / K8s 1.35.9,
IBM Cloud VPC `ca-tor-3`) and wiring it into Red Hat OpenShift AI (RHOAI) 3.5. This is the prerequisite
for the Kueue multi-tenant GPU-quota research in [`poc.md`](./poc.md) (Track A device-plugin + Track B DRA).

> **TL;DR:** Kueue on OpenShift is delivered by the **standalone Red Hat build of Kueue operator**
> (`kueue-operator`), *not* embedded in RHOAI. RHOAI's `rhods-operator` is a **meta-operator** that
> **delegates** to it: you install the Kueue operator, create its singleton `Kueue/cluster` config CR,
> and set the RHOAI DSC `kueue` component to **`Unmanaged`**. Embedded Kueue was removed in RHOAI 3.0;
> the DSC `Managed` state is rejected at runtime in 3.5/3.6. cert-manager is a hard prerequisite.

---

## Validated on

OCP **4.22.22 / K8s 1.35.9**, `kueue-operator` **v1.5.0** (upstream Kueue, CRDs served at
**`kueue.x-k8s.io/v1beta2`**), RHOAI **3.5.4**, cert-manager **v1.20.1**, 2026-12-01. Device-plugin GPU
mode (`nvidia.com/gpu: 8`, 1×`gx3d-160x1792x8h100`).

## Architecture — who installs what

```
  rhods-operator (RHOAI meta-operator)                 kueue-operator (Red Hat build of Kueue)
  DSC .spec.components.kueue.managementState            ns: openshift-kueue-operator
        │                                                     │ owns CRD kueues.kueue.openshift.io
        │  Unmanaged → checks the external operator            │ deploys the Kueue operand
        │  exists, then creates:                               ▼
        │   • Kueue/cluster config CR (RHBoK)          kueue-controller-manager (the operand)
        │   • RBAC (kueue-batch-admin-role, …)                 │ owns upstream CRDs kueue.x-k8s.io/v1beta2:
        │   • namespace labels                                 ▼ ResourceFlavor, ClusterQueue, LocalQueue,
        ▼                                                        Cohort, WorkloadPriorityClass, Workload, …
  kueues.components.platform.opendatahub.io/default-kueue  (RHOAI's component wrapper, READY)
```

- **Embedded Kueue is gone.** RHOAI 3.0 removed the vendored Kueue; the `rhods-operator` ships **no**
  Kueue manifests/images and instead checks for the external operator (`kueue-operator` in
  `openshift-kueue-operator`, CRD `kueues.kueue.openshift.io`). If you set the DSC component to
  `Managed`, the operator **rejects it at runtime**; `Unmanaged` is the supported "on" state.
- **Two CRs named `kueue`, two API groups** — do not confuse them:
  - `kueue.kueue.openshift.io/v1` kind `Kueue` (name `cluster`) — the **operator config** (frameworks,
    preemption policy, DRA mappings).
  - `kueue.components.platform.opendatahub.io` (name `default-kueue`) — **RHOAI's component wrapper**,
    created when you set the DSC to `Unmanaged`.
  - `kueue.x-k8s.io/v1beta2` — the **workload CRDs** (ResourceFlavor/ClusterQueue/…).
  > **Gotcha:** the bare short name `oc ... kueue` resolves ambiguously once RHOAI is wired (it hits the
  > `components.platform.opendatahub.io` one). Always patch the operator config with the fully-qualified
  > `oc patch kueue.kueue.openshift.io cluster -n openshift-kueue-operator`.

---

## Prerequisites

- OCP **4.19+** (4.22.22 here) with `cluster-admin`.
- **cert-manager Operator for Red Hat OpenShift** installed (the Kueue operator needs it for its
  webhooks). On `ocp-h200` this is already present — see [`../ibmc/install-certificates.md`](../ibmc/install-certificates.md).
- For RHOAI wiring: RHOAI 3.5 installed — see [`../ibmc/rhoai-3.5-deploy.md`](../ibmc/rhoai-3.5-deploy.md).

Session setup (every step):
```bash
source ~/.ibmcloud-h200-env && ibmcloud_login
export KUBECONFIG="$INSTALL_DIR/auth/kubeconfig"
```

---

## Step 1 — Install the Kueue operator

```bash
oc get packagemanifest kueue-operator -n openshift-marketplace -o jsonpath='{.status.defaultChannel}{"\n"}'
# → stable-v1.5  (channels: stable-v1.3 → 1.3.2, stable-v1.4 → 1.4.4, stable-v1.5 → 1.5.0)

oc apply -f - <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-kueue-operator
  labels:
    openshift.io/cluster-monitoring: "true"
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-kueue-operator
  namespace: openshift-kueue-operator
spec:
  upgradeStrategy: Default
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kueue-operator
  namespace: openshift-kueue-operator
spec:
  channel: stable-v1.5
  installPlanApproval: Automatic
  name: kueue-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# Wait for the operator CSV
until oc get csv -n openshift-kueue-operator 2>/dev/null | grep kueue-operator | grep -q Succeeded; do
  echo "  waiting for kueue-operator CSV..."; sleep 10
done
oc get csv -n openshift-kueue-operator | grep kueue-operator   # kueue-operator.v1.5.0  Succeeded
```

> The upstream `kueue.x-k8s.io` CRDs do **not** exist yet — they appear only after the `Kueue/cluster`
> config CR (Step 2) deploys the operand.

## Step 2 — Create the operator config CR (`Kueue/cluster`)

This singleton (name **must be `cluster`**) deploys the Kueue operand and selects the job frameworks
and preemption algorithm.

```bash
oc apply -f - <<'EOF'
apiVersion: kueue.openshift.io/v1
kind: Kueue
metadata:
  name: cluster
  namespace: openshift-kueue-operator
spec:
  managementState: Managed
  config:
    integrations:
      frameworks:
        - BatchJob
        - Pod
        - Deployment
    preemption:
      preemptionPolicy: Classical     # or FairSharing (see poc.md §A8 weighted fair sharing)
EOF

# operand + CRDs come up
until oc get crd clusterqueues.kueue.x-k8s.io >/dev/null 2>&1; do echo "  waiting for CRDs..."; sleep 10; done
oc rollout status deploy/kueue-controller-manager -n openshift-kueue-operator --timeout=180s
oc get kueue.kueue.openshift.io cluster -n openshift-kueue-operator \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {end}{"\n"}'
# Expected: Available=True Progressing=False Degraded=False CertManagerAvailable=True

oc api-resources --api-group=kueue.x-k8s.io | awk '{print $1, $(NF-2)}'   # → v1beta2 for all
```

> **⚠️ Framework dependency gotcha (hit during validation):** enabling a framework whose operator is
> not installed makes the config CR go `Degraded=True (MissingDependencies): Please install the
> following on your cluster: JobSet`. `RayJob`/`RayCluster` need **KubeRay**, `PyTorchJob`/`TrainJob`
> need the **Training Operator**, `JobSet` needs the **JobSet operator**. `BatchJob`, `Pod`, and
> `Deployment` need nothing extra — enable the RHOAI frameworks only once their components are `Managed`
> in the DSC.

## Step 3 — Wire RHOAI (meta-operator delegation)

```bash
oc patch dsc default-dsc --type=merge \
  -p '{"spec":{"components":{"kueue":{"managementState":"Unmanaged"}}}}'

until [ "$(oc get dsc default-dsc -o jsonpath='{.status.conditions[?(@.type=="KueueReady")].status}')" = True ]; do
  echo "  waiting for KueueReady..."; sleep 10
done
oc get kueue.components.platform.opendatahub.io default-kueue   # READY=True
```

The DSC `kueue` component in 3.5/3.6 also exposes `autoCreateQueues` (+ `defaultClusterQueueName` /
`defaultLocalQueueName`). Left at the default `false`, RHOAI creates **no** queues — you manage
ResourceFlavor/ClusterQueue/LocalQueue yourself (GitOps), as in [`poc.md`](./poc.md). Set `true` only if
you want RHOAI to mint a default `default-flavor` + ClusterQueue + LocalQueues.

## Step 4 — Opt namespaces in

Kueue only gates workloads in namespaces carrying the opt-in label:
```bash
oc label namespace <tenant-ns> kueue.openshift.io/managed=true
```

---

## Verification

```bash
oc get csv -n openshift-kueue-operator | grep kueue-operator          # Succeeded (v1.5.0)
oc get kueue.kueue.openshift.io cluster -n openshift-kueue-operator \
  -o jsonpath='{.status.conditions[?(@.type=="Available")].status}'   # True
oc get dsc default-dsc -o jsonpath='{.status.conditions[?(@.type=="KueueReady")].status}'  # True
oc api-resources --api-group=kueue.x-k8s.io | grep clusterqueues      # v1beta2
```

## Uninstall / notes

- Never run **embedded Kueue (`Managed`)** and the operator together — conflicting controllers over the
  same resources. Migrating from a pre-3.0 cluster with legacy `kueue.x-k8s.io/v1alpha1` CRDs
  (`cohorts`, `topologies`) requires deleting those first.
- **Red Hat does not support *shared cohorts* in RHOAI** (the standalone operator still implements them;
  [`poc.md`](./poc.md) §A6–A8 exercises cohorts directly — treat cross-tenant cohorts as a validated
  capability, not an RHOAI-supported configuration).

## References

- [Red Hat build of Kueue — OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ai_workloads/red-hat-build-of-kueue)
- [RHOAI 3.5 — Managing workloads with Kueue](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/managing-workloads-with-kueue)
- [Implement GPU-as-a-Service with Kueue (Red Hat Developer, 2026-06-29)](https://developers.redhat.com/articles/2026/06/29/implement-gpu-as-a-service-kueue)
- [Kueue docs](https://kueue.sigs.k8s.io/docs/) · RHOAI deploy: [`../ibmc/rhoai-3.5-deploy.md`](../ibmc/rhoai-3.5-deploy.md)
