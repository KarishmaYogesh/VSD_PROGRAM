# Screening – Ubuntu Setup & CMOS Inverter Design, Simulation & Layout (SKY130A)

## Introduction

The SkyWater SKY130A is an open-source 130 nm Process Design Kit (PDK) used for CMOS integrated circuit design. It provides the technology files, transistor models and design rules required for circuit design, simulation and physical layout.

This directory contains screenshots and practical lab outputs documenting the Ubuntu environment setup, SKY130A PDK configuration, EDA tool installation and CMOS inverter design, simulation and physical layout activities carried out as part of the screening assessment for the VLSI Design Engineer Program conducted by **VSD – SFAL – ESSCI – Marvell**.

---

## Assessment Scope & Objective

The objective of this screening activity is to gain hands-on exposure to the open-source VLSI design environment using the SkyWater SKY130A PDK.

The screening activity focuses on configuring the required EDA tools in Ubuntu and understanding the basic CMOS design flow through transistor-level schematic creation, SPICE simulation, and physical layout.

The activity covers:

- Setting up the Ubuntu environment for open-source VLSI design.
- Configuring the SkyWater SKY130A PDK.
- Installing and exploring Magic VLSI, Netgen, Xschem, and Ngspice.
- Verifying the installed EDA tool versions.
- Exploring NMOS and PMOS transistor devices.
- Creating a transistor-level CMOS inverter schematic using Xschem.
- Preparing an inverter testbench for simulation.
- Performing pre-layout circuit simulation using Ngspice.
- Constructing the CMOS inverter physical layout using Magic VLSI.
- Performing layout wiring and connectivity operations.
- Observing inverter output and transient waveforms.
- Exploring netlist comparison and LVS verification using Netgen.

---

## 1. Environment Setup

### 1.1 Ubuntu Setup

Configured the Ubuntu environment for open-source VLSI design and integrated the SKY130A PDK with the required EDA tools.

The Ubuntu environment provides the necessary platform for running the EDA applications and performing schematic design, circuit simulation and physical layout activities.

**Commands:**

```bash
# Check Ubuntu version
lsb_release -a

# Check Linux kernel information
uname -a

# Check current working directory
pwd

# List directory contents
ls -la

# Check PDK environment variable
echo $PDK_ROOT

# Check installed EDA tool locations
which magic
which netgen
which xschem
which ngspice
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/01_ubuntu_setup_terminal.png)

### 1.2 EDA Tool Version Verification

Verified the installed versions of Magic VLSI, Netgen, Xschem and Ngspice to check their availability and configuration in the Ubuntu environment.

**Commands:**

```bash
# Magic VLSI version
magic --version

# Netgen version
netgen -version

# Xschem version
xschem --version

# Ngspice version
ngspice --version
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/00_versions.png)

---

## 2. Netgen

Netgen is an open-source netlist comparison tool used for Layout Versus Schematic (LVS) verification. It compares the connectivity of two circuit netlists to identify differences between the physical layout and the reference schematic.

### 2.1 Netgen Console

Explored the Netgen command-line interface to understand its console-based operation and interaction through the terminal.

**Command:**

```bash
# Launch Netgen
netgen
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/02_netgen_console.png)

### 2.2 Netgen LVS

Explored the Netgen Layout Versus Schematic comparison interface to understand the netlist comparison and verification workflow.

LVS verification helps identify:

- Missing or additional devices.
- Connectivity mismatches.
- Incorrect net connections.
- Differences between layout and schematic netlists.
- Device parameter mismatches.

**Command:**

```bash
# General Netgen batch LVS command structure
netgen -batch lvs "layout.spice top_cell" "schematic.spice top_cell" sky130A_setup.tcl lvs_report.txt
```

*Replace the example filenames, cell names, and setup file with the actual files used in the LVS flow.*


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/03_netgen_lvs.png)

### 2.3 Netgen Without Console

Explored the Netgen graphical interface without displaying a separate terminal console. This provides a graphical environment for interacting with the application.

**Command:**

```bash
# Launch the Netgen graphical application
netgen
```

The graphical launch option depends on the installed Netgen build and desktop configuration.


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/04_netgen_noconsole.png)

---

## 3. Xschem

Xschem is an open-source schematic capture tool used to create and inspect electronic circuit designs. It provides a graphical environment for placing components, defining connections and generating netlists for circuit simulation.

### 3.1 Xschem Schematic Editor

Launched Xschem to explore its schematic editor and graphical workspace for creating transistor-level circuit diagrams.

The schematic editor supports:

- Component and device placement.
- Wire connections and net labeling.
- Pin and symbol configuration.
- Power supply and ground connections.
- Schematic editing and inspection.
- SPICE netlist generation.

**Commands:**

```bash
# Launch Xschem
xschem

