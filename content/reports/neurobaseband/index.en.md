---
title: "Turning baseband from fixed hardware into a programmable dataflow"
subtitle: "NeuroBaseband · Energy-Efficient RISC-V Fusion Baseband for 6G AI-RAN"
summary: "NeuroBaseband: a dataflow-pulled RISC-V domain-specific architecture for wireless baseband. Silicon-proven with Venus v2 at 40nm, 33.4× FFT energy efficiency over general-purpose platforms."
date: 2026-09-20
type: research-report
url: /reports/neurobaseband/en/
seo:
  title: "NeuroBaseband Energy-Efficient RISC-V Fusion Baseband | {brand}"
next:
  text: "Companion report: Sensing NPU × KXP"
  url: /reports/npu/en/
---

Legacy baseband, O-CU/O-DU disaggregation and AI-RAN all hit the same structural bottlenecks: data-movement overhead, weak determinism, fragmented stacks and power pressure. NeuroBaseband is pulled by the dataflow and periodicity of wireless baseband, co-designed from instruction set to system — silicon-proven with the Venus v2 40nm chip, compressing the GPP-to-ASIC efficiency gap from 10³× to about 10×.

{{% part label=`Key finding` title=`Software flexibility, near-ASIC efficiency` lead=`High-efficiency RISC-V fusion computing wins real deployment efficiency through low idle power and system-level scheduling — compressing the 10³× GPP-to-ASIC efficiency gap to about 10×.` %}}

Baseband efficiency comparisons have long ignored one fact: peak throughput is not deployment efficiency. Venus v2 reaches **256 MSps/W** on FFT (28nm-normalized), **33.4×** the Xeon 6434. More decisive is the 0.027W idle power — under light load, idle power dominates average energy, and that is what real deployments pay for.

{{< bars title=`FFT efficiency: Venus v2 at 33.4× general-purpose platforms` unit=`28nm-normalized efficiency · MSps/W` source=`In-house · Venus v2 measured & normalized (K1) · 2026-09` >}}
Xeon 6434 | General CPU · 2.9 GHz · Intel 7 | 7.7 | 7.7 MSps/W | 1×
ARM A76 | ARM server core | 9.7 | 9.7 MSps/W | 1.26×
RTX 2080Ti | General GPU | 8.6 | 8.6 MSps/W | 1.12×
Venus v2 | ACELab · RISC-V fusion baseband | 256 | 256.0 MSps/W | 33.4× | *
{{< /bars >}}

Fusion baseband compresses the GPP↔ASIC efficiency gap to roughly 7–10× while keeping RISC-V open programmability. The efficiency inflection shows up on real load curves, not on peak benchmarks.

<p class="ace-source">ACELab · Deep Transcend, team deck · 2026-09</p>

{{% /part %}}

{{% part label=`Architecture thread` title=`Four research threads, one cross-layer throughline` lead=`Pulled by the dataflow and periodicity of wireless baseband — domain-specific co-design from instruction set to system, while keeping RISC-V open programmability.` %}}

The vector unit decides operator efficiency, dataflow scheduling decides system real-timeliness, the domain toolchain decides ecosystem usability, and the low-power SoC decides deployed energy. The four are not parallel modules but projections of one dataflow throughline at different abstraction levels.

{{% topic title=`Vector unit` en=`Arbitrary register grouping · RVV+` %}}
Arbitrary register grouping matches vector length to the real length of wireless operators.

Beyond RVV's fixed power-of-two grouping: 64-bit extension encoding and conflict detection handle register overlap and read-write hazards; an element-exchange engine covers cross-lane shuffle and gather/scatter; complex/fixed-point divide and saturating ops run on extensible datapaths. Target operators: FFT · channel estimation · coding · linear algebra.
{{% /topic %}}

{{% topic title=`Dataflow scheduling` en=`Hierarchical dataflow scheduling` %}}
Software handles global low frequency; hardware handles local high frequency — scalability meets real-time.

A task–thread–cluster three-level model: DAGs explicitly map baseband modules, hierarchical memory reinforces locality, and a pack-and-ship mechanism coordinates DMA/CSR/interrupt deployment and recycling. A hardware scheduler watches dependencies and output state to fire tasks fast, guaranteeing throughput and hard real-time.
{{% /topic %}}

{{% topic title=`Toolchain` en=`DSL → LLVM → RISC-V · same-source` %}}
One source of code runs through task description, compilation and hardware deployment.

