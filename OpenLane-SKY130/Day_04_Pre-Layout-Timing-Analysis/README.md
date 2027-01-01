# Day 4 – Pre-Layout Timing Analysis (SKY130)

## Overview

Day 4 focuses on timing modelling, static timing analysis (STA), clock tree synthesis (CTS), and timing optimization using the SKY130 PDK.

The main objective is to understand how timing information is represented in Liberty (`.lib`) files, how OpenSTA analyses setup and hold constraints, and how clock distribution affects timing in a digital design.

The day is divided into four major sections:

1. **Timing Modelling Using Delay Tables:** Understanding routing tracks, converting Magic layouts into LEF, integrating custom standard cells into synthesis, and understanding NLDM delay tables.
2. **Timing Analysis with Ideal Clocks Using OpenSTA:** Understanding setup time, clock jitter, uncertainty, and performing pre-layout timing analysis.
3. **Clock Tree Synthesis Using TritonCTS:** Understanding clock distribution, H-tree topology, crosstalk, shielding, and running CTS.
4. **Timing Analysis with Real Clocks Using OpenSTA:** Analysing setup and hold timing with propagated clocks, understanding clock skew, and performing timing ECOs.

**Tools used:** OpenLane, OpenSTA, TritonCTS, Magic, Yosys, SKY130 PDK, Linux and Git.

---

# 1. SKY130_D4_SK1 – Timing Modelling Using Delay Tables

This section introduces the process of converting a custom standard-cell layout into a format that physical design tools can understand. It also explains how Liberty timing libraries describe cell delay and output transition using lookup tables.

## 1.1 SKY_L1 – Lab Steps to Convert Grid Information to Track Information

### What is a Routing Grid?

A routing grid defines the positions where routing wires and pins can be placed in a physical design.

Routing tracks are defined by their pitch and offset.

- **Pitch:** Distance between two consecutive routing tracks.
- **Offset:** Distance from the reference origin to the first routing track.
- **X-direction:** Horizontal routing information.
- **Y-direction:** Vertical routing information.

The routing grid ensures that standard-cell pins align with the routing tracks used by the physical design tools.

### Understanding tracks.info

The `tracks.info` file contains routing track information for different metal layers.

It defines the track direction, pitch and offset.

Example:

```text
li1 X 0.23 0.115
li1 Y 0.23 0.115
met1 X 0.34 0.17
met1 Y 0.34 0.17
```

The values above are illustrative; the actual values must be taken from the installed PDK.

### Important Commands

Locate the track information file:

```bash
find $PDK_ROOT -name "tracks.info"
```

Display its contents:

```bash
cat <path_to_tracks.info>
```

Search for a particular routing layer:

```bash
grep "met1" <path_to_tracks.info>
```

Open the custom inverter layout:

```bash
magic -T sky130A.tech sky130_fd_sc_hd__vsdinv.mag &
```

### Important Layers

- `li1` – Local interconnect layer.
- `met1` – Metal 1 routing layer.
- `met2` – Metal 2 routing layer.

The custom inverter's pins must align with the appropriate routing tracks so that the router can connect them correctly.

### Screenshot – Routing Grid Information

![Grid information in the console](Screenshots/00_grid_file_console.png)

### Screenshot – Grid Information in Magic

![Routing grid displayed in Magic](Screenshots/01_grid_magic.png)

## 1.2 SKY_L2 – Lab Steps to Convert Magic Layout to Standard Cell LEF

### What is LEF?

LEF stands for Library Exchange Format.

It describes the abstract physical information of a standard cell, which is used by placement and routing tools.

A LEF file contains:

- Cell dimensions.
- Pin names and locations.
- Pin directions.
- Routing layers.
- Power and ground pins.
- Obstruction information.

### Preparing the Custom Inverter Layout

Before generating the LEF file, the Magic layout must have properly defined labels and ports.

The custom inverter contains four important pins:

| Pin | Direction | Description |
|---|---|---|
| A | INPUT | Input signal |
| Y | OUTPUT | Output signal |
| VPWR | INOUT | Power supply |
| VGND | INOUT | Ground |

The labels must be assigned to the correct physical layers and connected to the corresponding layout geometry.

### Generating the LEF File

Inside the Magic console:

```tcl
lef write sky130_vsdinv.lef
```

This exports the abstract physical view of the inverter.

The generated LEF contains the cell boundary, pin geometries and obstruction information.

### Important Files

- `.mag` – Magic layout file.
- `.lef` – Abstract physical representation.
- `.lib` – Timing and power information.

The LEF and Liberty files are both required for proper physical and timing integration.

### Screenshot – LEF File Creation

![Creating the standard cell LEF file](Screenshots/02_lef_file_creation.png)

## 1.3 SKY_L3 – Introduction to Timing Libraries and Including a New Cell in Synthesis

### What is a Liberty File?

A Liberty file (`.lib`) describes the electrical, timing and power characteristics of standard cells.

It is used by synthesis and static timing analysis tools.

A Liberty file contains:

- Operating conditions.
- Process, Voltage and Temperature (PVT) information.
- Cell area.
- Leakage power.
- Input capacitance.
- Output functions.
- Timing arcs.
- Propagation delay.
- Output transition time.

### Important Liberty Parameters

