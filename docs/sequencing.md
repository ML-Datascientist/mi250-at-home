# Sequencing

## Power-up recipe

200+ boots working, with the riser slots capped at Gen 3.

| # | Step | Depends on | How it's applied | Controlled by | Pass / fail sensor | Notes |
|---|---|---|---|---|---|---|
| 1 | Module PERST# held low | | Clamp transistor on TP1049, plus the baseboard's 100 kΩ pull-down | Controller | Fail: with PERST# already released at power-up, the module stalled at ~90 W and didn't enumerate (seen twice) | |
| 2 | Host off | | OS shutdown or BMC power off | BMC | | |
| 3 | 54 V rail up | Step 1 | Breaker closed, supply AC on, enable closed | Enable switch, or the AC smart plug when run remotely | 54.9 V at the bars. Until step 4: 0.1–0.16 W DC, all LEDs dark | Closing the breaker first, while the supply is off, is our choice |
| 4 | 3.3 V rail up | Rail ≥ 45 V for 200 ms | LDO enabled from the 54 V sense line | Controller, with a hardware interlock | 45–47 mA on the 3.3 V rail | The spec only asks for both before HOST_PWRGD. 54 V first is our choice, as are the 45 V, 200 ms and 40 V drop-out figures. |
| 5 | Host power on | Steps 3 and 4 | BMC `chassis power on` | BMC | Host starts POST | Our script waits 2 s after step 4 |
| 6 | HOST_PWRGD asserts | 3.3 V rail up and slot +3.3 V on | Automatic, through the host card and baseboard buffer | Hardware | The 3.3 V rail rises to about 120 mA within 0.1–0.2 s of step 5 (controller threshold 90 mA) | |
| 7 | Module regulators start, MODULE_PWRGD asserts | Step 6 | Automatic | Module | gpu0 LED green, two blue LEDs on the module, 38–41 W DC | |
| 8 | Host releases slot PERST# | POST reaches link training | Automatic | Host BIOS | Controller logs the rise, about 28 s after step 5 | |
| 9 | Module PERST# released | Step 7 done ≥ 100 ms earlier (OAM spec), then the rise in step 8 | One clean edge at TP1049, from a hardware interrupt | Controller, in `follow` mode | Controller logs one release. Release delay: 0 ms works. In one run each, 250 ms worked, 500 ms stalled both dies and 1000 ms lost both ports. | Typically 0.12 ms after the host's edge, about 15 ms if the interrupt is missed |
| 10 | Both host links train | Step 9, root ports waiting at POST | Automatic | Host and module | Both up within about 1/3 s of step 9: +0.331 s worked, +0.344 s stalled. Without the fan, 188–199 W AC with both links and 146–150 W AC with fewer than two. | Window measured at 2.5 GT/s. Margin at Gen 3 not measured. |
| 11 | Dies finish start-up, OS confirms | Step 10 | Automatic | Module | Both root ports present, `DLActive` set, 8 GT/s x16, both dies `1002:740c`, `TOPOLOGY_ID` 2, the driver binds both | |

A stalled die needs a rail cycle and a fresh host boot.

## Power-down

1. The workload stops and its GPU memory finishes freeing. Unbinding 2 s after killing a large job
   hung the unbind once.
2. `amdgpu` is unloaded.
3. Link Disable is set on both root ports, with the module still up:
   `setpci -s <port> CAP_EXP+0x10.w=0010:0010`
4. The enable goes off. As the rail falls, the controller clamps PERST# and then turns the 3.3 V
   rail off at about 40 V.
5. Once the rail is dark, Link Disable is cleared (`setpci -s <port> CAP_EXP+0x10.w=0000:0010`),
   because the next power-up needs both links free to train.

## What the OAM spec asks for

Power-up, from OAM v1.5 §8.5 (Figure 35 and its notes) and the baseboard side in UBB v1.5
§6.1.11:

1. **All input rails in spec first:** 48 V (54 V here), 12 V and 3.3 V (P3V3). The notes don't
   order them against each other, and the figure draws them ramping together.
2. **The baseboard asserts HOST_PWRGD,** the enable for the module's regulators.
3. **The module ramps its own regulators.** The reference clocks start during the ramp.
4. **The module asserts MODULE_PWRGD** when its rails are in spec.
5. **The baseboard should tri-state the module's single-ended inputs until MODULE_PWRGD,**
   apart from the ones the sequence needs.
6. **PERST# is released at least 100 ms after MODULE_PWRGD.** This is the only timing figure.
7. **WARMRST# (optional) is released with or after PERST#.**

Power-down is Figure 36, which has no notes or timings: PERST# and WARMRST# go low first, then
the reference clocks stop, then HOST_PWRGD, the module's rails, MODULE_PWRGD and the input
rails fall.

In the UBB reference design a CPLD holds the power-sequence state machine and fans the host's
PERST#, warm reset and power-brake out to the modules (UBB v1.5 §6.4.1, §6.4.3).

## What this build found

