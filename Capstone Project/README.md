# Nand to Tetris Capstone Project

## Student

- Roll number: `2501010198`
- K: `98`
- K mod 3: `2`
- K mod 4: `2`

## Box configuration

- Starting row: 98
- Screen address: `16384 + (32 × 98) = 19520`
- Height: 20 rows
- Width: `(98 mod 4) + 1 = 3` words (48 pixels)

## Files

- `Box.asm`: assembly program
- `Box.hack`: assembled binary program
- `Assembler.py`: Hack assembler with duplicate-label warning
- `CPU.hdl`, `Memory.hdl`, `Computer.hdl`: computer implementation

## Build

```bash
python3 Assembler.py Box.asm
```

The assembler prints a warning when the same label is written more than once.
