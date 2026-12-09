<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is a 3-bit accumulator: a register that holds a running total `Q`, and on every rising clock edge adds the 3-bit input `A` to it.

```
Q <= (Q + A) mod 8      on each rising edge of clk
Q <= 0                  while rst_n is low
```

It is drawn gate by gate in Wokwi, with no Verilog. Each bit is one full adder plus one D flip-flop:

- **Propagate:** `P = A xor Q`
- **Generate:** `G = A and Q`
- **Sum:** `S = P xor Cin`, which goes to the flip-flop's D input
- **Carry out:** `Cout = G or (P and Cin)`, which feeds the next bit's `Cin`

The carries ripple from bit 1 (LSB) to bit 3 (MSB). Bit 1's carry-in is tied to 0. All three flip-flops share the project clock and are cleared together through an inverter on `rst_n`.

`COUT` (`uo[3]`) comes straight from the bit-3 adder. It is not stored in a flip-flop. It shows the carry of the addition that is waiting to happen, so it goes high when the **next** clock edge will wrap the total past 7. It changes as soon as you move a switch, without waiting for a clock edge.

Example with `A = 3`, starting from reset:

| After edge | Q (total) | COUT |
|-----------:|----------:|-----:|
| reset      | 0         | 0    |
| 1          | 3         | 0    |
| 2          | 6         | 1    |
| 3          | 1         | 0    |
| 4          | 4         | 0    |
| 5          | 7         | 1    |
| 6          | 2         | 0    |
| 7          | 5         | 1    |
| 8          | 0         | 0    |

## How to test

1. Select the project and hold `rst_n` low for a moment. `Q1`–`Q3` all read 0.
2. Set the addend on input switches 1–3 (`ui[0]` = A1 is the LSB, `ui[2]` = A3 is the MSB).
3. Clock the design slowly, with a few hertz or single steps. Each rising edge adds `A` to the total shown on `uo[0]`–`uo[2]`.
4. Watch `COUT` (`uo[3]`) light up one edge before the total wraps around.

Useful checks:

- `A = 1` makes it count 0, 1, 2, … 7, 0. `COUT` is high only while `Q = 7`.
- `A = 0` holds the total. `COUT` stays low.
- `A = 7` counts down by one each edge, because adding 7 is the same as subtracting 1 mod 8.

Inputs `ui[3]`–`ui[7]` and all `uio` pins are unused. Outputs `uo[4]`–`uo[7]` are tied low.

On the Tiny Tapeout demo board, `uo_out` drives the 7-segment display, so `Q1`, `Q2`, `Q3` and `COUT` appear as segments A, B, C and D.

## External hardware

None. The demo board's input switches and 7-segment display are enough. External LEDs on `uo[0]`–`uo[3]` make the binary total easier to read.