| Parameter | Description |
|---|---|
| `cell` | Defines a standard cell |
| `area` | Physical cell area |
| `pin` | Defines a cell pin |
| `direction` | Input or output direction |
| `capacitance` | Input pin capacitance |
| `function` | Logical function of an output |
| `max_capacitance` | Maximum load capacitance |
| `max_transition` | Maximum permitted output transition |
| `cell_rise` | Delay when output rises |
| `cell_fall` | Delay when output falls |
| `rise_transition` | Output rising transition |
| `fall_transition` | Output falling transition |

### PVT Conditions

PVT stands for:

- **Process:** Manufacturing process variation.
- **Voltage:** Operating supply voltage.
- **Temperature:** Operating temperature.

These conditions influence transistor performance and therefore the timing characteristics of a standard cell.

### Integrating the Custom Inverter into OpenLane

The custom inverter `sky130_vsdinv` must be included in the synthesis and physical design flow.

The required files include:

- Custom LEF file.
- Custom Liberty file.

In the OpenLane configuration file (`config.tcl`), the additional files can be specified using:

```tcl
set ::env(EXTRA_LEFS) [list $::env(DESIGN_DIR)/src/sky130_vsdinv.lef]

set ::env(EXTRA_LIBS) [list $::env(DESIGN_DIR)/src/sky130_vsdinv.lib]
```

The exact paths depend on the project directory.

### Synthesis Configuration

Important synthesis settings include:

```tcl
set ::env(SYNTH_STRATEGY) "DELAY 0"
set ::env(SYNTH_BUFFERING) 1
set ::env(SYNTH_SIZING) 1
```

These settings control synthesis optimization, buffering and cell sizing. The custom cell must also be made available to the technology-mapping flow; merely adding a LEF and Liberty file does not guarantee that Yosys will select it.

### Screenshot – Preparation and Override Configuration

![Preparing the custom standard cell and overriding the configuration](Screenshots/03_prep_override.png)

## 1.4 SKY_L4 – Introduction to Delay Tables

### What are Delay Tables?

Delay tables are used by Static Timing Analysis tools to calculate the propagation delay and output transition time of standard cells.

Instead of performing transistor-level SPICE simulations for every gate during STA, timing tools use pre-characterized values stored in the Liberty file.

The commonly used model is NLDM.

### What is NLDM?

NLDM stands for Non-Linear Delay Model.

It represents cell timing characteristics using two-dimensional lookup tables.

The two main input parameters are:

1. Input transition time (input slew).
2. Output load capacitance.

The output of the table provides the cell delay and output transition time.

### Understanding the Two Axes

**Index 1 – Input Slew**

Represents the transition time of the input signal.

**Index 2 – Output Load**

Represents the capacitance connected to the output of the cell.

### Delay Table Parameters

| Parameter | Description |
|---|---|
| `cell_rise` | Output rising propagation delay |
| `cell_fall` | Output falling propagation delay |
| `rise_transition` | Output rising slew |
| `fall_transition` | Output falling slew |
| `index_1` | Input slew values |
| `index_2` | Output load values |

### Example of a Two-Dimensional Delay Table

| Input Slew / Output Load | 0.01 pF | 0.02 pF | 0.03 pF |
|---|---:|---:|---:|
| 0.01 ns | 0.02 ns | 0.03 ns | 0.04 ns |
| 0.02 ns | 0.03 ns | 0.04 ns | 0.05 ns |
| 0.03 ns | 0.04 ns | 0.05 ns | 0.06 ns |

*Illustrative values only.*

The delay generally increases when the input slew or output load increases.

## 1.5 SKY_L5 – Delay Table Usage Part 1

### Timing Arcs

A timing arc represents the timing relationship between an input pin and an output pin of a cell.

For a CMOS inverter:

- Input A is the input pin.
- Output Y is the output pin.
- When A rises, Y falls.
- When A falls, Y rises.

The inverter has a negative-unate timing relationship.

### Negative-Unate Timing Arc

A negative-unate cell produces an output transition opposite to the input transition.

| Input Transition | Output Transition | Timing Table |
|---|---|---|
| Rising | Falling | `cell_fall` |
| Falling | Rising | `cell_rise` |

### Understanding Two-Dimensional Interpolation

The actual input slew and output load may not exactly match the values available in the delay table.

In that situation, STA uses interpolation to estimate the delay between the available entries.

Suppose the actual input slew and output load fall between four table points. The four delay values are D11, D12, D21 and D22 (first digit: slew point, second digit: load point).

First, interpolate along the input slew axis:

```text
D1 = D11 + ((x - x1) / (x2 - x1)) × (D21 - D11)
D2 = D12 + ((x - x1) / (x2 - x1)) × (D22 - D12)
```

Then interpolate along the output load axis:

```text
D = D1 + ((y - y1) / (y2 - y1)) × (D2 - D1)
```

Where:

- x = Actual input slew.
- y = Actual output load.
- x1, x2 = Adjacent input slew values.
- y1, y2 = Adjacent output load values.

The resulting value is the estimated cell delay for the actual operating condition.

## 1.6 SKY_L6 – Delay Table Usage Part 2

### Slew and Load Violations

A standard cell must operate within its specified electrical limits.

Two important constraints are:

**1. Maximum Capacitance**

`max_capacitance` defines the maximum output load that a cell is permitted to drive.

When the load exceeds this limit, the cell may not meet the required timing and electrical constraints.

**2. Maximum Transition**

`max_transition` defines the maximum permitted signal transition time.

A slow transition can cause timing problems and affect the reliability of downstream logic.

### Extrapolation

