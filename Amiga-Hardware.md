# The Amiga hardware

Most Amiga programs ask the system for everything they need. Some also read
the chips directly: they poll the beam position, read a CIA's time of day
counter, check which Agnus and Denise are fitted, or install a trap handler
and run an instruction that may fault. Hombre answers them with a small
model of the hardware, written in C++ in `common/hardware/`.

![SysInfo 4.4 on Hombre](images/sysinfo-hardware.png)

SysInfo 4.4 finds an ECS Agnus and an ECS Denise through the registers, and
a 68000 through its trap handler. It reports "CLOCK FOUND" because
battclock.resource gives it a clock, set from the PC's at boot. Its speed
test times itself with a vertical blank server. Its line rate, frame rate
and E clock come from the [video standard](Amiga-Hardware-Video) the
machine runs at:

| Standard | Line rate | Frame rate | E clock |
|---|---|---|---|
| NTSC, as here | 15.72 kHz | 60 Hz | 715 909 Hz |
| PAL, after ScreenMode has put the Workbench in a PAL mode | 15.60 kHz | 50 Hz | 709 379 Hz |

## The pages

| Page | What the model does today |
|---|---|
| [Address map and accesses](Amiga-Hardware-Address-Map) | Where the hardware lies, the path of an access, several cores and what reads as zero. |
| [Video standard and beam](Amiga-Hardware-Video) | PAL or NTSC, after the screen in front, and how the standard changes: the beam position, the frames and lines counted and the E clock. |
| [The custom chip registers](Amiga-Hardware-Custom-Chips) | Every register and what it does: the beam position, the chip identities, idle inputs, and the DMA, interrupt and audio control bits as stored values. |
| [The copper](Amiga-Hardware-Copper) | Runs a program's copper list with the beam. Its background colours and low and high resolution bitplanes, in the normal or the overscan window, show while the program has the display. |
| [The blitter](Amiga-Hardware-Blitter) | Area mode blits in chip memory, run whole when the processor writes BLTSIZE and a bounded part a tick when the copper does, with BZERO, BBUSY for the time the chips take, and the BLIT interrupt request. No area fill or line mode. |
| [The CIAs](Amiga-Hardware-CIA), CIA-A and CIA-B | Address decoding and the registers: time of day counters that count frames and lines, timers that count E clocks, port A inputs with the left mouse button, and interrupt requests. The other registers keep what is written. |
| [The Paula mixer](Amiga-Hardware-Paula) | Paula's sound: a four-voice mixer behind audio.device, and the four channels a program drives through the registers and DMACON. |
| [Vertical blank servers](Amiga-Hardware-Vertical-Blank) | exec calls the servers of the VERTB chain once a frame, at its start. |
| [Processor exceptions](Amiga-Hardware-Exceptions) | Delivered to the task's `tc_TrapCode` and ended with `RTE`; CIA-B's level 6 and the vertical blank's level 3 interrupt delivered to the program that enabled them. |

