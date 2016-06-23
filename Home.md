# GDB Build and install
Setup environment variable:

`export RISCV=/home/tools32i/riscv32i`

Go to work directory and invoke configuration script:

`<path to configure>/configure --prefix=$RISCV --target=riscv32-unknown-elf --enable-targets=riscv32-unknown-elf`

Then build

`make`

and then install to /home/tools32i/riscv32i/bin

`make install`

# Debug with openocd and riscv32-unknown-elf-gdb
