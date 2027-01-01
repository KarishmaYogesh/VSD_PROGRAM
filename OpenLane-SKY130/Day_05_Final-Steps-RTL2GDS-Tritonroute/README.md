# Day 5 – Final Steps for RTL2GDS Using TritonRoute and OpenSTA (SKY130)

## Overview

Day 5 focuses on the final physical design stages of the RTL-to-GDSII flow, including maze routing, design rule checking, power distribution network generation, global routing, detailed routing using TritonRoute, and post-route timing analysis using OpenSTA.

The main objective is to understand how the physical connections between standard cells are established, how routing violations are identified and corrected, and how the final routed design is verified for timing and physical correctness.

The day is divided into three major sections:

1. **SKY130_D5_SK1 – Routing and Design Rule Check (DRC):** Understanding maze routing, Lee's algorithm, path searching, backtracing and physical design rule verification.
2. **SKY130_D5_SK2 – Power Distribution Network and Routing:** Understanding power distribution, power straps, standard-cell power connections, global routing and detailed routing.
3. **SKY130_D5_SK3 – TritonRoute Features:** Understanding route guides, inter-guide connectivity, intra-layer and inter-layer routing, connectivity handling, routing topology and final post-route files.

**Tools used:** OpenLane, OpenROAD, TritonRoute, FastRoute, OpenSTA, Magic, SKY130 PDK and Linux.

---

# 1. SKY130_D5_SK1 – Routing and Design Rule Check (DRC)

This section introduces the fundamentals of routing in VLSI physical design. It explains how electrical connections are established between standard-cell pins while avoiding physical obstacles and satisfying manufacturing design rules.

## 1.1 SKY_L1 – Introduction to Maze Routing – Lee's Algorithm

### What is Routing?

Routing is the physical design process of connecting different pins and cells using metal interconnect layers.

After placement, all standard cells have been assigned physical locations, but their electrical connections still need to be implemented using routing wires and vias.

For example, when the output of one logic gate must connect to the input of another gate, the router creates a physical metal connection between the two pins.

### What is Maze Routing?

Maze routing is a path-finding technique used to find a valid path between two points while avoiding obstacles.

The routing area is represented as a grid containing:

- Source point.
- Destination point.
- Available routing locations.
- Blocked locations.
- Existing wires and routing obstacles.

The algorithm searches for a valid path from the source to the destination.

### What is Lee's Algorithm?

Lee's algorithm is a grid-based maze-routing algorithm used to find a path between two terminals.

It uses a wavefront expansion technique to explore available grid locations until the destination is reached.

The algorithm works in three main stages:

1. Initialization.
2. Wavefront expansion.
3. Backtracing.

### 1. Initialization Phase

The source location is assigned an initial distance value of zero.

All other available grid locations are initially marked as unvisited.

Blocked locations are marked as obstacles.

Example:

```text
S = Source
T = Target
# = Obstacle
. = Empty grid location

S . . . .
. # # . .
. . . . .
. # . # .
. . . . T
```

The router starts searching from the source location.

### 2. Expansion or Wavefront Phase

In this phase, the algorithm expands from the source into neighbouring grid locations.

It explores four possible directions:

- Up.
- Down.
- Left.
- Right.

Each valid neighbouring location receives a distance label.

The search continues until the destination is reached or no valid path remains.

Example:

```text
0 1 2 3 4
1 # # 4 5
2 3 4 5 6
3 # 5 # 7
4 5 6 7 8
```

The numbers represent the distance from the source.

The algorithm avoids blocked grid locations and continues searching through available locations.

### 3. Target Detection

During expansion, the algorithm checks whether the destination has been reached.

Two possible outcomes exist:

- If the target is reached, the algorithm moves to the backtrace phase.
- If no unvisited valid grid locations remain, no route is available through the explored grid.

### Grid Cost and Layer Awareness

In actual ASIC routing, routing is more complex than a simple two-dimensional grid.

A chip contains multiple metal layers, and each layer has different routing characteristics.

For example:

- Metal 1 may have a preferred horizontal direction.
- Metal 2 may have a preferred vertical direction.
- Vias connect different metal layers.

The routing algorithm must consider:

- Wire length.
- Via count.
- Routing congestion.
- Metal-layer availability.
- Existing blockages.
- Design rule constraints.

### What is a Via?

A via is a vertical electrical connection between two metal layers.

