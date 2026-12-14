# Day 3: Combinational and Sequential Logic Optimization

## Objective

Explore combinational and sequential logic optimization using Yosys. Understand constant propagation, Boolean simplification, flip-flop optimization, and removal of unused logic to reduce hardware complexity while preserving design functionality.

## 1. Combinational Logic Optimization

Combinational optimization simplifies logic expressions and removes unnecessary hardware without changing the intended functionality.

### 1.1 Constant Propagation and Boolean Simplification

Constant propagation replaces signals with known logic values (`0` or `1`). Boolean simplification reduces the resulting logic expressions into simpler implementations.

**Example 1: `opt_check`**

A multiplexer with one input connected to logic `0` can be simplified into an AND-gate-equivalent implementation.

![opt_check](Screenshots/opt_check.png)

**Example 2: `opt_check2`**

A multiplexer with one input connected to logic `1` can be simplified into an OR-gate-equivalent implementation, depending on the signal connections.

![opt_check2](Screenshots/opt_check2.png)

**Example 3: `opt_check3`**

Constant propagation simplifies the multiplexer logic into a three-input AND-gate-equivalent implementation.

**Example 4: `opt_check4`**

Boolean expression simplification produces an XNOR-equivalent implementation.

![opt_check4](Screenshots/opt_check4.png)

### 1.2 Yosys Combinational Optimization Flow

Start Yosys:

```bash
yosys
```

Read the standard-cell library:

```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

Read the Verilog design:

```tcl
read_verilog opt_check.v
```

Check and select the top module:

```tcl
hierarchy -top opt_check
```

Perform synthesis:

```tcl
synth -top opt_check
```

Run logic optimization:

```tcl
opt
```

Remove unused wires and cells:

```tcl
opt_clean -purge
```

Perform technology mapping using ABC:

```tcl
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

Display the optimized circuit:

```tcl
show
```

View synthesis statistics:

```tcl
stat
```

### 1.3 Important Commands

| Command | Purpose |
|---|---|
| `read_verilog` | Reads the Verilog source file. |
| `read_liberty -lib` | Reads the standard-cell library. |
| `hierarchy -top` | Identifies the top-level module and checks the hierarchy. |
| `synth` | Performs synthesis for the specified top module. |
| `opt` | Performs logic optimization. |
| `opt_clean -purge` | Removes unused and redundant design objects. |
| `abc` | Performs logic optimization and technology mapping. |
| `show` | Displays the synthesized circuit. |
| `stat` | Displays design statistics. |

---

## 2. Sequential Logic Optimization

Sequential optimization focuses on simplifying circuits containing flip-flops and other state-holding elements.

The optimization depends on data inputs, reset and set conditions, clock behavior, and dependencies between sequential elements.

### 2.1 Flip-Flop Constant Propagation

The following experiments demonstrate how Yosys identifies constant values and optimizes flip-flops under different RTL configurations.

**Example 1: `dff_const1`**

Simulation and synthesis are used to examine the flip-flop behavior and determine whether the sequential element can be optimized.

![dff_const1](Screenshots/dff_const1.png)

Simulation waveform:

![dff_const1_wave](Screenshots/dff_const1_wave.png)

**Example 2: `dff_const2`**

This experiment demonstrates another flip-flop configuration in which the input and reset behavior influence whether the register can be simplified.

![dff_const2](Screenshots/dff_const2.png)

**Example 3: `dff_const3`**

This design contains two flip-flops, with the output of one flip-flop connected to the set input of another. The sequential dependency affects the optimization result.

![dff_const3](Screenshots/dff_const3.png)

**Example 4: `dff_const4`**

The reset and set conditions drive the flip-flops toward constant values. Yosys identifies redundant sequential logic and replaces it with constant connections in the observed synthesis result.

![dff_const4](Screenshots/dff_const4.png)

**Example 5: `dff_const5`**

This experiment examines a different reset configuration in which the registers remain in the synthesized design.

![dff_const5](Screenshots/dff_const5.png)

### 2.2 Yosys Commands for Sequential Optimization

Start Yosys:

```bash
yosys
```

Read the Verilog file:

```tcl
read_verilog dff_const1.v
```

Check the module hierarchy:

```tcl
hierarchy -top dff_const1
```

Perform synthesis:

```tcl
synth -top dff_const1
```

