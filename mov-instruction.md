# MOV Instruction

The `MOV` instruction in the Virtual Processor's assembly language is essential for data transfer operations.

## Instruction variants

1. **Register to immediate value**
   - **Syntax**: `mov rg2, 7`
   - **Binary code**: `0000 0010 0000 0111` (Op code: `0 0000`)
   - **Usage**: Loads a number directly into a register.

2. **Register to register**
   - **Syntax**: `mov rg2, rg7`
   - **Binary code**: `0001 1111 0000 1110`, `0000 0010 0000 0000` (Op code: `0 0000`)
   - **Usage**: Copies the value from one register to another.

3. **Register to variable**
   - **Syntax**: `mov rg2, var2`
   - **Binary code**: `1011 1000 1101 0110` (var2 id), `0000 0010 0000 0000` (Op code: `0 0000`)
   - **Usage**: Moves a variable's value into a register.

4. **Variable to register**
   - **Syntax**: `mov var2, rg2`
   - **Binary code**: `0001 1010 0000 1110`, `1100 0000 1101 0110` (var2 id) (Op code: `0 0000`)
   - **Usage**: Stores a register's value into a variable.

5. **Variable to variable**
   - **Syntax**: `mov var2, var1`
   - **Binary code**: `1011 1000 1101 0110` (var1 id), `1100 0000 1101 0110` (var2 id) (Op code: `0 0000`)
   - **Usage**: Copies a value from one variable to another.

6. **Variable to immediate value**
   - **Syntax**: `mov var2, 7`
   - **Binary code**: `1100 0000 1101 0110` (var2 id), `0000 0000 0000 0111` (Op code: `0 0000`)
   - **Usage**: Assigns an immediate value to a variable.

## Usage examples

1. **Loading an Immediate Value**:
   ```assembly
   mov rg1, 5   ; Load 5 into register 1

2. **Copying between registers**:
   ```assembly
   mov rg2, rg1 ; Copy the value of rg1 to rg2

3. **Variable manipulation**:
   ```assembly
   mov rg3, varName  ; Move the value of varName into rg3
   mov varName, rg3  ; Store the value of rg3 in varName


