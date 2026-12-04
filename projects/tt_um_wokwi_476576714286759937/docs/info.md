## How it works

Rule Ring runs an elementary cellular automaton on a ring of eight one-bit cells. Each rising clock edge updates all eight cells together. A cell uses its own previous value and the values of its two neighbors to select one bit from the rule byte on the dedicated inputs. Cells 0 and 7 are neighbors.

For cell `i`, the rule bit index is the three-bit number formed by the previous values of cell `i-1`, cell `i`, and cell `i+1`, in that order, with indices wrapping around the ring. Neighborhood `000` selects rule bit 0 and `111` selects rule bit 7. The dedicated outputs show the current cell states, with cell 0 on bit 0.

A rising edge with reset held low loads the seed byte from the bidirectional pins, which are configured as inputs. Seed changes have no effect after reset is released. You can change the rule between clock edges without reseeding. Keep reset, rule, and seed inputs stable around each rising edge.

## How to test

1. Select the project and stop the clock. Drive `ui_in` with rule 90 (`0x5A`) and drive `uio_in` with seed `0x01`. Configure the demo board to drive all eight bidirectional pins.
2. Hold reset low and pulse the clock once. Read `0x01` on `uo_out`.
3. Release reset and pulse the clock four more times. The outputs should be `0x82`, `0x44`, `0xAA`, and `0x00`.
4. For a different pattern, reseed with `0x01` and set rule 30 (`0x1E`). Its first two steps are `0x83` and `0xC4`. Try a free-running clock at 10 Hz to watch the LEDs.

## External hardware

A Tiny Tapeout demo board supplies the clock and inputs. Its output LEDs show the ring state. A logic analyzer can capture successive generations at higher clock rates.
