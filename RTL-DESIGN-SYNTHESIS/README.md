# RTL Design and Synthesis Workshop Using SKY130

## About the Workshop

This repository documents the five-day **RTL Design and Synthesis Workshop Using SKY130**, covering Verilog RTL design, functional simulation, logic synthesis, optimization techniques, and gate-level simulation.

The workshop focuses on understanding how Verilog RTL is simulated, synthesized into a gate-level netlist, and optimized using open-source EDA tools and the SKY130 standard-cell library.

Each day's README includes the concepts explored, practical lab exercises, commands used, and corresponding screenshots.

## Workshop Contents

| Day | Topic | Key Areas |
|---|---|---|
| Day 1 | Introduction to Verilog RTL Design and Synthesis | RTL basics, testbenches, simulation using Icarus Verilog, waveform analysis, and Yosys synthesis |
| Day 2 | Timing Libraries, Hierarchical Synthesis and Flop Optimization | Liberty files, timing parameters, hierarchical vs. flat synthesis, and flip-flop coding styles |
| Day 3 | Combinational and Sequential Optimizations | Boolean optimization, constant propagation, state optimization, retiming, and unused-output optimization |
| Day 4 | GLS, Blocking vs. Non-Blocking and Synthesis-Simulation Mismatch | Gate-Level Simulation, blocking and non-blocking assignments, and simulation-synthesis mismatches |
| Day 5 | Optimization in Synthesis | `if` and `case` constructs, incomplete assignments, overlapping cases, procedural loops, and `for generate` |

## Day-wise Documentation

### Day 1 – Introduction to Verilog RTL Design and Synthesis

- Introduction to RTL design, Verilog modules, and testbenches.
- Functional simulation using Icarus Verilog.
- Waveform analysis using GTKWave.
- Introduction to logic synthesis using Yosys.
- Generating and examining a gate-level netlist using the SKY130 library.

 [Day 1 – Introduction to Verilog RTL Design and Synthesis](Day_01_Introduction-to-Verilog/README.md)

### Day 2 – Timing Libraries, Hierarchical Synthesis and Flop Optimization

- Understanding standard-cell timing libraries (`.lib`).
- Exploring cell characteristics and timing information.
- Comparing hierarchical and flat synthesis.
- Studying different flip-flop coding styles.
- Understanding synchronous and asynchronous reset/set behavior and their synthesis implications.

[Day 2 – Timing Libraries, Hierarchical Synthesis and Flop Optimization](Day_02_Timing-Libraries-Hierarchical-Synthesis/README.md)

### Day 3 – Combinational and Sequential Optimizations

- Combinational logic optimization.
- Boolean simplification and constant propagation.
- Sequential logic optimization.
- State optimization, retiming, and sequential cloning.
- Optimization of unused outputs and redundant register logic.

[Day 3 – Combinational and Sequential Optimization](Day_03_Combinational-Sequential-Optimization/README.md)

### Day 4 – GLS, Blocking vs. Non-Blocking and Synthesis-Simulation Mismatch

- Understanding Gate-Level Simulation (GLS).
- Simulating synthesized gate-level netlists.
- Comparing RTL simulation and gate-level simulation.
- Studying blocking (`=`) and non-blocking (`<=`) assignments.
- Identifying coding practices that can cause simulation-synthesis mismatches.

[Day 4 – GLS, Blocking vs. Non-Blocking and Synthesis-Simulation Mismatch](Day_04_GLS-Blocking-NonBlocking/README.md)

### Day 5 – Optimization in Synthesis

- Understanding `if-else` and `case` constructs.
- Studying complete and incomplete conditional assignments.
- Exploring latch inference and overlapping case conditions.
- Implementing MUX and DEMUX logic.
- Understanding procedural `for` loops and `for generate` constructs.
- Building repeated hardware structures, including a Ripple Carry Adder.

[Day 5 – Optimization in Synthesis](Day_05_Optimization-in-Synthesis/README.md)

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | RTL design and hardware description |
| Icarus Verilog | RTL and gate-level simulation |
| GTKWave | Waveform visualization |
| Yosys | RTL synthesis and netlist generation |
| SKY130 PDK | Standard-cell library and technology support |
| Linux | Development environment |

## Learning Outcomes

Through the five days of practical exercises, the workshop builds an understanding of:

- Writing and simulating synthesizable Verilog RTL.
- Understanding the RTL-to-gate-level synthesis flow.
- Interpreting standard-cell library information.
- Applying combinational and sequential logic optimizations.
- Understanding flip-flop behavior and synthesis results.
- Performing gate-level simulation.
- Identifying simulation-synthesis mismatches.
- Writing conditional and looping constructs that infer the intended hardware.

## Acknowledgement

Thanks to **VLSI System Design (VSD)** and the workshop instructors for providing the learning resources and hands-on exercises for RTL Design and Synthesis using SKY130.

