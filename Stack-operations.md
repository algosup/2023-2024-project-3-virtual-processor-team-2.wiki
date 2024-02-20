Stack operations are crucial in managing the flow and state of programs in the Virtual Processor's assembly language. These operations allow for dynamic data storage and retrieval.

## `push` instruction

### Syntax and usage
- **Syntax**: `push rg2`
- **Function**: Pushes the content of register `rg2` onto the stack.
- **Binary code**: `0010 0010 0000 0000` (Op code: `0 0100`, Register: `rg2`)
- **Error check**: 
  - Confirm the register exists and is not reserved.
  - Avoid using non-existent or specific registers like register 3.

## `pop` instruction

### Syntax and usage
- **Syntax**: `pop rg2`
- **Function**: Pops the top value from the stack into register `rg2`.
- **Binary code**: `0011 0010 0000 0000` (Op code: `0 0110`, Register: `rg2`)
- **Error check**: 
  - Ensure the register is not read-only.
  - Check the existence of the register.

## Examples

1. **Using push**:
   ```assembly
   push rg1   ; Pushes the value in rg1 onto the stack

2. **Using pop**:
   ```assembly
   pop rg2   ; Pops the top value from the stack into rg2
