# Day 4: Gate-Level Simulation and RTL Coding Mismatches

## Objective

Explore the post-synthesis verification process using Gate-Level Simulation (GLS), examine the impact of Verilog assignment types, and identify coding practices that can produce differences between RTL simulation and synthesized hardware.

## 1. Gate-Level Simulation

During synthesis, RTL descriptions are translated into a network of logic gates and standard cells. GLS allows us to verify the functionality of this synthesized implementation using the original testbench.

Unlike RTL simulation, which operates on behavioral Verilog descriptions, gate-level simulation works with the actual cell instances generated during synthesis.

### 1.1 Simulation Flow

The experiment follows these stages:

1. Develop the RTL module and its testbench.
2. Run RTL simulation using Icarus Verilog.
3. Synthesize the design with Yosys and the SKY130 HD library.
4. Export the mapped gate-level netlist.
5. Run the same testbench against the netlist with SKY130 Verilog models.
6. Inspect both waveforms and compare their functional behavior.

**Functional GLS vs Timing-Aware GLS**

The experiments in this workshop focus on functional verification of the synthesized netlist. Timing-aware GLS additionally uses SDF files to annotate cell and interconnect delays, which is not covered here.

## 2. Experiment 1 – Ternary Operator MUX

A 2:1 multiplexer was used as the starting point to understand the complete RTL-to-GLS process.

### 2.1 MUX Logic

The selection is described using Verilog's conditional operator:

```verilog
assign y = sel ? i1 : i0;
```

The output is determined by the select input:
- `sel = 0` selects `i0`.
- `sel = 1` selects `i1`.

### 2.2 RTL Simulation

The design was first compiled and simulated independently.

```bash
iverilog ternary_operator_mux.v tb_ternary_operator_mux.v
./a.out
gtkwave tb_ternary_operator_mux.vcd
```

### 2.3 Technology Mapping with Yosys

The design was synthesized against the SKY130 HD typical-corner library.

```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog ternary_operator_mux.v
synth -top ternary_operator_mux
dfflibmap -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
write_verilog -noattr ternary_operator_mux_net.v
```

The output is a mapped Verilog netlist named `ternary_operator_mux_net.v`.

### 2.4 Running GLS

The synthesized netlist was compiled together with the SKY130 cell models and the original testbench.

```bash
iverilog ../my_lib/verilog_model/primitives.v ../my_lib/verilog_model/sky130_fd_sc_hd.v ternary_operator_mux_net.v tb_ternary_operator_mux.v
./a.out
gtkwave tb_ternary_operator_mux.vcd
```

### 2.5 Results and Waveform Analysis

**RTL waveform and gate-level verification**

![Ternary MUX simulation waveform](Screenshots/ternary_wave.png)

**Yosys synthesis result**

![Ternary MUX synthesized logic](Screenshots/synth_ternary.png)

**What the results show:**

- The RTL waveform confirms the expected input-selection behavior.
- The gate-level waveform exhibits the same logical output.
- The Yosys result illustrates the logic generated during technology mapping.

**Result:** The MUX functionality remains consistent after synthesis.

## 3. Experiment 2 – Incomplete Sensitivity List

The next experiment investigates how an incorrectly specified sensitivity list can affect simulation results.

### 3.1 Problematic RTL Description

Consider a combinational MUX described as follows:

```verilog
always @(sel)
begin
    if (sel)
        d = b;
    else
        d = a;
end
```

Only `sel` triggers execution of this procedural block. Consequently, a change in either data input will not cause the simulator to reevaluate the output unless `sel` also changes.

This can leave the simulated output holding an outdated value.

### 3.2 Corrected RTL Description

For combinational logic, the block should respond to every signal used in its expressions.

```verilog
always @(*)
begin
    if (sel)
        d = b;
    else
        d = a;
end
```

Using `always @(*)` automatically includes the signals read inside the block in its inferred sensitivity list.

### 3.3 RTL and GLS Comparison

**RTL simulation waveform**

![Incomplete sensitivity list RTL waveform](Screenshots/bad_mux_wave.png)

