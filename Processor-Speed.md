# Processor speed

Hombre translates 68k code to x86-64 and runs it as fast as the PC lets
it. A demo or a game may count on the speed of the processor it was
written for, though: it times its pictures by the work its code does. For
a program that has taken the machine over, Hombre can run the processor
at the speed of the real one.

## Which programs run at the real speed

With **Maximum speed** unticked on the
[Hardware tab](System-Monitor#hardware), these programs run at the speed
of the real processor:

- a disk that starts from its own
  [boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block),
  for the whole session;
- a program started from AmigaDOS that runs its own copper list or has
  taken the interrupts, for its own tasks only.

They are the programs that have
[taken the machine over](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over).
The Workbench, the shell, programs that use the system
as it is, and the native parts of the operating system always run at full
speed. SysInfo is such a program, so the speed figures of its test do not
change.

Two tasks of one program each have their own clock: they do not share one
processor's time between them. A boot block program usually runs as one
task.

## The speed

- **68000:** 7.09379 MHz as in a PAL A500, or 7.15909 MHz in an NTSC one.
- **68020:** 14.18758 MHz as in a PAL A1200, or 14.31818 MHz in an NTSC
  one.

The speed follows the video standard the program picked: a program that
makes the machine NTSC runs at the NTSC speed
([video standard and beam](Amiga-Hardware-Video)).

Ticked, that processor runs as fast as the PC lets it, as before. With
Auto the tick applies to the processor Auto picks.

Lost World (Balance, The Party 1992) on a 68000 with
[normal floppy speed](Amiga-Hardware-Custom-Chips#floppy-speed) reaches
its checker part about 30 seconds after the boot block starts, and the
whole demo follows the times of a real A500 within a few percent. At
full speed it took 9 seconds.

## How it is timed

Every block of translated 68000 code is given its cycles from the timing
tables of the 68000 manual. For the 68020 Hombre uses an approximation of
the cache case of its manual, the timing with the instructions in its
cache.

As a program runs, Hombre adds up the cycles of its code and compares
them with the processor's clock. When the program runs ahead of its clock
by more than half a millisecond, its core halts until the clock catches
up. The PC sleeps while it halts.

## Delay loops and the beam

A program's accesses to the chip registers wait for the processor's
clock, to the microsecond. A program that polls the beam, or does one
step per frame, sees the beam where the real machine would have it.

A delay loop of a 68000 that counts down, a `DBF` or a `SUBQ` and `BNE`,
halts the core for the turns it counts, so it takes the time it takes on
the real machine while the PC sleeps. Only a 68000 at the real speed does
this: a 68020 and a program at maximum speed run such a loop as before.
A loop that reads no hardware and is not a plain delay is timed by its
instructions.

## What is not modelled

- **The chip RAM bus share:** a 68000 running from chip RAM does not wait
  for the slots the bitplane DMA takes. A screen with many bitplanes
  still lets code run faster than on the real machine, most in high
  resolution. A 68020 does not wait for the chip bus either, so code that
  moves much data runs faster than on a stock A1200, which has no fast
  RAM.
- **Wait states and memory speed:** memory is as fast as the PC's, not
  the Amiga's.
- **The 68020's cache and pipeline:** they are a fixed approximation, not
  followed instruction by instruction. Straight code that misses the
  instruction cache runs here as fast as with a hit.
- **The blitter's share of the bus:** the processor does not wait for the
  blitter's transfers.
- **Processors later than the 68020:** the 68010 and later are not
  modelled; the 68030 and up are not emulated.
- **Multiply and divide:** timed at the manual's maximum, so code with
  small operands runs a little faster on a real machine.
- **A shift by a count in a register:** timed as a count of 4.
- **Interrupts and traps:** the time to enter a handler is not timed,
  only the instructions the handler runs.
- **A branch that falls through:** a block is timed with its last branch
  taken, a few cycles out for one that falls through or ends a `DBcc`.

## Choosing maximum speed

The **Maximum speed** tick box is on the
[Hardware tab](System-Monitor#hardware), under the processor buttons. The
caption beside it says what it does: `Off: programs that take over the
machine run at A500 (68000) or A1200 (68020) speed. On: no limit.` It
starts unticked. `s` ticks and unticks it. There is one tick for
whichever processor runs, so it need not be set again when the processor
is picked again.

Like the processor, the tick applies at the next start: a reboot, or the
start of a boot block disk. With Auto it applies to the processor Auto
picks: 68000 for a boot block disk, 68020 for AmigaDOS.

The tick is saved with the other hardware choices in `monitor.hardware`
in `HOMBRE.CFG`, as `maxspeed=on` or `off`, such as
`cpu=auto chipset=ecs floppy=turbo joystick=on maxspeed=off`. A value
without it means off; an unknown word keeps the default of its choice,
and the others still count. Files saved before the tick was one for both
processors hold `max68000=` and `max68020=` instead. They are still read,
and either one `on` ticks Maximum speed; only `maxspeed=` is written.

The serial log says the speed a session runs at:
`m68k: speed of an A500`, `m68k: speed of an A1200` or
`m68k: speed maximum`.
