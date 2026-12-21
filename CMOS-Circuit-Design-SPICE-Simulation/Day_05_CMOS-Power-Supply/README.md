# Day 5: CMOS Power Supply and Device Variation Robustness Evaluation

## Overview

Day 5 focuses on evaluating the robustness of CMOS inverters under different operating conditions and manufacturing variations using **Ngspice and the SkyWater SKY130 PDK**.

The experiments investigate how changes in supply voltage, transistor dimensions, gate oxide thickness, and process corners affect the Voltage Transfer Characteristic (VTC), switching threshold, propagation delay, and noise margins.

The module is divided into two major sections:

1. Power Supply Variation
2. Device Variation

---

# 1. Power Supply Variation (`NgspiceSky130_D5SK1`)

## 1.1 Smart SPICE Simulation for Power Supply Variations

A CMOS inverter normally operates with a fixed supply voltage. However, changes in the supply voltage can affect its switching behaviour and performance.

Instead of manually modifying the supply voltage and running separate simulations, Ngspice supports automated simulations using control block loops.

A supply voltage sweep can be performed by changing <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" /> across multiple values:

- 1.8 V
- 1.6 V
- 1.4 V
- 1.2 V
- 1.0 V
- 0.8 V

The resulting VTC curves can be compared to understand the effect of supply voltage scaling.

### Ngspice Control Block

```spice
.control
let vdd_val = 1.8

while vdd_val >= 0.8
    alter Vdd $&vdd_val
    dc vin 0 $&vdd_val 0.01
    let vdd_val = vdd_val - 0.2
end

.endc
```

The simulation results can be plotted together to compare the inverter characteristics at different supply voltages.

### Supply Voltage Sweep – Simulation Code

![Supply Voltage Sweep Code](Screenshots/00_supply_code.png)

### Supply Voltage Sweep – VTC Waveforms

![Supply Voltage Sweep Waveforms](Screenshots/01_supply_wave.png)

### Supply Voltage Sweep – Simulation Values

![Supply Voltage Sweep Values](Screenshots/02_supply_value.png)

The two cursor points below are taken from the <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D%20%3D%201.8%5C%20%5Ctext%7BV%7D" /> curve (<img src="https://latex.codecogs.com/svg.latex?W_p%20%3D%201%5C%20%5Cmu%20m" />, <img src="https://latex.codecogs.com/svg.latex?W_n%20%3D%200.36%5C%20%5Cmu%20m" />).

| Parameter | Cursor reading | Value (V) |
|---|---|---|
| <img src="https://latex.codecogs.com/svg.latex?V_%7BIL%7D" /> | x0 (first point) | 0.777193 |
| <img src="https://latex.codecogs.com/svg.latex?V_%7BOH%7D" /> | y0 (first point) | 1.67727 |
| <img src="https://latex.codecogs.com/svg.latex?V_%7BIH%7D" /> | x0 (second point) | 0.982456 |
| <img src="https://latex.codecogs.com/svg.latex?V_%7BOL%7D" /> | y0 (second point) | 0.0909091 |

### Calculations

**Low noise margin**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_L%20%3D%20V_%7BIL%7D%20-%20V_%7BOL%7D%20%3D%200.777193%20-%200.0909091%20%3D%200.686284%5C%20%5Ctext%7BV%7D" />
</p>

**High noise margin**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_H%20%3D%20V_%7BOH%7D%20-%20V_%7BIH%7D%20%3D%201.67727%20-%200.982456%20%3D%200.694814%5C%20%5Ctext%7BV%7D" />
</p>

**Average gain between the two points**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%7CA_v%7C%20%3D%20%5Cleft%7C%20%5Cfrac%7B%5CDelta%20V_%7Bout%7D%7D%7B%5CDelta%20V_%7Bin%7D%7D%20%5Cright%7C%20%3D%20%5Cfrac%7B1.67727%20-%200.0909091%7D%7B0.982456%20-%200.777193%7D%20%5Capprox%207.73" />
</p>

