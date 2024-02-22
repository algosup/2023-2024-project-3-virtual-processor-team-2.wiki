Stack operations in the Virtual Processor's assembly language are crucial for managing data in a Last-In-First-Out (LIFO) manner, particularly for subroutine calls and local variable storage.

## `push` and `pop` Instructions

### `push`
- **Syntax**: `push rgX`
- **Function**: Pushes the value in register `rgX` onto the stack.
- **Binary Code**: Dependent on the specific register, e.g., `0010 0010 0000 0000` for `push rg2`.
- **Usage**: Used for saving the current state of a register before modifying it or for preparing arguments for subroutine calls.

### `pop`
- **Syntax**: `pop rgX`
- **Function**: Pops the top value from the stack into register `rgX`.
- **Binary Code**: Based on the specific register, e.g., `0011 0010 0000 0000` for `pop rg2`.
- **Usage**: Typically used to restore the value of a register or to retrieve subroutine call results.

## `pusha` and `popa` Instructions

### `pusha`
- **Syntax**: `pusha`
- **Function**: Pushes the contents of all registers onto the stack.
- **Binary Code**: `0001 1000 0000 1100` for the `pusha` instruction.
- **Usage**: Used for saving the current state of all registers, typically at the beginning of a subroutine.

### `popa`
- **Syntax**: `popa`
- **Function**: Pops values from the stack into all registers, except for register 3 which is read-only.
- **Binary Code**: `0001 1000 0000 1101` for the `popa` instruction.
- **Usage**: Used to restore the state of all registers, typically at the end of a subroutine.

## Examples

1. **Using push**:
   ```assembly
   push rg1   ; Pushes the value in rg1 onto the stack

2. **Using pop**:
   ```assembly
   pop rg2   ; Pops the top value from the stack into rg2

3. **Using pusha & popa**:
   ```assembly
; Example subroutine that uses pusha and popa
subroutine:
    pusha               ; Push all register values onto the stack

    ; Perform various operations that modify register values
    ; ...

    popa                ; Pop all register values back from the stack
    ret                 ; Return from the subroutine

; Main program execution starts here
main:
    call subroutine     ; Call the subroutine
    ; Execution continues here after the subroutine returns


; Example showing temporary data manipulation
main:
    ; Initial operations
    ; ...

    pusha               ; Save the current state of all registers

    ; Perform operations that temporarily change register values
    mov rg1, 10         ; Modify rg1
    add rg2, rg1        ; Modify rg2
    ; ...

    popa                ; Restore all registers to their previous state

    ; Continue with the rest of the program
    ; ...

