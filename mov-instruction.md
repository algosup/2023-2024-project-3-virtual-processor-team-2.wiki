The `mov` instruction is a fundamental part of the assembly language for the Virtual Processor, designed to transfer data between registers, variables, and immediate values.

## Instruction variants

### Register to immediate value
- **Syntax**: `mov rg2, 7`
- **Function**: Loads a number directly into a register.
- **Binary code**: `0000 0010 0000 0111`
- **Error check**: 
  - Ensure the variable exists.
  - Avoid using register 3 (reserved).
  - Validate the existence of the register.

### Register to register
- **Syntax**: `mov rg2, rg7`
- **Function**: Copies the value from one register to another.
- **Binary code**: `0001 1111 0000 1110`, followed by `0000 0010 0000 0000`
- **Error check**: Same as above.

### Register to variable
- **Syntax**: `mov rg2, var2`
- **Function**: Moves the value from a variable into a register.
- **Binary code**: `1011 1000 1101 0110` (var2 id), followed by `0000 0010 0000 0000`
- **Error check**: Same as above.

### Variable to register
- **Syntax**: `mov var2, rg2`
- **Function**: Stores the value from a register into a variable.
- **Binary code**: `0001 1010 0000 1110`, followed by `1100 0000 1101 0110` (var2 id)
- **Error check**: Same as above.

### Variable to variable
- **Syntax**: `mov var2, var1`
- **Function**: Copies a value from one variable to another.
- **Binary code**: `1011 1000 1101 0110` (var1 id), followed by `1100 0000 1101 0110` (var2 id)
- **Error check**: Same as above.

### Variable to immediate value
- **Syntax**: `mov var2, 7`
- **Function**: Assigns an immediate value to a variable.
- **Binary code**: `1100 0000 1101 0110` (var2 id), followed by `0000 0000 0000 0111`
- **Error check**: Same as above.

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


