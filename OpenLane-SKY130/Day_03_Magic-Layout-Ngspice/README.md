# Day 3 – Design of a Library Cell using Magic Layout and Ngspice Characterization (SKY130)

## Overview

Day 3 focuses on designing and characterizing a CMOS inverter standard cell. The inverter layout is opened in Magic, a SPICE netlist is extracted from it, and the netlist is simulated and characterized in Ngspice using the SKY130 PDK. The day also covers the CMOS fabrication process and the SKY130 technology file, including design rules and DRC errors.

The day is divided into three parts:

1. **CMOS Inverter Ngspice Simulation:** SPICE deck creation, simulation, switching threshold, static and dynamic analysis, and the Magic layout and extraction flow.
2. **CMOS Fabrication Process and Layout:** How active regions, wells, gate, source and drain, and metal layers are formed, and how this maps to the layers used in Magic.
3. **Sky130 Technology File Labs:** Final SPICE deck, characterization of the inverter, Magic DRC rules, and fixing DRC errors in the technology file.

**Tools used:** Ngspice, Magic, SKY130 PDK, Git and the Linux terminal.

---

# 1. CMOS Inverter Ngspice Simulation

This part introduces the simulation of a CMOS inverter using SPICE and Ngspice. It covers the SPICE deck, transistor models, DC and transient analysis, the switching threshold, and the lab flow from cloning the repository to extracting a netlist from the layout and simulating it.

## 1.1 I/O Placer Revision

The I/O placer places the input and output pins around the boundary of the chip during floorplanning.

- Input pins receive signals from external components.
- Output pins send signals from the chip to external components.
- Pin placement affects routing and connectivity.
- Proper pin placement helps organize the physical layout.

This recap connects the chip-level view (pin locations and routing tracks) with the cell-level view used in the rest of the day, where a single standard cell is simulated on its own.

Pin placement is controlled in OpenLane using parameters such as `FP_IO_VMETAL` and `FP_IO_HMETAL`.

## 1.2 SPICE Deck Creation for the CMOS Inverter

A SPICE deck is a text file that describes an electronic circuit for simulation. It can be written by hand or built from the netlist extracted from the layout.

It contains:

- Circuit components and their connections.
- Power supply definitions.
- Input voltage sources.
- Transistor models.
- Simulation commands.

### Important SPICE Elements

**1. Supply voltage**

The CMOS inverter requires positive and ground supply connections.

- VPWR / VDD – Positive power supply.
- VGND / VSS – Ground reference.

**2. Model inclusion**

The transistor model files describe the electrical behaviour of NMOS and PMOS devices.

```spice
.include "model_file.spice"
```

or

```spice
.lib "model_file.lib" tt
```

The actual file path and model section depend on the PDK setup. The `tt` argument selects the typical process corner.

**3. Scale option**

The `.option scale` statement specifies a scaling factor for device dimensions when supported by the model and simulator setup.

```spice
.option scale=1u
```

**4. Input stimulus**

Voltage sources provide the input signals to the circuit.

```spice
VDD vdd 0 1.8
Vin a 0 PULSE(0 1.8 0 10p 10p 5n 10n)
```

Here:

- `VDD` provides the supply voltage.
- `Vin` generates a pulse input.
- `0` represents ground.
- `1.8` represents the supply voltage in volts.

The arguments of `PULSE` are, in order: initial value, pulse value, delay, rise time, fall time, pulse width and period.

| `PULSE` Argument | Value Used | Meaning |
|---|---|---|
| Initial value | `0` | Input starts at 0 V |
| Pulse value | `1.8` | Input goes up to 1.8 V |
| Delay | `0` | No initial delay |
| Rise time | `10p` | 10 ps rising edge |
| Fall time | `10p` | 10 ps falling edge |
| Pulse width | `5n` | Input stays high for 5 ns |
| Period | `10n` | Pattern repeats every 10 ns |

**5. Load capacitance**

A capacitor at the output models the load driven by the inverter.

```spice
Cload y 0 10f
```

## 1.3 SPICE Simulation Lab for the CMOS Inverter

Ngspice is an open-source circuit simulator used to analyse the electrical behaviour of electronic circuits.

It can perform:

- DC operating point analysis.
- Transient analysis.
- DC voltage sweeps.
- AC analysis.

### Running Ngspice

```bash
ngspice sky130_inv.spice
```

Inside the Ngspice terminal:

```spice
run
plot v(a) v(y)
```

