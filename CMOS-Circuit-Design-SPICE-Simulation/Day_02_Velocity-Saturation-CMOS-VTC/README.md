# Day 2 – Velocity Saturation and Basics of CMOS Inverter VTC

## Objective

The objective of this session was to understand velocity saturation in MOSFETs and study the Voltage Transfer Characteristics (VTC) of a CMOS inverter.

The session covered the limitations of long-channel MOSFET equations at lower technology nodes, the effect of electric fields on carrier velocity, and the variation of drain current with gate-to-source voltage.

The second part focused on CMOS inverter operation, understanding NMOS and PMOS voltage-current relationships, combining their load curves, and deriving the inverter VTC using ngspice and the SkyWater 130nm PDK.

# Part 1: SPICE Simulation for Lower Nodes and Velocity Saturation

## 1. SPICE Simulation for Lower Technology Nodes

As semiconductor technology advances, transistor dimensions continue to decrease. The behaviour of MOSFETs at smaller technology nodes differs from the ideal long-channel behaviour described by basic textbook equations.

For long-channel devices, drain current in saturation is approximately proportional to the square of the gate overdrive voltage.

However, in short-channel devices, effects such as velocity saturation become significant. Therefore, simple long-channel equations are not sufficient to accurately predict transistor behaviour.

SPICE simulation is important because it uses technology-specific device models to analyse the actual electrical characteristics of transistors.

### Why SPICE Is Required at Lower Nodes

- Shorter channel lengths produce higher electric fields.
- Carrier velocity may reach its maximum saturation value.
- The quadratic relationship between drain current and gate overdrive voltage no longer holds accurately.
- Practical transistor characteristics require technology-specific models.
- Simulation helps analyse device behaviour under different voltage conditions.

## 2. Drain Current vs Gate-to-Source Voltage (Id–Vgs)

The relationship between drain current and gate-to-source voltage differs between long-channel and short-channel MOSFETs.

### Long-Channel MOSFET

In a long-channel MOSFET operating in saturation, the drain current follows an approximately quadratic relationship with gate overdrive voltage.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%5Cpropto%20%28V_%7Bgs%7D-V_t%29%5E2" />
</p>

This means that drain current increases quadratically as the gate-to-source voltage increases beyond the threshold voltage.

### Short-Channel MOSFET

In short-channel devices, carrier velocity saturation limits the increase in drain current.

Consequently, the drain current approximately follows a linear relationship with gate overdrive voltage under velocity-saturated operation.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_d%20%5Cpropto%20%28V_%7Bgs%7D-V_t%29" />
</p>

This behaviour explains why short-channel MOSFETs do not follow the ideal square-law model.

## 3. Velocity Saturation

Velocity saturation is an important short-channel effect that occurs when carriers moving through the semiconductor channel reach their maximum drift velocity.

The carrier velocity depends on the electric field applied across the channel.

### 3.1 Lateral Electric Field

The lateral electric field across the MOSFET channel is approximately:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20E%20%3D%20%5Cfrac%7BV_%7Bds%7D%7D%7BL%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?E" /> – Lateral electric field.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bds%7D" /> – Drain-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?L" /> – Channel length.

As the channel length decreases, the electric field increases for the same applied drain voltage.

### 3.2 Carrier Drift Velocity at Low Electric Fields

At low electric fields, carrier drift velocity increases approximately linearly with the applied electric field.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20v_d%20%3D%20%5Cmu_n%20E" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?v_d" /> – Carrier drift velocity.
- <img src="https://latex.codecogs.com/svg.latex?%5Cmu_n" /> – Electron mobility.
- <img src="https://latex.codecogs.com/svg.latex?E" /> – Electric field.

In this region, carriers gain velocity as the electric field increases.

### 3.3 Carrier Drift Velocity at High Electric Fields

At high electric fields, carriers experience frequent scattering and cannot continue increasing their velocity proportionally with the electric field.

Their velocity approaches a maximum value known as saturation velocity.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20v_d%20%5Capprox%20v_%7Bsat%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?v_%7Bsat%7D" /> – Saturation velocity of carriers.

### 3.4 Combined Carrier Velocity Model

The transition from low-field behaviour to velocity saturation can be represented using the following empirical model:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20v_d%20%3D%20%5Cfrac%7B%5Cmu_n%20E%7D%7B1%2B%5Cfrac%7BE%7D%7BE_%7Bsat%7D%7D%7D" />
</p>

