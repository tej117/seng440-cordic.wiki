# Hardware Optimization

## Horizontal Firmware

**What is horizontal firmware?**
- Gives explicit control signals to individual components (ALU, shifter, memory access) in parallel to execute instruction scheduling of code at a low-level.

It is essentially coding your own CPU's pipeline!

### Issue Slots?

Issue slots are the number of instructions that can start execution per clock cycle.
- **1-issue:** Only one instruction starts per cycle
- **2-issue:** Two instructions can start per cycle
- **3-issue:** Three instructions start per cycle (Harder to schedule)

### Raspberry Pi 4 b

The arm architecture on the raspberry pi 4 b (ARMv8-a) does not allow for microcode access. This means that no modification can be done by users to write custom CPU handling of the instruction pipeline.

### Optimization Simulation

A simulation in C code will be written to attempt a horizontal firmware two issue slot. Refer to [BLANK] for more information.

## Custom Hardware (VHDL/Verilog)

**What is VHDL/Verilog?**
- For designing FPGA design, you can choose one of two languages (Verilog or VHDL). For this project, VHDL was chosen.

To view the design process, refer to the following links:
- [CORDIC ROM Module](cordic-rom-module)