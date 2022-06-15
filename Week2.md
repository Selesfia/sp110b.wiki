# malloc

Malloc is a predefined library function that stands for memory allocation. A malloc is used to allocate a specified size of memory block at the run time of a program. It means it creates a dynamic memory allocation at the run time when the user/programmer does not know the amount of memory space is needed in the program. The malloc function is defined inside the stdlib.h header file. So, we need to use <stdlib.h> header file while using the malloc function in our program.

> syntax for malloc
```
void *malloc (size in bytes)
```

[Example](https://github.com/Selesfia/sp110b/blob/master/Dynamic%20memory%20allocation)

# cpu0
cpu0 is a 32 bit processor, including R0.. R15, IR, MAR, MDR and others temporary registers as shown in the picture.

![](https://github.com/Selesfia/sp110b/blob/master/9.png)

The purpose of each scratchpad are :
```
<html>
<body>
<!--StartFragment-->

IR | instruction register
-- | --
R0 | Constant scratchpad, whose value is always 0.
R1~R11 | General purpose register.
R12 | Status Register (Status Word : SW)
R13 | Stack Pointer : SP
R14 | Link Register : LR
R15 | Program Counter (Program Counter : PC)
MAR | Memory Address Register
MDR | Memory Data Register

<!--EndFragment-->
</body>
</html>
``` 

# Steps to Execute Instruction
It will go through 3 process : extraction, decoding and execution.

1. Extraction 
  - Fetch instruction : IR = [PC]
  - Update the counter : PC = PC + 4
2. Decoding
  - After control unit decodes IR, it sets the data flow switch and the operation mode of ALU
3. Execution
  - The data flows into the ALU, after the operation, it flows back to the designated temporary register.


Reference :
> https://www.tutorialspoint.com/what-is-malloc-in-c-language
> https://ccckmit-wikidot-com.translate.goog/ocs:cpu0?_x_tr_sch=http&_x_tr_sl=zh-CN&_x_tr_tl=en&_x_tr_hl=zh-TW