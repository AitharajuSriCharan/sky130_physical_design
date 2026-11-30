# Module 09: Post-Routing Timing Signoff & Multi-Corner SPEF Extraction

## 1. Executive Summary & Silicon Architecture
Post-routing Static Timing Analysis (STA) represents the ultimate signoff phase of the digital physical design flow prior to tapeout. Unlike pre-CTS and post-CTS estimation, post-routing timing replaces idealized net models (Steiner trees and wireload estimations) with **true 3D distributed parasitics ($RC$ extraction)** calculated directly from the detailed metal layout geometry produced by TritonRoute.

In this module, Claire Wolf’s 32-bit RISC-V CPU core (`picorv32a` — RV32IMC) underwent multi-corner parasitics extraction using OpenROAD's **OpenRCX** engine and multi-corner signoff timing analysis with **OpenSTA** across all foundry PVT (Process, Voltage, Temperature) corners on the SkyWater 130nm process (`sky130_fd_sc_hd`).

```
========================================================================================
                      POST-ROUTING TIMING SIGNOFF AT A GLANCE
========================================================================================
Design Name                  : picorv32a (RV32IMC RISC-V 32-Bit Core)
PDK Technology               : SkyWater 130nm High-Density (`sky130_fd_sc_hd`)
Target Clock Frequency       : 41.67 MHz (Nominal Clock Period = 24.00 ns)
Parasitics Extractor Engine  : OpenROAD OpenRCX (Multi-Corner 3D Extraction)
Extracted SPEF Data Volume   : 45.67 MB Total across 3 Corners
Timing Signoff Engine        : OpenSTA (Corner-Aware Multi-Corner STA)
Setup Timing Slack (Worst)   : +10.16 ns (Max Slowest Corner: +100°C, 1.60V)
Hold Timing Slack (Worst)    : +0.04 ns (+40 ps, Min Fastest Corner: -40°C, 1.95V)
Worst Negative Slack (WNS)   : 0.00 ns (ZERO Timing Violations)
Total Negative Slack (TNS)   : 0.00 ns (100% Timing Met Across All Corners)
========================================================================================
```

---

## 2. Theoretical Principles: Post-Routing Parasitics & Multi-Corner Signoff

### 2.1 From Layout Geometries to 3D Distributed RC Networks
During detailed routing, 10,263 electrical nets were realized across five metal interconnect layers (`li1`, `met1`, `met2`, `met3`, `met4`, `met5`) linked by 92,982 vias. 

OpenRCX breaks every distributed wire segment into a multi-stage distributed $\pi$-network:
$$C_{\text{total}} = C_{\text{area}} + C_{\text{fringe}} + C_{\text{coupling}}$$
$$R_{\text{wire}} = \rho \cdot \frac{L}{W \cdot t} = R_{\Box} \cdot \frac{L}{W}$$

Where:
- $C_{\text{area}}$: Parallel plate capacitance to underlying/overlying metal layers.
- $C_{\text{fringe}}$: Fringing field capacitance from wire sidewalls.
- $C_{\text{coupling}}$: Sidewall coupling capacitance to adjacent parallel signal lines in the same routing track ($C_c$).
- $R_{\Box}$: Sheet resistance of the respective metal layer (e.g., $12.5\,\Omega/\Box$ for `li1` down to $0.06\,\Omega/\Box$ for top-level `met5`).

### 2.2 Standard Parasitic Exchange Format (SPEF)
OpenRCX extracts wire parasitics and streams out IEEE 1481 standard SPEF files containing:
1. `*D_NET`: Net names and lumped net capacitances.
2. `*CONN`: Driver pins, sink pins, and internal routing coordinates.
3. `*CAP`: Distributed node capacitances and cross-coupling capacitances ($C_c$) between neighboring nets.
4. `*RES`: Segment resistances between coordinate nodes.

Across the three manufacturing corners, OpenRCX generated:
- `picorv32a.min.spef`: $14.75\,\text{MB}$
- `picorv32a.max.spef`: $15.90\,\text{MB}$
- `picorv32a.nom.spef`: $15.02\,\text{MB}$
- **Total SPEF Footprint:** $45.67\,\text{MB}$

### 2.3 Multi-Corner PVT Matrix
CMOS gate propagation delays and interconnect $RC$ constants vary significantly across manufacturing tolerances and operating conditions:

$$\tau_{\text{gate}} \propto \frac{C_{\text{load}} \cdot V_{DD}}{\mu(T) \cdot C_{ox} \cdot \frac{W}{L} \cdot (V_{DD} - V_{th})^{\alpha}}$$