Interpolation is used when the actual operating point falls between the table entries.

Extrapolation is required when the operating point falls outside the available table range.

Extrapolated values can be less accurate because they are estimated beyond the characterized range.

### Timing Optimization

Timing violations can be reduced using:

- Buffer insertion.
- Cell upsizing.
- Reducing fanout.
- Reducing load capacitance.
- Optimizing combinational logic.
- Improving the routing structure.

### Cell Upsizing

A larger drive-strength cell can drive a higher capacitive load more effectively.

However, upsizing can increase:

- Cell area.
- Dynamic power.
- Leakage power.

Therefore, timing optimization involves balancing area, power and performance.

## 1.7 SKY_L7 – Configuring Synthesis Settings to Fix Slack and Include VSDINV

### What is Slack?

Slack is the difference between the required arrival time and the actual arrival time of a signal.

```text
Slack = Required Arrival Time - Actual Arrival Time
```

- Positive slack: Timing requirement is met.
- Zero slack: Signal arrives exactly at the required time.
- Negative slack: Timing violation.

### Important OpenLane Synthesis Settings

```tcl
set ::env(SYNTH_STRATEGY) "DELAY 0"
set ::env(SYNTH_BUFFERING) 1
set ::env(SYNTH_SIZING) 1
set ::env(SYNTH_MAX_FANOUT) 6
```

These are example settings; the valid values and their effects depend on the OpenLane version.

### Synthesis Flow

The general flow is:

1. Update the `config.tcl` file.
2. Include the custom LEF and Liberty files.
3. Configure synthesis optimization settings.
4. Run synthesis.
5. Inspect the synthesis reports.
6. Check whether the custom inverter is present in the gate-level netlist.

### Important OpenLane Commands

For the classic OpenLane flow:

```bash
flow.tcl -interactive
```

Inside the OpenLane terminal:

```tcl
package require openlane 0.9

prep -design picorv32a -tag day4
run_synthesis
```

The exact design and tag should match the working project.

After synthesis, inspect the generated reports and netlist.

```bash
find designs/picorv32a/runs -name "*.v"
find designs/picorv32a/runs -name "*synthesis*"
```

Search the generated netlist for the custom cell:

```bash
grep -n "sky130_vsdinv" <gate_level_netlist.v>
```

**Verification:**

- Check whether the custom cell appears in the synthesized netlist.
- Check the synthesis reports.
- Compare timing results before and after changing synthesis settings.

### Screenshot – Running Synthesis

![Running synthesis in OpenLane](Screenshots/04_run_synthesis_.png)

---

# 2. SKY130_D4_SK2 – Timing Analysis with Ideal Clocks Using OpenSTA

This section introduces setup timing analysis and clock uncertainty. It also explains how to configure OpenSTA to analyse the synthesized gate-level netlist before clock tree synthesis.

## 2.1 SKY_L1 – Setup Timing Analysis and Introduction to Flip-Flop Setup Time

### What is Setup Time?

Setup time is the minimum amount of time that input data must remain stable before the active clock edge of a flip-flop.

It ensures that the flip-flop captures the correct data value.

If data arrives too late, the flip-flop may enter a metastable state or capture an incorrect value.

### Launch and Capture Flip-Flops

A register-to-register timing path consists of:

1. Launch flip-flop.
2. Clock-to-Q delay.
3. Combinational logic.
4. Capture flip-flop.

The launch flip-flop sends data, and the capture flip-flop receives it.

### Timing Path

```text
Clock
  |
  v
Launch Flip-Flop
  |
  | Clock-to-Q Delay (Tcq)
  v
Combinational Logic
  |
  | Combinational Delay (Tcomb)
  v
Capture Flip-Flop
  |
  | Setup Time (Tsetup)
  v
Data Successfully Captured
```

### Setup Timing Equation for Ideal Clocks

```text
Tcq + Tcomb + Tsetup ≤ Tclk
```

Where:

- Tcq = Clock-to-Q delay.
- Tcomb = Combinational logic delay.
- Tsetup = Setup time of the capture flip-flop.
- Tclk = Clock period.

### Setup Slack

```text
Setup Slack = RAT - AAT
```

Where:

- RAT = Required Arrival Time.
- AAT = Actual Arrival Time.

A negative setup slack indicates that data arrives later than the required time.

## 2.2 SKY_L2 – Introduction to Clock Jitter and Uncertainty

### What is Clock Jitter?

Clock jitter is the variation in the timing of clock edges from their ideal positions.

It can occur due to:

- Power supply fluctuations.
- PLL instability.
- Noise.
- Clock source variations.

Jitter changes the effective time available for data transfer.

### What is Clock Uncertainty?

Clock uncertainty is a timing margin specified in the timing constraints to account for clock imperfections.

It can include:

- Clock jitter.
- Estimated clock skew.
- Timing guardband.

In an ideal-clock analysis, physical clock insertion delays are not modelled through a clock tree. Uncertainty can still account for expected clock variations.

### Setup Timing Equation with Clock Uncertainty

```text
Tcq + Tcomb + Tsetup ≤ Tclk - Tuncertainty
```

The available time for data propagation is reduced by clock uncertainty.

### Defining Clock Uncertainty in SDC

```tcl
create_clock -name core_clk -period 10 [get_ports clk]

set_clock_uncertainty 0.2 [get_clocks core_clk]
```

Here:

- Clock period = 10 ns.
- Clock uncertainty = 0.2 ns.

