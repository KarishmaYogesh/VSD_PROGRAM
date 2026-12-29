# Day 2 – Chip Floorplanning and Introduction to Library Cells

## Objective

The objective of Day 2 is to understand the fundamentals of chip floorplanning, standard-cell placement, library binding, and cell characterization using the SKY130 PDK and OpenLane flow.

The sessions cover the importance of a good floorplan, utilization factor, aspect ratio, pre-placed cells, decoupling capacitors, power distribution networks, pin placement, and placement blockages. They also introduce standard-cell libraries, placement optimization, cell design, timing characterization, and the parameters used to measure propagation delay and transition time.

---

# 1. SKY130_D2_SK1 – Chip Floorplanning Considerations

## 1.1 Utilization Factor and Aspect Ratio

Floorplanning is an important stage in physical design. It determines how the available chip area is organized before standard-cell placement and routing.

The two important parameters used during floorplanning are utilization factor and aspect ratio.

### Die and Core

**Die:**
- The die is the complete silicon area of the chip.
- It contains the core, I/O pads, and other required physical regions.

**Core:**
- The core is the inner region of the die where standard cells and other functional blocks are placed.
- It provides the area required for implementing the digital logic.

### Utilization Factor

Utilization factor represents the percentage of the core area occupied by standard cells.

It is calculated as:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Ctext%7BUtilization%20Factor%7D%20%3D%20%5Cfrac%7B%5Ctext%7BTotal%20Standard%20Cell%20Area%7D%7D%20%7B%5Ctext%7BTotal%20Core%20Area%7D%7D%5Ctimes%20100" />
</p>

For example, if the standard cells occupy 60% of the core area, the utilization factor is 60%.

**Importance:**
- A very high utilization factor can cause routing congestion.
- A lower utilization factor provides more space for routing.
- Proper utilization helps achieve a balance between area and routability.

### Aspect Ratio

Aspect ratio defines the relationship between the height and width of the core.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Ctext%7BAspect%20Ratio%7D%20%3D%20%5Cfrac%7B%5Ctext%7BCore%20Height%7D%7D%7B%5Ctext%7BCore%20Width%7D%7D" />
</p>

- Aspect ratio = 1: Square-shaped core.
- Aspect ratio less than 1: Wider than it is tall.
- Aspect ratio greater than 1: Taller than it is wide.

A suitable aspect ratio helps organize the core efficiently and supports routing.

## 1.2 Concept of Pre-Placed Cells

Pre-placed cells are physical components placed at predefined locations before automated standard-cell placement begins.

Examples include:

- SRAM blocks
- PLLs
- Hard IP blocks
- Macros
- Tap cells
- End-cap cells

**Why are pre-placed cells required?**

- Large macros need specific locations and orientations.
- Physical-only cells support power integrity and well connections.
- Standard-cell placement must consider these fixed locations.
- The placement and routing tools must avoid occupied regions.

Pre-placement helps establish the physical structure of the design before the remaining standard cells are placed.

## 1.3 Decoupling Capacitors (Decap Cells)

Decoupling capacitors are capacitive cells connected between the power and ground supply rails.

They act as local charge reservoirs and help stabilize the supply voltage during switching activity.

### Why are Decap Cells Required?

When many logic gates switch simultaneously, they can draw a sudden amount of current from the power supply.

This can cause:
- Supply voltage fluctuations.
- IR drop.
- Ground bounce.
- Power supply noise.

Decap cells provide local charge during sudden current demand and help reduce these voltage fluctuations.

**Basic concept:**

- Power connection: VPWR / VDD
- Ground connection: VGND / VSS
- Decoupling capacitance: Connected across the supply rails.

## 1.4 Power Planning

Power planning involves creating a Power Distribution Network (PDN) to distribute power and ground throughout the chip.

The PDN supplies power to standard cells, macros, and other functional blocks.

### Components of Power Distribution Network

**1. Power Rings**

Power rings are created around the core and macros to provide power and ground connections.

**2. Power Stripes**

Power stripes are vertical and horizontal metal structures used to distribute power across the chip.

**3. Power Rails**

Power rails provide local power and ground connections to standard cells.

In the SKY130 flow, metal layers such as `met4` and `met5` can be used for power distribution.

### Importance of Power Planning

- Provides a reliable power supply to all cells.
- Reduces voltage drop across the power network.
- Helps minimize IR drop and ground bounce.
- Improves power integrity and overall design reliability.