Other useful commands inside Ngspice:

```spice
display
print v(y)
setplot
plot v(y) vs v(a)
```

### Important SPICE Commands

| Command | Purpose |
|---|---|
| `.op` | DC operating point analysis |
| `.tran` | Transient analysis |
| `.dc` | DC voltage sweep |
| `.measure` | Measures delay, rise time and other values |
| `.include` | Includes another SPICE file |
| `.lib` | Loads a model library section |
| `.end` | Marks the end of the SPICE deck |
| `run` | Executes the simulation |
| `plot` | Displays simulation waveforms |
| `display` | Lists the available vectors |
| `print` | Prints vector values in the terminal |
| `quit` | Exits Ngspice |

### Common Simulation Issues

- Floating or unpowered nodes caused by missing connections.
- Incorrect power supply connections.
- Comment syntax mistakes. SPICE comments start with `*`, not `//`.
- Incorrect subcircuit port ordering.
- Missing or incorrect model file paths.
- Mismatched subcircuit names.
- Incorrect input stimulus definitions.

A successful simulation requires correct circuit connectivity, valid transistor models, and properly defined input and supply voltages.

## 1.4 Switching Threshold (Vm)

The switching threshold voltage, Vm, is the voltage at which the inverter input equals its output:

```text
Vin = Vout = Vm
```

The switching threshold is obtained from the Voltage Transfer Characteristic (VTC) curve.

**Voltage Transfer Characteristic (VTC):**

The VTC curve represents the relationship between the input voltage and output voltage of an inverter.

- When the input is LOW, the output is HIGH.
- When the input is HIGH, the output is LOW.
- Around the switching threshold, the output changes rapidly.

### Obtaining the VTC in Ngspice

A DC sweep of the input voltage generates the VTC:

```spice
.dc Vin 0 1.8 0.01
```

After running the simulation, plot the output against the input:

```spice
run
plot v(y) vs v(a)
```

The point where the VTC crosses the line Vout = Vin gives Vm. It is used to judge the noise margins and whether the NMOS and PMOS sizes are balanced for the target supply.

For a balanced inverter, the switching threshold is close to half of the supply voltage:

```text
Vm ≈ VDD / 2
```

## 1.5 Static and Dynamic Simulation of the CMOS Inverter

CMOS inverter behaviour can be analysed using static and dynamic simulations.

### Static Analysis

Static analysis examines the circuit behaviour under steady-state conditions.

It helps determine:

- Logic HIGH and LOW voltage levels.
- Voltage transfer characteristics.
- Switching threshold.
- Static power consumption, leakage and standby behaviour.

### Dynamic Analysis

Dynamic analysis examines the circuit behaviour when the input changes with time.

It helps determine:

- Output rise and fall behaviour.
- Propagation delay.
- Rise time and fall time.
- Effect of load capacitance.

### Important Timing Parameters

**1. Propagation delay**

Propagation delay is the time taken for the output to respond to a change in the input.

There are two types:

- tpHL: Output transition from HIGH to LOW.
- tpLH: Output transition from LOW to HIGH.

The average propagation delay is:

```text
tp = (tpHL + tpLH) / 2
```

**2. Rise time**

Rise time is the time taken by the output signal to transition from LOW to HIGH.

**3. Fall time**

Fall time is the time taken by the output signal to transition from HIGH to LOW.

**4. Dynamic power**

The approximate dynamic power consumption is:

```text
P_dynamic = α × CL × VDD² × f
```

Where:

- α – Switching activity factor.
- CL – Load capacitance.
- VDD – Supply voltage.
- f – Operating frequency.

## 1.6 Cloning the Standard Cell Design Repository

The standard-cell design repository contains the layouts, technology and model helper files, and SPICE decks used in this lab, all in one place.

Clone the repository and enter it:

```bash
git clone https://github.com/nickson-jose/vsdstdcelldesign.git
cd vsdstdcelldesign
```

List the files and the library directory:

```bash
ls -la
ls -la libs/
pwd
```

**Verification:** `ls -la` shows the repository files and the `libs/` directory.

### Screenshot – Git Clone

![Git clone of the standard cell design repository](Screenshots/00_git_clone.png)

## 1.7 Copying the Sky130 Technology File

The Sky130 technology file provides the technology-specific information required by Magic to understand and display the layout layers.

It defines:

- Layer names and properties.
- Layer colours and display information.
- Design rule information.
- Connectivity and extraction-related settings.

