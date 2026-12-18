# Day 5: Pipelined RISC-V Microarchitecture

## Objective

The objective of Day 5 is to develop a pipelined RISC-V CPU using TL-Verilog. The workshop begins with understanding the challenges that occur when instructions are processed through multiple pipeline stages and gradually extends the processor to handle data dependencies, branch operations, memory access, and jump instructions.

The implementation is developed in three major sections: pipelining the CPU, solving pipeline hazards, and completing the processor with load/store and jump functionality.

## Topics Covered

- RV-D5SK1 – Pipelining the CPU
- RV-D5SK2 – Solutions to Pipeline Hazards
- RV-D5SK3 – Load/Store and Complete RISC-V CPU

---

## 1. RV-D5SK1 – Pipelining the CPU

This section introduces the basic concept of pipelining and explains how processor operations can be distributed across different stages. It also explores the problems that arise when instructions depend on the results of earlier instructions.

### 1.1 Introduction to Control Flow Hazard and RAW Hazard

When multiple instructions are processed in a pipelined processor, certain dependencies can affect the correct flow of execution.

Two important hazards are introduced:

**Control Flow Hazard**

A control flow hazard occurs when the processor encounters a branch instruction and the next instruction address depends on the branch decision. Until the decision is available, the processor may not know which instruction should execute next.

**Read After Write (RAW) Hazard**

A RAW hazard occurs when an instruction tries to read a register before an earlier instruction has completed writing its result into that register. This creates a data dependency between instructions.

Understanding these hazards is important before modifying the processor to support pipelined execution.

### 1.2 Lab: Create a 3-Cycle Valid Signal

In this exercise, a three-cycle valid signal is created to identify whether the instruction being processed in the pipeline is valid.

The valid signal helps distinguish useful instruction execution from invalid pipeline cycles. This becomes important when instructions are delayed or when the processor needs to handle changes in the instruction flow.

### 1.3 Lab: Code 3-Cycle RISC-V to Take Care of Invalid Cycles

The three-cycle RISC-V processor is modified to handle invalid cycles using the valid signal.

The processor must ensure that invalid instructions do not produce unwanted register updates or affect the execution flow. The valid signal is therefore incorporated into the processor logic to control the operations performed during each cycle.

### 1.4 Lab: Modify 3-Cycle RISC-V to Distribute Logic

The next step is to distribute the processor logic across different pipeline stages.

Instead of keeping the instruction processing logic together, the operations are separated so that different stages handle their respective tasks. This forms the foundation of the pipelined processor architecture.

**Code reference:**

```tlv
// Instruction memory
m4+imem(@1)

// Register file
m4+rf(@2, @3)
```

These module integrations are used as part of the processor implementation.

---

## 2. RV-D5SK2 – Solutions to Pipeline Hazards

After introducing the pipelined structure, this section focuses on handling the hazards that can occur during instruction execution. The processor is further modified to manage data dependencies, branch operations, instruction decoding, and ALU functionality.

### 2.1 Lab: Register File Bypass to Address RAW Hazard

A data dependency occurs when an instruction needs a result produced by an earlier instruction. In a pipeline, that result may not yet be available in the register file when the next instruction attempts to read it.

Register-file bypassing is introduced to address this problem. Instead of always waiting for the result to be written back into the register file, the required result can be made available directly to the dependent instruction through the bypass path.

This helps maintain the correct data flow between instructions.

### 2.2 Lab: Branches to Correct the Branch Target Path

Branch instructions change the normal sequential flow of instruction execution.

In this exercise, the branch target path is modified so that the processor can select the correct next instruction address based on the branch condition.

Correct branch handling is important to prevent the processor from continuing with an incorrect instruction path.

### 2.3 Lab: Complete Instruction Decode Except FENCE, ECALL, EBREAK

The instruction decode logic is extended to identify and process the supported RISC-V instructions.

The instruction fields are decoded to determine the operation to be performed and the control information required by the remaining processor stages.

This exercise completes the required instruction decode logic, excluding FENCE, ECALL, and EBREAK.

### 2.4 Lab: Code Complete ALU

The Arithmetic Logic Unit (ALU) performs the operations required by the processor instructions.

In this exercise, the ALU logic is completed and integrated with the instruction execution flow. The decoded instruction information is used to determine the required operation and generate the corresponding result.

The ALU forms an important part of the processor's execution functionality.

**Code reference:**

```tlv
// Register-file integration
m4+rf(@2, @3)
```

---

## 3. RV-D5SK3 – Load/Store and Complete RISC-V CPU

This section extends the processor to support memory access and jump instructions. The data memory is integrated with the CPU, and the test program is updated to include load and store operations.

