# Day 1 – Exploring RISC-V Architecture and Software Execution

## Overview

The first day of the RISC-V MYTH workshop introduced the RISC-V architecture and the software environment used to develop and execute programs for it.

The practical sessions explored how a C program is transformed into RISC-V instructions, how compiler optimization affects the generated code, and how the Spike simulator can be used to observe processor execution. The day also covered the representation of signed and unsigned integers in a 64-bit system.

## 1. Understanding the RISC-V Computing Environment

A program written in a high-level language cannot be executed directly by a processor. It must pass through a sequence of software tools before reaching the hardware.

The general execution path is:

```text
       C Program
           |
           v
        Compiler
           |
           v
    Assembly Instructions
           |
           v
        Assembler
           |
           v
      Machine Code
           |
           v
        Processor
           |
           v
        Execution
```

### How the Software and Hardware Connect

- Application programs describe the operations that a user wants to perform.
- System software translates these operations into instructions understood by the processor.
- The processor executes the resulting machine instructions.

The RISC-V ISA defines the instruction-level interface between the software and the processor. It specifies the available registers, supported instructions, and their behavior.

### From Processor RTL to Physical Implementation

A RISC-V processor can also be studied from the hardware design perspective. Its implementation progresses through several stages:

1. Architecture definition and specification.
2. RTL development using Verilog or SystemVerilog.
3. Logic synthesis and gate-level netlist generation.
4. Physical implementation involving floorplanning, placement, clock tree synthesis, and routing.
5. Final layout generation.

## 2. Areas Explored During Day 1

The introductory lectures covered the following RISC-V concepts:

| Area | Concepts |
|---|---|
| Data representation | 64-bit signed and unsigned integers |
| Function interface | Application Binary Interface (ABI) |
| Memory organization | Memory allocation and stack pointer |
| Instruction representation | Pseudo instructions |
| Integer operations | RV64I |
| Arithmetic extension | RV64M |
| Floating-point operations | RV64F and RV64D |

## 3. Setting Up the RISC-V Software Toolchain

The practical session introduced the tools required to build and run RISC-V applications.

| Utility | Application |
|---|---|
| GCC | Compiling C source files |
| RISC-V GCC | Generating executables for the RISC-V target |
| ObjDump | Examining instructions stored in an executable |
| Spike | Running RISC-V instruction-set simulations |
| Proxy Kernel (`pk`) | Supporting program execution in the Spike environment |

The workflow used in the lab was to compile a C program, generate its RISC-V executable, inspect the disassembly, and then run it in the simulator.

## 4. Practical Exercise – Calculating the Sum of N Integers

### Purpose

This exercise uses a simple loop to calculate the sum of integers from 1 to 5. The same program is compiled for a native system and for the RISC-V target so their execution can be examined.

### Source Code

**Filename:** `sum1ton.c`

```c
#include <stdio.h>

int main()
{
    int sum, n;

    sum = 0;
    n = 5;

    while(n)
    {
        sum += n;
        n--;
    }

    printf("Sum of integers,%d \n", sum);

    return 0;
}
```

### 4.1 Native Compilation

First, the program was created and compiled in the Linux environment.

```bash
leafpad sum1ton.c
gcc sum1ton.c
./a.out
```

The program returned:

```text
Sum of integers,15
```
![Program execution output](Screenshots/sum1ton_out.png)

### 4.2 Building the RISC-V Executables

The RISC-V cross-compiler was used to produce two executable versions with different optimization settings.

**Using `-O1`:**

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton_O1.elf sum1ton.c
```

**Using `-Ofast`:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton_Ofast.elf sum1ton.c
```

These commands target the RV64I architecture with the LP64 ABI. The optimization options allow the generated code to be examined under different compiler settings.

### 4.3 Examining the Generated Instructions

ObjDump was used to view the instructions contained in each executable.

```bash
riscv64-unknown-elf-objdump -d sum1ton_O1.elf | less
```

```bash
riscv64-unknown-elf-objdump -d sum1ton_Ofast.elf | less
```

This makes it possible to inspect the assembly-level representation of the original C program.

