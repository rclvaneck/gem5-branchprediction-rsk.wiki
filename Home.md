The gem5-branchprediction-rsk wiki provides all you need to know to use and get started.

# 1. Getting Started
The following instructions will create your setup for building gem5 in order to proceed with system emulation or full system modeling of computer architectures. 

The gem5 simulator has been designed for a Linux environment and is regularly tested on Ubuntu 20.04 and Ubuntu 22.04. However, if the correct required dependencies are installed it should work on any Linux based OS. Both gcc and clang can be used to compile gem5.

## Repositories
If you have already cloned the necessary repositories as provided in the README.md, you can skip the following and continue to installing the correct dependencies. 

Either clone these two repositories separately, or use the [gettingstarted.sh](https://raw.githubusercontent.com/rclvaneck/gem5-branchprediction-rsk/main/gettingstarted.sh) script to clone them.
```bash
$ wget https://raw.githubusercontent.com/rclvaneck/gem5-branchprediction-rsk/main/gettingstarted.sh
$ bash gettingstarted.sh
```
## Dependencies
The dependencies setup for compiling gem5 on Ubuntu 22.04 for v23.1.0.0 using apt:

```bash
$ sudo apt install build-essential git m4 scons zlib1g \ zlib1g-dev libprotobuf-dev protobuf-compiler libprotoc-dev \ libgoogle-perftools-dev python3-dev libboost-all-dev pkg-config python3-tk
```

## Building gem5
Building gem5 binaries using scons works as follows: 

```bash
$ scons build/{ISA}/gem5.{variant} -j{threads} 
```
The available ISA options are:
* ALL: builds binaries for all available ISA options
* ARM: [ARMv8-A](https://developer.arm.com/documentation/den0024/latest/armv8-a-architecture-and-processors/armv8-a) profile for both FS and SE mode. 
* X86: Generic x86 CPU with 64-bit extension like AMD's version 
* RISCV: Limited support to 64-bit base ISA with single threaded SE mode.
* POWER: Currently limited to SE mode only.
* SPARC: Limited support.
* NULL: When no ISA is needed, used for traffic generation only.
* MIPS: Limited support.

The available build versions are:
* debug: Optimizations disabled, Runtime debugging support enabled. Useful when using gdb or valgrind, but slow.
* opt: Optimizations enabled, some runtime debugging support enabled. Best option.
* fast: Optimizations enabled, runtime debugging support disabled. 

For our simulation experiments we will use the following build options (I have 4 threads):
1. Building x86:
```bash
$ cd gem5
$ scons build/X86/gem5.opt -j4 
```
2. building ARM:
```bash
$ cd gem5
$ scons build/ARM/gem5.opt -j4 
```

# CPU Models in gem5 

# Available Branch Prediction Models in gem5 

# Syscall Emulation Mode - SE-Mode
In SE-mode only the CPU and memory systems are simulated. A single binary is executed per core. When running a multi-core simulation, each core needs to have its own binary specified as Pthreads are not supported. 

## Creating binary workloads for SE Mode

### Crosscompiling for ARM
When running gem5 on an x86 architecture we need a cross compiler to compile the workloads into ARM binaries.

1. Install the ARM crosscompiler:
```bash
    $ sudo apt-get install gcc-aarch64-linux-gnu
```
2. Run the following Makefile to crosscompile the desired workloads:

## Running in Syscall Emulation Mode

# SE Benchmarks
