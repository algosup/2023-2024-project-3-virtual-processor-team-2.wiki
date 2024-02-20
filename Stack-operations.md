Stack operations in the assembly language for the Virtual Processor are essential for managing data storage and retrieval in a Last-In-First-Out (LIFO) manner.

## push instruction

### Syntax and usage
- **Syntax**: `push rg2`
- **Function**: Pushes the value in register `rg2` onto the top of the stack.
- **Binary code**: `0010 0010 0000 0000`
- **Error check**: 
  - Confirm the existence of the specified register.
  - Ensure it's not a reserved register (like register 3).

## pop instruction

### Syntax and usage
- **Syntax**: `pop rg2`
- **Function**: Pops the top value off the stack and stores it in register `rg2`.
- **Binary code**: `0011 0010 0000 0000`
- **Error check**: 
  - Check that the register is not read-only (like register 3).
  - Validate the existence of the register.

## Examples

1. **Using push**:
   ```assembly
   push rg1   ; Pushes the value in rg1 onto the stack

2. **Using pop**:
   ```assembly
   pop rg2   ; Pops the top value from the stack into rg2