The technology file must be available to Magic when opening the layout. In this lab, it is copied into the working directory:

```bash
cp <PDK_path>/sky130A/libs.tech/magic/sky130A.tech .
```

Here `<PDK_path>` is the location where the Sky130 PDK is installed.

### Screenshot – Copying Sky130 Technology File

![Copying the Sky130 technology file](Screenshots/01_cp_skytech.png)

## 1.8 Opening the Inverter Layout in Magic

Magic is an open-source VLSI layout tool used for creating, viewing, and verifying integrated circuit layouts.

It supports:

- Layout creation and editing.
- Design Rule Checking (DRC).
- Circuit extraction.
- Technology-specific layout operations.

A technology file must be specified when launching Magic:

```bash
magic -T sky130A.tech sky130_inv.mag &
```

The `&` runs Magic in the background so that the terminal remains usable. The exact path of the technology file depends on the installed PDK.

### Screenshot – Magic Layout

![CMOS inverter layout opened in Magic](Screenshots/02_magic_layout.png)

## 1.9 Magic Console

The Magic console (the `tkcon` window) is used to enter layout commands and interact with the design.

It provides access to commands for:

- Selecting layout regions.
- Editing layout geometry.
- Checking design rules.
- Extracting circuit information.
- Saving layout changes.

Common console commands:

```tcl
load sky130_inv.mag
drc check
save sky130_inv.mag
```

### Screenshot – Magic Console

![Magic console window](Screenshots/03_console.png)

## 1.10 Extracting the SPICE Netlist from the Layout

The SPICE netlist of the inverter is generated from its layout using commands entered in the Magic console.

```tcl
extract all
ext2spice cthresh 0 rthresh 0
ext2spice
```

- `extract all` extracts the circuit from the layout and creates `sky130_inv.ext`.
- `ext2spice cthresh 0 rthresh 0` sets the thresholds to zero so that small parasitics are not filtered out. Wire resistances also need a separate resistance extraction (`extresist`).
- `ext2spice` converts the extracted data into the SPICE netlist `sky130_inv.spice`.

These commands create two files in the working directory:

| File | Description |
|---|---|
| `sky130_inv.ext` | Extracted circuit information from the layout |
| `sky130_inv.spice` | Extracted SPICE netlist |

**Verification:**

```bash
ls -la sky130_inv.mag sky130_inv.ext sky130_inv.spice
```

All three files should be listed without a "No such file or directory" error.

### Screenshot – Extraction Using the Magic Console

![Magic console extraction creating sky130_inv.ext and sky130_inv.spice](Screenshots/04_exe_spice.png)

## 1.11 SPICE Code

The extracted netlist describes only the inverter circuit. To simulate it, the SPICE deck is completed with the supply, the input stimulus, the model files and the simulation commands.

The following is a simplified illustrative structure of the deck. The actual transistor model names, subcircuit name, pin order and model file paths must match the files used in the lab.

```spice
* SPICE3 file created from sky130_inv.ext - technology: sky130A

.option scale=0.01u
.include ./libs/pshort.lib
.include ./libs/nshort.lib

Vdd vpwr 0 3.3
Vss vgnd 0 0
Va a 0 PULSE(0 3.3 0 0.1n 0.1n 5n 10n)

X0 y a vgnd vgnd nshort_model.0 ad=1.44n pd=0.152m as=1.37n ps=0.148m w=35 l=23
X1 y a vpwr vpwr pshort_model.0 ad=1.44n pd=0.152m as=1.52n ps=0.156m w=37 l=23

C0 vpwr y 0.117f
C1 a y 0.0754f
C2 a vpwr 0.0774f
C3 y vgnd 0.279f
C4 a vgnd 0.45f
C5 vpwr vgnd 0.781f

.tran 1n 20n

.control
run
.endc
.end
```

### Screenshot – SPICE Code

![SPICE code for the inverter simulation](Screenshots/05_spice_code.png)

## 1.12 Running Ngspice and Viewing the Output

The completed deck is simulated by running Ngspice on it:

```bash
ngspice sky130_inv.spice
```

**Verification:** The run completes without a `singular matrix` error or a `run simulation(s) aborted` message, and the supply nodes stay at their expected values.

### Screenshot – SPICE Output

![Ngspice simulation output](Screenshots/06_spice_op.png)

## 1.13 Plotting Input and Output Waveforms

