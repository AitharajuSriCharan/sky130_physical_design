# Day 6 (Module 06): Custom Standard Cell Engineering & Silicon Characterization
**Author:** Sri Charan Aitharaju  
**Process Technology:** SkyWater 130nm CMOS (`sky130A`)  
**Standard Cell Class:** High-Density (`sky130_fd_sc_hd`, 8-Track Architecture)  

---

## 1. The Silicon Foundation: Transistor Physics in Plain English

A digital CMOS inverter consists of two complementary MOSFETs working in tandem:
* **PMOS (Pull-Up Network):** Connected between the Power Rail (`VPWR` = 1.8V) and Output (`Y`). Turns ON when input is LOW (0V).
* **NMOS (Pull-Down Network):** Connected between the Ground Rail (`VGND` = 0V) and Output (`Y`). Turns ON when input is HIGH (1.8V).

```
                 VPWR (1.8V)
                     │
               ┌─────┴─────┐
               │   PMOS    │  (Pull-up: charges output capacitor to 1.8V)
         A ────┤  Wp = 1.0 │
               └─────┬─────┘
                     ├───► Output Y (Cload = 20fF)
               ┌─────┴─────┐
         A ────┤   NMOS    │  (Pull-down: discharges output capacitor to 0V)
               │  Wn = 0.65│
               └─────┬─────┘
                     │
                 VGND (0V)
```

### Why is PMOS Drawn Wider than NMOS ($W_p > W_n$)?
1. **Carrier Mobility Asymmetry:**  
   In silicon, electrons (NMOS charge carriers) travel through the conduction band with mobility $\mu_n \approx 500\text{--}600\,\text{cm}^2/\text{V}\cdot\text{s}$.  
   Holes (PMOS charge carriers) travel through valence band vacancy hopping with mobility $\mu_p \approx 200\text{--}250\,\text{cm}^2/\text{V}\cdot\text{s}$.  
   $$\frac{\mu_n}{\mu_p} \approx 2.5$$
2. **Current Balancing:**  
   Drain current is directly proportional to mobility: $I_{dsat} \propto \mu \cdot \frac{W}{L}$.  
   To prevent sluggish rise times ($t_r$) and ensure a symmetrical switching threshold ($V_M \approx \frac{V_{DD}}{2} = 0.9\text{V}$), the PMOS channel width must be made wider than the NMOS channel ($W_p = 1.0\,\mu\text{m}$ vs $W_n = 0.65\,\mu\text{m}$).

### What is Latch-Up and How Do We Prevent It?
* **The Hazard:** The sandwich of $p^+$ (PMOS source) $\to$ $n\text{-well}$ $\to$ $p\text{-substrate}$ $\to$ $n^+$ (NMOS source) forms a parasitic Silicon Controlled Rectifier (SCR / thyristor). A substrate noise spike can trigger this SCR, creating a permanent dead-short between $V_{DD}$ and Ground, burning out the chip.
* **The Solution:** Surrounding transistors with **Well Taps** ($n^+$ in N-Well tied to `VPWR`) and **Substrate Taps** ($p^+$ in P-Substrate tied to `VGND`) clamps body potentials and prevents the parasitic bipolars from turning on.

---

## 2. Standard Cell Architecture: The Two Golden Rules

Automated place-and-route tools (like TritonRoute) do not route randomly; they follow a predefined highway grid called **Tracks** defined in `tracks.info`:

$$\text{Local Interconnect (li1)}: \text{X-Pitch} = 0.46\,\mu\text{m} \ (\text{Offset } 0.23\,\mu\text{m}), \quad \text{Y-Pitch} = 0.34\,\mu\text{m} \ (\text{Offset } 0.17\,\mu\text{m})$$

### The 8-Track Unit Standard Cell
The standard cell row height is locked to **8 vertical track pitches**:
$$\text{Cell Height} = 8 \times 0.34\,\mu\text{m} = \mathbf{2.720\,\mu\text{m}}$$
$$\text{Cell Width} = 3 \times 0.46\,\mu\text{m} = \mathbf{1.380\,\mu\text{m}}$$