## 1.5 Pin Placement and Logical Cell Placement Blockages

### Pin Placement

Pin placement defines the physical locations of input and output pins along the chip boundary.

The pins are assigned to suitable metal layers to simplify signal routing.

Important OpenLane configuration parameters:

| Parameter | Description |
|---|---|
| `FP_IO_VMETAL` | Specifies the vertical metal layer for I/O pins. |
| `FP_IO_HMETAL` | Specifies the horizontal metal layer for I/O pins. |

Proper pin placement helps reduce routing complexity and improves connectivity.

### Placement Blockages

Placement blockages are restricted regions in the core where standard cells are not allowed to be placed.

They are commonly used:
- Around macros and fixed IP blocks.
- In narrow routing channels.
- In congested regions.
- Around areas reserved for special physical structures.

Placement blockages prevent standard cells from occupying regions that must remain available for other purposes.

## 1.6 Floorplan Configuration Parameters

OpenLane uses configuration parameters to control floorplanning.

The default floorplan settings can be inspected in:

```bash
configuration/floorplan.tcl
```

Important parameters:

| Parameter | Description |
|---|---|
| `FP_CORE_UTIL` | Defines the target core utilization. |
| `FP_ASPECT_RATIO` | Defines the core height-to-width ratio. |
| `FP_SIZING` | Selects relative or absolute floorplan sizing. |
| `FP_IO_VMETAL` | Specifies the vertical I/O pin metal layer. |
| `FP_IO_HMETAL` | Specifies the horizontal I/O pin metal layer. |
| `FP_PDN_VOFFSET` | Defines the offset for vertical power stripes. |
| `FP_PDN_VPITCH` | Defines the spacing between vertical power stripes. |
| `FP_PDN_HOFFSET` | Defines the offset for horizontal power stripes. |
| `FP_PDN_HPITCH` | Defines the spacing between horizontal power stripes. |

**Screenshot – Floorplan Configuration**

![Floorplan configuration](Screenshots/00_floorplan_tcl.png)

## 1.7 Lab – Run Floorplan Using OpenLane

After completing synthesis, floorplanning can be executed using the OpenLane interactive Tcl shell.

### Step 1: Start OpenLane

```bash
./flow.tcl -interactive
```

### Step 2: Load the OpenLane Package

```tcl
package require openlane 0.9
```

### Step 3: Prepare the Design

```tcl
prep -design picorv32a
```

### Step 4: Run Synthesis

```tcl
run_synthesis
```

### Step 5: Execute Floorplanning

```tcl
run_floorplan
```

The floorplanning stage creates the initial physical layout structure based on the design configuration and floorplan parameters.

**Screenshot – Running Floorplan**

![Run floorplan 1](Screenshots/01_run_floorplan1.png)

![Run floorplan 2](Screenshots/02_run_floorplan2.png)

## 1.8 Review Floorplan Files

After floorplanning, OpenLane generates DEF files, reports, and logs inside the active run directory.

### List Floorplan Results

```bash
ls designs/picorv32a/runs/<run_tag>/results/floorplan/
```

The results directory contains the generated floorplan layout file, such as:

```text
picorv32a.floorplan.def
```

### Inspect the DEF File

```bash
less designs/picorv32a/runs/<run_tag>/results/floorplan/picorv32a.floorplan.def
```

Press `q` to exit the `less` viewer.

### List Floorplan Reports

```bash
ls designs/picorv32a/runs/<run_tag>/reports/floorplan/
```

### List Floorplan Logs

```bash
ls designs/picorv32a/runs/<run_tag>/logs/floorplan/
```

### What is DEF?

DEF stands for Design Exchange Format.

It describes the physical implementation of a design, including:
- Die and core dimensions.
- Component placement locations.
- I/O pin positions.
- Routing information.
- Physical design constraints.

The floorplan DEF file provides the physical information generated during the floorplanning stage.

**Screenshot – Floorplan DEF File**

![Floorplan DEF](Screenshots/03_floorplan_def.png)

## 1.9 View Floorplan Layout Using Magic

Magic is an open-source VLSI layout editor used to view and inspect physical chip layouts.

After entering the floorplan results directory, launch Magic using the SKY130 technology file.

```bash
magic -T /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech \
  lef read ../../tmp/merged.lef \
  def read picorv32a.floorplan.def &
```

### What Can Be Observed in Magic?