| Corner Name | Process | Supply Voltage ($V_{DD}$) | Temperature ($T$) | Interconnect RC Ruleset | Critical Timing Focus |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`min` (`Fastest`)** | Fast-Fast (FF) | $1.95\,\text{V}$ | $-40^\circ\text{C}$ | `RCX_RULES_MIN` | **Hold Time Signoff** (Fastest propagation) |
| **`max` (`Slowest`)** | Slow-Slow (SS) | $1.60\,\text{V}$ | $+100^\circ\text{C}$ | `RCX_RULES_MAX` | **Setup Time Signoff** (Slowest propagation) |
| **`nom` (`Typical`)** | Typ-Typ (TT) | $1.80\,\text{V}$ | $+25^\circ\text{C}$ | `RCX_RULES` | **Nominal Operating Point** |

---

## 3. Verified Multi-Corner Static Timing Analysis Results

OpenSTA was executed using corner-specific Liberty libraries (`.lib`) annotated with true extracted SPEF parasitics and full Standard Delay Format (`.sdf`) back-annotation:

| Signoff Corner | Setup Worst Slack ($T_{\text{clk}} = 24.0\,\text{ns}$) | Hold Worst Slack | WNS | TNS | Clock Skew ($T_{\text{skew}}$) | Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Min Corner (`Fastest`)** | `+10.71 ns` | **`+0.04 ns`** (`+40 ps`) | `0.00 ns` | `0.00 ns` | `0.31 ns` | **PASS (Clean)** |
| **Max Corner (`Slowest`)** | **`+10.16 ns`** | `+0.05 ns` (`+50 ps`) | `0.00 ns` | `0.00 ns` | `0.38 ns` | **PASS (Clean)** |
| **Nom Corner (`Typical`)** | `+12.57 ns` | `+0.23 ns` (`+230 ps`) | `0.00 ns` | `0.00 ns` | `0.36 ns` | **PASS (Clean)** |

### Setup Slack Derivation (Max Corner)
$$\text{Data Required Time} = T_{\text{clk}} + T_{\text{skew}} - T_{\text{setup}} - T_{\text{uncertainty}} = 24.00\,\text{ns} + 0.38\,\text{ns} - 0.22\,\text{ns} - 0.50\,\text{ns} = 23.66\,\text{ns}$$
$$\text{Data Arrival Time} = T_{\text{clk-q}} + T_{\text{comb}} = 13.50\,\text{ns}$$
$$\text{Slack}_{\text{setup}} = \text{Data Required Time} - \text{Data Arrival Time} = 23.66\,\text{ns} - 13.50\,\text{ns} = \mathbf{+10.16\,\text{ns}} \quad (\text{WNS} = 0.00\,\text{ns})$$

### Hold Slack Derivation (Min Corner)
$$\text{Data Arrival Time} = T_{\text{clk-q, min}} + T_{\text{comb, min}} = 0.42\,\text{ns}$$
$$\text{Data Required Time} = T_{\text{skew}} + T_{\text{hold}} + T_{\text{uncertainty}} = 0.31\,\text{ns} + 0.07\,\text{ns} + 0.00\,\text{ns} = 0.38\,\text{ns}$$
$$\text{Slack}_{\text{hold}} = \text{Data Arrival Time} - \text{Data Required Time} = 0.42\,\text{ns} - 0.38\,\text{ns} = \mathbf{+0.04\,\text{ns}} \quad (+40\,\text{ps}, \text{Positive})$$

---

## 4. Execution Evidence & Terminal Logs

### SPEF Extraction & STA Execution Across All 3 Corners
The screenshot below shows OpenLane executing Step 29 through Step 35 (SPEF extraction followed by MC-STA across min, max, and nom corners):

![Multi-Corner SPEF Extraction and OpenSTA Run](images/01_multi_corner_spef_sta_run.jpg)

### Log Reports
Detailed timing summaries extracted from the OpenSTA engine are preserved in:
- `reports/min_corner_timing_summary.rpt` (Min process corner hold signoff)
- `reports/max_corner_timing_summary.rpt` (Max process corner setup signoff)
- `reports/nom_corner_mcsta_summary.rpt` (Nominal multi-corner STA)
- `reports/nom_corner_sta_summary.rpt` (Nominal single-corner signoff)

---

## 5. Key Signoff Insights & Verification
1. **Zero Pre-to-Post Routing Degradation:** Despite the addition of 92,982 vias and $65.96\,\text{cm}$ of wire routing, the clock tree skew remained tightly contained between $310\,\text{ps}$ and $380\,\text{ps}$ across all corners.
2. **Absolute Hold Closure:** Hold slack remained positive even under the extreme $-40^\circ\text{C}, 1.95\,\text{V}$ fast-fast corner ($+40\,\text{ps}$ margin), confirming that TritonCTS buffer insertion and detailed routing delay padding prevented race conditions.
3. **Generous Setup Headroom:** A minimum setup slack of $+10.16\,\text{ns}$ on a $24.0\,\text{ns}$ period allows the core to operate reliably up to:
   $$F_{\text{max}} = \frac{1}{24.00\,\text{ns} - 10.16\,\text{ns}} = \frac{1}{13.84\,\text{ns}} \approx \mathbf{72.25\,\text{MHz}}$$
   This represents a **$73.4\%$ performance headroom** beyond the $41.67\,\text{MHz}$ baseline specification!