- **The baseboard passes the host's PERST# only when all four sites report MODULE_PWRGD.** That
  is traced on the board (an AND of the four signals enables the PERST# buffers), and it was
  never seen passing, because that takes four modules. With one module the buffer stays
  disabled, so the module sits in reset whatever the host does. That is the
  only reason this build drives PERST# itself: a small controller ([MITTEN](mitten.md)) drives
  the module side of the PERST# buffer directly and times it off the host's own PERST#.
  HOST_PWRGD needs no help: the baseboard's own buffer asserts it.
- **Nothing on the baseboard makes the 3.3 V rail.** It has to be fed from outside.
  The controller brings it up only once 54 V is in range.
- **PERST# has to be low when power comes up** (step 1).
- **Both host links must be up within about 0.33 s of the PERST# release.** If they aren't, both
  dies stall and stay stalled, whichever link was late. A late link trains normally and stays
  up, but by then both dies have stalled. With a port missing, both dies stalled in 30 of 30
  tries. This is with the topology strap used here.
- **So the release has to land while the host is in link training at POST.** Releasing on the
  host's own PERST# rise does it (steps 8 to 10).
- **The host has to POST with the module out of reset.** Root ports for these slots exist only
  if their links trained during POST, and a module power cycle with the host up leaves the
  module's PCIe switch unconfigured. Every power-up therefore goes through a host POST.
- **A PCIe hot reset doesn't restart the dies** (four tries). PERST# and a rail cycle do. So a
  secondary bus reset or `remove` + `rescan` shouldn't recover a stalled module, though neither
  was tried on one. An endpoint hot reset also kills the die's PCIe function until the next
  PERST#.
- **On power-down, the links are disabled before the rail is cut.** Without that, all 11 cuts
  in one session logged AER errors, two of them fatal and contained by DPC. With it, no routine
  cut has logged one.

## Where this build departs from the spec

| Spec item | Here | Effect |
|---|---|---|
| 1. Rails in spec before HOST_PWRGD | Met by the order of operations: 54 V, then 3.3 V, then host power-on. No 12 V is supplied. | HOST_PWRGD isn't gated on 54 V by any hardware. With the host already on, it asserts as soon as the 3.3 V rail is up. |
| 3. Reference clocks | Run from the host whenever it's on, not gated to the module's ramp | None seen |
| 5. Tri-state inputs | Not met. Nothing on this baseboard can tri-state the pulls and straps. | None seen |
| 6. PERST# ≥ 100 ms after MODULE_PWRGD | Met by a wide margin: the module's 3.3 V current steps up 0.1–0.2 s after host power-on, and the release comes about 28 s after it. The controller can't see MODULE_PWRGD. It takes that current step as module-up, and MODULE_PWRGD itself wasn't timed. | The controller, not a CPLD, makes the edge |
| 7. WARMRST# | Not routed on this baseboard | None seen |
| Power-down: PERST# low, then clocks off, then HOST_PWRGD and rails | Not followed. The 54 V rail is cut with the host on, so the clock is running and HOST_PWRGD is asserted. PERST# goes low as the rail falls. | None seen, once the links are disabled first |

## Other findings

- **A die that has dropped off the bus is never unbound,** because unbinding one crashed the host
  (once).
- **Host POSTed with the module live, then the module power-cycled:** the ports survived and the
  links retrained, but the module's internal PCIe switch came back unconfigured. A Linux rescan
  didn't place the 64 GiB BAR, so BAR0 and BAR2 stayed unassigned for that boot. Writing the BARs
  back by hand didn't give the kernel a usable resource. A driver bind was never tried this way.
  Neither kernel parameter helps: `pci=realloc` is read only at boot, and a runtime rescan does
  not use it, while reserving hot-plug MMIO space applies only to hot-plug ports. A module power
  cycle with the host up therefore still needs a host boot.
- **Root ports for the riser slots exist only if their links trained at POST.** The slots have no
  hot-plug, and the BIOS creates the port only for a link it saw. Forcing the ports on after a
  POST without the module, then powering the module, didn't train either link in 150 s (one try).
- Releasing earlier in POST didn't help. One release each at 0.5, 15.6 and 25.6 s after power-on all
  stalled.
- A bouncy PERST# edge can stall the module. A toggle switch gave six edges in 0.44 ms and neither
  die came up (one case).
- The window starts at the release: 9 s held in reset with the rail up changed nothing. No minimum
  rail-off time was found. Full draw was reached after 6 to 418 s dark, and start-up was confirmed
  down to 20 s (one run).
- In `follow`, a warm reboot with the module live is a full module reset. The module is held in
  reset for the host's ~32 s low and released on the rise.
- A BIOS setting staged through the BMC makes POST reset twice, with a second slot PERST# cycle
  about 42 s after the first rise. Of two runs, one came up and one lost a port. In both, the module
  stayed released through the second cycle. Holding it in reset for that cycle, as `follow` now
  does, hasn't been tested.

## Two-boot alternative

This route avoids timing the release against POST, at the cost of extra warm reboots. The module
leaves reset in the running OS and stays released through the reboots. From a cold host:

1. The host boots with the module dark. No riser root ports exist yet.
2. The module powers up and leaves reset in the running OS. Both dies stall, because they have no
   host links.
3. A warm reboot trains the links at POST, so both root ports now exist.
4. The rail is cycled and PERST# released again. The ports are already waiting, so both links come
   up in 0.10–0.16 s and both dies finish start-up.
5. A second warm reboot, with the module still released, lets POST assign the BARs.

With both root ports already present, step 4 worked 37 of 37 times before the Gen 3 cap. The whole
route ran once at Gen 3, and the driver bound both dies and ran compute.
