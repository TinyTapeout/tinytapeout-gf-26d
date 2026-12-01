<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is a purely combinational circuit built in Wokwi, with no clock or state.
Two gates and four wires connect the inputs to the outputs:

- `uo[2]` is `ui[0]` AND `ui[1]`.
- `uo[3]` is `ui[2]` OR `ui[3]`.
- `uo[4]` to `uo[7]` copy `ui[4]` to `ui[7]` directly.
- `uo[0]` and `uo[1]` are unused.

## How to test

Set the input pins and read the outputs:

| Inputs | Expected output |
|--------|-----------------|
| `ui[0]` = 1 and `ui[1]` = 1 | `uo[2]` = 1 (otherwise 0) |
| `ui[2]` = 1 or `ui[3]` = 1 | `uo[3]` = 1 (both 0 gives 0) |
| `ui[4]` to `ui[7]` | `uo[4]` to `uo[7]` follow them exactly |

In the Wokwi simulator, use the DIP switches for the inputs. Switch 1 is `ui[0]`,
switch 8 is `ui[7]`, and an "on" switch means logic 1.

## External hardware

None. LEDs on `uo[2]` to `uo[7]` and switches on `ui[0]` to `ui[7]` make the behavior easy to see.
