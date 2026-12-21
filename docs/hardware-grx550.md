# TDM/PCM block on the GRX550 (FRITZ!Box 7590 AX v2): facts

The FRITZ!Box 7590 AX v2 (OpenWrt `intel-mips/xrx500`, Linux 6.18) has no
FPGA; its DECT chip sits directly on the GRX550's TDM block. Facts come from
the clean-room record of that box (`[CR 7590AX/A-NNNN]`, the kind of each
fact as the record gives it) and from observing the box. Written in our own
words; no code from any source is used. The VR9 facts are in
[hardware.md](hardware.md).

## Block, byte order, clock gate, interrupts

| Item | GRX550 | VR9 (for comparison) | Source |
|---|---|---|---|
| Register base | `0x16500000` | `0x1F100000` | GPL source [CR 7590AX/A-0004] |
| Control registers `0x00`-`0x24`, slot registers from `0x28` | as on the VR9 | | analysed [CR 7590AX/A-0008] |
| Channel data registers | **`0x80` + 4n** | `0x68` + 4n | analysed [CR 7590AX/A-0008] |
| Sample | low 16 bits of the 32-bit data word, as on the VR9 | | analysed [CR 7590AX/A-0008] |
| Byte order | big-endian CPU (FRITZ!OS and OpenWrt), registers accessed natively, without byte swap | the same | analysed / GPL source / OpenWrt source [CR 7590AX/A-0008] |
| Clock gate | CGU register `GSR1` (CGU offset `0x120`) bit 25, on at `+0x4`, off at `+0x8`; DT `<&cgu GCLK_TDM>` (122). OpenWrt's clock driver registers it from the `dect-ule` branch's patch 953 (`g_tdm`) | PMU bit 25 | OpenWrt source [CR 7590AX/A-0008] |
| Interrupts | GIC shared 52 (level, high) = **receive**, once per frame; GIC shared 51 (rising edge): the vendor triggers it in software after 32 frames, as a deferred handler; whether it is also the block's transmit interrupt is not checked | ICU 1 line 20 receive, line 19 transmit | GPL source / analysed [CR 7590AX/A-0004, A-0008] |

The driver takes the gate as the device's clock (`clocks`) and switches it at
step 1 and step 0, as the vendor does at link start and stop. Its default
engine uses no interrupt (timers only); `use_irq=1` paces it with the receive
interrupt (index 0, GIC 52), as the vendor does. Index 1 (GIC 51) is only
reported, never requested.

**CGU register `0xC8`** (CGU base `0x16200000`): just before opening the
gate the vendor reads it, checks bit 13 (if clear it reports an error and
reboots), and writes `0x08443840`; at link stop it writes it again (analysed
[CR 7590AX/A-0008]). Its meaning is unknown and OpenWrt's clock driver does
not touch it. The driver shows it in debugfs `cgu` and writes it only when
the parameter `cgu_c8` is set (then only with bit 13 set, at step 1; never at
stop).

## Observed on the box: binding, no bus clock

Test card A, 2026-12-21, OpenWrt `dect-ule` r39650, Linux 6.18.68, this
driver at `514dac9`, DECT chip in reset (observed [CR 7590AX/A-0009]):

- The gate `g_tdm` is **open after boot** (enable count 0, hardware state on;
  the clock driver keeps unused gates as they are). Closing the device turns
  it off (count back to 0, state off), as the vendor does at link stop; the
  next step 1 turns it on again.
- Bound as `16500000.tdm-pcm`, receive interrupt virq 112, index 1 virq 113,
  pin state `tdm`, clock found.
- First register read with the gate on, the box stable: `CFG 0`, `STAT
  0x1f`, `RX_STAT 0`, `TX_STAT 0xffffffff`, `CH_EN 0`, `CH_MODE 0`, `FREQ 0`,
  `RX_IEN 0`: the VR9's reset values with no bus clock, which supports the
  assumed register map.
- Step 3: `CFG 0x101`, `CH_MODE 0x3f`, `CH_EN 0` (it holds a value only while
  `CFG` is enabled, as on the VR9), `STAT 0x1f`.
- Pins 28-31: `tdm-gpio` (mux 0) after probe and after step 0, `tdm` while
  stepped up.
- CGU `0xC8` after boot: `0x00442000`, bit 13 set. The vendor's value
  `0x08443840` is exactly this value with the bits of its other mode's value
  `0x08001840` (bits 6, 11, 12, 27) added; what they do is still unknown.

