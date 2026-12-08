# The Amiga hardware

Hombre has no Amiga chips, yet SysInfo finds an ECS Agnus, an ECS Denise
and a 68000, and a cracktro can take the display over with its own copper
list. Most programs ask the system for everything. Some poll the beam,
read a CIA, probe the processor with a trap handler or drive the chips
outright. Hombre answers them with a model of the hardware, written in C++
in `common/hardware/`.

![SysInfo 4.4 on Hombre](images/sysinfo-hardware.png)

## What the model has

A first part of an ECS machine, PAL or NTSC after the screen in front:

- The beam position and the chip identities.
- [The copper](Amiga-Hardware-Copper), which can take the display over,
  with bitplanes in low and high resolution, dual playfields and sprites.
- [The blitter](Amiga-Hardware-Blitter)'s area mode, fills included.
- [The two CIAs](Amiga-Hardware-CIA): time of day counters, timers, the
  buttons, the keyboard, and the floppy drives with disk DMA for reading.
- [Paula's four sound channels](Amiga-Hardware-Paula).
- [Processor exceptions and interrupt levels 1 to 6](Amiga-Hardware-Exceptions),
  for the program that takes them over, and vertical blank servers.

[Compatibility and status](Compatibility-and-Status#programs-that-drive-the-chips)
lists programs that run on it.

## Where the hardware lives

![The hardware in the address space](images/hardware-memory-map.svg)

The 6 MiB from `$A00000` to `$FFFFFF` are the hardware's, not memory:

- `$A00000`–`$BFFFFF`: the two [CIAs](Amiga-Hardware-CIA#addresses).
- `$DFF000`–`$DFFFFF`: the custom chips. The registers repeat every
  `$200`.
- `$F80000`–`$FFFFFF`: a ROM header and exec's ID string, so programs that
  read the system's version from the ROM find 60.0. The rest is empty: the
  libraries are native code, not a ROM image.
- Everything else in the range reads 0 and ignores writes.

Guest memory around it is one block: 64 MiB of chip memory from address 0,
then up to 512 MiB of fast memory.

- **Two chip regions.** The range lies inside the chip area. exec builds
  chip memory from `$100000` to `$9FFFFF` and from `$1000000` to
  `$45FFFFF`; fast memory starts at `$4600000`. The first megabyte is left
  to programs that write there.
- **Displays at the top.** The planes of screens and windows come from the
  top of a chip region. From the bottom they would fill the low chip
  memory that programs written for a 512K machine write to at fixed
  addresses.
- **ExecBase's memory list** names only the chip memory below the hardware
  range, and the fast memory. The second chip region is still there for
  `AllocMem`. A boot block program sees in the list only the free end of
  fast memory.
- **32-bit addresses.** The range is not repeated higher up: `$FFBFE001`
  is not a CIA.

## The path of an access

![The path of a register access](images/hardware-access-path.svg)

The translator turns every 68000 memory access into a call of a shared
access routine. An access that starts in `$A00000`–`$FFFFFF` goes to the
hardware model, on whichever core the program runs, without the library
lock and without a task switch. Everything else pays only two compares.

- **Custom chips** work in words. A long is two words. A byte read takes
  the matching half of the word, and a byte write puts the byte in both
  halves.
- **CIAs** work in bytes. A word is two bytes, each decoded on its own.
- **Read-modify-write** instructions (`TAS`, `BCHG`, `BCLR`, `BSET`) are a
  read and a separate write on a hardware address.
- **Instruction fetches and Hombre's own native code** do not take this
  path. They see the guest memory under the range.

**Several cores** may read the hardware at the same moment. Every register
is its own atomic value, so bits set by two cores at once are both kept. A
CIA or Paula holds a small lock for the length of one access. An access
reads the clock once, so a long read at `$DFF004` gets the line and the
position from the same moment. The clock is the same on every core and
never goes back.

## PAL and NTSC

Hombre is a PAL machine one moment and an NTSC machine the next: the
standard follows the screen in front.

| | PAL | NTSC |
|---|---|---|
| Lines a frame | 313 | 263 |
| Frames a second | 49.92 | 59.83 |
| Lines a second | 15 625 | 15 734 |
| Colour clock | 3 546 895 Hz | 3 579 545 Hz |
| E clock | 709 379 Hz | 715 909 Hz |
| Agnus identity in VPOSR | `$20` | `$30` |

- **At boot** Hombre is an NTSC machine, so the Workbench opens with 200
  or 400 lines until ScreenMode picks a PAL mode.
- **A PAL or NTSC screen** in front sets the standard. A screen on the
  default monitor or a HOMBRE mode keeps the standard the machine has.
- **A program that shows its own copper list** picks the standard with
  BEAMCON0's PAL bit instead
  ([the copper](Amiga-Hardware-Copper#what-shows)).
- **What programs read** follows the standard: ExecBase's
  `VBlankFrequency`, `PowerSupplyFrequency` and `ex_EClockFrequency`,
  GfxBase's `DisplayFlags`, `NormalDisplayRows` and `MicrosPerLine`, and
  the colour clock that Paula's periods count. `AttnFlags` stays 0, a
  plain 68000.

Every frame is a long one: there is no interlace and no short frame.

### The beam

![The beam position follows the clock](images/hardware-beam.svg)

Nothing ticks in the background. The beam position, the frame count, the
CIA counters and the E clock are all worked out from the kernel's clock
when they are read. A change of standard starts a new count from that
moment at the new rate: no count jumps or goes back, and the beam starts a
new frame.

A program that waits for a line waits for real time to pass at the speed
of a PAL or NTSC Amiga. The clock counts whole microseconds, so the
horizontal position moves in steps of 3 or 4 colour clocks. A program that
waits for one exact position, rather than for a position at or past it,
may miss it.

## The custom chip registers

Write registers are kept for the copper, the display, the blitter and
Paula to use. Of the read registers, these answer:

- **VPOSR, VHPOSR:** the beam, with the long frame bit and the Agnus
  identity.
- **DMACONR:** DMACON's bits, with the blitter's BBUSY and BZERO.
- **INTENAR, INTREQR, ADKCONR:** the bits set. The hardware sets VERTB at
  each frame, BLIT after each blit, PORTS and EXTER while a CIA requests,
  and the disk's DSKBLK and DSKSYN.
- **JOY0DAT, JOY1DAT:** the mouse and the joystick, for a
  [program that has taken the machine](Compatibility-and-Status#programs-that-drive-the-chips);
  else 0.
- **POTGOR:** `$FF00`, with bit 10 clear while the right mouse button is
  down.
- **SERDATR:** `$3800`, an idle serial port. **DENISEID:** `$00FC`.
- **DSKBYTR:** only whether a disk transfer runs.

All other registers read 0, as does a write register that is read.

DMACON, INTENA, INTREQ and ADKCON set or clear bits with bit 15, as on the
chips, and read back as written, as programs that save and restore them
need. At boot INTENA is `$602C`, and graphics.library points COP1LC at its
own copper list and turns DMA on, as on an Amiga at the Workbench.

The model is set up once at boot and not reset between programs: bits one
program leaves set in DMACON are still set for the next. A program that
ends gives back only what it took over: the copper, the interrupts and
Paula's channels.

## What is not modelled yet

- **Display:** hold and modify, extra half bright, super high resolution,
  sprite collisions, interlace and short frames. Intuition's own screens
  are drawn from their bitmaps, not from the chip registers.
- **Blitter:** line mode.
- **Disk:** writing.
- **Sound:** the audio interrupts, ADKCON's modulation and AUDxDAT.
- **CIA timers:** timer B cannot count timer A's underflows or the CNT
  pin, and the time of day alarm is never compared.
- **Interrupts:** requests are looked at between blocks of translated code
  and at the 1 kHz tick, not at the moment they are raised. Of exec's
  server chains only the vertical blank's is called.
- **Serial port and pot ports:** nothing is sent or received, and POTGOR
  reports only the right mouse button.
- **Input for other programs:** the joystick, the mouse counters and the
  keyboard through CIA-A follow the PC's input only for a program that has
  taken the machine. Other programs read the mouse buttons there, and
  nothing else.
- **The clock chip** at `$DC0000` reads 0. Programs that go through
  battclock.resource find a clock.
- **Boards:** nothing answers Autoconfig at `$E80000`, and Gary, Ramsey
  and other board logic read 0.

The model's code is one file a chip in `common/hardware/`. `kernel/m68k_run.cpp`
connects it to the translator and the clock, and the tests are
`tests/test_*.cpp` files named after the chips.

Next: [the copper and the display](Amiga-Hardware-Copper).
