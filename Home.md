Welcome to the open FPGA tools wiki! 

_Note: This project is NOT affiliated with OpenFPGA INC_.

# List of sub-projects and status

Device/Vendor | Status | Note
---|---|---
Xilinx CoolRunner-II | Most of bitstream mapping done, partial place-and-route, no HDL integration | TODO: merge code from azonenberg's internal SVN
Silego Greenpak4 | Can go from HDL to bitstream for most digital functions, no mixed signal yet | Bitstream is publicly documented
[[Cypress PSoC 5(LP)/PSoC 4/PSoC 3|Cypress PSoC]] | Not yet started | All UDB (2x PLD + ALU + FIFO) register locations are documented publicly, but the specifics of what each bit in those registers does is not, except for some of the ALU status and control registers.

# Other open FPGA toolchain projects

TODO: List other projects here to avoid duplicating work

Project | Description
---|---
[Yosys](http://www.clifford.at/yosys/) | Open Verilog synthesis for a number of FPGAs
[arachne-pnr](https://github.com/cseed/arachne-pnr) | Place-and-route for iCE40 FPGAs
[IceStorm](http://www.clifford.at/icestorm/) | Bitstream manipulation tools for iCE40 FPGAs
[fpgatools](https://github.com/Wolfgang-Spraul/fpgatools) | FPGA toolchain for xc6slx9
[fpgalivereprog](https://pikacode.com/vjp/fpgalivereprog/) | full dynamic partial live reconfiguration for xc6slx9 FPGA ([spec](https://vjordan.info/flr/), [blog](https://vjordan.info/log/fpga/category/fpga.html))