## The vendor's settings (analysed [CR 7590AX/A-0008])

At link start, all accesses 32 bit:

1. Pins 28-31 to the TDM function.
2. CGU `0xC8` (above), then the TDM gate on.
3. `FREQ = 0`: the bit clock is detected, not forced.
4. `CFG = 0x0000C101`: enable (15), frame-synchronous buffer (14),
   transmit offset 1, receive offset 1; no edge or double-clock bits. The
   enable comes before the channels are set up.
5. `CH_EN = 0`, `CH_MODE = 0`, `RX_IEN = 0`, `TX_IEN = 0`.
6. For channels 0-5 in turn: its bit in `CH_EN` and `CH_MODE`, its slot
   register `0x28 + 4n = (2n << 16) | 2n`. End values `CH_EN = CH_MODE =
   0x3F`; highway bits 8 and 24 stay 0.
7. 1 ms wait.
8. Interrupts requested, then `RX_IEN = 0x20` (receive ready of the last
   channel, 5) only; `TX_IEN` stays 0.

The frame interrupt reads one word from each of the six data registers per
frame, without looking at the status first, and writes one per channel.
At link stop only `CFG` bit 15 is cleared, CGU `0xC8` written, and the gate
switched off. The link is started by a control thread after the chip's
loader reports ready (assumed: after the firmware upload).

This driver's equivalent: `CONFIG` with 6 slots (the GRX550's default),
`pcm_cfg=0x4101` and `use_irq=1` for the vendor's frame-synchronous buffer
and receive interrupt; the driver's default (`pcm_cfg=0x0101`, two-frame
buffer, timers) as measured on the 7362 SL. The slot registers are the
driver's own (`2n` both ways), `FREQ = 0` unless `dcl_code` is set.

## Pins

Equilibrium pinctrl (`16c80000.pinctrl`; pins 0-31 on `gpiochip0`, 32-63 on
`gpiochip1` [CR 7590AX/A-0001]). All four with a pull-up [CR 7590AX/A-0004]:

| Pin | Role | Function (mux) | Direction |
|---|---|---|---|
| 28 | FSC | 3 | in (from the chip) |
| 29 | DO | 3 | out (to the chip) |
| 30 | DI | 3 | in (from the chip) |
| 31 | DCL | 3 | in (from the chip) |
| 7 | `clkout1` | 1 | not needed: the chip loaded and clocked its bus without it (observed [CR 7590AX/A-0007]) |

The VR9 driver sets its pins in pinctrl-xway's registers itself, because
that pinctrl has no TDM group. The Equilibrium pinctrl takes groups and
functions from the device tree, so on the GRX550 the pins are pinctrl
states of the device's node: `tdm` (group `tdm`, mux 3), selected at step 2,
and `default` (group `tdm-gpio`, mux 0), selected at probe and again at
step 0. The driver touches no pin register itself here, and the debugfs
files `pins` and `scope` (which read pinctrl-xway's registers) are not
available.

Do not export these pins through `/sys/class/gpio` for diagnosis: after
that, a reboot of the box once panicked with memory corruption (observed
[CR 7590AX/A-0007]). The vendor checks FSC and DCL for a clock before link
start by switching them briefly to GPIO inputs (analysed [CR 7590AX/A-0008]);
this driver does not.

## The bus

- In mode `0x111` the **chip is the clock master**: it drives FSC and DCL,
  the host is a slave, as on the 7362 SL. The vendor's driver checks about
  2 s after the load that both pins toggle (analysed [CR 7590AX/A-0005]).
- The vendor uses **6 channels of 16 bits**, channel n on time slots 2n and
  2n+1 both ways, so the first 96 bits of the frame. **Channel 0 is the
  control channel** (the mails), channels 1-5 carry speech (analysed
  [CR 7590AX/A-0008]; the vendor's `abmode` bit 15, `0x8000`, selects six
  DECT channels instead of four).
- After a firmware upload without the TDM driver: DCL toggles, FSC is a short
  pulse, DI (chip to host) carries data, DO stays 0 (observed, slow sysfs
  sampling, frequencies not measured [CR 7590AX/A-0007]).
- Bit clock, bits per frame and frame rate: not set by the vendor (the block
  detects the clock).

### Observed on the box: the live bus (test card B)

2026-12-21, the image of card A, chip loaded with `dect-fwload --mode 0x111`
and the factory block (17 bytes, 5 TLV patched), radio off, no `dect-stubd`
(observed [CR 7590AX/A-0010]):

- `STAT = 0x01` with the chip's clock (`0x1f` without): the clock code the
  7362 SL shows at 1.024 MHz with 128 bits per frame. **Frames at 8000.1 Hz**
  (240096 in 30 s).
- **Six channels, default engine:** 0 lost in 30 s, longest gap 219 µs,
  largest lag 108 µs (timers on CPU 0 and 1, gaps ≤ 245 µs). Step 4: `CFG
  0x8101`, `CH_EN 0x3f`, `CH_MODE 0x3f`, `TX_STAT 0xffffffcc`.
- **The vendor's settings** (`pcm_cfg=0x4101 use_irq=1`, so `CFG 0xc101`,
  `RX_IEN 0x20`): 0 lost, ~7660 receive interrupts per second for 8000
  frames, i.e. about **one per frame** (the VR9 fires twice), largest lag
  66 µs.
