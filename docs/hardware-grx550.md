# TDM/PCM block on the GRX550 (FRITZ!Box 7590 AX v2): facts

The FRITZ!Box 7590 AX v2 (OpenWrt `intel-mips/xrx500`, Linux 6.18) has no
FPGA; its DECT chip sits directly on the GRX550's TDM block. Facts come from
the clean-room record of that box (`[CR 7590AX/A-NNNN]`, the kind of each
fact as the record gives it) and from observing the box. Written in our own
words; no code from any source is used. The VR9 facts are in
[hardware.md](hardware.md).

## Block, clock gate, interrupts

| Item | GRX550 | VR9 (for comparison) | Source |
|---|---|---|---|
| Register base | `0x16500000` | `0x1F100000` | GPL source [CR 7590AX/A-0004] |
| Register map | assumed the VR9's ([hardware.md](hardware.md)): the vendor's PCM-link driver drives the block on the 7590 AX as on the VR9 boxes | | analysed / assumed [CR 7590AX/A-0004] |
| Module gate | PMU "module 0" bit 25; clock gate `GATE_TDM_CLK` (16 in the vendor's `intel,grx500-clk.h`) | PMU bit 25 | GPL source [CR 7590AX/A-0004] |
| Interrupts | GIC shared 52 (level, high) and 51 (rising edge) | ICU 1 lines 20 (RX) and 19 (TX), the vendor's 52 and 51 | GPL source [CR 7590AX/A-0004] |

The vendor's numbers 52 and 51 are the same as on the VR9, where 52 is
receive and 51 transmit. We therefore take **52 = receive, 51 = transmit**
(assumed; the record assumes the vendor's index order from the device tree).
The driver's default engine uses no interrupt (timers only), so a wrong
order costs nothing until `use_irq=1`.

The PMU's address on the GRX550 is not in the record, so the driver cannot
open the gate itself there: it takes the gate from a `clocks` property in
the device tree, or assumes the gate is open (see "Open questions").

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
functions from the device tree, so on the GRX550 the pins are a pinctrl
state of the device's node (`tdm`), which the driver selects at step 2 and
leaves at step 0 (to `default`, if the node has one). The driver touches no
pin register itself here, and the debugfs files `pins` and `scope` (which
read pinctrl-xway's registers) are not available.

Do not export these pins through `/sys/class/gpio` for diagnosis: after
that, a reboot of the box once panicked with memory corruption (observed
[CR 7590AX/A-0007]).

## The bus

- In mode `0x111` the **chip is the clock master**: it drives FSC and DCL,
  the host is a slave, as on the 7362 SL. The vendor's driver checks about
  2 s after the load that both pins toggle (analysed [CR 7590AX/A-0005]).
- After a firmware upload without the TDM driver: DCL toggles, FSC is a short
  pulse, DI (chip to host) carries data, DO stays 0 (observed, slow sysfs
  sampling, frequencies not measured [CR 7590AX/A-0007]).
- Frame length, slots per frame and the bit clock rate in mode `0x111`: not
  known yet. The 7362 SL runs 128 bits per frame at 1.024 MHz in mode
  `0x101`; the first bench run reads `STAT` (detected clock code) and the
  frames, with the default 8 slots.

## Device tree

There is no TDM node in OpenWrt's xrx500 device tree. A node for the board
(the Equilibrium binding: `pins` and `pinmux` per pin, generic pin
configuration; check against the pinctrl nodes already in the tree):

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
		interrupts = <GIC_SHARED 52 IRQ_TYPE_LEVEL_HIGH>,	/* receive */
			     <GIC_SHARED 51 IRQ_TYPE_EDGE_RISING>;	/* transmit */
		/* clocks = <&cgu0 GATE_TDM_CLK>; if the clock driver has it */
		pinctrl-names = "default", "tdm";
		pinctrl-0 = <&tdm_default>;
		pinctrl-1 = <&tdm_active>;
	};
};
```

The `default` state is optional; without it the pins stay in the `tdm`
function after step 0.

## Open questions

- Is the TDM gate open after boot on OpenWrt, and does the xrx500 clock
  driver in the OpenWrt tree provide `GATE_TDM_CLK`? Without either the
  driver reads a gated block.
- Register map and byte order equal to the VR9's: assumed, to be seen on
  the first bench run (reset values: `TX_STAT` 0xFFFFFFFF, `STAT` the clock
  code).
- Frame geometry in mode `0x111`.