For example, a connection between Metal 1 and Metal 2 requires a via.

Vias allow routing to move between different metal layers.

### Screenshot – Introduction to Routing

![Introduction to routing](Screenshots/00_routing.png)

## 1.2 SKY_L2 – Lee's Algorithm Conclusion

### What is the Backtrace Phase?

After the target is reached during the expansion phase, the algorithm reconstructs the actual route using backtracing.

Backtracing means moving backward from the destination to the source by following neighbouring grid locations with decreasing distance labels.

The final path is then selected and marked as occupied by the routed net.

### Example of Backtracing

Suppose the target has a distance label of 8.

The algorithm checks neighbouring locations with distance labels of:

7, 6, 5, 4, 3, 2, 1 and 0.

By following the decreasing labels, it reconstructs a valid path from the target to the source.

### Steps in Lee's Algorithm

```text
        Start
          |
          v
   Initialize Grid
          |
          v
  Start Wave Expansion
          |
          v
  Explore Neighbouring
       Locations
          |
          v
    Is Target Found?
       /       \
     No         Yes
     |           |
     v           v
 Continue     Backtrace
 Expansion       |
     |           v
     |       Recover Path
     |           |
     v           v
 No Path?    Mark Route
                 |
                 v
                End
```

### Advantages of Lee's Algorithm

- Simple and easy to understand.
- Guarantees a shortest path in an unweighted grid when a path exists.
- Avoids blocked locations.
- Systematically explores possible routing paths.
- Useful for understanding maze-based routing.

### Limitations of Lee's Algorithm

- Requires considerable memory for large routing grids.
- Can have high computational complexity.
- May explore many unnecessary grid locations.
- Does not automatically provide an optimal solution for all practical multi-layer routing costs.
- Becomes expensive when routing large SoCs containing thousands of nets.

### Why are Modern Routers Required?

Modern ASIC designs contain a large number of interconnected cells.

A basic maze-routing algorithm is not sufficient to handle all routing requirements efficiently.

Modern routers use advanced techniques such as:

- Global routing.
- Detailed routing.
- Track assignment.
- Congestion estimation.
- Rip-up and reroute.
- Design-rule-aware routing.
- Multi-layer routing.

TritonRoute uses advanced routing techniques to perform detailed routing while considering physical design rules.

## 1.3 SKY_L3 – Design Rule Check (DRC)

### What is DRC?

DRC stands for Design Rule Check.

It is a physical verification process used to ensure that the layout follows the manufacturing rules defined by the semiconductor foundry.

The purpose of DRC is to identify layout geometries that may cause manufacturing problems.

A design must satisfy the applicable foundry design rules before physical sign-off.

### Why is DRC Required?

During routing, wires and vias are placed close to each other.

If the spacing or dimensions are incorrect, manufacturing defects can occur.

DRC helps identify these physical violations before fabrication.

### Important Design Rules

#### 1. Minimum Metal Width

Every metal wire must have a minimum permitted width.

If a wire is narrower than the specified width, it may not be manufactured reliably.

#### 2. Minimum Metal Spacing

Two neighbouring metal wires must maintain the required minimum distance.

Insufficient spacing can cause unwanted electrical connections or manufacturing defects.

#### 3. Via Enclosure

A via must be properly enclosed by the connected metal layers.

The metal surrounding the via must satisfy the required enclosure rules.

#### 4. Via Spacing

Vias must maintain the specified minimum distance from other vias and nearby structures.

#### 5. Metal Density

Metal density rules ensure that metal coverage across the layout remains within permitted limits.

This is important for manufacturing processes such as Chemical Mechanical Polishing (CMP).

#### 6. Antenna Rule

Antenna violations occur when a large amount of conducting material connected to a gate accumulates charge during fabrication.

This charge can damage the gate oxide.

Antenna checking identifies such risks, and antenna diodes or routing modifications may be used to address violations.

#### 7. Short Circuit Check

A short occurs when two different electrical nets become unintentionally connected.

The router must ensure that unrelated nets do not touch or overlap electrically.

#### 8. Open Circuit Check

An open occurs when a required electrical connection is incomplete.

Every net must have the intended electrical connectivity.

### What Happens When DRC Violations Occur?

The physical verification tool generates a violation report.

The report identifies:

- Violation location.
- Metal layer.
- Type of violation.
- Affected geometry.
- Relevant design rule.

The violations can be corrected using:

