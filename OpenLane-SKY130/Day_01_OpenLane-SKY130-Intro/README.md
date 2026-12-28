# Day 1 – Introduction to OpenLane and SKY130

## Objective

The objective of Day 1 is to understand the basics of chip design, the relationship between software and hardware, the SoC design flow, and the OpenLane RTL-to-GDSII flow. The session also introduces the OpenLane directory structure, design preparation, synthesis, and analysis of synthesis results using open-source EDA tools.

---

## 1. SKY130_D1_SK1 – How to Talk to Computers

### 1.1 Introduction to QFN-48 Package, Chip, Pads, Core, Die and IPs

This session introduces the physical structure of an integrated circuit and the basic components involved in chip design.

Key concepts:
- **Chip:** An integrated circuit containing electronic components and interconnected circuits.
- **Die:** The individual silicon piece on which the integrated circuit is fabricated.
- **Core:** The main area of the chip where standard cells and functional logic are placed.
- **Pads:** Physical connection points that provide interfaces between the chip and the external package.
- **IP (Intellectual Property):** A reusable functional block used in chip design.
- **QFN-48 Package:** A Quad Flat No-lead package with 48 external connection terminals.

### 1.2 Introduction to RISC-V

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer principles. It defines the instructions that a processor can execute and provides a standard interface between software and processor hardware.

### 1.3 From Software Applications to Hardware

This session explains how software instructions are translated into operations performed by hardware.

The general flow is:

1. Software applications are written using programming languages such as C.
2. The compiler translates the source code into assembly or machine instructions.
3. The processor executes these instructions using its hardware components.
4. Digital circuits perform the required operations.

This establishes the connection between software applications, instruction sets, processors, and digital hardware.

---

## 2. SKY130_D1_SK2 – SoC Design and OpenLane

### 2.1 Introduction to Components of Open-Source Digital ASIC Design

An open-source digital ASIC design flow uses different tools to convert RTL code into a physical chip layout.

Some important tools and components include:

- **RTL Design:** Describes the digital functionality using Verilog or other hardware description languages.
- **Yosys:** Performs RTL synthesis and converts the design into a gate-level netlist.
- **ABC:** Performs logic optimization and technology mapping.
- **OpenROAD:** Supports physical design operations.
- **OpenLane:** Integrates multiple tools into an automated RTL-to-GDSII flow.
- **PDK:** Provides the process-specific technology files required for chip implementation.

### 2.2 Simplified RTL-to-GDSII Flow

The RTL-to-GDSII flow converts a hardware description into a physical layout that can be used for fabrication.

The major stages include:

1. RTL Design
2. Synthesis
3. Floorplanning
4. Placement
5. Clock Tree Synthesis
6. Routing
7. Sign-off checks
8. GDSII generation

### 2.3 Introduction to OpenLane and Strive Chipsets

OpenLane is an open-source automated RTL-to-GDSII flow used for digital ASIC implementation.

The session introduces OpenLane and its use in implementing designs with open-source tools and the SKY130 process design kit.

### 2.4 Detailed OpenLane ASIC Design Flow

The OpenLane flow combines multiple stages of digital ASIC implementation, beginning with RTL preparation and ending with the generation of the final physical layout.

<details>
<summary>Flow overview</summary>

The flow includes design preparation, synthesis, floorplanning, placement, clock tree synthesis, routing, and final design checks.

</details>

![OpenLane flow](Screenshots/00_flow.png)

![OpenROAD flow](Screenshots/01_openroad_flow.png)

---

## 3. SKY130_D1_SK3 – Get Familiar with Open-Source EDA Tools

### 3.1 OpenLane Directory Structure

The OpenLane directory contains the files and folders required to execute the ASIC design flow.

Important directories and files:

| Directory / File | Description |
|---|---|
| `designs/` | Contains individual design projects. |
| `configuration/` | Contains configuration-related files. |
| `scripts/` | Contains scripts used by the flow. |
| `pdks/` | Contains process design kit files. |
| `flow.tcl` | Main Tcl script used to execute the OpenLane flow. |

The `picorv32a` design directory contains the design configuration and RTL source files.

**Commands used to explore the directory:**

```bash
cd OpenLane
ls
ls designs/picorv32a/
ls designs/picorv32a/src/
```

### 3.2 Start the OpenLane Docker Container

OpenLane can be executed inside a Docker container. The following command mounts the OpenLane environment:

```bash
make mount
./flow.tcl -interactive
```

**OpenLane Terminal and Environment**

