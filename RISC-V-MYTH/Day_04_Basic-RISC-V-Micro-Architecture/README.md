# Day 4: Basic RISC-V CPU Microarchitecture

## Overview

Day 4 of the RISC-V MYTH workshop focuses on understanding the internal working of a basic RISC-V processor. The exercises introduce the processor's microarchitecture and gradually build the important components required to fetch, decode, and execute instructions.

The implementation is explored using **TL-Verilog and Makerchip**, covering the program counter, instruction memory, instruction decoding, register-file access, ALU operations, branch evaluation, and next-PC generation.

## Objectives

- Understand the basic structure of a single-cycle RISC-V processor.
- Explore the instruction fetch process using the program counter.
- Identify RISC-V instruction formats and decode their fields.
- Generate immediate values from instruction bits.
- Understand register-file read and write operations.
- Implement basic arithmetic and logical operations.
- Evaluate branch conditions and calculate branch target addresses.
- Observe processor operation using Makerchip visualization and simulation waveforms.

---

## 1. Introduction to Simple RISC-V Microarchitecture

### 1.1 Single-Cycle RISC-V Processor

A single-cycle processor performs the essential stages of an instruction during one clock cycle. The processor fetches an instruction, decodes it, reads the required operands, performs the operation, and updates the destination register or program counter.

The main components include:

| Component | Function |
|---|---|
| Program Counter (PC) | Holds the address of the instruction to be fetched. |
| Instruction Memory | Supplies the instruction corresponding to the PC address. |
| Instruction Decoder | Identifies the instruction and extracts its fields. |
| Register File | Stores processor registers and provides source operands. |
| ALU | Performs arithmetic and logical operations. |
| Branch Logic | Determines whether a branch condition is satisfied. |
| Next-PC Logic | Selects the next instruction address. |

### Processor Block Diagram

The following diagram illustrates the main blocks and their connections in the RISC-V processor.

![RISC-V processor block diagram](Screenshots/00_risc-v_block.png)

### 1.2 Starting-Point Code for RISC-V Labs

The workshop provides a processor shell that acts as the starting point for the implementation exercises. The shell connects the TL-Verilog design with the RISC-V support library and Makerchip environment.

The design uses the processor pipeline scope:

```tlv
|cpu
    @0
        // Processor logic begins here

    @1
        // Instruction decode and execution logic
```

The `|cpu` scope groups the processor logic, while `@0` and `@1` identify the stages in which the signals are computed.

The RISC-V support library provides reusable macros for common processor components.

```tlv
m4+imem(@1)
m4+rf(@1, @1)
m4+dmem(@4)
m4+cpu_viz(@4)
```

| Macro | Purpose |
|---|---|
| `m4+imem(@1)` | Instantiates instruction memory. |
| `m4+rf(@1, @1)` | Instantiates the register file. |
| `m4+dmem(@4)` | Instantiates data memory. |
| `m4+cpu_viz(@4)` | Enables processor visualization. |

These macros are part of the workshop support library. They are not Linux terminal commands.

---

## 2. Instruction Fetch and Decode

### 2.1 Program Counter (PC)

The program counter stores the address of the current instruction. For a basic sequential instruction flow, the next instruction address is obtained by adding four to the current PC because each standard RISC-V instruction occupies 32 bits.

The reset operation initializes the PC to zero.

**TL-Verilog code:**

```tlv
@0
    $reset = *reset;
    $pc[31:0] = >>1$reset ? 32'b0 : >>1$pc + 32'd4;

    $imem_rd_en = !$reset;
    $imem_rd_addr[3-1:0] = $pc[3+1:2];
```

Here:

- `$reset` receives the reset input.
- `>>1$reset` refers to the previous cycle's reset value.
- `>>1$pc` refers to the previous cycle's program counter.
- `$imem_rd_en` enables instruction-memory reads.
- `$imem_rd_addr` selects the instruction-memory address.

### Instruction Fetch

![Program counter and instruction fetch](Screenshots/01_pc_fetch.png)

### 2.2 RISC-V Instruction Types

RISC-V instructions are classified into different formats depending on the operation and the arrangement of their instruction fields.

The RV32I base instruction set uses six main instruction formats:

| Format | Main purpose | Important fields |
|---|---|---|
| R-Type | Register-to-register operations | `rd`, `rs1`, `rs2`, `funct3`, `funct7` |
| I-Type | Immediate and load operations | `rd`, `rs1`, immediate |
| S-Type | Store operations | `rs1`, `rs2`, immediate |
| B-Type | Conditional branch operations | `rs1`, `rs2`, branch immediate |
| U-Type | Upper immediate operations | `rd`, upper immediate |
| J-Type | Jump operations | `rd`, jump immediate |