## 1.2 Advantages and Disadvantages of Low Supply Voltage

Reducing the supply voltage is an effective technique for lowering CMOS power consumption. However, it also introduces performance and reliability trade-offs.

### Advantages

**1. Reduced Dynamic Power Consumption**

Dynamic power consumption is proportional to the square of the supply voltage.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20P_%7Bdynamic%7D%20%3D%20%5Calpha%20C_L%20V_%7BDD%7D%5E%7B2%7D%20f" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?%5Calpha" /> – Switching activity factor.
- <img src="https://latex.codecogs.com/svg.latex?C_L" /> – Load capacitance.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" /> – Supply voltage.
- <img src="https://latex.codecogs.com/svg.latex?f" /> – Operating frequency.

Therefore, reducing <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" /> significantly reduces dynamic power consumption.

**2. Reduced Static Power**

Static power consumption is given by:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20P_%7Bstatic%7D%20%3D%20I_%7Bleak%7D%20%5Ctimes%20V_%7BDD%7D" />
</p>

A lower supply voltage can reduce static power consumption, assuming leakage current remains comparable.

**3. Reduced Electric Field Stress**

Lower supply voltage reduces the electric field stress experienced by the transistor, which can improve device reliability.

### Disadvantages

**1. Reduced Noise Margins**

Reducing the supply voltage compresses the output voltage swing, which can reduce the high and low noise margins.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_L%20%3D%20V_%7BIL%7D%20-%20V_%7BOL%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_H%20%3D%20V_%7BOH%7D%20-%20V_%7BIH%7D" />
</p>

Smaller noise margins make the circuit more sensitive to noise and unwanted voltage fluctuations.

**2. Increased Propagation Delay**

A lower supply voltage reduces the transistor overdrive voltage and drain current, resulting in slower switching.

The propagation delay can be approximated as:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_p%20%5Cpropto%20%5Cfrac%7BC_L%20V_%7BDD%7D%7D%7BI_%7BD%2Csat%7D%7D" />
</p>

Using the simplified saturation-current relationship:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_%7BD%2Csat%7D%20%5Cpropto%20%28V_%7BDD%7D%20-%20V_T%29%5E%7B%5Calpha%7D" />
</p>

Therefore:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_p%20%5Cpropto%20%5Cfrac%7BC_L%20V_%7BDD%7D%7D%7B%28V_%7BDD%7D%20-%20V_T%29%5E%7B%5Calpha%7D%7D" />
</p>

Here <img src="https://latex.codecogs.com/svg.latex?%5Calpha" /> is the velocity saturation exponent, not the switching activity factor.

**3. Increased Sensitivity to Threshold Voltage Variations**

When the supply voltage approaches the transistor threshold voltage, even small variations in <img src="https://latex.codecogs.com/svg.latex?V_T" /> can cause significant changes in drain current, propagation delay, and switching behaviour.

## 1.3 Sky130 Supply Variation Lab

The supply voltage variation experiment is performed using a CMOS inverter designed with the SkyWater SKY130 PDK. The DC sweep is repeated at different supply voltage values, and the corresponding VTC curves are compared.

### Observations

1. The maximum output voltage decreases as the supply voltage is reduced.
2. The switching threshold <img src="https://latex.codecogs.com/svg.latex?V_M" /> changes with the supply voltage.
3. Lower supply voltage reduces the available output voltage swing.
4. Noise margins become smaller, reducing the circuit's tolerance to external noise.
5. The reduced transistor drive current can increase propagation delay.

---

# 2. Device Variation (`NgspiceSky130_D5SK2`)

## 2.1 Sources of Variation – Etching Process

During semiconductor manufacturing, photolithography and etching determine the physical dimensions of the fabricated transistors. However, the actual dimensions may differ from the intended dimensions due to manufacturing variations.

One important parameter affected by this process is the effective channel length (<img src="https://latex.codecogs.com/svg.latex?L_%7Beff%7D" />).

