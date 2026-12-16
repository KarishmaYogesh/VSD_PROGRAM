# Day 3: Digital Logic Design Using TL-Verilog and Makerchip

## Objective

Day 3 of the RISC-V Based MYTH workshop focuses on digital hardware design using **Transaction-Level Verilog (TL-Verilog)** and the browser-based **Makerchip IDE**.

The session moves from the software and instruction-set concepts covered in the previous days towards the hardware implementation of digital systems. It introduces the design of combinational circuits, sequential circuits, pipelined logic, and validity-based processing.

TL-Verilog provides a high-level way to describe hardware behaviour. It allows designers to express functionality and pipeline timing in a structured manner without manually managing every flip-flop and pipeline register.

The major topics covered are:

- Combinational logic and Boolean operations.
- Arithmetic operations and multiplexer implementation.
- Sequential logic and state retention.
- Counter and Fibonacci sequence implementation.
- Pipeline stages and re-pipelining.
- Accumulator and sequential calculator design.
- Validity-based pipeline processing.
- Single-value memory operations.
- Hierarchical organization of digital designs.

## 1. Introduction to TL-Verilog and Makerchip

### 1.1 Introduction to TL-Verilog

Transaction-Level Verilog is a hardware description approach that simplifies the development of digital systems by allowing functionality and timing to be described separately.

In conventional RTL design, designers explicitly manage registers, combinational logic, and clock boundaries. TL-Verilog provides abstractions for describing these elements at a higher level.

Some important features include:

- **Signal-based design:** Signals represent inputs, outputs, and internal values.
- **Sequential behaviour:** Previous-cycle values can be accessed using the `>>1` operator.
- **Pipeline abstraction:** Pipeline stages can be described using stage markers.
- **Validity propagation:** Validity information can be associated with transactions.
- **Hierarchical design:** Larger circuits can be organized into smaller scopes.

### 1.2 Makerchip IDE

Makerchip is a browser-based development environment used to write, simulate, and inspect TL-Verilog designs.

The environment provides several useful areas:

| Component | Purpose |
|---|---|
| Code Editor | Write and modify TL-Verilog source code |
| Logic / Schematic Viewer | Inspect the generated hardware representation |
| Waveform Viewer | Observe signal values and timing behaviour |
| Simulation Controls | Run and inspect the design simulation |
| Error / Status Area | Identify syntax and design-related issues |

### 1.3 Working with Makerchip

The general workflow followed during the exercises is:

1. Open the Makerchip environment in a browser.
2. Create or open a TL-Verilog design.
3. Enter the required signal declarations and logic expressions.
4. Run the simulation.
5. Inspect the generated logic and waveform.
6. Modify the inputs or design expressions.
7. Run the simulation again to verify the expected behaviour.

Unlike a traditional command-line RTL flow, the exercises in this session are performed within the Makerchip environment.

## 2. Combinational Logic in TL-Verilog

Combinational logic is the starting point for digital circuit design. The output of a combinational circuit depends only on its present input values.

It does not retain previous values and does not require a clock to determine its output.

Examples include:

- Logic gates.
- Inverters.
- Multiplexers.
- Adders and subtractors.
- Arithmetic and Logic Units.

### 2.1 Boolean Operators

Boolean algebra is used to describe the logical operations performed by digital circuits. Each input and output represents a binary value, either 0 or 1.

The basic Boolean operators are:

| Operation | Symbol | Description |
|---|---|---|
| AND | `&` | Produces 1 only when both inputs are 1 |
| OR | `\|` | Produces 1 when at least one input is 1 |
| NOT | `!` | Produces the complement of an input |
| XOR | `^` | Produces 1 when the inputs are different |

**Truth table for basic logic gates:**

| A | B | AND | OR | XOR |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

The NOT operation has the following behaviour:

| A | NOT A |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

**Example TL-Verilog expressions:**

```verilog
$and_out = $a & $b;
$or_out  = $a | $b;
$not_out = !$a;
$xor_out = $a ^ $b;
```

For multi-bit signals, bitwise operators perform the corresponding operation on each bit.

For example, if:

```verilog
$a = 4'b1010;
$b = 4'b1100;
```

The bitwise AND operation produces:

```verilog
$and_out = 4'b1000;
```

**Boolean operator implementation in Makerchip:**

![Boolean Operators](Screenshots/00_boolean_operators.png)

### 2.2 Arithmetic Operations

Digital systems use arithmetic circuits to perform mathematical operations on binary values.

The basic arithmetic operations include:

- Addition.
- Subtraction.
- Multiplication.
- Division.

TL-Verilog supports arithmetic expressions using operators similar to those used in conventional programming languages.