The values are illustrative and should be replaced with the actual design constraints.

## 2.3 SKY_L3 – Configuring OpenSTA for Post-Synthesis Timing Analysis

### What is OpenSTA?

OpenSTA is an open-source Static Timing Analysis tool used to analyse timing paths in digital designs.

It reads:

- Liberty files.
- Gate-level Verilog netlists.
- SDC timing constraints.
- Parasitic information, when available.

It calculates timing paths, arrival times, required times and slack.

### Preparing the STA Configuration File

Create a configuration file:

```bash
touch pre_sta.conf
```

Open it:

```bash
gedit pre_sta.conf
```

Example configuration:

```tcl
# Read timing libraries
read_liberty <sky130_max.lib>
read_liberty <sky130_vsdinv.lib>

# Read synthesized gate-level netlist
read_verilog <gate_level_netlist.v>

# Link top-level design
link_design picorv32a

# Read timing constraints
read_sdc <my_base.sdc>

# Timing reports
report_checks -path_delay max
report_wns
report_tns
```

The correct Liberty files, netlist path and SDC file must be supplied from the generated design run. For full min/max analysis, load the appropriate timing corners and establish the corresponding analysis setup.

### Running OpenSTA

```bash
sta pre_sta.conf
```

### Important OpenSTA Commands

| Command | Purpose |
|---|---|
| `read_liberty` | Reads the timing library |
| `read_verilog` | Reads the gate-level netlist |
| `link_design` | Links the top-level module |
| `read_sdc` | Reads timing constraints |
| `report_checks` | Reports timing paths |
| `report_wns` | Reports worst negative slack |
| `report_tns` | Reports total negative slack |
| `report_clock_properties` | Reports clock information |

### Analysing Timing Paths

For maximum-delay analysis:

```tcl
report_checks -path_delay max
```

For minimum-delay analysis:

```tcl
report_checks -path_delay min
```

To display additional information:

```tcl
report_checks -path_delay min_max -fields {slew cap fanout}
```

The reports help identify:

- Critical paths.
- Setup violations.
- Hold violations.
- High-fanout nets.
- Large cell delays.
- Excessive capacitance.

## 2.4 SKY_L4 – Optimizing Synthesis to Reduce Setup Violations

After performing STA, the critical paths are examined to understand why timing requirements are not being met.

### Common Causes of Setup Violations

- Excessive combinational logic depth.
- High fanout.
- Large capacitive loads.
- Weak drive-strength cells.
- Incorrect timing constraints.
- Long signal paths.

### Important Synthesis Parameters

```tcl
set ::env(SYNTH_STRATEGY) "DELAY 0"
set ::env(SYNTH_MAX_FANOUT) 6
set ::env(SYNTH_BUFFERING) 1
set ::env(SYNTH_SIZING) 1
```

These parameters help control the synthesis optimization strategy.

### Optimization Steps

1. Analyse the worst timing path.
2. Identify the cells responsible for high delay.
3. Check the fanout and output capacitance.
4. Change the synthesis strategy if necessary.
5. Enable suitable buffering and sizing.
6. Run synthesis again.
7. Run OpenSTA on the updated netlist.
8. Compare WNS and TNS.

### Important Timing Metrics

**Worst Negative Slack (WNS):**

The worst slack value among all timing paths.

**Total Negative Slack (TNS):**

The sum of negative slack values across all violating timing paths.

The objective is to reduce negative slack and satisfy the timing constraints.

---

# 3. SKY130_D4_SK3 – Clock Tree Synthesis Using TritonCTS and Signal Integrity

This section introduces clock distribution in a physical design and explains how clock tree synthesis reduces clock arrival-time differences between sequential elements.

## 3.1 SKY_L1 – Clock Tree Routing and Buffering Using the H-Tree Algorithm

### What is Clock Tree Synthesis?

Clock Tree Synthesis (CTS) is the process of building a physical clock distribution network to deliver the clock signal to all sequential elements in a design.

Before CTS, the clock is generally treated as an ideal network during pre-CTS timing analysis.

After CTS, the clock network contains actual clock buffers and routing.

### Why is CTS Required?

A clock signal must reach thousands of flip-flops across a chip.

Without a proper clock distribution network:

- Clock arrival times may differ.
- Clock transitions may become slow.
- Large clock loads may cause excessive delay.
- Setup and hold timing can be affected.

### Clock Insertion Delay

Clock insertion delay is the time taken by the clock signal to travel from the clock source to a clock sink.

### Clock Skew

Clock skew is the difference in clock arrival time between two sequential elements.

```text
Tskew = Tcapture - Tlaunch
```

Where:

- Tcapture = Capture clock arrival time.
- Tlaunch = Launch clock arrival time.

### H-Tree Clock Distribution

An H-tree is a clock distribution structure that uses symmetrical branching to distribute the clock signal.

It attempts to make the clock path lengths from the root to the sinks equal.

Advantages:

- Reduces clock skew.
- Provides balanced clock distribution.
- Helps synchronize sequential elements.
- Supports predictable clock arrival times.

### Clock Buffering

Clock buffers are inserted to:

- Drive large clock loads.
- Improve clock transition time.
- Reduce excessive fanout.
- Distribute the clock to multiple branches.

## 3.2 SKY_L2 – Crosstalk and Clock Net Shielding

### What is Crosstalk?

Crosstalk is an unwanted electrical interaction between neighbouring signal wires due to coupling capacitance and inductance.