Transient analysis is used to observe how the inverter responds to a changing input signal over time.

```spice
.tran 1ps 20ns
```

The arguments are the time step (`1ps`) and the stop time (`20ns`).

To display the input and output waveforms:

```spice
plot y vs time a
```

The waveform shows the inverter's basic operation:

- When input `a` is LOW, output `y` is HIGH.
- When input `a` is HIGH, output `y` is LOW.

### Screenshot – Input and Output Waveforms

![Input and output voltage waveforms](Screenshots/07_ploty_vs_timea.png)

### Screenshot – Waveform Plot 

![Inverter waveform plot showing the switching region](Screenshots/08_zoom_in.png)

## 1.14 Calculating Timing Values

Timing values are calculated from the input and output waveforms. The propagation delay is measured using the relevant input and output threshold crossings.

For a 1.8 V supply, the threshold voltages are:

| Threshold | Formula | Value (V) |
|---|---|---|
| 20% | 0.2 × VDD | 0.36 |
| 50% | 0.5 × VDD | 0.90 |
| 80% | 0.8 × VDD | 1.44 |

### Timing Formulas

High-to-low propagation delay:

```text
tpHL = t(output fall) − t(input rise)
```

Low-to-high propagation delay:

```text
tpLH = t(output rise) − t(input fall)
```

Average propagation delay:

```text
tp = (tpHL + tpLH) / 2
```

Rise time (output going from 20% to 80%):

```text
tr = t(80%) − t(20%)
```

Fall time (output going from 80% to 20%):

```text
tf = t(20%) − t(80%)
```

For fall time, the 80% crossing occurs before the 20% crossing. The threshold percentages used depend on the characterization convention.

### Screenshot – Values Used for Timing Calculation

![Waveform values used for timing calculations](Screenshots/09_values_to_calc.png)

### Rise Time Calculation (20% to 80% of 3.3 V)

- 20% of 3.3 V = 0.66 V
- 80% of 3.3 V = 2.64 V
- Output at 20%: 2.18041 ns (0.645597 V)
- Output at 80%: 2.20538 ns (2.64231 V)

```text
t_rise = 2.20538 ns − 2.18041 ns
       = 0.02497 ns
       = 24.97 ps
```

**Result:** The output rise time is **0.02497 ns**.

### Cell Rise Delay Calculation (50% of 3.3 V)

- 50% of 3.3 V = 1.65 V
- Falling input (a) at 50%: 2.15034 ns
- Rising output (y) at 50%: 2.18638 ns

```text
t(pLH) = 2.18638 ns − 2.15034 ns
     =  0.03604 ns
     =  36.04 ps
```

**Result:** The cell rise delay is **0.03604 ns**.

**Note:** These two cursor-based calculations use a 3.3 V supply and are separate from the 1.8 V examples.

### Automatic Measurement Using Ngspice

Instead of reading the cursor manually, Ngspice can measure the values directly (levels shown for a 1.8 V supply):

```spice
meas tran tpHL trig v(a) val=0.9 rise=1 targ v(y) val=0.9 fall=1
meas tran tpLH trig v(a) val=0.9 fall=1 targ v(y) val=0.9 rise=1
meas tran trise trig v(y) val=0.36 rise=1 targ v(y) val=1.44 rise=1
meas tran tfall trig v(y) val=1.44 fall=1 targ v(y) val=0.36 fall=1
```

The measured values are printed in the terminal, and the average delay can then be calculated using the formula above.

---

# 2. CMOS Fabrication Process and Layout

This part explains the fundamental steps involved in fabricating a CMOS transistor and the physical layers used in the layout.

A CMOS inverter consists of:

- PMOS transistor.
- NMOS transistor.
- Common input connection.
- Common output connection.
- Power supply and ground connections.

The fabrication process creates the transistor structures and the interconnections required to form the circuit.

## 2.1 Creating Active Regions

The active region defines the areas where NMOS and PMOS transistors are formed on the silicon substrate.

- Active (diffusion) regions are created on the substrate.
- These regions are used to form the transistor terminals.
- Isolation separates neighbouring active regions.

## 2.2 Formation of N-Well and P-Well

Wells are regions of opposite doping type formed in the substrate to isolate the NMOS and PMOS device regions.

**N-well:**

- Used for PMOS transistor formation.
- Provides the required body region for PMOS devices.

**P-well:**

- Used for NMOS transistor formation.
- Provides the required body region for NMOS devices.