| Operation | Operator | Example |
|---|---|---|
| Addition | `+` | `$sum = $a + $b;` |
| Subtraction | `-` | `$diff = $a - $b;` |
| Multiplication | `*` | `$product = $a * $b;` |
| Division | `/` | `$quotient = $a / $b;` |

**Example:**

```verilog
$sum      = $a + $b;
$diff     = $a - $b;
$product  = $a * $b;
$quotient = $a / $b;
```

The result width and signedness must be considered when designing arithmetic circuits. The width of an expression should be sufficient to represent the expected result.

For example, adding two unsigned 8-bit values may require 9 bits to preserve a possible carry-out.

**Arithmetic operations:**

![Arithmetic Operations](Screenshots/01_arithmetic.png)

### 2.3 Inverter Implementation

An inverter is one of the simplest combinational circuits. It accepts a single input and produces its logical complement.

The Boolean expression is:

\[
Y=\overline{A}
\]

The output is 1 when the input is 0, and the output is 0 when the input is 1.

**TL-Verilog example:**

```verilog
$in = 1'b0;
$out = !$in;
```

For a one-bit input, the expected output is:

| Input | Output |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

**Inverter implementation:**

![Inverter](Screenshots/02_inverter.png)

### 2.4 Ternary Operator and Multiplexer

A multiplexer is a combinational circuit that selects one input from multiple available inputs based on a select signal.

A 2:1 multiplexer has two data inputs, one select input, and one output.

Its output equation is:

\[
Y=S?B:A
\]

Where:

- `A` is the first input.
- `B` is the second input.
- `S` is the select signal.
- `Y` is the output.

**TL-Verilog example:**

```verilog
$out = $sel ? $b : $a;
```

The operation is:

| Select | Output |
|---:|---|
| 0 | A |
| 1 | B |

The ternary operator can also be used to describe multiple selection conditions by nesting conditional expressions.

**Example:**

```verilog
$out = $sel1 ? $a :
       $sel2 ? $b :
               $c;
```

This selects `$a` when `$sel1` is true, `$b` when `$sel1` is false and `$sel2` is true, and `$c` otherwise.

Multiplexers are widely used in datapaths, ALUs, register selection, and processor control logic.

**Ternary operator implementation:**

![Ternary Operator](Screenshots/03_ternary.png)

### 2.5 Arithmetic Logic Unit (ALU)

An Arithmetic Logic Unit is a major functional block in a processor. It performs arithmetic and logical operations on input operands.

An ALU generally receives:

- Two input operands.
- An operation-select signal.
- An output result.

A simple ALU can support addition, subtraction, AND, and OR operations.

**Illustrative TL-Verilog example:**

```verilog
$alu_out =
    ($op == 2'b00) ? ($a + $b) :
    ($op == 2'b01) ? ($a - $b) :
    ($op == 2'b10) ? ($a & $b) :
                     ($a | $b);
```

**Operation selection:**

| Operation Code | ALU Operation |
|---|---|
| `00` | Addition |
| `01` | Subtraction |
| `10` | Bitwise AND |
| `11` | Bitwise OR |

This example demonstrates how a selection signal can control which arithmetic or logical expression determines the output.

The ALU concept is especially important in processor design because the execution unit uses similar operations to process instructions.

**ALU implementation:**

![ALU](Screenshots/04_alu.png)

## 3. Sequential Logic

Sequential logic introduces the concept of memory or state into a digital circuit.

Unlike combinational logic, a sequential circuit can retain information from previous clock cycles. Its behaviour depends on the current inputs and the stored state.

Examples include:

- Counters.
- Registers.
- Shift registers.
- Accumulators.
- Finite State Machines.

### 3.1 Introduction to Sequential Logic

A sequential circuit uses storage elements to retain information between clock cycles.

A flip-flop is a basic storage element that captures data based on a clock event. In a conventional RTL design, flip-flops are often instantiated or inferred through clocked procedural blocks.

TL-Verilog provides a previous-cycle operator, `>>1`, to access the value of a signal from the preceding cycle.

This makes it easier to describe feedback-based sequential behaviour.

**Previous-cycle example:**

```verilog
$previous_value = >>1$current_value;
```

The expression retrieves the value of `$current_value` from the previous clock cycle.

### 3.2 Counter Implementation

A counter is a sequential circuit that changes its stored value over time. A basic up-counter increments its value once per clock cycle.

The counter is initialized using a reset condition and then updated using its previous value.

**TL-Verilog counter example:**

```verilog
$cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);
```

**Working:**