### Channel Length Variation

- **Over-etching:** Reduces the effective channel length.
- **Under-etching:** Increases the effective channel length.

The drain current is approximately proportional to the transistor width-to-length ratio:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_D%20%5Cpropto%20%5Cfrac%7BW%7D%7BL_%7Beff%7D%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?W" /> – Channel width.
- <img src="https://latex.codecogs.com/svg.latex?L_%7Beff%7D" /> – Effective channel length.

### Effects of Channel Length Variation

**Shorter Channel Length:**
- Increases transistor drive current.
- Improves switching speed.
- Can increase leakage current.
- Can change the inverter switching threshold.

**Longer Channel Length:**
- Reduces transistor drive current.
- Increases propagation delay.
- Changes the VTC characteristics.

## 2.2 Sources of Variation – Oxide Thickness (<img src="https://latex.codecogs.com/svg.latex?t_%7Box%7D" />)

The gate oxide is an insulating layer between the transistor gate and the channel. Manufacturing variations can cause changes in its thickness, directly affecting the gate oxide capacitance.

The oxide capacitance per unit area is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20C_%7Box%7D%20%3D%20%5Cfrac%7B%5Cvarepsilon_%7Box%7D%7D%7Bt_%7Box%7D%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?C_%7Box%7D" /> – Gate oxide capacitance per unit area.
- <img src="https://latex.codecogs.com/svg.latex?%5Cvarepsilon_%7Box%7D" /> – Permittivity of the oxide.
- <img src="https://latex.codecogs.com/svg.latex?t_%7Box%7D" /> – Gate oxide thickness.

### Effect on Transconductance Parameter

The process transconductance parameter is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20k%27%20%3D%20%5Cmu%20C_%7Box%7D" />
</p>

Substituting the oxide capacitance:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20k%27%20%3D%20%5Cfrac%7B%5Cmu%20%5Cvarepsilon_%7Box%7D%7D%7Bt_%7Box%7D%7D" />
</p>

Where <img src="https://latex.codecogs.com/svg.latex?%5Cmu" /> represents carrier mobility.

### Effects of Oxide Thickness Variation

**Thinner Gate Oxide:**
- Increases gate oxide capacitance.
- Can increase transistor drive current.
- Can increase gate leakage due to tunnelling.

**Thicker Gate Oxide:**
- Reduces gate oxide capacitance.
- Weakens transistor drive strength.
- Can increase switching delay.

## 2.3 Smart SPICE Simulation for Device Variations

Process variations affect NMOS and PMOS transistors differently. These variations are commonly evaluated using process corners and Monte Carlo simulations.

### Process Corners

| Process Corner | NMOS | PMOS |
|---|---|---|
| TT | Typical | Typical |
| SS | Slow | Slow |
| FF | Fast | Fast |
| SF | Slow | Fast |
| FS | Fast | Slow |

**TT (Typical-Typical):** Both NMOS and PMOS operate at typical process conditions.

**SS (Slow-Slow):** Both transistors have slower operating characteristics.

**FF (Fast-Fast):** Both transistors have faster operating characteristics.

**SF (Slow-Fast):** NMOS is slow while PMOS is fast.

**FS (Fast-Slow):** NMOS is fast while PMOS is slow.

### Effect of Process Corners on VTC

**SF Corner – Weak NMOS and Strong PMOS**

- PMOS pull-up strength dominates.
- Switching threshold <img src="https://latex.codecogs.com/svg.latex?V_M" /> shifts towards a higher input voltage.
- The VTC curve shifts towards the right.

**FS Corner – Strong NMOS and Weak PMOS**

- NMOS pull-down strength dominates.
- Switching threshold <img src="https://latex.codecogs.com/svg.latex?V_M" /> shifts towards a lower input voltage.
- The VTC curve shifts towards the left.

### Monte Carlo Simulation

Monte Carlo simulation evaluates circuit behaviour by introducing variations in device parameters across multiple simulation runs.