### The Two Golden Rules:
1. **Rule 1 (Pin-on-Grid Alignment):** Cell input and output pins must sit directly on routing track intersections so the router can drop vias with zero DRC errors.
2. **Rule 2 (Boundary Multiples):** Cell width must be an exact integer multiple of horizontal track pitch ($0.46\,\mu\text{m}$), and height an integer multiple of vertical track pitch ($0.34\,\mu\text{m}$).

### Mathematical Proof of Pin Alignment:
Track position equation: $Y(N) = 0.17\,\mu\text{m} + (N \times 0.34\,\mu\text{m})$

| Pin Port | Physical Coordinates | Pin Center ($Y$) | Assigned Track | Mathematical Target | Grid Error |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Input `A`** | $(0.36\,\mu\text{m}, 1.11\,\mu\text{m}) \to (0.53\,\mu\text{m}, 1.27\,\mu\text{m})$ | $\mathbf{1.190\,\mu\text{m}}$ | **Track 3** ($N=3$) | $0.17 + (3 \times 0.34) = \mathbf{1.190\,\mu\text{m}}$ | $\mathbf{0.000\,\mu\text{m}}$ |
| **Output `Y`** | $(0.82\,\mu\text{m}, 1.44\,\mu\text{m}) \to (0.99\,\mu\text{m}, 1.62\,\mu\text{m})$ | $\mathbf{1.530\,\mu\text{m}}$ | **Track 4** ($N=4$) | $0.17 + (4 \times 0.34) = \mathbf{1.530\,\mu\text{m}}$ | $\mathbf{0.000\,\mu\text{m}}$ |

*Pins `A` and `Y` sit in the neutral center corridor between the PMOS and NMOS transistors, separated by exactly one track pitch ($0.34\,\mu\text{m}$), preventing routing shorts.*

---

## 3. Magic VLSI Layout & Parasitic Extraction

### Checking Design Rules
In the Magic `tkcon` console:
```tcl
drc count
```
**Result:** `Total DRC errors found: 0` (Clean foundry rule compliance).

### Silicon Parasitic Extraction Commands
```tcl
extract all
ext2spice cthresh 0 rthresh 0
ext2spice
```
* `extract all`: Translates 2D polygons into an electrical connectivity file (`.ext`).
* `ext2spice cthresh 0 rthresh 0`: Forces Magic to extract **every sub-femtofarad parasitic capacitance** without filtering.
* `ext2spice`: Generates the industry-standard SPICE netlist: **`sky130_sricharan_inv.spice`**.

### Extracted Transistor Netlist
```spice
.subckt sky130_sricharan_inv A VGND VNB VPB VPWR Y
X1000 Y A VPWR VPB sky130_fd_pr__pfet_01v8 w=1.00um l=0.15um ad=0.26p pd=2.52u as=0.26p ps=2.52u
X1001 Y A VGND VNB sky130_fd_pr__nfet_01v8 w=0.65um l=0.15um ad=0.17p pd=1.82u as=0.17p ps=1.82u

C0 VPWR VGND 0.01fF
C1 VPWR Y    0.26fF
C4 A    VGND 0.06fF
C5 A    Y    0.14fF   <-- Overlap Miller Capacitance (Poly gate over drain diffusion)
C7 VGND Y    0.20fF
C8 Y    VNB  0.17fF
.ends
```

---

## 4. SPICE Characterization in `ngspice` (Demystifying Every Line)

The inverter was simulated in `ngspice` with $V_{DD} = 1.80\,\text{V}$, load $C_L = 20\,\text{fF}$, and SkyWater BSIM4 typical models (`sky130.lib.spice tt`).

### Line-by-Line Terminal Output Breakdown:
1. **`TEMP = 27.000000`:** Room temperature standard simulation ($300.15\,\text{K}$).
2. **`Initial Transient Solution (t = 0)`:**
   * `in = 0.0V`, `out = 1.8V`: Inverter correctly outputs HIGH when input is LOW.
   * `vdd#branch = -1.916e-12 A`: **$1.9\,\text{pA}$ (picoamperes)** quiescent static leakage current! Proves CMOS consumes virtually zero power while idle.
