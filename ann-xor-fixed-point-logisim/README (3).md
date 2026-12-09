# 2-4-2 Neural Network (ExOR / ExNOR) in Logisim

A hardware implementation of a small artificial neural network that computes **ExOR** and **ExNOR**, built entirely in [Logisim](http://www.cburch.com/logisim/) using **fixed-point arithmetic** and a **piecewise-linear (PLAN) approximation of tanh**.

Course project for **ECE551 VLSI Sub-system Design**, M.Tech VLSI, Microelectronics and Semiconductors, Ahmedabad University (Monsoon 2026).

**Authors:** Aditya Khuttan, Krishnan Mudaliar (Group 26)

---

## Overview

Computing tanh directly in hardware is expensive because it needs exponentials and a division. This design replaces it with a 25-segment piecewise-linear approximation. Section endpoints are stored in look-up ROMs, and every section width is a power of two, so the interpolation division becomes an arithmetic right shift.

The network is the classic two-layer XOR solution:

- 2 inputs: `x1`, `x2`
- 4 hidden neurons: `Y1` to `Y4`
- 2 output neurons: `Y5` (ExOR, fed by Y1 and Y2) and `Y6` (ExNOR, fed by Y3 and Y4)
- Every neuron computes `tanh(w1·in1 + w2·in2 + b)`

## Fixed-point formats

`FXP(m,k)` is a signed two's-complement number with `m` integer bits (including sign) and `k` fraction bits.

| Signal | Format | Bits |
|---|---|---|
| Network inputs, neuron outputs | FXP(2,10) | 12 |
| Weights and biases | FXP(6,10) | 16 |
| Product (input x weight, internal) | FXP(8,20) | 28 |
| Sum of products (internal) | FXP(10,20) | 30 |
| tanh PLAN input (neuron sum) | FXP(6,10) | 16 |

Products are kept at full precision and truncated only once per neuron. Ten fraction bits (resolution about 0.001) is finer than the error of the 25-segment approximation, so more fraction bits would not noticeably improve the result.

## Design hierarchy

Built bottom-up; each module was tested alone before being used in the next.

| Circuit | Purpose |
|---|---|
| `smul` | Signed fixed-point multiplier (sign-extend both operands to 28 bits, multiply, keep low 28 bits) |
| `tanh_plan` | tanh by 25-segment PLAN: segment ROM, four look-up ROMs, two subtractors, multiplier, shifter, adder |
| `neuron` | One neuron: 2 x `smul`, adders, shifter, `tanh_plan`. Weights are input pins, so one design is reused six times |
| `main` | Complete 2-4-2 network: 6 x `neuron`, 18 weight/bias constants, input pins `x1`, `x2`, output pins `Y5`, `Y6` |

### tanh PLAN highlights

- **Segment finder:** every breakpoint is a multiple of 0.125, so the segment number depends only on the upper nine bits `X[15:7]`. A 512 x 5-bit ROM returns it directly, replacing 24 comparators and a priority encoder. It was checked against the comparator method for all 65,536 inputs.
- **Interpolation:** `y = yi + (yi+1 - yi)·(x - xi) / (xi+1 - xi)`, with the division done as a right shift by `SH = 10 + log2(width)`.
- **No clamp logic:** in the first and last segments `yi = yi+1`, so the output holds at -1 / +1 beyond the table range.
- **Table:** 25 segments covering x = -16 to 21.25. Starting from 21 sections from the course PLAN procedure, four breakpoints (±0.625, ±0.875) were added where the first-layer sums of Y1 and Y2 fall, which cut the worst-case error from 0.056 to 0.016.

| PLAN table | Segments | Worst output error (0/1 inputs) |
|---|---|---|
| threshold 10 | 10 | 0.285 |
| threshold 1 | 21 | 0.056 |
| threshold 1 + 4 added breakpoints (**used**) | 25 | 0.016 |
| threshold 0.2, min step 1/16 | 34 | 0.017 |

## Results

Network outputs in fixed-point hardware compared with floating point:

| x1 | x2 | Y5 ExOR (FXP) | Y6 ExNOR (FXP) | Y5 (float) | Y6 (float) |
|---|---|---|---|---|---|
| 0 | 0 | 0.0156 | 1.0000 | -0.0020 | 1.0000 |
| 0 | 1 | 0.9980 | 0.0000 | 0.9996 | 0.0000 |
| 1 | 0 | 0.9980 | 0.0000 | 0.9997 | 0.0000 |
| 1 | 1 | 0.0156 | 1.0000 | -0.0024 | 1.0000 |
| 0.98 | 0.02 | 0.9980 | 0.0000 | 0.9995 | 0.0000 |
| 0.02 | 0.98 | 0.9980 | 0.0000 | 0.9994 | 0.0000 |

The classification is correct for all six inputs. For equal inputs, Y5 is 0.0156 rather than about 0, a small residual of the PLAN approximation in the first layer; it is still a clear logical 0.

## How to run

1. Install [Logisim](http://www.cburch.com/logisim/) (Logisim-evolution also works if it opens the file).
2. Open `GroupNo26.circ`. The `main` circuit is the complete network.
3. Use the **Poke tool** to set `x1` and `x2` as 12-bit FXP(2,10) values, for example `0x000` for 0 and `0x400` for 1.0.
4. Read `Y5` and `Y6` on the output pins. Probes show `S` (tanh input) and `Y` (tanh output) for every neuron.

Expected outputs:

| x1 | x2 | Y5 | Y6 |
|---|---|---|---|
| `0x000` | `0x000` | `0x010` | `0x400` |
| `0x000` | `0x400` | `0x3fe` | `0x000` |
| `0x400` | `0x000` | `0x3fe` | `0x000` |
| `0x400` | `0x400` | `0x010` | `0x400` |

## Repository contents

```
.
├── GroupNo26.circ              # Logisim project (main = complete network)
├── docs/
│   └── GroupNo26_report.pdf    # Full technical report
├── README.md
└── .gitignore
```

The full report covers the weight table (FXP(6,10) hex values), the complete PLAN look-up table, per-module tests, and the per-neuron results for all six test inputs.

## Tools

Logisim, fixed-point arithmetic (two's complement), piecewise-linear function approximation, ROM-based look-up tables.
