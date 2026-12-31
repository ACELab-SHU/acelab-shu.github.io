---
title: "Move compute to the data, from edge to data center"
subtitle: "Ultra-Low-Power Multimodal Sensing NPU · Kuiloong × KXP (KV Extension Processor)"
summary: "Move compute to the data: Kuiloong mW-class semantic gating at the edge × KXP near-memory Decode Attention at data-center scale — cross-link traffic down by roughly 3,000–4,000×."
date: 2026-09-20
type: research-report
url: /reports/npu/en/
seo:
  title: "Ultra-Low-Power Sensing NPU × KXP | {brand}"
next:
  text: "Companion report: NeuroBaseband fusion baseband"
  url: /reports/neurobaseband/en/
---

Two ends of one near-memory computing philosophy: at the edge, Kuiloong performs multimodal semantic gating at mW-class power — visual confirmation, voice wake-up, event-stream triggering — deciding whether the host system should wake at all; in the data center, KXP moves Decode Attention next to the DDR where KV lives, leaving GPUs to weight-dense compute, so long-context capacity and bandwidth are no longer hostage to expensive HBM.

{{% part label=`Key finding` title=`One philosophy, two scales` lead=`"Move compute to the data" is a power-gating problem at the edge and a memory-wall problem in the data center — both rest on the same near-memory computing foundation.` %}}

At the edge, Kuiloong decides at mW-class power whether the host system deserves to wake: raw data never leaves the device, the NPU emits only labels, confidence and state, and the host wakes only after confirmation. In the data center, KXP moves Decode Attention next to the DDR where KV lives, cutting per-token cross-link traffic from ≈10 GiB to ≈2–3 MiB. Moving compute to the data — that is the shared foundation logic at both ends.

Cut wasteful system wake-ups with low-power semantic gating; unlock long-context capacity and bandwidth with KV near-memory computing. The electricity bill of edge "always-on" and the HBM capacity wall in the data center are the same problem: moving data costs more than computing it. Move compute next to the data, and both ends escape the data-movement tax.

<p class="ace-source">ACELab · Shenyi Technology, team deck · 2026-09</p>

{{% /part %}}

{{% part label=`Sensing NPU` title=`Kuiloong: between coarse triggers and heavy inference` lead=`Coarse sensor trigger, NPU semantic confirmation, host takeover on demand — multi-level power gating means "always-on" no longer implies an always-on electricity bill.` %}}

Kuiloong is positioned as a multimodal semantic-gating co-processor: visual confirmation, voice wake-up and event-stream triggering decide at low power whether the host system is worth waking. Architecturally it pairs a RISC-V control core with multi-dimensional compute and shared near-memory: scalar units, 1D vector cores and a 2D matrix/convolution array all access shared near-memory, eliminating DMA and data copies — one software stack, no dual-stack synchronization; anything ONNX can express, the toolchain can map.

### Three-level power gating: µW coarse trigger → mW semantic confirm → on-demand main system

| Level | Device | Power | Role |
| --- | --- | --- | --- |
| 1 · Coarse trigger | PIR / Mic / IMU | µW – 100s µW | Ultra-low-power check for motion / sound / vibration. |
| 2 · Semantic confirm | Kuiloong Always-on NPU | mW-level | Recognizes person / pet / vehicle / package, filters shadows and lighting, detects keywords. |
| 3 · On-demand takeover | Main SoC / radio | 100s mW – W | Recording, HD recognition and wireless transfer start only after confirmation. |

ACELab-NPU brief (K5) · 2026

| Metric | Value | Notes |
| --- | --- | --- |
| area efficiency (GF 40nm) | **150 GOPS/mm²** | GF 40nm basis, integrated into smart-appliance control chips; mW-class average power with sleep/standby support. |
| Average power · sleep / standby | **mW-class** | The ultra-low-power NPU IP has entered integration verification inside a leading smart-home vendor's control chips — 'to be integrated' denotes a customer-adoption stage, not mass production. |
| Pruning & quantization · end-to-end compile & deploy | **INT8 / INT4** | Front-end import of ONNX/TFLite/PTH → pruning & PTQ → operator fusion and memory planning → dual-side validation on simulator and hardware. Customer data loop + model library + OTA form the production moat. |
| Host wake-up reduction target (co-creation) | **5–10×** | Customer co-creation phase (6–12 months) target: build a false-alarm test set, validate on customer-scenario data, cut main-SoC wake-ups 5–10×. A roadmap target, not a measured figure. |

ACELab-NPU brief · 2026 (K5)

**Boundary of industrial validation.** Kuiloong NPU IP is currently in integration verification with a leading smart-home vendor's control chips, and together with Xinyi Information Technology the team has applied for a Shanghai Science and Technology Commission key R&D program on RISC-V intelligent IoT SoCs — "customer adoption" does not equal mass production; that is this page's uniform wording for the progress.

{{% /part %}}

{{% part label=`KV Extension Processor` title=`KXP: move Decode Attention next to the KV data` lead=`The bottleneck of LLM decode has shifted from compute to memory — KXP sits between the GPU and high-capacity DDR, dedicated to context storage, management and near-memory Decode Attention.` %}}

Long-context pressure follows one simple growth law: KV Cache inflates linearly with concurrency and context length. For a 70B-class GQA model at BF16, a single 1M-context request needs about 312 GiB of KV — beyond any single GPU's HBM. Yet weights, KV and workspace all compete for the same indivisible HBM: what users actually lack is capacity and bandwidth, but they are forced to buy whole cards, and the surplus compute sinks into cost.

Storage offload alone (KV on DDR, hauled back to the GPU token by token) merely swaps a capacity bottleneck for a link-bandwidth one: at 32K context, each token drags ≈10 GiB of history KV across the link; 50 tokens/s means 500 GiB/s of sustained traffic, with the GPU idling while it waits. KXP's answer is to move compute to the data: finish Attention right next to the DDR where KV lives, and send only results back to the GPU.