3. **`No. of Data Rows : 4026`:** Number of dynamic numerical time steps solved between 0 and 4.0 ns.
4. **`t_pdf = 7.745060e-11` ($\mathbf{77.45\,\text{ps}}$):**  
   **Fall Propagation Delay:** Time for the **NMOS transistor** to discharge the $20\,\text{fF}$ load from 1.8V to 0.9V (50% point).
5. **`t_pdr = 1.274810e-10` ($\mathbf{127.48\,\text{ps}}$):**  
   **Rise Propagation Delay:** Time for the **PMOS transistor** to charge the $20\,\text{fF}$ load from 0V to 0.9V (50% point).  
   *Notice $t_{pdR} > t_{pdF}$ due to the lower hole mobility $\mu_p$.*
6. **`t_fall_slew = 1.130453e-10` ($\mathbf{113.05\,\text{ps}}$):** Fall transition time ($90\% \to 10\%$, $1.62\,\text{V} \to 0.18\,\text{V}$).
7. **`t_rise_slew = 2.386560e-10` ($\mathbf{238.66\,\text{ps}}$):** Rise transition time ($10\% \to 90\%$, $0.18\,\text{V} \to 1.62\,\text{V}$).

### DC Voltage Transfer Characteristic (VTC):
* **Switching Threshold ($V_M$):** Voltage where $V_{in} = V_{out}$.  
  $$\text{Measured } V_M = \mathbf{0.853\,\text{V}}$$
  $$\text{Ideal Target } \frac{V_{DD}}{2} = 0.900\,\text{V} \implies \Delta V = -47\,\text{mV} \ (-2.6\%)$$
  *Confirms balanced noise margins ($NM_L, NM_H$) and robust noise immunity.*

---

## 5. Physical Library Abstract (`sky130_sricharan_inv.lef`)

Using Magic's LEF streaming engine, the cell abstract was exported:
```tcl
lef write sky130_sricharan_inv.lef
```

### Verified LEF Properties:
* **Class:** `CORE`
* **Site:** `unithd` (Sky130 High Density standard cell placement site)
* **Bounding Box:** $1.380\,\mu\text{m} \times 2.720\,\mu\text{m}$ ($3\times$ tracks wide, $8\times$ tracks high)
* **Pins:** `A` (Input signal), `Y` (Output signal), `VPWR` (Power abutment), `VGND` (Ground abutment)
* **Status:** 100% compliant and ready for automated placement in Claire Wolf's 32-bit RISC-V SoC (`picorv32a`)!

---

## 6. Quick Hands-On Command Cheat Sheet

| Purpose | Tool | Exact Command |
| :--- | :--- | :--- |
| **Launch Magic** | Linux Bash | `magic -T sky130A.tech sky130_sricharan_inv.mag &` |
| **Set Routing Grid** | Magic `tkcon` | `grid 0.46um 0.34um 0.23um 0.17um` |
| **Snap Box to Pin** | Magic `tkcon` | `goto A` then `box` (or `goto Y`) |
| **Run DRC Check** | Magic `tkcon` | `drc count` |
| **Extract SPICE** | Magic `tkcon` | `extract all` $\to$ `ext2spice cthresh 0 rthresh 0` $\to$ `ext2spice` |
| **Export LEF** | Magic `tkcon` | `lef write sky130_sricharan_inv.lef` |
| **Run Dynamic SPICE** | Linux Bash | `ngspice spice/sim_char.spice` |
| **Plot Waveform** | `ngspice` prompt | `plot v(in) v(out)` |
| **Run DC VTC** | Linux Bash | `ngspice spice/sim_vtc.spice` |
| **Plot VTC Curve** | `ngspice` prompt | `plot v(out) vs v(in)` |

---
*End of Day 6 Lecture & Lab Reference Notes*
