# Day 3 – CMOS Switching Threshold and Dynamic Simulations

## Objective

The objective of this session was to study the Voltage Transfer Characteristic (VTC) of a CMOS inverter, determine its switching threshold, and analyse its dynamic switching behaviour using ngspice and the SkyWater 130nm (Sky130) PDK.

The first part of the session focused on simulating the inverter and reading its DC and transient results. The second part explained why the inverter switches where it does, and how transistor sizing and load capacitance shape its static and dynamic behaviour.

# Part 1: Voltage Transfer Characteristics – SPICE Simulations

## 1. CMOS Inverter SPICE Deck

A CMOS inverter is built from one PMOS and one NMOS transistor connected in a complementary configuration. The PMOS connects the output to the supply and pulls it HIGH, while the NMOS connects the output to ground and pulls it LOW. Both gates share the input, and both drains share the output.

To simulate this circuit, a SPICE netlist describes the transistors, the supply, the input source, and the load on the output node.

| Element | Description |
|---|---|
| PMOS | `sky130_fd_pr__pfet_01v8` (pull-up) |
| NMOS | `sky130_fd_pr__nfet_01v8` (pull-down) |
| Supply | <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D%3D1.8%5Ctext%7B%20V%7D" /> |
| Input source | DC sweep (VTC) or pulse (transient) |
| Output load | Capacitor <img src="https://latex.codecogs.com/svg.latex?C_%7Bload%7D" /> |

The load capacitor stands in for the gates and wiring that the inverter would drive in a real circuit. It matters mainly for the dynamic behaviour covered in Part 2.

## 2. SPICE Analyses

The same netlist is used for two different kinds of analysis, one for static behaviour and one for dynamic behaviour.

### 2.1 DC Analysis

In DC analysis the input voltage is swept from 0 V to the supply voltage in small steps, and ngspice solves for the output voltage at every step. Plotting the output against the input gives the VTC.

From the VTC we can read the output HIGH voltage (<img src="https://latex.codecogs.com/svg.latex?V_%7BOH%7D" />), the output LOW voltage (<img src="https://latex.codecogs.com/svg.latex?V_%7BOL%7D" />), the switching threshold (<img src="https://latex.codecogs.com/svg.latex?V_M" />), and the width of the transition region.

### 2.2 Transient Analysis

In transient analysis a pulse is applied to the input and the output is recorded against time, using the `.tran` command. Unlike the DC sweep, this shows how quickly the output follows the input once the load capacitor has to be charged and discharged. The propagation delays, rise time, and fall time are all measured from this waveform.

## 3. Sky130 SPICE Simulation Lab

The inverter netlist is loaded into ngspice. Before the input switches, the simulator calculates the initial operating point, which gives the starting state of every node:

| Node | Value |
|---|---|
| Output (`out`) | 1.8 V |
| Input (`in`) | 0 V |
| Supply (`vdd`) | 1.8 V |
| Supply branch current (`vdd#branch`) | <img src="https://latex.codecogs.com/svg.latex?-1.85733%20%5Ctimes%2010%5E%7B-12%7D" /> A |

With the input LOW, the PMOS is ON and the NMOS is OFF, so the output sits at the supply voltage. The supply current is only about a picoampere. In a static CMOS gate, one transistor is OFF at either logic level, so almost no current flows from the supply to ground. This is the reason CMOS logic has very low static power.

The input and output voltages are plotted against time with:

```bash
plot out vs time in
```

The output is the inverse of the input. It also lags the input slightly, and that lag is the delay measured in Section 8.

### Screenshot: CMOS Inverter VTC

The simulated VTC shows a flat HIGH output, a sharp drop around the middle of the supply range, and a flat LOW output.

![CMOS Inverter VTC](Screenshots/00_inverter_vtc.png)

### Screenshot: Transient Simulation Waveform

The transient waveform shows the input pulse and the delayed, inverted output.

![CMOS Transient Waveform](Screenshots/01_transient_wave.png)

# Part 2: Static and Dynamic Behaviour of the CMOS Inverter

## 4. Switching Threshold (VM)

