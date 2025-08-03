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

### How to Run VHDL Simulation

Go into `src/vhdl_files` and perform the following commands:
```
ghdl -a *.vhd
ghdl -e cordic_tb
ghdl -r cordic_tb --vcd=cordic.vcd
```

The output should be:

```
cordic_tb.vhd:103:9:@205ns:(report note): CORDIC Vectoring Completed.
cordic_tb.vhd:104:9:@205ns:(report note): Inputs: 
cordic_tb.vhd:105:9:@205ns:(report note): x_i_init = 6963
cordic_tb.vhd:106:9:@205ns:(report note): y_i_init = 6225
cordic_tb.vhd:107:9:@205ns:(report note): z_i_init = 0
cordic_tb.vhd:109:9:@205ns:(report note): Outputs:
cordic_tb.vhd:110:9:@205ns:(report note): x_o = 15380
cordic_tb.vhd:111:9:@205ns:(report note): y_o = 2
cordic_tb.vhd:112:9:@205ns:(report note): z_o = 5921
cordic_tb.vhd:114:9:@205ns:(report note): Modulus:
cordic_tb.vhd:115:9:@205ns:(report note): Input vector modulus (float) = 1.1401262237915324
cordic_tb.vhd:116:9:@205ns:(report note): Output vector modulus (float) = 1.8774414221239026
```