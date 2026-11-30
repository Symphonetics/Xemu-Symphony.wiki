# Xemu Symphony Documentation Index

Welcome to the documentation hub for **Xemu Symphony** (`release3`), a feature-complete pure-C99 low-level (LLE) and high-level (HLE) implementation of the Original Xbox NVIDIA MCPX Audio Processing Unit (VP, GP, EP, DSP DMA) and Intel ICH AC'97 Audio Codec Interface (ACI).

All technical documents live directly in the `master` branch so they remain version-controlled and never drift from the codebase. Use this page as a map to the full reference archive.

---

## Start Here

| Resource | Audience | What It Covers |
| :--- | :--- | :--- |
| **[README & Quick Start](https://github.com/Synkronicity/Xemu-Symphony/blob/master/README.md)** | Players & Testers | Feature overview, 2:2:2 audio setup table (Headphones 3D, 5.1 AVR, Stereo, Steam Deck HLE), curated non-audio fixes, and build instructions. |
| **[MCPX APU & DSP56362 Architecture and Porting Guide](https://github.com/Synkronicity/Xemu-Symphony/blob/master/docs/MCPX_SYMPHONY_ARCHITECTURE_AND_PORTING.md)** | Emulator Developers | Complete hardware mental model, the seven Xbox silicon gotchas, pure-C99 DSP56362 invariants, and the C/C++ wiring contract for porting Symphony to non-Xemu emulators. |
| **[GitHub Pages Overview](https://synkronicity.github.io/Xemu-Symphony/)** | Everyone | Visual signal-flow diagram, performance ledger, and quick navigation. |
| **[Releases & Binaries](https://github.com/Synkronicity/Xemu-Symphony/releases)** | Players | Stable releases (`release3`), `continuous` hotfixes, and automated `canary-rolling` upstream sync builds (Windows, Linux AppImage, macOS Apple Silicon & Intel). |

---

## DSP56300 & MCPX Reverse-Engineering Corpus

Located in [`/dsp56300-corpus`](https://github.com/Synkronicity/Xemu-Symphony/tree/master/dsp56300-corpus), this archive contains the Motorola hardware manual extracts, register maps, and static disassembly forensics used to build and verify Xemu Symphony:

| File | Topic |
| :--- | :--- |
| [`01_xemu_codebase_arch_and_dspops_function_pointers.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/01_xemu_codebase_arch_and_dspops_function_pointers.md) | Baseline Xemu APU architecture audit and legacy `DSPOps` function-pointer dispatch analysis. |
| [`02_mcpx_apu_memory_map.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/02_mcpx_apu_memory_map.md) | NVIDIA MCPX APU MMIO register map, GP/EP program/data RAM windows, and DMA apertures. |
| [`03_dsp56300_ch04_agu.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/03_dsp56300_ch04_agu.md) | Motorola `DSP56300FM/AD` Ch. 4: 24-bit Address Generation Unit (linear, bit-reverse, modulo, and multiple wrap-around addressing). |
| [`04_dsp56300_ch05_pcu.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/04_dsp56300_ch05_pcu.md) | Motorola `DSP56300FM/AD` Ch. 5: Program Control Unit, `SR`/`OMR`, asymmetric `SSH`/`SSL` hardware stack, and `DO FOREVER` (`SR[FV]`). |
| [`05_dsp56367_ch06_core_and_vectors.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/05_dsp56367_ch06_core_and_vectors.md) | Motorola `DSP56367UM` Ch. 6: Shared Symphony core configuration, memory map switching, and interrupt vector layout. |
| [`06_dsp56367_ch08_hdi08.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/06_dsp56367_ch08_hdi08.md) | Motorola `DSP56367UM` Ch. 8: Host Interface (HDI08) registers (`$FFFFC0-$FFFFC9`). |
| [`07_opcode_dispatch_and_execution.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/07_opcode_dispatch_and_execution.md) | Motorola DSP56362 opcode decoding, parallel move execution, and interpreter dispatch rules. |
| [`08_dolby_ep_prom_forensics.md`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/08_dolby_ep_prom_forensics.md) | Full 7,264-word static disassembly and 5-pass simulation profile of the retail `dolby_ep.bin` overlay micro-OS that enabled the clean-room 584-word `symphony_ep_rom.h`. |
| [`trace_ep_rom.c`](https://github.com/Synkronicity/Xemu-Symphony/blob/master/dsp56300-corpus/trace_ep_rom.c) | Standalone deterministic EP ROM disassembler and execution tracer harness. |

---

## Governance, Methodology & External Preservation

* **[AI Disclosure & Engineering Methodology (`AI_DISCLOSURE_LOG.md`)](https://github.com/Synkronicity/Xemu-Symphony/blob/master/AI_DISCLOSURE_LOG.md):** Detailed account of the human reverse engineering, Motorola manual archaeology, sandboxed C99 workflow, and retail hardware verification behind Symphony.
* **[Architectural Invariants & Agent Directives (`AGENTS.md`)](https://github.com/Synkronicity/Xemu-Symphony/blob/master/AGENTS.md):** Hard silicon rules, memory invariants, and pre-flight verification checklists for human contributors and AI tooling.
* **[Contribution Guidelines (`CONTRIBUTING.md`)](https://github.com/Synkronicity/Xemu-Symphony/blob/master/CONTRIBUTING.md):** Build standards, commit format, and dual-licensing policy (GPLv2 core; MIT / GPL-2.0-or-later standalone clean-room audio headers).
* **[Copilot / IDE Guidelines (`.github/copilot-instructions.md`)](https://github.com/Synkronicity/Xemu-Symphony/blob/master/.github/copilot-instructions.md):** Condensed `release3` invariant summary for GitHub Copilot and VS Code.
* **[Internet Archive: Retail EP Microcode & Early Bring-Up Archive](https://archive.org/details/dolby_ep):** Preservation archive of the retail `dolby_ep.bin` microcode (for opt-in 2001 AC-3 encoding research), `bench_ep.exe`, `ep_harness.exe`, and Motorola manual extracts.