A domain language describes task graphs and dependencies; LLVM performs instruction splitting/merging and arbitrarily-grouped register allocation, emitting RISC-V assembly mapped onto extensible datapaths. The same source supports simulation, evaluation and binary deployment — domain semantics survive all the way into the compiler and scheduling backend.
{{% /topic %}}

{{% topic title=`Low-power SoC` en=`Power domains · MBIST` %}}
Four power domains wake stage by stage with load; industrial-grade testability.

Four operating modes — sleep, standby, digital front-end and compute — with an always-on domain for fast wakeup; concurrent multi-mode shares one compute cluster. MBIST and fault coverage deliver industrial testability, paving the road to automotive and base-station deployments.
{{% /topic %}}

{{% /part %}}

{{% part label=`Measured evidence` title=`LDPC decoding: near-x86 throughput at one to two orders less energy` %}}

Venus normalized throughput is about 89% of the Xeon's, at 4.15 nJ/bit/iter — 84.4× lower than ARM A76 and 181.8× lower than GPU 4090. Basis: CS4 · rate 340/1024 · block 25443 · single-core CPU throughput; throughput normalized linearly, energy quadratically, across process nodes.

### LDPC decoding performance (28nm-normalized)

| Platform | Clock | Node | Mbps | nJ/bit/iter |
| --- | --- | --- | --- | --- |
| Xeon 6434 | 2.9 GHz | Intel 7 | 59.4 | 834.9 |
| AMD 9950X | 2.9 GHz | 4 nm | 57.4 | 1914.9 |
| ARM A76 | 2.304 GHz | 8 nm | 15.9 | 350.4 |
| ARM A55 | 1.8 GHz | 8 nm | 3.5 | 401.8 |
| GPU 4090 | 1.515 GHz | 4 nm | 13.2 | 754.6 |
| **Venus v2** | 0.5 GHz | 28 nm | 52.8 | **4.15** |
| ASIC ACC100 (reference floor) | — | 28 nm | — | 0.179 |

In-house · Venus v2 measured (K2) · 2026-09

### Idle power: the underestimated driver of deployment energy

Base stations and edge nodes spend most of their time under light load. Venus v2 idles at 0.027W (single-Tile basis), two orders of magnitude below rivals; at the 99% load threshold total power is Venus ≈4.36W vs ACC100 ≥19.2W, and Venus is more efficient below 2.06 Gbps of throughput demand.

{{< bars title=`Idle power decides deployment energy: Venus 0.027W, two orders below rivals` unit=`Idle power per platform (W)` source=`In-house · Venus v2 measured (K3) · 2026-09` >}}
Venus v2 | Single-Tile measured basis | 0.027 | 0.027 W |  | *
RK3588 | ARM SoC | 2.67 | 2.67 W | 
ACC100 | ASIC reference | 18 | 18.0 W | 
RTX 4090 | GPU | 38.27 | 38.27 W | 
AMD 9950X | Desktop CPU | 46.33 | 46.33 W | 
Xeon 6434 | Server CPU | 68.67 | 68.67 W | 
{{< /bars >}}

{{% /part %}}

{{% part label=`Silicon` title=`Venus v2: from architecture to silicon` %}}

A multi-mode SoC at 40nm, 300MHz, 10 cores and four power domains, peaking at 0.763W. Four operating modes cover sleep, standby, digital front-end and compute, waking stage by stage with load; MBIST and fault coverage deliver industrial-grade testability.

| Metric | Value | Note |
| --- | --- | --- |
| Process node | 40 nm | Backend implementation, silicon-measured |
| Clock | 300 MHz | Sustained real-time processing |
| Die area | 31 mm² | For sensing-communication integration & multi-mode |
| Compute cores | 10 | Compute clusters gated per task |
| Peak power | 0.763 W | Always-on domain keeps fast wakeup |
| Power domains | 4 | Sleep / standby / front-end / compute |

In-house · Venus v2 tape-out measurements (K4) · 2026-09

{{% /part %}}

{{% part label=`Position & ecosystem` title=`An open fusion baseband for 6G AI-RAN` lead=`Open RISC-V ISA + domain extensions + a same-source toolchain turn baseband from a black-box ASIC into evolvable infrastructure.` %}}