- Rerouting.
- Wire-spacing adjustments.
- Via replacement.
- Geometry modification.
- Routing ECO.

After fixing the violations, DRC must be performed again.

### Important DRC Commands

Example Magic commands:

```bash
magic -T sky130A.tech
```

Inside Magic:

```tcl
drc check
drc count
drc why
```

To run the Magic DRC step in a classic OpenLane flow:

```tcl
run_magic_drc
```

The exact commands depend on the installed flow and verification setup.

### DRC Closure

DRC closure is the process of repeatedly identifying and correcting physical violations until the required design-rule checks are clean.

A clean DRC result is an important requirement for physical sign-off.

---

# 2. SKY130_D5_SK2 – Power Distribution Network and Routing

This section explains how power and ground connections are distributed throughout the chip and how signal routing is performed after the power distribution network has been created.

## 2.1 SKY_L1 – Lab Steps to Build Power Distribution Network

### What is a Power Distribution Network?

PDN stands for Power Distribution Network.

It is the physical network responsible for distributing power and ground connections to all standard cells and other circuit components inside the chip.

Every standard cell requires a stable power supply and ground connection for proper operation.

In the SKY130 standard-cell library, the power and ground connections are commonly represented as:

- VPWR – Power supply.
- VGND – Ground.

### Why is PDN Required?

A chip may contain thousands or millions of standard cells.

All these cells require power.

A PDN distributes power from the external supply connections to the internal standard-cell power rails.

Without a properly designed PDN:

- Some cells may not receive sufficient voltage.
- Voltage drop can affect circuit performance.
- Excessive current density can damage metal wires.
- Timing and functional reliability can be affected.

### PDN Architecture

A PDN generally consists of multiple interconnected metal structures.

The main components are:

**1. Power Rings**

Power rings are metal structures surrounding the core or specific regions of a chip.

They distribute power and ground around the design.

**2. Power Straps**

Power straps are wider metal wires that distribute power across the core.

They connect the power rings to the internal power network.

**3. Power Rails**

Power rails are local power connections that run along standard-cell rows.

They provide power directly to the standard cells.

**4. Vias**

Vias connect power structures across different metal layers.

### PDN Structure

```text
       External Power Supply
                 |
                 v
           Power Rings
                 |
                 v
          Power Straps
                 |
                 v
           Via Connections
                 |
                 v
        Standard Cell Power Rails
                 |
                 v
          Standard Cells
          VPWR and VGND
```

### PDN Configuration

OpenLane uses configuration parameters to define the PDN structure.

Important parameters include:

- `FP_PDN_*` configuration variables.
- Power ring width.
- Power strap width.
- Strap spacing.
- Strap pitch.
- Strap offset.
- Power routing layers.
- Ground routing layers.

The exact configuration depends on the selected PDK and design.

### Building the PDN

In the classic OpenLane interactive flow:

```tcl
gen_pdn
```

This generates the power distribution network using the configured power and ground connections.

### Verification

After generating the PDN, verify:

- Power and ground connectivity.
- Via connections between metal layers.
- Power rail connections.
- Correct power and ground polarity.
- DRC violations.
- Routing blockages.

### What is IR Drop?

IR drop is the reduction in voltage that occurs when current flows through a resistance.

It is represented by:

\[
V_{drop}=I\times R
\]

Where:

- \(V_{drop}\) = Voltage drop.
- \(I\) = Current.
- \(R\) = Resistance.

A large IR drop can reduce the voltage available to standard cells.

This can affect cell delay and circuit performance.

### What is Electromigration?

Electromigration (EM) is the movement of metal atoms caused by high current density flowing through a conductor.

Over time, it can cause:

- Voids in metal wires.
- Metal accumulation.
- Increased resistance.
- Open circuits.
- Reliability failures.

PDN design must consider both IR drop and electromigration.

## 2.2 SKY_L2 – Lab Steps from Power Straps to Standard-Cell Power

### What are Standard-Cell Power Rails?

Standard-cell power rails are the local power and ground connections that supply voltage to individual standard cells.

The upper-level PDN straps must connect to these local rails.

### How are Power Straps Connected to Standard Cells?

The power distribution network uses vertical and horizontal metal connections with vias to connect the upper-level power structures to the lower-level standard-cell rails.

The general connection is:

```text
          Power Ring
              |
              v
          Power Strap
              |
              v
          Via Stack
              |
              v
          Metal 1 Rail
              |
              v
          Standard Cell
              |
          VPWR / VGND
```

### What is a Via Stack?

A via stack is a sequence of vias connecting multiple metal layers.

For example:

```text
Metal 4
   |
  Via
   |
Metal 3
   |
  Via
   |
Metal 2
   |
  Via
   |
Metal 1
```

It provides a vertical electrical path between different metal layers.

### Standard-Cell Row Alignment

Standard cells are arranged in rows during placement.

Their power and ground rails must align correctly when cells are placed next to one another.

Standard-cell rows may use alternating orientations to maintain the correct power and ground connections.

Incorrect alignment can lead to power connectivity problems.

### Important Checks

- VPWR must connect to the correct power network.
- VGND must connect to the correct ground network.
- Power rails must align with the standard-cell rows.
- Via stacks must connect the intended metal layers.
- Power and ground nets must remain electrically separate.

### Why is PDN Connectivity Important?

Every standard cell must receive the required supply voltage.

A disconnected power rail can cause a cell to malfunction even if the signal routing is correct.

Therefore, power connectivity must be verified before completing the remaining routing stages.

## 2.3 SKY_L3 – Basics of Global and Detailed Routing and Configuring TritonRoute

### What is Signal Routing?

Signal routing is the process of creating physical metal connections between the input and output pins of standard cells.

It connects the components according to the logical connectivity defined in the netlist.

There are two major routing stages:

1. Global routing.
2. Detailed routing.

### What is Global Routing?

Global routing determines the approximate paths that nets should follow across the chip.

It does not initially assign every wire to an exact physical routing track.

Instead, it divides the routing area into rectangular regions called G-cells or global routing cells.

It estimates the routing resources required in each region.

### What is a G-cell?

A G-cell is a rectangular region used by the global router to divide the chip into smaller routing areas.

The global router uses these regions to:

- Estimate congestion.
- Plan routing paths.
- Assign routing resources.
- Generate route guides.

### What is FastRoute?

FastRoute is a global routing algorithm used to estimate and plan the routing paths for nets.

It identifies possible routing paths while considering routing congestion and available resources.

Its output provides guidance for the detailed routing stage.

### What is a Route Guide?

A route guide is a region that indicates where a particular net is expected to be routed.

It provides routing guidance to the detailed router.

Route guides help the detailed router follow the planned global routing paths.

### What is Detailed Routing?

Detailed routing converts the approximate global routing paths into actual physical wires.

It assigns:

- Exact routing tracks.
- Metal layers.
- Via locations.
- Wire geometries.

Detailed routing must satisfy the physical design rules.

### Global Routing vs Detailed Routing

| Global Routing | Detailed Routing |
|---|---|
| Plans approximate routing paths | Creates actual physical wires |
| Uses G-cells | Uses actual routing tracks |
| Estimates congestion | Resolves physical routing constraints |
| Generates route guides | Follows and implements route guides |
| Does not finalize exact wire geometry | Determines wire and via geometry |
| Focuses on routing feasibility | Focuses on connectivity and DRC correctness |

### What is TritonRoute?

TritonRoute is an open-source detailed routing engine used in the OpenROAD flow.

It takes routing guides generated during global routing and converts them into actual wire connections.

Its main objective is to complete the physical routing while satisfying connectivity and design-rule requirements.

### Routing Configuration in OpenLane

Important routing configuration categories include:

- Global routing layer limits.
- Detailed routing layer limits.
- Signal routing layers.
- Routing blockages.
- Antenna-related settings.
- Routing adjustment and congestion settings.

Common configuration variables include:

```tcl
GLB_RT_MAXLAYER
RT_MAX_LAYER
RT_MIN_LAYER
```

The values must match the available routing layers in the PDK.

### Running the Routing Stage

In a classic OpenLane interactive flow:

```tcl
run_routing
```

The routing stage performs the configured global and detailed routing operations.

### Screenshot – Running Routing

![First routing execution](Screenshots/01_run_route_1.png)

![Second routing execution](Screenshots/02_run_route_2.png)

![Third routing execution](Screenshots/03_run_route_3.png)

![Fourth routing execution](Screenshots/04_run_route_4.png)

### Important Routing Checks

After routing, inspect:

- Whether all nets are connected.
- Whether any routing violations remain.
- Whether the router reports unresolved connections.
- Whether the routing congestion has been resolved.
- Whether antenna violations exist.
- Whether the routed layout satisfies the required design rules.

