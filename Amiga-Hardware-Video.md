# Video standard and beam

Hombre starts as a PAL machine and can be an NTSC machine the next
moment: the standard follows the screen in front. Bring an NTSC screen
forward and the beam, the frame rate, the CIA counters and the E clock all
switch, without a jump in any count. This page shows how.

## PAL and NTSC

The numbers of both standards are in `common/hardware/chipset.hpp`:

| | PAL | NTSC |
|---|---|---|
| Colour clock | 3 546 895 Hz | 3 579 545 Hz |
| Colour clocks a line | 227 | 228 and 227 by turns |
| Lines a frame | 313 | 263 |
| Length of a line | 64.00 µs | 63.56 µs on average |
| Length of a frame | 20 031.9 µs, 49.92 a second | 16 715.1 µs on average, 59.83 a second |
| Lines a second | 15 625 | 15 734 |
| E clock | 709 379 Hz | 715 909 Hz |

The chips name themselves by the chip set the
[Hardware tab](System-Monitor#hardware) picked. The Agnus or Alice
identity is in VPOSR bits 8 to 14, the Denise or Lisa identity in
DENISEID:

| Chip set | Agnus, PAL | Agnus, NTSC | Denise |
|---|---|---|---|
| OCS | `$00` | `$10` | none: the read gives `$FFFF` |
| ECS | `$20` | `$30` | `$FC` |
| AGA and Hombre | `$23` | `$33` | `$F8` |

Every frame is a long one, as in a display that is not laced: there are no
short frames, and every frame reports the long frame bit.

## Which standard

The standard changes where the front screen's mode is decided: when a
screen opens in front, comes to the front, or the front one closes.

- A PAL monitor (`$21000`) makes the machine PAL.
- An NTSC monitor (`$11000`) makes it NTSC.
- The default monitor (`$00000`) and HOMBRE, a graphics card's, keep the
  standard the machine has.

While a program shows a copper list of its own, BEAMCON0's PAL bit picks
the standard instead: a program that clears the bit makes the machine
NTSC. The OCS chips have no BEAMCON0, so there a program cannot pick. A
[display window past the NTSC frame](Amiga-Hardware-Display#pal-or-ntsc)
makes an NTSC machine PAL on every chip set. The screen's standard comes
back with the display; see [the copper](Amiga-Hardware-Copper).

The default monitor is the machine's own, and a screen keeps the monitor
it was opened with:

- **At boot** Hombre is a PAL machine, whatever boots and on every chip
  set. The Workbench opens as `PAL:High Res Laced`, 640 × 512, and BEAMCON0
  comes out of reset with its PAL bit set.
- **While the machine is a PAL one**, a screen that names no monitor or the
  default one, such as SysInfo's, is a PAL screen with 256 or 512 lines.
  The default monitor's modes are listed with those sizes and with names
  such as `PAL:High Res`.
- **Once an NTSC screen has made the machine NTSC**, the default monitor's
  modes have 200 or 400 lines again.

What a program reads to tell the machine follows the standard:

| | PAL | NTSC |
|---|---|---|
| ExecBase `VBlankFrequency`, `PowerSupplyFrequency` | 50, 50 | 60, 60 |
| ExecBase `ex_EClockFrequency`, ReadEClock's rate | 709 379 | 715 909 |
| GfxBase `DisplayFlags` | `PAL`, `REALLY_PAL` (`$14`) | `NTSC` (`$01`) |
| GfxBase `NormalDisplayRows`, `NormalDisplayColumns` | 256, 640 | 200, 640 |
| GfxBase `MicrosPerLine` (µs × 256) | 16 384 | 16 270 |
| MonitorInfo `TotalRows`, `TotalColorClocks` of the default monitor | 312, 226 | 262, 226 |
| The colour clock Paula's periods count | 3 546 895 | 3 579 545 |

A MonitorInfo gives the numbers `graphics/monitor.h` documents for the
standard monitors, 262 or 312 lines of 226 colour clocks, rather than the
beam's own 263 or 313 lines of 227. `AttnFlags` does not follow the
standard: it names a 68010 and a 68020, and is 0 on a plain 68000, which a
disk with its own boot block gets unless the
[Hardware tab](System-Monitor#hardware) picks the processor.

## Changing without a jump

![A change of standard starts a new epoch](images/hardware-standard-change.svg)

Nothing ticks in the background. The time comes from the kernel's clock:
microseconds since boot, the same on every core and never going back. What
has run under one standard is kept as an epoch (`VideoTiming` in
`common/hardware/video_timing.cpp`): the moment it began, and the frames,
lines and E clock ticks counted until then. Everything else is worked out
when it is read:

```
clocks = colour clocks since the epoch began
lines  = lines begun in those clocks      PAL: clocks / 227
                                          NTSC: two lines every 455 clocks
line   = lines mod 313 (PAL) or 263 (NTSC)
frames = the epoch's frames + lines / lines a frame
E      = the epoch's E ticks + clocks / 5
```

A change of standard starts a new epoch at that moment, with a new frame.
The counts of the old epoch at that moment are the new one's start, so the
CIA time of day counters, the frame count and the E clock go on at the new
rate: none jumps and none goes back. The beam goes back to line 0, as a
frame begins.

Any core reads the epoch without a lock. A sequence count, odd while the
epoch changes, tells a reader it read half a change, and it reads again.
The core that changes the standard reads the clock while the count is odd,
and every reader takes the time before it reads the epoch, so no reader
pairs a time after a change with the epoch before it.

## The beam position

![The beam position follows the clock](images/hardware-beam.svg)

The beam position is the line and the colour clock in it, worked out from
the [video timing](#changing-without-a-jump) on every read. A program that
waits for a line, or for the line to change, waits for real time to pass at
the speed of a PAL or NTSC Amiga, which keeps such loops from running
forever.

The clock counts whole microseconds, so the horizontal position moves in
steps of 3 or 4 colour clocks. A program that waits for one exact position,
rather than for a position at or past it, may miss it.

Next: [the custom chip registers](Amiga-Hardware-Custom-Chips) that report
the beam, and [the CIAs](Amiga-Hardware-CIA#the-time-of-day-counter) whose
time of day counters count its frames and lines.