## 2.3 Formation of the Gate Terminal

The gate terminal controls the flow of current through the MOS transistor.

- A thin gate oxide separates the gate from the channel.
- Polysilicon is patterned above the oxide over the channel region.
- The gate voltage controls the formation of the conducting channel.

The gate terminal is one of the three main MOSFET terminals, along with source and drain.

## 2.4 Lightly Doped Drain (LDD) Formation

Lightly Doped Drain is a structure introduced near the channel edges.

Its purpose is to reduce the electric field near the drain, which limits short-channel effects and hot-carrier degradation.

LDD regions are formed using shallow, lightly doped extensions before the heavily doped source and drain regions.

## 2.5 Source and Drain Formation

The source and drain regions are formed by heavy doping of the semiconductor, self-aligned to the gate.

- NMOS uses heavily doped N-type source and drain regions.
- PMOS uses heavily doped P-type source and drain regions.

These regions provide the terminals through which current enters and leaves the transistor.

## 2.6 Local Interconnect Formation

Local interconnect forms the lower-level connections inside the cell.

It provides electrical connections between:

- Source and drain diffusion.
- Gate terminals.
- Tap and contact regions.

Contacts and local interconnect layers connect the transistor structures to the upper metal layers.

## 2.7 Higher-Level Metal Formation

Higher metal layers are stacked above the local interconnect.

They provide:

- Signal routing.
- Power distribution.
- Ground connections.
- Connections between standard cells and other circuit blocks.

Vias connect one metal layer to another.

### Summary of the Fabrication Sequence

| Step | Process | Result |
|---|---|---|
| 1 | Active region creation | Areas for transistor terminals |
| 2 | N-well and P-well formation | Body regions for PMOS and NMOS |
| 3 | Gate formation | Gate oxide and polysilicon gate |
| 4 | LDD formation | Reduced electric field near the drain |
| 5 | Source and drain formation | Heavily doped terminals |
| 6 | Local interconnect | Short connections between terminals |
| 7 | Higher metal layers | Signal and power routing |

## 2.8 SKY130 Basic Layers and LEF Using an Inverter

This lab maps the CMOS fabrication layers to the layers used in the Magic layout and to the abstract LEF view of an inverter.

A CMOS inverter layout consists of:

- N-well and P-well regions.
- Active regions.
- Polysilicon.
- Contacts.
- Local interconnect and metal layers.
- Power and ground rails.

### What is LEF?

LEF stands for Library Exchange Format.

It provides an abstract physical representation of a standard cell or macro.

LEF contains information such as:

- Cell dimensions.
- Pin locations.
- Routing layers.
- Obstructions.
- Physical placement information.

LEF is used by physical design tools for placement and routing. It can be written from the Magic console:

```tcl
lef write
```

## 2.9 Creating a Standard Cell Layout and Extracting the SPICE Netlist

A standard-cell layout is the physical implementation of a logic cell. For the inverter, it contains the PMOS and NMOS transistor structures and the required electrical connections.

After the layout is drawn, extraction generates the circuit information from the physical geometry. The extraction commands are the ones used in the Magic console earlier:

```tcl
extract all
ext2spice cthresh 0 rthresh 0
ext2spice
```

Other useful commands:

```tcl
gds write sky130_inv.gds
lef write sky130_inv.lef
```

### Files Generated

| File | Purpose |
|---|---|
| `sky130_inv.mag` | Magic layout file |
| `sky130_inv.ext` | Extracted layout information |
| `sky130_inv.spice` | Extracted SPICE netlist |
| `sky130_inv.lef` | Abstract physical view of the cell |
| `sky130_inv.gds` | Layout in GDSII format |

The extracted SPICE netlist represents the electrical connectivity and device information obtained from the layout. Because it includes parasitics, simulating it gives results closer to the real cell.

---

# 3. Sky130 Technology File Labs

This part focuses on using the Sky130 technology file with Magic and Ngspice, understanding design rules, and identifying and fixing DRC errors in the technology file.

## 3.1 Creating the Final SPICE Deck Using Sky130 Technology

The final SPICE deck combines the extracted netlist with the Sky130 technology setup so that the inverter can be simulated with the electrical characteristics of the Sky130 process.

The deck generally contains:

- Supply voltage.
- Input stimulus.
- Sky130 transistor model files.
- The extracted inverter subcircuit.
- Simulation analysis commands.

## 3.2 Characterizing the Inverter Using Sky130 Model Files

