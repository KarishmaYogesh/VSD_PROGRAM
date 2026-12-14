# Day 2 – Timing Libraries, Hierarchical Synthesis and Flip-Flop Optimization

## Overview

Day 2 explored the relationship between standard-cell libraries and RTL synthesis. The practical exercises focused on understanding Liberty timing files, examining design hierarchy, comparing synthesis structures, implementing different flip-flop coding styles, and studying logic optimization using Yosys.

## 1. Standard-Cell Timing Libraries

A Liberty (`.lib`) file describes the electrical, functional, and timing characteristics of standard cells available in a technology library.

These files provide essential information used by synthesis and static timing analysis tools.

**Information available in a Liberty file:**

- Cell functionality and pin descriptions.
- Cell area and power characteristics.
- Timing arcs and propagation delays.
- Setup and hold time requirements.
- Input capacitance and output characteristics.

### 1.1 Understanding Library Naming

Example SKY130 library file:

```text
sky130_fd_sc_hd__tt_025C_1v80.lib
```

| Component | Description |
|---|---|
| `sky130` | SKY130 technology |
| `fd` | Foundry designation |
| `sc` | Standard-cell library |
| `hd` | High-density library |
| `tt` | Typical-Typical process corner |
| `025C` | Temperature of 25°C |
| `1v80` | Supply voltage of 1.80 V |


### 1.2 Standard-Cell Drive Strength

Standard-cell libraries provide different drive-strength versions of the same logic function.

For example:

```text
and2_1
and2_2
and2_4
```

Different drive strengths offer trade-offs between:

- Cell area.
- Output driving capability.
- Propagation delay.
- Power consumption.

Higher drive-strength cells can drive larger loads but generally consume more area and power.

---

## 2. Hierarchical and Flat Synthesis

A Verilog design can consist of multiple interconnected modules. Synthesis can preserve the original module structure or combine the design into a single-level representation.

### 2.1 Hierarchical Synthesis

Hierarchical synthesis maintains the module boundaries defined in the original RTL design.

**Characteristics:**

- Preserves the design hierarchy.
- Allows individual modules to be examined.
- Supports modular design and reusable IP development.
- Makes individual functional blocks easier to analyze.

**Hierarchical Module Synthesis:**

![Hierarchical Module Synthesis](Screenshots/mul_mod.png)

### 2.2 Flat Synthesis

Flat synthesis removes the module boundaries and combines the logic into a single representation.

In Yosys, the `flatten` command is used to remove the design hierarchy.

```tcl
flatten
```

This allows optimization across module boundaries and provides a unified view of the synthesized circuit.

**Flat Synthesis Result:**

![Flat Synthesis](Screenshots/flatten.png)

### 2.3 Submodule Synthesis

Submodule synthesis involves processing an individual module independently to examine its internal logic and synthesized implementation.

This approach is useful for understanding how individual design blocks are translated into hardware.

**Submodule Synthesis Result:**

![Submodule Synthesis](Screenshots/sub_module.png)

### 2.4 Yosys Synthesis Workflow

Start the Yosys environment:

```bash
yosys
```
Load the SKY130 standard-cell library:

```bash
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

Read the Verilog source:

```tcl
read_verilog multiple_modules.v
```

Perform synthesis:

```tcl
synth -top multiple_modules
```

Display the synthesized circuit:

```tcl
show
```

Flatten the design:

```tcl
flatten
```

View synthesis statistics:

```tcl
stat
```

Export the synthesized netlist:

```tcl
write_verilog synthesized_netlist.v
```

*Note: Replace the example RTL filename and top-module name with the actual names used in the design.*

---

## 3. Flip-Flop Coding Styles and Optimization

Flip-flops are sequential logic elements used to store data. They capture input values based on clock events and retain their outputs until the next active event.

Different RTL coding styles determine how a flip-flop responds to clock, reset, and set signals.

### 3.1 Reset and Set Operations

- **Reset:** Forces the stored output to logic 0.
- **Set (Preset):** Forces the stored output to logic 1.

Both operations can be implemented synchronously or asynchronously.

### 3.2 Asynchronous Reset

An asynchronous reset affects the flip-flop output immediately when reset is asserted, without waiting for a clock edge.

**Verilog implementation:**

```verilog
always @(posedge clk or posedge reset)
begin
    if (reset)
        q <= 1'b0;
    else
        q <= d;