1. When reset is active, the counter is initialized to zero.
2. When reset is inactive, the previous counter value is retrieved.
3. One is added to the previous value.
4. The updated count is retained for the next cycle.

The counter can be used as a building block in timers, frequency dividers, event counters, and control circuits.

**Counter implementation:**

![Counter](Screenshots/06_counter.png)

### 3.3 Fibonacci Sequence Implementation

The Fibonacci sequence demonstrates how a sequential circuit can use previously stored values to generate new outputs.

The sequence is defined as:

\[
F(n)=F(n-1)+F(n-2)
\]

Starting values:

\[
F(0)=0,\qquad F(1)=1
\]

The resulting sequence is:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...
```

To generate the sequence in hardware, the circuit needs to retain the two previous values.

**Illustrative TL-Verilog logic:**

```verilog
$next_fib = $prev_fib1 + $prev_fib2;
```

Conceptually, the design performs the following operations:

1. Store the first Fibonacci value.
2. Store the second Fibonacci value.
3. Add the two stored values.
4. Update the stored values for the next cycle.
5. Repeat the operation to generate the next number.

This lab demonstrates how multiple previous values can be used in sequential computations.

**Fibonacci sequence implementation:**

![Fibonacci Sequence](Screenshots/05_fibonacci.png)

### 3.4 Sequential Calculator Lab

The sequential calculator extends the combinational calculator by introducing stored results.

In a combinational calculator, the output is determined only by the current inputs. In a sequential calculator, the previous result can be fed back into the next operation.

For example, the previous output can be accessed using:

```verilog
>>1$out
```

A conceptual accumulation operation can be represented as:

```verilog
$out = (>>1$out) + $input;
```

Here, the previous output is added to the new input value.

This makes it possible to perform multiple calculations over successive clock cycles without requiring the complete result to be supplied again as an external input.

The lab demonstrates the relationship between feedback, stored state, and arithmetic operations.

## 4. Pipelined Logic

Pipelining is a technique used to divide a large computation into smaller processing stages.

Instead of completing an entire operation within one clock cycle, the work is distributed across multiple stages. Each stage performs part of the computation, and intermediate results move through the pipeline.

This approach can improve the maximum operating frequency of a design by reducing the amount of logic performed within an individual stage.

### 4.1 Pipeline Blocks and Stages

TL-Verilog provides pipeline constructs that allow designers to describe the timing of a design more clearly.

A pipeline is introduced using:

```verilog
|pipe
```

Individual pipeline stages are identified using stage markers such as:

```verilog
@1
@2
@3
```

**Illustrative pipeline structure:**

```verilog
|pipe
  @1
    $stage1 = $a + $b;

  @2
    $stage2 = $stage1 * $c;

  @3
    $result = $stage2 - $d;
```

The example divides the computation into three stages:

| Stage | Operation |
|---|---|
| `@1` | Add the two input values |
| `@2` | Multiply the intermediate result |
| `@3` | Subtract the final operand |

TL-Verilog handles the required staging and alignment of signals across the pipeline.

A pipeline allows a new transaction to enter while earlier transactions are still being processed in later stages.

**Pipelining implementation:**

![Pipelining](Screenshots/07_pipelining.png)

### 4.2 Understanding Pipeline Latency and Throughput

Two important terms used in pipeline design are latency and throughput.

**Latency** is the number of clock cycles required for a transaction to travel from the beginning of the pipeline to the final output.

**Throughput** indicates how frequently the pipeline can produce completed results.

For example, consider a three-stage pipeline:

```text
Input → Stage 1 → Stage 2 → Stage 3 → Output
```

Once the pipeline is filled, different transactions can occupy different stages at the same time.

This allows the design to process multiple transactions concurrently.

### 4.3 Re-pipelining

Re-pipelining involves changing the distribution of operations across pipeline stages to achieve a different timing arrangement.

A long combinational operation may be divided into additional stages, or multiple operations may be reorganized to balance the work performed in each stage.

Important considerations include:

- Number of pipeline stages.
- Logic delay within each stage.
- Register overhead.
- Pipeline latency.
- Signal alignment between stages.

Re-pipelining is useful when a design needs to meet a particular timing requirement.

**Re-pipelining implementation:**

![Re-pipelining](Screenshots/08_repipelining.png)

### 4.4 Accumulator

An accumulator is a sequential circuit that stores a running total.

For every new input, the accumulator adds that value to the previously stored result.

The mathematical expression is:

\[
A_{new}=A_{previous}+X
\]

Where:

- \(A_{new}\) is the updated accumulated value.
- \(A_{previous}\) is the stored value.
- \(X\) is the current input.

**Illustrative TL-Verilog expression:**

```verilog
$accum = (>>1$accum) + $input;
```

A reset condition can be included to initialize the accumulator:

```verilog
$accum = $reset ? 0 : ((>>1$accum) + $input);
```

For example, if the input values are 5, 3, 2, and 4, the accumulated outputs are:

| Cycle | Input | Accumulated Output |
|---:|---:|---:|
| 1 | 5 | 5 |
| 2 | 3 | 8 |
| 3 | 2 | 10 |
| 4 | 4 | 14 |

This demonstrates how sequential logic retains the previous result and updates it using new data.

**Accumulator implementation:**

![Accumulator](Screenshots/09_accumulator.png)

## 5. Validity in TL-Verilog

Validity is an important feature of TL-Verilog that indicates whether a transaction or signal value is meaningful during a particular pipeline cycle.

In a pipelined design, not every clock cycle necessarily contains useful data. Some cycles may be empty or may contain values that should not be treated as valid transactions.

Validity allows the design to distinguish meaningful data from invalid or unused cycles.

### 5.1 Introduction to Validity

The validity indicator is represented using:

```verilog
?$valid
```

A validity-qualified scope can be used to associate logic with valid transactions.

**Illustrative structure:**

```verilog
|pipe
  ?$valid
    @1
      $data1 = $a + $b;

    @2
      $data2 = $data1 * $c;
