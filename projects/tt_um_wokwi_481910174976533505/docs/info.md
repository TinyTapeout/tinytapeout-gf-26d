## How it works

This project is a tiny calculator that adds two linear 8-bit takum numbers. You enter the first number, enter the second number, and then press **STEP** to watch the calculation happen a little at a time.

The numbers use **8-bit linear takum**, a number format that can represent fractions, negative numbers, and very large or small values using just eight bits.

These instructions describe the **20-pulse, shared-hardware version** supplied in `diagram-one-tile.json`. The older seven-pulse diagram has a different operating sequence.

### Start with this example

To calculate **1 + 1**:

1. Start the Wokwi simulation.
2. Press and release **RESET**.
3. Turn **switch 7 ON**. Leave all the other switches OFF.
4. Press and release **STEP once** to save the first number.
5. Leave the switches exactly as they are.
6. Press and release **STEP again** to save the second number.
7. Press **STEP 18 more times**, until **20 DONE** lights up.

The final result is **2**. On the result display, **bits 6 and 3** should be ON. All other result bits should be OFF.

That is the whole process: **save two numbers, step through the calculation, read the result**.

### What the switches mean

Each switch supplies one bit: OFF means `0`, and ON means `1`.

Switch 1 controls bit 0, the lowest-numbered bit. Switch 8 controls bit 7, the highest-numbered bit. Follow the numbers printed beside the switches, rather than assuming the leftmost switch is the highest bit.

The chip reads all eight switches together as one number code.

**A takum code is not an ordinary binary integer.** For example, `01000000` is the linear takum8 code for **1**. Reading those bits as an ordinary unsigned binary integer would give 64, but that is not the format this calculator uses.

You may also see the code written as `0x40`. The `0x` means hexadecimal, which is simply a shorter way to write a pattern of bits. Here are some useful starting values:

- **Zero:** `0x00` = `00000000`. All switches OFF.
- **One half:** `0x38` = `00111000`. Switches 4, 5 and 6 ON.
- **One:** `0x40` = `01000000`. Only switch 7 ON.
- **Two:** `0x48` = `01001000`. Switches 4 and 7 ON.
- **Minus one:** `0xC0` = `11000000`. Switches 7 and 8 ON.
- **NaR:** `0x80` = `10000000`. Only switch 8 ON.

**NaR** means “Not a Real.” It is a special marker, not a normal number. If either operand is NaR, the result is NaR too.

This design uses **linear takum8**, rather than logarithmic takum8. Those formats give different meanings to many bit patterns, so examples for one format should not be mixed with the other.

### How eight bits describe a number