# Display Xschem version
xschem --version

# Display available command-line options
xschem --help
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/05_xschem_schematic.png)

---

## 4. Magic VLSI

Magic VLSI is an open-source physical layout editor used for integrated circuit layout design and exploration. It supports technology-specific layout operations using the SKY130A PDK.

### 4.1 Magic Layout with Console

Launched Magic VLSI with its command console to explore the graphical layout editor and execute Magic commands while viewing and modifying the physical layout.

The Magic console provides access to layout operations such as:

- Layer selection and inspection.
- Device and geometry creation.
- Shape selection and editing.
- Design rule checking.
- Layout extraction.
- Physical connectivity inspection.

**Commands:**

```bash
# Launch Magic
magic

# Display Magic version
magic --version

# Display available command-line options
magic -help
```

**Useful Magic Console Commands:**

```tcl
# Display information about the selected area
what

# Perform design rule checking
drc check

# Extract layout information
extract all

# Save the current layout
save
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/06_magic_layout_console.png)

### 4.2 Magic Without Console

Opened the Magic graphical layout editor without displaying a separate command console to explore its graphical interface.

**Command:**

```bash
# Launch Magic without a separate console
magic -noconsole
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/SETUP/07_magic_noconsole.png)

---

## 5. CMOS Inverter Design, Simulation & Layout

A CMOS inverter is a fundamental digital logic circuit consisting of a PMOS transistor and an NMOS transistor. It produces an output that is the logical complement of the input.

When the input is LOW, the PMOS transistor turns ON and the NMOS transistor turns OFF, producing a HIGH output.

When the input is HIGH, the NMOS transistor turns ON and the PMOS transistor turns OFF, producing a LOW output.

The following activities cover transistor exploration, schematic creation, testbench preparation, pre-layout simulation, physical layout construction, wiring and output waveform analysis using the SKY130A PDK.

### Inverter Specifications

| **Parameter** | **NFET (M1)** | **PFET (M2)** |
|---|---|---|
| Model | sky130_fd_pr__nfet_01v8 | sky130_fd_pr__pfet_01v8 |
| Width (W) | 4.5 µm | 3 µm |
| Length (L) | 0.18 µm | 0.18 µm |
| Fingers (nf) | 3 | 3 |
| Body | VSS | VDD |

### 5.1 NMOS and PMOS Device Exploration

Explored the NMOS and PMOS transistor devices available in the SKY130A PDK using Magic VLSI.

Examined their device representations and properties to understand their roles in CMOS inverter implementation.

The exploration included:

- NMOS transistor structure and operation.
- PMOS transistor structure and operation.
- Technology-specific device models.
- Transistor width and length parameters.
- Multi-finger transistor configuration.
- Body connections and supply references.

**Commands:**

```bash
# Launch Magic VLSI
magic

# Display available Magic command-line options
magic -help
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/08_nfet_pfet.png)

### 5.2 CMOS Inverter Schematic

Created the transistor-level CMOS inverter schematic using Xschem by connecting the NMOS and PMOS transistors in the standard inverter configuration.

The schematic includes:

- One NMOS transistor and one PMOS transistor.
- Common gate connection for the input signal.
- Common drain connection for the output signal.
- PMOS source connected to VDD.
- NMOS source connected to VSS.
- Appropriate body connections.
- Supply and ground references.

**Commands:**

```bash
# Launch Xschem
xschem

