# Day 4 – CMOS Noise Margin Analysis

## Overview

Day 4 focuses on evaluating the noise tolerance and static behavior of a CMOS inverter using the Sky130 PDK and Ngspice. The experiments cover the Voltage Transfer Characteristic (VTC), noise margin parameters, and the effect of PMOS width variation on inverter robustness.

## 1. Introduction to Noise Margin

Noise margin indicates how much unwanted noise a digital circuit can tolerate without interpreting a logic `0` as a logic `1`, or vice versa.

In a CMOS inverter, the Voltage Transfer Characteristic (VTC) describes the relationship between the input voltage (<img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D" />) and output voltage (<img src="https://latex.codecogs.com/svg.latex?V_%7Bout%7D" />).

A steep transition in the VTC helps the inverter restore degraded input signals to valid logic levels:

- Logic HIGH: Output voltage close to <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" />.
- Logic LOW: Output voltage close to `0 V`.

Noise margin is an important measure of the reliability of digital circuits in the presence of electrical disturbances.

## 2. Noise Margin Voltage Parameters

The four important voltage parameters are obtained from the inverter's VTC. The two transition points are identified where the voltage gain has a magnitude of one:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Cfrac%7BdV_%7Bout%7D%7D%7BdV_%7Bin%7D%7D%3D-1" />
</p>

The parameters are:

- **VIL (Input Low Voltage):** Maximum input voltage recognized as a valid logic LOW.
- **VIH (Input High Voltage):** Minimum input voltage recognized as a valid logic HIGH.
- **VOH (Output High Voltage):** Minimum guaranteed output voltage for logic HIGH.
- **VOL (Output Low Voltage):** Maximum guaranteed output voltage for logic LOW.

The region between VIL and VIH is the undefined input region, where the input cannot be guaranteed to represent either logic state.

## 3. Noise Margin Equations

Noise margins represent the difference between the guaranteed output levels and the corresponding input thresholds.

### 3.1 Low Noise Margin

The low noise margin indicates the amount of noise tolerated by a logic LOW signal.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_L%3DV_%7BIL%7D-V_%7BOL%7D" />
</p>

### 3.2 High Noise Margin

The high noise margin indicates the amount of noise tolerated by a logic HIGH signal.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_H%3DV_%7BOH%7D-V_%7BIH%7D" />
</p>

### 3.3 Balanced CMOS Inverter

For a properly sized CMOS inverter, the switching threshold is approximately at the middle of the supply voltage:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_M%5Capprox%5Cfrac%7BV_%7BDD%7D%7D%7B2%7D" />
</p>

A balanced inverter aims to achieve approximately equal high and low noise margins:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20NM_H%5Capprox%20NM_L" />
</p>

This provides similar noise tolerance for both logic states.

## 4. Effect of PMOS Width on Noise Margin

The PMOS transistor width influences the pull-up strength of the CMOS inverter. Changing its width while keeping the NMOS width constant changes the relative drive strengths of the two transistors.

### Increasing PMOS Width

- Increases the PMOS pull-up strength.
- Shifts the VTC transition region towards a higher input voltage.
- Increases the values of VIL and VIH.
- Generally increases the low noise margin and decreases the high noise margin.

### Decreasing PMOS Width

- Reduces the PMOS pull-up strength.
- Shifts the VTC transition region towards a lower input voltage.
- Changes the balance between the high and low noise margins.

In CMOS technology, electron mobility is higher than hole mobility. Therefore, the PMOS transistor is commonly designed wider than the NMOS transistor to obtain a more balanced inverter response.

## 5. Sky130 CMOS Noise Margin Simulation

The DC analysis of a Sky130 CMOS inverter (PMOS W = 1 µm, NMOS W = 0.36 µm) is performed using Ngspice to obtain its VTC.

### 5.1 DC Sweep and VTC Plot

The input voltage is swept from `0 V` to `1.8 V`, the nominal supply voltage used in this experiment, and the output is plotted against the input to observe the switching behavior.

![CMOS inverter VTC waveform](Screenshots/00_wave.png)

### 5.2 Identifying the Noise Margin Parameters

The two points where the VTC slope is approximately `-1` are selected with the cursor on the plot. The first point gives VIL and VOH, and the second gives VIH and VOL.

![Noise margin voltage values](Screenshots/01_value.png)

| Parameter | Cursor reading | Value (V) |
|---|---|---|
| VIL | x0 (first point) | 0.752542 |
| VOH | y0 (first point) | 1.72727 |
| VIH | x0 (second point) | 0.964407 |
| VOL | y0 (second point) | 0.131818 |

### 5.3 Calculating Noise Margins

**Low Noise Margin:**

NM_L = VIL − VOL = 0.752542 − 0.131818 = **0.620724 V**

**High Noise Margin:**

NM_H = VOH − VIH = 1.72727 − 0.964407 = **0.762863 V**

| Noise margin | Value (V) |
|---|---|
| NM_L | 0.621 |
| NM_H | 0.763 |

NM_H is larger than NM_L, which indicates that the transition region sits slightly below VDD/2 = 0.9 V (the midpoint of VIL and VIH is about 0.86 V). For this sizing, the NMOS pull-down is still slightly stronger than the PMOS pull-up, even though the PMOS is wider.

## 6. Key Learnings

- Understood the concept and importance of noise margin in CMOS circuits.
- Studied the four voltage parameters: VIL, VIH, VOH and VOL.
- Learned how to identify unity-gain points from the VTC curve.
- Calculated high and low noise margins using the extracted voltage values.
- Analyzed the effect of PMOS width variation on inverter switching behavior.
- Used Ngspice DC analysis to study the static characteristics of a Sky130 CMOS inverter.

## 7. Conclusion

This session provided an understanding of CMOS inverter noise margin and its role in ensuring reliable logic operation. For the simulated inverter, NM_L is about 0.621 V and NM_H is about 0.763 V. The effect of PMOS width on the switching characteristics was also studied, showing how transistor sizing influences noise tolerance and circuit robustness.