The critical electric field is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20E_%7Bsat%7D%20%3D%20%5Cfrac%7B2v_%7Bsat%7D%7D%7B%5Cmu_n%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?E_%7Bsat%7D" /> – Critical electric field.
- <img src="https://latex.codecogs.com/svg.latex?v_%7Bsat%7D" /> – Saturation velocity.
- <img src="https://latex.codecogs.com/svg.latex?%5Cmu_n" /> – Electron mobility.

This model describes the gradual reduction in the rate of increase of carrier velocity as the electric field becomes stronger.

## 4. Velocity-Saturated Drain Current Model

In short-channel MOSFETs, the carrier velocity reaches saturation before the ideal long-channel pinch-off condition is established.

The velocity-saturated drain current can be expressed as:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_%7Bdsat%7D%20%3D%20WC_%7Box%7Dv_%7Bsat%7D%20%28V_%7Bgs%7D-V_t-V_%7Bdsat%7D%29" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?I_%7Bdsat%7D" /> – Saturation drain current.
- <img src="https://latex.codecogs.com/svg.latex?W" /> – Channel width.
- <img src="https://latex.codecogs.com/svg.latex?C_%7Box%7D" /> – Gate oxide capacitance per unit area.
- <img src="https://latex.codecogs.com/svg.latex?v_%7Bsat%7D" /> – Carrier saturation velocity.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bgs%7D" /> – Gate-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_t" /> – Threshold voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_%7Bdsat%7D" /> – Drain voltage at saturation.

### Long-Channel vs Short-Channel Behaviour

| Parameter | Long-Channel MOSFET | Short-Channel MOSFET |
|---|---|---|
| Carrier velocity | Increases with electric field | Approaches saturation velocity |
| Drain current relationship | Approximately quadratic | Approximately linear |
| Current dependence | <img src="https://latex.codecogs.com/svg.latex?%28V_%7Bgs%7D-V_t%29%5E2" /> | <img src="https://latex.codecogs.com/svg.latex?%28V_%7Bgs%7D-V_t%29" /> |
| Velocity saturation | Less significant | More significant |

In deep short-channel devices, when the gate overdrive voltage is sufficiently large compared with the critical-field voltage across the channel, the drain current becomes approximately proportional to the gate overdrive voltage.

## 5. Sky130 Practical Lab – Id vs Vgs Simulation

The practical exercise involved simulating the drain current against gate-to-source voltage using the SkyWater 130nm PDK.

### Simulation Work

The ngspice simulation was used to sweep the gate-to-source voltage while observing the corresponding drain current.

The resulting curves help analyse how the transistor responds to different gate-bias conditions.

### Threshold Voltage Extraction

Threshold voltage (<img src="https://latex.codecogs.com/svg.latex?V_t" />) represents the gate-to-source voltage at which the transistor begins to establish a conducting channel under the specified measurement conditions.

The simulated Id–Vgs characteristics can be examined to determine the threshold voltage.

# Part 2: CMOS Voltage Transfer Characteristics (VTC)

## 6. Introduction to CMOS Inverter

A CMOS inverter is a fundamental digital circuit consisting of one NMOS transistor and one PMOS transistor connected together.

The two transistors operate complementarily:

- When the input is LOW, the NMOS is OFF and the PMOS is ON. The output becomes HIGH.
- When the input is HIGH, the NMOS is ON and the PMOS is OFF. The output becomes LOW.

### MOSFET as a Switch

The switching behaviour of the two transistors can be summarized as follows:

| Transistor | Strong Logic Level | Weak Logic Level |
|---|---|---|
| NMOS | 0 | 1 |
| PMOS | 1 | 0 |

Combining NMOS and PMOS transistors allows a CMOS inverter to produce a full logic-level output.

## 7. CMOS Inverter Voltage and Current Parameters

To understand CMOS inverter operation, it is necessary to define the terminal voltages and drain currents of both transistors.

The inverter consists of:

- NMOS connected between the output and ground.
- PMOS connected between the supply voltage and output.
- Both gates connected to the input.
- Both drains connected to the output.

### 7.1 NMOS Parameters

For the NMOS transistor:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BgsN%7D%3DV_%7Bin%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BdsN%7D%3DV_%7Bout%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?V_%7BgsN%7D" /> – NMOS gate-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BdsN%7D" /> – NMOS drain-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?I_%7BdsN%7D" /> – NMOS drain current.