When two wires are placed close to each other, switching activity on one wire can affect the voltage and timing of the other wire.

### Effects of Crosstalk

- Delay variation.
- Signal glitches.
- Timing violations.
- Changes in signal transition time.
- Clock arrival-time variations.

### Capacitive Coupling

Adjacent routing wires have coupling capacitance.

A switching signal on one wire can induce unwanted voltage changes on a neighbouring wire.

Depending on the switching direction of the neighbouring signals, crosstalk can either increase or decrease the effective delay.

### Clock Net Shielding

Clock nets are sensitive because they distribute timing information throughout the design.

Shielding reduces coupling by placing a power or ground conductor between sensitive clock wires and neighbouring signal wires.

Common shielding techniques:

- Ground shielding.
- Power shielding.
- Increasing spacing between wires.
- Using appropriate routing layers.

### Why is Clock Shielding Important?

Clock shielding helps:

- Reduce capacitive coupling.
- Improve clock signal integrity.
- Reduce unwanted glitches.
- Improve timing predictability.

## 3.3 SKY_L3 – Lab Steps to Run CTS Using TritonCTS

### What is TritonCTS?

TritonCTS is an open-source Clock Tree Synthesis tool used in the OpenROAD physical design flow.

It creates the clock distribution network by inserting clock buffers and connecting clock sinks.

### Preparing the Design

Before CTS, the design must pass through the required physical design stages.

The general sequence is:

```text
Synthesis
    |
    v
Floorplanning
    |
    v
Placement
    |
    v
Clock Tree Synthesis
    |
    v
Post-CTS Timing Analysis
```

### Running OpenLane

Start OpenLane:

```bash
flow.tcl -interactive
```

Load the design:

```tcl
package require openlane 0.9

prep -design picorv32a -tag day4
```

Run the required stages:

```tcl
run_synthesis
run_floorplan
run_placement
run_cts
```

The exact stage commands and availability depend on the OpenLane version and the existing run state.

### CTS Configuration

Clock buffer configuration is controlled through the CTS settings.

Important parameters include:

- Clock buffer cells.
- Clock inverter cells.
- Clock root configuration.
- Maximum clock transition.
- Maximum capacitance.
- Clock sink clustering.
- Clock routing layers.

The selected clock buffer cells must exist in the loaded Liberty and LEF libraries.

### What Happens During CTS?

1. The clock network is analysed.
2. Clock sinks are identified.
3. Clock buffers are inserted.
4. The clock network is routed.
5. Clock arrival times are balanced.
6. Clock skew and insertion delay are calculated.

### Screenshot – Running Floorplan

![Running floorplanning in OpenLane](Screenshots/05_run_floorplan_.png)

### Screenshot – Running Placement

![Running placement in OpenLane](Screenshots/06_run_placement_.png)

### Screenshot – Magic Commands

![Magic commands used during physical design](Screenshots/07_magic_command.png)

### Screenshot – Physical Layout View 1

![Physical design layout view](Screenshots/08_magic_layout_1.png)

### Screenshot – Physical Layout View 2

![Physical design layout view](Screenshots/09_magic_layout_2.png)

### Screenshot – Custom Inverter Layout

![Custom inverter layout](Screenshots/10_magic_inverter.png)

## 3.4 SKY_L4 – Lab Steps to Verify CTS Runs

After CTS, the clock tree must be verified to ensure that the clock distribution network has been generated correctly.

### Verification Steps

1. Inspect the CTS logs.
2. Check the number of inserted clock buffers.
3. Check the number of clock sinks.
4. Inspect clock insertion delay.
5. Check clock skew.
6. Inspect the generated layout and routing.
7. Run timing analysis using propagated clocks.

### Important Checks

| Parameter | Description |
|---|---|
| Clock Buffer Count | Number of inserted clock buffers |
| Clock Sink Count | Number of clock endpoints |
| Clock Insertion Delay | Clock propagation time |
| Clock Skew | Difference in clock arrival times |
| Clock Transition | Clock signal slew |
| Clock Routing | Physical clock network connections |

After verifying CTS, the design is ready for real-clock timing analysis.

---

# 4. SKY130_D4_SK4 – Timing Analysis with Real Clocks Using OpenSTA

This section introduces timing analysis after clock tree synthesis. Unlike ideal-clock analysis, real-clock analysis considers actual clock insertion delays and clock skew.

## 4.1 SKY_L1 – Setup Timing Analysis Using Real Clocks

### Ideal Clock vs Real Clock

**Ideal Clock:**

- Assumes zero physical clock insertion delay.
- Does not model an actual clock buffer network.
- Uses clock uncertainty to account for timing margins.

**Real Clock:**

- Includes clock buffer delays.
- Includes physical clock insertion delay.
- Considers launch and capture clock arrival times.
- Includes clock skew.

### Clock Insertion Delay

Clock insertion delay is the time taken for the clock signal to travel through the clock tree from the clock source to the sequential element.

There are two important clock arrival times:

- Launch clock arrival time.
- Capture clock arrival time.

### Clock Skew

```text
Tskew = Tclk_capture - Tclk_launch
```

**Positive skew:**

Capture clock arrives later than launch clock.

- Helps setup timing.
- Can make hold timing more difficult.

**Negative skew:**

Capture clock arrives earlier than launch clock.

- Makes setup timing more difficult.
- Can help hold timing.

### Real-Clock Setup Timing Equation

