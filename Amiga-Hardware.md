# The Amiga hardware

Hombre has no Amiga chips, yet SysInfo finds an ECS Agnus, an ECS Denise
and a 68000, and a cracktro can take the display over with its own copper
list. Most programs ask the system for everything; some poll the beam,
read a CIA's time of day counter, probe the processor with a trap handler
or drive the chips outright. Hombre answers them with a model of the
hardware, written in C++ in `common/hardware/`.

![SysInfo 4.4 on Hombre](images/sysinfo-hardware.png)

SysInfo finds the chips through their registers and the 68000 through its
trap handler. It reports "CLOCK FOUND" because battclock.resource gives it
a clock, set from the PC's at boot, and times its speed test with a
vertical blank server. Its line rate, frame rate and E clock follow the
[video standard](Amiga-Hardware-Video) the machine runs at:

| Standard | Line rate | Frame rate | E clock |
|---|---|---|---|
| NTSC, as here | 15.72 kHz | 60 Hz | 715 909 Hz |
| PAL, after ScreenMode has put the Workbench in a PAL mode | 15.60 kHz | 50 Hz | 709 379 Hz |

## The pages

| Page | What the model does today |
|---|---|
| [Address map and accesses](Amiga-Hardware-Address-Map) | Where the hardware lies, the path of an access, several cores, and what reads as zero. |
| [Video standard and beam](Amiga-Hardware-Video) | PAL or NTSC after the screen in front: the beam position, frame and line counts and the E clock. |
| [Custom chip registers](Amiga-Hardware-Custom-Chips) | Every register and what it does, and the floppy disk DMA. |
| [The copper](Amiga-Hardware-Copper) | A program's copper list, run with the beam, and the bitplanes and sprites it shows. |
| [The blitter](Amiga-Hardware-Blitter) | Area mode blits in chip memory, with BBUSY for the time the chips take. No fill or line mode. |
| [The CIAs](Amiga-Hardware-CIA) | Address decoding, time of day counters, timers, port A, the keyboard and the interrupt mask. |
| [The Paula mixer](Amiga-Hardware-Paula) | audio.device's four-voice mixer, and the channels a program drives through the registers. |
| [Vertical blank servers](Amiga-Hardware-Vertical-Blank) | The VERTB chain, called once a frame. |
| [Processor exceptions](Amiga-Hardware-Exceptions) | `tc_TrapCode` and `RTE`, `Supervisor`, a program's own level 2, 3 and 6 handlers, and software interrupts. |

The DMA modelled is the copper, the bitplanes, the sprites, the blitter's
area mode, Paula's channels and floppy disk reads. A program that takes the
machine over gets
[interrupt levels 1 to 6](Amiga-Hardware-Exceptions#hardware-interrupts);
exec's `Cause` runs
[software interrupts](Amiga-Hardware-Exceptions#software-interrupts).

## What is not modelled yet

- **CIA timers.** Timer B cannot count timer A's underflows or the CNT
  pin, and the alarm is never compared.
- **Interrupts.** Requests are looked at between blocks of translated
  code and at the 1 kHz tick, not at the moment they are raised, and the
  copper only moves at the tick. Paula's audio interrupts are not made.
  exec calls the
  [vertical blank servers](Amiga-Hardware-Vertical-Blank) once a frame by
  itself, beside a program's level 3 handler; the other server chains are
  never called.
- **DMA.** No disk writing. The
  [blitter](Amiga-Hardware-Blitter#what-is-missing) has no fill or line
  mode, and the [copper's](Amiga-Hardware-Copper) display shows no hold
  and modify, extra half bright, dual playfield or sprite collisions.
  ADKCON's modulation and AUDxDAT are not modelled. Intuition's screens are
  drawn from their own bitmaps, not from the chip registers.
- **Serial port and pot ports.** SERDATR reports an idle port and POTGOR
  only the right mouse button. Nothing is sent or received through SERDAT,
  and CIA-A's SDR receives only the keyboard.
- **Input for other programs.** JOY0DAT, JOY1DAT, the fire buttons and the
  keyboard through CIA-A follow the PC's input only for a program that
  [has taken the machine](Compatibility-and-Status-Programs#programs-that-take-the-machine-over), as a boot block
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
  ROM find 60.0; writes are ignored. The rest is empty: the libraries are
  native code, not a ROM image.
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
  [interrupts](Amiga-Hardware-Exceptions#hardware-interrupts) and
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

| File | What is there |
|---|---|
| `common/hardware/address_map.hpp` | The hardware range. |
| `common/hardware/chipset.hpp` | The PAL and NTSC timing and identities, and the lines in a number of colour clocks. |
| `common/hardware/video_timing.cpp` | The standard the machine runs at, its epochs, and the beam, counts and E clock read from them. |
| `common/hardware/custom_chips.cpp` | The custom chip registers. |
| `common/hardware/copper.cpp` | The copper, run a frame at a time, and the lines of the display window. |
| `common/hardware/bitplanes.cpp` | The bitplane fetch of a line and its pixels. |
| `common/hardware/sprites.cpp` | The sprites' DMA and comparators through a frame, and their pixels in a window row. |
| `common/hardware/blitter.cpp` | The blitter's area mode. |
| `common/hardware/blit_shadow.cpp` | What the screen shows of a blit the blitter would not yet have finished. |
| `common/hardware/cia.cpp` | One 8520: time of day, timers, port A, the serial register, the interrupt mask. |
| `common/hardware/chip_lock.hpp` | The lock a CIA or Paula holds over one access. |
| `common/hardware/floppy.cpp` | The four drives on CIA-B's lines and the MFM tracks made from the ADF images. |
| `common/hardware/amiga_hardware.cpp` | The address decoding, the split into words and bytes, and the input of a program that takes the machine. |
| `common/hardware/rom_image.cpp` | The ROM header and exec's ID string at `$F80000`. |
| `common/hardware/paula.cpp` | Paula's channels as a program drives them. |
| `common/hardware/paula_mixer.hpp` | The four-voice mixer. |
| `common/hardware/relaxed.hpp` | The relaxed atomic values the registers are kept in. |
| `common/m68k_jit.cpp` | The access routines and the hook, the exception exits and `RTE`. |
| `common/libs/exec.cpp` | The chip memory regions, the delivery to `tc_TrapCode`, ExecBase's rates and the vertical blank servers. |
| `common/libs/intuition.cpp` | Picks the standard after the front screen's mode. |
| `kernel/m68k_run.cpp` | Connects the model to the translator and the clock; runs the copper, follows BEAMCON0's standard, raises a program's interrupts and feeds the mouse, keyboard and joystick from the tick. |
| `kernel/amiga_display.hpp` | Draws the chip set's display in place of the front screen. |

The tests are `tests/test_chipset.cpp`, `test_video_timing.cpp`,
`test_custom_chips.cpp`, `test_cia.cpp`, `test_amiga_hardware.cpp`,
`test_rom_image.cpp`, `test_copper.cpp`, `test_sprites.cpp`,
`test_blitter.cpp`, `test_floppy.cpp`, `test_paula.cpp` and
`test_paula_mixer.cpp`, with the exception and interrupt delivery in
`test_exec.cpp`.

Start with the [address map](Amiga-Hardware-Address-Map).
