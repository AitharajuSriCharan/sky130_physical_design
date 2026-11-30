# Module 08: Global & Detailed Routing (TritonRoute)

**Author:** Sri Charan Aitharaju  
**Repository:** [sky130_physical_design](https://github.com/AitharajuSriCharan/sky130_physical_design)  
**Target ASIC:** `picorv32a` (Claire Wolf's RV32IMC 32-bit RISC-V Core)  
**Technology Node:** SkyWater 130nm Standard-Cell High-Density (`sky130_fd_sc_hd`)  
**Design Environment:** OpenLane v1.0.2 / OpenROAD (FastRoute & TritonRoute)  

---

## 1. Executive Summary

Following successful Clock Tree Synthesis (CTS), all 9,624 standard cells, 1,596 flip-flops, and 229 clock buffers were placed and legalized. In **Module 08**, we resolved the complete physical interconnect problem by executing **Global Routing (FastRoute)** and **Detailed Routing (TritonRoute)** across the 5 metal interconnect layers of the SkyWater 130nm process (`li1`, `met1`, `met2`, `met3`, `met4`, `met5`).

TritonRoute solved the multi-layer routing maze, connecting **10,263 electrical nets** and **35,796 subcell instances** over **92,982 physical vias** and **$659,669\,\mu\text{m}$ (65.96 cm)** of interconnect wire. Detailed routing achieved complete physical signoff with **`0 DRC Violations`** (zero shorts, zero spacing conflicts, zero cut violations).

---

## 2. The Two-Stage Routing Architecture

```
       +-------------------------------------------------------------+
       |   Placed & Clock-Buffered Layout (results/cts/picorv32a.def) |
       +------------------------------+------------------------------+
                                      |
                                      v
       +-------------------------------------------------------------+
       |  1. Filler Cell Insertion (ins_fill_cells)                  |
       |     • Populates gaps with sky130_fd_sc_hd__fill_*           |
       |     • Maintains N-well and P-substrate bias continuity      |
       |     • Bridges VPWR (1.8V) and VGND rails across all rows    |
       +------------------------------+------------------------------+
                                      |
                                      v
       +-------------------------------------------------------------+
       |  2. Global Routing (FastRoute / OpenROAD)                   |
       |     • 3D coarse grid partitioning into G-Cells              |
       |     • Congestion estimation across met1 to met5             |
       |     • Generates collision-free routing guides (.guide)      |
       |     • OpenROAD automated antenna diode insertion            |
       +------------------------------+------------------------------+
                                      |
                                      v
       +-------------------------------------------------------------+
       |  3. Detailed Routing (TritonRoute)                          |
       |     • Negotiated-congestion rip-up and re-route algorithm   |
       |     • Track-by-track wire placement along tracks.info       |
       |     • Foundry DRC rule enforcement (spacing, min-area, EOL) |
       +------------------------------+------------------------------+
                                      |
                                      v
       +-------------------------------------------------------------+
       |  Fully Routed Silicon Core (results/routing/picorv32a.def)  |
       |  • 35,796 subcells  • 10,263 nets  • 92,982 vias  • 0 DRC   |
       +-------------------------------------------------------------+
```

---

## 3. Detailed Routing Execution & Silicon Metrics

From completed log `26-detailed.log`:
```text
[INFO DRT-0198] Complete detail routing.
Total wire length = 659669 um.
Total wire length on LAYER li1 = 0 um.
Total wire length on LAYER met1 = 204559 um.
Total wire length on LAYER met2 = 236224 um.
Total wire length on LAYER met3 = 142223 um.
Total wire length on LAYER met4 = 65380 um.
Total wire length on LAYER met5 = 11281 um.
Total number of vias = 92982.
Up-via summary (total 92982):
------------------------
 FR_MASTERSLICE        0
            li1    36305
           met1    45941
           met2     8069
           met3     2474
           met4      193
------------------------
                   92982
[INFO DRT-0267] cpu time = 02:09:34, elapsed time = 01:09:57
[INFO]: No DRC violations after detailed routing.
```

### 3.1 Interconnect Layer Datasheet

| Metal Layer | Preferred Direction | Pitch ($\mu\text{m}$) | Total Routed Wire Length ($\mu\text{m}$) | Routed Length (cm) | Primary Function |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`li1` (Local Interconnect)** | Mixed | 0.34 / 0.46 | Pin Contacts | — | Cell internal pin connections |
| **`met1`** | Horizontal | 0.34 | **$204,559\,\mu\text{m}$** | $20.45\,\text{cm}$ | Standard cell intra-row routing & power rails |
| **`met2`** | Vertical | 0.46 | **$236,224\,\mu\text{m}$** | $23.62\,\text{cm}$ | Main signal distribution tracks |
| **`met3`** | Horizontal | 0.68 | **$142,223\,\mu\text{m}$** | $14.22\,\text{cm}$ | Inter-module long-distance routing |
| **`met4`** | Vertical | 0.92 | **$65,380\,\mu\text{m}$** | $6.54\,\text{cm}$ | Low-resistance clock and bus routing |
| **`met5`** | Horizontal | 1.80 | **$11,281\,\mu\text{m}$** | $1.13\,\text{cm}$ | Top metal power grid & global clock spine |
| **Total Interconnect** | — | — | **$659,669\,\mu\text{m}$** | **$65.96\,\text{cm}$** | **Complete Microprocessor Routing** |

---

## 4. Physical Layout Verification in Magic VLSI

```bash
cd /home/aravi/OpenLane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/routing/
magic -T /home/aravi/.ciel/sky130A/libs.tech/magic/sky130A.tech \
      lef read ../../tmp/merged.nom.lef \
      def read picorv32a.def &
```

### 4.1 DEF Ingestion & Net Database in Magic
![Magic DEF Ingestion](./images/01_magic_def_read_tkcon.jpg)

* **Processed Instances:** **35,796 subcell instances total** (including placed logic, clock buffers, decaps, well taps, and inserted filler cells).
* **Processed Nets:** **10,263 nets total** (100% routed across metal layers).
* **Pins Connected:** **411 I/O pins**.

### 4.2 Full Silicon Core Routed View
![Magic Routed Core](./images/02_magic_routed_core_full_view.jpg)

* **Physical Die Dimensions:** $557\,\mu\text{m} \times 568\,\mu\text{m}$ ($546\,\mu\text{m} \times 544\,\mu\text{m}$ core area).
* **DRC Status:** Clean **`[✔ DRC]`** verification banner.

### 4.3 Zoomed View: Filler Cells & Power Rail Continuity
![Magic Zoomed Filler and Routes](./images/03_magic_zoomed_filler_and_routes.jpg)

* **Filler Cell Verification:** Empty row gaps seamlessly populated by `FILLER_0_108_548`, `FILLER_0_108_560`, `FILLER_0_105_571` (`sky130_fd_sc_hd__fill_*`).
* **Power Continuity:** `VPWR` and `VGND` rails bridged cleanly across all rows.
* **Flip-Flop Integration:** DFFs (`_16875_`, `_16876_`, `_16682_`) and clock trunk buffers (`clkbuf_leaf_29_clk`, `clkbuf_leaf_76_clk`) interconnected with multi-layer routing tracks.

---

## 5. How to Reproduce Routing in OpenLane

```tcl
# Inside OpenLane interactive shell (%):
package require openlane
source /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/config.tcl

# Define layer stack and multi-corner resizer models:
set ::env(PWD) [pwd]
set ::env(TECH_METAL_LAYERS) [list li1 met1 met2 met3 met4 met5]
set ::env(RSZ_LIB) [list $::env(LIB_SYNTH)]
set ::env(RSZ_LIB_FASTEST) [list $::env(LIB_FASTEST)]
set ::env(RSZ_LIB_SLOWEST) [list $::env(LIB_SLOWEST)]
set ::env(CURRENT_DEF) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/cts/picorv32a.def
set ::env(CURRENT_ODB) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/cts/picorv32a.odb
set ::env(CURRENT_SDC) /openlane/designs/picorv32a/runs/RUN_2026.11.20_06.07.38/results/cts/picorv32a.sdc

# Run Global & Detailed Routing:
run_routing
```
