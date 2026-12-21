# Hardware test card (FRITZ!Box 7590 AX v2, GRX550)

Facts: [hardware-grx550.md](hardware-grx550.md). Only 0xFF idle frames are
sent to the chip. The radio stays off: nothing here starts `dect-stubd`.
**Do not export the TDM pins (28-31) through `/sys/class/gpio`**: a reboot
afterwards once panicked.

What to expect on this box: data registers at `0x80`, **6 channels of 16
bits** (the GRX550's default, 12 bytes per frame), **channel 0 = the control
channel** (bytes 0-1 of each frame in `dump`), channels 1-5 speech
[CR 7590AX/A-0008].

## Setup
The image carries the TDM node (`dect-ule` patch 954), the TDM gate clock
(patch 953), `kmod-lantiq-tdm-pcm` and `/usr/sbin/tdm-pcm-test`.
```
sysctl -w kernel.panic=10
mount | grep -q debugfs || mount -t debugfs none /sys/kernel/debug
ls /proc/device-tree/ | grep tdm-pcm                 # the node is there
grep -E 'g_tdm' /sys/kernel/debug/clk/clk_summary    # the gate, enable count 0
```

## A. Bind, no bus clock (chip in reset or not loaded)
1. `insmod lantiq_tdm_pcm` — dmesg: "GRX550 TDM/PCM transport ready (rx irq
   N, tx irq M, pin state tdm, clock)"; `/proc/iomem` shows
   `16500000-165000ff`. Send the line. Without ", clock" the gate clock was
   not found: stop and report.
2. `cat /sys/kernel/debug/tdm-pcm/cgu` — the value of CGU `0xC8` and its bit
   13, before anything was written. Send it.
3. `cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -E 'pin (28|29|30|31) '`
   — before step 2: the `tdm-gpio` group (mux 0).
4. `tdm-pcm-test step=1 regs` — **the first register read**, with the gate
   on. If the box hangs here, report it, do not repeat. Expected as on the
   VR9: `TX_STAT=0xffffffff`, `STAT` with no bus clock `0x1f` or similar.
   `g_tdm` in `clk_summary` shows enable count 1 while it runs, 0 after.
5. `tdm-pcm-test step=3 regs wait=5` and, while it waits, the pinmux line of
   step 3: pins 28-31 in group `tdm` (mux 3). After it: back to `tdm-gpio`.
   Expected at step 3: `CH_MODE=0x0000003f`, `CH_EN` 0 (it holds a value
   only while `CFG` is enabled).

**A passed 2026-12-21** [CR 7590AX/A-0009]: gate open after boot, all reset
values as on the VR9, CGU `0xC8` = `0x00442000` (bit 13 set), pin states as
expected, no oops. Closing the device leaves `g_tdm` off.

## B. Live bus (chip loaded, radio off)
1. `insmod opendectcell` and `dect-fwload ... --mode 0x111` as in stage 1
   (with `--factory-mtd /dev/mtd0 --factory-offset 0xb1000`).
2. `tdm-pcm-test regs rx=5 dump=8 idle=ff` — record `STAT` (the detected
   clock code), frames per second (8000 expected), lost frames, the frames
   that come most often, and which bytes change (channel 0 = bytes 0-1).
   Expected at step 4: `CH_EN=0x0000003f`, `CFG=0x00008101`.
3. `tdm-pcm-test slots=16 rx=5 dump=8 idle=ff` — the frame read as 256
   bits: what is in channels 6-15 (beyond the vendor's 96 bits): idle,
   a repeat of 0-5 (a shorter frame), or data?
4. The vendor's engine for comparison: `rmmod lantiq_tdm_pcm; insmod
   lantiq_tdm_pcm pcm_cfg=0x4101 use_irq=1`, then B2 again. Note `rx_irqs`
   per second (8000 if the receive interrupt fires once per frame, as the
   vendor's handler expects; the VR9 saw it twice per frame).
5. `cat /sys/kernel/debug/tdm-pcm/stats` during a `rx=30` run (default
   module parameters): `lost`, `max_gap_us` per timer.

**B passed 2026-12-21** [CR 7590AX/A-0010]: `STAT 0x01`, 8000 frames/s, 0
lost in 30 s with the default engine and in 5 s with the vendor's settings
(about one receive interrupt per frame), channel 0 `ffff`, channel 4
varying, channel 5 `4108`. B3 (16 slots) gave no frame (frame shorter, see
hardware-grx550.md). `cgu_c8` was not needed.

6. Frame length: `tdm-pcm-test slots=8 rx=5 dump=4 idle=ff` — frames arriving
   confirm a 128-bit frame (16 time slots); note channels 6 and 7. With the
   driver from `a1fb510` on, a run with no frame names the channels that
   never got a word in dmesg.

Only if B2 shows no frames (or `STAT` no clock): reload with
`cgu_c8=0x08443840` (the vendor's value, written at step 1 only if bit 13 is
set; dmesg shows before and after) and repeat B2. Report the dmesg line.

Send back: the dmesg lines of the driver, the outputs of A1 to A5 and B2 to
B5.

## End of session
`rmmod lantiq_tdm_pcm`; `rmmod opendectcell`; reboot to put the chip in
reset (the stage-1 card).
