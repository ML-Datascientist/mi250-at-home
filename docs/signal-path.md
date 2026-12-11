# Signal path: host to module

How PCIe, the reference clock (REFCLK), reset, power-good and the 3.3 V get from the host's
slots to one MI250 OAM on a bare Supermicro AOM-MCM-Q baseboard, over MCIO cables. Bench names
(POLLUX, OOG, ZONK, HYDRA, AMPHISBAENA, MITTEN) are in the [parts list](parts.md). Anything
taken from a spec, measured on a different connector or not checked says so.

## Terms used here

| Term | Meaning |
|---|---|
| **OAM** | OCP Accelerator Module: a GPU on a mezzanine card, and the Open Compute spec that defines it. |
| **UBB** | Universal Baseboard: the OCP spec for the carrier the modules plug into. The AOM-MCM-Q is one. |
| **Conn0, Conn1** | The module's two mezzanine connectors, as named in the OAM spec. |
| **GCD** | Graphics Compute Die, AMD's name for each of the MI250's two GPU dies. Each has its own PCIe x16 host link. |
| **GPU0** | The baseboard's site names, GPU0–GPU3, are board silk. This build uses GPU0. |
| **GPU0_R, GPU0_P** | The site's two MCIO connectors, named by their board silk. Reference designators: GPU0_R = **J1012**, GPU0_P = **J1011** (GPU1: J2012 / J2011). |
| **GCD-R, GCD-P** | My names for the die reached through the `_R` or the `_P` connector. |
| **Sidebands** | The non-lane signals on an MCIO cable: clock, reset, presence, SMBus. |
| **M-XIO** | The OCP M-XIO Base Specification v0.7, which assigns signals to MCIO positions (§7.1.2, x8). |
| **Band 1, band 2** | My names for MCIO positions 8–12 and 26–30, where M-XIO puts the sidebands. |
| **3.3 V** | The module's 3.3 V input (OAM P3V3). Not M-XIO's `3p3AUX_MGMT` position, which is a different pin. |

## The path, end to end

Each die gets its own x16 link over its own cable:

```
host x16 slot ── JiaWen card ──┬─ port ① (lanes 0–7, REFCLK, sidebands) ── P2 head ─┐
                               └─ port ② (lanes 8–15, REFCLK)            ── P3 head ─┴─ 124-pin trunk ── baseboard MCIO ── die
```

The card's ports are silked ① and ② (MCIO1 and MCIO2 in the vendor's drawing). P2 and P3 are
the cable maker's labels on its two 74-pin heads. The card buffers the slot's REFCLK to both
ports, but the P3 head carries lanes only, so only P2's REFCLK and sidebands reach the
baseboard.

| Die | Host card | Cable | Baseboard connector |
|---|---|---|---|
| GCD-R | OOG | HYDRA | **GPU0_R** (J1012) |
| GCD-P | ZONK | AMPHISBAENA | **GPU0_P** (J1011) |

- **P2 always goes to port ① and P3 to port ②.** Crossed, the heads swap the die's two lane
  halves. On this build's lane-reversed slot, the module still powered up and came out of
  reset, but that die got no PCIe port at POST. On a straight slot it might train x8 instead
  (not tried).
