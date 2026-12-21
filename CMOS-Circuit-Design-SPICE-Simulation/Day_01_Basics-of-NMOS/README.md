# Day 1 – Basics of NMOS Drain Current (Id) vs Drain-to-Source Voltage (Vds)

## Objective

The objective of this session was to understand the electrical characteristics of an NMOS transistor and study how its drain current (Id) varies with the drain-to-source voltage (Vds) for different gate-to-source voltage (Vgs) values.

The session introduced the fundamentals of MOS transistor operation, threshold voltage, strong inversion, body effect, and different operating regions of an NMOS device.

Along with the theoretical concepts, I performed transistor-level simulations using ngspice and the SkyWater 130nm (Sky130) PDK to observe the Id–Vds characteristics.

## 1. Why Do We Need SPICE Simulation?

SPICE (Simulation Program with Integrated Circuit Emphasis) is used to analyse and simulate the electrical behaviour of electronic circuits before implementing them in physical hardware.

In semiconductor design, simulation is important because transistor behaviour depends on several electrical and physical parameters that cannot always be represented accurately using simplified theoretical calculations.

### Importance of SPICE

- **Pre-silicon verification:** Allows circuit behaviour to be studied before fabrication, helping identify potential design issues early.
- **Transistor-level analysis:** Helps examine the electrical characteristics of individual devices and complete circuits.
- **Timing analysis:** Simulations across different input slew rates and output loads help generate timing information used in standard-cell characterization.
- **Power analysis:** Helps evaluate power consumption and switching behaviour under different operating conditions.
- **Accurate device modelling:** Accounts for non-ideal transistor behaviour and physical effects such as capacitance, leakage, and channel-length modulation.

### Delay Table Generation

One important application of SPICE is standard-cell characterization.

Simulations are performed using different combinations of input transition times (slew) and output load capacitances. The resulting delay and transition measurements are stored in lookup tables, which are used by Static Timing Analysis (STA) and other implementation tools.

These characterized values help predict circuit timing under different operating conditions.

The following screenshot illustrates the delay table and its characterization data.

![SPICE Delay Table](Screenshots/00_spice_table.png)

## 2. Introduction to NMOS Transistor

An NMOS (N-channel Metal-Oxide-Semiconductor) transistor is a voltage-controlled semiconductor device commonly used as a switching element in digital circuits.

It consists of four terminals:

- **Gate (G):** Controls the formation of the conducting channel.
- **Drain (D):** Terminal through which conventional drain current enters the channel.
- **Source (S):** Terminal through which conventional drain current leaves the channel.
- **Body (B):** Semiconductor substrate that influences transistor operation.

### NMOS Structure

An NMOS transistor is formed using two heavily doped n-type regions inside a p-type substrate.

The two n-type regions form the Source and Drain, while the Gate is separated from the substrate by a thin insulating oxide layer.

The gate voltage controls the movement of charge carriers near the semiconductor surface and determines whether a conducting channel is formed between the Source and Drain.

### Basic Switching Operation

The NMOS transistor operates based on the voltage applied between its Gate and Source.

- When the gate voltage is insufficient, a conducting channel is not formed, and the transistor remains OFF.
- When the gate voltage exceeds the threshold voltage, an n-type channel forms beneath the gate oxide, allowing current to flow between the Drain and Source when a suitable drain voltage is applied.

## 3. Strong Inversion and Threshold Voltage (Vt)

To understand NMOS operation, it is important to examine what happens beneath the gate when different voltages are applied.

### Condition 1: Vgs = 0 V

When the Gate, Source, and Bulk are maintained at ground potential, there is no conducting channel between the Source and Drain.

The Source–Bulk and Drain–Bulk junctions behave as unbiased p-n junctions. Consequently, the transistor remains in the OFF state, with no significant drain current flowing.

### Condition 2: Applying Positive Gate Voltage

When a positive voltage is applied to the Gate:

1. The positive gate charge repels holes away from the semiconductor surface.
2. A depletion region develops beneath the gate oxide.
3. As the gate voltage increases, electrons are attracted towards the surface.
4. With sufficient gate voltage, the electron concentration becomes high enough to form a conducting n-type channel.

### Strong Inversion

Strong inversion occurs when the surface region of the p-type substrate behaves like an n-type region due to the accumulation of electrons.

This creates a conducting channel connecting the Source and Drain, allowing the transistor to conduct current.

### Threshold Voltage (Vt)

Threshold voltage is the gate-to-source voltage at which strong inversion is established and a conducting channel is formed.

It determines the minimum gate voltage required for the NMOS transistor to turn ON under the specified device and body-bias conditions.

## 4. Threshold Voltage and Body Effect

The threshold voltage of an NMOS transistor is influenced by the voltage difference between the Source and Bulk terminals.

This phenomenon is known as the **Body Effect**.

### Case 1: Vsb = 0 V

When the Source and Bulk are maintained at the same potential, there is no additional reverse bias across the Source–Bulk junction.

The transistor operates with its nominal threshold voltage, represented by <img src="https://latex.codecogs.com/svg.latex?V_%7Bt0%7D" />.

### Case 2: Vsb > 0 V

When the Source voltage becomes higher than the Bulk voltage, the Source–Bulk junction experiences increased reverse bias.

This causes:

- An increase in the depletion-region width.
- More fixed charge within the depletion region.
- A higher gate voltage requirement to establish strong inversion.
- An increase in the threshold voltage.

Therefore, increasing the Source-to-Bulk voltage increases the NMOS threshold voltage.

### Body Effect Equation

The threshold voltage considering body bias is expressed as:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_t%20%3D%20V_%7Bt0%7D%20%2B%20%5Cgamma%20%5Cleft%5B%20%5Csqrt%7B2%7C%5Cphi_f%7C%20%2B%20V_%7Bsb%7D%7D%20-%20%5Csqrt%7B2%7C%5Cphi_f%7C%7D%20%5Cright%5D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?V_t" /> – Threshold voltage with body bias.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bt0%7D" /> – Zero-bias threshold voltage (when <img src="https://latex.codecogs.com/svg.latex?V_%7Bsb%7D%3D0" />).
- <img src="https://latex.codecogs.com/svg.latex?%5Cgamma" /> – Body effect coefficient.
- <img src="https://latex.codecogs.com/svg.latex?%5Cphi_f" /> – Fermi potential of the semiconductor substrate.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bsb%7D" /> – Source-to-Bulk voltage.

## 5. NMOS Id vs Vds Characteristics

After the conducting channel is formed, the drain current depends on the applied drain-to-source voltage.

The <img src="https://latex.codecogs.com/svg.latex?I_d" />–<img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> characteristics describe the relationship between drain current and drain-to-source voltage for different gate-to-source voltage values.

The NMOS transistor operates in three main regions:

1. Cutoff Region
2. Linear (Resistive / Triode) Region
3. Saturation Region

### 5.1 NMOS Operating Region Conditions

The operating region of an NMOS transistor is determined by comparing <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D" />, <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" />, and <img src="https://latex.codecogs.com/svg.latex?V_t" />.

**Cutoff Region (OFF)**

When the gate-to-source voltage is below the threshold voltage:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bgs%7D%20%3C%20V_t" />
</p>

The transistor remains OFF, and ideally:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%3D%200" />
</p>

**Linear Region (Resistive / Triode Region)**

The transistor operates in the linear region when:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bgs%7D%20%5Cgeq%20V_t" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bds%7D%20%3C%20V_%7Bgs%7D%20-%20V_t" />
</p>

In this region, the channel exists between the Source and Drain, and the transistor behaves approximately like a voltage-controlled resistor.

**Saturation Region**

The transistor enters saturation when:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bgs%7D%20%5Cgeq%20V_t" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bds%7D%20%5Cgeq%20V_%7Bgs%7D%20-%20V_t" />
</p>

In this region, pinch-off occurs near the Drain end of the channel.

