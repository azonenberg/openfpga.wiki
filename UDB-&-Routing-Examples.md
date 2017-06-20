## Reading and Writing PSoC registers from the KitProg

UDB array and routing configurations can be implemented on the PSoC over the KitProg SWD debugger/programmer without involving the ARM core:

1. Get kitprog and kitprog flash erasing support in your openocd tree (psoc5lp support is already there: http://openocd.zylin.com/3410): `git clone http://openocd.zylin.com/openocd; cd openocd; git pull http://openocd.zylin.com/openocd refs/changes/21/3221/13; git pull --rebase http://openocd.zylin.com/openocd refs/changes/32/3432/18`
2. Build & install.
3. `sudo openocd -c "interface kitprog; kitprog_acquire_psoc" -f target/psoc5lp.cfg -c "telnet_port 4444"`
4. Erase the entire PSoC 5LP flash. The register values won't stick otherwise.
5. `telnet localhost 4444`
6. It should now be possible to read and write registers on the PSoC, but **don't** `halt` the PSoC. Some registers won't stick if you do.

>       psoc5lp.cpu mdb address [count]
>             Display target memory as 8-bit bytes
>       psoc5lp.cpu mdh address [count]
>             Display target memory as 16-bit half-words
>       psoc5lp.cpu mdw address [count]
>             Display target memory as 32-bit words
>       psoc5lp.cpu mem2array arrayname bitwidth address count
>             Loads Tcl array of 8/16/32 bit numbers from target memory
>       psoc5lp.cpu mwb address data [count]
>             Write byte(s) to target memory
>       psoc5lp.cpu mwh address data [count]
>             Write 16-bit half-word(s) to target memory
>       psoc5lp.cpu mww address data [count]
>             Write 32-bit word(s) to target memory


## flashing an image

    halt; psoc5lp mass_erase 0; flash write_bank 0 demo.bin 0x0; kitprog reset_target

The repository https://github.com/kiml/PSOC_compiler contains some examples that will run on the PSoC 5LP from the ARM as well as a way to include startup config.
