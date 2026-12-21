# Hardware test card (FRITZ!Box 7590 AX v2, GRX550)

Facts: [hardware-grx550.md](hardware-grx550.md). Only 0xFF idle frames are
sent to the chip. The radio stays off: nothing here starts `dect-stubd`.
**Do not export the TDM pins (28-31) through `/sys/class/gpio`**: a reboot
afterwards once panicked.

## Setup
The image carries the TDM node of hardware-grx550.md ("Device tree") and
`kmod-lantiq-tdm-pcm`; `tdm-pcm-test` is built with the target's compiler.
```
sysctl -w kernel.panic=10
mount | grep -q debugfs || mount -t debugfs none /sys/kernel/debug
ls /proc/device-tree/ | grep tdm-pcm     # the node is there
```

## A. Bind, no bus clock (chip in reset or not loaded)
1. `insmod lantiq_tdm_pcm` — dmesg: "TDM/PCM transport ready (rx irq N,
   tx irq M, pin state tdm[, clock])"; `/proc/iomem` shows
   `16500000-165000ff`. Send the line.
2. `cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -E 'pin (28|29|30|31) '`
   — before step 2: GPIO or unclaimed.
3. `tdm-pcm-test step=1 regs` — **the first register read.** If the box
   hangs here, the clock gate is closed (see "Open questions" in
   hardware-grx550.md): report it, do not repeat. Expected as on the VR9:
   `TX_STAT=0xffffffff`, `STAT` with no bus clock `0x1f` or similar.
4. `tdm-pcm-test step=3 regs wait=5` and, while it waits, the pinmux line of
   step 2: pins 28-31 now claimed by the TDM device (function `tdm`). After
   it: back to the state of step 2 (`default`).

## B. Live bus (chip loaded, radio off)
1. `insmod opendectcell` and `dect-fwload ... --mode 0x111` as in stage 1
   (with `--factory-mtd /dev/mtd0 --factory-offset 0xb1000`).
2. `tdm-pcm-test regs rx=5 dump=8 idle=ff` — record `STAT` (the detected
   clock code), frames per second (8000 expected), lost frames, and the
   frames that come most often.
3. `tdm-pcm-test slots=16 rx=5 dump=8 idle=ff` — the frame read as 256
   bits: does the content of slots 8-15 repeat slots 0-7 (128-bit frame) or
   carry other data (a longer frame)?
4. `cat /sys/kernel/debug/tdm-pcm/stats` during a `rx=30` run: `lost`,
   `max_gap_us` per timer.

Send back: the dmesg lines of the driver, the outputs of A3, B2 to B4.

## End of session
`rmmod lantiq_tdm_pcm`; `rmmod opendectcell`; reboot to put the chip in
reset (the stage-1 card).
