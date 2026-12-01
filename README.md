[README.md](https://github.com/user-attachments/files/35682174/README.md)
# 8-bit Barrel Shifter: CMOS Full-Custom Design in Cadence Virtuoso

Full-custom design of an **8-bit barrel shifter** built hierarchically from a **CMOS 2:1 multiplexer**, in a 0.18 µm process using **Cadence Virtuoso**.
The project goes from transistor sizing through schematic, symbol, testbench and simulation, then on to physical layout with **DRC, LVS and PEX** verification.

> Course project: Electrical & Computer Engineering, Ben-Gurion University of the Negev.
> Done together with Eden Cohen.

**Design hierarchy**

```
MUX 2:1 (transistor level) ──▶ MUX 4:1 ──▶ MUX 8:1 ──▶ 8-bit Barrel Shifter
```

| Block | Schematic | Simulation | Layout | DRC | LVS | PEX |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| MUX 2:1 | ✅ | ✅ | ✅ | ✅* | ✅ | ✅ |
| MUX 4:1 | ✅ | — | ✅ | ✅* | ✅ | — |
| MUX 8:1 | ✅ | — | ✅ | ✅* | ✅ | — |
| Barrel Shifter | ✅ | ✅ | ⚠️ not completed | — | — | — |

\* The DRC flags that remain are metal/area density rules (fab fill requirements), not geometry errors in the circuit.

---

## Part A: CMOS 2:1 MUX

### Design approach
We derived the gate with the **scissor method**: first the NMOS pull-down network (PDN), then its dual PMOS pull-up network (PUN), where series connections become parallel and parallel become series. The core has two conduction paths, one per input. Each path is two transistors in series, one gated by the select signal and one by the data input. An input inverter generates `S̄`, and an output inverter restores the logic levels and gives the output its drive strength.

### Transistor sizing
- **PMOS/NMOS ratio:** β_opt = µn/µp ≈ 3.4, which balances rise and fall times.
- **Series-stack compensation:** each core path has 2 transistors in series (R_path ≈ 2R), so core widths are doubled relative to the reference inverter (Wn,inv = 0.42 µm).

| Device | W | L | Rationale |
|---|---|---|---|
| Core NMOS (PDN) | 0.84 µm | 0.18 µm | 2 × Wn,inv |
| Core PMOS (PUN) | 2.85 µm | 0.18 µm | β_opt × 2 × Wn,inv |
| Inverter NMOS | 0.42 µm | 0.18 µm | reference inverter |
| Inverter PMOS | 1.43 µm | 0.18 µm | β_opt × Wn,inv |

### Schematic & symbol

| Transistor-level schematic | Symbol |
|---|---|
| ![MUX2 schematic](images/mux2/01_schematic.png) | ![MUX2 symbol](images/mux2/02_symbol.png) |

### Functional simulation
Testbench: VDD = 1.8 V, C_L = 100 fF, pulse on `S`, transient analysis.

![MUX2 testbench](images/mux2/03_testbench.png)

| IN0 = 0, IN1 = 1.8 V (output follows S) | IN0 = 1.8 V, IN1 = 0 (output follows S̄) |
|---|---|
| ![](images/mux2/04_transient_in0_0_in1_1v8.png) | ![](images/mux2/05_transient_in0_1v8_in1_0.png) |

### Propagation & contamination delay
Measured with the ADE calculator `delay()` function at the 50 % point (0.9 V), from `SEL` to `OUT`:

| Parameter | Schematic | Post-layout (PEX) |
|---|---|---|
| tpLH | 360.8 ps | 367.1 ps |
| tpHL | 424 ps | 430.1 ps |
| **Tpd** = max(tpLH, tpHL) | **424 ps** | **430.1 ps** |
| **Tcd** = min(tpLH, tpHL) | **360.8 ps** | **367.1 ps** |

The falling transition is slightly slower than the rising one, so the discharge path sets Tpd. After extraction, parasitic capacitance adds about 6 ps to each transition.

### Layout & verification
The layout was planned with a **stick diagram**. We used **diffusion sharing** and several metal layers so the cell would be compact and easy to tile as the building block for the barrel shifter. Cell height and power-rail width follow the cell-library guidelines.

![MUX2 layout](images/mux2/06_layout.png)

| DRC | LVS (clean match) |
|---|---|
| ![](images/mux2/07_drc.png) | ![](images/mux2/08_lvs.png) |

**PEX:** extracted per-net parasitic R/C:

![PEX](images/mux2/09_pex_parasitics.png)

---

## Part B: 8-bit Barrel Shifter

### Architecture
The shifter is a **logarithmic (3-stage) barrel shifter**. Each stage is a row of 2:1 MUXes controlled by one select bit:

| Stage | Select | Shift |
|---|---|---|
| 1 | S2 | 4 |
| 2 | S1 | 2 |
| 3 | S0 | 1 |

Combining `S[2:0]` gives any shift amount from 0 to 7.

![Barrel shifter architecture](images/barrel_shifter/01_architecture_3_stages.png)

In the actual implementation we built the design hierarchically: **MUX 2:1 → MUX 4:1 → MUX 8:1**. Each of the 8 outputs is then an 8:1 MUX that picks one of the shifted versions of the input.

| MUX 4:1 from 2:1 MUXes | MUX 8:1 from 4:1 + 2:1 |
|---|---|
| ![](images/barrel_shifter/02_mux4_block_diagram.png) | ![](images/barrel_shifter/03_mux8_block_diagram.png) |

![Barrel shifter from 8× MUX 8:1](images/barrel_shifter/04_barrel_from_mux8_diagram.png)

### Schematics & symbols

| MUX 4:1 schematic | MUX 4:1 symbol |
|---|---|
| ![](images/barrel_shifter/05_mux4_schematic.png) | ![](images/barrel_shifter/06_mux4_symbol.png) |

| MUX 8:1 schematic | MUX 8:1 symbol |
|---|---|
| ![](images/barrel_shifter/07_mux8_schematic.png) | ![](images/barrel_shifter/08_mux8_symbol.png) |

**Barrel shifter schematic (8 × MUX 8:1):**

![](images/barrel_shifter/09_barrel_schematic_a.png)
![](images/barrel_shifter/10_barrel_schematic_b.png)

<p align="center"><img src="images/barrel_shifter/11_barrel_symbol.png" width="350"></p>

### Testbench & simulation
Data inputs and select lines are driven by DC sources, and each output `q0`–`q7` is loaded with an identical capacitor. The input word was `00000001`. Shift amounts of 2 and 3 produced the expected outputs, `01000000` and `00100000` respectively.

![Barrel shifter testbench](images/barrel_shifter/12_testbench.png)

![Barrel shifter transient](images/barrel_shifter/13_transient.png)

### Layout

**MUX 4:1:** three MUX 2:1 cells abutted on shared VDD/GND rails:

![](images/barrel_shifter/14_mux4_layout.png)
![](images/barrel_shifter/15_mux4_layout_top.png)

| DRC | LVS (clean match) |
|---|---|
| ![](images/barrel_shifter/16_mux4_drc.png) | ![](images/barrel_shifter/17_mux4_lvs.png) |

**MUX 8:1:** seven MUX 2:1 cells in a single row:

![](images/barrel_shifter/18_mux8_layout.png)

| DRC | LVS (clean match) |
|---|---|
| ![](images/barrel_shifter/19_mux8_drc.png) | ![](images/barrel_shifter/20_mux8_lvs.png) |

### Status & lessons learned
The full barrel-shifter layout, which places and routes 8 MUX 8:1 instances, was **not completed**. The logic connectivity was clear from the schematic. The hard part was routing the large number of crossing interconnects while keeping the layout readable and DRC-clean. Because the top-level layout was unfinished, DRC/LVS/PEX and post-layout timing were not run for the full shifter.

Taking it further, we would build it with the 3-stage log-shifter topology (24 MUX 2:1 in a regular 8 × 3 array) rather than 8 × MUX 8:1. The regular array has short, predictable routing channels between stages and far fewer wires.

---

## Tools
- Cadence Virtuoso: Schematic, Symbol and Layout editors
- Spectre / ADE (transient analysis, calculator `delay()` measurements)
- Calibre: DRC, LVS, PEX
- 0.18 µm CMOS process, VDD = 1.8 V
