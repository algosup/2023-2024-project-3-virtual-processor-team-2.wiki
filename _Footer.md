## Instruction Set Architecture (ISA)

### Bin instruction encode
The binary encoding scheme for instructions follows this format:

| Op code (5 bits) | Input reg (3 bits) | Immediate data (8 bits) |
| ---------------- | ------------------- | ----------------------- |
| reg (16 bits)    |                     |                         |

### Op to Op code
This table translates operations into their corresponding op codes:

| Operation | Type       | Op code | Suffix            | Transformation              |
| --------- | ---------- | ------- | ----------------- | --------------------------- |
| mov       | act        | 00000   | reg / imm val     | 1. mov data                 |
| goto      | act        | 00001   | imm val           | 1. goto id                  |
| call      | act        | 00010   | imm val           | 1. save actual position     |
| int       | interrupt  | 00011   | imm val (interrupt code) | _Check interrupt code part_ |
| push      | act        | 00100   | reg               | 1. push reg data to top of heap |
| xor / ^   | act        | 00101   | reg / imm val     | 1. xor operation            |
| pop       | act        | 00110   | reg               | 1. mov data from top of the heap<br>2. erase data from top of the heap |
| div / /   | act        | 00111   | reg / imm val / var | 1. div operation        |
| add / +   | ope        | 01000   | reg / imm val / var | 1. add operation <br> OR <br> for inc or ++, 1. add operation |
| sub / -   | ope        | 01001   | reg / imm val / var | 1. sub operation <br> OR <br> for dec or --, 1. sub operation |
| mul / *   | ope        | 01010   | reg / imm val / var | 1. mul operation            |
| rsh / >>  | ope        | 01011   | reg / imm val / var | 1. right shift operation    |
| lsh / <<  | ope        | 01100   | reg / imm val / var | 1. left shift operation     |
| and / &   | ope        | 01101   | reg / imm val / var | 1. and operation            |
| or / \|   | ope        | 01110   | reg / imm val / var | 1. or operation             |
| not / !   | ope        | 01111   | reg / imm val / var | 1. not operation            |
| use_reg   | act        | 10000   | reg               | 1. specify reg for next operation |
| use_var   | act        | 10001   | imm val           | 1. specify var id for the next operation |
| lab       | act        | 10010   | imm val           | 1. mov id in memory<br>2. keep id pointing to file line |
| var       | act        | 10011   | imm val (var id)  | 1. mov data in memory<br>2. keep pointer to data |
| mod / %   | ope        | 10101   | reg / imm val / var | 1. modulo operation         |
| ret       | act        | 10110   | imm val           | 1. goto saved position      |
| movfvar   | act        | 10111   | imm val (var id)  |                             |
| movtvar   | act        | 11000   | imm val (var id)  |                             |
| varsize   | act        | 11001   | imm val (var size)|                             |
| vardata   | act        | 11010   | imm val (part of the data)|                         |

### Interrupt code
This table defines the interrupt codes used in the binary encoding:

| Instruction name | Interrupt | Code | Bin Trad | Used reg | Description                  |
| ---------------- | --------- | ---- | -------- | -------- | ---------------------------- |
| ngr              | ngr       | 0    | 00000000 | /        | Exit program                 |
| draw             | draw      | 1    | 00000001 | Reg 0    | Print Reg 0 val              |
| ob1              | ob1       | 2    | 00000010 | /        | Print ob1 val                |
| if_or            | cmp or    | 3    | 00000011 | Reg 0 / Reg 1 | Do OR comparison        |
| if_and           | cmp and   | 4    | 00000100 | Reg 0 / Reg 1 | Do AND comparison       |
| if_xor           | cmp xor   | 5    | 00000101 | Reg 0 / Reg 1 | Do XOR comparison       |
| if_lt            | cmp less than | 6 | 00000110 | Reg 0 / Reg 1 | Do > comparison       |
| if_lte           | cmp less or equal to | 7 | 00000111 | Reg 0 / Reg 1 | Do >= comparison      |
| if_gt            | cmp greater than | 8 | 00001000 | Reg 0 / Reg 1 | Do > comparison       |
| if_gte           | cmp greater or equal to | 9 | 00001001 | Reg 0 / Reg 1 | Do >= comparison      |
| if_eq            | cmp equal to | 10 | 00001010 | Reg 0 / Reg 1 | Do == comparison      |
| if_neq           | cmp not equal to | 11 | 00001011 | Reg 0 / Reg 1 | Do != comparison      |
| pusha            | pusha     | 12   | 00001100 | /        | Push all registers on the stack |
| popa             | popa      | 13   | 00001101 | /        | Pop all register from the stack |
| movfreg          | movefreg  | 14   | 00001110 | Reg      | store reg id to make a mov to another val |
| else             | else      | 15   | 00001111 |          |                             |
| end              | end       | 16   | 00010000 |          |                             |
