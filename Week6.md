# x86

is an Intel CPU architecture that originated with the 16-bit 8086 processor in 1978. 

## Registers
The x86 architecture consists of the following unprivileged integer registers.

![](https://github.com/Selesfia/sp110b/blob/master/15.png)

List of 16-bit or 8-bit subregisters.

![](https://github.com/Selesfia/sp110b/blob/master/16.png)

When using the [?] Evaluate Expression command, registers should be prefixed with an "at" sign ( @ ). For example, you should use ? @ax rather than ? ax. This ensures that the debugger recognizes ax as a register rather than a symbol.

However, the (@) is not required in the [r (Registers)](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/r--registers-) command. For instance, r ax=5 will always be interpreted correctly.

Two other registers are important for the processor's current state.

![](https://github.com/Selesfia/sp110b/blob/master/17.png)

## Data Types

```
byte: 8 bits
word: 16 bits
dword: 32 bits
qword: 64 bits (includes floating-point doubles)
tword: 80 bits (includes floating-point extended doubles)
oword: 128 bits
```

## Notation

![](https://github.com/Selesfia/sp110b/blob/master/18.png)

## Addressing Modes

All take the form T ptr [expr], where T is some data type (see the preceding Data Types section) and expr is some expression involving constants and registers. The notation for most modes can be deduced without much difficulty. For example, BYTE PTR [esi+edx*8+3] means "take the value of the esi register, add to it eight times the value of the edx register, add three, then access the byte at the resulting address."

Reference :
> https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/x86-architecture