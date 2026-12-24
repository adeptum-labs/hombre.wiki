# The Amiga hardware

Hombre has no Amiga chips, yet SysInfo finds an ECS Agnus, an ECS Denise
and a 68020, or what the [Hardware tab](System-Monitor#hardware) picks, and a cracktro can take the display over with its own copper
list. Most programs ask the system for everything; some poll the beam,
read a CIA's time of day counter, probe the processor with a trap handler
or drive the chips outright. Hombre answers them with a model of the
hardware, written in C++ in `common/hardware/`.

![SysInfo 4.4 on Hombre](images/sysinfo-hardware.png)

SysInfo finds the chips through their registers and the processor through its
trap handler. It reports "CLOCK FOUND" because battclock.resource gives it
a clock, set from the PC's at boot, and times its speed test with a
vertical blank server. Its line rate, frame rate and E clock follow the
[video standard](Amiga-Hardware-Video) the machine runs at:

- **PAL,** which every machine starts as, as here: 15.60 kHz, 50 Hz,
  E clock 709 379 Hz.
- **NTSC,** after ScreenMode has put the Workbench in an NTSC mode:
  15.72 kHz, 60 Hz, E clock 715 909 Hz. A program that has the
  display can also
  [pick the standard itself](Amiga-Hardware-Display#pal-or-ntsc).

## The chip set

The model answers as one of four chip sets, picked on the
[Hardware tab](System-Monitor#hardware) and taken at the next start. Each
has everything of the ones before it:

- **OCS:** the original Agnus and Denise. Six bitplanes and 32 colours of
  12 bits. There is no BEAMCON0, and DENISEID reads `$FFFF`.
- **ECS,** the default: BEAMCON0, DIWHIGH, BRDRBLNK for a black border,
  and the blitter's big blits through BLTSIZV and BLTSIZH.
- **AGA:** Alice and Lisa. A palette of 256 colours of 24 bits, BPLCON3,
  BPLCON4 and FMODE, seven and eight bitplanes fetched 16, 32 or 64 bits
  at a time, HAM8, super high resolution, and sprites of 16, 32 or 64
  pixels.
- **Hombre:** answers every program as AGA.

VPOSR, DENISEID and GfxBase's `ChipRevBits0` name the chips of the chip
set that runs. The [custom chip registers](Amiga-Hardware-Custom-Chips)
and [the chip set's display](Amiga-Hardware-Display) describe what each
one has.

## The pages

![The parts of the Amiga hardware model](images/hardware-overview.svg)

- [Address map and accesses](Amiga-Hardware-Address-Map): where the
  hardware lies, the path of an access, several cores, and what reads as
  zero.
- [Video standard and beam](Amiga-Hardware-Video): PAL or NTSC after the
  screen in front, the beam position, the counts and the E clock.
- [Custom chip registers](Amiga-Hardware-Custom-Chips): every register and
  what it does, and the floppy disk DMA.
- [The copper](Amiga-Hardware-Copper): a program's copper list, run with
  the beam.
- [The chip set's display](Amiga-Hardware-Display): the window, bitplanes
  and sprites that list shows.
- [The blitter](Amiga-Hardware-Blitter) and its
  [timing and limits](Amiga-Hardware-Blitter-Timing): area mode blits,
  fills and lines, with BBUSY for the time the chips take.
- [The CIAs](Amiga-Hardware-CIA): address decoding, time of day counters,
  timers, port A, the keyboard and the interrupt mask.
- [The Paula mixer](Amiga-Hardware-Paula): audio.device's four-voice
  mixer, and the channels a program drives through the registers.
- [Processor exceptions](Amiga-Hardware-Exceptions): `tc_TrapCode`, `RTE`
  and `Supervisor`.
- [Interrupts](Amiga-Hardware-Interrupts): a program's own level 1 to 6
  handlers, the vertical blank servers and software interrupts.

The DMA modelled is the copper, the bitplanes, the sprites, the blitter,
Paula's channels and floppy disk reads and writes. A program that takes the
machine over gets
[interrupt levels 1 to 6](Amiga-Hardware-Interrupts#hardware-interrupts);
exec's `Cause` runs
[software interrupts](Amiga-Hardware-Interrupts#software-interrupts).

## What is not modelled yet

- **CIA timers.** Timer B cannot count timer A's underflows or the CNT
  pin, and the alarm is never compared.
- **Interrupts.** Requests are looked at between blocks of translated
  code and at the 1 kHz tick, not at the moment they are raised. The
  copper moves at the tick, and when a processor reads the beam position,
  starts a blit or writes a display register.
  exec calls the
  [vertical blank servers](Amiga-Hardware-Interrupts#vertical-blank-servers) once a frame by
  itself, beside a program's level 3 handler; the other server chains are
  never called.
- **DMA.** A blit takes
  [no cycles](Amiga-Hardware-Blitter-Timing#what-is-missing) from the
  beam or the processor. ADKCON's modulation is not modelled. Intuition's
  screens are drawn from their own bitmaps, not from the chip registers,
  so a screen Intuition opens in a hold and modify mode is not decoded as
  one; only a program's own [copper list](Amiga-Hardware-Copper) shows
  hold and modify.
- **Serial port and pot ports.** SERDATR reports an idle port and POTGOR
  only the right mouse button. Nothing is sent or received through SERDAT,
  and CIA-A's SDR receives only the keyboard.
- **Input for other programs.** JOY0DAT, JOY1DAT, the fire buttons and the
  keyboard through CIA-A follow the PC's input only for a program that
  [has taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over), as a boot block
  program. Other programs read the left and right mouse buttons there, and
  nothing else.
- **The clock chip.** The battery-backed clock at `$DC0000` reads 0.
  Programs that go through battclock.resource, as they do on Kickstart 2.0
  and later, find a clock there; only those that read the chip find none.
- **Gary, Ramsey and other board logic.** Their registers read 0.
- **Autoconfig.** Nothing answers at `$E80000`, so there are no boards to
  find.
- **The Kickstart ROM.** The 512 KiB at `$F80000` show a ROM header and
  exec's ID string, so programs that read the system's version from the
  ROM find 60.1; writes are ignored. Beside the header lie the short
  handlers the system's exception vectors and autovectors point at. The
  rest is empty: the libraries are native code, not a ROM image.
- **Instruction fetches and native code.** Only data accesses of translated
  68000 code reach the model. Code run from the range, Hombre's libraries
  given a pointer into it, and audio.device's sample reads see the guest
  memory under the range.
- **Read-modify-write.** `TAS`, `BCHG`, `BCLR` and `BSET` on a hardware
  address are a read and a separate write.
- **Frames.** Every frame is a long frame of 313 (PAL) or 263 (NTSC) lines.
  There is no interlace or short frame, and the beam is not tied to what
  the PC's display shows.
- **One state for all programs.** The model is set up once at boot and not
  reset when a program ends. A program that ends gives back only what it
  took over: the [copper](Amiga-Hardware-Copper), the
  [interrupts](Amiga-Hardware-Interrupts#hardware-interrupts) and
  [Paula's channels](Amiga-Hardware-Paula#the-registers). When it had the
  copper, the Workbench screen is drawn again, so damage to display memory
  does not stay.

## Limits

- The horizontal [beam position](Amiga-Hardware-Video#the-beam-position)
  moves in steps of 3 or 4 colour clocks, as the clock counts whole
  microseconds.
- A voice that plays when the standard changes keeps its rate until it
  takes its next period.
- An E clock wait asked for before a change of standard ends when the
  count it waits for would have come at the old rate.

## In the source

The model is in `common/hardware/`, one file a chip: `custom_chips.cpp`,
`copper.cpp`, `bitplanes.cpp`, `sprites.cpp`, `collisions.cpp`,
`blitter.cpp`, `blit_shadow.cpp`, `cia.cpp`, `floppy.cpp`, `paula.cpp`,
`paula_mixer.hpp` and `paula_filter.hpp`, with the address decoding
in `amiga_hardware.cpp`, the video timing in `video_timing.cpp` and the
chip sets and their identities in `chipset.hpp`.
`common/m68k/jit.cpp` holds the access routines and the exception exits,
`common/libs/exec/` the delivery to `tc_TrapCode` (`exec_tasks.cpp`) and
the vertical blank servers (`exec_interrupts.cpp`), and
`kernel/amiga/chipset.cpp` connects the model to the translator
and the clock. The tests are the `tests/test_*.cpp` files named after the
chips.

Start with the [address map](Amiga-Hardware-Address-Map).
