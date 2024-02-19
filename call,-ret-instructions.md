## call, ret instruction

### Usage
- `call`: Call a subroutine.
- `ret`: Return from a subroutine.

### Variant
- `call label1`: Call subroutine at `label1`.
- `ret`: Return from the current subroutine.

### Error check
- For `call`, check the existence of the label.
- For `ret`, ensure it's used only after a `call`.