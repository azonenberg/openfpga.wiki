Welcome to the open FPGA tools wiki! 

_Note: This project is NOT affiliated with OpenFPGA INC_.

# List of sub-projects and status

Device/Vendor | Status | Note
---|---|---
Xilinx CoolRunner-II | Most of bitstream mapping done, partial place-and-route, no HDL integration | TODO: merge code from azonenberg's internal SVN
Silego Greenpak4 | Initial progress on C++ object model | Bitstream is publicly documented
Cypress PSoC 5(LP)/PSoC 4/PSoC 3 | Not yet started | All UDB (2x PLD + ALU + FIFO) register locations are documented publicly, but the specifics of what each bit in those registers does is not, except for some of the ALU status and control registers. The PSoC 5LP takes priority because it has the highest capacity and a modern CPU, but the PSoC 5LP and PSoC 3 share the same UDB architecture.

# Other open FPGA toolchain projects

TODO: List other projects here to avoid duplicating work

Project | Description
---|---
[Yosys](http://www.clifford.at/yosys/) | Open Verilog synthesis for a number of FPGAs
[arachne-pnr](https://github.com/cseed/arachne-pnr) | Place-and-route for iCE40 FPGAs
[IceStorm](http://www.clifford.at/icestorm/) | Bitstream manipulation tools for iCE40 FPGAs