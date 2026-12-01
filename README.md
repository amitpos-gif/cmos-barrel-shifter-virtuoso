[README.md](https://github.com/user-attachments/files/35682915/README.md)
# 8-bit Barrel Shifter: CMOS Design in Cadence Virtuoso

A hierarchical CMOS design of an **8-bit barrel shifter** in a 0.18 µm process using **Cadence Virtuoso**. The design flow goes from a transistor-level inverter, through a custom 2:1 multiplexer, up to the full shifter. Each block was taken through schematic, simulation and layout, with DRC, LVS and PEX verification.

> Course project at Ben-Gurion University of the Negev (Electrical & Computer Engineering), done together with Eden Cohen.

```
Inverter ──▶ MUX 2:1 ──▶ MUX 4:1 ──▶ MUX 8:1 ──▶ 8-bit Barrel Shifter
```

**Tools:** Cadence Virtuoso (Schematic, Layout, ADE), Spectre, Calibre (DRC / LVS / PEX)

---

## 1. Inverter & Buffer

This is the basic building block. The inverter was sized for a balanced switching point (β = Wp/Wn ≈ 3.4) and drawn on a standard cell template with shared power rails.

| Inverter schematic | Inverter layout |
|---|---|
| ![](inverter_buffer/01_inverter_schematic.png) | <img src="inverter_buffer/03_inverter_layout.png" width="300"> |

A buffer was laid out in two styles: **full-custom**, drawn from individual transistors, and **cell-based**, built from two instances of the inverter cell.

| Full-custom | Cell-based |
|---|---|
| ![](inverter_buffer/05_buffer_full_custom_layout.png) | ![](inverter_buffer/06_buffer_cell_based_layout.png) |

## 2. CMOS 2:1 Multiplexer

A static CMOS MUX designed at transistor level with complementary pull-up and pull-down networks. Transistors were sized to compensate for the series stacks and to balance rise and fall times. This MUX is the base cell of the whole shifter.

| Schematic | Symbol |
|---|---|
| ![](mux2/01_schematic.png) | ![](mux2/02_symbol.png) |

**Simulation:** the output follows the selected input.

![](mux2/04_transient_in0_0_in1_1v8.png)

**Layout:** a compact cell with diffusion sharing, verified with DRC, LVS and parasitic extraction. Propagation delay is about 0.43 ns at a 100 fF load.

![](mux2/06_layout.png)

| LVS | PEX |
|---|---|
| ![](mux2/08_lvs.png) | ![](mux2/09_pex_parasitics.png) |

## 3. 8-bit Barrel Shifter

The shifter rotates an 8-bit word by any amount from 0 to 7, selected by `S[2:0]`. It is built hierarchically from the MUX cell: MUX 2:1 → MUX 4:1 → MUX 8:1, and then 8 × MUX 8:1 for the full shifter.

![](barrel_shifter/01_architecture_3_stages.png)

| MUX 4:1 | MUX 8:1 |
|---|---|
| ![](barrel_shifter/02_mux4_block_diagram.png) | ![](barrel_shifter/03_mux8_block_diagram.png) |

**Schematic:**

![](barrel_shifter/09_barrel_schematic_a.png)
![](barrel_shifter/10_barrel_schematic_b.png)

**Testbench & simulation:**

![](barrel_shifter/12_testbench.png)
![](barrel_shifter/13_transient.png)

**Layout of the MUX 4:1 and MUX 8:1 blocks:** the MUX cells are tiled on shared VDD/GND rails.

![](barrel_shifter/14_mux4_layout.png)
![](barrel_shifter/18_mux8_layout.png)