- Core and die boundaries.
- Standard-cell placement regions.
- Power distribution structures.
- Power rails and stripes.
- Tap and decap cells, where present.
- I/O pin locations.

**Screenshot – Floorplan Layout in Magic**

![Floorplan layout](Screenshots/04_floorplan_layout.png)

**Screenshot – Zoomed Floorplan Layout**

![Zoomed floorplan layout](Screenshots/05_flooplan_layout_zoom.png)

---

# 2. SKY130_D2_SK2 – Library Binding and Placement

## 2.1 Netlist Binding and Initial Placement

After synthesis and floorplanning, the design moves to the placement stage.

### What is Netlist Binding?

Netlist binding is the process of associating the logical cells in the synthesized gate-level netlist with their corresponding physical and timing library information.

Different file formats provide different information:

| File | Purpose |
|---|---|
| `.v` | Contains the synthesized gate-level netlist. |
| `.lef` | Contains physical information about standard cells, such as dimensions and pin locations. |
| `.lib` | Contains timing, power, and electrical characteristics of standard cells. |
| `merged.lef` | Combines the relevant physical abstracts used by the physical design flow. |

The physical design tool uses these files to understand how logical gates correspond to actual standard cells.

### What is Global Placement?

Global placement assigns approximate physical `(x, y)` locations to standard cells within the floorplanned core.

The main objective is to distribute cells efficiently while considering:
- Available core area.
- Cell connectivity.
- Estimated wire length.
- Congestion.
- Timing requirements.

## 2.2 Optimize Placement Using Estimated Wire Length and Capacitance

During placement, the tool estimates the interconnect distance between connected cells.

One commonly used estimation method is Half-Perimeter Wire Length (HPWL).

### Half-Perimeter Wire Length

HPWL estimates the minimum bounding-box wire length required to connect a group of pins.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20HPWL%20%3D%20%28X_%7B%5Cmax%7D-X_%7B%5Cmin%7D%29%2B%28Y_%7B%5Cmax%7D-Y_%7B%5Cmin%7D%29" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?X_%7B%5Cmax%7D" />: Maximum X-coordinate of the connected pins.
- <img src="https://latex.codecogs.com/svg.latex?X_%7B%5Cmin%7D" />: Minimum X-coordinate of the connected pins.
- <img src="https://latex.codecogs.com/svg.latex?Y_%7B%5Cmax%7D" />: Maximum Y-coordinate of the connected pins.
- <img src="https://latex.codecogs.com/svg.latex?Y_%7B%5Cmin%7D" />: Minimum Y-coordinate of the connected pins.

### Why Minimize Wire Length?

- Reduces estimated interconnect capacitance.
- Helps reduce interconnect delay.
- Can reduce dynamic power.
- Improves placement quality.

The dynamic power consumed by a capacitive load is approximately:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20P_%7B%5Ctext%7Bdynamic%7D%7D%20%3D%20%5Calpha%20C%20V_%7BDD%7D%5E%7B2%7D%20f" />
</p>

Where:

- <img src="https://latex.codecogs.com/svg.latex?%5Calpha" />: Switching activity factor.
- <img src="https://latex.codecogs.com/svg.latex?C" />: Load capacitance.
- <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" />: Supply voltage.
- <img src="https://latex.codecogs.com/svg.latex?f" />: Switching frequency.

Reducing unnecessary interconnect capacitance can help reduce dynamic power.

## 2.3 Final Placement Optimization

After global placement, detailed placement or legalization refines the cell locations.

### Objectives of Detailed Placement

1. Every standard cell must align with a valid placement row and site.
2. Standard cells must not overlap.
3. Cells must not overlap macros or placement blockages.
4. Power and ground rail alignment must be maintained.
5. Cell locations must satisfy physical placement constraints.

### Global Placement vs Detailed Placement

| Global Placement | Detailed Placement |
|---|---|
| Assigns approximate cell locations. | Refines and legalizes cell locations. |
| Focuses on overall cell distribution. | Focuses on legal placement and local optimization. |
| May contain overlaps during optimization. | Removes illegal overlaps. |
| Considers wire length and congestion. | Ensures cells satisfy placement rows and site constraints. |

## 2.4 Need for Standard-Cell Libraries and Characterization

Standard-cell libraries provide pre-designed and characterized logic cells that can be reused during digital ASIC implementation.

Examples of standard cells include:
- Inverters.
- NAND gates.
- NOR gates.
- AND and OR gates.
- Multiplexers.
- Flip-flops.
- Buffers.

