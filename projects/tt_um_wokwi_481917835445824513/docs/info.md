<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Quick-Draw Duel is a 2-player reaction game. Two demo boards run this same design and are connected with wires.
After a random wait, both displays show the same number from 1 to 7. The first player to flip that switch wins.

One board is the leader. The leader picks the random wait (1 to 5 seconds) and the number, and sends them to the
other board. The leader is chosen at reset: hold switch 8 ON while you press reset. The dot on the display is ON
on the leader board.

Each board always sends on uio[0] to uio[3] and listens on uio[4] to uio[7], so two pins never drive the same wire.

| Pin | Leader sends | Other board sends |
| --- | --- | --- |
| uio[0] | Number, bit 1 | READY (all switches OFF) |
| uio[1] | Number, bit 2 | OFF |
| uio[2] | Number, bit 4 | OFF |
| uio[3] | HIT (I won) | HIT (I won) |

A number of 0 means "wait". Incoming signals pass through 2 flip-flops, because the two boards have different
clocks. The other board reads the number one clock after it becomes non-zero, so it never reads half a number.

The display shows one character:

| Display | Meaning |
| --- | --- |
| `-` | Ready. Waiting for the number. |
| `1` to `7` | GO: flip this switch. |
| `y` | You flipped the right switch first. You win. |
| `L` | The other player was first. You lose. |
| `E` | You flipped a switch before the number came. You are out this round. |
| `F` | You flipped a wrong switch, or switch 8. You are out this round. |

If nobody wins in 5 seconds, the round ends. The leader shows the result for 2 seconds. Then, when all switches
are OFF on both boards, the next round starts by itself.

## How to test

You need 2 demo boards from this shuttle.

1. Connect the boards with 9 wires on the bidirectional (uio) PMOD header:
   - Board 1 uio[0], uio[1], uio[2], uio[3] to Board 2 uio[4], uio[5], uio[6], uio[7]
   - Board 2 uio[0], uio[1], uio[2], uio[3] to Board 1 uio[4], uio[5], uio[6], uio[7]
   - GND to GND
2. On both boards, select this project and set the clock to 1 kHz (1000 Hz).
3. On one board, hold switch 8 ON and press reset. Its dot lights: it is the leader. Turn switch 8 OFF.
4. Press reset on the other board with all switches OFF.
5. Turn all switches OFF. Both displays show `-`.
6. Wait for the number. Flip that switch as fast as you can.
7. To play again, turn all switches OFF.

Test with one board: hold switch 8 during reset (leader). Connect uio[4] to 3.3 V (the other board is ready)
and uio[5], uio[6], uio[7] to GND. After 1 to 5 seconds a number shows. Flip that switch: the display shows `y`
and uio[3] goes high.

## External hardware

- A second Tiny Tapeout demo board running this same project
- 9 jumper wires (optional: a 1 kOhm resistor in each signal wire for safety)