```text
Tclk_launch + Tcq + Tcomb + Tsetup ≤ Tclk + Tclk_capture - Tuncertainty
```

Rearranging:

```text
Tcq + Tcomb + Tsetup ≤ Tclk + Tskew - Tuncertainty
```

Positive skew increases the available setup time, while negative skew reduces it.

### Setup Timing Check

Setup analysis checks the maximum data path delay against the required capture clock edge.

The objective is to ensure that the data reaches the capture flip-flop before its setup requirement.

### Screenshot – Base SDC File

![Base SDC timing constraints](Screenshots/11_my_base_sdc.png)

## 4.2 SKY_L2 – Hold Timing Analysis Using Real Clocks

### What is Hold Time?

Hold time is the minimum amount of time that data must remain stable after the active clock edge of a flip-flop.

It ensures that the captured data is not overwritten too early.

### Hold Timing Equation

For a real-clock path:

```text
Tclk_launch + Tcq_min + Tcomb_min ≥ Tclk_capture + Thold + Tuncertainty
```

Rearranging:

```text
Tcq_min + Tcomb_min ≥ Thold + Tskew + Tuncertainty
```

Positive clock skew can make hold timing more difficult because the capture clock arrives later than the launch clock.

### Why are Hold Violations Important After CTS?

Before CTS, ideal clock assumptions may hide the effects of physical clock skew.

After CTS, the launch and capture clock paths can have different delays.

This can introduce hold violations even when the design passed earlier timing checks.

### Important Difference Between Setup and Hold

| Setup Check | Hold Check |
|---|---|
| Checks maximum data path delay | Checks minimum data path delay |
| Data must arrive early enough | Data must not arrive too early |
| Depends on clock period | Independent of clock period for same-edge hold checks |
| Positive skew generally helps | Positive skew generally hurts |

## 4.3 SKY_L3 – Analysing Timing with Real Clocks Using OpenSTA

### Preparing Post-CTS Timing Analysis

After CTS, OpenSTA must use the updated gate-level netlist and timing information.

The required inputs include:

- Post-CTS gate-level netlist.
- Liberty timing files.
- SDC constraints.
- SPEF parasitic information, when available.

### Loading the Timing Files

Example OpenSTA configuration:

```tcl
# Read timing libraries
read_liberty -max <sky130_max.lib>
read_liberty -min <sky130_min.lib>

# Read post-CTS netlist
read_verilog <post_cts_netlist.v>

# Link design
link_design picorv32a

# Read constraints
read_sdc <my_base.sdc>

# Read extracted parasitics, if available
read_spef <design.spef>

# Propagate the clock
set_propagated_clock [all_clocks]
```

The actual min/max corner setup must match the library and analysis configuration.

### Running Setup Analysis

```tcl
report_checks -path_delay max
```

This examines the maximum-delay paths for setup timing.

### Running Hold Analysis

```tcl
report_checks -path_delay min
```

This examines the minimum-delay paths for hold timing.

### Additional Timing Reports

```tcl
report_wns
report_tns
report_clock_properties
```

To inspect additional timing information:

```tcl
report_checks -path_delay min_max -fields {slew cap fanout}
```

### What to Observe?

- Launch clock path.
- Capture clock path.
- Clock insertion delay.
- Data path delay.
- Clock skew.
- Setup slack.
- Hold slack.

Comparing the launch and capture clock paths helps identify skew-related timing violations.

## 4.4 SKY_L4 – Executing OpenSTA with Correct Timing Libraries and CTS Assignment

### Why are Correct Timing Libraries Required?

STA results depend on the timing models used for the cells in the design.

If the wrong Liberty files are loaded, the reported delays may not represent the intended process corner.

### Timing Corners

| Timing Analysis | Library Requirement | Purpose |
|---|---|---|
| Setup | Slow/max corner | Checks maximum data delay |
| Hold | Fast/min corner | Checks minimum data delay |

### CTS Buffer Assignment

The CTS buffer cells must be present in the loaded timing libraries.

Examples of Sky130 clock buffer cells include:

```text
sky130_fd_sc_hd__clkbuf_1
sky130_fd_sc_hd__clkbuf_2
sky130_fd_sc_hd__clkbuf_4
```

The actual available cells depend on the installed library.

### Important Checks

- Correct Liberty files are loaded.
- CTS buffer cells are available.
- The post-CTS netlist contains the inserted buffers.
- The top-level design is linked correctly.
- Timing constraints are applied.
- Parasitics are loaded when available.

### Useful Commands

```tcl
report_checks -path_delay min_max
report_clock_properties
report_wns
report_tns
```

## 4.5 SKY_L5 – Observing the Impact of Bigger CTS Buffers on Setup and Hold Timing

### Why Use Bigger Clock Buffers?

Clock buffers are used to drive the clock network and maintain acceptable signal transition times.

A larger drive-strength buffer can drive a higher capacitive load more effectively.

### Effects of Larger Clock Buffers

Advantages:

- Can improve clock transition time.
- Can reduce delay through heavily loaded buffer stages.
- Can help distribute the clock to larger loads.

Possible disadvantages:

- Increased cell area.
- Increased power consumption.
- Changed clock insertion delay.
- Changed clock skew.
- Different setup and hold timing margins.

### Impact on Setup and Hold

Changing the clock buffer size can affect the launch and capture clock arrival times differently.

For example:

- If capture clock arrival is delayed relative to launch, setup timing may improve.
- The same positive skew may worsen hold timing.
- If launch clock arrival is delayed relative to capture, setup timing may become worse.