---

# 3. SKY130_D5_SK3 – TritonRoute Features

This section explains the major features of TritonRoute and how it uses routing guides, track assignment, connectivity checking and routing topology to complete detailed routing.

## 3.1 SKY_L1 – TritonRoute Feature 1: Honors Pre-Processed Route Guides

### What are Pre-Processed Route Guides?

Route guides are generated during the global routing stage.

They provide the approximate routing regions that individual nets should follow.

TritonRoute uses these guides as a reference when performing detailed routing.

### What does Honoring Route Guides Mean?

Honoring route guides means that the detailed router attempts to keep the physical routing wires within the regions specified by the global router.

This helps maintain the original routing plan and reduces unnecessary changes to the routing paths.

### Initial Detailed Routing

The initial detailed routing stage starts with the placed design containing the required physical structures, including:

- Standard cells.
- Power distribution network.
- Clock tree.
- Routing blockages.
- Global route guides.

TritonRoute uses these inputs to generate the actual signal connections.

### Why are Route Guides Important?

Route guides help:

- Maintain routing consistency.
- Reduce unnecessary searching.
- Control congestion.
- Reduce routing complexity.
- Guide detailed routing toward feasible paths.

### What is MILP?

MILP stands for Mixed-Integer Linear Programming.

It is an optimization technique used to solve problems involving both integer and continuous decision variables under linear constraints.

In routing, optimization techniques can be used to determine valid routing configurations while satisfying connectivity and physical constraints.

### Panel-Based Routing

TritonRoute uses a panel-based routing framework.

A routing panel is a region of the routing area where routing operations are performed.

The routing process can be organized into:

- Intra-layer routing.
- Inter-layer routing.
- Panel-based optimization.

This helps manage the complexity of detailed routing.

## 3.2 SKY_L2 – TritonRoute Features 2 and 3: Inter-Guide Connectivity and Intra- and Inter-Layer Routing

### What is Inter-Guide Connectivity?

A net may extend across multiple routing guide regions.

Inter-guide connectivity ensures that the wire segments belonging to the same net are properly connected across these guide boundaries.

The final routing must provide a continuous electrical path between all terminals of the net.

### What is Intra-Layer Routing?

Intra-layer routing means routing connections within the same metal layer.

For example:

```text
Metal 2:

Source ---------------- Target
```

The connection remains on Metal 2 without changing to another metal layer.

### What is Inter-Layer Routing?

Inter-layer routing means routing a connection between different metal layers.

For example:

```text
Metal 3
   |
  Via
   |
Metal 2
   |
  Via
   |
Metal 1
```

Vias are used to connect the different metal layers.

### Intra-Layer vs Inter-Layer Routing

| Intra-Layer Routing | Inter-Layer Routing |
|---|---|
| Routing within one metal layer | Routing across multiple metal layers |
| Does not require layer-transition vias for the same-layer segment | Requires vias to change layers |
| Follows the preferred direction of that layer | Coordinates routing across different layer directions |
| Must satisfy same-layer spacing rules | Must satisfy via and multi-layer spacing rules |

### Parallel Routing

Parallel routing allows independent or non-conflicting routing tasks to be performed simultaneously.

This can improve routing efficiency.

### Sequential Inter-Layer Routing

Routing across different metal layers requires coordination of via placement and connectivity.

The router must ensure that layer transitions do not violate spacing, enclosure or other design rules.

### Why is Inter-Layer Routing Important?

A routing path may be blocked on one metal layer.

The router can move to another available metal layer using vias, continue routing, and then return to the required layer.

This provides additional routing flexibility.

## 3.3 SKY_L3 – TritonRoute Method to Handle Connectivity

### What is Connectivity?

Connectivity refers to the electrical relationship between the pins and terminals that belong to the same net.

Every terminal belonging to a net must be connected through a continuous physical routing path.

### What is Pin Access?

Pin access is the process of finding a valid location and routing direction to connect a standard-cell pin to the routing network.

The router must consider:

- Pin geometry.
- Available metal layers.
- Routing tracks.
- Nearby obstacles.
- Via placement.
- Design rule restrictions.

### What is Track Assignment?

Track assignment determines the exact routing tracks that will be used by a net.

The router maps the approximate global route into actual metal tracks.

This process must avoid conflicts with other nets.

