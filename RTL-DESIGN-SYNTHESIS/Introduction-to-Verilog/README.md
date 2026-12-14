# Day 1: Introduction to Verilog RTL Design and Synthesis

## 1. Introduction to RTL Design

Register Transfer Level (RTL) design describes the functionality of a digital circuit using a Hardware Description Language (HDL), such as Verilog.

RTL represents the flow of data between registers and the operations performed on that data. It is the starting point of the digital design and synthesis flow.

### RTL Design Flow

1. Write the Verilog RTL code.
2. Develop a testbench to provide input stimulus.
3. Simulate the RTL design.
4. Verify the output using waveforms.
5. Synthesize the RTL into a gate-level netlist.

## 2. Introduction to Simulator

A simulator is a software tool used to verify the functionality of an RTL design before hardware implementation.

In this workshop, **Icarus Verilog** is used to compile and simulate Verilog designs.

### Tools Used

- **Icarus Verilog (`iverilog`):** Compiles Verilog design and testbench files.
- **VVP:** Executes the compiled simulation.
- **GTKWave:** Displays simulation waveforms.

### Simulation Flow

```text
      Verilog RTL
           |
           v
        Testbench
           |
           v
        Simulator
           |
           v
     Output Waveform
```

## 3. Introduction to Testbench

A testbench is a Verilog module used to verify the functionality of a Design Under Test (DUT).

It provides input stimulus to the DUT and observes the output responses.

A testbench consists of three main components:

- **Stimulus Generator:** Generates input signals for the DUT.
- **Design Under Test (DUT):** The RTL module being verified.
- **Output Observer:** Monitors the DUT outputs and checks its behavior.

### Testbench Structure

```text
      Stimulus Generator
              |
              v
       Design Under Test
              |
              v
        Output Observer
```

## 4. Introduction to Synthesis

Synthesis is the process of converting RTL code into a gate-level representation of a digital circuit.

The synthesis tool analyzes the RTL, performs logic optimization, and generates a netlist containing logic gates or technology-specific standard cells.

### Basic Synthesis Flow

```text
       Verilog RTL
            |
            v
         Synthesis
            |
            v
     Logic Optimization
            |
            v
     Technology Mapping
            |
            v
     Gate-Level Netlist
```

### Liberty File (`.lib`)

A Liberty file contains information about the standard cells available in a technology library.

It includes:
- Cell functionality
- Timing information
- Area information
- Power characteristics

The Sky130 standard-cell library is used in this workshop.

![Sky130 Liberty File](Screenshots/lib_file.png)

## 5. Introduction to Yosys

Yosys is an open-source RTL synthesis tool used to convert Verilog RTL designs into gate-level netlists.

It performs RTL processing, logic optimization, and technology mapping.

### Important Yosys Commands

| Command | Description |
|---|---|
| `read_verilog` | Reads the Verilog RTL file |
| `read_liberty` | Reads the standard-cell Liberty library |
| `synth` | Performs synthesis |
| `abc` | Performs technology mapping |
| `show` | Displays the synthesized circuit |
| `write_verilog` | Generates the Verilog netlist |

## 6. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | RTL design description |
| Icarus Verilog | Verilog compilation and simulation |
| VVP | Simulation execution |
| GTKWave | Waveform visualization |
| Yosys | RTL synthesis |
| ABC | Technology mapping |
| Sky130 PDK | Standard-cell library |

## 7. Lab Exercises

### Lab 1: Clone the Workshop Repository

Clone the workshop repository and navigate to the Verilog files directory.

```bash
git clone https://github.com/kunalg123/sky130RTLDesignAndSynthesisWorkshop.git
cd sky130RTLDesignAndSynthesisWorkshop
ls
cd verilog_files
ls
```

### Lab 2: RTL Simulation of a 2:1 Multiplexer

A 2:1 multiplexer selects one of two input signals based on the select line.

**View the RTL Design and Testbench**

```bash
gvim tb_good_mux.v -o good_mux.v
```

![Good MUX RTL Code](Screenshots/good_mux_code.png)

**Compile and Simulate**

```bash
iverilog good_mux.v tb_good_mux.v
./a.out
```

Alternatively:

```bash
iverilog -o mux_sim good_mux.v tb_good_mux.v
vvp mux_sim
```

**View the Simulation Waveform**

```bash
gtkwave tb_good_mux.vcd
```

![Good MUX Simulation Waveform](Screenshots/good_mux_wave.png)

**Observation**

- When `sel = 0`, output `y` follows input `i0`.
- When `sel = 1`, output `y` follows input `i1`.

### Lab 3: Synthesis of 2:1 MUX Using Yosys

Start the Yosys tool:

```bash
yosys
```

**Read the Sky130 Liberty File**

```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

**Read the Verilog RTL**

```tcl
read_verilog good_mux.v
```

**Synthesize the Design**

```tcl
synth -top good_mux
```

**Perform Technology Mapping Using ABC**

```tcl
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

**Display the Synthesized Schematic**

```tcl
show
```

![Good MUX Yosys Synthesis](Screenshots/good_mux_yosys.png)

### Lab 4: Generate the Gate-Level Netlist

Generate the synthesized Verilog netlist:

```tcl
write_verilog good_mux_netlist.v
```

To generate the netlist without additional synthesis attributes:

```tcl
write_verilog -noattr good_mux_netlist.v
```

Open the generated netlist:

```tcl
!gvim good_mux_netlist.v
```

The `-noattr` option removes additional synthesis attributes from the generated Verilog netlist.


## 8. Day 1 Summary

In this session, I learned:

- Introduction to RTL design and the digital design flow.
- Basics of Verilog simulation.
- Role of a simulator and testbench.
- Simulation of a 2:1 multiplexer using Icarus Verilog.
- Waveform analysis using GTKWave.
- Introduction to synthesis and Yosys.
- Understanding the Sky130 Liberty file.
- Technology mapping using ABC.
- Generation of a gate-level Verilog netlist.