**Gate-level simulation waveform**

![Incomplete sensitivity list GLS waveform](Screenshots/bad_mux_gls.png)

**What the results show:**

- In RTL simulation, changes in `a` or `b` do not independently activate the incomplete sensitivity-list block.
- In the synthesized implementation, the MUX responds to its data and select inputs.
- The difference exposes an issue that may not be apparent from synthesis alone.

**Result:** The experiment demonstrates why complete combinational sensitivity lists are essential for reliable RTL simulation.

## 4. Experiment 3 – Effect of Blocking Assignments

Blocking assignments execute immediately within a procedural block. Therefore, the value assigned to one variable can affect the evaluation of subsequent statements in the same block.

### 4.1 Assignment Order in Combinational Logic

Consider the following implementation:

```verilog
always @(*)
begin
    d = x & c;
    x = a | b;
end
```

Here, `d` is calculated before `x` receives its new value. Hence, `d` uses the previously available value of `x`.

Changing the statement order produces a different simulation result:

```verilog
always @(*)
begin
    x = a | b;
    d = x & c;
end
```

Now, `d` uses the updated value of `x`.

The intended combinational relationship is:

\[
d = (a \;|\; b) \;\&\; c
\]

This experiment highlights the importance of understanding procedural execution when describing combinational circuits.

### 4.2 Comparing RTL and Gate-Level Results

**RTL simulation**

![Blocking assignment RTL waveform](Screenshots/blocking_rtl.png)

**Gate-level simulation**

![Blocking assignment GLS waveform](Screenshots/blocking_gls.png)

**What the results show:**

- The RTL simulation reflects the execution order of the blocking statements.
- The gate-level implementation reflects the logic structure produced by synthesis.
- Comparing both results helps identify the effects of the coding style on simulation behavior.

**Result:** Blocking assignments require careful ordering in combinational procedural logic.

## 5. Blocking vs Non-Blocking in Sequential Circuits

The final concept examines how assignment types affect register behavior at a clock edge.

### 5.1 Blocking Assignment (`=`)

Consider a two-stage register example:

```verilog
always @(posedge clk)
begin
    q  = q0;
    q0 = d;
end
```

Because each assignment takes effect immediately:

1. `q` receives the current value of `q0`.
2. `q0` receives the value of `d`.

Reversing the statements changes the procedural behavior:

```verilog
always @(posedge clk)
begin
    q0 = d;
    q  = q0;
end
```

Now both `q0` and `q` receive the input value `d` during the same procedural execution.

### 5.2 Non-Blocking Assignment (`<=`)

For sequential circuits, non-blocking assignments are the preferred coding style.

```verilog
always @(posedge clk)
begin
    q  <= q0;
    q0 <= d;
end
```

At the active clock edge, both right-hand sides are evaluated using the values that existed before the scheduled updates.

The resulting register behavior is:

- `q` captures the previous value of `q0`.
- `q0` captures the current value of `d`.
- Both registers update after the procedural evaluations.

This accurately describes the intended two-stage register transfer and avoids dependence on statement ordering.

## 6. Key Takeaways

- Explored the complete functional GLS process using Icarus Verilog and Yosys.
- Verified a synthesized 2:1 MUX using SKY130 standard-cell models.
- Investigated the effect of incomplete sensitivity lists on RTL simulation.
- Examined how blocking assignment order changes procedural execution.
- Compared blocking and non-blocking assignments in sequential logic.
- Understood the importance of using appropriate Verilog coding styles to maintain consistency between RTL simulation and synthesized hardware.
- Distinguished functional GLS from timing-aware GLS using SDF annotation.

## 7. Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Icarus Verilog | RTL and gate-level compilation and simulation |
| Yosys | Logic synthesis and technology mapping |
| GTKWave | Waveform inspection |
| SKY130 HD Library | Standard-cell definitions and simulation models |

---

**Workshop:** RTL Design and Synthesis Workshop Using SKY130  
**Day 4:** Gate-Level Simulation, Blocking vs Non-Blocking Assignments and Synthesis-Simulation Mismatch