```

The validity information is associated with the pipeline processing, allowing downstream logic to identify whether the corresponding data is meaningful.

### 5.2 Advantages of Validity

Validity provides several benefits in pipeline-based hardware designs.

**Transaction tracking**

It identifies which pipeline cycles contain useful data.

**Simplified control**

It reduces the need to manage separate validity signals for every individual piece of data.

**Waveform debugging**

It helps identify active and inactive transactions during simulation. Invalid cycles can be distinguished from valid processing cycles.

**Power optimization**

Validity information can support power-saving approaches, including clock-gating techniques where supported by the design flow.

### 5.3 Validity and Valid-When Condition Lab

This lab introduces conditions that determine when a transaction should be considered valid.

A valid-when condition associates a transaction with a particular condition. The computation is meaningful only when the required condition is satisfied.

A conceptual example is:

```verilog
?$valid
  $result = $a + $b;
```

The purpose is to associate the calculation with valid data rather than treating every cycle as a meaningful transaction.

This is especially useful in pipelines where data may enter only under certain conditions.

### 5.4 Total Distance Calculation Lab

This exercise applies validity and pipeline concepts to a mathematical distance calculation.

The Euclidean distance between two perpendicular components is calculated using:

\[
d=\sqrt{a^2+b^2}
\]

The computation can be divided into smaller operations:

1. Receive the input values.
2. Calculate the square of the first value.
3. Calculate the square of the second value.
4. Add the squared values.
5. Calculate the square root of the sum.

**Mathematical expressions:**

\[
x=a\times a
\]

\[
y=b\times b
\]

\[
s=x+y
\]

\[
d=\sqrt{s}
\]

Validity is used to identify when new coordinate values are available for processing.

This lab demonstrates how a multi-step calculation can be organized across pipeline stages while tracking the validity of its input data.

### 5.5 Two-Cycle Calculator with Validity

This lab modifies the sequential calculator to operate across two clock cycles using validity conditions.

The calculator uses valid transactions to determine when an operation should be processed and when its result should be updated.

The design combines three important concepts:

- Sequential state retention.
- Multi-cycle processing.
- Validity-based transaction control.

The two-cycle structure demonstrates that a calculation can be distributed across clock cycles while maintaining the correct relationship between input data and output results.

**Two-cycle calculator implementation:**

![Two-Cycle Calculator](Screenshots/10_cycle_cal.png)

### 5.6 Single-Value Memory Calculator Lab

The single-value memory lab introduces a storage element into the calculator.

The memory element is represented by a signal such as `$mem`. It can retain one value so that the value can be used in a later calculation.

Two important operations are introduced:

**Memorize**

Stores the current value for later use.

**Recall**

Retrieves the previously stored value.

The conceptual operations are:

```verilog
// Memorize the current value
$mem = $current_value;

