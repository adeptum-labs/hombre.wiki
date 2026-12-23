# Processor speed

Hombre translates 68k code to x86-64 and runs it as fast as the PC lets
it; code in chip RAM waits for the chip bus
([The chip bus](#the-chip-bus)). A demo or a game may count on the speed
of the processor it was written for, though: it times its pictures by the
work its code does. For a program that has taken the machine over,
Hombre can run the processor at the speed of the real one.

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
speed. SysInfo's test writes DMACON, which counts as taking the machine
over, so it runs at the speed of the processor while it runs, and its
figures are those of an A500 or A1200. When a program that took the machine
over ends, the shell it ran in is at full speed again.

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

Ticked, the processor's clock no longer limits it: its own work costs no
time. Its accesses to chip RAM still wait for the chip bus (see below),
as they would on any Amiga, however fast its processor. With Auto the
tick applies to the processor Auto picks.

Lost World (Balance, The Party 1992) on a 68000 with
[normal floppy speed](Amiga-Hardware-Custom-Chips#floppy-speed) reaches
its checker part about 30 seconds after the boot block starts, and the
whole demo follows the times of a real A500 within a few percent. With
Maximum speed ticked, the checker part, which runs from chip RAM, still
takes about 21 seconds, a little less than on the A500's clock: the chip
bus is what limits it.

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

A program's writes to the chip registers, and its reads of the beam, the
collisions and the CIA timers and clocks, wait for the processor's clock
to within a few microseconds. A program that polls the beam, or does one
step per frame, sees the beam where the real machine would have it. A
read of a port or a flag, such as the blitter's busy bit, may come up to
20 µs early, as what it reads stays until the program deals with it. When
it is further ahead than that, the core halts instead of spinning. Core 0
showing the chip set's display spins there, as it halts only to its tick.

A delay loop that counts down, a `DBF` or a `SUBQ` and `BNE`, halts the
core for the turns it counts while the PC sleeps, on a 68000 and on a
68020 alike: each turn takes the cycles of the processor's own table on
its own clock. With the tick off, it takes the real speed plus its share
of the chip bus; with the tick on, it halts for the time its chip RAM
accesses take. A 68000 loop in chip RAM fetches its code over the chip
bus, but a 68020 loop runs from its cache and only its data accesses to
chip RAM count. So a delay loop in fast RAM, or a 68020 one that makes no
chip data access, runs as before with the tick on. Decaying Paradise's
text pages, which wait with 31 x 61441 `DBF` turns under a high-resolution
4-plane screen, last about 7 seconds each as on an A500 (before, about 2.5
seconds). A loop that reads no hardware and is not a plain delay is timed
by its instructions.

## The chip bus

The chip RAM bus belongs to the chips: the display, the copper and the
blitter take their slots first, and the processor gets the ones they
leave. Hombre counts, for every frame, the slots the bitplanes and the
copper take, and a processor that runs code from chip RAM waits for the
rest, with or without the Maximum speed tick. Hombre takes the share
from the whole frame, one frame late after a display change.

- **A 68000 under a high-resolution screen of 4 bitplanes:** it gets
  less than half the slots, 0.43 of the even slots.
- **A 68000 under a low-resolution screen of up to 4 bitplanes:** the
  bitplanes take none of the slots the processor uses and only the
  copper does, about 1 percent.
- **A 68020:** it has a cache and a 32-bit chip bus. Its loops run from
  the cache, and only its accesses to chip RAM data wait (a slot is 8
  clock cycles at 14.19 MHz). A cached loop that touches no chip data is
  not slowed in either mode.
- **A 68020's cache clears:** a program clears the instruction cache
  after it loads code, as Arte does after each track and file it reads.
  Hombre keeps a copy of the bytes each translated block came from and, at
  a clear, drops only the blocks whose bytes changed; the rest, and the
  wait loops [found among them](Multiple-Cores-Wait-Loops), stay. Without
  this a demo that clears often showed a much higher processor load on a
  68020 than on a 68000, since it translated its code again each time.
- **Code in fast RAM:** it does not wait for the chip bus and is not
  limited. AmigaDOS loads programs there.
- **Maximum speed:** the tick removes only the processor's own clock
  limit, so its own work costs no time; its accesses to chip RAM still
  wait for the chip bus, as on any Amiga however fast its processor. A
  68000 boot block at maximum speed runs only a little faster than on an
  A500: its code is in chip RAM and it has no cache. Lost World's checker
  part takes 20.7 seconds at maximum speed and 21.5 seconds at the A500's
  clock.
- **Delay loops:** a 68000 delay loop in chip RAM waits for the bus too;
  see [Delay loops and the beam](#delay-loops-and-the-beam).
- **Slow RAM:** at `$C00000` of an A500 it would be on the chip bus;
  Hombre maps none there, so nothing changes.

## What is not modelled

- **Where in the line an access falls:** the share is the frame's
  average, not the slot the access falls on.
- **Two processors:** each gets the whole free share.
- **Chip data from fast-RAM code, and the 68020's cache misses:** they
  are not charged the wait for the chip bus.
- **The CIAs' E clock:** accesses to the CIAs do not wait for it.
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

## The speed shown

The Hardware tab of the [System Monitor](System-Monitor#hardware) shows
the speed the processor really ran at, under `Running now`:
`Processor speed: about 7.1 MHz as a 68000`. Hombre adds up the cycles of
every block of translated code it runs, paced or not, and the monitor
divides the cycles of a second or more by the time, once a second.

- **Paced:** the figure is the processor's clock, about 7.1 MHz for a 68000
  and 14.2 MHz for a 68020, which also shows that the pacing holds.
- **Unpaced:** the figure is the cycles per second of the time the
  processor was busy, so a program that has the processor to itself reads
  the speed it really ran at: some hundreds of MHz as a 68000 and more as
  a 68020 on a PC.
- With several processors the figure is that of the fastest one. It reads
  `idle` while no processor is busy (under 5 % of its time, or a paced
  program doing almost nothing), and the first figure comes a second after
  the monitor opens.
- The time a program spends in the native libraries of the system counts no
  cycles, so a program that lives in exec or graphics reads low. The cycle
  tables are the same approximations the pacing uses, so the figure is
  rough: a block counts in full when it is entered.
- The figure counts the cycles of the code, not the time it waits for the
  chip bus, so a program in chip memory under a heavy display reads lower
  than the processor's clock.
- The figure is for the 68000 or 68020 timing of the running session. It is
  not what SysInfo's MHz line says: see
  [Performance](Performance#how-to-read-the-figures).

The serial log gives the last figure when the monitor closes:
`monitor: closed by F12, processor speed 7.1 MHz`.

## Choosing maximum speed

The **Maximum speed** tick box is on the
[Hardware tab](System-Monitor#hardware), beside the processor buttons. The
caption under them says what it does: `Off: A500 (68000) or A1200
(68020) speed for programs that take over the machine. On: no limit. Takes
effect at once.` The
limit it lifts is the processor's own clock: accesses to chip RAM still
wait for the chip bus ([The chip bus](#the-chip-bus)). It starts
unticked. `s` ticks and unticks it. There is one tick for whichever
processor runs, so it need not be set again when the processor is picked
again.

Unlike the processor, the tick applies at once, while a program runs, in
both directions. Ticking it frees the running program from the processor's
clock on every processor core: the program goes on from where it is, at
the speed the PC gives it, with the waits for the chip bus kept. Unticking
it paces the program again from that moment, at the speed of the real
processor; it does not make up for the time it ran fast. Nothing restarts.
Programs that were never paced, the Workbench and the shell, are not
affected. With Auto the tick applies to the processor Auto picks: 68000 for
a boot block disk, 68020 for AmigaDOS. The processor, chip set and floppy
speed still apply at the next start.

The tick is saved with the other hardware choices in `monitor.hardware`
in `HOMBRE.CFG`, as `maxspeed=on` or `off`, such as
`cpu=auto chipset=ecs floppy=turbo joystick=on maxspeed=off`. A value
without it means off; an unknown word keeps the default of its choice,
and the others still count. Files saved before the tick was one for both
processors hold `max68000=` and `max68020=` instead. They are still read,
and either one `on` ticks Maximum speed; only `maxspeed=` is written.

The serial log says the speed a session runs at:
`m68k: speed of an A500`, `m68k: speed of an A1200` or
`m68k: speed maximum`. It says it again when the tick changes while the
session runs, and a program paced again logs `m68k: paced <name>` once
more.