NeuroBaseband's open ecosystem lives on the ACE-Echo open platform: architecture documents, toolchain and evaluation environments are open, supporting one continuous path from academic research to customer integration. On track record, top-venue papers and repeated successful tape-outs close the loop of "said → built → measured".

[Visit the ACE-Echo open platform](https://acelab-shu.github.io/ACE-Echo)

| Dimension | Fact | Note |
| --- | --- | --- |
| Top venues | TCAS · TCAD · DAC · DATE | Top conferences & journals in silicon |
| Tape-outs | Multiple · 40nm / 28nm | Complete evidence chain from architecture to silicon |
| Full stack | 4 layers | Processor · system · software · silicon |
| Technical lines | 2 | Fusion baseband · sensing NPU / KV extension |

ACELab team deck p7 (K9) · 2026-09

{{% /part %}}

{{% notes `Method, discipline & sources` %}}

**Evidence grading.** In-house (silicon measurements and customer-integration data) > industry public > third-party > compiled [marked]. Every key figure is date-anchored in the source register.

**Categories, all dated.** In-house, Industry public, Third-party, Compiled/inferred.

**Basis discipline.** Cross-node comparisons always state the normalization (throughput ∝ linewidth, efficiency ∝ linewidth²); roadmap targets are stated separately from measured values.

### Measurement basis

- **FFT efficiency · Venus v2**: 256.0 MSps/W · 33.4×. 28nm normalization: throughput ∝ linewidth, efficiency ∝ linewidth²; vs Xeon 6434 at 7.7 MSps/W. (ACELab Venus v2 measured & normalized · 2026-09 (K1))
- **Reference floor · ASIC ACC100**: 0.179 nJ/bit/iter. A fully dedicated ASIC remains the efficiency floor; Venus trails it by ~23×, with the remaining gap concentrated in cycle count, butterfly parallelism and cross-lane shuffle.
- **Idle power · Venus v2**: 0.027 W. Single-Tile basis; RK3588 2.67W, ACC100 18.0W, RTX 4090 38.27W, AMD 9950X 46.33W, Xeon 6434 68.67W. (ACELab Venus v2 measured · 2026-09 (K3))
- **Idle power decides deployment energy**: Total power at the 99% load threshold: Venus ≈4.36W vs ACC100 ≥19.2W (≈4.4× lower); Venus beats ACC100 below 2.06 Gbps throughput demand.

### Source register

- **K1** · In-house · Venus v2 FFT energy efficiency 256.0 MSps/W (28nm-normalized), 33.4× the Xeon 6434 (7.7 MSps/W); ARM A76 9.7, RTX 2080Ti 8.6 MSps/W. Normalization: throughput ∝ linewidth, efficiency ∝ linewidth². (ACELab · Venus v2 measured & normalized · team deck p21 · 2026-09)
- **K2** · In-house · LDPC decoding (CS4 · rate 340/1024 · block 25443 · single-core CPU throughput; linear throughput / quadratic energy process normalization): Venus v2 52.8 Mbps, 4.15 nJ/bit/iter @0.5GHz 28nm — ~89% of Xeon throughput at 84.4× lower energy than ARM A76 and 181.8× lower than GPU 4090; ASIC ACC100 (0.179) as reference floor. (ACELab · Venus v2 measured · team deck p22 · 2026-09)
- **K3** · In-house · Idle power (lower is better): Venus v2 0.027W (single-Tile basis), RK3588 2.67W, ACC100 18.0W, RTX 4090 38.27W, AMD 9950X 46.33W, Xeon 6434 68.67W. Total power at the 99% load threshold: Venus ≈4.36W vs ACC100 ≥19.2W; Venus is more energy-efficient below 2.06 Gbps throughput demand. (ACELab · Venus v2 measured · team deck p23 · 2026-09)
- **K4** · In-house · Venus v2 SoC: 40nm · 300MHz · 31mm² · 10 cores · 0.763W peak power · 4 power domains (sleep / standby / digital front-end / compute); MBIST and fault coverage for industrial-grade testability. (ACELab · Venus v2 tape-out measurements · team deck p24 · 2026-09)
- **K9** · In-house · Track record: papers at TCAS / TCAD / DAC / DATE and other top venues; multiple successful tape-outs at 40nm / 28nm; full-stack capability across processor · system · software · silicon. (ACELab · team deck p7 · 2026-09)

{{% /notes %}}

Data as of 2026-09-20 · This page is not investment or procurement advice