### What is Rip-Up and Reroute?

Rip-up and reroute is a routing optimization technique.

When a routing segment causes congestion or a design-rule violation, the router may remove the existing route and generate a new route.

The process is repeated until the routing becomes valid or the router reaches its limits.

### Steps in Rip-Up and Reroute

1. Identify a routing conflict.
2. Select the affected routing segment.
3. Remove the existing route.
4. Search for an alternative path.
5. Create a new routing connection.
6. Check connectivity.
7. Check design rules.
8. Repeat if necessary.

### How Does TritonRoute Handle Connectivity?

The detailed routing process considers:

- Pin access.
- Track assignment.
- Guide boundaries.
- Via placement.
- Wire connectivity.
- Routing conflicts.
- DRC violations.

The objective is to establish complete electrical connections while satisfying physical design rules.

### What is an Open Net?

An open net occurs when a required connection between two or more terminals is missing.

The router must establish a continuous connection to resolve the open.

### What is a Short?

A short occurs when two different nets are unintentionally connected.

The routing must be modified to maintain electrical separation.

### Connectivity Verification

After routing, the design should be checked for:

- Unconnected terminals.
- Open nets.
- Short circuits.
- Missing vias.
- Incomplete routing.
- DRC violations.

---

## 3.4 SKY_L4 – Routing Topology Algorithm and Final Files List Post-Route

### What is Routing Topology?

Routing topology describes the overall structure of the physical connections between the terminals of a net.

It determines how the source and destination pins are connected through one or more wire segments.

### Types of Routing Topology

**1. Direct Connection**

Used when two terminals can be connected through a simple path.

**2. Multi-Segment Routing**

Used when a connection requires multiple horizontal and vertical wire segments.

**3. Steiner Tree Routing**

A Steiner tree is a routing structure used to connect multiple terminals while minimizing the total wire length.

It may introduce additional branching points called Steiner points.

**4. Maze-Based Routing**

Uses grid-based searching to find a valid path between terminals while avoiding obstacles.

### What is a Steiner Point?

A Steiner point is an additional branching point introduced into a multi-terminal routing network.

It helps connect multiple terminals while reducing the overall wire length.

### Why is Routing Topology Important?

A good routing topology helps:

- Reduce wire length.
- Reduce routing congestion.
- Minimize unnecessary vias.
- Improve connectivity.
- Improve signal delay.
- Reduce routing resource usage.

### Post-Route Files

After detailed routing, several physical design files are generated.

These files are used for physical verification, timing analysis and final design preparation.

| File | Description |
|---|---|
| `.def` | Design Exchange Format containing physical placement and routing information |
| `.v` | Gate-level Verilog netlist |
| `.spef` | Standard Parasitic Exchange Format containing extracted parasitic information |
| `.sdc` | Timing constraints |
| `.lef` | Abstract physical library information |
| `.lib` | Cell timing and power information |
| `.gds` | Final physical layout representation |
| `.rpt` | Reports containing timing, routing or verification information |

### What is DEF?

DEF stands for Design Exchange Format.

It stores physical design information such as:

- Component placement.
- Pin locations.
- Net connections.
- Routing information.
- Blockages.
- Physical design geometry.

### What is SPEF?

SPEF stands for Standard Parasitic Exchange Format.

It contains extracted parasitic resistance and capacitance information of the routed interconnects.

These parasitics are important because actual wire resistance and capacitance affect signal delay.

### What is GDSII?

GDSII is a file format used to represent the final physical layout of an integrated circuit.

It contains physical geometry information such as:

- Metal layers.
- Via structures.
- Standard-cell layouts.
- Physical shapes.
- Other manufacturing-related geometries.

The GDSII layout is an important final deliverable for fabrication preparation.

### What is Post-Route Timing Analysis?

After routing, actual wire parasitics are extracted.

OpenSTA uses the extracted parasitic information along with the gate-level netlist, Liberty files and SDC constraints to calculate more realistic timing values.

This analysis helps identify whether the design satisfies timing requirements after physical routing.

---

# 4. Post-Route Timing Analysis Using OpenSTA

## 4.1 What is Parasitic Extraction?

Parasitic extraction is the process of calculating the unwanted resistance and capacitance associated with physical interconnects.

Every physical wire has:

- Resistance.
- Ground capacitance.
- Coupling capacitance.

These parasitic elements affect the propagation delay and signal transition time.

