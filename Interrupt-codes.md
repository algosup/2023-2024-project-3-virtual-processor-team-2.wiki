Interrupt codes in the Virtual Processor's assembly language provide special functionalities, allowing the assembly program to interact with the system and perform operations beyond regular instructions.

## Overview

Interrupts are used to handle special operations, system calls, and other functionalities that are not part of the standard instruction set. They typically involve operations like exiting the program, performing input/output operations, and handling conditional logic.

## Interrupt code table

The following table lists the available interrupt instructions, their codes, binary representations, involved registers, and descriptions:

| Instruction Name | Interrupt | Code | Bin Trad    | Used reg       | Description                     |
| ---------------- | --------- | ---- | ----------- | -------------- | ------------------------------- |
| ngr              | ngr       | 0    | 0000 0000   | /              | Exit program                    |
| draw             | draw      | 1    | 0000 0001   | Reg 0          | Print Reg 0 value               |
| ob1              | ob1       | 2    | 0000 0010   | /              | Print ob1 value                 |
| if_or            | cmp or    | 3    | 0000 0011   | Reg 0 / Reg 1  | Do OR comparison                |
| if_and           | cmp and   | 4    | 0000 0100   | Reg 0 / Reg 1  | Do AND comparison               |
| if_xor           | cmp xor   | 5    | 0000 0101   | Reg 0 / Reg 1  | Do XOR comparison               |
| if_lt            | cmp less  | 6    | 0000 0110   | Reg 0 / Reg 1  | Do less than comparison         |
| if_lte           | cmp less or equal | 7    | 0000 0111   | Reg 0 / Reg 1  | Do less or equal comparison     |
| if_gt            | cmp great | 8    | 0000 1000   | Reg 0 / Reg 1  | Do greater than comparison      |
| if_gte           | cmp great or equal| 9    | 0000 1001   | Reg 0 / Reg 1  | Do greater or equal comparison  |
| if_eq            | cmp equal | 10   | 0000 1010   | Reg 0 / Reg 1  | Do equal comparison             |
| if_neq           | cmp not eq| 11   | 0000 1011   | Reg 0 / Reg 1  | Do not equal comparison         |
| pusha            | pusha     | 12   | 0000 1100   | /              | Push all registers on the stack |
| popa             | popa      | 13   | 0000 1101   | /              | Pop all registers from the stack|
| movfreg          | movefreg  | 14   | 0000 1110   | Reg            | Store reg id for next operation |
| else             | else      | 15   | 0000 1111   | /              | Conditional else operation      |
| end              | end       | 16   | 0001 0000   | /              | End of conditional block       |