// Recall the stored value
$recalled_value = $mem;
```

The actual memory update and recall conditions depend on the lab's control and validity logic.

This exercise demonstrates how storage can be integrated into a sequential calculator and how a previously stored value can participate in a new operation.

## 6. Wrap-up and Hierarchy Concept

### 6.1 Day 3 Wrap-up

The Day 3 exercises introduce the major building blocks used in digital hardware design.

The progression begins with simple combinational operations and gradually moves towards sequential and pipeline-based architectures.

| Topic | Main Concept |
|---|---|
| Boolean Logic | Basic digital logic operations |
| Arithmetic Logic | Mathematical operations on binary data |
| Multiplexer | Conditional data selection |
| Sequential Logic | State retention across clock cycles |
| Counter | Clock-based value updates |
| Fibonacci | Sequential computation using previous values |
| Pipelining | Dividing computations into stages |
| Re-pipelining | Changing the distribution of logic across stages |
| Accumulator | Maintaining a running total |
| Validity | Identifying meaningful transactions |
| Single-Value Memory | Storing and recalling a value |
| Hierarchy | Organizing complex designs into smaller scopes |

### 6.2 Bonus: Introduction to Hierarchy Concept

Hierarchy is used to organize complex hardware designs into smaller and more manageable sections.

A flat design contains all the signals and logic within a single level. As the design becomes larger, this approach can make the implementation difficult to understand and maintain.

Hierarchical design divides the system into separate functional blocks or scopes.

For example, a design can be organized using scopes such as:

```text
/top
    /control
    /datapath
    /registers
    /alu
```

Each section represents a logical part of the overall design.

Hierarchy provides several advantages:

- Improves code organization.
- Makes complex designs easier to understand.
- Supports reuse of functional blocks.
- Helps isolate individual design sections.
- Makes debugging and maintenance easier.

The concept is particularly important in processor design, where separate units such as the ALU, register file, control unit, and datapath must work together.

## 7. Makerchip Simulation and Debugging Workflow

The exercises in Day 3 use Makerchip to develop and inspect the behaviour of digital circuits.

A typical workflow for each lab is:

**Step 1 – Write the design**

Enter the TL-Verilog expressions and define the required input and output signals.

**Step 2 – Check the design**

Inspect the editor for syntax errors or missing declarations.

**Step 3 – Run the simulation**

Execute the design using Makerchip's simulation controls.

**Step 4 – Inspect the logic**

Use the schematic or logic view to understand the hardware generated from the TL-Verilog description.

**Step 5 – Examine the waveform**

Observe how signal values change across simulation cycles.

**Step 6 – Verify the behaviour**

Compare the simulated outputs with the expected results for the given inputs.

### 7.1 Signals to Observe During Simulation

| Design | Signals to Observe |
|---|---|
| Boolean Logic | Inputs and gate outputs |
| Arithmetic Circuit | Operands and arithmetic result |
| Multiplexer | Select signal and output |
| ALU | Operation code, operands, result |
| Counter | Reset and count value |
| Fibonacci | Previous values and generated output |
| Pipeline | Signals at each pipeline stage |
| Accumulator | Input and accumulated result |
| Validity | Validity indicator and data |
| Calculator | Input, operation, stored result |
| Memory Calculator | Memorize, recall, and memory value |

## 8. Learning Outcomes

After completing Day 3, the following concepts were studied and explored:

1. Understanding the fundamentals of digital logic design.
2. Using Boolean operators to implement combinational circuits.
3. Describing arithmetic operations using TL-Verilog.
4. Understanding the operation of multiplexers and ternary expressions.
5. Exploring the structure and purpose of an ALU.
6. Understanding sequential circuits and clock-cycle-based state updates.
7. Using the previous-cycle operator `>>1` to access stored values.
8. Implementing counter and Fibonacci sequence logic.
9. Understanding pipeline blocks and stage markers.
10. Exploring latency, throughput, and re-pipelining.
11. Implementing accumulator-based sequential operations.
12. Understanding validity-based transaction processing.
13. Exploring multi-cycle calculator and memory operations.
14. Understanding the importance of hierarchy in complex digital systems.
15. Using Makerchip to simulate and inspect hardware behaviour.

## 9. Tools and Technologies

| Tool / Technology | Application |
|---|---|
| TL-Verilog | Describing digital hardware functionality |
| Makerchip IDE | Writing and simulating TL-Verilog designs |
| Logic / Schematic Viewer | Inspecting the generated hardware structure |
| Waveform Viewer | Analysing signal behaviour over time |
| Pipeline Constructs | Organizing logic into stages |
| Validity | Tracking meaningful pipeline transactions |

## Conclusion

Day 3 provided practical exposure to digital logic design using TL-Verilog and Makerchip. The exercises progressed from basic Boolean operations and arithmetic circuits to sequential logic, pipelining, validity-based processing, and memory operations.

The session demonstrated how individual logic operations can be combined into larger functional blocks and how state and pipeline stages influence hardware behaviour.

These concepts form an important foundation for understanding processor datapaths and the internal hardware organization required for the RISC-V core design activities in the upcoming sessions.
