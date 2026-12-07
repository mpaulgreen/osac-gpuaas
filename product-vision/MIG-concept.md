# MIG concept — how one H100 node serves many tenants

A ground-up explanation of the GPU hardware behind the GPUaaS prototype: what the
`gx3d-160x1792x8h100` node is, what MIG (Multi-Instance GPU) does to each H100, how the
two kinds of memory cooperate, and how slicing turns one expensive card into several
cheap, hardware-isolated tenants.

> **One line:** MIG partitions each 80 GB H100 into up to 7 hardware-fenced slices, so a single
> 8-GPU node can host anywhere from 8 large tenants to 56 small ones — each slice isolated by the
> GPU silicon itself, not by software.

---

## 1. The node — decoding `gx3d-160x1792x8h100`

IBM Cloud VPC instance profiles follow the pattern `<family>-<vCPUs>x<RAM-GiB>x<GPUs>`:

| Fragment | Meaning |
|---|---|
| `gx3d` | Profile family: `g` = GPU, `x3` = 3rd generation, `d` = **dedicated / bare-metal** variant (a full 8-GPU SXM node with NVLink/NVSwitch, not a sliced virtual-GPU profile) |
| `160` | **160 vCPUs** on the host |
| `1792` | **1792 GiB** of system RAM (~1.75 TB) |
| `8h100` | **8 × NVIDIA H100** GPU cards attached |

So the name alone describes the whole physical worker: one bare-metal node with 160 vCPU,
1792 GiB RAM, and 8 H100s in a single NVLink domain. Each card is an **H100 80GB HBM3** —
80 GB of on-card High-Bandwidth Memory (gen 3) at ~3.35 TB/s, 8 × 80 = **640 GB of GPU
memory** across the node.

> Two memories, never conflated: `1792 GiB` is host (CPU) system RAM; `80 GB HBM3` is each
> GPU's private memory (the number `nvidia-smi` reports). See §5.

---

## 2. What MIG is

**MIG (Multi-Instance GPU)** is an NVIDIA hardware feature on A100 and H100 that physically
partitions one GPU into **up to 7 isolated slices**. Each slice gets its own fraction of the
card's compute (SMs), its own slice of the 80 GB memory, and its own memory-bandwidth path.
The partition is enforced in silicon — a slice cannot see or starve another slice on the same
card.

A slice is named `<compute>g.<memory>gb`, e.g. `1g.10gb` = 1/7 of compute + 10 GB, `7g.80gb` =
the whole card as one instance. (Profiles table in §6.)

---

## 3. Picture — MIG slicing across the 8-H100 node

The same 8 cards can be partitioned differently per card. A realistic mixed layout: cards 1–4
carved into 1, 2, 3 and 7 tenant slices; cards 5–8 left whole for training.

```mermaid
flowchart TB
  subgraph NODE["gx3d-160x1792x8h100 : one node, 8 x H100, 640 GB GPU memory"]
    direction LR
    subgraph C1["Card 1 - 1 tenant"]
      C1A["7g.80gb<br/>full card"]
    end
    subgraph C2["Card 2 - 2 tenants"]
      C2A["4g.40gb"]
      C2B["3g.40gb"]
    end
    subgraph C3["Card 3 - 3 tenants"]
      C3A["3g.40gb"]
      C3B["2g.20gb"]
      C3C["2g.20gb"]
    end
    subgraph C4["Card 4 - 7 tenants"]
      C4A["1g.10gb x7"]
    end
  end
  subgraph TRAIN["Cards 5-8 - whole GPU, training (no MIG)"]
    direction LR
    T5["Card 5<br/>80 GB full"]
    T6["Card 6<br/>80 GB full"]
    T7["Card 7<br/>80 GB full"]
    T8["Card 8<br/>80 GB full"]
  end

  classDef mig fill:#e1f5ee,stroke:#0f6e56,color:#04342c;
  classDef train fill:#eeedfe,stroke:#534ab7,color:#26215c;
  class C1A,C2A,C2B,C3A,C3B,C3C,C4A mig;
  class T5,T6,T7,T8 train;
```

Reading the layout:

- **Card 1 — `7g.80gb`**: no real partition, the whole card sold as one large tenant.
- **Card 2 — `4g.40gb + 3g.40gb`**: two medium tenants; together they use 7/7 of compute and
  both halves of memory.
- **Card 3 — `3g.40gb + 2g.20gb + 2g.20gb`**: three tenants of mixed size.
- **Card 4 — `1g.10gb × 7`**: seven small tenants on one physical card.
- **Cards 5–8**: left un-partitioned so large training jobs (which need a full card, or several)
  can use them.

Note that `3g.40gb` and `4g.40gb` both give 40 GB but differ in compute — MIG scales memory and
SM count semi-independently, which is why Card 2 can pack `4g.40gb + 3g.40gb`.

---

## 4. Why this matters — hardware isolation for tenancy

