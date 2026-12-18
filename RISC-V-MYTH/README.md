# RISC-V MYTH Workshop – From ISA to Pipelined CPU

## Overview

This repository documents my five-day learning journey and hands-on implementation experience through the **RISC-V MYTH Workshop**, conducted using **TL-Verilog and Makerchip**.

The workshop provided a practical introduction to RISC-V processor development, covering concepts ranging from the Instruction Set Architecture (ISA) and Application Binary Interface (ABI) to digital logic design, processor microarchitecture, and pipelining.

Throughout the workshop, I explored how software instructions are translated into operations that a processor can execute. Starting with basic RISC-V instructions and the GNU compiler toolchain, I gradually progressed towards understanding processor datapaths, instruction execution, control logic, and pipeline implementation.

The exercises were designed to connect software-level concepts with hardware implementation. Using TL-Verilog and Makerchip, I worked through different stages of processor development, observed hardware behaviour through simulation, and explored how individual components work together to form a functional CPU.

This documentation presents the concepts studied, practical exercises performed, and implementations explored across all five days of the workshop. Each day's folder contains a separate README with detailed explanations, relevant code, commands, and screenshots captured during the exercises.

---

## Workshop Progress

The workshop was divided into five days, with each day introducing concepts that build upon the previous day's learning. The progression starts with understanding the RISC-V architecture and eventually reaches the development of a pipelined RISC-V processor.

### Day 1 – Introduction to RISC-V

The first day introduced the fundamentals of the RISC-V Instruction Set Architecture and established the connection between high-level programming languages and processor-level instructions.

I explored the basic structure of RISC-V instructions, different instruction formats, and how a processor interprets instructions to perform operations.

The session also introduced the GNU compiler toolchain and its role in converting C programs into RISC-V assembly and machine code. By examining the compilation flow, I gained an understanding of how software written in C is translated into instructions that can be executed by a RISC-V processor.

**Topics explored:**

- Introduction to the RISC-V Instruction Set Architecture.
- Understanding the RISC-V architecture and its instruction set.
- Basic RISC-V instruction formats and operations.
- Introduction to RISC-V registers and their purpose.
- Understanding the relationship between C programming and RISC-V assembly.
- Exploring the GNU compiler toolchain.
- Compiling C programs and examining the generated assembly code.
- Understanding the translation from high-level code to machine-level instructions.

**Practical learning:**

Worked with the compiler toolchain to examine how C statements are converted into RISC-V instructions. The exercises helped establish a foundation for understanding how software instructions interact with the underlying processor architecture.

**Day 1 Documentation:** [View Day 1 – Introduction to RISC-V](Day_01_Introduction-to-RISC-V/README.md)

---

### Day 2 – Introduction to Application Binary Interface (ABI)

The second day focused on the Application Binary Interface (ABI), which defines the conventions used for communication between software components at the machine-code level.

I explored how RISC-V registers are assigned specific roles and how these registers are used when functions are called and executed. Particular attention was given to function arguments, return values, register preservation, and stack management.

Understanding ABI conventions helped connect C programming concepts with their corresponding assembly-level implementation. I also explored how function calls are handled by the processor and how data is maintained during function execution.

**Topics explored:**

- Introduction to Application Binary Interface (ABI).
- RISC-V register naming conventions and their purposes.
- General-purpose register usage.
- Function argument passing conventions.
- Return value handling.
- Caller-saved and callee-saved registers.
- Function calling and return mechanisms.
- Stack pointer and stack-frame concepts.
- Understanding function execution at the assembly level.

**Practical learning:**

Examined how functions written in C are represented in RISC-V assembly and how register allocation and stack operations support function execution. These exercises helped develop a clearer understanding of the interaction between software conventions and processor architecture.

**Day 2 Documentation:** [View Day 2 – Introduction to ABI](Day_02_Introduction-to-ABI/README.md)

---

### Day 3 – Digital Logic Design Using TL-Verilog and Makerchip