The SKY130 PDK contains standard-cell libraries such as `sky130_fd_sc_hd`.

### Why Are Standard-Cell Libraries Required?

- Avoid designing every logic gate from scratch.
- Provide reusable and verified circuit implementations.
- Help synthesis map RTL logic into physical cells.
- Provide characterized timing and power information.
- Support placement, routing, and timing analysis.

### Library Characterization

Library characterization measures the electrical and timing behaviour of standard cells under different operating conditions.

Important parameters include:

- Propagation delay.
- Output transition time.
- Input capacitance.
- Setup time.
- Hold time.
- Power consumption.

These values are stored in Liberty (`.lib`) files.

### PVT Corners

PVT stands for Process, Voltage, and Temperature.

Cell behaviour changes depending on:
- **Process:** Manufacturing variations.
- **Voltage:** Operating supply voltage.
- **Temperature:** Operating temperature.

Characterization across different PVT corners helps ensure reliable circuit operation under different conditions.

## 2.5 Congestion-Aware Placement Using RePlAce

RePlAce is an open-source global placement engine used in the OpenROAD-based physical design flow.

It optimizes standard-cell placement while considering wire length and placement density.

### Objectives of RePlAce

- Spread cells across the available core area.
- Reduce high-density placement regions.
- Minimize estimated wire length.
- Improve congestion conditions.
- Support better routability during subsequent physical design stages.

Congestion-aware placement is important because excessive cell density can create routing difficulties and lead to physical design violations.

## 2.6 Lab – Run Placement Using OpenLane

After completing floorplanning, execute placement inside the OpenLane interactive Tcl shell.

```tcl
run_placement
```

### Review Placement Results

List the generated placement files:

```bash
ls designs/picorv32a/runs/<run_tag>/results/placement/
```

The results directory contains the placement DEF file, such as:

```text
picorv32a.placement.def
```

List placement reports:

```bash
ls designs/picorv32a/runs/<run_tag>/reports/placement/
```

List placement logs:

```bash
ls designs/picorv32a/runs/<run_tag>/logs/placement/
```
**Screenshot – Placement**

![Placement](Screenshots/07_placement.png)

### View Placement Layout in Magic

```bash
magic -T /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech \
  lef read ../../tmp/merged.lef \
  def read picorv32a.placement.def &
```

The placement DEF file can be opened in Magic to inspect the physical locations of standard cells after placement.

---

# 3. SKY130_D2_SK3 – Cell Design and Characterization Flow

This section introduces how standard cells are designed, laid out, verified, and characterized before being used in digital ASIC implementation.

## 3.1 Inputs for Cell Design Flow

Standard-cell design requires several inputs and constraints before circuit implementation begins.

### 1. Process Design Rules

Process design rules define the physical constraints that must be followed during layout.

Examples:
- Minimum metal width.
- Minimum spacing between metal layers.
- Diffusion dimensions.
- Contact and via dimensions.
- Layer pitch.
- Standard-cell site definitions.

These rules ensure that the layout can be manufactured correctly.

### 2. Device Models and Process Corners

Transistor models describe the electrical behaviour of MOSFET devices.

SPICE models are used to simulate transistor characteristics under different operating conditions.

Process corners represent variations in transistor behaviour due to manufacturing differences.

### 3. Design Specifications

The cell design must satisfy functional and electrical requirements.

Important specifications include:
- Required logic function.
- Output drive strength.
- Input capacitance.
- Fan-out capability.
- Cell area and height.
- Power and ground rail conventions.
- Target rise and fall times.

## 3.2 Circuit Design Step

Circuit design involves creating the transistor-level schematic of the required standard cell.

For a CMOS logic gate, the circuit generally contains:

**Pull-Up Network (PUN):**
- Constructed using PMOS transistors.
- Connects the output to VDD when the required logic condition is satisfied.

**Pull-Down Network (PDN):**
- Constructed using NMOS transistors.
- Connects the output to VSS when the required logic condition is satisfied.

### Transistor Sizing

Transistor dimensions affect:
- Drive strength.
- Propagation delay.
- Rise and fall times.
- Power consumption.
- Cell area.

Transistor sizing is selected to achieve the required performance while balancing area and power.

### Pre-Layout Simulation

Before creating the physical layout, the transistor-level circuit is simulated using SPICE or ngspice.

Common simulations include:
- DC analysis.
- Transient analysis.
- Functional verification.
- Rise and fall time measurements.