- **The card that supplies the power-good signal has to sit on GPU0_R**, whichever site
  holds the module ([below](#power-good-and-reset)).
- The two cards sit in the host's two riser x16 slots, held at Gen 3 (8 GT/s)
  ([host setup](host.md#bios)).
- **Both cards have to be in the same host.** The module takes one PCIe reference clock and
  one PERST# for both dies. This board routes the clock from the `_R` connector and PERST#
  from the `_P` connector ([notes 1 and 2](#sidebands-end-to-end)), so GCD-P's link runs on
  the clock that arrives over HYDRA.

## The host card

The cards are JiaWen PCIe x16 → dual MCIO-8i ([parts list](parts.md)). **OOG** (the card on
GPU0_R) has R17 lifted: the 33 Ω between the card's PERST# gate and port ① B11. Its
gate-side pad is where the host's PERST# gets read ([below](#whats-actually-wired-on-this-bench)).

## The MCIO connector

The baseboard end is an MCIO-124 (SFF-TA-1016): a 37-position port and a 25-position port in
one housing, with a divider wall and an off-centre key slot between them. "Port 1" and
"Port 2" are SFF-TA-1016's names. Port 1 feeds head P2 and Port 2 feeds head P3: the numbers
don't line up.

| | Positions per face | Long (ground) contacts at | Sideband positions (M-XIO) | Lane pairs per face |
|---|---|---|---|---|
| **Port 1** | 1–37 | 1, 4, 7, 13, 16, 19, 22, 25, 31, 34, 37 | band 1: 8–12, band 2: 26–30 | 8 |
| **Port 2** | 38–62 | 38, 41, 44, 47, 50, 53, 56, 59, 62 | none | 8 |

- Port 1 has the same layout as a complete 74-pin MCIO. These Y-cables take their sidebands
  from Port 1 only, on the P2 head. (SFF-TA-1016 is not a pinout; a different cable could
  route them differently.)
- One x16 needs one REFCLK and one PERST#, and Port 1 carries them. So a 124 serves one x16
  per cable. It can't feed two x8 links with their own clock and reset.
- Positions 10 and 28 are grounds on short contacts, so a by-eye count of the long ground
  contacts seems to skip them.
- **AC coupling:** the baseboard has a series capacitor on every host-transmit pair, at the
  connector's B face (seen at GPU1_P). The module-transmit pairs have none on the board, so
  those are on the module. The card and cable add none.

### Naming positions

Find the key slot (the notch in the divider gap). Port 1 is the wide group (37), Port 2 the
narrow one (25). **Position 1 is the outermost contact of Port 1**, at the end away from the
key slot. Numbers run inward: 1 → 37 at the key slot, then 38 → 62 out to the other end.
A*n* and B*n* face each other across the card. **B is the latch side** in my reading of the
spec's drawings; the text doesn't define it. This page never uses left/right: it inverts with viewpoint,
and the spec's own plug and receptacle drawings disagree on it.

The 74-pin heads have no key slot, so nothing on the head marks pin 1. Here it's **defined by
continuity**: head pin 1 is the end that trunk position A2 reaches. P2 maps straight through
(trunk Port 1 position *n* ↔ head position *n*). P3 takes trunk Port 2's eight lane pairs in
order (trunk 39/40 → head 2/3, …, trunk 60/61 → head 35/36). Both of HYDRA's heads were
checked this way, and AMPHISBAENA's P2.

Because "A11" can mean several different things along one chain, I prefix every position
with its element (my convention):

| Prefix | Element |
|---|---|
| `E-` | the host card's PCIe edge fingers (standard PCIe card-edge numbering, unrelated to MCIO numbering) |
| `M1-`, `M2-` | the host card's ports ① and ② |
| `P2-`, `P3-` | the cable's 74-pin heads |
| `T-` | the cable's 124-pin trunk |
| `J1012-` etc. | a baseboard receptacle, by reference designator, numbered as on the board silk |

**Two rules make the MCIO part of the chain self-checking.** Port 1 positions keep their
number at every hop. **The faces flip exactly once, inside the cable** (head B*n* ↔ trunk
A*n*, and the reverse; I call this "the flip"). At each mating the letters match: card B ↔
head B, trunk A ↔ baseboard A (the trunk-to-silk match was checked by photo of the latch
side). For example, PERST# runs **E-A11 → card gate → M1-B11 → P2-B11 → T-A11 →
J1011-A11**. (E-A11 → M1-B11 is card-edge numbering, not a face flip.)

## Sidebands, end to end

Signal names are M-XIO's, shortened (`REFCLKA_Dp/Dn` → REFCLK±, `PERSTA_N` → PERST#,
`CBL_PRESA_PESTIA_N` → CBL_PRES). The AOM-MCM-Q predates M-XIO, so where its own use of a
position differs, the table says so. "Carried" means buzzed end to end on HYDRA; AMPHISBAENA
is the same part and carries GCD-P fine in service, but hasn't been buzzed pin by pin. The end
lanes and spot-checked interior lanes map straight through, and both links train x16.
Landings are at GPU0 unless noted; POLLUX covers GPU0_R's A-face pads.

| Card position | M-XIO signal | Cable | Baseboard landing |
|---|---|---|---|
| M1-B8, M1-B9 | SMBus SCL, SDA | carried | the baseboard's FRU EEPROM, nothing on the module; J1012-A8/A9 by the flip (pads under POLLUX, not probed) |
| M1-A9 | `3p3AUX_MGMT` | carried | J1012-B9: reads megohms to ground; not traced |
| M1-A11, M1-A12 | REFCLK± | carried | B11/B12 on both connectors, a DC-coupled pair (note 1) |
| M1-B11 | PERST# | carried | J1011-A11 (note 2) |
| M1-B12 | CBL_PRES | carried | J1012-A12 → HOST_PWRGD (note 3) |
| M1-A29 | USB2+ | carried | **J1012-B29: the board's PERST# enable** (note 4) |
| M1-B30 | FLEXIO_6A; on this card, the R75/LED2 net | carried | **J1012-A26/A27/A29/A30: the site's 3.3 V** (note 5) |
| others | FLEXIO, USB2− | some carried | not used by this build |

1. **REFCLK:** traced from J2012-B11/B12 to Conn0 F45/F46 at GPU1. At GPU0 the pads show the
   same matched pair (about 6 kΩ to ground, no capacitors) but weren't traced. Where the `_P`
   connector's pair goes hasn't been traced.
2. **PERST#** is routed only on GPU0_P and GPU1_P. Traced at J2011-A11; at GPU0, checked live
   at the PERST# buffer's input.
3. **CBL_PRES** lands at J1012-A12 by the flip; the path from card to buffers was measured, but
   the pad is under POLLUX and wasn't probed. GPU0_R is the only `_R` connector where it's
   used. J1011-A12 is also a pad; not traced.
4. **J1012-B29** carries the enable for the baseboard's PERST# and PWRBRK# buffers out to the
   card ([below](#power-good-and-reset)). A stock card's A29 has a 50 Ω shunt to ground on
   this net. With one module the enable is low anyway. With four, a stock card would load
   it: the enable is a 74LVC1G08 output, and 3.3 V into 50 Ω asks for about 66 mA, well
   beyond what that part is specified to drive (my estimate, not tested).
5. **3.3 V:** band 2 on the A face of each `_R` connector is commoned and tied to that site's
   3.3 V (measured at J2012). Each site's `_R` connector carries only its own site's 3.3 V,
   measured at all four sites. The `_P` connector's band 2 is bare. Only one cable conductor,
   M1-B30, carries it.

## Feeding 3.3 V over the cable

This bench fed the 3.3 V through the host card for its first months: a lead soldered to the
MCIO-side pad of the card's LED2, on the M1-B30 net (first on an identical card, then OOG).
That fed GPU0 through the cable and band 2 of GPU0_R, and the module came up at once:
MODULE_PWRGD, then held in reset ([power](power.md#current-at-each-stage) for the current).
The feed later moved to C53 ([below](#whats-actually-wired-on-this-bench)), so that the 3.3 V
goes straight into the baseboard instead of through the host card and cable.

- **The card connects slot +3.3 V to M1-B30 through R75** (about 9.2 kΩ across the pads;
  the part is unmarked), with LED2 and R4 (329 Ω) in series across it. LED2 lights when the
  host is on and the module's 3.3 V isn't.
- **Replacing R75 with 0 Ω** would bring the 3.3 V up with the host, with no separate feed.
  This bench didn't try it: the 3.3 V, and with it HOST_PWRGD, would come up whenever the
  host does, whether or not 54 V is there
  ([sequencing](sequencing.md#where-this-build-departs-from-the-spec)).
- **With four modules, each site needs its own feed**, through its own `_R` cable or on the
  board. The on-board equivalents of C53 at GPU1–GPU3 haven't been identified.

## Power-good and reset

The baseboard has no CPLD, no sequencer and no power converters, and nothing on it makes the
3.3 V. Most of its logic is three sets of 74LVC1G126 3-state buffers. Each buffer runs from
its own site's 3.3 V, so nothing passes into a module that isn't powered.

| Buffers (one per site) | Signal → Conn0 pin (silk) | Enabled when |
|---|---|---|
| U50–U53 (U53 = GPU0) | HOST_PWRGD → **D1** | the site's 3.3 V is up (enable tied to its own supply) |
| U5022–U5025 (U5022 = GPU0) | PERST# → **H1** | **all four sites** report MODULE_PWRGD |
| U5018–U5021 | PWRBRK# → **J3** | **all four sites** report MODULE_PWRGD |

- **HOST_PWRGD takes care of itself.** On the host card, R74 (10 kΩ to slot +3.3 V) pulls
  up M1-B12. Over GPU0_R that line becomes the common input to all four HOST_PWRGD buffers.
  So HOST_PWRGD asserts once the host is on **and** that module's 3.3 V is up. Conn0 D1 is a
  buffer output, so a 3.3 V source on it fights the buffer.
- **PERST# never gets through with fewer than four modules.** The PERST# and PWRBRK#
  buffers share one enable, an AND of all four sites' MODULE_PWRGD, which also leaves the
  board at J1012-B29. This is traced on the board but has never been seen working, because
  that takes four modules. With one module the enable stays low, and a 100 kΩ pull-down
  holds H1 in reset. PWRBRK# needs no drive: with its buffer disabled, J3 reads 3.2 V on the
  seated module, which pulls it up itself.
- **So reset is driven by hand, at test point TP1049.** That's the GPU0 PERST# buffer's
  output side. The disabled buffer is high-impedance, so the drive only fights the
  pull-down. Driving the buffer's input does nothing. The drive circuit:
  [MITTEN](mitten.md#perst).

## Module pins

Each mezzanine connector is a grid of rows A–L (no I) by columns 1–64.

**There are two coordinate systems, and they disagree.** The OCP pin map is drawn as a
top-down view of the **module**. The baseboard's footprint is its mirror image, and the board
silkscreen letters its own rows. Columns match, rows don't:

```
silk:  A  B  C  D  E  F  G  H  J  K  L
map:   L  K  J  H  G  F  E  D  C  B  A
```

- Row F is the same in both.
- The outer rows (A, B, K, L) have no positions 1, 2, 63 or 64: those corners are chamfered.
- ⚠ **Anything quoting an OAM pin has to say which system it uses, and most sources don't.**
  Silk H1 is PERST#; map H1 is HOST_PWRGD. I probe by the silk.

**Mezzanine pins on this page use silk coordinates**, because that's what's printed on the
board.

| Signal | Connector | Map | Silk | Direction | Used for |
|---|---|---|---|---|---|
| P3V3 (3.3 V) | Conn0 | C1, C2 | J1, J2 | into module | Fed from outside ([power](power.md#33-v)) |
| HOST_PWRGD | Conn0 | H1 | D1 | into module | Tells the module to start its regulators |
| MODULE_PWRGD | Conn0 | H2 | D2 | out of module | The module's regulators are up |
| PERST# | Conn0 | D1 | H1 | into module | PCIe reset ([sequencing](sequencing.md)) |
| PWRBRK# | Conn0 | C3 | J3 | into module | Power brake |
| REFCLK± | Conn0 | F45, F46 | F45, F46 | into module | The PCIe reference clock |
| LINK_CONFIG[4:0] | Conn1 | row F | row F | strap | [Topology ID](topology-id.md) |
| P48V (54 V here) | Conn0 | H59–64, J61–64, K59–62, L61–62 | D59–64, C61–64, B59–62, A61–62 | into module | Main power, 16 pins ([power](power.md#54-v)) |

Sources: the OCP OAM pin map and pin list, rev 1.0, and the OAM Design Specification v1.5.

- **The second die's x16** is on Conn1: rev 1.0 of the map puts a second PCIe link there,
  SerDes 7. This board routes it to a host MCIO (both dies enumerate), but I haven't traced
  its pins.
- **THERMTRIP#** (Conn1, silk J64): the spec releases a latched thermal trip only when the
  baseboard power-cycles the module's input voltages. So PERST#, HOST_PWRGD or a host
  reboot won't clear it.

## What's actually wired on this bench

**One 6-pin JST-XH header at the GPU0 corner.**

| Pin | Wire | Connects to | Purpose |
|---|---|---|---|
| 1 | white | 220 kΩ to the + pad of C108, an empty 54 V bulk-capacitor footprint | 54 V rail sense |
| 2, 3 | black | C108's − pad and a ground lug | ground and return |
| 4 | green | OOG's R17 gate-side pad, through 8.2 kΩ | host PERST#, read by the controller |
| 5 | purple | TP1049 | module PERST# |
| 6 | orange | C53, hot end | the 3.3 V feed |

The header goes to the controller ([MITTEN](mitten.md)) over one straight-through cable. Pin 4
also branches off at the header, through a short stub and a separate cable, to OOG's R17 pad.

**The 3.3 V feed at C53**, U53's decoupling capacitor ([power](power.md#33-v)).
The capacitor's hot end is continuous with U53's supply pin and with U5022's, and isn't
connected to the neighbouring site's buffer (U52) or the capacitor beside it. With it on, the
3.3 V can be read live at U5022's supply pin or the upstream pad of the resistor for the LED
silked `gpu0` (the site's MODULE_PWRGD indicator).

**The topology strap** at R1050 and R1053: [topology ID](topology-id.md#as-built).

## Measurement traps

- ⚠ **Counting MCIO positions from the divider.** It's natural at the bench; on Port 1, "the
  *N*th from the divider" is position **38 − *N***. Counting the wrong way makes band-2
  contacts look like REFCLK.
- ⚠ **Unplugging P2 to test the lanes tests the sidebands instead.** P2 carries all of a
  cable's sidebands. On GPU0_R that includes the clock and the power-good source, so with
  that P2 out the 3.3 V still comes up but the module never does, and the result says nothing
  about the lanes.
- ⚠ **Conn0 H1 looks disconnected when the 3.3 V is off.** With the buffer unpowered, H1
  reads as a lone 100 kΩ pull-down, as if PERST# went nowhere. It is connected, and only
  shows it when powered.
- ⚠ **With the host on, the host card cabled to GPU0_R and the 3.3 V unfed, the module's
  3.3 V read 1.31 V, not 0** (once, on the identical card, before the C53 feed). That's slot
  +3.3 V bleeding through R75, with R4 and LED2 across it, not a feed.
