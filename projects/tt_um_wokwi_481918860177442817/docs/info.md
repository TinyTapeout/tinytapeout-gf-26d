<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

# How it works

This project implements a two-player Nim counting game using digital logic gates and flip-flops.

Players take turns adding **1 or 2** to a counter starting at 0. The player who reaches or exceeds the target loses. The target is manually selectable from **10 to 20**.

The circuit consists of:
- A 5-bit counter and selectable +1/+2 adder.
- A 5-bit comparator to detect game over.
- Multiplexers to freeze the count after game over.
- A sixth flip-flop for automatic player switching.

### Inputs

| Input | Function |
|---|---|
| CLK | Confirm move |
| RST_N | Reset game (active-low) |
| IN0 | 0 = +1, 1 = +2 |
| IN1–IN5 | 5-bit target (10–20) |
| IN6–IN7 | Unused |

### Outputs

| Output | Function |
|---|---|
| OUT0–OUT4 | Current count (5-bit binary) |
| OUT5 | Game over (HIGH = finished) |
| OUT6 | Player 1 indicator |
| OUT7 | Player 2 indicator |

During gameplay, the illuminated player LED indicates whose turn is next. After game over, it indicates the winner.

# How to test

1. Set the target using IN1–IN5 (e.g., 15 = `01111`).
2. Press RESET to start at 0 with Player 1.
3. Select +1 or +2 using IN0.
4. Press STEP (CLK) to confirm each move.
5. Verify that the count increases and players alternate.
6. When the count reaches or exceeds the target, the game-over LED turns ON and the counter freezes.
7. The illuminated player LED indicates the winner.

# External hardware

- DIP switches for move and target selection.
- Step and reset pushbuttons (use a debounced clock signal).
- LEDs with current-limiting resistors for count, player and game-over indicators.
- Tiny Tapeout development board.