### Instruction Type Identification

The instruction format is identified using bits `[6:2]` of the instruction. The following TL-Verilog logic generates a separate signal for each instruction type.

**TL-Verilog code:**

```tlv
// I-type instructions
$is_i_instr = $instr[6:2] ==? 5'b0000x ||
              $instr[6:2] ==? 5'b001x0 ||
              $instr[6:2] ==? 5'b0010x ||
              $instr[6:2] ==? 5'b11001 ||
              $instr[6:2] ==? 5'b11100;

// R-type instructions
$is_r_instr = $instr[6:2] ==? 5'b01011 ||
              $instr[6:2] ==? 5'b01100 ||
              $instr[6:2] ==? 5'b01110 ||
              $instr[6:2] ==? 5'b10100;

// S-type instructions
$is_s_instr = $instr[6:2] ==? 5'b0100x;

// B-type instructions
$is_b_instr = $instr[6:2] ==? 5'b11000;

// U-type instructions
$is_u_instr = $instr[6:2] ==? 5'b00101 ||
              $instr[6:2] ==? 5'b01101;

// J-type instructions
$is_j_instr = $instr[6:2] ==? 5'b11011;
```

The `==?` operator performs pattern matching and allows `x` to represent a don't-care bit.

The resulting signals indicate which instruction format is being processed.

![RISC-V instruction types](Screenshots/02_instruction_types.png)

### 2.3 Immediate Generation

Immediate values are embedded in the instruction itself. Their bit positions differ depending on the instruction format.

The processor extracts the immediate fields and prepares them for use by the execution logic.

**TL-Verilog code from the exercise:**

```tlv
$imm[31:0] =
    $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]} :
    $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]} :
    $is_b_instr ? {{20{$instr[31]}}, $instr[7],
                   $instr[30:25], $instr[11:8], 1'b0} :
    $is_u_instr ? {$instr[31:12], 12'b0} :
    $is_j_instr ? {{12{$instr[31]}}, $instr[19:12],
                   $instr[20], $instr[30:21], 1'b0} :
                  32'b0;
```

The immediate selection depends on the decoded instruction type.

- I-Type: Uses the immediate field from bits `[31:20]`.
- S-Type: Combines bits `[31:25]` and `[11:7]`.
- B-Type: Rearranges instruction bits to form a branch offset.
- U-Type: Places the upper immediate in bits `[31:12]`.
- J-Type: Rearranges the instruction bits to form a jump offset.

![Immediate decoding](Screenshots/03_immediate_decode.png)

### 2.4 Instruction Field Extraction

After fetching the instruction, the processor separates its individual fields. These fields are required for instruction decoding, register selection, and execution.

**TL-Verilog code:**

```tlv
// Opcode
$opcode[6:0] = $instr[6:0];

// Destination register
$rd[4:0] = $instr[11:7];

// Function 3
$funct3[2:0] = $instr[14:12];

// Source register 1
$rs1[4:0] = $instr[19:15];

// Source register 2
$rs2[4:0] = $instr[24:20];

// Function 7
$funct7[6:0] = $instr[31:25];

// Immediate fields
$imm_i[11:0] = $instr[31:20];

$imm_s[11:0] = {$instr[31:25], $instr[11:7]};

$imm_b[12:0] = {$instr[31], $instr[7],
                $instr[30:25], $instr[11:8], 1'b0};

$imm_u[31:0] = {$instr[31:12], 12'b0};

$imm_j[20:0] = {$instr[31], $instr[19:12],
                $instr[20], $instr[30:21], 1'b0};
```

The extracted fields are used by the register file, ALU, and control logic.

![Instruction field extraction](Screenshots/04_instruction_field.png)

### 2.5 Instruction Decoding

Instruction decoding determines the exact operation to be performed. The opcode and function fields are combined to identify individual instructions.

The workshop code creates a combined decode signal using the relevant instruction bits.

**TL-Verilog code:**

```tlv
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

// Branch instructions
$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;

// Immediate arithmetic
$is_addi = $dec_bits ==? 11'bx_000_0010011;

// Register arithmetic
$is_add = $dec_bits ==? 11'b0_000_0110011;
```

For example:

- `BEQ` branches when the two source registers are equal.
- `BNE` branches when the two source registers are not equal.
- `BLT` performs a signed less-than comparison.
- `BGE` performs a signed greater-than-or-equal comparison.
- `BLTU` performs an unsigned less-than comparison.
- `BGEU` performs an unsigned greater-than-or-equal comparison.
- `ADDI` adds an immediate value to a source register.
- `ADD` adds the values from two source registers.

![Instruction decoding](Screenshots/05_instruction_decoding.png)

---

## 3. RISC-V Control Logic

### 3.1 Register File Read

The register file contains the processor's general-purpose registers. During instruction execution, the source register indices are used to select the required operands.

The register-file read logic uses the source register fields extracted from the instruction.

**TL-Verilog code:**

```tlv
// Register File Read Enable - Port 1
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;

// Register File Read Enable - Port 2
$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

// Register Read Data
$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

The two read ports provide the values of the source registers.

![Register field read](Screenshots/06_register_field_read.png)

### 3.2 ALU Operations: ADD and ADDI

The Arithmetic Logic Unit performs the operation specified by the decoded instruction.

For the `ADD` instruction, both operands come from the register file. For `ADDI`, the second operand is selected from the immediate field.

**TL-Verilog code:**

```tlv
// ALU Input Selection
$src1[31:0] = $src1_value;
$src2[31:0] = $is_addi ? $imm_i : $src2_value;

// ALU Result
$result[31:0] =
    ($is_add || $is_addi) ? ($src1 + $src2) :
    ($is_sub)             ? ($src1 - $src2) :
    ($is_and)             ? ($src1 & $src2) :
    ($is_or)              ? ($src1 | $src2) :
    ($is_xor)             ? ($src1 ^ $src2) :
    ($is_sll)             ? ($src1 << $src2[4:0]) :
    ($is_srl)             ? ($src1 >> $src2[4:0]) :
    ($is_sra)             ? ($src1 >>> $src2[4:0]) :
                            32'b0;