> **Concern:** if two tenants share one vLLM process, their KV-cache / prefix-cache data could
> leak between requests.
>
> **Solution:** with MIG, each tenant's inference service runs on its own hardware-isolated GPU
> slice. Tenant A's MIG instance **literally cannot access** Tenant B's GPU memory — the fence is
> enforced by the GPU hardware (memory controller + SM partitioning), not by software.

That hardware guarantee is the whole point: tenants never share an address space or a process, so
there is nothing to leak across. This is the "isolation" dimension of GPUaaS.

---

## 5. Picture — system RAM and GPU memory working together

`1792 GB` (host) and `640 GB` (GPU) are two separate pools that never merge. Weights make a
one-way trip disk → RAM → GPU; once inference starts, the hot path never leaves the GPU.

```mermaid
flowchart LR
  DISK[("Model files<br/>on disk")]
  subgraph HOST["System RAM : 1792 GB (host / CPU memory)"]
    direction TB
    OS["OS + Kubernetes"]
    VLLM["vLLM process"]
    FILES["Model files cached (disk to RAM)"]
    BATCH["Request batching + queue"]
    TOK["Tokenizer"]
  end
  subgraph GPU["GPU memory : 8 x 80 GB = 640 GB"]
    direction TB
    G1["Card 1 - 80 GB : weights + KV-cache"]
    G2["Card 2 - 80 GB : weights + KV-cache"]
    GD["..."]
    G8["Card 8 - 80 GB : weights + KV-cache"]
  end
  DISK -->|"1 - load"| HOST
  HOST -->|"2 - vLLM copies weights"| GPU

  classDef host fill:#e6f1fb,stroke:#185fa5,color:#042c53;
  classDef gpu fill:#faece7,stroke:#993c1d,color:#4a1b0c;
  class OS,VLLM,FILES,BATCH,TOK host;
  class G1,G2,GD,G8 gpu;
```

| | System RAM (1792 GB) | GPU memory (8 × 80 GB) |
|---|---|---|
| **Attached to** | the 160 vCPUs (CPU/host) | each H100 card, privately |
| **Type** | ordinary DDR system memory | HBM3, ~3.35 TB/s on-card |
| **Holds** | OS, Kubernetes, vLLM process, model files cached from disk, request queue, tokenizer | model weights, KV-cache, activations — the compute hot path |
| **Shared?** | one host pool | each card's 80 GB is private; cards do **not** share |
| **Shown by** | `free`, cgroup limits | `nvidia-smi` |

Flow:

1. Model weights load from disk into **system RAM** first.
2. vLLM copies them into **GPU memory**, where the actual computation happens.
3. During inference the **KV-cache** (per-request state) lives in **GPU memory**.
4. Request queuing, tokenization and batching stay in **system RAM**.

> **Why big models need multiple cards:** Llama-70B at FP16 ≈ **140 GB** of weights alone — more
> than one 80 GB card holds, so it must shard across 2+ cards and therefore cannot live on a small
> MIG slice. MIG slices are for *small* tenants; large models take whole cards (cards 5–8 above).

---

## 6. H100 MIG profiles

| Profile | Compute | GPU memory | Tenant tier / use case |
|---|---|---|---|
| `1g.10gb` | 1/7 | 10 GB | small — dev/test, tiny models |
| `2g.20gb` | 2/7 | 20 GB | medium inference |
| `3g.40gb` | 3/7 | 40 GB | larger models |
| `4g.40gb` | 4/7 | 40 GB | high-compute models (same memory as 3g, more SMs) |
| `7g.80gb` | full (7/7) | 80 GB | whole card, no partition |

---

## 7. Capacity math — the density/isolation lever

From the same 8 physical cards, MIG lets you trade density against isolation grain:

| Packing | Instances on the node | Serves |
|---|---|---|
| All cards `1g.10gb` | 8 × 7 = **56 slices** | 56 small-tier tenants (cheapest) |
| All cards `4g.40gb + 3g.40gb` | 8 × 2 = **16 slices** | 16 medium-tier tenants |
| No MIG | **8 whole GPUs** | 8 large-tier tenants (or fewer multi-GPU jobs) |
| Mixed (§3 layout) | 1 + 2 + 3 + 7 slices + 4 whole = **13 slices + 4 cards** | a realistic tiered fleet |

Each MIG instance runs its own isolated vLLM / inference service for one tenant.

---

## 8. The cost-tier model

This is the **"cost tier"** approach: instead of giving every tenant a full GPU (expensive), you
give them a MIG slice (economical) with hardware-level isolation (secure).

- A **small-tier** tenant gets `1g.10gb`.
- A **medium-tier** tenant gets `2g.20gb` or `3g.40gb`.
- A **large-tier** tenant gets `7g.80gb` (a full card) — or multiple whole cards for training.

Same silicon, sold at different price/isolation tiers, with the GPU hardware guaranteeing one
tenant can never touch another's memory. Sizing those slices into tenant tiers is the core of the
MIG proof-out for the GPUaaS prototype.
