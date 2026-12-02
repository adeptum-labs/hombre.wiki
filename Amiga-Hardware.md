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
| [The copper](Amiga-Hardware-Copper) | Runs a program's copper list once a frame. Its background colours and low resolution bitplanes, the chip set's display, show while the program has the display. |
| [The CIAs](Amiga-Hardware-CIA), CIA-A and CIA-B | Address decoding and the registers: time of day counters that count frames and lines, port A inputs with the left mouse button, an interrupt mask. The other registers keep what is written. |
| [The Paula mixer](Amiga-Hardware-Paula) | Paula's sound: a four-voice mixer behind audio.device, not driven by the registers. |
| [Vertical blank servers](Amiga-Hardware-Vertical-Blank) | exec calls the servers of the VERTB chain once a frame, at its start. |
| [Processor exceptions](Amiga-Hardware-Exceptions) | Delivered to the task's `tc_TrapCode` and ended with `RTE`. |

Nothing in the model raises an interrupt or counts a timer yet, and the
copper and the bitplanes are the only DMA.
[What is not modelled yet](#what-is-not-modelled-yet) lists the rest.

## What is not modelled yet

- **CIA timers.** Timer A and B read back what was written and do not
  count. CRA and CRB start nothing.
- **Interrupts.** Neither the custom chips nor the CIAs raise any. INTENA,
  INTREQ and the CIA interrupt masks keep their bits and nothing else: the
  hardware sets no INTREQ bit but VERTB, which only shows in INTREQR, and
  no ICR bit, and the alarm is never compared. exec calls the
  [vertical blank servers](Amiga-Hardware-Vertical-Blank) once a frame by
  itself; the other server chains and the interrupt handlers are never
  called.
- **DMA.** No blitter, sprite, disk or audio DMA, and the
  [copper's](Amiga-Hardware-Copper) display shows low resolution bitplanes
  only. DMACON keeps its bits. The registers that would drive the others,
  from the blitter's to the Paula audio registers, read 0 and ignore
  writes. The screen is drawn by graphics.library and Intuition,
  not from chip registers. Copper interrupts and copper-driven blits are
  not made.
- **Serial port, pot ports and keyboard.** SERDATR reports an idle port
  and POTGOR only the right mouse button. Nothing is sent or received through SERDAT or CIA-A's SDR.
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
  There is no interlace or short frame, BEAMCON0 cannot change the
  standard, and the beam is not tied to what the PC's display shows.
- **One state for all programs.** The model is set up once at boot and not
  reset when a program ends.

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
| `common/hardware/cia.cpp` | One 8520: time of day, port A, the interrupt mask. |
| `common/hardware/amiga_hardware.cpp` | The address decoding and the split into words and bytes. |
| `common/hardware/rom_image.cpp` | The ROM header and exec's ID string at `$F80000`. |
| `common/hardware/paula_mixer.hpp` | The four-voice mixer. |
| `common/hardware/relaxed.hpp` | The relaxed atomic values the registers are kept in. |
| `common/m68k_jit.cpp` | The access routines and the hook, the exception exits and `RTE`. |
| `common/libs/exec.cpp` | The chip memory regions, the delivery to `tc_TrapCode`, ExecBase's rates and the vertical blank servers. |
| `common/libs/intuition.cpp` | Picks the standard after the front screen's mode. |
| `kernel/m68k_run.cpp` | Connects the model to the translator and the clock; runs the copper, follows BEAMCON0's standard and sets the mouse buttons from the tick. |
| `kernel/amiga_display.hpp` | Draws the chip set's display in place of the front screen. |

The tests are `tests/test_chipset.cpp`, `tests/test_video_timing.cpp`,
`tests/test_custom_chips.cpp`, `tests/test_cia.cpp`,
`tests/test_amiga_hardware.cpp`, `tests/test_rom_image.cpp`,
`tests/test_copper.cpp` and `tests/test_paula_mixer.cpp`, with the
exception delivery in `tests/test_exec.cpp`.