Therefore, a change that improves setup slack does not necessarily improve hold slack.

### Comparing Timing Results

After changing the CTS buffer configuration:

1. Re-run CTS.
2. Generate the updated clock tree.
3. Run post-CTS STA.
4. Compare setup slack.
5. Compare hold slack.
6. Observe clock insertion delay and skew.
7. Check the clock transition time.

---

# 5. Timing ECO – Engineering Change Order

Timing ECO is the process of making targeted changes to a design to fix timing violations without restarting the complete design flow.

It is useful when only a few paths require optimization.

## 5.1 What is Timing ECO?

ECO stands for Engineering Change Order.

A timing ECO modifies the existing design to improve timing while minimizing unnecessary changes.

Common ECO operations include:

- Cell replacement.
- Cell upsizing.
- Buffer insertion.
- Logic restructuring.
- Removing unnecessary logic.

## 5.2 Identifying the Violating Path

Use OpenSTA to identify the critical path:

```tcl
report_checks -path_delay max
report_wns
report_tns
```

Observe:

- Startpoint.
- Endpoint.
- Cell delay.
- Net delay.
- Fanout.
- Output capacitance.
- Slack.

A cell driving a large capacitive load or a path containing several slow gates may be responsible for a setup violation.

### Screenshot – Setup Slack Violation

![Timing report showing a slack violation](Screenshots/12_slack_violated.png)

## 5.3 Replacing a Cell with a Stronger Cell

A cell with a higher drive strength can reduce the delay when driving a heavy load.

The OpenSTA command used for cell replacement is:

```tcl
replace_cell <instance_name> <stronger_cell_name>
```

Example:

```tcl
replace_cell <instance_name> sky130_fd_sc_hd__inv_2
```

The instance and replacement cell must exist in the loaded design and libraries.

After replacing the cell, run the timing report again:

```tcl
report_checks -path_delay max
report_wns
report_tns
```

Observe whether the cell delay and setup slack have improved.

## 5.4 Timing ECO Optimization Steps

The general process is:

1. Identify the critical timing path.
2. Locate the cell responsible for the delay.
3. Select a stronger equivalent cell.
4. Replace the existing cell.
5. Re-run timing analysis.
6. Compare the old and new slack.
7. Repeat if additional violations remain.

### Screenshot – Timing ECO

![First timing ECO optimization](Screenshots/13_timing_eco_1.png)

![Second timing ECO optimization](Screenshots/14_timing_eco_2.png)

![Third timing ECO optimization](Screenshots/15_timing_eco_3.png)

![Timing ECO analysis](Screenshots/16_timing_eco_1.png)

![Timing ECO analysis](Screenshots/17_timing_eco_2.png)

![Timing ECO analysis](Screenshots/18_timing_eco.png)

![Timing ECO analysis](Screenshots/19_timing_eco.png)

![Timing ECO analysis](Screenshots/20_timing_eco.png)

![Timing ECO analysis](Screenshots/21_timing_eco.png)

![Timing ECO analysis](Screenshots/22_timing_eco.png)

![Timing ECO analysis](Screenshots/23_timing_eco.png)

### Screenshot – Improved Slack

![Improved timing slack after ECO](Screenshots/24_slack_met_1.png)

![Timing slack met after ECO optimization](Screenshots/25_slack_met_2.png)

**Verification:** The updated timing reports should show improved slack and fewer or no remaining violations on the optimized paths.

*Note: A successful ECO must also be written back to the design and carried through the required physical-design and verification stages. A timing report alone does not complete the physical implementation.*

---

# 6. Physical Design Flow and CTS Verification

## 6.1 Running Placement

Placement assigns physical locations to standard cells inside the core area.

The placement stage considers:

- Cell locations.
- Routing congestion.
- Timing requirements.
- Available placement sites.
- Cell connectivity.

In the OpenLane interactive flow:

```tcl
run_placement
```

### Screenshot – Placement

![Placement execution](Screenshots/26_run_place.png)

## 6.2 Running Clock Tree Synthesis

After placement, the clock distribution network is created.

```tcl
run_cts
```

TritonCTS inserts clock buffers and builds the clock tree.

### Screenshot – CTS Execution

![Running clock tree synthesis](Screenshots/27_run_cts.png)

## 6.3 Checking the CTS Results

After CTS, inspect the generated reports and clock network.

Important parameters include:

- Clock buffer count.
- Clock sink count.
- Clock insertion delay.
- Clock skew.
- Clock transition.
- Timing violations.

### Screenshot – CTS Checks

![CTS verification checks](Screenshots/28_checks.png)

## 6.4 Post-CTS Timing Analysis

After the clock tree is generated, timing analysis is performed with actual clock paths.

```tcl
report_checks -path_delay min_max
report_wns
report_tns
```

This helps identify setup and hold violations introduced or exposed by the physical clock network.

### Screenshot – Timing Analysis

![Post-CTS timing analysis](Screenshots/29_timing_analysis.png)

## 6.5 Final Slack Verification

The final timing reports are examined to confirm whether the timing constraints are met.

### Screenshot – Final Setup Slack

![Final setup slack verification](Screenshots/30_slack_met_1.png)

![Final slack verification](Screenshots/31_slack_met_2.png)

## 6.6 Analysing Setup, Hold and Clock Skew

Clock skew affects setup and hold timing differently.