{{< bars title=`From hauling all history KV back, to sending only Query & results: 3–4 orders less cross-link traffic` unit=`Cross-link data per token · 70B-class GQA · 32K context · BF16 KV` source=`In-house design estimate · KXP technical proposal (K6) · 2026-07-25` >}}
External DDR + GPU compute | All historical KV hauled back to the GPU every token | 10240 | ≈ 10 GiB / token | 
KXP near-memory compute | Only Query, new K/V and Attention results cross the link | 2.5 | ≈ 2–3 MiB / token | ↓ 3,000–4,000× | *
{{< /bars >}}

### KV semantic memory: the dividing line from generic CXL controllers

Even before any Attention is executed, KXP can solve KV's capacity, fragmentation, migration and isolation problems: paging and address translation, block allocation and reclamation, HBM/DDR/SSD three-tier hot-cold layering, prefix-cache sharing, branch management and deduplication, request-level address spaces and multi-tenant quotas. It understands layers, heads, tokens and requests — sharing and isolation that generic memory cannot offer.

### INT4 quantization: capacity & DDR bandwidth demand both drop to 25%, effective context ×4

| Format | Rel. capacity | Rel. bandwidth | Notes |
| --- | --- | --- | --- |
| BF16 | 100% | 100% |  |
| INT8 | 50% | 50% |  |
| **INT4** | 25% | 25% | Effective context capacity ×4 |

In-house design estimate · KXP technical proposal (K7) · 2026-07-25

**Positioning statement.** KXP is a planned product: generation one offloads only the Decode Attention core (seven of thirteen tasks, all on the context data plane); the six weight-plane tasks stay on the GPU unchanged. The core metrics are effective DDR bandwidth, KV scan capacity per watt and low-latency task submission — TOPS is not the key metric here. The competitive landscape is compiled from public sources [marked as inference].

{{% /part %}}

{{% notes `Method, discipline & sources` %}}

**Evidence grading.** In-house (silicon measurements and customer-adoption data) > industry public > third-party > compiled [marked]. Every key number is date-anchored in the source register.

**Source categories, all dated.** In-house, Industry public, Third-party, Compiled.

**Caliber discipline.** Roadmap targets are stated separately from measured values; "customer adoption" does not equal mass production; KXP is a planned product.

### Measurement basis

- **Cross-link traffic · KXP**: ≈10 GiB → ≈2–3 MiB / token. 70B-class GQA · 32K context · BF16 KV; cross-link complexity drops from O(L·d), growing with context, to a near-constant O(d). (KXP technical briefing · 2026-07-25 (K6))
- Design rule: raw data never leaves; the NPU emits only labels, confidence, simple boxes or state; the main system wakes only after confirmation. (ACELab-NPU brief · team deck p26 (K5) · 2026)
- **KV Cache · 1M context**: ≈ 312 GiB / single request. 70B-class GQA · BF16 measured magnitude; 8K ≈2.5 GiB, 32K ≈10 GiB, 128K ≈40 GiB. Capacity is set by context length, concurrency, layer count and KV dimensions — not proportional to parameter count. (KXP technical briefing p5 · 2026-07-25 (K8))
- KXP does not remove standard Attention's need to read history KV — local DDR still scans it all. (KXP technical proposal p16–p17 · 2026-07-25 (K6))
- Quantization wins twice: capacity falls and bytes hauled per scan fall with it. Hot KV in high precision, cold KV in low; precision chosen per layer, Head or Token Block — no full BF16 intermediate buffer. (KXP technical proposal p14 · 2026-07-25 (K7))

### Source register

- **K5** · In-house · Kuiloong / LPNPU: 150 GOPS/mm² (GF 40nm) area efficiency, mW-level average power, sleep/standby support; the IP is in customer integration (verification) with a leading smart-home chip maker — 'to be integrated' does not mean mass production. Multi-level power gating: coarse trigger µW–100s µW → semantic confirm mW → main system 100s mW–W. (ACELab-NPU brief · team deck p25–p31 · 2026)
- **K6** · In-house · KXP (KV Extension Processor, pre-development): 70B-class GQA · 32K context · BF16 — per-token cross-link traffic drops from ≈10 GiB (external-storage scheme) to ≈2–3 MiB, a ≈3,000–4,000× reduction; only the Decode Attention core is offloaded, model weights stay on the GPU. (ACELab · KXP technical proposal p10–p17 · 2026-07-25)
- **K7** · In-house · KXP KV quantization double win: INT8 → 50% capacity and DDR bandwidth demand, INT4 → 25%, so one DDR carries 4× context; hot KV in high precision, cold KV in low precision, chosen per layer / Head / Token Block. (ACELab · KXP technical proposal p14 · 2026-07-25)
- **K8** · In-house · KV cache measured footprint (70B-class GQA · BF16 · single request): 8K ≈2.5 GiB, 32K ≈10 GiB, 128K ≈40 GiB, 1M ≈312 GiB — beyond any single GPU's HBM. Capacity grows linearly with concurrency and context length. (ACELab · KXP technical proposal p5 · 2026-07-25)
- **K10** · Compiled/inferred · KXP competitive landscape (GPU / CXL controllers / memory modules / DPU / near-memory compute) is compiled from public sources; KXP is a pre-development product; adjacent competition: Marvell Structera A · SK hynix CMM-Ax. This page is not investment or procurement advice. (Public-source compilation [marked as inferred] · per KXP technical proposal p8 · 2026-07-25)

{{% /notes %}}

Data as of 2026-09-20 · KXP is a planned product; this page is not investment or procurement advice
