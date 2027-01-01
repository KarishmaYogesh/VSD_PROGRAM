# OpenLane SKY130 Workshop – RTL to GDSII Flow

## Overview

This repository documents my five-day learning journey and hands-on experience through the **OpenLane SKY130 Workshop**, covering the fundamentals of open-source EDA tools, digital physical design, standard-cell characterization, timing analysis, and the complete RTL-to-GDSII flow.

The workshop provided practical exposure to the physical implementation of digital integrated circuits using **OpenLane, SKY130 PDK, Magic, Ngspice, OpenSTA, and TritonRoute**.

Throughout the workshop, I explored how an RTL design progresses through different physical design stages, starting from synthesis and floorplanning to placement, clock tree synthesis, routing, timing verification, and final GDSII generation.

The exercises helped me understand the importance of standard-cell libraries, CMOS transistor characteristics, physical design constraints, timing analysis, clock distribution, power delivery, and signal routing in ASIC implementation.

This documentation presents the concepts studied, practical exercises performed, commands used, and screenshots captured across all five days of the workshop. Each day's folder contains a separate README with detailed explanations and corresponding practical work.

---

## Workshop Progress

The workshop was divided into five days, with each day introducing concepts that build upon the previous day's learning. The progression starts with understanding the open-source EDA ecosystem and eventually covers the complete physical implementation flow.

### Day 1 – Inception of Open-Source EDA, OpenLane and SKY130 PDK

The first day introduced the fundamentals of open-source Electronic Design Automation (EDA) tools and the OpenLane RTL-to-GDSII flow.

I explored the basic structure of an integrated circuit, including the chip, die, core, pads, and intellectual property blocks. The session also introduced the SKY130 Process Design Kit (PDK) and its role in semiconductor design.

I learned about the overall RTL-to-GDSII process and explored how OpenLane integrates different open-source tools to automate the physical design flow.

**Topics explored:**

- Introduction to open-source EDA tools.
- Understanding the QFN-48 package.
- Introduction to chip, die, core, pads, and IPs.
- Understanding the difference between SoC and chip.
- Introduction to RISC-V and its role in processor design.
- Introduction to SKY130 PDK.
- Understanding the OpenLane flow.
- Introduction to RTL-to-GDSII implementation.
- Understanding the ASIC design flow.
- Exploring the OpenLane directory structure.
- Design preparation and synthesis.
- Introduction to the Yosys synthesis tool.

**Practical learning:**

Explored the OpenLane environment, SKY130 PDK files, design preparation, and synthesis flow. Gained an understanding of how RTL descriptions are converted into a gate-level netlist.

**Day 1 Documentation:** [View Day 1 – OpenLane and SKY130 Introduction](Day_01_OpenLane-SKY130-Intro/README.md)

---

### Day 2 – Good Floorplan vs Bad Floorplan and Introduction to Library Cells

The second day focused on physical floorplanning and the importance of standard-cell libraries in ASIC design.

I explored how the core and die dimensions are defined and how standard cells are arranged within the floorplan. The session introduced important floorplanning concepts such as utilization, aspect ratio, core margins, and placement considerations.

I also studied the structure of standard-cell libraries and how different logic cells are characterized and used during synthesis and physical implementation.

**Topics explored:**

- Introduction to floorplanning.
- Understanding die area and core area.
- Understanding aspect ratio and utilization factor.
- Good floorplan vs bad floorplan.
- Core margins and placement considerations.
- Introduction to standard-cell libraries.
- Understanding standard-cell dimensions and characteristics.
- Introduction to library cell types.
- Understanding tap cells and endcap cells.
- Introduction to decoupling capacitors.
- Understanding placement and physical cell insertion.
- Introduction to pre-placement and placement optimization.
- Understanding the importance of congestion and timing in floorplanning.

**Practical learning:**

Worked with the OpenLane floorplanning flow and explored how floorplan parameters affect the physical arrangement of standard cells. Examined standard-cell library information and understood the role of different physical cells in ASIC implementation.

**Day 2 Documentation:** [View Day 2 – Floorplanning and Library Cells](Day_02_Floorplan-Intro-to-Library-Cells/README.md)

---

### Day 3 – Design Library Cell Using Magic Layout and Ngspice Characterization

The third day focused on CMOS transistor fundamentals, standard-cell layout design, and circuit characterization using Magic and Ngspice.

I explored the working principles of NMOS and PMOS transistors and understood how CMOS inverter circuits are designed using complementary transistor configurations.

The session also introduced SPICE simulation and voltage transfer characteristics (VTC), helping me understand the electrical behaviour of CMOS circuits.