These simulations help verify the circuit behaviour before physical implementation.

## 3.3 Layout Design Step

Layout design converts the transistor-level circuit into physical geometries using the required fabrication layers.

For SKY130, Magic can be used as a layout editor.

### Important Layout Activities

1. Draw transistor and interconnect geometries.
2. Follow the SKY130 design rules.
3. Maintain standard-cell height and power rail alignment.
4. Place pins according to the required pin grid.
5. Insert tap and well-tie structures where required.
6. Perform Design Rule Check (DRC).
7. Perform Layout Versus Schematic (LVS).

### DRC – Design Rule Check

DRC verifies whether the physical layout follows the manufacturing design rules.

It checks conditions such as:
- Minimum width.
- Minimum spacing.
- Enclosure.
- Via and contact requirements.

### LVS – Layout Versus Schematic

LVS checks whether the extracted circuit from the physical layout matches the intended schematic or reference netlist.

It verifies:
- Device connectivity.
- Transistor types.
- Device count.
- Circuit connections.

## 3.4 Typical Characterization Flow

After layout verification, the cell is characterized to obtain its timing and power information.

### Steps in Characterization

1. Complete the transistor-level circuit design.
2. Create the physical layout.
3. Perform DRC and LVS.
4. Extract parasitic resistance and capacitance.
5. Simulate the cell using SPICE/ngspice.
6. Run simulations across different input slews and output loads.
7. Generate timing and power information.
8. Prepare the required library views.

### Parasitic Extraction (PEX)

Parasitic extraction identifies the additional resistance and capacitance introduced by physical interconnects and layout structures.

These parasitics affect the actual delay and power of a standard cell.

### Output Views of a Standard Cell

| File / View | Purpose |
|---|---|
| Liberty (`.lib`) | Timing, power, and electrical characteristics. |
| LEF (`.lef`) | Physical abstract, dimensions, and pin information. |
| GDSII | Physical layout representation for fabrication. |
| Verilog | Logical or functional representation. |
| SPICE | Transistor-level circuit representation. |

**Screenshot – Cell Design**

![Cell design](Screenshots/06_cell_design.png)

## 3.5 Inspect SKY130 Standard-Cell Library Files

The installed SKY130 PDK contains standard-cell library files that can be inspected using Linux commands.

### List SPICE Files

```bash
ls "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/spice/" | head
```

### List LEF Files

```bash
ls "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/lef/" | head
```

### List Liberty Files

```bash
ls "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/lib/"
```

These commands help explore the available standard-cell library views.

---

# 4. SKY130_D2_SK4 – General Timing Characterization Parameters

Timing characterization describes how quickly a standard cell responds to an input transition and produces the corresponding output transition.

The two important timing parameters covered in this session are propagation delay and transition time.

## 4.1 Timing Threshold Definitions

Timing measurements use predefined voltage thresholds to identify switching points in input and output waveforms.

Common threshold percentages include:

- 50%: Common reference point for propagation delay measurements.
- 20% and 80%: Common thresholds for measuring signal transition time.
- 10% and 90%: Another commonly used pair for measuring signal transition time.

The exact thresholds depend on the characterization convention and the Liberty library settings.

### Voltage Threshold Calculation

For a signal switching between 0 and <img src="https://latex.codecogs.com/svg.latex?V_%7BDD%7D" />:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B50%5C%25%7D%3D0.5V_%7BDD%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B20%5C%25%7D%3D0.2V_%7BDD%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B80%5C%25%7D%3D0.8V_%7BDD%7D" />
</p>

For 10% and 90% thresholds:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B10%5C%25%7D%3D0.1V_%7BDD%7D" />
</p>

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20V_%7B90%5C%25%7D%3D0.9V_%7BDD%7D" />
</p>

These voltage levels provide reference points for timing and slew measurements.

## 4.2 Propagation Delay

Propagation delay is the time taken for an output signal to respond to a change in the input signal.

It is measured between the input waveform crossing its reference threshold and the corresponding output waveform crossing its reference threshold.

The commonly used reference is 50% of the signal voltage swing.

### High-to-Low Propagation Delay

When the input rises and the output falls:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_%7BpHL%7D%3Dt_%7B%5Ctext%7Boutput%2Cfall%7D%7D-t_%7B%5Ctext%7Binput%2Crise%7D%7D" />
</p>

### Low-to-High Propagation Delay