The launch and capture clock arrival times must be compared to understand the timing behaviour.

### Screenshot – Hold, Setup and Clock Skew

![Setup timing, hold timing and clock skew analysis](Screenshots/32_hold_setup_skew.png)

## 6.7 Generating the Power Distribution Network

The Power Distribution Network (PDN) provides power and ground connections throughout the chip.

It connects the power supply to the standard cells using power rails, straps and other metal structures.

In the OpenLane interactive flow:

```tcl
gen_pdn
```

The generated PDN must be checked for correct power and ground connectivity.

### Screenshot – Generated PDN

![Power distribution network generation](Screenshots/33_gen_pdn.png)

---

# 7. Important Commands – Quick Reference

## 7.1 Linux Commands

| Command | Purpose |
|---|---|
| `ls -la` | Lists files and directories |
| `cd <directory>` | Changes the working directory |
| `pwd` | Displays the current directory |
| `find $PDK_ROOT -name "tracks.info"` | Finds the routing track file |
| `cat <file>` | Displays file contents |
| `grep <pattern> <file>` | Searches for text |
| `less <file>` | Views a long file page by page |
| `tail -n 50 <file>` | Shows the last 50 lines of a log |
| `gedit <file>` | Opens a file in the text editor |
| `touch <file>` | Creates an empty file |
| `cp <source> <destination>` | Copies a file |
| `mkdir -p <directory>` | Creates a directory |

## 7.2 Magic Commands

| Command | Purpose |
|---|---|
| `magic -T sky130A.tech <file>.mag &` | Opens a layout in Magic |
| `lef write <file>.lef` | Exports the layout as LEF |
| `load <file>.mag` | Loads a Magic layout |
| `save` | Saves the current layout |
| `grid 0.46um 0.34um 0.23um 0.17um` | Sets the grid to the li1 tracks |
| `box` | Shows the size of the selected box |
| `what` | Identifies the selected layers |
| `drc why` | Explains a DRC error |

## 7.3 OpenLane Commands

| Command | Purpose |
|---|---|
| `flow.tcl -interactive` | Starts interactive OpenLane |
| `prep -design <design>` | Prepares a design |
| `prep -design <design> -tag <tag> -overwrite` | Restarts an existing run from scratch |
| `echo $::env(SYNTH_STRATEGY)` | Prints the current setting |
| `run_synthesis` | Runs synthesis |
| `run_floorplan` | Runs floorplanning |
| `run_placement` | Runs placement |
| `run_cts` | Runs clock tree synthesis |
| `gen_pdn` | Generates the power distribution network |
| `run_routing` | Runs routing |

## 7.4 OpenSTA Commands

| Command | Purpose |
|---|---|
| `read_liberty` | Loads timing libraries |
| `read_verilog` | Loads the gate-level netlist |
| `link_design` | Links the top-level design |
| `read_sdc` | Loads timing constraints |
| `read_spef` | Loads parasitic information |
| `set_propagated_clock` | Uses propagated clock paths |
| `report_checks` | Displays timing paths |
| `report_wns` | Displays worst negative slack |
| `report_tns` | Displays total negative slack |
| `report_worst_slack -max` | Displays the worst setup slack |
| `report_worst_slack -min` | Displays the worst hold slack |
| `report_clock_properties` | Displays clock information |
| `report_clock_skew` | Displays clock skew |
| `report_check_types -max_slew -max_capacitance -violators` | Lists slew and load violations |
| `report_net <net>` | Displays a net's connections and capacitance |
| `replace_cell` | Replaces a cell in the timing design |
| `write_verilog` | Writes the updated Verilog netlist |

---

# 8. Key Takeaways

- Understood the conversion of routing grid information into routing tracks.
- Learned how to convert a Magic layout into an abstract standard-cell LEF.
- Understood the role of Liberty timing libraries and PVT conditions.
- Learned how custom standard cells can be included in synthesis.
- Understood NLDM delay tables and their two-dimensional lookup structure.
- Learned how input slew and output load affect cell delay.
- Understood timing arcs and negative-unate behaviour in CMOS inverters.
- Learned two-dimensional interpolation for calculating cell delay.
- Understood setup time, hold time, clock jitter and clock uncertainty.
- Learned how to configure OpenSTA for ideal-clock timing analysis.
- Understood the purpose of clock tree synthesis and the H-tree distribution structure.
- Learned about clock skew, insertion delay, crosstalk and shielding.
- Ran the physical design stages and studied TritonCTS.
- Analysed setup and hold timing using propagated clocks.
- Learned how cell upsizing and timing ECO can help resolve timing violations.
- Understood the relationship between clock buffer sizing, setup slack and hold slack.
- Studied power distribution network generation.

# 9. Conclusion

Day 4 provided an understanding of timing modelling and timing analysis throughout the digital physical design flow.

The delay-table section explained how standard-cell timing information is represented in Liberty files and how STA tools use lookup tables to estimate cell delay and output transition time.

The OpenSTA section introduced setup and hold constraints, clock uncertainty and timing optimization using ideal clocks. The CTS section explained how clock buffers and routing structures distribute clock signals throughout a chip.

Finally, real-clock timing analysis demonstrated the effects of clock insertion delay and clock skew on setup and hold timing. Timing ECO techniques showed how targeted cell replacement and drive-strength optimization can help improve timing slack.

These concepts are essential for understanding static timing analysis, timing closure and the RTL-to-GDSII physical design flow.