### Wire Resistance

Wire resistance opposes the flow of current through the metal interconnect.

It increases with wire length and decreases with wire cross-sectional area.

### Wire Capacitance

Wire capacitance is the ability of a wire to store electrical charge.

It depends on:

- Wire length.
- Wire width.
- Dielectric material.
- Distance from neighbouring conductors.

### Why is Parasitic Extraction Important?

Before routing, wire parasitics are estimated.

After routing, the actual physical wire geometry can be used to extract more accurate parasitic values.

This improves the accuracy of timing analysis.

## 4.2 What is SPEF Extraction?

SPEF extraction generates a parasitic description of the routed design.

It contains:

- Net resistance.
- Ground capacitance.
- Coupling capacitance.
- Parasitic network information.

The extracted SPEF file can be loaded into OpenSTA.

### Screenshot – SPEF Extractor

![SPEF extraction process](Screenshots/11_spef_extractor.png)

## 4.3 Linking the Design with SPEF in OpenSTA

After generating the SPEF file, it must be loaded along with the gate-level netlist and timing libraries.

### Important OpenSTA Commands

```tcl
# Read timing libraries
read_liberty <sky130.lib>

# Read gate-level netlist
read_verilog <routed_netlist.v>

# Link the design
link_design picorv32a

# Read timing constraints
read_sdc <my_base.sdc>

# Read extracted parasitics
read_spef <design.spef>

# Run timing analysis
report_checks -path_delay min_max

# Report timing metrics
report_wns
report_tns
```

For a multi-corner analysis, the correct minimum and maximum Liberty libraries must be loaded and associated with the corresponding analysis corners.

### Screenshot – Linking Design with SPEF

![Linking the routed design with extracted SPEF](Screenshots/12_link_design_spef.png)

## 4.4 Analysing Post-Route Slack

### What is Slack?

Slack is the difference between the required arrival time and the actual arrival time.

\[
Slack=RAT-AAT
\]

Where:

- RAT = Required Arrival Time.
- AAT = Actual Arrival Time.

### Types of Slack

**Positive Slack:**

The signal arrives before the required time.

**Zero Slack:**

The signal arrives exactly at the required time.

**Negative Slack:**

The signal arrives later than the required time.

### Why Can Post-Route Slack Be Different?

Post-route timing includes the effect of actual interconnect parasitics.

The wire resistance and capacitance contribute to the total signal delay.

Therefore, the timing result can change compared with pre-route timing analysis.

### Important Timing Commands

```tcl
report_checks -path_delay max
report_checks -path_delay min
report_wns
report_tns
```

These commands help analyse setup and hold timing after routing.

### Screenshot – Post-Route Slack Verification

![Post-route timing slack verification](Screenshots/13_slack_met.png)

### What to Observe in the Timing Report?

- Startpoint.
- Endpoint.
- Launch clock path.
- Capture clock path.
- Cell delay.
- Net delay.
- Data arrival time.
- Required arrival time.
- Setup slack.
- Hold slack.

The objective is to verify that the final routed design meets its timing constraints.

---

# 5. Complete RTL-to-GDSII Physical Design Flow

The following diagram summarizes the major stages studied across the physical design flow.

```text
             RTL Design
                 |
                 v
             Synthesis
                 |
                 v
            Floorplanning
                 |
                 v
             Placement
                 |
                 v
        Power Distribution
              Network
                 |
                 v
       Clock Tree Synthesis
                 |
                 v
          Global Routing
             FastRoute
                 |
                 v
         Detailed Routing
            TritonRoute
                 |
                 v
        Parasitic Extraction
              SPEF
                 |
                 v
       Post-Route Timing STA
              OpenSTA
                 |
                 v
       Physical Verification
          DRC / LVS
                 |
                 v
             GDSII
                 |
                 v
        Final Sign-off
```

### Explanation of Each Stage

| Stage | Purpose |
|---|---|
| RTL Design | Describes the digital hardware functionality |
| Synthesis | Converts RTL into a gate-level netlist |
| Floorplanning | Defines the core, die and major physical regions |
| Placement | Assigns physical locations to standard cells |
| PDN | Distributes power and ground throughout the chip |
| CTS | Builds the physical clock distribution network |
| Global Routing | Plans approximate routing paths |
| Detailed Routing | Creates actual metal connections and vias |
| SPEF Extraction | Extracts interconnect resistance and capacitance |
| Post-Route STA | Analyses timing using extracted parasitics |
| DRC | Checks manufacturing design rules |
| LVS | Checks layout-to-netlist electrical correspondence |
| GDSII | Represents the final physical layout |

