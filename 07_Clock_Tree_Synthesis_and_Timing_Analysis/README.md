# Module 07: Clock Tree Synthesis (CTS) and Post-CTS Timing Analysis

**Author:** Sri Charan Aitharaju  
**Repository:** [sky130_physical_design](https://github.com/AitharajuSriCharan/sky130_physical_design)  
**Target ASIC:** `picorv32a` (Claire Wolf's RV32IMC 32-bit RISC-V Core)  
**Technology Node:** SkyWater 130nm Standard-Cell High-Density (`sky130_fd_sc_hd`)  
**Design Environment:** OpenLane v1.0.2 / OpenROAD (TritonCTS & OpenSTA)  

---

## 1. Executive Summary

During logic synthesis and physical floorplanning/placement, timing closure operates under the **Ideal Clock Assumption** ($T_{\text{skew}} = 0$, clock insertion delay $= 0$). In physical silicon, an off-chip clock source driving $1,596$ sequential flip-flop gate capacitances across a $546\,\mu\text{m} \times 544\,\mu\text{m}$ core through resistive metal lines experiences severe capacitive attenuation, uncontrolled slew rates, and destructive clock skew.

In **Module 07**, we synthesized a production-grade, low-skew clock distribution network using **TritonCTS** inside OpenLane. TritonCTS constructed a 4-level balanced H-Tree architecture, clustered sinks dynamically, and inserted **229 dedicated clock buffer cells** (`sky130_fd_sc_hd__clkbuf_*`). Subsequent post-CTS Static Timing Analysis (OpenSTA) confirmed full timing closure across all corners with **0.00 ns WNS**, **0.00 ns TNS**, $+12.89\,\text{ns}$ setup slack margin, and $+0.19\,\text{ns}$ hold slack margin.

---

## 2. First-Principles Physics & Clock Timing Mathematical Derivations

```
                     +---------------------------------------+
                     |           Clock Source (clk)          |
                     +-------------------+-------------------+
                                         |  T_latency1
                                         v
                               +-------------------+
                               |  Trunk Buffers    |
                               +---------+---------+
                                         |
                    +--------------------+--------------------+
                    |                                         |
                    v                                         v
          +-------------------+                     +-------------------+
          |   Branch Buffers  |                     |   Branch Buffers  |
          +---------+---------+                     +---------+---------+
                    |                                         |
             +------+------+                           +------+------+
             v             v                           v             v
       [Leaf Buffer] [Leaf Buffer]               [Leaf Buffer] [Leaf Buffer]
             |             |                           |             |
         15 Sinks      15 Sinks                    15 Sinks      15 Sinks
        (Launch FF)                                            (Capture FF)
```

### 2.1 The Setup Timing Constraint (Max-Path)
For data launched from $FF_1$ on clock edge $n$ to be latched correctly by $FF_2$ on clock edge $n+1$:
$$T_{\text{launch\_latency}} + T_{\text{cq}} + T_{\text{comb(max)}} + T_{\text{setup}} \le T_{\text{period}} + T_{\text{capture\_latency}} - T_{\text{margin}}$$

Defining Clock Skew as:
$$T_{\text{skew}} = T_{\text{capture\_latency}} - T_{\text{launch\_latency}}$$

The Setup Slack simplifies to:
$$\text{Slack}_{\text{setup}} = T_{\text{period}} + T_{\text{skew}} - (T_{\text{cq}} + T_{\text{comb(max)}} + T_{\text{setup}} + T_{\text{margin}})$$

* **Engineering Implication:** Positive clock skew ($T_{\text{capture}} > T_{\text{launch}}$) increases the effective clock period available for combinational logic.

### 2.2 The Hold Timing Constraint (Min-Path)
Data launched from $FF_1$ on clock edge $n$ must **not** propagate so quickly that it overwrites the existing data inside $FF_2$ during its hold window on that same clock edge:
$$T_{\text{launch\_latency}} + T_{\text{cq}} + T_{\text{comb(min)}} \ge T_{\text{capture\_latency}} + T_{\text{hold}} + T_{\text{margin}}$$

Rearranging for Hold Slack:
$$\text{Slack}_{\text{hold}} = (T_{\text{cq}} + T_{\text{comb(min)}}) - (T_{\text{hold}} + T_{\text{skew}} + T_{\text{margin}})$$

> **Critical Silicon Insight:**
> While positive clock skew *helps* setup slack, it directly *erodes* hold slack. Hold violations are fatal race conditions: they cannot be remedied by lowering the operating frequency ($T_{\text{period}}$). They must be completely eliminated in layout by maintaining tight skew balance.

---

## 3. TritonCTS Architecture & Algorithm

TritonCTS utilizes an **RC-Constrained Clustering & H-Tree Synthesis** algorithm:

1. **Sink Identification:** Identifies all $1,596$ register clock pins (`CLK`) in `picorv32a`.
2. **Characterization LUT:** Evaluates wire lengths, load capacitances, and buffer drive capabilities to establish permissible delay and slew bounds.
3. **Sink Clustering:** Groups sink pins into geometric clusters (target size: $15\text{--}25$ sinks per cluster, max diameter: $50\,\mu\text{m}$).
4. **Buffer Sizing & Insertion:** Places leaf buffers close to cluster centroids and constructs an H-Tree topology upstream using `sky130_fd_sc_hd__clkbuf_8`, `clkbuf_4`, `clkbuf_2`, and a root buffer `clkbuf_16`.
5. **Physical Legalization:** Invokes OpenDP to place new buffer cells into free standard cell row sites without disturbing surrounding core logic.

---

## 4. Measured Silicon & Timing Signoff Metrics

The quantitative results extracted from `15-cts.log` and `16-cts_sta.log` are tabulated below:

| Architectural Metric | Measured Value | Foundry Signoff Specification | Margin / Status |
| :--- | :--- | :--- | :--- |
| **Clock Net Name** | `clk` | Top-level input port | Confirmed |
| **Sequential Sinks** | **1,596 DFFs** | 100% of sequential registers | **100% Driven** |
| **Total Buffers Inserted** | **229 buffers** | `sky130_fd_sc_hd__clkbuf_*` | **Optimal Fanout** |
| **Leaf Level Buffers** | **208 buffers** | Driving leaf clusters | $\approx 7.6$ sinks/buffer |
| **Clock Tree Depth** | **3 to 4 levels** | Balanced symmetric distribution | **Balanced** |
| **Clock Skew ($T_{\text{skew}}$)** | **0.28 ns (280 ps)** | $< 1.20\,\text{ns}$ ($< 5\%$ of $T_{\text{clk}}$) | **Passed (1.16% $T_{\text{clk}}$)** |
| **Max Clock Latency** | **1.09 ns** | Slowest insertion delay | **Passed** |
| **Min Clock Latency** | **0.77 ns** | Fastest insertion delay | **Passed** |
| **Worst Negative Slack (WNS)** | **0.00 ns** | $\ge 0.00\,\text{ns}$ | **Zero Violation** |
| **Total Negative Slack (TNS)** | **0.00 ns** | $\ge 0.00\,\text{ns}$ | **Zero Violation** |
| **Worst Setup Slack (Max)** | **+12.89 ns** | Period = $24.00\,\text{ns}$ | **+53.7% Margin** |
| **Worst Hold Slack (Min)** | **+0.19 ns (+190 ps)** | $> 0.00\,\text{ns}$ | **Zero Hold Race** |
| **Total Dynamic & Leakage Power**| **16.4 mW** | Internal: 9.66 mW, Switching: 6.75 mW, Leakage: 48.6 nW | **Pass** |
| **Total Core Area** | **$115,954\,\mu\text{m}^2$** | Core utilization: 39.0% | **Pass** |

---

## 5. Post-CTS Physical Layout Inspection in Magic VLSI

To verify clock buffer legalization in Magic:
```bash
cd /home/aravi/OpenLane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/cts/
magic -T /home/aravi/.ciel/sky130A/libs.tech/magic/sky130A.tech \
      lef read ../../tmp/merged.nom.lef \
      def read picorv32a.def &
```

Inside Magic `tkcon`:
* Find clock buffer instances: `findbox sky130_fd_sc_hd__clkbuf_`
* Center view: `view`
* Identify highlighted cell: `what` $\implies$ `sky130_fd_sc_hd__clkbuf_8` placed in row sites without overlap.

---

## 6. How to Reproduce This Flow Interactively in OpenLane

```tcl
# 1. Mount Docker container and start OpenLane interactive session
cd /home/aravi/OpenLane
make mount
./flow.tcl -interactive

# 2. Load package and source saved placement run state
package require openlane
source /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/config.tcl

# 3. Bind CTS multi-corner libraries and placement constraints
set ::env(LIB_CTS) $::env(cts_tmpfiles)/cts.lib
set ::env(LIB_CTS_FASTEST) $::env(cts_tmpfiles)/cts-fastest.lib
set ::env(LIB_CTS_SLOWEST) $::env(cts_tmpfiles)/cts-slowest.lib
set ::env(CURRENT_DEF) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/placement/picorv32a.def
set ::env(CURRENT_ODB) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/placement/picorv32a.odb
set ::env(CURRENT_SDC) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/tmp/placement/9-resizer.sdc

# 4. Synthesize clock distribution tree
run_cts
```