![Spike debugging and register inspection](Screenshots/sum1ton_d.png)

![RISC-V executable disassembly](Screenshots/sum1ton_less.png)

### 4.4 Running the Program in Spike

The executable generated for RISC-V was launched using the Spike simulator.

```bash
spike pk sum1ton_O1.elf
```

For an interactive debugging session:

```bash
spike -d pk sum1ton_O1.elf
```

```text
until pc 0 100b0
reg 0 a0
```

The first command advances simulation until the specified program counter address. The second displays the `a0` register value for processor 0.

![Execution using Spike simulator](Screenshots/sum1ton_spike.png)


## 5. Working with 64-bit Integer Values

The RV64 architecture operates on 64-bit integer data. The interpretation of a binary value depends on whether it is treated as signed or unsigned.

### 5.1 Data Size Reference

| Data type unit | Number of bits |
|---|---:|
| Bit | 1 |
| Byte | 8 |
| Halfword | 16 |
| Word | 32 |
| Doubleword | 64 |

A doubleword contains eight bytes. Within a binary value, the LSB is the least significant bit and the MSB is the most significant bit.

### 5.2 Unsigned Values

An unsigned integer uses all its bits to represent non-negative values.

For an n-bit unsigned value:

\[
\text{Minimum}=0
\]

\[
\text{Maximum}=2^n-1
\]

For 64 bits, the range is:

\[
0 \text{ to } 2^{64}-1
\]

As a smaller example, a 3-bit unsigned value can represent eight distinct numbers, from 0 to 7.

Unsigned arithmetic that exceeds the available bit width wraps around modulo \(2^{64}\) for 64-bit operations.

![Unsigned number representation](Screenshots/unsigned.png)

### 5.3 Signed Values and Two's Complement

The two's complement representation allows a binary value to represent either a positive or a negative integer.

For an n-bit signed integer, the range is:

\[
-2^{n-1} \text{ to } 2^{n-1}-1
\]

For a 64-bit signed integer:

\[
-2^{63} \text{ to } 2^{63}-1
\]

The MSB indicates the sign in the conventional two's complement interpretation:

- `0` represents a non-negative value.
- `1` represents a negative value.

To obtain the two's complement representation of a negative number:

1. Write the positive number in binary using the required bit width.
2. Invert every bit.
3. Add one to the inverted result.

This representation allows the processor to perform signed arithmetic using binary addition and related hardware operations.

![Signed number representation](Screenshots/signed.png)

### Signed vs. Unsigned

Both types occupy the same number of bits, but the interpretation and representable ranges differ. This distinction is important when writing C programs and examining the behavior of processor instructions.

## 6. RISC-V Instruction Set Extensions

The RISC-V instruction set is organized into a base instruction set and optional extensions.

| Extension | Function |
|---|---|
| RV64I | Base integer operations for 64-bit systems |
| RV64M | Integer multiplication and division |
| RV64F | Single-precision floating-point operations |
| RV64D | Double-precision floating-point operations |

Some instructions and pseudo instructions encountered during assembly inspection included:

| Mnemonic | Operation |
|---|---|
| `addi` | Adds an immediate value |
| `lui` | Loads an upper immediate |
| `sd` | Stores a doubleword |
| `ld` | Loads a doubleword |
| `jal` | Jump and link |
| `ret` | Returns from a function |
| `li` | Loads an immediate value (pseudo instruction) |

## 7. What This Session Demonstrated

The practical work connected C programming concepts with the instructions executed by a RISC-V processor.

The main takeaways were:

- Understanding the role of the ISA in processor operation.
- Following the compilation path from C source code to a RISC-V executable.
- Using different compiler optimization options.
- Reading disassembled instructions with ObjDump.
- Running RISC-V applications through Spike and the Proxy Kernel.
- Using simulator debug commands to inspect the program counter and registers.
- Understanding the difference between signed and unsigned 64-bit values.
- Learning the purpose of the RV64I, RV64M, RV64F, and RV64D extensions.

---

**Day 1 – RISC-V ISA and GNU Compiler Toolchain**