Using Magic, I explored the creation and inspection of transistor-level layouts and the relationship between circuit schematics, physical layouts, and simulation results.

**Topics explored:**

- Introduction to NMOS and PMOS transistors.
- Understanding MOSFET operating regions.
- NMOS and PMOS transistor characteristics.
- Threshold voltage and body effect.
- CMOS inverter working principle.
- CMOS inverter schematic design.
- Introduction to SPICE simulation.
- Introduction to Ngspice.
- Voltage Transfer Characteristics (VTC).
- Switching threshold and noise margins.
- CMOS inverter pre-layout simulation.
- Introduction to Magic layout tool.
- Standard-cell layout creation.
- Understanding different layout layers.
- Layout connectivity and design-rule checks.
- Post-layout simulation and characterization.
- Introduction to SKY130 standard-cell design.

**Practical learning:**

Worked on CMOS inverter schematic design, transistor-level simulation, and layout creation using Magic. Used Ngspice to observe circuit behaviour and analyse the voltage transfer characteristics of the inverter.

Explored the relationship between transistor sizing, circuit performance, and physical layout.

**Day 3 Documentation:** [View Day 3 – Magic Layout and Ngspice](Day_03_Magic-Layout-Ngspice/README.md)

---

### Day 4 – Pre-Layout Timing Analysis and Importance of Good Clock Trees

The fourth day focused on timing analysis, standard-cell timing characterization, and clock distribution in digital integrated circuits.

I explored how timing information is represented using Liberty files and how delay tables are used by static timing analysis tools to calculate cell delays and output transitions.

The session also introduced setup and hold timing concepts, clock uncertainty, clock jitter, and the importance of clock tree synthesis.

Using OpenSTA, I explored timing analysis under ideal and propagated clock conditions and understood how clock skew and clock latency influence timing performance.

**Topics explored:**

- Introduction to timing libraries.
- Understanding Liberty (.lib) files.
- Conversion of grid information into routing track information.
- Converting Magic layouts into standard-cell LEF files.
- Integrating custom standard cells into synthesis.
- Introduction to NLDM and delay tables.
- Understanding input transition and output load.
- Cell rise and cell fall delay.
- Rise and fall transition tables.
- Linear interpolation in delay tables.
- Introduction to setup and hold timing.
- Understanding setup time and hold time.
- Clock jitter and clock uncertainty.
- Ideal clock timing analysis using OpenSTA.
- Timing slack and timing violations.
- Synthesis optimization for timing improvement.
- Timing ECO and cell resizing.
- Clock Tree Synthesis (CTS) using TritonCTS.
- H-Tree clock distribution.
- Clock skew and insertion delay.
- Crosstalk and clock shielding.
- Real-clock timing analysis using OpenSTA.
- Setup and hold analysis after CTS.
- Impact of clock buffer sizing on timing.

**Practical learning:**

Worked with custom standard-cell integration, LEF and Liberty files, and pre-layout timing analysis using OpenSTA. Explored timing violations and basic timing ECO techniques to improve slack.

Also studied clock tree synthesis using TritonCTS and analysed the effect of clock latency, skew, and clock buffer sizing on setup and hold timing.

**Day 4 Documentation:** [View Day 4 – Pre-Layout Timing Analysis](Day_04_Pre-Layout-Timing-Analysis/README.md)

---

### Day 5 – Final Steps for RTL2GDS Using TritonRoute and OpenSTA

The fifth day focused on the final stages of physical design, including signal routing, power distribution, design rule checking, and post-route timing analysis.

I explored maze routing using Lee's algorithm and understood how routing algorithms identify valid paths while avoiding physical obstacles.

The session also introduced the Power Distribution Network (PDN), global routing, and detailed routing using TritonRoute. I studied how route guides, track assignment, and rip-up and reroute techniques help establish physical connectivity between standard cells.

Finally, I explored parasitic extraction and post-route timing analysis using OpenSTA to understand how actual interconnect resistance and capacitance affect circuit performance.

**Topics explored:**

- Introduction to maze routing.
- Lee's algorithm and wavefront expansion.
- Backtracing and routing path generation.
- Routing obstacles and multi-layer routing.
- Design Rule Check (DRC).
- Minimum metal width and spacing.
- Via enclosure and antenna rules.
- Power Distribution Network (PDN).
- Power rings, power straps, and power rails.
- Connecting power straps to standard-cell rails.
- IR drop and electromigration.
- Global routing using FastRoute.
- Detailed routing using TritonRoute.
- Understanding global routing cells and route guides.
- TritonRoute features and routing algorithms.
- Inter-guide connectivity.
- Intra-layer and inter-layer routing.
- Pin access and track assignment.
- Rip-up and reroute techniques.
- Routing topology and Steiner trees.
- Post-route design files.
- Parasitic extraction using SPEF.
- Post-route timing analysis using OpenSTA.
- Timing verification and slack analysis.
- Final RTL-to-GDSII implementation flow.