**Overdrive Voltage (Vov)**

The overdrive voltage represents the amount by which the gate-to-source voltage exceeds the threshold voltage.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bov%7D%20%3D%20V_%7Bgs%7D%20-%20V_t" />
</p>

The boundary between the linear and saturation regions is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bdsat%7D%20%3D%20V_%7Bgs%7D%20-%20V_t" />
</p>

### 5.2 Process Transconductance Parameter (k'n)

The process transconductance parameter describes the influence of electron mobility and gate oxide capacitance on the drain current.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20k%27_n%20%3D%20%5Cmu_n%20C_%7Box%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?%5Cmu_n" /> – Electron mobility in the channel.
- <img src="https://latex.codecogs.com/svg.latex?C_%7Box%7D" /> – Gate oxide capacitance per unit area.

The gate oxide capacitance per unit area is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20C_%7Box%7D%20%3D%20%5Cfrac%7B%5Cvarepsilon_%7Box%7D%7D%7Bt_%7Box%7D%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?%5Cvarepsilon_%7Box%7D" /> – Permittivity of the gate oxide.
- <img src="https://latex.codecogs.com/svg.latex?t_%7Box%7D" /> – Thickness of the gate oxide.

### 5.3 Drain Current in Linear Region

In the linear or triode region, the drain current increases with the applied drain-to-source voltage.

The long-channel drain current equation is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%3D%20%5Cmu_n%20C_%7Box%7D%20%5Cfrac%7BW%7D%7BL%7D%20%5Cleft%5B%20%28V_%7Bgs%7D%20-%20V_t%29%5C%2CV_%7Bds%7D%20-%20%5Cfrac%7BV_%7Bds%7D%5E%7B2%7D%7D%7B2%7D%20%5Cright%5D" />
</p>

In this region:

- A continuous conducting channel exists between the Source and Drain.
- Increasing <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> increases the drain current.
- The transistor behaves approximately like a voltage-controlled resistor.

### 5.4 Drain Current in Saturation Region

When the drain-to-source voltage reaches the overdrive voltage, the transistor enters saturation.

For an ideal long-channel NMOS transistor, the drain current is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%3D%20%5Cfrac%7B1%7D%7B2%7D%5C%2C%5Cmu_n%20C_%7Box%7D%20%5Cfrac%7BW%7D%7BL%7D%20%28V_%7Bgs%7D%20-%20V_t%29%5E2" />
</p>

In this region:

- The channel becomes progressively narrower towards the Drain.
- Pinch-off occurs near the Drain end.
- The drain current becomes approximately constant with further increases in <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> in the ideal long-channel model.

### 5.5 Channel-Length Modulation

In practical MOS transistors, the drain current does not remain perfectly constant in the saturation region.

As <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> increases, the effective channel length decreases slightly due to the expansion of the pinch-off region.

This phenomenon is known as **Channel-Length Modulation**.

The saturation drain current considering channel-length modulation is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%3D%20%5Cfrac%7B1%7D%7B2%7D%5C%2C%5Cmu_n%20C_%7Box%7D%20%5Cfrac%7BW%7D%7BL%7D%20%28V_%7Bgs%7D%20-%20V_t%29%5E2%20%5Cleft%28%201%20%2B%20%5Clambda%20V_%7Bds%7D%20%5Cright%29" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?W" /> – Channel width.
- <img src="https://latex.codecogs.com/svg.latex?L" /> – Channel length.
- <img src="https://latex.codecogs.com/svg.latex?%5Clambda" /> – Channel-length modulation parameter.
- <img src="https://latex.codecogs.com/svg.latex?%5Cmu_n" /> – Electron mobility.
- <img src="https://latex.codecogs.com/svg.latex?C_%7Box%7D" /> – Gate oxide capacitance per unit area.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D" /> – Gate-to-Source voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> – Drain-to-Source voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_t" /> – Threshold voltage.

