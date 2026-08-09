# Project-VLSI-Digital-Circuit-Design: Custom VLSI State Machine Design

## Project Overview

This repository contains the complete bottom-up VLSI design of a custom Finite State Machine. The project was developed down to the transistor level using the **Electric VLSI Design System** and simulated using **LTspice** targeting a **90nm CMOS technology node** (`90nmL7.lib`). 

The design process includes full schematic capture, custom physical layout, and rigorous verification for every standard cell and higher-level module.

---

## FSM Specifications

The state machine transitions between five distinct states based on two inputs (`a` and `b`):
* **States:** `000`, `001`, `011`, `101`, `110`
* **Implementation Strategy:** The FSM logic is implemented using **D Flip-Flops** for state retention and **8:1 Multiplexers** (constructed purely from 2:1 MUXes) for the next-state combinational logic.

---

## Component Hierarchy (Bottom-Up Design)

The project is built hierarchically. Every cell includes its own schematic (`.sch`), layout (`.lay`), and icon (`.ic`) views:

1. **CMOS Inverter (`inv`):** The foundational logic gate utilizing 90nm NMOS and PMOS models.
2. **Transmission Gate (`tgate`):** Built using parallel NMOS and PMOS transistors.
3. **D-Latch (`dlatch`):** Constructed using transmission gates and inverters.
4. **D Flip-Flop (`dff`):** A master-slave edge-triggered flip-flop created by cascading two D-Latches.
5. **2:1 Multiplexer (`mux21`):** Built using transmission gates and an inverter for the selector signal.
6. **8:1 Multiplexer (`mux81`):** A tree structure constructed entirely by cascading 2:1 Multiplexers.
7. **2-Input NAND (`nand2`):** Standard complementary CMOS logic gate included in the cell library.
8. **State Machine (`fsm`):** The top-level design integrating 3 D Flip-Flops, 3 8:1 Multiplexers, and inverters.

---

## Verification & Simulation

All cells have been thoroughly tested and verified to ensure manufacturing compliance and functional correctness:

* **Design Rule Check (DRC):** All layouts pass spacing, area, and extension rules with 0 errors.
* **Network Consistency Check (NCC / LVS):** The physical layouts match the schematics perfectly (exports, topologies, and sizes match) across all hierarchy levels.
* **Antenna Checks:** All metal and polysilicon layers pass antenna rules.
* **Transient Simulation:** The logic behavior of every cell—from the basic inverter to the top-level FSM—has been validated in the time domain using LTspice `.tran` directives.

---

## Repository Structure

* `Proiect PCDVLSI_Bocioancă Alexandru.pdf`: Comprehensive documentation including state diagrams, schematics, custom layouts, SPICE netlists, transient waveform plots, and verification logs (DRC/NCC).
* **Electric VLSI Database:** Contains the raw design data (schematics, icons, layouts, and testbenches) for all hierarchical cells (e.g., `inv`, `tgate`, `dlatch`, `dff`, `mux21`, `mux81`, `fsm`).

---

## How to Use

1. Clone the repository to your local machine.
2. Open the project library file in the **Electric VLSI Design System**[cite: 8].
3. Ensure you have the `90nmL7.lib` SPICE model library configured in your LTspice path (e.g., `C:\Electric\90nmL7.lib`) to run the simulations successfully[cite: 9].
4. Open the `test_*` schematic cells to run the pre-configured SPICE simulations[cite: 8, 9].