The copper, the bitplanes, the blitter's area mode and Paula's channels
are the DMA modelled. Level 6, from CIA-B, and level 3, from the vertical
blank, are the only hardware interrupts delivered; exec's `Cause` runs
[software interrupts](Amiga-Hardware-Exceptions#software-interrupts).
[What is not modelled yet](#what-is-not-modelled-yet) lists the rest.

## What is not modelled yet

- **CIA timers.** Timer B cannot count timer A's underflows or the CNT
  pin, and the alarm is never compared.
- **Interrupts.** Only two
  [levels](Amiga-Hardware-Exceptions#hardware-interrupts) reach a program:
  level 6, from CIA-B or EXTER, and level 3, from the vertical blank. They
  come at the 1 kHz tick of its processor rather than at the moment of the
  request. The copper, the [blitter](Amiga-Hardware-Blitter), Paula's
  audio channels and CIA-A interrupt no program; the blitter and CIA-A
  only set their request bits. exec calls the
  [vertical blank servers](Amiga-Hardware-Vertical-Blank) once a frame by
  itself, beside a program's level 3 handler, and the other server chains
  are never called.
- **DMA.** No sprite DMA or disk writing, the
  [blitter](Amiga-Hardware-Blitter#what-is-missing) has no fill or line
  mode, and the [copper's](Amiga-Hardware-Copper) display shows no hold and
  modify, extra half bright, dual playfield or sprites. Paula's audio
  interrupts, ADKCON's modulation and AUDxDAT are not modelled. Intuition's
  screens are drawn from their own bitmaps, not from the chip registers.
  Copper interrupts are not made.
- **Serial port, pot ports and keyboard.** SERDATR reports an idle port
  and POTGOR only the right mouse button. Nothing is sent or received
  through SERDAT or CIA-A's SDR.
- **The clock chip.** The battery-backed clock at `$DC0000` reads 0.
  Programs that go through battclock.resource, as they do on Kickstart 2.0
  and later, find a clock there; only those that read the chip directly
  find none.
- **Gary, Ramsey and other board logic.** Their registers read 0.
- **Autoconfig.** Nothing answers in the expansion space at `$E80000`, so
  there are no boards to find.
- **The Kickstart ROM.** The 512 KiB at `$F80000` show a ROM header and
  exec's ID string, so programs that read the system's version from the ROM
  find 60.0; writes are ignored. The rest of the ROM is empty: the
  libraries are native code, not a ROM image.
- **Instruction fetches and native code.** Only data accesses of translated
  68000 code reach the model. Code run from the range, and Hombre's
  libraries given a pointer into it, see the guest memory under the range.
  So do audio.device's sample reads.
- **Read-modify-write.** `TAS`, `BCHG`, `BCLR` and `BSET` on a hardware
  address are a read and a separate write.
- **Frames.** Every frame is a long frame of 313 (PAL) or 263 (NTSC) lines.
  There is no interlace or short frame, and the beam is not tied to what
  the PC's display shows.
- **One state for all programs.** The model is set up once at boot and not
  reset when a program ends. A program that ends gives back only what it
  took over: the [copper](Amiga-Hardware-Copper), the
  [interrupts](Amiga-Hardware-Exceptions#hardware-interrupts) and
  [Paula's channels](Amiga-Hardware-Paula#the-registers).
  When the program had taken the copper, the Workbench screen is also drawn
  again, so that damage to display memory does not stay on it.

## Limits

- The horizontal [beam position](Amiga-Hardware-Video#the-beam-position)
  moves in steps of 3 or 4 colour clocks, as the clock counts whole
  microseconds.
- A voice that plays when the standard changes keeps the rate it took
  until it takes its next period.
- An E clock wait asked for before a change of standard ends when the
  count it waits for would have come at the old rate.

## In the source

| File | What is there |
|---|---|
| `common/hardware/address_map.hpp` | The hardware range. |
| `common/hardware/chipset.hpp` | The PAL and NTSC timing and identities, and the lines in a number of colour clocks. |
| `common/hardware/video_timing.cpp` | The standard the machine runs at, its epochs, and the beam, counts and E clock read from them. |
| `common/hardware/custom_chips.cpp` | The custom chip registers. |
| `common/hardware/copper.cpp` | The copper, run a frame at a time, and the lines of the display window. |
| `common/hardware/bitplanes.cpp` | The bitplane fetch of a line and its pixels. |
| `common/hardware/blitter.cpp` | The blitter's area mode. |
| `common/hardware/cia.cpp` | One 8520: time of day, port A, the interrupt mask. |
| `common/hardware/amiga_hardware.cpp` | The address decoding and the split into words and bytes. |
| `common/hardware/rom_image.cpp` | The ROM header and exec's ID string at `$F80000`. |
| `common/hardware/paula.cpp` | Paula's channels as a program drives them. |
| `common/hardware/paula_mixer.hpp` | The four-voice mixer. |
| `common/hardware/relaxed.hpp` | The relaxed atomic values the registers are kept in. |
| `common/m68k_jit.cpp` | The access routines and the hook, the exception exits and `RTE`. |
| `common/libs/exec.cpp` | The chip memory regions, the delivery to `tc_TrapCode`, ExecBase's rates and the vertical blank servers. |
| `common/libs/intuition.cpp` | Picks the standard after the front screen's mode. |
| `kernel/m68k_run.cpp` | Connects the model to the translator and the clock; runs the copper, follows BEAMCON0's standard, raises a program's level 3 and level 6 interrupts and sets the mouse buttons from the tick. |
| `kernel/amiga_display.hpp` | Draws the chip set's display in place of the front screen. |

The tests are `tests/test_chipset.cpp`, `tests/test_video_timing.cpp`,
`tests/test_custom_chips.cpp`, `tests/test_cia.cpp`,
`tests/test_amiga_hardware.cpp`, `tests/test_rom_image.cpp`,
`tests/test_copper.cpp`, `tests/test_blitter.cpp`, `tests/test_paula.cpp`
and `tests/test_paula_mixer.cpp`, with the exception and interrupt
delivery in `tests/test_exec.cpp`.
