# CMOS Circuit Design and SPICE Simulations using Sky130 – From NMOS to Robust Inverter

## Overview

This repository documents my five-day learning journey through the **CMOS Circuit Design and SPICE Simulation Workshop**, conducted using **Ngspice and the SkyWater SKY130 PDK**.

The workshop provided a practical introduction to how CMOS circuits behave at the transistor level. It starts with the NMOS transistor and progresses to the CMOS inverter, its switching behaviour, noise margins and robustness under variations.

The exercises connect device theory with simulation. I wrote and ran SPICE netlists, plotted characteristic curves and read values from the waveforms.

Each day's folder contains a separate README with explanations, commands and screenshots.

---

## Workshop Progress

### Day 1 – Basics of NMOS

The first day introduced circuit design, SPICE simulation and the NMOS transistor. I studied how the gate voltage forms a channel and how the drain current depends on the applied voltages.

**Topics explored:**

- Need for SPICE simulation.
- NMOS structure and terminals.
- Threshold voltage and body effect.
- Linear (resistive) and saturation regions.
- Drain current equations.
- SPICE netlist structure and SKY130 models.

**Practical learning:**

Simulated an NMOS transistor in Ngspice and observed the drain current characteristics for different gate voltages.

**Day 1 Documentation:** [View Day 1 – Basics of NMOS](Day_01_Basics-of-NMOS/README.md)

---

### Day 2 – Velocity Saturation and CMOS VTC

The second day compared long-channel and short-channel devices, then combined NMOS and PMOS transistors into a CMOS inverter.

**Topics explored:**

- Short-channel effects.
- Velocity saturation.
- Drain current against gate and drain voltage.
- Transistor as a switch.
- Load line analysis.
- CMOS inverter Voltage Transfer Characteristic (VTC).

**Practical learning:**

Studied device curves and understood how NMOS and PMOS characteristics combine to form the inverter VTC.

**Day 2 Documentation:** [View Day 2 – Velocity Saturation and CMOS VTC](Day_02_Velocity-Saturation-CMOS-VTC/README.md)

---

### Day 3 – CMOS Switching and Dynamic Simulation

The third day focused on where the inverter switches and how quickly its output responds.

**Topics explored:**

- Switching threshold of a CMOS inverter.
- Static (DC) and dynamic (transient) simulation.
- Effect of PMOS and NMOS sizing.
- Rise delay and fall delay.
- Propagation delay.
- Use of balanced inverters in clock circuits.

**Practical learning:**

Performed DC and transient simulations to study the switching threshold and delay of the inverter.

**Day 3 Documentation:** [View Day 3 – CMOS Switching and Dynamic Simulation](Day_03_CMOS-Switching-Dynamic_Simulation/README.md)

---

### Day 4 – Noise Margin Analysis

The fourth day examined how much noise an inverter can tolerate while still interpreting logic levels correctly.

**Topics explored:**

- Noise margin and its importance.
- VIL, VIH, VOL and VOH.
- Unity-gain points on the VTC.
- Low and high noise margins.
- Effect of PMOS width on noise margins.

**Practical learning:**

Read the voltage levels from the VTC and calculated NM_L ≈ 0.621 V and NM_H ≈ 0.763 V.

**Day 4 Documentation:** [View Day 4 – Noise Margin Analysis](Day_04_Noise-Margin/README.md)

---

### Day 5 – Power Supply and Device Variation

The final day evaluated whether the inverter continues to work when the supply voltage or device properties change.

**Topics explored:**

- Supply voltage sweep using Ngspice control blocks.
- Advantages and disadvantages of low supply voltage.
- Etching and oxide thickness variation.
- Process corners and Monte Carlo simulation.
- Strong PMOS and weak NMOS behaviour.

**Practical learning:**

Calculated noise margins and gain from the supply variation readings, and found a switching threshold of about 0.98 V for the strong PMOS and weak NMOS case.

**Day 5 Documentation:** [View Day 5 – Power Supply and Device Variation](Day_05_CMOS-Power-Supply/README.md)

---

## Learning Progression

| Day | Learning Area | Key Understanding |
|---|---|---|
| Day 1 | NMOS Basics | Operating regions, threshold voltage and SPICE setup |
| Day 2 | Velocity Saturation and VTC | Short-channel behaviour and inverter construction |
| Day 3 | Switching Behaviour | Switching threshold and propagation delay |
| Day 4 | Noise Margin | Valid logic levels and noise tolerance |
| Day 5 | Robustness | Supply voltage and device variation |

## Tools and Technologies

- **SkyWater SKY130 PDK:** Provides the transistor models used in simulation.
- **Ngspice:** Used to run DC and transient analyses and plot waveforms.
- **SPICE Netlists:** Used to describe circuits and simulation commands.
- **Linux Environment:** Used to run the simulations.

## Key Learning Outcomes

1. Understood the operating regions of the NMOS transistor.
2. Learned how to write and run SPICE netlists.
3. Understood velocity saturation in short-channel devices.
4. Learned how the CMOS inverter VTC is formed.
5. Studied the switching threshold and the effect of transistor sizing.
6. Understood rise, fall and propagation delay.
7. Calculated noise margins from simulation readings.
8. Studied the trade-offs of supply voltage scaling.
9. Understood manufacturing variations and process corners.
10. Improved my ability to interpret simulation waveforms.

## Conclusion

This workshop gave me a progressive understanding of CMOS circuit design, beginning with a single NMOS transistor and extending to the robustness of a CMOS inverter.

Working with Ngspice and the SKY130 PDK helped me connect equations with observed circuit behaviour. I learned how transistor size, supply voltage and manufacturing variations affect threshold, delay and noise margins.

This repository serves as technical documentation of the five-day journey, including the concepts studied, simulations performed and screenshots captured.