### 3.1 Introduction to Load/Store Instructions and Lab to Redirect Loads

Load and store instructions are used to transfer data between the processor and memory.

- **Load:** Reads data from memory and makes it available to the processor.
- **Store:** Writes data from the processor into memory.

The exercise introduces the load/store instruction flow and modifies the processor to handle the required load redirection.

### 3.2 Lab: Load Data from Memory to Register File

After reading data from memory, the processor must make that data available to the destination register.

In this exercise, the memory read data is connected to the register-file writeback path. This allows the loaded value to be written into the appropriate register.

### 3.3 Lab: Instantiate Data Memory to the CPU

Data memory is instantiated and connected to the processor.

This integration allows the CPU to perform memory access operations as part of instruction execution. The memory interface becomes part of the complete processor design.

**Code reference:**

```tlv
// Data memory
m4+dmem(@4)
```

### 3.4 Lab: Add Stores and Loads to the Test Program

The test program is updated with load and store instructions to exercise the memory access functionality.

This helps verify how the processor handles memory operations and how the loaded data is transferred back into the register file.

### 3.5 Lab: Add Control Logic for Jump Instructions

The processor is extended to support jump instructions.

The two jump instructions covered are:

- **JAL (Jump and Link):** Transfers execution to a target address and stores the return address in a destination register.
- **JALR (Jump and Link Register):** Calculates the jump target using a register value and an immediate, and stores the return address.

The corresponding control logic is incorporated into the processor to support these instructions.

### 3.6 Wrap-Up

The final exercise brings together the processor components developed throughout Day 5.

The pipelined CPU now incorporates instruction processing, register-file operations, hazard handling, ALU execution, data memory access, and jump control logic.

---

## 4. TL-Verilog Implementation

The processor is implemented using TL-Verilog, with the design organized across multiple pipeline stages.

The implementation integrates the instruction memory, register file, execution logic, data memory, and CPU visualization components.

The following module references are used in the processor design:

```tlv
// Instruction memory
m4+imem(@1)

// Register file
m4+rf(@2, @3)

// Data memory
m4+dmem(@4)

// CPU visualization
m4+cpu_viz(@5)
```

These integrations form part of the complete CPU implementation.

---

## 5. Simulation Results

The following screenshots document the pipelined RISC-V CPU implementation and the simulation waveforms obtained during the workshop.

### 5.1 Pipelined RISC-V CPU Diagram

The diagram provides an overview of the processor architecture and the organization of its pipeline stages.

![Pipelined RISC-V CPU Diagram](Screenshots/00_diagram.png)

### 5.2 Simulation Waveform 

![Simulation Waveform 1](Screenshots/01_waveform1.png)

![Simulation Waveform 2](Screenshots/02_waveform2.png)

The first waveform captures the processor signals during simulation and provides a view of the design's execution behaviour.

The second waveform provides an additional view of the processor signals and simulation activity.

---

## 6. Final TL-Verilog Code

The complete final TL-Verilog implementation developed for the Day 5 Pipelined RISC-V CPU will be added in this section.

The code includes the processor logic, pipeline stages, instruction handling, register-file operations, memory integration, and control logic developed throughout the exercises.

