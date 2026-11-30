# 🚀 Open-Source Digital ASIC Design Flow (SkyWater 130nm)

[![PDK](https://img.shields.io/badge/PDK-SkyWater%20130nm%20(sky130A)-0055FF.svg)](https://github.com/google/skywater-pdk)
[![Architecture](https://img.shields.io/badge/Architecture-RISC--V%20(RV32IMC)-red.svg)](https://github.com/YosysHQ/picorv32)
[![Core](https://img.shields.io/badge/Core-PicoRV32a%20(32--Bit%20CPU)-orange.svg)](./05_OpenLane_Floorplanning_and_Placement/)
[![Simulation](https://img.shields.io/badge/Simulation-Icarus%20Verilog%20%7C%20GTKWave-2ea44f.svg)](https://github.com/steveicarus/iverilog)
[![Synthesis](https://img.shields.io/badge/Synthesis-Yosys%20%7C%20Berkeley%20ABC-f68a1e.svg)](https://github.com/YosysHQ/yosys)
[![Tapeout](https://img.shields.io/badge/Tapeout%20Signoff-100%25%20Complete%20(GDSII)-brightgreen.svg)](#-tapeout-silicon-summary)
[![3D Viewer](https://img.shields.io/badge/3D%20Viewer-Live%20WebGL%20Demo-9cf.svg)](https://htmlpreview.github.io/?https://github.com/AitharajuSriCharan/sky130_physical_design/blob/main/picorv32a_3d_viewer.html)
[![Master Regression](https://img.shields.io/badge/Master%20Regression-100%25%20Passing-brightgreen.svg)](#-1-click-master-regression--reproducibility)
[![Standard Cells](https://img.shields.io/badge/Standard%20Cells-sky130__fd__sc__hd-blueviolet.svg)](#-silicon-cell-mapping--ppa-benchmark-summary)

A production-grade, silicon-proven repository implementing the complete digital Application-Specific Integrated Circuit (ASIC) implementation flow from **RTL specification to tapeout-ready GDSII**, targeting the open-source **SkyWater 130nm Process Design Kit (`sky130_fd_sc_hd`)**.

> 🏆 **Flagship Microprocessor Implementation:** Features the complete backend physical implementation of Claire Wolf's **32-Bit RISC-V CPU Core (`picorv32a` - RV32IMC)**, synthesized into **9,624 standard cells** (1,596 D-Flip-Flops), floorplanned onto a **$557\,\mu\text{m} \times 568\,\mu\text{m}$ square silicon die** ($35.16\%$ Core Utilization), and legally placed with **`+12.89 ns` Setup Slack** and **`✔ DRC=0`** errors in Magic VLSI.

---

## 🏛 ASIC Implementation Pipeline

```text
               [ System Specification & RTL Architecture ]
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────┐
  01   │ RTL Modeling & Cycle-Accurate Verification              │
       │  • IEEE 1364-2005 Verilog behavioral & dataflow models  │
       │  • Self-checking testbench stimulus & corner testing    │
       │  • VCD dump analysis & transition tracking in GTKWave   │
       └────────────────────────────┬────────────────────────────┘
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────┐
  02   │ Logic Synthesis & Standard-Cell Technology Mapping      │
       │  • Elaboration, AST generation & process extraction     │
       │  • techmap: Boolean factorization into AIG network      │
       │  • Berkeley ABC mapping targeting sky130_fd_sc_hd.lib   │
       │  • Post-synthesis gate-level netlist & area analysis    │
       └────────────────────────────┬────────────────────────────┘
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────┐
  03   │ Sequential Logic, Clocking Dynamics & Optimizations     │
       │  • Flip-Flops: Asynchronous Reset, Set, & Synchronous   │
       │  • Transistor polarity reconciliation (Active-High/Low) │
       │  • Dedicated pins (RESET_B) vs Input Gating (isobuf)    │
       │  • Hierarchical vs. Flattened boundary optimization     │
       │  • Zero-cost wire shifting (A × 2^N = 0 cells in metal) │
       └────────────────────────────┬────────────────────────────┘
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────┐
  04   │ Gate-Level Simulation (GLS) & Synthesis Mismatches      │
       │  • Sensitivity list omissions (bad_mux vs MUX hardware) │
       │  • Out-of-order blocking assignments (blocking_caveat)  │
       │  • Accidental latch inference (incomp_if / incomp_case) │
       │  • GLS verification with Sky130 primitives & models     │
       └────────────────────────────┬────────────────────────────┘
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────┐
  05   │ Physical Design & Tapeout Backend (OpenLane / OpenROAD) │
       │  • Floorplanning, IO Pin Placement & Power Distribution │
       │  • Standard Cell Placement & Congestion Reduction       │
       │  • Clock Tree Synthesis (CTS) for Skew & Slew Control   │
       │  • Global & Detailed Metal Routing (FastRoute / Triton) │
       │  • Sign-off: Physical DRC, LVS, Parasitic Extraction    │
       └─────────────────────────────────────────────────────────┘
```

---

## 🗺 Guided Learning & Architecture Journey

For reviewers, ASIC design engineers, and technical interviewers, navigate this repository along the silicon design hierarchy:

1. **[Module 01: RTL Design & Verification](./01_RTL_Design_and_Verification/)**  
   * **Why it matters:** Establishes cycle-accurate behavioral correctness before silicon commitment.
   * **Key Artifacts:** 2:1 Multiplexer Verilog model, automated testbench stimulus, high-resolution GTKWave waveform dumps, and truth table proof.

2. **[Module 02: Logic Synthesis & Technology Mapping](./02_Logic_Synthesis_and_Technology_Mapping/)**  
   * **Why it matters:** Solves the critical synthesis edge case where coarse `$mux` cells cannot be directly mapped by ABC without an intermediate `techmap` Boolean factorization pass.
   * **Key Artifacts:** Complete Yosys script, gate-level netlist mapped to `sky130_fd_sc_hd__mux2_1` ($11.26\,\mu\text{m}^2$), and cell pin-level layout breakdown.

3. **[Module 03: Sequential Logic, Clocking, and Hardware Optimizations](./03_Sequential_Logic_and_Clocking/)**  
   * **Why it matters:** Explores storage element behavior under clocking, asynchronous bypass vs synchronous latency, transistor active-low polarity in Sky130, hierarchical vs flat boundary preservation, and zero-cost arithmetic routing.
   * **Key Artifacts:** 3 flip-flop designs (`dff_asyncres`, `dff_async_set`, `dff_syncres`), cycle-accurate latency waveforms, Yosys coarse/fine schematics, and zero-gate power-of-2 multiplier proofs.

4. **[Module 04: Gate-Level Simulation (GLS) & Synthesis-Simulation Mismatches](./04_Gate_Level_Simulation_and_Synthesis_Mismatches/)**  
   * **Why it matters:** Eliminates the #1 cause of catastrophic silicon re-spins by proving divergence between behavioral simulator event queues and synthesized CMOS hardware. Analyzes sensitivity list bugs (`bad_mux`), blocking race conditions (`blocking_caveat`), and unwanted latch inference (`incomp_if`, `incomp_case`).
   * **Key Artifacts:** Comparative RTL vs GLS waveform timing traces (GTKWave), gate-level schematics, execution logs against SkyWater 130nm standard cell models (`primitives.v` + `sky130_fd_sc_hd.v`), and Yosys `$dlatch` vs `mux4_2` comparative reports.

5. **[Module 05: OpenLane Backend Flow — Synthesis, Floorplanning & Placement](./05_OpenLane_Floorplanning_and_Placement/)**  
   * **Why it matters:** Initiates the physical ASIC backend flow for Claire Wolf's 32-bit RISC-V CPU core (`picorv32a`) on SkyWater 130nm. Explores Docker containerization, interactive OpenLane Tcl orchestration, mathematical Flop Ratio derivation (16.58%), square floorplanning (Aspect Ratio 1.0, 35.16% Utilization), Decoupling Capacitor and Well-Tap insertion, force-directed Global Placement (RePLace), Detailed Placement (OpenDP), setup timing slack (+12.89ns margin), and physical DEF inspection in Magic VLSI.
   * **Key Artifacts:** Placed silicon DEF layout, Magic VLSI layout captures, terminal execution logs, Flop Ratio calculations, and cell-level pin abstracts (`VPWR`, `VGND`, `VNB`, `A`, `X`).

6. **[Module 06: Custom Standard Cell Engineering & SPICE Characterization](./06_Custom_Standard_Cell_Design_and_Characterization/)**
   - Custom SkyWater 130nm CMOS Inverter layout in Magic VLSI with **0 DRC violations**.
   - Mathematical track-grid pin alignment verification on Local Interconnect (.46\,\mu	ext{m} 	imes 0.34\,\mu	ext{m}$).
   - Sub-femtofarad parasitic extraction (ext2spice) and dynamic transient switching analysis in 
gspice ({pdR} = 127\,	ext{ps}$, {pdF} = 77\,	ext{ps}$).
   - Full DC Voltage Transfer Characteristic (VTC) analysis with switching threshold  = 0.853\,	ext{V}$.
   - Production Physical Library Abstract (sky130_sricharan_inv.lef) streamed for 32-bit RISC-V SoC integration.

7. **[Module 07: Clock Tree Synthesis (CTS) and Post-CTS Timing Analysis](./07_Clock_Tree_Synthesis_and_Timing_Analysis/)**
   - Low-skew balanced clock distribution network synthesis using **TritonCTS** across 1,596 flip-flops in picorv32a.
   - Dynamic sink clustering and multi-level buffer insertion (**229 clock buffers** inserted).
   - Post-CTS Static Timing Analysis in **OpenSTA** with zero slack violations (**WNS = 0.00 ns**, **TNS = 0.00 ns**).
   - Worst-case clock skew contained to **0.28 ns (280 ps)** with **+12.89 ns** Setup Slack margin and **+0.19 ns** Hold Slack margin.
   - Physical clock buffer legalization verified in Magic VLSI layout views.

8. **[Module 08: Global & Detailed Routing (TritonRoute)](./08_Global_and_Detailed_Routing/)**
   - End-to-end multi-layer routing across all 5 metal interconnect layers (li1, met1, met2, met3, met4, met5).
   - Standard cell row gap filling using ins_fill_cells (35,796 subcells placed, ensuring continuous VPWR/VGND and N-well bias).
   - Global routing with **FastRoute** (3D G-Cell congestion analysis and antenna diode insertion).
   - Detailed routing using **TritonRoute** with negotiated-congestion rip-up and re-route algorithm.
   - Achieved **0 DRC Violations** across **10,263 electrical nets**, **92,982 physical vias**, and **659,669 µm (65.96 cm)** of interconnect wire.
   - Verified 13.3 MB routed DEF in Magic VLSI layout views.

9. **[Module 09: Post-Routing Timing Signoff & SPEF Extraction](./09_Post_Routing_Timing_Signoff_and_SPEF_Extraction/)**
   - Full 3D distributed RC parasitic extraction using **OpenRCX** across 3 corners (45.67 MB total SPEF volume).
   - Multi-corner Static Timing Analysis in **OpenSTA** across min (-40°C, 1.95V), max (+100°C, 1.60V), and nom (+25°C, 1.80V) PVT corners.
   - Achieved zero timing violations across all corners: Worst Setup Slack = **+10.16 ns**, Worst Hold Slack = **+0.04 ns (+40 ps)**, **WNS = 0.00 ns**, **TNS = 0.00 ns**.
   - Verified 73.4% frequency headroom (capable of 72.25 MHz operation on 41.67 MHz spec).

10. **[Module 10: Final Physical Signoff & GDSII Stream-Out (100% Tapeout Milestone)](./10_Final_Physical_Signoff_and_GDSII_Streamout/)**
   - Streamed out production binary GDSII layout (**picorv32a.gds**, 32.63 MB, SHA256 validated).
   - Magic VLSI full-chip physical DRC: **0 Violations (COUNT: 0)**.
   - Power Grid IR Drop signoff via OpenROAD: **< 0.72% drop (12.9 mV)** on 1.8V VPWR rail.
   - Netgen LVS: Verified 100% 1-to-1 equivalence across all 1,361 flip-flops and 10,000+ standard cells.
   - Interactive high-magnification layout inspection in KLayout showing standard cells, poly gates, contacts, and local interconnects.

---


---

## 🎯 Tapeout Silicon Summary

```
========================================================================================
                      FINAL SILICON SIGNOFF & TAPEOUT SCORECARD
========================================================================================
Design Name                  : picorv32a (RV32IMC RISC-V 32-Bit Microprocessor)
PDK Technology               : SkyWater 130nm High-Density (`sky130_fd_sc_hd`)
Target Clock Frequency       : 41.67 MHz (Clock Period Tclk = 24.00 ns)
Core Dimensions              : 546.02 µm × 544.00 µm (Area = 0.297 mm²)
Die Dimensions               : 557.31 µm × 568.03 µm (Area = 0.316 mm²)
Total Placed Subcells        : 35,796 (Logic, DFFs, Decaps, Well-Taps, Fillers)
Total Routed Nets            : 10,263 across 5 Metal Layers (li1, met1–met5)
Total Routed Vias            : 92,982 Vias
Total Interconnect Length    : 659,669 µm (65.96 cm of Copper/Aluminum Metal)
----------------------------------------------------------------------------------------
Primary GDSII Stream-Out     : picorv32a.gds (32.63 MB / 34,220,950 bytes)
GDSII SHA256 Checksum        : 7a6d532cbfdae7b68a45c0979815f31ced45174c8f2a4145064a30bcd4d2f918
----------------------------------------------------------------------------------------
Magic Physical DRC           : 0 Violations (COUNT: 0 — 100% Manufacturing Clean)
TritonRoute Detailed DRC     : 0 Violations (No DRC violations after detailed routing)
Power Grid IR Drop           : 12.9 mV Worst-Case Drop (< 0.72% on 1.8V VPWR Rail)
Setup Timing Slack (Worst)   : +10.16 ns (Max SS Corner: +100°C, 1.60V | WNS = 0.00 ns)
Hold Timing Slack (Worst)    : +0.04 ns (+40 ps, Min FF Corner: -40°C, 1.95V | TNS = 0.00 ns)
Maximum Operating Freq       : 72.25 MHz (73.4% Frequency Headroom above 41.67 MHz Spec)
Logic Equivalence (DFFs)     : 1,361 / 1,361 Exact 1-to-1 Match (Netgen Verified)
Antenna Protection           : 514 Diodes Inserted Clamping Charge on Long Metal Layers
========================================================================================
```

### 🌐 Interactive 3D WebGL Silicon Viewer

Experience Claire Wolf's 32-bit RISC-V core in full 3D interactive hardware directly in your web browser:

👉 **[🚀 Launch Live 3D Silicon Viewer (1-Click WebGL Demo)](https://htmlpreview.github.io/?https://github.com/AitharajuSriCharan/sky130_physical_design/blob/main/picorv32a_3d_viewer.html)**

- Or clone/download and open [`picorv32a_3d_viewer.html`](./picorv32a_3d_viewer.html) locally in any modern web browser.
- **Features:** 360° orbit rotation, multi-metal layer explosion slider, individual layer toggling (`li1`, `met1`–`met5`), and coordinate inspection.

## 📊 Silicon Cell Mapping & PPA Benchmark Summary

All designs synthesized against the **SkyWater 130nm High-Density Standard-Cell Library (`sky130_fd_sc_hd__tt_025C_1v80.lib`)**:

| Design Module | Top-Level Function | Synthesized SkyWater 130nm Standard Cells | Hardware Architecture & Transistor Realization | Total Cells | Total Silicon Area ($\mu\text{m}^2$) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **`good_mux`** | 2:1 Combinational MUX | `sky130_fd_sc_hd__mux2_1` | Dedicated High-Density 2:1 MUX cell ($1\times$ drive) | **1** | **$11.26$** |
| **`bad_mux`** | MUX (GLS Mismatch) | `sky130_fd_sc_hd__mux2_1` | Correct physical MUX synthesized despite sensitivity list omission | **1** | **$11.26$** |
| **`blocking_caveat`** | Out-of-Order Blocking | `sky130_fd_sc_hd__o21a_1` | Pure combinational OR-AND gate ($X = (A_1 + A_2) \cdot B_1$), 0 memory delay | **1** | **$6.26$** |
| **`incomp_if`** | Missing `else` Branch | `$_DLATCH_P_` (Transparent D-Latch) | Synthesizer forced to infer level-sensitive latch to hold state | **1** | **Latch Inferred** |
| **`comp_case`** | 4:1 MUX with `default` | `sky130_fd_sc_hd__mux4_2` | Fully specified 4:1 multiplexer cell with zero latches | **1** | **$17.52$** |
| **`dff_asyncres`** | Async-Reset D-Flop | `sky130_fd_sc_hd__dfrtp_1`<br>`sky130_fd_sc_hd__clkinv_1` | Flip-Flop with dedicated Active-Low `RESET_B` pin + Inverter for Active-High RTL compatibility | **2** | **$28.78$** |
| **`dff_async_set`** | Async-Set D-Flop | `sky130_fd_sc_hd__dfstp_2`<br>`sky130_fd_sc_hd__clkinv_1` | Flip-Flop with dedicated Active-Low `SET_B` pin ($2\times$ drive) + Inverter | **2** | **$30.03$** |
| **`dff_syncres`** | Sync-Reset D-Flop | `sky130_fd_sc_hd__dfxtp_1`<br>`sky130_fd_sc_hd__lpflow_isobufsrc_1` | **No reset pin in silicon!** Plain flip-flop preceded by combinational AND-isolation gate on $D$ | **2** | **$26.28$** |
| **`multiple_modules` (Hierarchical)** | Sub-module Pipeline | `sub_module1` (AND2)<br>`sub_module2` (LP-ISO) | Preserves sub-block hierarchy boundaries for modular physical placement | **2** | **$18.90$** |
| **`multiple_modules` (Flattened)** | Dissolved Pipeline | `sky130_fd_sc_hd__and2_0`<br>`sky130_fd_sc_hd__lpflow_inputiso1p_1` | Dissolves boundaries; cross-module optimization into single flat netlist | **2** | **$18.90$** |
| **`mult2`** ($A \times 2$) | Power-of-2 Multiply | **ZERO CELLS (0 Gates)** | Pure copper wire left-shift ($\{A[2:0],\, 1'b0\}$) with LSB tied to Ground | **0** | **$0.00$** |
| **`mult8`** ($A \times 8$) | Power-of-2 Multiply | **ZERO CELLS (0 Gates)** | Pure copper wire left-shift ($\{A[2:0],\, 3'b000\}$) with 3 LSBs tied to Ground | **0** | **$0.00$** |
| **`opt_check`** ($A \,?\, B : 0$) | Ternary MUX Reduction | `sky130_fd_sc_hd__and2_0` | Boolean simplification $Y = A \cdot B$ collapses MUX to single 2-input AND gate | **1** | **$6.26$** |
| **`picorv32a`** | **32-Bit RISC-V CPU Core** | Complete `sky130_fd_sc_hd` standard cell library | **RV32IMC scalar CPU:** 1,596 DFFs (Flop Ratio 16.58%), 1,891 MUXes, 2,101 buffers. Sized to $546\,\mu\text{m} \times 544\,\mu\text{m}$ core ($35.16\%$ util), placed with $+12.89\,\text{ns}$ setup slack. | **9,624** | **$104,443.92$** (Post-resizer: $110,268$) |

---

## ⚡ 1-Click Master Regression & Reproducibility

Every simulation waveform, gate-level netlist, and synthesis statistic across all modules can be fully verified with a single regression run:

```bash
# Clone the repository
git clone https://github.com/AitharajuSriCharan/sky130_physical_design.git
cd sky130_physical_design

# Execute the complete 5-stage master verification, synthesis, and GLS regression suite
./scripts/run_all.sh
```

### Modular Execution Shortcuts:
```bash
# Simulate Module 01 (2:1 Multiplexer)
./01_RTL_Design_and_Verification/scripts/run_sim.sh

# Synthesize Module 02 (Technology Mapping)
./02_Logic_Synthesis_and_Technology_Mapping/scripts/run_synth.sh

# Run Module 03 Sequential Simulations & Syntheses
./03_Sequential_Logic_and_Clocking/scripts/run_all_sim.sh
./03_Sequential_Logic_and_Clocking/scripts/run_all_synth.sh

# Run Module 04 Gate-Level Simulation (GLS) Suite
./04_Gate_Level_Simulation_and_Synthesis_Mismatches/scripts/run_all_gls.sh
```

---

## 📂 Repository Hierarchy

```text
sky130_physical_design/
├── scripts/
│   └── run_all.sh                               # 1-Click Master 5-Stage Regression Suite
├── 01_RTL_Design_and_Verification/
│   ├── src/good_mux.v                          # Behavioral 2:1 Multiplexer RTL
│   ├── tb/tb_good_mux.v                        # Testbench with comprehensive vector suite
│   ├── sim/good_mux.vcd                        # Value Change Dump waveform
│   ├── docs/images/                            # Simulation waveforms & terminal captures
│   ├── scripts/run_sim.sh                      # Automated simulation execution script
│   └── README.md                               # Complete Module 01 documentation
├── 02_Logic_Synthesis_and_Technology_Mapping/
│   ├── netlist/good_mux_synth.v                # Gate-level netlist (sky130_fd_sc_hd__mux2_1)
│   ├── reports/synthesis.log                   # Yosys + ABC synthesis report
│   ├── docs/images/                            # Schematic & area statistics captures
│   ├── scripts/synth.tcl                       # Yosys synthesis script
│   ├── scripts/run_synth.sh                    # Automated synthesis runner
│   └── README.md                               # Complete Module 02 documentation
├── 03_Sequential_Logic_and_Clocking/
│   ├── src/                                    # Sequential RTL designs (Flops, Mult, Opt)
│   ├── tb/                                     # Cycle-accurate testbenches
│   ├── sim/                                    # Generated VCD waveform databases
│   ├── netlist/                                # Silicon gate-level netlists
│   ├── docs/images/                            # Waveforms, Yosys stats, & schematics
│   ├── scripts/run_all_sim.sh                  # Automated batch simulation script
│   ├── scripts/synth_all.tcl                   # Batch Yosys synthesis script
│   ├── scripts/run_all_synth.sh                # Automated batch synthesis runner
│   └── README.md                               # Complete Module 03 documentation
├── 04_Gate_Level_Simulation_and_Synthesis_Mismatches/
│   ├── src/                                    # bad_mux, blocking_caveat, incomp_if, incomp_case
│   ├── tb/                                     # RTL & GLS verification testbenches
│   ├── sim/                                    # RTL vs GLS VCD waveform databases
│   ├── netlist/                                # Synthesized gate-level netlists (Sky130)
│   ├── reports/                                # Yosys synthesis & GLS logs
│   ├── docs/images/                            # Comparative waveform traces & gate schematics
│   ├── scripts/run_all_gls.sh                  # Automated Module 04 regression suite
│   └── README.md                               # Complete Module 04 documentation
├── 05_OpenLane_Floorplanning_and_Placement/
│   ├── config/                                 # OpenLane Tcl environment configurations
│   ├── docs/                                   # Magic DEF layouts, pin abstracts, & floorplan images
│   ├── reports/                                # Flop ratio, area, core utilization & timing reports
│   └── README.md                               # Complete Module 05 documentation
├── 06_Custom_Standard_Cell_Design_and_Characterization/
│   ├── docs/                                   # Magic layout captures & DRC=0 evidence
│   ├── reports/                                # ngspice transient & VTC characterization data
│   ├── spice/                                  # Extracted SPICE subcircuits & simulation decks
│   ├── sky130_sricharan_inv.mag                # Magic VLSI physical custom cell layout
│   ├── sky130_sricharan_inv.lef                # Streamed physical macro LEF for SoC integration
│   └── README.md                               # Complete Module 06 documentation
├── 07_Clock_Tree_Synthesis_and_Timing_Analysis/
│   ├── images/                                 # Magic clock buffer legalization & layout captures
│   ├── reports/                                # TritonCTS buffer insertion & OpenSTA post-CTS timing
│   └── README.md                               # Complete Module 07 documentation
├── 08_Global_and_Detailed_Routing/
│   ├── images/                                 # Routing congestion maps & Magic layout views
│   ├── reports/                                # TritonRoute DRC reports & wirelength metrics
│   └── README.md                               # Complete Module 08 documentation
├── 09_Post_Routing_Timing_Signoff_and_SPEF_Extraction/
│   ├── images/                                 # Multi-corner SPEF & STA execution evidence
│   ├── reports/                                # Corner timing summaries & slack reports
│   └── README.md                               # Complete Module 09 documentation
├── 10_Final_Physical_Signoff_and_GDSII_Streamout/
│   ├── images/                                 # Full chip GDS & transistor-level KLayout views
│   ├── reports/                                # Magic DRC 0-error report, IR drop, LVS, Antenna
│   └── README.md                               # Complete Module 10 Tapeout documentation
└── README.md                                   # Root project documentation
```

---

## 🛠 EDA Toolchain Stack

| Layer | Tool | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **HDL Simulation** | [Icarus Verilog](http://iverilog.icarus.com/) | v11.0 | IEEE 1364-2005 Verilog simulation & VCD generation |
| **Gate-Level Simulation**| [Icarus Verilog](http://iverilog.icarus.com/) | v11.0 | Post-synthesis GLS with Sky130 standard-cell models |
| **Waveform Analysis** | [GTKWave](http://gtkwave.sourceforge.net/) | v3.3.104 | Signal inspection, transition latency, & timing verification |
| **Logic Synthesis** | [Yosys](https://yosyshq.net/yosys/) | v0.9+ | RTL elaboration, process decomposition, optimization |
| **Technology Mapping** | [Berkeley ABC](https://github.com/berkeley-abc/abc) | Integrated | Boolean network optimization & standard cell library binding |
| **Schematic Rendering**| [Graphviz xdot](https://graphviz.org/) | v2.43+ | RTLIL AST graph & physical gate schematic visualization |
| **Target PDK** | [SkyWater 130nm](https://github.com/google/skywater-pdk) | sky130A (`hd`) | 130nm standard cell CMOS Liberty timing models (`tt_025C_1v80`) |
| **ASIC Flow Framework** | [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) | v1.0.2 | Automated RTL-to-GDSII interactive physical design system |
| **Floorplan & Placement** | [OpenROAD](https://theopenroadproject.org/) | Integrated | RePLace global placement, OpenDP detailed placement |
| **Clock Tree Synthesis** | [TritonCTS](https://github.com/The-OpenROAD-Project/OpenROAD) | Integrated | Dynamic sink clustering, multi-level clock tree synthesis |
| **Global & Detailed Route** | [FastRoute & TritonRoute](https://github.com/The-OpenROAD-Project/OpenROAD) | Integrated | 3D congestion-driven global & detailed rip-up routing |
| **Parasitic Extraction** | [OpenRCX](https://github.com/The-OpenROAD-Project/OpenROAD) | Integrated | Full 3D multi-corner distributed RC extraction (SPEF) |
| **Static Timing Analysis** | [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) | Integrated | Multi-corner signoff timing engine (setup/hold/skew) |
| **Power Grid Signoff** | [OpenROAD PDNSim](https://theopenroadproject.org/) | Integrated | Static IR drop analysis on core VPWR and VGND rails |
| **Physical Layout & DRC** | [Magic VLSI](http://opencircuitdesign.com/magic/) | v8.3.413 | GDSII stream-out, full-chip 2D/3D DRC signoff |
| **LVS Verification** | [Netgen](http://opencircuitdesign.com/netgen/) | v1.5.255 | Transistor & gate-level netlist equivalence checking |
| **Mask & GDSII Viewer** | [KLayout](https://www.klayout.de/) | v0.26.2 | High-resolution multi-layer GDSII visual mask inspection |
| **Environment** | Ubuntu 22.04 LTS (WSL 2) | Linux 5.15 | Host EDA execution environment |

---

## 👨‍💻 Author & Contributions

**[Sri Charan Aitharaju](https://github.com/AitharajuSriCharan)**  
Digital ASIC Design & Physical Implementation Engineer  
Open-Source Silicon Contributor  
GitHub: [@AitharajuSriCharan](https://github.com/AitharajuSriCharan)