When the input falls and the output rises:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_%7BpLH%7D%3Dt_%7B%5Ctext%7Boutput%2Crise%7D%7D-t_%7B%5Ctext%7Binput%2Cfall%7D%7D" />
</p>

The average propagation delay is:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_p%3D%5Cfrac%7Bt_%7BpHL%7D%2Bt_%7BpLH%7D%7D%7B2%7D" />
</p>

Where:
- <img src="https://latex.codecogs.com/svg.latex?t_%7BpHL%7D" />: High-to-low propagation delay.
- <img src="https://latex.codecogs.com/svg.latex?t_%7BpLH%7D" />: Low-to-high propagation delay.
- <img src="https://latex.codecogs.com/svg.latex?t_p" />: Average propagation delay.

## 4.3 Transition Time (Slew)

Transition time describes how quickly a signal changes from one logic level to another.

It is also known as signal slew.

Two important measurements are:

**Rise Time (<img src="https://latex.codecogs.com/svg.latex?t_r" />):**

The time taken for a signal to transition from a lower voltage threshold to a higher voltage threshold.

For 10% and 90% thresholds:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_r%3Dt_%7B90%5C%25%2Crise%7D-t_%7B10%5C%25%2Crise%7D" />
</p>

**Fall Time (<img src="https://latex.codecogs.com/svg.latex?t_f" />):**

The time taken for a signal to transition from a higher voltage threshold to a lower voltage threshold.

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20t_f%3Dt_%7B10%5C%25%2Cfall%7D-t_%7B90%5C%25%2Cfall%7D" />
</p>

### Importance of Transition Time

- Affects the delay of downstream cells.
- Influences signal integrity.
- Affects short-circuit power consumption.
- Helps determine whether signal transitions satisfy timing constraints.

## 4.4 Inspect Timing Thresholds in SKY130 Liberty Files

The Liberty files contain threshold definitions used during cell characterization.

The following command searches for threshold attributes in the SKY130 high-density standard-cell library.

```bash
grep -E "input_threshold_pct_|output_threshold_pct_|slew_lower_threshold_pct_|slew_upper_threshold_pct_" \
  "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/lib/"*.lib | head -n 20
```

### Attributes to Observe

| Liberty Attribute | Description |
|---|---|
| `input_threshold_pct_rise` | Input rising reference threshold. |
| `input_threshold_pct_fall` | Input falling reference threshold. |
| `output_threshold_pct_rise` | Output rising reference threshold. |
| `output_threshold_pct_fall` | Output falling reference threshold. |
| `slew_lower_threshold_pct_rise` | Lower threshold for rising slew measurement. |
| `slew_upper_threshold_pct_rise` | Upper threshold for rising slew measurement. |
| `slew_lower_threshold_pct_fall` | Lower threshold for falling slew measurement. |
| `slew_upper_threshold_pct_fall` | Upper threshold for falling slew measurement. |

The command helps identify the percentage thresholds specified in the installed Liberty files.

---

# 5. Key Takeaways

- Understood the difference between die area and core area.
- Learned how utilization factor and aspect ratio influence floorplan quality.
- Understood the purpose of pre-placed cells, decoupling capacitors, and placement blockages.
- Learned how power rings, power stripes, and power rails form the Power Distribution Network.
- Explored the OpenLane floorplan configuration parameters.
- Executed the floorplanning stage using `run_floorplan`.
- Inspected the generated floorplan DEF file, reports, and logs.
- Viewed the physical floorplan layout using Magic.
- Understood netlist binding and the role of LEF and Liberty files.
- Learned the difference between global placement and detailed placement.
- Understood how RePlAce performs congestion-aware global placement.
- Learned the standard-cell design flow, including circuit design, layout, DRC, LVS, and characterization.
- Explored SKY130 standard-cell library files.
- Understood timing thresholds, propagation delay, rise time, and fall time.
- Practiced commands for inspecting floorplan, placement, and library files.

# 7. Conclusion

Day 2 provided a detailed understanding of chip floorplanning and the introduction to standard-cell libraries. The practical sessions helped me execute floorplanning using OpenLane, inspect the generated DEF files, and visualize the physical layout using Magic.

I also learned how standard-cell libraries connect logical design to physical implementation, how placement optimization improves cell distribution, and how standard cells are designed and characterized. Finally, the timing characterization concepts helped me understand propagation delay, transition time, and the importance of Liberty timing thresholds in digital ASIC design.