Characterization is the process of measuring the electrical behaviour of a standard cell under different operating conditions. Here, Ngspice is run on the inverter using the Sky130 device model files.

For a CMOS inverter, characterization can include:

- Propagation delay.
- Rise time.
- Fall time.
- Input capacitance.
- Output behaviour.
- Power consumption.

The results describe the cell's timing and power characteristics.

## 3.3 Magic Tool Options and DRC Rules

Magic is used to create and verify physical layouts.

Design Rule Checking (DRC) checks whether the layout follows the manufacturing rules defined by the technology.

DRC rules specify constraints such as:

- Minimum width.
- Minimum spacing.
- Minimum area.
- Enclosure requirements.
- Layer-specific geometric restrictions.

A layout must satisfy the required design rules before it can be considered ready for further physical design stages.

Useful DRC commands in the Magic console:

| Command | Purpose |
|---|---|
| `drc check` | Runs the design rule check |
| `drc why` | Explains the rule violated at the selected error |
| `drc count` | Shows the number of DRC errors |
| `drc style drc(full)` | Selects the full DRC rule set |

## 3.4 Sky130 PDKs and Downloading the Labs

A Process Design Kit (PDK) contains the technology-specific files required to design and verify integrated circuits.

A PDK typically includes:

- Design rules.
- Transistor models.
- Standard-cell libraries.
- Technology files.
- LEF and GDS information.
- Extraction and simulation-related files.

This lab introduces the directory layout of the Sky130 PDK and the steps to download the lab materials needed for the technology-file exercises.

## 3.5 Loading Sky130 Technology Rules in Magic

Magic uses a technology file to understand the layers and design rules of a particular fabrication process.

```bash
magic -T sky130A.tech
```

The technology file defines the layer information and rule settings used by Magic.

After the technology file is modified, it can be reloaded without restarting Magic:

```tcl
tech load sky130A.tech
drc check
```

## 3.6 Fixing the poly.9 DRC Error in the Technology File

DRC errors indicate that a layout geometry violates a design rule. In this lab, the `poly.9` error is resolved by correcting the rule in the Sky130 technology file.

The steps are:

1. Run `drc check` and use `drc why` to identify the reported rule.
2. Open the technology file in a text editor and find the `poly.9` rule in the DRC section.
3. Modify the rule definition.
4. Reload the technology file in Magic.
5. Run `drc check` again to verify the correction.

```tcl
drc why
tech load sky130A.tech
drc check
```

## 3.7 Implementing Poly Resistor Spacing to Diffusion and Tap

Polysilicon spacing rules define the minimum required separation between a polysilicon resistor and other layout structures.

In this lab, DRC rules are added or updated in the technology file for the spacing of the polysilicon resistor with respect to:

- Diffusion.
- Tap structures.

After editing the rules, the technology file is reloaded and DRC is run again to confirm that the new rules are detected correctly.

```tcl
tech load sky130A.tech
drc check
```

## 3.8 DRC Errors as Geometrical Constructs

A DRC error is a violation of a geometrical condition defined by the process design rules. In this challenge exercise, an error condition is translated into the geometrical rule constructs used by Magic.

For example:

- A minimum-width violation occurs when a layer is too narrow.
- A spacing violation occurs when two shapes are too close.
- An enclosure violation occurs when one shape does not sufficiently surround another.
- An overlap violation occurs when two geometries intersect in an unsupported way.

Understanding the geometry behind an error makes it easier to write the correct rule in the technology file.

## 3.9 Finding Missing or Incorrect Rules and Fixing Them

Technology files contain the rule definitions used by Magic during layout verification.

If a rule is missing or incorrectly defined, the DRC results may not reflect the intended manufacturing constraints.

The debugging process involves:

1. Identifying the reported DRC rule.
2. Inspecting the relevant technology-file definition.
3. Checking the geometry involved in the violation.
4. Understanding the expected design-rule condition.
5. Correcting the rule definition or the layout as appropriate.
6. Re-running DRC to verify the result.

---

# 4. Important Commands – Quick Reference

## 4.1 Git and Linux Commands

| Command | Purpose |
|---|---|
| `git clone <repository_url>` | Clones a Git repository |
| `cd <directory>` | Changes the current directory |
| `ls -la` | Lists files with details |
| `pwd` | Displays the current directory |
| `cp <source> <destination>` | Copies a file |
| `grep` | Searches for matching text in files |

## 4.2 Magic Commands

