Welcome to the open FPGA tools wiki! 

_Note: This project is NOT affiliated with OpenFPGA INC_.

# List of sub-projects and status (alphabetical)

Device/Vendor | Status | Note
---|---|---
[[Cypress PSoC 5(LP)/4/3\|Cypress PSoC]] | Not yet started | Other than the UDB routing fabric and the DSI, everything is publicly documented.
[[Silego Greenpak 4/5\|Silego GreenPak]] | Can go from HDL to bitstream for most digital functions and some analog of SLG46620V | Bitstream is publicly documented
Xilinx CoolRunner-II | Everything understood for XC2C32A, larger devices missing ZIA table, working place-and-route | Needs a lot more bug testing
Xilinx 7 series | Wishlist, no actual work done | |

# Collected Research

[[Place and Route Research]]

# Other open FPGA toolchain projects

TODO: List other projects here to avoid duplicating work

Project | Description
---|---
[Yosys](http://www.clifford.at/yosys/) | Open Verilog synthesis for a number of FPGAs
[arachne-pnr](https://github.com/cseed/arachne-pnr) | Place-and-route for iCE40 FPGAs
[IceStorm](http://www.clifford.at/icestorm/) | Bitstream manipulation tools for iCE40 FPGAs
[fpgatools](https://github.com/Wolfgang-Spraul/fpgatools) | FPGA toolchain for xc6slx9
[fpgalivereprog](https://pikacode.com/vjp/fpgalivereprog/) | full dynamic partial live reconfiguration for xc6slx9 FPGA: [spec](https://vjordan.info/flr/), [blog](https://vjordan.info/log/fpga/category/fpga.html)
[torc](http://torc-isi.github.io/torc/) | Tools for Open Reconfigurable Computing [paper [PDF]](https://pdfs.semanticscholar.org/b3b1/7f941f8f12ef3b3f848dd527a967c99756ad.pdf) [thesis [PDF]](https://vtechworks.lib.vt.edu/bitstream/handle/10919/51836/Soni_RK_T_2013.pdf)
[debit](https://github.com/djn3m0/debit) | *From the bitstream to the netlist*: [paper [PDF]](http://www.fabienm.eu/flf/wp-content/uploads/2014/11/Note2008.pdf)

# Miscellaneous

[[Linter notes]]
[[Programmable logic devices quick reference]]