Run optimization:

```tcl
opt
```

View the synthesized circuit:

```tcl
show
```

Display the design statistics:

```tcl
stat
```

Write the synthesized netlist:

```tcl
write_verilog dff_const1_netlist.v
```

Repeat the flow for `dff_const2`, `dff_const3`, `dff_const4`, and `dff_const5` by changing the input filename and top module.

### 2.3 Important Observations

- Flip-flops can be removed when their outputs are determined to be constant.
- Sequential dependencies can prevent registers from being eliminated.
- Reset polarity, set conditions, data inputs, and clock behavior influence optimization.
- The final result depends on the exact RTL implementation and synthesis assumptions.

### 2.4 Sequential Optimization Concepts

- **State Optimization:** Simplifies redundant or equivalent states in sequential circuits.
- **Retiming:** Moves registers across combinational logic while preserving sequential behavior.
- **Sequential Logic Cloning:** Duplicates sequential logic when useful for implementation requirements.

---

## 3. Optimization of Unused Outputs

Synthesis tools identify logic that does not contribute to observable outputs and remove unnecessary hardware.

### 3.1 Counter Optimization – `counter_opt`

This example uses a 3-bit counter, but only the least significant bit (`count[0]`) is connected to the output.

Since the upper counter bits do not affect the observable output, Yosys can eliminate the unused logic. The optimized implementation retains the required sequential logic and an inverter to generate the toggling output.

![counter_opt](Screenshots/counter_opt.png)

### 3.2 Counter Optimization – `counter_opt2`

In this example, the output is generated using an equality comparison:

```verilog
assign q = (count == 3'b100);
```

All three counter bits are required to evaluate the comparison. Therefore, the synthesis tool must retain the logic needed to determine the complete counter state.

![counter_opt2](Screenshots/counter_opt2.png)

### 3.3 Yosys Commands for Counter Optimization

Start Yosys:

```bash
yosys
```

Read the counter design:

```tcl
read_verilog counter_opt.v
```

Check the hierarchy:

```tcl
hierarchy -top counter_opt
```

Perform synthesis:

```tcl
synth -top counter_opt
```

Optimize the design:

```tcl
opt
```

Remove unused logic:

```tcl
opt_clean -purge
```

Display the circuit:

```tcl
show
```

Check the synthesis statistics:

```tcl
stat
```

Write the optimized netlist:

```tcl
write_verilog counter_opt_netlist.v
```

Repeat the same process for `counter_opt2` using its corresponding Verilog file and top module.

### 3.4 Key Observations

- Logic that does not affect an observable output can be removed.
- Unused counter bits may be eliminated during synthesis.
- When an output depends on the complete counter value, the required bits and comparison logic must be retained.

---

## 4. Useful Yosys Commands Summary

| Command | Description |
|---|---|
| `yosys` | Starts the Yosys synthesis tool. |
| `read_verilog` | Reads the RTL Verilog file. |
| `read_liberty -lib` | Loads the standard-cell library. |
| `hierarchy -top` | Checks the design hierarchy and identifies the top module. |
| `synth -top` | Runs synthesis for the selected top module. |
| `opt` | Performs logic optimization. |
| `opt_clean -purge` | Removes unused wires, cells, and redundant objects. |
| `flatten` | Removes module hierarchy by combining modules into a flat design. |
| `abc -liberty` | Maps logic to cells from the specified Liberty library. |
| `show` | Displays the circuit schematic. |
| `stat` | Reports synthesis statistics. |
| `write_verilog` | Exports the synthesized netlist. |

---

## 5. Key Learnings

- Understood the importance of combinational and sequential logic optimization.
- Explored constant propagation and Boolean expression simplification.
- Observed how multiplexers can be reduced to simpler logic gates.
- Studied flip-flop optimization using different reset and set configurations.
- Understood how sequential dependencies affect register optimization.
- Explored the removal of unused logic and counter bits.
- Practiced Yosys commands for synthesis, optimization, technology mapping, and netlist generation.

---

## 6. Conclusion

Day 3 provided practical exposure to combinational and sequential logic optimization using Yosys. Through these experiments, I explored how synthesis tools simplify Boolean expressions, optimize flip-flops, and eliminate unused logic. These techniques help reduce hardware complexity while preserving the intended functionality of the RTL design.