### 7.2 PMOS Parameters

For the PMOS transistor:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BgsP%7D%3DV_%7Bin%7D-V_%7BDD%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BdsP%7D%3DV_%7Bout%7D-V_%7BDD%7D" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?V_%7BgsP%7D" /> – PMOS gate-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BdsP%7D" /> – PMOS drain-to-source voltage.
- <img src="https://latex.codecogs.com/svg.latex?I_%7BdsP%7D" /> – PMOS drain current.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" /> – Supply voltage.

These relationships allow the PMOS and NMOS characteristics to be represented using the same inverter input and output voltage variables.

## 8. PMOS and NMOS Drain Current vs Drain Voltage

Before deriving the CMOS inverter VTC, the individual drain-current characteristics of the NMOS and PMOS transistors are examined.

### NMOS Id–Vds Characteristics

The NMOS drain current is studied by varying the drain-to-source voltage while maintaining the gate-to-source voltage at selected values.

The resulting curves show the transition between the linear and saturation regions.

### PMOS Id–Vds Characteristics

Similarly, the PMOS drain current is studied by varying its drain-to-source voltage under different gate-bias conditions.

Since PMOS terminal voltages and current directions are defined differently, its characteristics must be mapped appropriately before combining them with NMOS characteristics.

## 9. Converting PMOS and NMOS Characteristics to Inverter Voltages

To combine both transistor characteristics, their terminal voltages are expressed in terms of the inverter input and output voltages.

### Step 1: Convert PMOS Vgs into Vin

For the PMOS transistor:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BgsP%7D%3DV_%7Bin%7D-V_%7BDD%7D" />
</p>

This relationship maps the PMOS gate-to-source voltage directly to the inverter input voltage.

### Step 2: Convert NMOS Vds into Vout

For the NMOS transistor:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BdsN%7D%3DV_%7Bout%7D" />
</p>

The NMOS drain-to-source voltage directly corresponds to the inverter output voltage.

### Step 3: Convert PMOS Vds into Vout

For the PMOS transistor:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7BdsP%7D%3DV_%7Bout%7D-V_%7BDD%7D" />
</p>

This relationship is used to transform the PMOS drain-voltage characteristics into the inverter output-voltage reference.

The PMOS characteristics are mirrored appropriately so that both transistor curves can be represented on common voltage axes.

## 10. Combining PMOS and NMOS Load Curves

After converting the terminal voltages, the PMOS and NMOS drain-current characteristics can be combined.

For each selected input voltage, the corresponding NMOS and PMOS current curves are compared.

At the DC operating point, Kirchhoff's Current Law gives:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_%7BdsN%7D%3D-I_%7BdsP%7D" />
</p>

Or, considering current magnitudes:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20I_%7BdsN%7D%3D%7CI_%7BdsP%7D%7C" />
</p>

The intersection of the two current characteristics determines the corresponding output voltage.

This process is repeated for different input voltages to obtain the complete Voltage Transfer Characteristic.

### Input Voltage Conditions

For a supply voltage of 2 V, the following input-voltage values are considered:

| Input Voltage (Vin) | Expected Output Behaviour |
|---|---|
| 0 V | Output HIGH |
| 0.5 V | Output remains HIGH |
| 1 V | Transition region |
| 1.5 V | Output moves towards LOW |
| 2 V | Output LOW |

The intersection points obtained from the combined load curves are used to construct the VTC.

The following screenshot shows the code used to establish the gate-to-source voltage relationships for the inverter transistors.

![Vgs Code](Screenshots/00_vgs_code.png)

### Vds and Vgs Characteristics

The following waveform illustrates the simulated voltage-current characteristics used in the analysis.

![Vds Vgs Waveform](Screenshots/01_vds_vgs_waveform.png)

## 11. CMOS Inverter VTC and Five Operating Regions

The Voltage Transfer Characteristic (VTC) represents the relationship between the inverter output voltage and input voltage.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bout%7D%3Df%28V_%7Bin%7D%29" />
</p>

The VTC is obtained by combining the NMOS and PMOS load curves and identifying their current intersection points.

During inverter operation, the NMOS and PMOS transistors pass through different operating regions.

### Region 1: Vin = 0 V

When the input voltage is zero:

- NMOS is OFF.
- PMOS is in the linear region.
- Output voltage is approximately equal to <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" />.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bout%7D%3DV_%7BDD%7D" />
</p>

### Region 2: Small Input Voltage

When the input voltage starts increasing:

- NMOS enters saturation.
- PMOS operates in the linear region.
- Output voltage begins to decrease.

Example: <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%3D0.5%5Ctext%7B%20V%7D" />.

### Region 3: Transition / Switching Region

When the input voltage approaches the inverter switching region:

- NMOS operates in saturation.
- PMOS operates in saturation.
- Both transistors conduct simultaneously.
- The output voltage changes rapidly with a small change in input voltage.

Example: <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%5Capprox%20V_%7Bout%7D" />, around <img src="https://latex.codecogs.com/svg.latex?1%5Ctext%7B%20V%7D" /> for the illustrated 2 V supply case.

### Region 4: High Input Voltage

As the input voltage increases further:

- NMOS operates in the linear region.
- PMOS operates in saturation.
- Output voltage continues decreasing towards ground.

Example: <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%3D1.5%5Ctext%7B%20V%7D" />.

### Region 5: Vin = VDD

When the input reaches the supply voltage:

- NMOS operates in the linear region.
- PMOS is OFF.
- Output voltage is approximately zero.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7Bout%7D%3D0" />
</p>

### Five Operating Regions – Summary

| Input Condition | NMOS Region | PMOS Region | Output |
|---|---|---|---|
| <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%3D0" /> | OFF | Linear | HIGH |
| Small <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D" /> | Saturation | Linear | HIGH |
| Switching region | Saturation | Saturation | Transition |
| High <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D" /> | Linear | Saturation | LOW |
| <img src="https://latex.codecogs.com/svg.latex?V_%7Bin%7D%3DV_%7BDD%7D" /> | Linear | OFF | LOW |

### Five Operating Regions

The following screenshot illustrates the five operating regions of the CMOS inverter along its voltage transfer characteristics.

![CMOS Inverter Five Regions](Screenshots/02_five_regions.png)

## 12. Practical Importance of CMOS Inverter VTC

The VTC helps understand the switching behaviour and voltage characteristics of a CMOS inverter.

Important parameters that can be studied using the VTC include:

- **VOH:** Output HIGH voltage.
- **VOL:** Output LOW voltage.
- **VIL:** Maximum input voltage recognized as LOW.
- **VIH:** Minimum input voltage recognized as HIGH.
- **VM:** Switching threshold voltage where input and output voltages are equal.

The VTC is useful for understanding logic-level compatibility, noise margins, and the switching characteristics of digital circuits.

## 13. Key Takeaways

Through this session, I gained an understanding of:

- The limitations of long-channel MOSFET equations at lower technology nodes.
- The difference between long-channel and short-channel drain-current behaviour.
- The relationship between electric field and carrier drift velocity.
- Velocity saturation and its influence on drain current.
- The critical electric field and saturation velocity.
- The velocity-saturated drain-current model.
- Performing Id–Vgs simulations using ngspice and the Sky130 PDK.
- Extracting threshold voltage from transistor characteristics.
- CMOS inverter operation using complementary NMOS and PMOS transistors.
- The voltage and current relationships of NMOS and PMOS devices.
- Converting PMOS and NMOS characteristics into inverter input and output voltages.
- Combining transistor load curves using current equality.
- Deriving the CMOS inverter Voltage Transfer Characteristic.
- Understanding the five operating regions of a CMOS inverter.

## Conclusion

Day 2 provided an understanding of velocity saturation in short-channel MOSFETs and the fundamentals of CMOS inverter Voltage Transfer Characteristics.

The study of electric fields and carrier drift velocity explained why short-channel devices deviate from the ideal long-channel square-law model. The Sky130 practical exercises helped explore Id–Vgs characteristics and threshold voltage extraction through ngspice simulations.

The CMOS inverter study introduced the complementary switching behaviour of NMOS and PMOS transistors. By establishing their voltage relationships, transforming their drain-current characteristics, and combining the load curves, I understood how the inverter VTC is constructed.

The analysis of the five operating regions provided a clearer understanding of transistor switching behaviour and the transition between logic HIGH and logic LOW states.

This session established a foundation for further exploration of CMOS circuit design and transistor-level SPICE simulations.