| Command | Purpose |
|---|---|
| `magic -T sky130A.tech sky130_inv.mag &` | Opens the inverter layout with the technology file |
| `load <file>.mag` | Loads a layout |
| `extract all` | Extracts the circuit and creates the `.ext` file |
| `ext2spice cthresh 0 rthresh 0` | Keeps small parasitics in the netlist |
| `ext2spice` | Writes the SPICE netlist |
| `lef write` | Writes the LEF file |
| `gds write <file>.gds` | Writes the GDSII file |
| `drc check` | Runs a design rule check |
| `drc why` | Explains the DRC error |
| `drc count` | Counts the DRC errors |
| `tech load <file>` | Reloads the technology file |
| `save` | Saves the current layout |

*Note: Magic command availability and exact syntax can vary with the installed version and technology setup.*

## 4.3 Ngspice Commands

| Command | Purpose |
|---|---|
| `ngspice sky130_inv.spice` | Opens the inverter SPICE deck |
| `run` | Executes the simulation |
| `plot v(a) v(y)` | Plots input and output voltages |
| `plot v(y) vs v(a)` | Plots the VTC |
| `display` | Lists the available vectors |
| `print v(y)` | Prints a vector in the terminal |
| `.tran 1ps 20ns` | Performs transient analysis |
| `.dc Vin 0 1.8 0.01` | Performs a DC input voltage sweep |
| `meas tran tpHL ...` | Measures the propagation delay |
| `quit` | Exits Ngspice |

---

# 5. Definitions

| Term | Definition |
|---|---|
| Standard cell | A pre-designed logic block with a fixed height, used to build larger digital circuits. |
| CMOS | A technology that uses complementary PMOS and NMOS transistors to build logic. |
| Inverter | A logic gate whose output is the opposite of its input. |
| NMOS | A MOS transistor that turns ON when its gate voltage is high relative to its source. |
| PMOS | A MOS transistor that turns ON when its gate voltage is low relative to its source. |
| SPICE deck | A text file describing a circuit, its inputs and the simulations to run. |
| Netlist | A list of circuit components and the connections between them. |
| Extraction | Generating a netlist from the geometry of a layout. |
| Parasitics | Unwanted resistance and capacitance created by the physical layout. |
| Characterization | Measuring a cell's timing, power and capacitance under set conditions. |
| Switching threshold (Vm) | The voltage at which the inverter input equals its output. |
| Rise time | The time for the output to go from 20% to 80% of the supply voltage. |
| Fall time | The time for the output to go from 80% to 20% of the supply voltage. |
| Propagation delay | The time from the 50% point of the input to the 50% point of the output. |
| Load capacitance | The capacitance that the cell output has to charge and discharge. |
| PDK | The set of files from a foundry process needed to design and verify chips. |
| DRC | A check that the layout follows the manufacturing rules. |
| LEF | A file giving the abstract view of a cell: size, pins and blockages. |
| GDSII | A file format holding the full layout geometry for manufacturing. |
| N-well | An N-type region in which PMOS transistors are built. |
| Polysilicon | The material commonly used to form the transistor gate. |
| Local interconnect | A lower routing layer for short connections inside a cell. |
| Via | A vertical connection between two metal layers. |

---

# 6. Key Takeaways

- Understood the basics of SPICE deck creation and Ngspice simulation.
- Learned how to clone the lab repository and prepare the technology file.
- Opened the inverter layout in Magic and extracted the `.ext` file and SPICE netlist using the Magic console.
- Studied the inverter Voltage Transfer Characteristic and switching threshold.
- Understood static and dynamic inverter characteristics.
- Calculated rise time using the 20% and 80% output crossings, and cell delay using the 50% input and output crossings.
- Explored the CMOS fabrication process, including active regions, wells, gate, source, drain, and metal interconnects.
- Understood the purpose of LEF and the extracted SPICE netlist.
- Learned to load the Sky130 technology file in Magic and to fix DRC rules in it.

# 7. Conclusion

Day 3 provided practical exposure to designing and characterizing a CMOS inverter library cell using the Sky130 PDK. The Magic labs showed how a SPICE netlist is extracted from a layout, and the Ngspice labs used it to study switching characteristics and timing. The fabrication and technology-file labs introduced the physical layers of CMOS devices and the design rules used to verify a layout.

These concepts form an important foundation for understanding standard-cell design, characterization, and the RTL-to-GDSII physical design flow.