- **Content** (channel 0 to 5, 16 bits each, wire order): `ffff fefe fefe
  00fe xxxx 4108`. Only channel 4 changes (`5755`, `5455`, `5754`, `54d5`
  ...: around the A-law zero `55`/`d5`, as a speech channel at rest).
  Channel 0 rests at `ffff`, as a control channel does before the host's
  first mail; channel 5 is a constant `4108`. The 7362 SL's bus at rest in
  mode `0x101` looks alike (`ffff fefe fefe fefe 55d5 0c08 ...`).
- **16 channels: no frame at all** in 5 s. Assumed: the frame holds 16 time
  slots (128 bits, by the clock code), so channels 8-15 never get a word and
  the engine, which takes whole frames only, never completes one. The stop
  message names such channels since `a1fb510`.
- The bus ran without the CGU `0xC8` write (`cgu_c8` not set).

## Device tree

There is no TDM node in OpenWrt's upstream xrx500 device tree; the
`dect-ule` branch carries one for the 7590 AX v2 (patch 954). Its shape:

```dts
&pinctrl {	/* 16c80000.pinctrl */
	tdm_default: tdm-default {
		function = "gpio";
		groups = "tdm-gpio";
		pins = <28>, <29>, <30>, <31>;
		pinmux = <0>, <0>, <0>, <0>;	/* GPIO: as before the driver */
		bias-pull-up;
	};
	tdm_active: tdm-active {
		function = "tdm";
		groups = "tdm";
		pins = <28>, <29>, <30>, <31>;
		pinmux = <3>, <3>, <3>, <3>;
		bias-pull-up;
	};
};

/ {
	tdm-pcm@16500000 {
		compatible = "intel,xrx500-tdm-pcm";
		reg = <0x16500000 0x100>;
		interrupt-parent = <&gic>;
		interrupts = <GIC_SHARED 52 IRQ_TYPE_LEVEL_HIGH>,	/* receive, per frame */
			     <GIC_SHARED 51 IRQ_TYPE_EDGE_RISING>;	/* the vendor's deferred handler; unused */
		clocks = <&cgu GCLK_TDM>;
		pinctrl-names = "default", "tdm";
		pinctrl-0 = <&tdm_default>;
		pinctrl-1 = <&tdm_active>;
	};
};
```

The `default` state is optional; without it the pins stay in the `tdm`
function after step 0. Without `clocks` the driver assumes the gate open.

## Open questions

- CGU register `0xC8`: meaning of bits 6, 11, 12 and 27, which the vendor
  adds to the boot value `0x00442000`. Needed neither for receive nor for
  transmit in mode `0x111` (cards B and the control channel).
- Frame length: 128 bits assumed from the clock code; `slots=8` (channels 6
  and 7 read, and frames arriving) would confirm it.
- ~~Transmit~~: works. openDECTcell's `dect-stubd` sent the contact mail in
  channel 0 and two more mails; the chip answered and took them, 0 frames
  lost, 0 transmit underruns (observed [CR 7590AX/A-0011]). As on the 7362 SL
  the answers arrive one channel later (receive channel 1), which the daemon
  allows for.
- Whether GIC 51 is also the block's transmit interrupt.
- Whether there are more slot registers between `0x40` and `0x7C` (more than
  16 channels).
