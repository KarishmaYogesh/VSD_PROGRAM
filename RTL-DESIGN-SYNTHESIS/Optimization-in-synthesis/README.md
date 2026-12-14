# Day 5: RTL Optimization – Conditional Logic, Loops and Hardware Inference

## Objective

Study how different Verilog coding constructs influence the hardware generated during synthesis. The experiments cover conditional statements, MUX inference, unintended latch creation, wildcard matching, procedural loops and generate constructs.

## 1. Conditional Statements in RTL

Conditional statements provide a way to describe hardware behavior based on input conditions. During synthesis, these statements are converted into corresponding selection and control logic.

### 1.1 If-Else and Priority Logic

An `if-else if-else` structure evaluates conditions sequentially. The first satisfied condition determines which assignment is executed.

```verilog
always @(*)
begin
    if (cond1)
        y = a;
    else if (cond2)
        y = b;
    else
        y = c;
end
```

The selection priority is:

1. `cond1` has the highest priority.
2. `cond2` is checked only when `cond1` is false.
3. The final `else` handles all remaining conditions.

**Hardware inference**

The nested conditions are implemented as cascaded MUX logic. The order of conditions determines the priority of selection.

## 2. Latch Inference in Conditional Logic

A combinational block should assign a value to every output under every possible input condition. If an assignment is missing, the previous output value must be retained.

This behavior requires storage and causes synthesis to infer a latch.

### 2.1 Incomplete If Statement

Consider the following RTL:

```verilog
always @(*)
begin
    if (i0)
        y = i1;
end
```

There is no assignment for `y` when `i0` is low.

Consequently:
- When `i0 = 1`, `y` follows `i1`.
- When `i0 = 0`, `y` retains its previous value.

A D latch is therefore inferred.

**Simulation and synthesis results**

![Incomplete if statement RTL waveform](Screenshots/incomp_if_wave.png)

![Incomplete if statement Yosys synthesis](Screenshots/incomp_synth.png)

The waveform illustrates the output holding its previous state when the enable condition is inactive. The synthesized schematic identifies the storage element inferred from the incomplete assignment.

### 2.2 Multiple Incomplete If Conditions

The next experiment introduces two conditional branches.

```verilog
always @(*)
begin
    if (i0)
        y = i1;
    else if (i2)
        y = i3;
end
```

The output selection works as follows:

| Condition | Output behavior |
|---|---|
| `i0 = 1` | `y = i1` |
| `i0 = 0`, `i2 = 1` | `y = i3` |
| `i0 = 0`, `i2 = 0` | Retains previous value |

Since neither branch handles the final condition, a latch is required.

**Simulation and synthesis results**

![Multiple incomplete if conditions waveform](Screenshots/incomp_if2_wave.png)

![Multiple incomplete if conditions synthesis](Screenshots/incomp_if2_synth.png)

The waveform shows the selected input being transferred to the output when a condition is active. When both conditions are inactive, the output holds its previous value. The synthesized logic contains the selection circuitry and latch required for this behavior.

**Optimization approach:** Provide a default assignment before the conditional statements when combinational behavior is intended.

```verilog
always @(*)
begin
    y = 1'b0;

    if (i0)
        y = i1;
    else if (i2)
        y = i3;
end
```

## 3. Case Statements and Selection Logic

A `case` statement provides an alternative to nested conditional statements. It is particularly useful for implementing MUXes and control logic.

### 3.1 Case-Based MUX

```verilog
always @(*)
begin
    case (sel)
        2'b00: y = i0;
        2'b01: y = i1;
        2'b10: y = i2;
        2'b11: y = i3;
        default: y = 1'b0;
    endcase
end
```

Each select combination corresponds to a particular input. Since all possible combinations are handled, the output does not need to retain an earlier value.

**Hardware inference:** A combinational MUX network is generated.

### 3.2 Case, Casez and Casex

Verilog supports three case-matching constructs:

| Construct | Matching behavior |
|---|---|
| `case` | Exact four-state matching |
| `casez` | Treats `z` and `?` as wildcards |
| `casex` | Treats `x`, `z` and `?` as wildcards |

Example using `casez`:

```verilog
always @(*)
begin
    casez (sel)
        2'b00:  y = i0;
        2'b01:  y = i1;
        2'b10:  y = i2;
        2'b1?:  y = i3;
        default: y = 1'b0;
    endcase
end
```

Here, `2'b1?` matches both `2'b10` and `2'b11` under `casez`.

**Important observations:**
- Regular `case` does not treat `?` as a general wildcard.
- `casez` supports wildcard matching for `z` and `?`.
- `casex` also treats unknown `x` values as wildcards.
- `casex` should generally be avoided in synthesizable RTL because unknown values can be hidden during simulation.

## 4. Complete and Incomplete Case Statements

The following experiments examine how missing branches affect the synthesized circuit.

### 4.1 Complete Case

```verilog
always @(*)
begin
    case (sel)
        2'b00: y = i0;
        2'b01: y = i1;
        default: y = i2;
    endcase
end
```

The `default` branch handles the remaining select combinations. Therefore, `y` receives a value for every possible input condition.

### 4.2 Incomplete Case

```verilog
always @(*)
begin
    case (sel)
        2'b00: y = i0;
        2'b01: y = i1;
    endcase
end
```

For `sel = 2'b10` and `sel = 2'b11`, no assignment is made. The output must preserve its previous value, resulting in latch inference.

**Comparison of the two implementations**

![Complete case implementation](Screenshots/comp_case.png)

![Incomplete case implementation](Screenshots/incomp_case.png)

The comparison demonstrates the difference between a fully assigned case statement and one with missing conditions. The incomplete implementation requires storage, whereas the complete implementation can be realized using combinational logic.

### 4.3 Partial Assignments Inside Case Branches

Even with a `default` branch, latch inference can occur if individual outputs are not assigned in every branch.

```verilog
always @(*)
begin
    case (sel)
        2'b00: begin
            y = i0;
            x = i2;
        end

        2'b01: begin
            y = i1;
        end

        default: begin
            y = i2;
            x = i1;
        end
    endcase
end
```

In this example:

- `y` is assigned in all branches.
- `x` is not assigned when `sel = 2'b01`.
- Therefore, `x` retains its previous value for that condition.

Synthesis consequently infers a latch for `x`, while `y` remains combinational.

**Simulation and synthesis result**

![Partial assignments in case statement](Screenshots/partial_case.png)

The experiment demonstrates that checking only for a `default` branch is insufficient. Every output variable must receive an assignment in every possible branch.

## 5. Incomplete and Overlapping Case Conditions

Wildcard matching can introduce ambiguity when multiple patterns describe the same input combination.

Consider the following example:

```verilog
always @(*)
begin
    case (sel)
        2'b00: y = i0;
        2'b01: y = i1;
        2'b10: y = i2;
        2'b1?: y = i3;
    endcase
end
```

In a regular `case`, matching is exact, so `?` does not act as a general wildcard.

When the same patterns are used with `casez`:

```verilog
always @(*)
begin
    casez (sel)
        2'b00: y = i0;
        2'b01: y = i1;
        2'b10: y = i2;
        2'b1?: y = i3;
    endcase
end
```

The final pattern overlaps with `2'b10`, because both can match that input combination.

This creates an overlapping selection condition. Such patterns should be designed carefully to avoid ambiguity and differences between simulation and synthesis.

**RTL and GLS comparison**

![Bad case RTL and synthesis results](Screenshots/bad_case.png)

![Bad case gate-level simulation](Screenshots/bad_case_gls.png)

The experiment compares the RTL and post-synthesis behavior for the overlapping case conditions. It highlights the importance of checking wildcard patterns and verifying the synthesized implementation rather than relying only on RTL simulation.

## 6. Procedural For Loops

A procedural `for` loop allows repetitive operations to be described without writing the same RTL statements multiple times.

```verilog
integer k;

always @(*)
begin
    for (k = 0; k < 4; k = k + 1)
    begin
        // Repeated operation
    end
end
```

During synthesis, a statically bounded loop is generally expanded into the corresponding hardware operations. It does not automatically create a hardware counter.

Procedural loops are useful for:
- Repetitive bit-level operations.
- MUX and DEMUX selection logic.
- Processing vectors and arrays.
- Describing scalable hardware behavior.

### 6.1 MUX Implementation Using a For Loop

