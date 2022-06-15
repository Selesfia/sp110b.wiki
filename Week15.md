# RISC-V

RISC-V (pronounced "risk-five") where five refers to the number of generations of RISC architecture that were developed at the University of California, Berkeley since 1981) is an open standard instruction set architecture (ISA) based on established RISC principles.

## Design

> ISA base and extensions

Together with a supervisor instruction set extension, S, an RVGC defines all instructions needed to conveniently support a general purpose operating system.

![](https://github.com/Selesfia/sp110b/blob/master/22.png)

## Register sets

RISC-V has 32 (or 16 in the embedded variant) integer registers, and, when the floating-point extension is implemented, separate 32 floating-point registers. Except for memory access instructions, instructions address only registers.

![](https://github.com/Selesfia/sp110b/blob/master/23.png)


# riscv-mini

## Datapath Diagram

![](https://github.com/Selesfia/sp110b/blob/master/diagram.png)

## Getting Started

Generate the verilator binary
```
$ make verilator
```

Run verilator simulation for a given hex file
```
$ ./VTile <hex file> [<vcd file> 2> <log file>]
```

The following command runs the whole test hex files in verilator and dumps the traces and the waveforms to the 'outputs' directory : 
```
$ make run-tests
```

## Running Your Own Program on riscv-mini

```
$ export RISCV=<path to riscv tools for priv 1.7>
$ ./build-riscv-tools
```

Reference : 
> https://github.com/ucb-bar/riscv-mini
> https://en.wikipedia.org/wiki/RISC-V#Design