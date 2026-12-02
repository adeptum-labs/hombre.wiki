# Video standard and beam

Which video standard [the Amiga hardware](Amiga-Hardware) runs at, how
it changes, and the beam position worked out from it.

## PAL and NTSC

Hombre is a PAL or an NTSC machine with the ECS chipset, by turns: the
standard follows the screen in front. The numbers are in
`common/hardware/chipset.hpp`:

| | PAL | NTSC |
|---|---|---|
| Colour clock | 3 546 895 Hz | 3 579 545 Hz |
| Colour clocks a line | 227 | 228 and 227 by turns |
| Lines a frame | 313 | 263 |
| Length of a line | 64.00 µs | 63.56 µs on average |
| Length of a frame | 20 031.9 µs, 49.92 a second | 16 715.1 µs on average, 59.83 a second |
| Lines a second | 15 625 | 15 734 |
| E clock | 709 379 Hz | 715 909 Hz |
| Agnus identity (VPOSR bits 8 to 14) | `$20` | `$30` |
| Denise identity (DENISEID) | `$FC` | `$FC` |

Every frame is a long one, as in a display that is not laced: there are no
short frames, and every frame reports the long frame bit.

## Which standard

The standard changes where the front screen's mode is decided: when a screen
opens in front, comes to the front or the front one closes.

| The front screen's monitor | The machine |
|---|---|
| PAL (`$21000`) | PAL |
| NTSC (`$11000`) | NTSC |
| The default monitor (`$00000`) | Keeps the standard it has |
| HOMBRE, a graphics card's | Keeps the standard it has |

While a program shows a copper list of its own, BEAMCON0's PAL bit picks
the standard instead, and the screen's comes back with the display; see
[the copper](Amiga-Hardware-Copper).

The default monitor is the machine's own, and a screen keeps the monitor it
was opened with:

- **At boot** Hombre is an NTSC machine, so the Workbench opens there with
  200 or 400 lines until ScreenMode picks a PAL mode.
- **While the machine is a PAL one**, a screen that names no monitor or the
  default one, such as SysInfo's, is a PAL screen with 256 or 512 lines.
  The default monitor's modes are listed with those sizes and with names
  such as `PAL:High Res`.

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
beam's own 263 or 313 lines of 227. `AttnFlags` stays 0, a plain 68000,
whatever the standard.

## Changing without a jump

![The beam position follows the clock](images/hardware-beam.svg)

The time comes from the kernel's clock: microseconds since the boot
calibrated the processor's time stamp counter, the same clock on every core
and never going back. Nothing ticks in the background. What has run under
one standard is kept as an epoch (`VideoTiming` in
`common/hardware/video_timing.cpp`): the moment it began, and the frames,
lines and E clock ticks counted until then. Everything is worked out from
the clock when it is read:

```
clocks = colour clocks since the epoch began
lines  = lines begun in those clocks      PAL: clocks / 227
                                          NTSC: two lines every 455 clocks
line   = lines mod 313 (PAL) or 263 (NTSC)
frames = the epoch's frames + lines / lines a frame
E      = the epoch's E ticks + clocks / 5
```

A change of standard starts a new epoch at that moment, with a new frame:

- The counts of the old epoch at that moment are the new epoch's start. The
  CIA time of day counters, the frame count and the E clock go on from
  where they were at the new rate: none jumps and none goes back.
- The beam goes back to line 0, as a frame begins.

The epoch is read from any core without a lock. A sequence count, odd
while the epoch changes, tells a reader that it read half of a change; it
reads again. The core that changes the standard reads the clock while the
count is odd, and every reader takes the time before it reads the epoch,
so no reader puts a time after a change together with the epoch before it.

## The beam position

The beam position is the line and the colour clock in it of the
[video timing](#changing-without-a-jump), worked out on every read. A
program that waits for a line, or for the line to change, waits for real
time to pass, at the speed of a PAL or an NTSC Amiga. That is what keeps
such loops from running forever.

The clock counts whole microseconds, so the horizontal position moves in
steps of 3 or 4 colour clocks. A program that waits for one exact position,
rather than for a position at or past it, may miss it.

## See also

- [The CIAs](Amiga-Hardware-CIA#the-time-of-day-counter) for the time of
  day counters that count the frames and lines.
- [Vertical blank servers](Amiga-Hardware-Vertical-Blank) for what runs
  once a frame.