A 4:1 MUX can be described by combining the inputs into a vector and iterating over the available indices.

```verilog
module mux_generate (
    input i0,
    input i1,
    input i2,
    input i3,
    input [1:0] sel,
    output reg y
);

wire [3:0] i_int;
assign i_int = {i3, i2, i1, i0};

integer k;

always @(*)
begin
    for (k = 0; k < 4; k = k + 1)
    begin
        if (k == sel)
            y = i_int[k];
    end
end

endmodule
```

The loop compares the select value against each index and assigns the corresponding input to the output.

However, this implementation does not provide a default assignment to `y`. A default value should be added to prevent unintended latch inference.

```verilog
always @(*)
begin
    y = 1'b0;

    for (k = 0; k < 4; k = k + 1)
    begin
        if (k == sel)
            y = i_int[k];
    end
end
```

**MUX simulation and synthesis**

![MUX implementation using for loop](Screenshots/mux_generate.png)

The experiment demonstrates how repetitive selection logic can be described using a loop. The synthesized schematic also highlights why complete assignments are necessary.

## 7. DEMUX Implementations

A demultiplexer directs one input to a selected output according to the select signal.

The workshop explores two RTL approaches for describing this functionality.

### 7.1 DEMUX Using a Generate-Style Loop

A loop-based description can be used to represent repeated output-selection operations. Each iteration handles a particular output index.

![DEMUX implementation using generate loop](Screenshots/demux_genearte.png)

The simulation and synthesized schematic illustrate the resulting output-selection hardware.

### 7.2 DEMUX Using Case Statement

The same selection functionality can also be expressed using a `case` statement. Each select combination determines which output receives the input.

![DEMUX implementation using case statement](Screenshots/demux_case.png)

Comparing the two approaches demonstrates how different RTL descriptions can represent the same hardware functionality.

## 8. Generate For Loops

Generate constructs are used to create repeated hardware structures during elaboration.

Unlike procedural loops, generate loops are written outside procedural `always` blocks and are useful when the design requires multiple instances of a hardware structure.

### 8.1 Generate For Syntax

```verilog
genvar i;

generate
    for (i = 0; i < N; i = i + 1)
    begin
        // Repeated hardware instantiation
    end
endgenerate
```

The `genvar` variable controls the elaboration-time indexing of the generated structures.

Common applications include:

- Repeated module instantiations.
- Full-adder chains.
- Ripple Carry Adders.
- Parameterized hardware structures.

### 8.2 Conditional Generate

A generate-if statement controls whether a hardware structure is instantiated based on an elaboration-time condition.

```verilog
generate
    if (CONDITION) begin
        // Hardware instantiated when condition is true
    end
endgenerate
```

The condition is evaluated during elaboration rather than during normal circuit operation.

## 9. Ripple Carry Adder Using Generate

A Ripple Carry Adder (RCA) consists of multiple full-adder stages connected in sequence.

Its operation follows these connections:

1. Each full adder receives two operand bits and a carry-in.
2. It produces a sum bit and a carry-out.
3. The carry-out is connected to the next stage's carry-in.
4. This process continues across the operand width.

A generate loop makes it possible to replicate the full-adder structure for each bit without manually instantiating every stage.

**Result width**

For two unsigned operands of equal width \(n\), the maximum sum requires \(n+1\) bits.

\[
\text{Result width} = n+1
\]

![Ripple Carry Adder using Generate](Screenshots/rca.png)

The carry propagation from one stage to the next gives the RCA its characteristic operation.

## 10. Key Learnings

- Studied how conditional statements translate into priority selection logic.
- Identified the conditions that cause unintended latch inference.
- Compared complete and incomplete `if` and `case` constructs.
- Explored the matching behavior of `case`, `casez` and `casex`.
- Examined overlapping wildcard patterns and their impact on simulation.
- Implemented repetitive selection logic using procedural loops.
- Compared loop-based and case-based DEMUX implementations.
- Understood the role of `genvar` and generate constructs in hardware replication.
- Explored the use of generate loops in constructing a Ripple Carry Adder.
- Observed how RTL coding decisions influence the hardware inferred by synthesis.


**Workshop:** RTL Design and Synthesis Workshop Using SKY130
