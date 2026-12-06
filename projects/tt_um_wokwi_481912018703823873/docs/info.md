<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This chip is the "decoder device" for Station Halcyon, a puzzle game. Each puzzle in the game gives a number from 1 to 127. The player sets that number on switches 1 to 7 in binary, and the chip flashes a secret word on the 7-segment display, one letter at a time.

- `ui[0]` to `ui[6]` are the code. Their values are 1, 2, 4, 8, 16, 32 and 64. Add the values of the switches that are ON.
- `ui[7]` is PLAY. When PLAY is ON, the word plays from its first letter. When PLAY is OFF, the display is blank.
- Each letter shows for 1 clock tick, then a blank for 1 tick. After the last letter there is a longer pause, then the word plays again.
- A 4-bit counter (4 D flip-flops) picks the letter. Logic gates match the code against 10 secret codes and pick the light bars for each letter.
- Every code that is not a secret code shows `Error`. Code 0 shows nothing.
- `uo[0]` to `uo[6]` drive display segments A to G. `uo[7]` (the dot) is always off.

## How to test

1. Set the clock to about 4 Hz. Lower is slower and easier to read.
2. Set switches 1, 3, 6 and 7 ON (1 + 4 + 32 + 64 = 101).
3. Set switch 8 (PLAY) ON. The display shows `H E L L o`.
4. Set only switches 1 and 3 ON (code 5). The display shows `E r r o r`.
5. Set switch 8 OFF. The display goes blank.

The other secret codes are part of the game, so they are not listed here.

## External hardware

None. The demo board's DIP switches and 7-segment display are enough.
