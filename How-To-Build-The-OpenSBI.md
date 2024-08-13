1. Make sure that you have downloaded a right riscv32 toolchain for hpmicro soc
2. Enter the root directory, and execute the following commands
```
make all CROSS_COMPILE={your-tool-chain-prefix} PLATFORM=hpmicro O={your build dir}
```
example:
```
make all CROSS_COMPILE=riscv32-unknown-elf- PLATFORM=hpmicro O=../build
```
You can see platform/hpmicro/firmware/fw_jump in the build directory.