 Pipelined 8-Bit ALU (Verilog + GDSII)
 Overview

This project implements a pipelined Arithmetic Logic Unit (ALU) in Verilog HDL, designed for high-performance arithmetic and logic operations.
The design was synthesized, placed, and routed using open-source VLSI design tools, and successfully generated a GDSII layout for fabrication.

This project demonstrates a complete RTL-to-GDSII flow — covering design, verification, synthesis, and layout generation.

 Features

3-stage pipelined ALU architecture

Parameterizable width (default: 8-bit)

Supports arithmetic, logical, and bitwise operations

Implements overflow, carry, zero, and negative flags

Fully synthesizable and OpenLane-compatible

GDSII layout verified via Magic & KLayout

 Tech Stack
Category	Tools / Languages
HDL	Verilog
Synthesis	Yosys
Floorplanning & PnR	OpenLane
Layout Visualization	Magic VLSI, KLayout
Simulation	Icarus Verilog, GTKWave
Output Format	GDSII
 ALU Operation Set
Opcode	Operation	Description
000	ADD	Result = A + B
001	SUB	Result = A - B
010	AND	Bitwise AND
011	OR	Bitwise OR
100	XOR	Bitwise XOR
101	NOT A	Bitwise NOT of A
110	NOT B	Bitwise NOT of B
111	NOP	No Operation

Flags Generated:

Z → Zero flag

C → Carry flag

N → Negative flag

V → Overflow flag

 Pipeline Architecture

The ALU operates in three stages to improve timing performance and throughput.

Stage	Description	Registers
Stage 1	Input latch	A_reg, B_reg, opcode_reg
Stage 2	Operation & flag computation	result_reg, c_temp, v_temp
Stage 3	Output latch & flag finalization	z_reg, n_reg

Each stage is clocked, ensuring stable propagation and better post-synthesis timing closure.

 Simulation

Run the simulation using Icarus Verilog or ModelSim:

# Compile
iverilog -o alu_sim ALU.v testbench.v

# Run
vvp alu_sim

# View waveforms
gtkwave alu.vcd


The testbench can be extended to test all opcode combinations and verify flag behavior.

 Synthesis & Layout Flow

Synthesis (Yosys):

yosys -s synth.ys


OpenLane Flow:

./flow.tcl -design ALU -tag final_run -overwrite


Layout Verification:

DRC and LVS verified in Magic

Final GDSII visualized in KLayout

 GDSII Layout Preview

Below are screenshots of the final GDSII layout and routing stages:

Stage	Tool	Screenshot
Post-Placement	OpenLane	

Post-Routing	OpenLane	

Final GDSII	KLayout	

(You can replace the file names with your actual screenshot names.)

 Learning Outcomes

Designed and verified a pipelined ALU using Verilog HDL

Learned flag handling, timing-aware register stages, and FSM-free arithmetic logic

Completed full ASIC flow using open-source tools

Gained experience with RTL-to-GDSII and physical design verification

 Future Enhancements

Extend to 16-bit or 32-bit ALU

Add multiplication and division units

Integrate into a full RISC-style CPU pipeline

Implement carry-lookahead adder for higher speed

 Author

Murtaza
Electronics and Communication Engineering Student
Focus Areas: VLSI, Digital Design, and ASIC Flow