# Display Xschem version
xschem --version
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/09_inverter_schematic.png)

### 5.3 Inverter Testbench Creation

Prepared the CMOS inverter testbench to provide the required input stimulus for circuit simulation.

The testbench defines the simulation conditions required to observe the inverter's input and output responses.

The testbench setup includes:

- Power supply configuration.
- Ground reference.
- Input pulse generation.
- Input rise and fall times.
- Pulse width and period.
- Transient simulation settings.
- Input and output signal observation.

**Commands:**

```bash
# Launch Xschem
xschem

# Launch Ngspice
ngspice
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/10_inverter_tb.png)

### 5.4 Pre-Layout Simulation

Performed pre-layout simulation of the CMOS inverter using Ngspice to examine its electrical behaviour before physical layout implementation.

The simulation helps verify the functional operation of the inverter using the transistor-level schematic and testbench.

The pre-layout simulation involves:

- Loading the generated SPICE netlist.
- Applying the input pulse stimulus.
- Configuring transient analysis.
- Observing input and output voltage levels.
- Verifying the inverter switching behaviour.
- Checking the output response against the input signal.

**Commands:**

```bash
# Launch Ngspice in interactive mode
ngspice

# Load a SPICE netlist from the Ngspice prompt
source <netlist_file>

# Execute the simulation
run

# Display simulation waveforms
plot v(in) v(out)

# Exit Ngspice
quit
```

For batch simulation:

```bash
ngspice -b <netlist_file>
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/11_prelayout_sim.png)

### 5.5 CMOS Inverter Physical Layout

Constructed the CMOS inverter physical layout using Magic VLSI with the SKY130A technology.

The physical layout represents the arrangement of the NMOS and PMOS devices according to the technology-specific design rules.

The layout activity includes:

- NMOS and PMOS device placement.
- Selection of appropriate technology layers.
- Transistor geometry configuration.
- Diffusion and polysilicon regions.
- Well and substrate regions.
- Power and ground connections.
- Layout design rule considerations.

**Commands:**

```bash
# Launch Magic VLSI
magic

# Display Magic version
magic --version
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/12_inverter_layout.png)

### 5.6 Inverter Layout Wiring

Worked on the physical interconnections between the transistor devices to establish the required CMOS inverter connectivity.

The wiring activity includes:

- Connecting the PMOS and NMOS gate terminals to the common input.
- Connecting the drain terminals to the common output.
- Connecting the PMOS source to VDD.
- Connecting the NMOS source to VSS.
- Establishing the required body and well connections.
- Ensuring appropriate physical interconnections between layout layers.

**Useful Magic Console Commands:**

```tcl
# Inspect the selected layout region
what

# Check design rules
drc check

# Extract layout information
extract all

# Save the layout
save
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/13_inverter_wiring.png)

### 5.7 CMOS Inverter Output

Examined the CMOS inverter simulation output to understand the relationship between the applied input stimulus and the resulting output response.

The output observation helps verify the logical operation of the inverter.

Expected behaviour:

| Input (A) | Output (Y) |
|---|---|
| LOW (0) | HIGH (1) |
| HIGH (1) | LOW (0) |

The output is the logical complement of the input.

**Ngspice Commands:**

```bash
# Launch Ngspice
ngspice

# Load the simulation netlist
source <netlist_file>

# Run the simulation
run

# Observe input and output waveforms
plot v(in) v(out)

# Display output voltage
print v(out)

# Exit Ngspice
quit
```


![Screenshot](https://github.com/KarishmaYogesh/VSD_PROGRAM/blob/main/SCREENING/INVERTER/14_inverter_output.png)



**Assessment:** VLSI Design Engineer Program Screening

**Conducted by:** VSD – SFAL – ESSCI – Marvell

**Technology:** SkyWater SKY130A (130 nm)

**Environment:** Ubuntu Linux