The third day introduced digital hardware design using TL-Verilog and the Makerchip online development environment.

This session shifted the focus from software-level instruction concepts towards hardware implementation. I explored how digital circuits can be described using TL-Verilog and how combinational and sequential logic contribute to the behaviour of digital systems.

Makerchip provided an environment to write, execute, and simulate TL-Verilog designs. Through the exercises, I became familiar with the TL-Verilog coding approach and observed how hardware signals and logic operations behave during simulation.

**Topics explored:**

- Introduction to digital logic design.
- Introduction to TL-Verilog and its programming approach.
- Understanding the Makerchip development environment.
- Working with TL-Verilog constructs.
- Combinational logic implementation.
- Sequential logic and clock-based behaviour.
- Understanding signals, expressions, and hardware operations.
- Exploring simulation and waveform-based behaviour.
- Understanding the relationship between logic descriptions and hardware implementation.

**Practical learning:**

Worked with TL-Verilog to describe and simulate digital logic. The exercises provided practical exposure to hardware modelling and helped build the foundation required for developing processor components in the following sessions.

**Day 3 Documentation:** [View Day 3 – Digital Logic with TL-Verilog and Makerchip](Day_03_DigitalLogic-with-TL-Verilog-Makerchip/README.md)

---

### Day 4 – Basic RISC-V Microarchitecture

The fourth day focused on bringing together the concepts of RISC-V instructions and digital logic to develop a basic RISC-V processor microarchitecture.

I explored the internal organization of a processor and how different components work together to execute instructions. The session introduced the processor datapath, program counter, instruction fetch, instruction decoding, and execution flow.

Using TL-Verilog and Makerchip, I worked through the development of processor logic and explored how instructions move through the different functional components of a CPU.

**Topics explored:**

- Introduction to RISC-V processor microarchitecture.
- Understanding the basic CPU datapath.
- Program Counter (PC) implementation.
- Instruction fetch mechanism.
- Instruction decoding.
- Register-file integration.
- Arithmetic and logical operations.
- Understanding instruction execution.
- Connecting different processor components.
- Implementing basic processor functionality using TL-Verilog.

**Practical learning:**

Explored the development of a basic RISC-V processor by implementing and connecting its essential components. The exercises helped demonstrate how instructions are fetched, decoded, and executed within a processor.

This session provided the architectural foundation for understanding how a processor can be extended to support pipelined execution.

**Day 4 Documentation:** [View Day 4 – Basic RISC-V Microarchitecture](Day_04_Basic-RISC-V-Micro-Architecture/README.md)

---

### Day 5 – Pipelined RISC-V Microarchitecture

The fifth day focused on extending the basic RISC-V processor into a pipelined microarchitecture.

Pipelining allows multiple instructions to be processed simultaneously by distributing instruction execution across different stages. This session explored how processor operations can be organized into pipeline stages and how data dependencies and control-flow changes affect instruction execution.

I explored pipeline control, valid signals, RAW hazards, register-file bypassing, branch handling, and memory operations. The exercises also covered the implementation of additional instruction support, including jump instructions.

Through TL-Verilog and Makerchip, I worked on understanding how processor functionality is distributed across pipeline stages and how control logic helps maintain correct instruction execution.

**Topics explored:**

- Introduction to pipelined processor architecture.
- Understanding instruction execution across pipeline stages.
- Pipeline control and valid signal generation.
- Handling invalid cycles.
- Understanding Read After Write (RAW) hazards.
- Register-file bypassing and data forwarding.
- Branch handling and control-flow management.
- Instruction decoding and ALU implementation.
- Load and store instruction support.
- Data memory integration.
- JAL and JALR jump instruction implementation.
- Understanding pipeline behaviour through simulation.

**Practical learning:**

Worked through the development of a pipelined RISC-V processor by distributing processor logic across pipeline stages. The exercises provided practical exposure to handling instruction dependencies, managing control flow, integrating memory operations, and supporting jump instructions.