**Practical learning:**

Explored the routing stages using TritonRoute and studied how physical connections are established between standard cells. Worked through power distribution concepts and understood the importance of connectivity and DRC verification.

Also explored SPEF extraction and linked the routed design with parasitic information in OpenSTA to analyse post-route timing and verify slack.

**Day 5 Documentation:** [View Day 5 – Final Steps for RTL2GDS Using TritonRoute](Day_05_Final-Steps-RTL2GDS-Tritonroute/README.md)

---

## Learning Progression

The five-day workshop followed a structured progression, with each session building upon the concepts introduced earlier.

| Day | Learning Area | Key Understanding |
|---|---|---|
| Day 1 | OpenLane and SKY130 PDK | Open-source EDA, ASIC flow, PDK and synthesis |
| Day 2 | Floorplanning and Library Cells | Core planning, utilization, standard-cell libraries and placement |
| Day 3 | Magic Layout and Ngspice | CMOS design, transistor characteristics, simulation and layout |
| Day 4 | Pre-Layout Timing Analysis | Timing libraries, setup/hold, STA, timing ECO and CTS |
| Day 5 | Final RTL-to-GDSII | PDN, global routing, detailed routing, DRC and post-route STA |

The progression helped establish an understanding of how a digital design moves from RTL synthesis towards physical implementation and final layout generation.

---

## Tools and Technologies

The following tools and technologies were explored during the workshop:

- **OpenLane:** Used to understand and execute the RTL-to-GDSII physical design flow.
- **SKY130 PDK:** Open-source process design kit containing technology information, standard-cell libraries and physical design rules.
- **Yosys:** Used for RTL synthesis and conversion into a gate-level netlist.
- **Magic:** Used for physical layout creation, inspection and design-rule checking.
- **Ngspice:** Used for transistor-level circuit simulation and electrical characterization.
- **OpenSTA:** Used for static timing analysis and timing verification.
- **TritonCTS:** Used for clock tree synthesis.
- **FastRoute:** Used for global routing and generation of routing guides.
- **TritonRoute:** Used for detailed routing of physical interconnections.
- **Linux:** Used as the development environment for executing commands and working with the EDA tools.
- **Verilog:** Used to understand RTL descriptions and their conversion into gate-level netlists.

---

## Key Learning Outcomes

Completing the five-day workshop helped strengthen my understanding of ASIC physical design and the complete RTL-to-GDSII implementation process.

Some of the major learning outcomes include:

1. Developed an understanding of open-source EDA tools and the OpenLane physical design flow.
2. Explored the SKY130 PDK and its role in semiconductor implementation.
3. Understood the fundamentals of ASIC floorplanning, utilization, aspect ratio and standard-cell placement.
4. Gained practical exposure to CMOS transistor characteristics and inverter design.
5. Explored transistor-level simulation and circuit characterization using Ngspice.
6. Learned standard-cell layout creation and inspection using Magic.
7. Understood the role of LEF and Liberty files in physical design and timing characterization.
8. Explored static timing analysis, setup and hold constraints, clock uncertainty and timing slack.
9. Understood clock tree synthesis, clock skew, insertion delay and clock distribution.
10. Studied power distribution networks, power straps, IR drop and electromigration.
11. Understood global routing and detailed routing using FastRoute and TritonRoute.
12. Explored physical verification concepts, including DRC and routing connectivity.
13. Learned how parasitic extraction using SPEF contributes to post-route timing analysis.
14. Developed a broader understanding of the complete RTL-to-GDSII flow.

---

## Conclusion

Completing the OpenLane SKY130 Workshop was a valuable learning experience that provided a practical understanding of the ASIC physical design process, starting from the fundamentals of open-source EDA tools and progressing towards the final RTL-to-GDSII implementation stages.

Across the five days, I explored different aspects of physical design, including floorplanning, standard-cell libraries, CMOS circuit characterization, layout design, timing analysis, clock tree synthesis, power distribution and routing.

The hands-on exercises using OpenLane, Magic, Ngspice, OpenSTA and TritonRoute helped connect theoretical concepts with actual physical design operations.

One of the important aspects of this workshop was understanding how different stages of physical design are interconnected. From generating a gate-level netlist to implementing the physical layout, each stage contributes to achieving a functionally correct, physically valid and timing-optimized design.

This repository serves as my technical documentation of the five-day learning journey, including the concepts explored, practical exercises, commands used, and screenshots captured throughout the workshop.