The switching threshold (<img src="https://latex.codecogs.com/svg.latex?V_M" />) is the point on the VTC where the input and output voltages are equal:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bin%7D%3DV_%7Bout%7D%3DV_M" />
</p>

It marks the input voltage at which the inverter changes its output logic state. Near this point both transistors are in saturation, so both are strongly conducting and the gain of the inverter is at its highest. A very small change in the input therefore causes a large change in the output, which is why the VTC is so steep in this region.

Because the PMOS and NMOS are in series between the supply and ground, they carry the same current. Their drain currents are equal in magnitude and opposite in direction:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_%7BdsN%7D%3D-I_%7BdsP%7D" />
</p>

Solving this current balance for <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D" /> gives the switching threshold formula below.

## 5. General Switching Threshold Formula

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_M%20%3D%20%5Cfrac%7BV_%7BthN%7D%2Br%28V_%7BDD%7D%2BV_%7BthP%7D%29%7D%20%7B1%2Br%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?V_%7BthN%7D" /> – NMOS threshold voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BthP%7D" /> – PMOS threshold voltage (negative in the signed convention).
- <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" /> – Supply voltage.
- <img src="https://latex.codecogs.com/svg.latex?r" /> – Drive strength ratio.

Since <img src="https://latex.codecogs.com/svg.latex?V_%7BthP%7D" /> is negative:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BDD%7D%2BV_%7BthP%7D%20%3D%20V_%7BDD%7D-%7CV_%7BthP%7D%7C" />
</p>

The formula is a weighted average of the NMOS term <img src="https://latex.codecogs.com/svg.latex?V_%7BthN%7D" /> and the PMOS term <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D-%7CV_%7BthP%7D%7C" />, with <img src="https://latex.codecogs.com/svg.latex?r" /> as the weight on the PMOS side. A stronger PMOS (larger <img src="https://latex.codecogs.com/svg.latex?r" />) pulls <img src="https://latex.codecogs.com/svg.latex?V_M" /> towards the supply, and a stronger NMOS (smaller <img src="https://latex.codecogs.com/svg.latex?r" />) pulls it towards ground.

## 6. Drive Strength Ratio (r)

The drive strength ratio compares the current-driving capability of the PMOS and NMOS. Its form depends on whether the devices are long-channel or velocity-saturated.

### 6.1 Long-Channel Devices

In long-channel devices the saturation current follows the square law, which gives:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20r%3D%5Csqrt%7B%5Cfrac%7Bk_P%7D%7Bk_N%7D%7D" />
</p>

Expanding the process transconductance parameters:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20r%3D%20%5Csqrt%7B%20%5Cfrac%7B%5Cmu_P%20C_%7Box%7D%28W%2FL%29_P%7D%20%7B%5Cmu_N%20C_%7Box%7D%28W%2FL%29_N%7D%20%7D" />
</p>

Where <img src="https://latex.codecogs.com/svg.latex?k_P" /> and <img src="https://latex.codecogs.com/svg.latex?k_N" /> are the PMOS and NMOS process transconductance parameters, <img src="https://latex.codecogs.com/svg.latex?%5Cmu_P" /> and <img src="https://latex.codecogs.com/svg.latex?%5Cmu_N" /> are the hole and electron mobilities, and <img src="https://latex.codecogs.com/svg.latex?%28W%2FL%29_P" /> and <img src="https://latex.codecogs.com/svg.latex?%28W%2FL%29_N" /> are the aspect ratios.

### 6.2 Short-Channel Devices

In short-channel devices the current depends on the gate overdrive linearly rather than quadratically, so the square root disappears:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20r%3D%20%5Cfrac%7Bk_Pv_%7BsatP%7D%7D%7Bk_Nv_%7BsatN%7D%7D" />
</p>

For equal oxide capacitance and channel length, this approximates to:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20r%5Capprox%20%5Cfrac%7BW_Pv_%7BsatP%7D%7D%20%7BW_Nv_%7BsatN%7D%7D" />
</p>

