# Power (54 V and 3.3 V)

The MI250 runs from two inputs here: 54 V for its main power and a 3.3 V standby rail. This page
covers what the spec asks of them, how this bench supplies each one, and what the module draws.
The order they come up in is in [sequencing](sequencing.md).

## What the OAM spec asks for

- **Three input rails, all marked Required:** P48V (16 pins), P12V1 (5 pins, up to 50 W) and P3V3
  (2 pins, up to 5 W) (OAM v1.5, Table 4). The spec calls P3V3 a main rail, available in S0 only.
- **Tolerances:** 44–60 V on P48V and 3.3 V ±10 % on P3V3 (OAM v1.5, Table 5; Table 4 gives
  44–59.5 V). The baseboard spec gives 48.0–54.0 V as the nominal operating band (UBB v0.42 §5.5.2).
- **Up to 350 W on a 12 V input, 700 W on 48 V or 54 V** (OAM v1.5 §8.4.1).
- **The baseboard should support short peaks above TDP.** The spec's example runs from 2 × TDP for
  20 µs down to 1.1 × TDP for 20 ms (OAM v1.5 §8.4.2, Table 6).
- **All input rails are in spec before HOST_PWRGD**, in no order against each other
  ([sequencing](sequencing.md#what-the-oam-spec-asks-for)).

## What this build found

- **No 12 V.** This baseboard has no copper behind the module's 12 V pins, and the module runs
  without it. Other owners report the pins unconnected on an MI250 and an MI250X.
- **The 500 W package cap holds on 54 V alone.** 500 W is the highest cap the driver offers
  (AMD lists the MI250 at 560 W peak). At that cap the wall read 526.5 W for 10 minutes with no
  sag on the rail.
- **No bulk capacitance added** beyond what the baseboard carries. No load tried needed more.
- **54.9 V works.** It's above the UBB's nominal band and inside the module's 44–60 V range.
- **3.3 V has to be fed from outside.** Neither the module nor this baseboard makes it. The board's
  HOST_PWRGD and PERST# buffers run from it too, so with it dark the module stays off.
- **3.3 V needs very little:** about 114–116 mA running, flat from idle to the 450 W cap.

## Draw by state

Measured at the 54 V rail unless marked AC. AC is at the supply's wall plug, without the cooling
fan unless noted.

| State | Draw |
|---|---|
| 54 V up, 3.3 V dark, module off | 0.1–0.16 W |
| Host on, module held in reset | 38–41 W (0.7–0.75 A at 55 V) |
| Back in reset after running | about 46 W (one reading) |
| Out of reset, strap at TID 2 ([topology ID](topology-id.md)), both links up | ~196 W AC, flat over 33 min (one run) |
| Stalled: PERST# released before or with power-up | ~90 W, with the stock strap (TID 16) on an earlier setup |
| Stalled: out of reset with fewer than two host links | 146–150 W AC |
| Both dies bound by the driver, idle, xGMI link power-down at its default | 132.5 W AC; 159 W with the fan |
| Both dies bound by the driver, idle, xGMI link power-down held off (how I run it) | ~203–204 W AC, with the fan |
| Two-die GEMM, 450 W package cap | 498 W AC, with the fan |
| Two-die GEMM, 500 W package cap | 526.5 W AC, held 10 min |

## 3.3 V standby

The controller ([MITTEN](mitten.md#the-33-v-feed)) makes the 3.3 V from USB 5 V with an LDO,
and enables it only once 54 V is in range ([sequencing](sequencing.md), step 4). It's fed at the
hot end of C53, at GPU0 ([signal path](signal-path.md#whats-actually-wired-on-this-bench)).

### Current at each stage

Module current only.

| State | 3.3 V current |
|---|---|
| 3.3 V up, host off (no HOST_PWRGD) | 45–47 mA |
| Host on, module's regulators up, still held in reset | about 120–125 mA, within 0.1–0.2 s of host power-on |
| Released and running | about 114 mA |
| Running, idle or at the 450 W package cap | about 116 mA |
| Host sent to off with the module held in reset | falls back to about 48 mA |

## 54 V

### The baseboard pigtail

Half of a Supermicro **CBL-PWEX-1280**: a factory-crimped male-terminal 2 × 5 Micro-Fit 3.0 plug
and ten 16 AWG conductors. **The purple row is +54 V and the black row is ground.** With the
baseboard header's latch on top, row A (my name; the silk has none) is the top row and is +54 V.

### Harness

Copy this at your own discretion. I make no claims about its safety.

```
wall ── PSU (Dell MPS1000, 54.9 V) ── its cut output cord ─┬─ 4 × +54 V ──► [+54V-IN bar]
              ▲ enable: B6 to return, via switch + relay    ├─ 4 × return ──► [RTN bar]
                                                            └─ earth (B3) ──► [GND bar]
[+54V-IN] ── 10 AWG ── 15 A DC breaker ── 10 AWG (through the Hall sensor) ── [+54V-OUT]
[+54V-OUT] ── 5 × purple 16 AWG ──► baseboard 54 V header, A row
[RTN]      ── 5 × black  16 AWG ──► baseboard 54 V header, B row
[GND] ── PSU chassis earth   (earth only: nothing functional lands here)
```

The only return-to-earth bond is the host's chassis strap to a ground lug on the baseboard, so
there's no second one at the bars.

The supply's pinout and enable are at the [end of this page](#the-supply-dell-powerconnect-mps1000).

### Bars, breaker, terminations

| Bar | Lands |
|---|---|
| **+54V-IN** | the cord's four +54 V conductors, and the breaker link |
| **+54V-OUT** | the breaker link, and five purple pigtail conductors |
| **RTN** | the cord's four returns, and five black pigtail conductors |
| **GND** | the cord's earth/shield, and frame bonds. Earth only. |

- **Breaker:** a DIN-rail DC breaker, 15 A C-curve, 250 VDC, rated for isolation, on the +54 V
  line only. Cage-clamp terminals, so ferrules, not ring lugs. Links are 10 AWG.
- **Bars:** enclosed screw-terminal bars, one ferruled conductor per terminal.
- **Current sense:** a WCS1800 Hall sensor is threaded on the breaker → +54V-OUT link, where the
  whole rail current passes.

## The supply: Dell PowerConnect MPS1000

54 V / 18.52 A / 1000 W on the nameplate, fixed output. It reads **54.9 V with no load**. Dell
rates it for a 1.0 A minimum load, but it held steady at 0 A.

**Output connector pinout.** Measured. Dell doesn't publish it, so **the A1–B8 labels are mine.**
Look at the male header on the PSU face with the latch on top. Row A is the top row, nearest the
latch, and columns 1–8 run left to right. Seen from the mating end of the cord's plug, the columns
read mirrored. The cord is straight-through, so the same nets hold at the cut end.

```
        ┌─ latch ─┐
  A:   A1 A2 A3 A4 A5 A6 A7 A8
  B:   B1 B2 B3 B4 B5 B6 B7 B8
```

| Pin(s) | Net | Notes |
|---|---|---|
| A3, A4, A5, B5 | **+54 V** | |
| A6, A7, A8, B8 | **return** | |
| B3 | chassis earth | The only pin connected to the case. Frame bond only, never load current. |
| B6 | **enable, active low** | ~5.2 kΩ pull-up to 5 V inside. On below ~2.23 V, off above ~2.92 V. It's a level, not a latch. |
| B7 | load-dependent output | Rises with load, roughly 0.26 V/A (uncalibrated). Not needed to enable. |
| A1, B1, B2, B4 | floating | |
| A2 | no conductor in the cord | |

**Turning it on.** Pull B6 to return and the rail comes up: a wire, 1 kΩ and 2.2 kΩ all worked.
Don't strap B6 to B7 instead: B7 rises with load, and above about 6.5 A the supply shut off for a
moment (3 of 3). On this bench B6 goes to return through two contacts in series:

- **An enable DIP switch** (on = rail on).
- **The normally-closed contacts of a small signal relay** (Fujitsu RY5W-K), which lets the
  controller power-cycle the rail with nobody at the bench ([MITTEN](mitten.md#54-v-sense-relay-and-hall)).

**A 51 ms open cycles the rail** (the shortest tried). The output drops about 100 ms after the
open starts and stays off about 128 ms even if the enable has closed. After a longer open it
restarts about 111 ms after the close. From enable to ≥ 46 V takes about 150–170 ms.
