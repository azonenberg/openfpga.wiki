#Reading and Writing PSoC registers from the KitProg

UDB array and routing configurations can be implemented on the PSoC over the KitProg SWD debugger/programmer without involving the ARM core:

1. Erase the entire PSoC 5LP with Cypress PSoC Programmer. The register values won't stick otherwise.
2. Merge [OpenOCD/kitprog-driver](https://github.com/cyrozap/OpenOCD/tree/kitprog-driver) & [OpenOCD/psoc5-driver](https://github.com/cyrozap/OpenOCD/tree/psoc5-driver). Build & install.
3. `sudo openocd -c "interface kitprog" -f target/psoc5.cfg -c "kitprog_acquire_psoc telnet_port 4444"`
4. `telnet localhost 4444`
5. It should now be possible to read and write registers on the PSoC, but **don't** `halt` the PSoC. Some registers won't stick if you do.

>       psoc5.cpu mdb address [count]
>             Display target memory as 8-bit bytes
>       psoc5.cpu mdh address [count]
>             Display target memory as 16-bit half-words
>       psoc5.cpu mdw address [count]
>             Display target memory as 32-bit words
>       psoc5.cpu mem2array arrayname bitwidth address count
>             Loads Tcl array of 8/16/32 bit numbers from target memory
>       psoc5.cpu mwb address data [count]
>             Write byte(s) to target memory
>       psoc5.cpu mwh address data [count]
>             Write 16-bit half-word(s) to target memory
>       psoc5.cpu mww address data [count]
>             Write 32-bit word(s) to target memory