The parameter <img src="https://latex.codecogs.com/svg.latex?%5Clambda" /> accounts for the slight increase in drain current with increasing drain-to-source voltage in the saturation region.

## 6. Practical Lab – NMOS Id vs Vds Simulation Using ngspice

### Objective

To simulate and examine the drain current versus drain-to-source voltage characteristics of an NMOS transistor using ngspice and the SkyWater 130nm PDK.

### Simulation Environment

| Parameter | Description |
|---|---|
| Simulator | ngspice |
| Technology | SkyWater 130nm |
| PDK Model | sky130_fd_pr__nfet_01v8 |
| Device | NMOS |
| Channel Length (L) | 0.15 µm |
| Channel Width (W) | 0.39 µm |
| Vds Sweep | 0 V to 1.8 V |
| Gate Voltage | Multiple Vgs values |

### 6.1 SPICE Model and Simulation 

The simulation file used for this exercise is:

`day1_nfet_idvds_L015_W039.spice`

The netlist can be opened using ngspice:

```bash
ngspice day1_nfet_idvds_L015_W039.spice
```
The following command is used to display the transistor current characteristics:

```bash
plot -vdd#branch
```
The ngspice environment showing the execution of the NMOS simulation netlist.

![ngspice Execution](Screenshots/01_ngspice.png)

The simulated drain current characteristics showing the relationship between <img src="https://latex.codecogs.com/svg.latex?I_d" /> and <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" />.

![NMOS Id Vds Waveform](Screenshots/02_waveform.png)

## 7. Simulation Observations

From the <img src="https://latex.codecogs.com/svg.latex?I_d" />–<img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> simulation, the following behaviour can be studied:

1. At low <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> values, the transistor operates in the linear region, where the drain current increases with the applied drain voltage.
2. As <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> increases, the conducting channel becomes narrower near the Drain terminal.
3. When <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> reaches the approximate value of <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D%20-%20V_t" />, the transistor enters saturation.
4. Increasing <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D" /> increases the channel charge and allows a higher drain current to flow.
5. Different gate-voltage conditions produce different <img src="https://latex.codecogs.com/svg.latex?I_d" />–<img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> curves.
6. In practical devices, channel-length modulation causes the saturation current to increase slightly with <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" />.
7. The practical simulation results demonstrate transistor behaviour using the Sky130 device model rather than relying only on ideal equations.

## 8. Key Takeaways

Through this session, I gained an understanding of:

- The importance of SPICE simulation in semiconductor circuit design.
- The four-terminal structure and switching behaviour of an NMOS transistor.
- The formation of depletion regions and strong inversion.
- The significance of threshold voltage in MOS transistor operation.
- The influence of body bias on threshold voltage.
- The cutoff, linear, and saturation operating regions.
- The overdrive voltage and its role in determining the operating region.
- The process transconductance parameter and gate oxide capacitance.
- The drain current equations for linear and saturation regions.
- The effect of channel-length modulation on saturation current.
- The relationship between <img src="https://latex.codecogs.com/svg.latex?I_d" />, <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" />, and <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D" />.
- The use of ngspice for transistor-level DC simulation.
- The application of the Sky130 PDK model in analysing transistor characteristics.

## Conclusion

Day 1 provided a foundation for understanding NMOS transistor operation and its electrical characteristics. Studying the formation of the conducting channel, threshold voltage, and body effect helped establish how gate and substrate voltages influence transistor behaviour.

The theoretical study of cutoff, linear, and saturation regions provided an understanding of how the NMOS transistor operates under different terminal voltage conditions. The drain current equations also helped explain the relationship between transistor dimensions, electron mobility, gate oxide capacitance, and drain current.

The practical ngspice exercise provided an opportunity to apply these concepts through transistor-level simulation using the SkyWater 130nm technology model.

By sweeping the drain-to-source voltage at different gate-voltage conditions, I explored the transition between the linear and saturation regions and observed how the drain current responds to changes in terminal voltages.

This session established the basic transistor-level knowledge required for further exploration of CMOS circuit design and SPICE simulations.