This final session brought together the concepts introduced throughout the workshop, progressing from basic instruction understanding to a pipelined processor implementation.

**Day 5 Documentation:** [View Day 5 – Pipelined RISC-V Microarchitecture](Day_05_Pipelined-RISC-V-Micro-Architecture/README.md)

---

## Learning Progression

The five-day workshop followed a structured progression, with each session building upon the concepts introduced earlier.

| Day | Learning Area | Key Understanding |
|---|---|---|
| Day 1 | RISC-V ISA | Instruction formats, RISC-V fundamentals, and compiler toolchain |
| Day 2 | ABI | Register conventions, function calls, and stack management |
| Day 3 | Digital Logic | Combinational and sequential logic using TL-Verilog |
| Day 4 | Basic Microarchitecture | Processor datapath, instruction fetch, decoding, and execution |
| Day 5 | Pipelined Microarchitecture | Pipeline stages, hazards, bypassing, memory operations, and jumps |

The progression helped establish a connection between software instructions, digital hardware, and processor architecture.

## Tools and Technologies

The following tools and technologies were explored during the workshop:

- **RISC-V ISA:** Used to understand the instruction set and the operations supported by the processor.
- **TL-Verilog:** Used to describe digital logic and develop processor components using a transaction-level hardware description approach.
- **Makerchip:** Online platform used for writing, developing, and simulating TL-Verilog designs.
- **GNU Compiler Toolchain:** Used to compile C programs and examine the corresponding RISC-V assembly and machine code.
- **C Programming:** Used to understand how high-level software statements translate into processor instructions.
- **RISC-V Assembly:** Used to examine instruction-level operations, register usage, and function execution.
- **Simulation and Waveforms:** Used to observe hardware behaviour and understand the operation of digital logic and processor components.

## Key Learning Outcomes

Completing the five-day workshop helped strengthen my understanding of processor architecture through a combination of theoretical concepts and practical implementation exercises.

Some of the major learning outcomes include:

1. Developed an understanding of the RISC-V ISA, instruction formats, and the relationship between high-level programming and machine instructions.

2. Gained familiarity with the GNU compiler toolchain and explored how C programs are translated into RISC-V assembly.

3. Understood ABI conventions, register allocation, function calling mechanisms, and stack operations.

4. Gained practical exposure to digital logic design using TL-Verilog and the Makerchip environment.

5. Explored the fundamental components of a RISC-V processor, including the program counter, instruction fetch logic, register file, and execution datapath.

6. Understood the organization of a basic processor and how its functional components work together to execute instructions.

7. Explored pipelined processor architecture and the distribution of instruction execution across pipeline stages.

8. Studied pipeline-related challenges, including RAW hazards, control-flow handling, and invalid-cycle management.

9. Gained exposure to register-file bypassing, data memory integration, and jump instruction implementation.

10. Improved my ability to understand hardware behaviour through simulation and waveform analysis.

## Conclusion

Completing the RISC-V MYTH Workshop was a valuable learning experience that provided a progressive understanding of processor development, beginning with the fundamentals of the RISC-V Instruction Set Architecture and extending towards pipelined CPU implementation.

Over the five days, I explored the connection between software and hardware, starting with C programs, RISC-V assembly, and ABI conventions before moving into digital logic design and processor microarchitecture.

The practical exercises using TL-Verilog and Makerchip helped me understand how individual hardware components are described, connected, and integrated to perform processor operations.

One of the important aspects of this workshop was understanding how a basic RISC-V processor evolves into a pipelined architecture. Working through instruction fetch, decoding, execution, pipeline stages, hazard handling, bypassing, memory operations, and jump instructions provided a broader understanding of processor design.

Overall, this workshop strengthened my foundation in RISC-V architecture, digital design, and processor microarchitecture while giving me practical exposure to hardware development using TL-Verilog.

This repository serves as my technical documentation of the five-day learning journey, including the concepts explored, exercises performed, implementation work, and screenshots captured throughout the workshop.
