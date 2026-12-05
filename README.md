# Cement_Clinker_Plant_Control
# Dynamic Process Control of an Integrated Cement Clinker Production Line

A full-plant dynamic simulation and multi-loop process control system for a modern dry-process cement clinker production line, modeled and validated in **MATLAB/Simulink**. 

This project translates steady-state industrial mass and energy balances into a coupled, closed-loop dynamic digital twin—regulating temperature, combustion stoichiometry, and heat recovery across four interconnected thermal units.

---

## 📋 Project Overview & Process Basis

Modern cement manufacturing is an energy-intensive, strongly coupled thermal process. Because hot gases and solids flow counter-currently and waste heat is recovered from the grate cooler back into the rotary kiln and precalciner, disturbances in any single unit propagate across the entire plant.

* **Production Basis:** **31.61 kg/s** (~2,730 tonnes/day) clinker production with **52.41 kg/s** raw meal feed (anchored to published industrial process integration studies by *Ozcan et al., 2013 & 2014*).
* **Fuel Split:** Dual-fuel firing using **coal** (`2.26 kg/s`, LHV = `26.6 MJ/kg`) in the precalciner and **petroleum coke** (`1.18 kg/s`, LHV = `32.8 MJ/kg`) in the rotary kiln.
* **Simulation Solver:** Variable-step stiff solver (`ode15s`) over a `2500 s` horizon to capture both fast gas-phase combustion dynamics (`4–12 s`) and slow refractory-lined rotary kiln thermal inertia (`300 s`).

---

## 🎛️ Control Architecture

Four primary control loops are designed using First-Order Plus Dead Time (FOPDT) transfer functions derived from unsteady energy balances and combustion stoichiometry:

| Loop | Process Unit | Controlled Variable (CV) | Manipulated Variable (MV) | Setpoint | Control Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **L1** | **Precalciner** | Calciner Gas/Solid Temp | Coal Mass Flow (`kg/s`) | **915 °C** | **Cascade PI** (Outer Temp + Inner Feeder Flow) |
| **L3** | **Rotary Kiln** | Burning-Zone Temp | Petcoke Mass Flow (`kg/s`) | **1450 °C** | **Cascade PI** (Outer Temp + Inner Feeder Flow) |
| **L4** | **Combustion System** | Flue-Gas Excess $O_2$ | Combustion-Air Flow (`kg/s`) | **2.05 vol%** ($\lambda = 1.10$) | **2-Branch AFR Feedforward + PI $O_2$ Trim** |
| **L5** | **Grate Cooler** | Clinker Outlet Temp | Cooling-Air Fan Speed (`kg/s`) | **60 °C** | **Reverse-Acting Cascade PI** |

### Key Cross-Unit Couplings Integrated
* **Fuel-to-Air Feedforward (`L1` & `L3` $\rightarrow$ `L4`):** Real-time coal and petcoke flow rates feed directly into Loop L4's stoichiometric Air-to-Fuel Ratio (AFR) blocks (`9.548` for coal, `12.32` for petcoke) to adjust air supply instantaneously before flue-gas $O_2$ deviates.
* **Thermal & Material Interactions (`L1` $\leftrightarrow$ `L3` $\leftrightarrow$ `L5`):** Hot kiln exit gas carries sensible heat into the precalciner (`L3` $\rightarrow$ `L1`), hot clinker discharge transfers thermal load to the grate cooler (`L3` $\rightarrow$ `L5`), and cooler heat recovery modulates secondary and tertiary combustion air temperatures (`L5` $\rightarrow$ `L1` & `L3`).

---

## 🏗️ Simulink Model Architecture

![Integrated Simulink Block Diagram](integrated_diagram.png)

*(Note: Ensure the image filename above matches the exact `.png` filename you upload to your repository.)*

### Subsystems Included (`PIC_PBL.slx`)
1. **`Loop_L1_Precalciner`:** Models suspension heating ($\tau = 60\text{ s}$), endothermic calcination load, and raw-meal feed/temperature disturbances.
2. **`Loop_L3_Kiln`:** Models heavy rotary kiln thermal inertia ($\tau = 300\text{ s}$) and transport dead time ($\theta = 30\text{ s}$).
3. **`Loop_L4_Combustion`:** Computes actual vs. stoichiometric air requirements across both fuel branches and regulates flue-gas $O_2$ ($\theta = 5\text{ s}$ analyzer lag).
4. **`Loop_L5_Cooler`:** Models moving clinker-bed cooling ($\tau = 80\text{ s}$, $\theta = 10\text{ s}$) with negative process gain ($K_p = -2.15\ ^\circ\text{C}/(\text{kg/s})$).

---

## 📈 Key Simulation Results

* **Closed-Loop Stability:** When all four loops are coupled together, initial startup transients and inter-unit thermal ripples damp out smoothly, settling all process variables onto their exact design setpoints with zero steady-state offset.
* **Disturbance Rejection:** Under step disturbances in raw-meal feed rate (`+5%`), inlet meal temperature (`-20 °C`), and clinker discharge surges (`+10%`), the cascade PI and feedforward-trim controllers reject thermal deviations while maintaining excess air at `10%` ($\lambda = 1.10$).
* ### Closed-Loop Disturbance & Regulation Responses

| **Loop L1: Precalciner Temperature (915 °C)** | **Loop L3: Rotary Kiln Temperature (1450 °C)** |
| :---: | :---: |
| ![Loop L1 Response](disturbance_response.png) | ![Loop L3 Response](disturbance_response_L3.png) |
| **Loop L4: Combustion Air & Flue-Gas O₂ (2.05%)** | **Loop L5: Grate Cooler Outlet Temp (60 °C)** |
| ![Loop L4 Response](disturbance_response_L4.png) | ![Loop L5 Response](disturbance_response_L5.png) |


![Simulation Scope Results](disturbance_response.png)

---

## 🛠️ How to Run the Simulation

1. Clone or download this repository to your local machine.
2. Open **MATLAB/Simulink** (R2021a or newer recommended) and navigate to the project folder.
3. Open `PIC_PBL.slx`.
4. Verify the solver is set to **`ode15s`** with a Stop Time of **`2500` s**, then click **Run**.
5. Double-click any of the four subsystem blocks to inspect internal cascade loops, transfer functions, and PID tuning parameters, or open the Scope blocks to view time-domain responses.

---

## 📂 Repository Contents

* `PIC_PBL.slx` — Master integrated 4-loop Simulink model.
* `Project_Report.pdf` — Complete engineering design documentation (problem formulation, steady-state mass/energy balances, FOPDT derivations, and control analysis).
* `*.png` — High-resolution block diagrams and simulation scope plots.

---

## 🎓 Skills & Tools Demonstrated
* **Chemical Engineering Fundamentals:** Steady-state & unsteady mass/energy balances, combustion stoichiometry, high-temperature process integration.
* **Process Control:** FOPDT system modeling, Cascade PI control, Feedforward + Feedback trim architecture, anti-windup clamping, multi-loop interaction analysis.
* **Software:** MATLAB, Simulink (`ode15s` stiff solver).