end
```

The reset signal is included in the sensitivity list, allowing the sequential block to respond independently of the clock.

### 3.3 Asynchronous Set

An asynchronous set forces the flip-flop output to logic 1 when the set signal is asserted.

**Verilog implementation:**

```verilog
always @(posedge clk or posedge set)
begin
    if (set)
        q <= 1'b1;
    else
        q <= d;
end
```

### 3.4 Synchronous Reset

A synchronous reset is evaluated only at the active clock edge.

**Verilog implementation:**

```verilog
always @(posedge clk)
begin
    if (reset)
        q <= 1'b0;
    else
        q <= d;
end
```

The reset condition is incorporated into the clocked data-selection logic. Depending on the available library, synthesis may use a dedicated synchronous-reset flip-flop or additional combinational logic.

### 3.5 Flip-Flop Simulation Waveforms

Simulation waveforms help observe the behavior of sequential circuits under different clock and control signal conditions.

**Asynchronous Set – Simulation Waveform**

![Asynchronous Set Waveform](Screenshots/dff_asy_set_wave.png)

**Asynchronous Reset – Simulation Waveform**

![Asynchronous Reset Waveform](Screenshots/dff_asy_wave.png)

**Synchronous Reset – Simulation Waveform**

![Synchronous Reset Waveform](Screenshots/dff_syn_wave.png)

### 3.6 Flip-Flop Synthesis Results

The RTL descriptions were synthesized using Yosys to examine the resulting hardware implementation.

**Asynchronous Set – Yosys Synthesis**

![Asynchronous Set Synthesis](Screenshots/synth_asy.png)

**Asynchronous Reset – Yosys Synthesis**

![Asynchronous Reset Synthesis](Screenshots/synth_asy_reset.png)

**Synchronous Reset – Yosys Synthesis**

![Synchronous Reset Synthesis](Screenshots/synth_dff_sync.png)

**Observation:** Different flip-flop coding styles can result in different synthesized cell implementations. The final mapping depends on the RTL functionality and the sequential cells supported by the selected technology library. Reset polarity adaptation may also require additional logic.

---

## 4. Logic Optimization

Logic optimization transforms RTL expressions into efficient hardware structures while preserving their intended functionality.

Constant arithmetic operations can often be simplified using binary shifts, additions, and bit concatenation.

### 4.1 Multiplication by 2

Consider a 3-bit unsigned input `a` and a 4-bit output `y`.

**Original RTL expression:**

```verilog
assign y = a * 2;
```

Multiplication by two is equivalent to shifting the input one position to the left.

The same operation can be expressed using concatenation:

```verilog
assign y = {a, 1'b0};
```

**Example:**

```text
a = 3'b101

y = 4'b1010
```
**Synthesis Result:**

![Multiplication by Two](Screenshots/mul_by_two.png)

Appending a zero to the least significant bit doubles the input value. This operation can be implemented using wiring rather than a general-purpose multiplier.

### 4.2 Multiplication by 9

Consider the following expression:

```verilog
assign y = a * 9;
```

The constant 9 can be represented as:

\[
9 = 8 + 1
\]

Therefore:

\[
y = (a \times 8) + a
\]

Since multiplication by eight is equivalent to a three-bit left shift:

\[
y = (a \ll 3) + a
\]

For a 3-bit unsigned input, this operation can also be expressed using concatenation:

```verilog
assign y = {a, a};
```

**Example:**

```text
a = 3'b101

y = 6'b101101
```

The output represents 45, which is equal to \(5 \times 9\).

**Synthesis Result:**

![Multiplication by 9](Screenshots/mul_8.png)
This demonstrates how constant multiplication can be simplified into shifts, additions, or equivalent bit-level operations.

---

## 5. Key Learnings

- Studied Liberty timing libraries and standard-cell characteristics.
- Understood SKY130 library naming conventions and PVT corners.
- Explored standard-cell drive strengths and their trade-offs.
- Compared hierarchical and flat synthesis.
- Practiced submodule synthesis using Yosys.
- Examined the effect of flattening on design hierarchy.
- Implemented asynchronous reset, asynchronous set, and synchronous reset flip-flops.
- Analyzed simulation waveforms and synthesized flip-flop structures.
- Explored constant multiplication optimization using shifts and concatenation.