Think of a takum code as a tiny instruction for rebuilding a number. Some bits describe its scale, and any remaining bits refine its digits. This section follows the **linear** definition in [Design and Implementation of a Takum Arithmetic Hardware Codec](https://arxiv.org/html/2408.10594v4), especially Sections 2 and 3.

Read the bits from left to right, starting with bit 7:

```text
S | D | R2 R1 R0 | three payload bits
```

- **S** is the sign: 0 for positive, 1 for negative, except for the special codes zero and NaR.
- **D** selects the range used to encode the scale. It is not another sign bit for the number.
- **R** is the three-bit regime field, read as an unsigned integer from 0 to 7.
- The payload holds a **characteristic C**, followed by a **fraction F** if there is room.

The regime determines how many bits the characteristic needs. Call that count $r$:

$$
r = \begin{cases} R & D=1, \\ 7-R & D=0. \end{cases}
$$

If $r$ is at most 3, take the first $r$ payload bits as the unsigned integer $C$. The remaining $p=3-r$ bits form the unsigned integer $F$. An empty field has value zero. Convert the fraction to a numerical value using

$$
f = \frac{F}{2^p}.
$$

For example, a three-bit fraction `100` means $4/8=0.5$. A two-bit fraction `10` means $2/4=0.5$ too.

If $r$ is greater than 3, all three payload bits belong to $C$. Append $r-3$ zeros on the right to obtain its full value, and use $f=0$. These extra zeros are a decoding rule; they are not extra stored bits.

The characteristic value $c$ is

$$
c = \begin{cases}
2^r-1+C & D=1, \\
-(2^{r+1}-1)+C & D=0.
\end{cases}
$$

For every finite, nonzero code, the linear takum value is

$$
e=(-1)^S(c+S), \qquad x=(1-3S+f)\,2^e.
$$

For a positive number, $S=0$, so this simplifies to the familiar form

$$
x=(1+f)\,2^c.
$$

Here, $1+f$ is the significand and $c$ is its binary exponent. Check `0x00` and `0x80` before applying these equations: they mean zero and NaR respectively.

#### Decode one, one half and two

**One, `0x40`:** split `01000000` into `0 | 1 | 000 | 000`. Here $r=0$, $c=0$, and $f=0/8=0$. Therefore

$$
x=(1+0)2^0=1.
$$

**One half, `0x38`:** split `00111000` into `0 | 0 | 111 | 000`. Here $r=7-7=0$ and $c=-(2^1-1)=-1$. Therefore

$$
x=(1+0)2^{-1}=\frac{1}{2}.
$$

**Two, `0x48`:** split `01001000` into `0 | 1 | 001 | 0 | 00`. Here $r=1$. The characteristic field is `0`, and the two fraction bits are `00`. Thus $c=2^1-1+0=1$ and

$$
x=(1+0)2^1=2.
$$

Notice how the boundary between characteristic and fraction moves. **The fraction does not always have three bits.**

#### Negative numbers

Negating a finite takum number uses the **two's complement of the entire code**: invert all eight bits, then add one, keeping eight bits.

```text
 1: 01000000
    10111111  invert all bits
-1: 11000000  add one
```

That gives `0xC0` for minus one. Using the direct formula above, its fields give $S=1$, $c=0$, $f=0$ and $e=-1$:

$$
x=(-2+0)2^{-1}=-1.
$$

Do not negate a number by changing only its top bit. For example, `0x48` is 2, but `0xC8` is minus one half. The code for minus two is `0xB8`.

The chip separates sign from magnitude before doing arithmetic. Its dashboard therefore shows the exponent of the **positive magnitude**. For minus one, that exponent is 0 because its magnitude is $1\times2^0$. This differs from the exponent in the direct negative-code formula just used.

#### Range and precision

Takum uses **tapered precision**: values near 1 have more fraction bits, while extreme values spend more of the code describing their scale.

- With $r=0$, three fraction bits remain.
- With $r=1$, two fraction bits remain.
- With $r=2$, one fraction bit remains.
- With $r\geq3$, no fraction bits remain in takum8.

There are 127 positive codes, 127 negative codes, zero and NaR. The smallest positive value is $2^{-239}$ (`0x01`), and the largest is $2^{239}$ (`0x7F`). The broad range comes with coarse spacing at its extremes; eight bits cannot store every number in between.

### Follow the addition mathematically

The chip follows the same broad steps as ordinary floating-point addition: decode, align, add or subtract, normalize, round, and encode.

For **1 + 1**, both operands decode to

$$
1=1.000_2\times2^0.
$$

The exponents already match. Adding their significands gives

$$
(1.000_2+1.000_2)2^0=10.000_2\times2^0.
$$

Normalization moves the binary point to leave one leading digit:

$$
10.000_2\times2^0=1.000_2\times2^1=2.
$$

The encoder therefore produces `0x48`, as decoded above. On the dashboard, a decoded significand is stored as an integer scaled by eight: 8 means $8/8=1$. The biased exponent is 255 for exponent 0, and 256 for exponent 1. These are ordinary internal integers, not takum codes.

For a fractional example, **1.5 + 1.5 = 3**:

$$
1.5=(1+4/8)2^0, \qquad 3=(1+2/4)2^1.
$$

Each input is `0x44` (`0 | 1 | 000 | 100`). The result is `0x4A` (`0 | 1 | 001 | 0 | 10`). The fraction field shrinks from three bits to two as the exponent grows, while still representing this answer exactly.

#### When the answer does not fit exactly

The encoder keeps eight bits and uses a **guard bit** and **sticky bit** to decide whether to round up. The guard is the next bit after the retained code. Sticky is 1 if any later discarded bit is 1. If the discarded part is exactly halfway, the retained code with an even last bit wins: **ties to even**.

For example, near 1 the adjacent representable values include 1 (`0x40`) and 1.125 (`0x41`). The exact sum $1+1/16=1.0625$ lies halfway between them, so this design returns 1 (`0x40`, whose last bit is 0).

Adjacent codes are not uniformly spaced across the whole range. The encoder rounds the expanded takum bit pattern. Overflow saturates to the largest finite magnitude; a nonzero result too small for the format saturates to the smallest finite magnitude. Exact cancellation returns zero. NaR propagates to the result.

### Linear and logarithmic takum are different

The [original takum paper](https://arxiv.org/abs/2404.18603) introduces logarithmic takum and also discusses the linear variant. The later [hardware codec paper](https://arxiv.org/abs/2408.10594) defines both explicitly.

Linear takum, used by this chip, scales a significand by a power of two. Logarithmic takum instead stores information about a logarithm, using powers of $\sqrt{\mathrm{e}}$, where $\mathrm{e}$ is Euler's number. Consequently, the same bits can mean different numerical values. For instance, positive `0x48` means **2 in linear takum8**, but $\sqrt{\mathrm{e}}\approx1.6487$ in logarithmic takum8.

All switch settings and expected answers in this guide use the linear interpretation.

### Further reading

- [Beating Posits at Their Own Game: Takum Arithmetic, Laslo Hunhold](https://arxiv.org/abs/2404.18603): the motivation, format design and original analysis.
- [Design and Implementation of a Takum Arithmetic Hardware Codec, Laslo Hunhold](https://arxiv.org/abs/2408.10594): linear and logarithmic definitions, decoding, encoding and rounding. The [version 4 HTML](https://arxiv.org/html/2408.10594v4) includes readable equations.
- [libtakum reference implementation](https://github.com/takum-arithmetic/libtakum): software implementations of takum arithmetic and conversions.
- [Tiny Tapeout specifications](https://tinytapeout.com/specs/): the chip interface and project requirements.

### Why there is only one set of switches

The calculator has memory, so the same switches can enter both numbers.

The first STEP saves the first number, called **A**. You can then change the switches without losing A. The second STEP saves the second number, called **B**.

After that, the calculator works from its saved copies. Moving the switches during the calculation does not change the answer being calculated.

### What happens during the 20 steps

The numbered lamps show the **last action completed**. For example, when lamp 10 is ON, the addition or subtraction has finished. The next STEP starts the following action.

The 20 pulses fall into six logical stages:

#### 1. Save the inputs — pulses 1 and 2

The calculator saves A, then B. Think of writing both numbers on a piece of paper before starting the calculation.

#### 2. Decode the numbers — pulses 3 to 6

The input codes are unpacked into parts that the arithmetic hardware can use:

- The **sign** says whether the number is positive or negative.
- The **significand** carries its main numerical digits.
- The **exponent** says how much to scale those digits using powers of two.

For instance, both 1 and 2 can use a significand of 1. Their exponents distinguish `1 × 2^0` from `1 × 2^1`.

Pulses 3 and 4 separate sign and magnitude. Pulses 5 and 6 decode the exponent and significand for each saved operand.

#### 3. Put the numbers into matching units — pulses 7 to 9

Before adding, both numbers need a common scale. This is similar to changing 1 metre into 100 centimetres before adding it to 25 centimetres.

The calculator puts the larger magnitude in operand bank A, finds the exponent difference, and shifts its significand into the common scale.

If the exponent difference is greater than six, the smaller operand cannot change the rounded takum8 answer. The **bypass** flag records that case, and the final selection uses the larger operand.

#### 4. Add or subtract — pulse 10

For numbers with the same sign, the calculator adds their magnitudes.

For numbers with opposite signs, it subtracts the smaller magnitude from the larger. That is how adding a negative number is handled.

For example, **1 + (−1)** produces zero.

#### 5. Put the answer into a standard shape — pulses 11 to 13

The calculator finds the first significant `1` bit, shifts the result, and adjusts its exponent to compensate. This is called **normalization**.

It changes how the answer is arranged internally, without changing the number it represents. For example, the result 2 can be written as `1 × 2^1`.

#### 6. Pack the answer back into eight bits — pulses 14 to 20

The calculator builds a takum code from the normalized result. It rounds when there are more useful digits than eight bits can hold, deals with special cases, applies the sign, and saves the final byte.

An exact rounding tie goes to the code whose last bit is 0. Nonzero values outside the available range are limited to the smallest or largest supported magnitude with the appropriate sign.

At pulse 20, **DONE** turns ON and the output pins hold the completed result.

### How to read the intermediate lights

The Wokwi diagram has labelled displays for the operand banks, decoded values, shared working magnitude, shift controls, encoder data and final result.

Each row is a binary number. The **highest-numbered bit is on the left**, and the **lowest-numbered bit is on the right**. A lit bit contributes its usual binary weight: bit 0 contributes 1, bit 1 contributes 2, bit 2 contributes 4, and so on.

Intermediate displays often use a different scale from the final output. Seeing `16` in a working register does **not** mean the final answer is sixteen.

For **1 + 1**, useful checkpoints are:

- After pulse **6**, both exponent displays read **255**, and both significand displays read **8**.
- After pulse **8**, the exponent difference is **0**.
- After pulse **9**, the working magnitude is **8**.
- After pulse **10**, the working magnitude is **16**.
- After pulse **11**, the normalization shift is **5**.
- After pulse **12**, the normalized working magnitude is **512**.
- After pulse **13**, the result exponent display reads **256**.
- After pulse **20**, the final result is **`0x48`**, meaning **2**.

Here is why those display values make sense:

- Decoded exponent displays use a **bias of 255**. Subtract 255 to get the actual exponent. So 255 means exponent 0, and 256 means exponent 1.
- Decoded significands are displayed **multiplied by 8**. A display value of 8 means a significand of 1.
- The normalized working magnitude is displayed **multiplied by 512**. A value of 512 means a normalized significand of 1.

The final example therefore represents `1 × 2^1`, which is 2.

### Why a display can change its meaning

This version shares hardware to reduce chip area. A working register is like a small whiteboard: a later stage can erase an old value and write something new in its place.

Use the numbered lamp to decide what its current contents mean:

- The **working magnitude** contains aligned data at pulse 9, the sum at pulses 10 and 11, and normalized data from pulse 12 onward.
- The **shift register** contains the normalization shift at pulses 11 to 15. From pulse 16 onward, only bits 2 to 0 describe the encoder's regime length; ignore bit 3 then.
- The **auxiliary register** holds the exponent gap at pulses 8 to 13, then characteristic and encoding information. At pulse 17, bits 6 to 0 are the provisional result code, bit 7 is the guard bit, and bit 8 is the sticky bit.
- The **exponent A register** is reused for the result exponent at pulse 13.

After pulse 7, operand banks A and B mean **larger magnitude** and **smaller magnitude**, rather than necessarily the original entry order.

Zero and NaR do not have ordinary decoded numerical fields. Ignore their exponent and significand displays. Likewise, when bypass is ON, do not interpret the shifted and normalized data as the final numerical answer: the final stage selects the appropriate saved operand instead.

### Why sharing hardware helps

Instead of giving every operation its own adder and storage, this design lets several operations take turns using one adder, one shifter and other shared logic.

That saves area, at the cost of taking more clock pulses. The calculator still performs the complete operation; it just does less work on each pulse.

The design uses 78 register bits. A register bit is one small piece of memory that stores either `0` or `1`.

### Current implementation status

This guide describes the resource-shared prototype. All 65,536 input combinations have passed local arithmetic and register-sequence checks. Local GF180 synthesis indicates area headroom for a single tile, but a successful full placement, routing and timing build is still needed before treating it as fabrication-ready. A 50 MHz operating speed has not been established.

## How to test

### First run in Wokwi

Use the resource-shared `diagram-one-tile.json` in the [Wokwi project](https://wokwi.com/projects/481910174976533505). Click the green simulation button, then press RESET once.

The **WAIT A** lamp should be ON and the final output should be zero. RESET clears the saved numbers and calculation, but it does not move the physical switches.

Enter A and press STEP once. Enter B and press STEP again. Press STEP 18 more times, finishing when lamp **20 DONE** turns ON. You can use **s** for STEP and **r** for RESET when the simulation has keyboard focus.

The complete gate drawing is large. If “Fit” makes the labels tiny, zoom in and pan to the indicator dashboard at the top of the diagram.

### Simple calculations to try

Reset before each example if you want every test to start from WAIT A.

- **1 + 1 = 2:** enter `0x40`, then `0x40`. Expect `0x48`.
- **1 + (−1) = 0:** enter `0x40`, then `0xC0`. Expect `0x00`.
- **0 + 1 = 1:** enter `0x00`, then `0x40`. Expect `0x40`.
- **One half + one half = 1:** enter `0x38`, then `0x38`. Expect `0x40`.
- **NaR + 1 = NaR:** enter `0x80`, then `0x40`. Expect `0x80`.

Every example uses the same sequence: first pulse saves A, second pulse saves B, and the remaining 18 pulses finish the calculation.

### Check that the inputs are saved

Load both operands, then change all eight switches while stepping through the calculation. The answer should still use the values captured on pulses 1 and 2.

### Check reset

Press RESET halfway through a calculation. The final output and saved registers should clear immediately, without another STEP pulse. The WAIT A lamp should turn ON.

Release RESET with STEP released, then begin again by entering A. Holding RESET while pressing STEP should keep the registers cleared.

### Start another calculation

After DONE, set the switches to the next A and press STEP. That begins the next calculation at pulse 1. Set the next B and press STEP again, then finish the remaining 18 pulses.

The output continues showing the previous completed result until the next DONE. That is intentional. RESET clears it if you want to begin with a blank result.

### If a result looks wrong

First check the numbered lamp. A calculation is complete only at **20 DONE**.

Then check that switch 1 was treated as bit 0, and that the input codes were taken from a **linear takum8** example. Remember that the output is a takum code, not an ordinary unsigned integer.

If the stage count is uncertain, press RESET and repeat the 1 + 1 example. You should finish with only result bits 6 and 3 ON.

## External hardware

### In Wokwi

The diagram includes the input switches, STEP and RESET buttons, stage lamps, intermediate-value indicators and final-result display.

These intermediate indicators are simulation aids connected to internal signals. They do not create additional chip pins.

### On the manufactured chip

The physical interface uses:

- **`ui_in[7:0]`:** the eight shared data inputs used to enter A and B.
- **`clk`:** one rising edge for each STEP.
- **`rst_n`:** reset; driving it low clears the calculation.
- **`uo_out[7:0]`:** the eight bits of the final takum8 result.

The bidirectional `uio` pins are unused and their output drivers are disabled.

A Tiny Tapeout development board or suitable external controller can supply the input bits, clock and reset and read the result. If using a physical button as a clock, it must be debounced so one press produces one clean rising edge. Use series resistors with external LEDs.

**The manufactured chip exposes the final result, not all of the Wokwi stage lights.** Viewing the intermediate registers on silicon would require an additional debug interface. The step sequence still works without those lights: count 20 clock pulses from reset to obtain the first result.