### Complete Implementation

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module   // (Expanded in Nav-TLV pane.)
\TLV

   // /====================\
   // | Sum 1 to 9 Program |
   // \====================/
   //
   // Program for MYTH Workshop to test RV32I
   // Add 1,2,3,...,9 (in that order).
   //
   // Regs:
   //  r10 (a0): In: 0, Out: final sum
   //  r12 (a2): 10
   //  r13 (a3): 1..10
   //  r14 (a4): Sum
   //
   // External to function:
   m4_asm(ADD, r10, r0, r0)             // Initialize r10 (a0) to 0.
   // Function:
   m4_asm(ADD, r14, r10, r0)            // Initialize sum register a4 with 0x0
   m4_asm(ADDI, r12, r10, 1010)         // Store count of 10 in register a2.
   m4_asm(ADD, r13, r10, r0)            // Initialize intermediate sum register a3 with 0
   // Loop:
   m4_asm(ADD, r14, r13, r14)           // Incremental addition
   m4_asm(ADDI, r13, r13, 1)            // Increment intermediate register by 1
   m4_asm(BLT, r13, r12, 1111111111000) // If a3 is less than a2, branch to label named <loop>
   m4_asm(ADD, r10, r14, r0)            // Store final result to register a0 so that it can be read by main program
   m4_asm(SW, r0, r10, 100)             // Store the sum at byte address 4
   m4_asm(LW, r15, r0, 100)             // Load it back into r15

   // Optional:
   // m4_asm(JAL, r7, 00000000000000000000) // Done. Jump to itself (infinite loop).
   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu

      @0
         $reset = *reset;

         // Next PC
         $pc[31:0] = >>1$reset ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                     >>3$valid_load     ? >>3$inc_pc :
                     (>>3$valid_jump && >>3$is_jal)  ? >>3$br_tgt_pc :
                     (>>3$valid_jump && >>3$is_jalr) ? >>3$jalr_tgt_pc :
                                                       >>1$inc_pc;
         $inc_pc[31:0] = $pc + 32'd4;

         // Instruction memory read
         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

      @1
         $instr[31:0] = $imem_rd_data[31:0];

         // Instruction types
         $is_i_instr = $instr[6:2] ==? 5'b0000x ||
                       $instr[6:2] ==? 5'b001x0 ||
                       $instr[6:2] ==? 5'b11001;
         $is_u_instr = $instr[6:2] ==? 5'b0x101;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_r_instr = $instr[6:2] ==? 5'b01011 ||
                       $instr[6:2] ==? 5'b011x0 ||
                       $instr[6:2] ==? 5'b10100;
         $is_b_instr = $instr[6:2] ==? 5'b11000;
         $is_j_instr = $instr[6:2] ==? 5'b11011;

         // Immediate
         $imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
                      $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
                      $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
                      $is_u_instr ? { $instr[31:12], 12'b0 } :
                      $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                                    32'b0;

         // Instruction fields
         $funct7_valid = $is_r_instr;
         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];
         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];
         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];
         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];
         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
         ?$rd_valid
            $rd[4:0] = $instr[11:7];
         $opcode[6:0] = $instr[6:0];

         // Instruction decode
         $dec_bits[10:0] = {$instr[30], $funct3, $opcode};

         // Upper immediate and jumps
         $is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
         $is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
         $is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
         $is_jalr  = $dec_bits ==? 11'bx_000_1100111;

         // Branches
         $is_beq   = $dec_bits ==? 11'bx_000_1100011;
         $is_bne   = $dec_bits ==? 11'bx_001_1100011;
         $is_blt   = $dec_bits ==? 11'bx_100_1100011;
         $is_bge   = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu  = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu  = $dec_bits ==? 11'bx_111_1100011;

         // Loads (all treated the same, opcode only)
         $is_load  = $opcode == 7'b0000011;

         // Stores
         $is_sb    = $dec_bits ==? 11'bx_000_0100011;
         $is_sh    = $dec_bits ==? 11'bx_001_0100011;
         $is_sw    = $dec_bits ==? 11'bx_010_0100011;

         // Immediate arithmetic
         $is_addi  = $dec_bits ==? 11'bx_000_0010011;
         $is_slti  = $dec_bits ==? 11'bx_010_0010011;
         $is_sltiu = $dec_bits ==? 11'bx_011_0010011;
         $is_xori  = $dec_bits ==? 11'bx_100_0010011;
         $is_ori   = $dec_bits ==? 11'bx_110_0010011;
         $is_andi  = $dec_bits ==? 11'bx_111_0010011;
         $is_slli  = $dec_bits ==? 11'b0_001_0010011;
         $is_srli  = $dec_bits ==? 11'b0_101_0010011;
         $is_srai  = $dec_bits ==? 11'b1_101_0010011;

         // Register arithmetic
         $is_add   = $dec_bits ==? 11'b0_000_0110011;
         $is_sub   = $dec_bits ==? 11'b1_000_0110011;
         $is_sll   = $dec_bits ==? 11'b0_001_0110011;
         $is_slt   = $dec_bits ==? 11'b0_010_0110011;
         $is_sltu  = $dec_bits ==? 11'b0_011_0110011;
         $is_xor   = $dec_bits ==? 11'b0_100_0110011;
         $is_srl   = $dec_bits ==? 11'b0_101_0110011;
         $is_sra   = $dec_bits ==? 11'b1_101_0110011;
         $is_or    = $dec_bits ==? 11'b0_110_0110011;
         $is_and   = $dec_bits ==? 11'b0_111_0110011;

         // Quiet the warnings for instructions not used yet (no commas)
         `BOGUS_USE($is_lui $is_auipc $is_jal $is_jalr $is_load $is_sb $is_sh $is_sw $is_slti $is_sltiu $is_xori $is_ori $is_andi $is_slli $is_srli $is_srai $is_sub $is_sll $is_slt $is_sltu $is_xor $is_srl $is_sra $is_or $is_and)

      @2
         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;

         // Register file bypass
         $src1_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index1)) ? >>1$rf_wr_data :
                                                                                    $rf_rd_data1;
         $src2_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index2)) ? >>1$rf_wr_data :
                                                                                    $rf_rd_data2;

      @3
         // Valid only if none of the previous two instructions was a taken branch, load or jump
         $valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                               >>1$valid_load     || >>2$valid_load     ||
                               >>1$valid_jump     || >>2$valid_jump);

         // Intermediate results
         $sltu_rslt[31:0]  = {31'b0, $src1_value < $src2_value};
         $sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

         $sext_src1[63:0]  = { {32{$src1_value[31]}}, $src1_value };
         $sra_rslt[63:0]   = $sext_src1 >> $src2_value[4:0];
         $srai_rslt[63:0]  = $sext_src1 >> $imm[4:0];

         // ALU
         $result[31:0] =
              $is_andi    ? $src1_value & $imm :
              $is_ori     ? $src1_value | $imm :
              $is_xori    ? $src1_value ^ $imm :
              $is_addi    ? $src1_value + $imm :
              $is_slli    ? $src1_value << $imm[5:0] :
              $is_srli    ? $src1_value >> $imm[5:0] :
              $is_and     ? $src1_value & $src2_value :
              $is_or      ? $src1_value | $src2_value :
              $is_xor     ? $src1_value ^ $src2_value :
              $is_add     ? $src1_value + $src2_value :
              $is_sub     ? $src1_value - $src2_value :
              $is_sll     ? $src1_value << $src2_value[4:0] :
              $is_srl     ? $src1_value >> $src2_value[4:0] :
              $is_sltu    ? $sltu_rslt :
              $is_sltiu   ? $sltiu_rslt :
              $is_lui     ? {$imm[31:12], 12'b0} :
              $is_auipc   ? $pc + $imm :
              $is_jal     ? $pc + 32'd4 :
              $is_jalr    ? $pc + 32'd4 :
              $is_srai    ? $srai_rslt[31:0] :
              $is_slt     ? (($src1_value[31] == $src2_value[31]) ? $sltu_rslt :
                                                                    {31'b0, $src1_value[31]}) :
              $is_slti    ? (($src1_value[31] == $imm[31]) ? $sltiu_rslt :
                                                             {31'b0, $src1_value[31]}) :
              $is_sra     ? $sra_rslt[31:0] :
              $is_load    ? $src1_value + $imm :
              $is_s_instr ? $src1_value + $imm :
                            32'bx;

         // Branch condition
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;
         $valid_taken_br = $valid && $taken_br;
         $valid_load = $valid && $is_load;
         $is_jump = $is_jal || $is_jalr;
         $valid_jump = $valid && $is_jump;
         $jalr_tgt_pc[31:0] = $src1_value + $imm;
         $br_tgt_pc[31:0] = $pc + $imm;

         // Register file write (load data is written 2 instructions after the load)
         $rf_wr_en = ($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load;
         $rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;
         $rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;

      @4
         // Data memory
         $dmem_wr_en = $is_s_instr && $valid;
         $dmem_addr[3:0] = $result[5:2];
         $dmem_wr_data[31:0] = $src2_value;
         $dmem_rd_en = $is_load;

      @5
         $ld_data[31:0] = $dmem_rd_data;

   *passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
   *failed = 1'b0;

   // Macro instantiations for:
   //  o instruction memory
   //  o register file
   //  o data memory
   //  o CPU visualization
   |cpu
      m4+imem(@1)    // Args: (read stage)
      m4+rf(@2, @3)  // Args: (read stage, write stage)
      m4+dmem(@4)    // Args: (read/write stage)

   m4+cpu_viz(@5)    // Argument should be at least equal to the last stage of CPU logic
\SV
   endmodule
```

---

## 7. Key Learnings

The Day 5 exercises provided practical experience in developing a pipelined RISC-V processor.

The major concepts explored include:

- Understanding control flow hazards and RAW data hazards.
- Creating a valid signal to manage instruction execution across pipeline cycles.
- Distributing processor operations across multiple pipeline stages.
- Handling data dependencies through register-file bypassing.
- Modifying branch logic to select the correct instruction path.
- Extending instruction decode and completing ALU operations.
- Integrating data memory into the processor.
- Supporting load and store instructions.
- Implementing control logic for JAL and JALR instructions.
- Bringing the processor components together to complete the pipelined CPU.

## 8. Conclusion

Day 5 focuses on moving from a basic RISC-V processor implementation towards a more complete pipelined CPU. Starting with pipeline stages and instruction validity, the exercises progressively address the challenges associated with data dependencies and control flow.

The implementation is further extended with register-file bypassing, branch handling, instruction decoding, ALU operations, and memory integration. Finally, load/store and jump instruction support are added to complete the processor functionality covered in the workshop.

Overall, this exercise provides hands-on experience in understanding how different processor components work together in a pipelined architecture and how TL-Verilog can be used to describe and integrate the design.