![OpenLane window](Screenshots/02_openlane_window.png)

### 3.3 Design Preparation Step

Design preparation initializes the selected design and creates the required run directory and intermediate files.

Start OpenLane in interactive mode:

```bash
./flow.tcl -interactive
```

Inside the Tcl shell, load the OpenLane package:

```tcl
package require openlane 0.9
```

Prepare the `picorv32a` design:

```tcl
prep -design picorv32a
```

Optional commands:

```tcl
prep -design picorv32a -tag my_run
```

To overwrite an existing run:

```tcl
prep -design picorv32a -overwrite
```

**Design Preparation**

![Design preparation](Screenshots/03_prep_design.png)

### 3.4 Review Files After Design Preparation

After the preparation step, OpenLane creates a run directory containing temporary files, reports, logs, and results.

List the available run directories:

```bash
ls designs/picorv32a/runs/
```

Inspect the temporary files generated during preparation:

```bash
ls designs/picorv32a/runs/<run_tag>/tmp/
```

Check the merged LEF file:

```bash
ls designs/picorv32a/runs/<run_tag>/tmp/merged.lef
```

The merged LEF file contains physical information about the technology and cells required by the design flow.

### 3.5 Run Logic Synthesis

Synthesis converts the RTL design into a gate-level netlist using logic synthesis tools such as Yosys and ABC.

Inside the OpenLane interactive Tcl shell, execute:

```tcl
run_synthesis
```

The synthesis stage performs logic optimization and technology mapping to generate the gate-level representation of the design.

**Running Synthesis**

![Synthesis 1](Screenshots/04_run_synthesis1.png)

![Synthesis 2](Screenshots/05_run_synthesis2.png)

---

## 4. Lab – Characterize Synthesis Results

After synthesis completes, the generated reports, logs, and netlist can be examined to understand the synthesis output.

### 4.1 List Synthesis Reports

```bash
ls designs/picorv32a/runs/<run_tag>/reports/synthesis/
```

### 4.2 List Synthesis Logs

```bash
ls designs/picorv32a/runs/<run_tag>/logs/synthesis/
```

### 4.3 View Synthesis Statistics

```bash
cat designs/picorv32a/runs/<run_tag>/reports/synthesis/1-synthesis.AREA_0.stat.rpt
```

The synthesis statistics report provides information about the cells used in the synthesized design.

Important observations include:
- Total number of cells.
- Number of flip-flops (DFFs).
- Number of combinational logic cells.
- Cell distribution in the synthesized design.

The flip-flop ratio can be calculated as:

<p align="center">
  <img src="https://latex.codecogs.com/png.latex?%5Cdpi%7B120%7D%20%5Ctext%7BFlip-Flop%20Ratio%7D%20%3D%20%5Cfrac%7B%5Ctext%7BNumber%20of%20DFF%20Cells%7D%7D%7B%5Ctext%7BTotal%20Number%20of%20Cells%7D%7D" />
</p>

### 4.4 View the Synthesized Gate-Level Netlist

```bash
less designs/picorv32a/runs/<run_tag>/results/synthesis/picorv32a.synthesis.v
```

The synthesized Verilog file represents the design using technology-mapped logic cells instead of the original RTL description.

### 4.5 Check Pre-Layout Timing and STA Summary

If the timing report is generated, inspect the synthesis reports directory:

```bash
ls designs/picorv32a/runs/<run_tag>/reports/synthesis/
```

The available timing reports can be examined to understand the pre-layout timing characteristics of the synthesized design.

---

## 5. Key Takeaways

- Understood the basic physical structure of a chip, including the die, core, pads, package, and IPs.
- Learned the role of RISC-V and how software applications are translated into hardware operations.
- Understood the major components of an open-source digital ASIC design flow.
- Learned the simplified RTL-to-GDSII flow and the purpose of OpenLane.
- Explored the OpenLane directory structure and the `picorv32a` design files.
- Executed the design preparation stage using the OpenLane interactive Tcl shell.
- Reviewed the generated run directory and merged LEF file.
- Executed logic synthesis and explored the synthesis reports, logs, and gate-level netlist.
- Learned how to inspect cell statistics and calculate the flip-flop ratio.

## Conclusion

Day 1 provided an introduction to the fundamentals of chip design, SoC architecture, and the open-source ASIC implementation flow. The practical labs helped familiarize me with the OpenLane environment, its directory structure, design preparation, and synthesis execution. I also learned how to inspect synthesis reports and understand the generated gate-level netlist using the SKY130 platform.