Where <img src="https://latex.codecogs.com/svg.latex?v_%7BsatP%7D" /> and <img src="https://latex.codecogs.com/svg.latex?v_%7BsatN%7D" /> are the saturation velocities and <img src="https://latex.codecogs.com/svg.latex?W_P" /> and <img src="https://latex.codecogs.com/svg.latex?W_N" /> are the channel widths.

## 7. Transistor Sizing for a Symmetric CMOS Inverter

A symmetric inverter has its switching threshold at the midpoint of the supply:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_M%3D%5Cfrac%7BV_%7BDD%7D%7D%7B2%7D" />
</p>

This gives equal noise margins on the HIGH and LOW sides, and rise and fall times that are close to each other.

For long-channel devices, this requires:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Cfrac%7B%28W%2FL%29_P%7D%7B%28W%2FL%29_N%7D%20%5Capprox%20%5Cfrac%7B%5Cmu_N%7D%7B%5Cmu_P%7D" />
</p>

Holes move more slowly than electrons, typically by a factor of 2–3, so a PMOS of the same size is weaker than the NMOS. The PMOS must be made wider to compensate:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20W_P%3EW_N" />
</p>

For short-channel devices, velocity saturation must also be considered, because the saturation velocities of holes and electrons are closer together than their mobilities. The practical width ratio is therefore usually smaller than the mobility ratio suggests.

## 8. Dynamic Simulation – Timing Parameters

Dynamic simulation measures how quickly the output responds to an input change. Delays are measured at the 50% level of the swing. For <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D%3D1.8%5Ctext%7B%20V%7D" />:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B50%5C%25%7D%3D%5Cfrac%7BV_%7BDD%7D%7D%7B2%7D%3D0.9%5Ctext%7B%20V%7D" />
</p>

### 8.1 Propagation Delay High-to-Low (tpHL)

The time for the output to fall to 50% after the input rises to 50%:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_%7BpHL%7D%3Dt_%7Bout%2Cfall%2850%5C%25%29%7D-t_%7Bin%2Crise%2850%5C%25%29%7D" />
</p>

### 8.2 Propagation Delay Low-to-High (tpLH)

The time for the output to rise to 50% after the input falls to 50%:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_%7BpLH%7D%3Dt_%7Bout%2Crise%2850%5C%25%29%7D-t_%7Bin%2Cfall%2850%5C%25%29%7D" />
</p>

### 8.3 Average Propagation Delay

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_p%3D%5Cfrac%7Bt_%7BpHL%7D%2Bt_%7BpLH%7D%7D%7B2%7D" />
</p>

A single number for the inverter's delay, useful for comparing designs.

### 8.4 Rise Time (tr)

The time for the output to rise from 10% (0.18 V) to 90% (1.62 V) of the supply:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_r%3Dt_%7B90%5C%25%7D-t_%7B10%5C%25%7D" />
</p>

### 8.5 Fall Time (tf)

The time for the output to fall from 90% (1.62 V) to 10% (0.18 V) of the supply:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_f%3Dt_%7B10%5C%25%7D-t_%7B90%5C%25%7D" />
</p>

Here, <img src="https://latex.codecogs.com/svg.latex?t_%7B10%5C%25%7D" /> is the later crossing and <img src="https://latex.codecogs.com/svg.latex?t_%7B90%5C%25%7D" /> is the earlier crossing.

### Effect of Load Capacitance

All of these delays grow with the load capacitance <img src="https://latex.codecogs.com/svg.latex?C_%7Bload%7D" />, because the pull-up or pull-down transistor has to charge or discharge a larger capacitor through its limited drive current. A stronger transistor (a wider device) drives the same load faster. Sizing is therefore a trade-off between speed and the area and input capacitance that a wider device costs.

## 9. Conclusion

Day 3 connected the shape of the inverter VTC to the transistor parameters that determine it. The switching threshold sits where both transistors saturate and their currents balance, and the drive strength ratio, set by the PMOS and NMOS sizes, decides whether that point lies near the middle of the supply.

The transient simulation added the time dimension: the output follows the input after a delay that depends on the drive strength and the load capacitance. Together, the DC and transient results give a complete picture of the inverter, and a foundation for analysing noise margins and timing in larger CMOS circuits.