```

The first two operations, `ADD` and `ADDI`, are selected by the decode signals shown above. The additional ALU operations require their corresponding decode signals to be implemented.

![ALU operations](Screenshots/07_alu.png)

### 3.3 Register File Write

After the ALU produces the result, the processor writes the result into the destination register when the instruction requires a register write.

Register `x0` is excluded from writes because it is hardwired to zero in RISC-V.

**TL-Verilog code:**

```tlv
// Register File Write Enable
$rf_wr_en = $rd_valid && ($rd != 5'b0);

// Destination Register Index
$rf_wr_index[4:0] = $rd;

// Register File Write Data
$rf_wr_data[31:0] = $result;
```

The write-enable signal controls whether the destination register is updated.

### 3.4 Arrays and Register File Details

The register file can be understood as an array of registers. The source indices select the required entries, while the destination index identifies the entry to be updated.

Important concepts:

- Source register 1 provides the first operand.
- Source register 2 provides the second operand.
- The destination register receives the result.
- Read-enable signals control register-file read access.
- Write-enable controls register-file updates.
- Register `x0` always returns zero.

### 3.5 Branch Instructions

Branch instructions change the normal sequential execution flow when a specified condition is satisfied.

The processor evaluates the branch condition using the values read from the source registers.

**TL-Verilog code:**

```tlv
$taken_br =
    $is_beq  ? ($src1_value == $src2_value) :
    $is_bne  ? ($src1_value != $src2_value) :
    $is_blt  ? (($src1_value < $src2_value) ^
                ($src1_value[31] != $src2_value[31])) :
    $is_bge  ? (($src1_value >= $src2_value) ^
                ($src1_value[31] != $src2_value[31])) :
    $is_bltu ? ($src1_value < $src2_value) :
    $is_bgeu ? ($src1_value >= $src2_value) :
               1'b0;
```

The branch decision is selected according to the decoded branch instruction.

![Branch condition evaluation](Screenshots/08_branch_condition.png)

### 3.6 Branch Target Address and Next PC

When a branch instruction is executed, the processor calculates the branch target address by adding the branch immediate to the current PC.

The next-PC logic selects either the branch target or the next sequential instruction address.

**TL-Verilog code:**

```tlv
// Branch Target Address
$br_tgt_pc[31:0] = $pc + $imm_b;

// Branch Taken
$br_taken = $is_b_instr && $taken_br;

// Next PC Selection
$next_pc[31:0] = $br_taken ? $br_tgt_pc : ($pc + 32'd4);
```

The `$next_pc` signal represents the address selected by the branch logic. It must be connected to the PC update path for branch instructions to affect instruction fetching.

---

## 4. Simple Testbench and Processor Verification

### 4.1 Sum of 1 to 9 Program

The workshop uses a simple addition program to exercise the processor's instruction execution.

The program calculates the sum of the numbers from 1 through 9.

The register usage described in the source program is:

| Register | Purpose |
|---|---|
| `r10 (a0)` | Input and final output |
| `r12 (a2)` | Stores the count value 10 |
| `r13 (a3)` | Intermediate counter |
| `r14 (a4)` | Accumulated sum |

The program uses the following instruction sequence:

| Instruction | Operation |
|---|---|
| `ADD r10, r0, r0` | Initializes the input/output register to zero. |
| `ADD r14, r10, r0` | Initializes the sum register. |
| `ADDI r12, r10, 10` | Loads the loop limit. |
| `ADD r13, r10, r0` | Initializes the intermediate counter. |
| `ADD r14, r13, r14` | Adds the current counter value to the sum. |
| `ADDI r13, r13, 1` | Increments the counter. |
| `BLT r13, r12, offset` | Repeats the loop while the counter is less than the limit. |
| `ADD r10, r14, r0` | Copies the final sum to the output register. |

The expected mathematical result is:

\[
1+2+3+4+5+6+7+8+9=45
\]

### 4.2 Simulation and Testbench Status

The design uses the simulation cycle counter to provide a basic completion indication.

```tlv
// Assert these to end simulation
// before the Makerchip cycle limit.

*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

This is a cycle-threshold completion flag. It does not independently verify that the final register contains the expected value of 45. Functional verification requires checking the result register and asserting the expected value.

### 4.3 Final Processor Diagram

The final processor view brings together the instruction-fetch path, instruction decoding, register-file access, ALU, and control logic.

![Final RISC-V processor diagram](Screenshots/09_final_diagram.png)

### 4.4 Simulation Waveform

The waveform helps observe the changes in processor signals during execution. Important signals to inspect include:

- Program counter.
- Instruction memory address and data.
- Decoded instruction fields.
- Source register values.
- ALU result.
- Branch decision.
- Next program counter.
- Register-file write enable and destination data.

![Final simulation waveform](Screenshots/10_final_waveform.png)

---

## 5. Simulation and Debugging Workflow

The exercises are performed using the Makerchip environment and the RISC-V support library.

A typical workflow is:

1. Open the relevant RISC-V MYTH lab in Makerchip.
2. Load the provided starting-point code.
3. Add or modify the TL-Verilog logic for the current exercise.
4. Run the simulation.
5. Inspect the generated processor visualization.
6. Open the waveform and observe the relevant signals.
7. Check instruction decoding, operand values, ALU results, and control decisions.
8. Debug any incorrect signal values or unexpected execution behavior.

### Important Signals to Observe

| Signal | What to check |
|---|---|
| `$pc` | Current instruction address |
| `$instr` | Fetched instruction |
| `$opcode` | Instruction opcode |
| `$rs1`, `$rs2` | Source register indices |
| `$rd` | Destination register index |
| `$imm` | Decoded immediate |
| `$src1_value`, `$src2_value` | Register operands |
| `$result` | ALU output |
| `$taken_br` | Evaluated branch condition |
| `$br_tgt_pc` | Calculated branch target |
| `$next_pc` | Selected next instruction address |

---

## 6. Key Learning Outcomes

After completing the Day 4 exercises, the following concepts are covered:

- Basic organization of a single-cycle RISC-V processor.
- Program counter operation and instruction fetching.
- RISC-V instruction formats and instruction-field extraction.
- Immediate decoding for different instruction formats.
- Opcode and function-field-based instruction decoding.
- Register-file read and write operations.
- ALU operand selection and arithmetic operations.
- Conditional branch evaluation.
- Branch target and next-PC generation.
- Processor visualization and waveform-based debugging.

## Tools and Technologies

- **TL-Verilog:** Processor logic description.
- **Makerchip:** Online design, simulation, and visualization environment.
- **RISC-V MYTH Workshop Library:** Reusable processor support macros.
- **Waveform Viewer:** Signal-level simulation analysis.

## Conclusion

Day 4 builds on the earlier RISC-V and TL-Verilog concepts by introducing the internal structure of a basic processor. The exercises connect instruction fetching, decoding, register access, ALU execution, and branch control into a processor datapath.

The implementation provides a foundation for understanding how RISC-V instructions are processed and how individual hardware blocks work together during execution.
