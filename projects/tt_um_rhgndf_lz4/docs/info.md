<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project compresses and decompresses data with **LZ4**, a fast compression format used in
file systems, databases and network protocols. LZ4 replaces repeated strings with short
back-references such as "copy 16 bytes starting 6 bytes back". The chip works on raw LZ4 *blocks*
(no frame header) of up to 65,535 bytes: `lz4.block.decompress()` in Python or
`LZ4_decompress_safe()` in C decode its output, and it decompresses blocks made by any LZ4 encoder.

A host, for example a microcontroller, talks to the chip over SPI: it starts a block, pushes input
bytes and pops output bytes, one byte each way per SPI transaction.

To find repeats, the compressor has to remember the data it has seen and keep a hash table of
where each 4-byte string last occurred. That needs more than a megabit of memory, far more than
fits in a tile, so both live in an external PSRAM chip (RAM A on the
[QSPI Pmod](https://github.com/mole99/qspi-pmod), APS6404L) on the bidirectional pins. The first
block after reset switches the PSRAM to QPI mode, where command, address and data all use four
data lines (4-4-4); all accesses then use the quad read (0xEB) and quad write (0x38) commands at
SCK = clk/3.

To fit a 1x1 tile the logic works on 4 bits (one nibble) at a time. Its 16-bit pointers are
registers that rotate by one nibble every clock and share a single 4-bit adder, and a one-hot
state machine runs the algorithm. The compressor is greedy, with one hash-table probe per
position: it hashes the 4 bytes at the current position, looks up where that hash last occurred,
checks that the bytes really match, extends the match four bytes at a time, and emits the token,
literals, offset and length bytes. The decompressor copies literals and matches through the
PSRAM, so any offset works, including overlapping offsets 1-3.

The [design document](https://github.com/rhgndf/ttsky-26d-compression/blob/main/docs/design.md)
explains the design step by step for readers new to chip design, with a glossary of the technical
terms.

## How to test

1. Connect the QSPI Pmod to the bidirectional Pmod port.
2. Wait at least 150 us after power-up before starting the first block (the PSRAM's power-up
   delay).
3. Connect an SPI master (the host) to `ui[0]` (SCK), `ui[1]` (MOSI), `ui[2]` (CS_n) and `uo[0]`
   (MISO).

Host SPI is mode 0, MSB first, SCK at most clk/8. Keep CS_n high at least four
clocks between transactions, and wait at least four clocks after CS_n falls
before the first SCK edge. Every transaction is exactly 16 SCK cycles: MOSI
sends `[cmd, data]` and MISO returns `[status, out]`.

| cmd bit | meaning |
|---|---|
| 7 | START a new block; bit 6 = 0 compress, 1 decompress |
| 0 | PUSH `data` (accepted only if `in_ready` was set in this transaction's status) |
| 1 | POP: `out` was a valid output byte (only if `out_valid` was set) |
| 2 | END of input (may be combined with PUSH) |

`status = {4'b1010, error, done, out_valid, in_ready}`; the same four flags
are on `uo[4:1]`. A host loop is: START, then repeat (poll status; POP if
`out_valid`, else PUSH the next byte if `in_ready`, adding END on the last
byte) until `done`. An empty input is START followed by END. `error` (bad
offset, truncated input, or more than 65,535 output bytes) also ends the
block with `done`.

The [host interface guide](https://github.com/rhgndf/ttsky-26d-compression/blob/main/docs/host-protocol.md)
has the details and example host code. `test/test.py` contains a complete cocotb host, and
`test/golden.py` is a bit-exact Python model of the compressor.

## External hardware

[QSPI Pmod](https://github.com/mole99/qspi-pmod) on the bidirectional port:
uses RAM A (CS1 on `uio[6]`); the flash (`uio[0]`) and RAM B (`uio[7]`)
chip selects are held high.