---

# 6. Important Commands – Quick Reference

## 6.1 Linux Commands

| Command | Purpose |
|---|---|
| `ls -la` | Lists files and directories |
| `pwd` | Displays current working directory |
| `cd <directory>` | Changes working directory |
| `find <path> -name "*.def"` | Finds DEF files |
| `find <path> -name "*.spef"` | Finds SPEF files |
| `find <path> -name "*.gds"` | Finds GDS files |
| `find <path> -name "*.v"` | Finds Verilog files |
| `grep <pattern> <file>` | Searches for specific text |
| `cat <file>` | Displays file contents |

## 6.2 OpenLane Commands

Start interactive OpenLane:

```bash
flow.tcl -interactive
```

Prepare the design:

```tcl
package require openlane 0.9

prep -design picorv32a -tag day5
```

Run the routing-related stages:

```tcl
run_synthesis
run_floorplan
run_placement
run_cts
gen_pdn
run_routing
```

For physical verification, the classic flow also provides commands such as:

```tcl
run_magic_drc
run_antenna_check
run_lvs
```

Command availability and stage dependencies depend on the OpenLane version.

## 6.3 OpenSTA Commands

| Command | Purpose |
|---|---|
| `read_liberty` | Reads timing libraries |
| `read_verilog` | Reads the gate-level netlist |
| `link_design` | Links the top-level design |
| `read_sdc` | Reads timing constraints |
| `read_spef` | Reads extracted parasitics |
| `set_propagated_clock` | Enables propagated-clock analysis |
| `report_checks` | Reports timing paths |
| `report_wns` | Reports worst negative slack |
| `report_tns` | Reports total negative slack |
| `report_clock` | Reports clock information |
| `write_verilog` | Writes the updated netlist |

## 6.4 Important Physical Design File Extensions

| Extension | Full Form / Description |
|---|---|
| `.v` | Verilog netlist |
| `.lef` | Library Exchange Format |
| `.lib` | Liberty timing library |
| `.def` | Design Exchange Format |
| `.sdc` | Synopsys Design Constraints |
| `.spef` | Standard Parasitic Exchange Format |
| `.gds` | GDSII physical layout |
| `.mag` | Magic layout file |
| `.rpt` | Report file |

---

# 7. Key Takeaways

- Understood the fundamentals of routing and maze routing.
- Learned Lee's algorithm and its expansion and backtrace phases.
- Understood the limitations of basic grid-based routing.
- Learned the importance of Design Rule Check (DRC).
- Studied minimum metal width, spacing, via enclosure, antenna and density rules.
- Understood the architecture and purpose of the Power Distribution Network.
- Learned the difference between power rings, power straps, power rails and via stacks.
- Understood IR drop and electromigration.
- Learned how power straps connect to standard-cell power rails.
- Understood global routing and detailed routing.
- Learned how FastRoute generates global routing guidance.
- Studied TritonRoute and its detailed routing process.
- Understood route guides and inter-guide connectivity.
- Learned intra-layer and inter-layer routing.
- Studied pin access, track assignment and rip-up and reroute.
- Understood routing topology and Steiner tree concepts.
- Learned the importance of post-route files such as DEF, SPEF, Verilog and GDSII.
- Understood parasitic extraction and its impact on signal delay.
- Learned how to link the routed design with SPEF in OpenSTA.
- Understood post-route timing analysis and slack verification.

# 8. Conclusion

Day 5 covered the final major stages of the RTL-to-GDSII physical design flow, focusing on routing, power distribution, physical verification and post-route timing analysis.

Lee's algorithm provided an understanding of how routing paths are found while avoiding obstacles. The PDN section explained how power and ground connections are distributed throughout the chip using power rings, straps, vias and standard-cell rails.

The global and detailed routing sections introduced FastRoute and TritonRoute, explaining how approximate routing guides are converted into actual physical wire connections while maintaining connectivity and satisfying design rules.

Finally, SPEF extraction and OpenSTA analysis demonstrated how physical interconnect parasitics influence timing after routing.

These concepts complete the understanding of the major RTL-to-GDSII implementation stages and the importance of achieving both physical correctness and timing closure before final sign-off.