Parameters that can be varied include:

- Channel length (<img src="https://latex.codecogs.com/svg.latex?L" />).
- Channel width (<img src="https://latex.codecogs.com/svg.latex?W" />).
- Oxide thickness (<img src="https://latex.codecogs.com/svg.latex?t_%7Box%7D" />).
- Threshold voltage (<img src="https://latex.codecogs.com/svg.latex?V_%7Bth0%7D" />).

This helps evaluate how manufacturing variations affect circuit performance and robustness.

## 2.4 Sky130 Device Variation Lab

This experiment uses the SKY130 transistor models with a strong PMOS (<img src="https://latex.codecogs.com/svg.latex?W_p%20%3D%207%5C%20%5Cmu%20m" />) and a weak NMOS (<img src="https://latex.codecogs.com/svg.latex?W_n%20%3D%200.42%5C%20%5Cmu%20m" />) to study the effect of device strength on the inverter VTC.

### Simulation Workflow

1. Load the SKY130 transistor models into the Ngspice simulation deck.
2. Set the PMOS and NMOS widths.
3. Perform the DC sweep.
4. Plot the output voltage against the input voltage.
5. Read the switching threshold from the plot.

### Device Variation – Simulation Code

![Device Variation Simulation Code](Screenshots/03_variation_code.png)

### Device Variation – VTC Waveforms

![Device Variation VTC Waveforms](Screenshots/04_variation_wave.png)

### Device Variation – Simulation Values

![Device Variation Simulation Values](Screenshots/05_variation_value.png)

The switching threshold is the point where <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%20%3D%20V_%7Bout%7D" />. The cursor reading is <img src="https://latex.codecogs.com/svg.latex?x_0%20%3D%200.989381%5C%20%5Ctext%7BV%7D" /> and <img src="https://latex.codecogs.com/svg.latex?y_0%20%3D%200.963636%5C%20%5Ctext%7BV%7D" />.

### Calculations

**Switching threshold (average of the two readings)**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_M%20%5Capprox%20%5Cfrac%7B0.989381%20%2B%200.963636%7D%7B2%7D%20%5Capprox%200.977%5C%20%5Ctext%7BV%7D" />
</p>

**Shift from the mid-supply point**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5CDelta%20V_M%20%3D%20V_M%20-%20%5Cfrac%7BV_%7BDD%7D%7D%7B2%7D%20%5Capprox%200.977%20-%200.9%20%3D%200.077%5C%20%5Ctext%7BV%7D" />
</p>

**Width ratio**

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Cfrac%7BW_p%7D%7BW_n%7D%20%3D%20%5Cfrac%7B7%7D%7B0.42%7D%20%5Capprox%2016.67" />
</p>

### Observations

1. The switching threshold is about 0.98 V, above <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D%2F2%20%3D%200.9%5C%20%5Ctext%7BV%7D" />.
2. The strong PMOS shifts the VTC towards a higher input voltage.
3. A width ratio of about 16.67 moves <img src="https://latex.codecogs.com/svg.latex?V_M" /> only about 0.08 V above mid-supply, showing that the inverter is robust to large changes in device strength.

---

# 3. Conclusion

Day 5 completes the CMOS Circuit Design and SPICE Simulation workshop by examining the robustness of CMOS inverters under supply voltage and manufacturing variations.

The major concepts covered include:

- Automated supply voltage sweeps using Ngspice control blocks.
- Dynamic and static power consumption.
- Effects of low supply voltage on noise margins and propagation delay.
- Channel length variation due to manufacturing processes.
- Gate oxide thickness and its influence on capacitance and drive strength.
- Process corners (TT, SS, FF, SF and FS).
- Monte Carlo simulation for evaluating device variations.
- Analysis of VTC curves and switching threshold changes.

Through these simulations using the SkyWater SKY130 PDK, the importance of power optimization and process variation analysis in designing reliable CMOS circuits is understood.

---
