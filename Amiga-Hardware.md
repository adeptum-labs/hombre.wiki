# The Amiga hardware

Most Amiga programs ask the system for everything they need. Some also read
the chips directly: they poll the beam position, read a CIA's time of day
counter, check which Agnus and Denise are fitted, or install a trap handler
and run an instruction that may fault. Hombre answers them with a small
model of the hardware, written in C++ in `common/hardware/`.

![SysInfo 4.4 on Hombre](images/sysinfo-hardware.png)

SysInfo 4.4 finds an ECS Agnus and an ECS Denise through the registers, and
a 68000 through its trap handler. It reports "CLOCK NOT FOUND" because there
is no clock chip. The mode it names, "NTSC:Low Res", comes from the screen
mode names rather than from the chips (see [Limits](#limits)).

| Part | What it does today |
|---|---|
| [Custom chips](#the-custom-chip-registers) | The beam position, the chip identities, idle inputs, and the DMA, interrupt and audio control bits as stored values. |
| [CIA-A and CIA-B](#the-cias) | Time of day counters that count frames and lines, port A inputs, an interrupt mask. The other registers keep what is written. |
| [Paula's sound](#the-paula-mixer) | A four-voice mixer behind audio.device, not driven by the registers. |
| [Processor exceptions](#processor-exceptions-and-tc_trapcode) | Delivered to the task's `tc_TrapCode` and ended with `RTE`. |

Nothing in the model raises an interrupt, counts a timer or moves data by
DMA yet. [What is not modelled yet](#what-is-not-modelled-yet) lists the
rest.

## The machine it presents

Hombre answers as a PAL Amiga with the ECS chipset. The numbers are in
`common/hardware/chipset.hpp`:

| | Value |
|---|---|
| Lines a frame | 313 |
| Length of a line | 64 µs |
| Length of a frame | 313 × 64 = 20 032 µs, 49.92 frames a second |
| Colour clocks a line | 227 |
| Agnus identity (VPOSR bits 8 to 14) | `$20` |
| Denise identity (DENISEID) | `$FC` |

exec agrees with this: ExecBase holds a `VBlankFrequency` and
`PowerSupplyFrequency` of 50, an `ex_EClockFrequency` of 709 379, and
`AttnFlags` of 0, a plain 68000.

The time comes from the kernel's clock: microseconds since the boot
calibrated the processor's time stamp counter, the same clock on every core
and never going back. Nothing ticks in the background. Each register works
out its value from the clock at the moment it is read, so the model costs
nothing while no program looks at it.

## Where the hardware lives

![The hardware in the address space](images/hardware-memory-map.svg)

The 6 MiB from `$A00000` to `$FFFFFF` are the hardware's
(`kHardwareStart` and `kHardwareEnd` in `common/hardware/address_map.hpp`).
Inside the range:

| Addresses | What answers |
|---|---|
| `$A00000`–`$BFFFFF` | The two CIAs, [decoded](#address-decoding) from bits 13, 12, 11 to 8 and 0. |
| `$C00000`–`$DFEFFF` | Nothing: reads are 0, writes are ignored. |
| `$DFF000`–`$DFFFFF` | The custom chips. Only address bits 1 to 8 pick the register, so the 256 registers repeat every `$200`: `$DFF204` reads VPOSR too. |
| `$E00000`–`$FFFFFF` | Nothing: reads are 0, writes are ignored. |

Hombre's guest memory is one block: 64 MiB of chip memory from address 0
and up to 512 MiB of fast memory from `$4000000`. The hardware range lies
inside the chip memory, so exec builds chip memory as two regions, from
`$10000` to `$9FFFFF` and from `$1000000` to `$3FFFFFF`, and `AllocMem`
never returns an address in between. About 58 MiB of the 64 MiB can be
allocated.

Addresses are 32 bits wide. The range is not repeated higher up: `$FFBFE001`
is not a CIA, and lies outside guest memory.

## The path of an access

![The path of a register access](images/hardware-access-path.svg)

The translator turns every 68000 memory access into a call of a shared
access routine, one for each size. When the hardware is present, these
routines check the range before anything else:

1. A word or long at an odd address is an address error, as on a 68000,
   and stops the program. That check comes first, so it holds in the
   hardware range too.
2. An access that **starts** in `$A00000`–`$FFFFFF` goes to the hardware
   routine. A long read at `$9FFFFE` starts below the range and reads
   memory.
3. Everything else goes on to the usual checks and to guest memory. For
   those accesses the range check is two compares.

The hardware routine calls the hook the kernel registered in
`kernel/m68k_run.cpp`, with the address and 1, 2 or 4 bytes. A write
passes only the bytes written: a byte write is masked to 8 bits, a word
write to 16. The value comes back in a register, and the block goes on.
Translated code does not leave its chain of blocks for this, and no task
switch happens.

Inside the model (`AmigaHardware` in `common/hardware/amiga_hardware.cpp`)
an access is cut to the width of the chip:

- **Custom chips** work in words. A long is two words, at the address and
  the address plus 2. A byte read takes the matching half of the word: the
  high byte at an even address, the low byte at an odd one. A byte write
  puts the byte in both halves, so `MOVE.B #$81,$DFF097` writes `$8181` to
  DMACON.
- **CIAs** work in bytes. A word is two bytes and a long four, each decoded
  on its own, which is how a word access can reach both chips.
- **Every other address** reads as 0 and ignores the write.

`TAS`, `BCHG`, `BCLR` and `BSET` on a hardware address read the byte and
then write it back changed. For memory the same instructions use one locked
exchange; for the hardware they are two separate accesses.

Instruction fetches and Hombre's own native code do not take this path:
they see the guest memory that lies under the range, which nothing uses.

## Several cores

Tasks run on all cores at once (see [Multiple cores](Multiple-Cores)), so
two cores may read the hardware at the same moment. The model is built for
that:

- The hook is called from any core, without the library lock, and does not
  stop the other cores.
- Each access reads the clock once. A long read at `$DFF004` gets VPOSR and
  VHPOSR from the same moment, so the line in the high word always matches
  the position in the low word.
- Every register is kept in its own atomic value, read and changed with
  relaxed atomic operations. A set or clear of DMACON, INTENA, INTREQ,
  ADKCON or a CIA's interrupt mask is a single atomic OR or AND, so bits
  set by two cores at once are both kept.
- The clock is the same on every core and never goes back, so a program
  that polls the beam on one core and then on another never sees the time
  run backwards.

Two things are shared that a program may expect to be its own. A CIA's time
of day latch and its stopped value belong to the chip, so a read of TODHI on
one core and of TODLO on another release each other's latch. And a write to
the time of day counter changes several values one after the other, so two
cores that write the counter at the same moment can leave a mix of both.

## The custom chip registers

The addresses are those of the registers in the first `$200` bytes from
`$DFF000`. A read register that is written, and a write register that is
read, behave like an unknown register: the read is 0, the write is ignored.

| Address | Register | Direction | Behaviour |
|---|---|---|---|
| `$DFF002` | DMACONR | read | The bits DMACON set, bits 0 to 10. |
| `$DFF004` | VPOSR | read | `$8000` (long frame), the Agnus identity `$20` in bits 8 to 14, and bit 8 of the line in bit 0. Reads `$A000` on lines 0 to 255 and `$A001` on lines 256 to 312. |
| `$DFF006` | VHPOSR | read | Bits 0 to 7 of the line in the high byte, the horizontal position in the low byte. |
| `$DFF010` | ADKCONR | read | The bits ADKCON set, bits 0 to 14. |
| `$DFF016` | POTGOR | read | Always `$FF00`: inputs nothing drives. |
| `$DFF018` | SERDATR | read | Always `$3800`: an idle serial port. |
| `$DFF01C` | INTENAR | read | The bits INTENA set, bits 0 to 14. |
| `$DFF01E` | INTREQR | read | The bits INTREQ set, bits 0 to 14. |
| `$DFF07C` | DENISEID | read | Always `$00FC`. |
| `$DFF096` | DMACON | write | Bit 15 set: bits 0 to 10 of the value are set. Bit 15 clear: they are cleared. |
| `$DFF09A` | INTENA | write | The same, for bits 0 to 14. |
| `$DFF09C` | INTREQ | write | The same, for bits 0 to 14. |
| `$DFF09E` | ADKCON | write | The same, for bits 0 to 14. |

All other registers read as 0 and ignore writes.

The four control registers only keep their bits. A set followed by a clear
reads back as it was, which is what programs that save and restore them
need. Setting a DMA bit starts no DMA, setting an interrupt bit raises no
interrupt, and the hardware never sets an INTREQ bit itself.

The model starts with every register at 0 when Hombre boots, and is not
reset between programs: bits one program leaves set in DMACON are still set
for the next.

## The beam position

![The beam position follows the clock](images/hardware-beam.svg)

The beam position is worked out from the clock on every read
(`beam_at` in `chipset.hpp`):

```
in_frame = now_us mod 20032
line     = in_frame / 64                 0 to 312
hpos     = (in_frame mod 64) × 227 / 64  0 to 223
```

Frame 0 starts when the clock starts, at boot. A program that waits for a
line, or for the line to change, waits for real time to pass, at the speed
of a PAL Amiga. That is what keeps such loops from running forever.

The clock counts whole microseconds, so the horizontal position moves in 64
steps of 3 or 4 colour clocks, and its last value in a line is 223. A
program that waits for one exact position, rather than for a position at or
past it, may miss it.

Every frame reports the long frame bit and has 313 lines; there are no
short frames.

## The CIAs

Each CIA is an 8520 as the board wires it (`common/hardware/cia.cpp`). Both
have the same model; the board gives each its rate and its inputs.

| | CIA-A | CIA-B |
|---|---|---|
| Base address | `$BFE001`, odd bytes | `$BFD000`, even bytes |
| Register spacing | `$100` | `$100` |
| Time of day counts | once a frame, every 20 032 µs | once a line, every 64 µs |
| Port A inputs pulled high | bits 2 to 7 | bits 0 to 5 |

### Address decoding

![Decoding a CIA address](images/hardware-cia-decode.svg)

Any address from `$A00000` to `$BFFFFF` reaches the CIAs:

- Bits 8 to 11 are the register number, 0 to 15.
- An odd address with bit 12 clear reaches CIA-A.
- An even address with bit 13 clear reaches CIA-B.
- Every other bit is ignored.

A byte that reaches neither chip, such as `$BFF000` or `$BFD001`, reads as
0 and its write is lost. A word at an address with both bits 12 and 13
clear, such as `$BFC100`, reaches both chips: its high byte is CIA-B's
register and its low byte CIA-A's.

### The registers

| Register | CIA-A | CIA-B | Behaviour |
|---|---|---|---|
| 0, PRA | `$BFE001` | `$BFD000` | Port A. The input bits read high, the others read back what was written. |
| 1, PRB | `$BFE101` | `$BFD100` | Reads back what was written. |
| 2, DDRA | `$BFE201` | `$BFD200` | Reads back what was written. Does not change which bits of PRA are inputs. |
| 3, DDRB | `$BFE301` | `$BFD300` | Reads back what was written. |
| 4 to 7, TALO to TBHI | `$BFE401`–`$BFE701` | `$BFD400`–`$BFD700` | Read back what was written. The timers do not count. |
| 8, TODLO | `$BFE801` | `$BFD800` | Time of day, bits 0 to 7. |
| 9, TODMID | `$BFE901` | `$BFD900` | Time of day, bits 8 to 15. |
| 10, TODHI | `$BFEA01` | `$BFDA00` | Time of day, bits 16 to 23. |
| 11 | `$BFEB01` | `$BFDB00` | Reads back what was written. |
| 12, SDR | `$BFEC01` | `$BFDC00` | Reads back what was written. |
| 13, ICR | `$BFED01` | `$BFDD00` | Reads 0. A write sets or clears bits of the interrupt mask. |
| 14, CRA | `$BFEE01` | `$BFDE00` | Reads back what was written. |
| 15, CRB | `$BFEF01` | `$BFDF00` | Reads back what was written. Bit 7 sends time of day writes to the alarm. |

Every register starts at 0 at boot.

### The time of day counter

![The time of day counters](images/hardware-tod-rates.svg)

The counter is 24 bits wide and, like the beam, is worked out from the
clock when it is read: the number of whole frames (CIA-A) or lines (CIA-B)
since boot, plus an offset that a write sets. CIA-A counts 49.92 times a
second and wraps after 3 days, 21 hours and 21 minutes. CIA-B counts 15 625
times a second and wraps after 17 minutes and 54 seconds. After a wrap each
counts on from 0.

![The latch, the stop and the restart](images/hardware-tod-latch.svg)

Reading and writing work in a set order:

- **The latch.** A read of TODHI takes the whole 24-bit value. Until TODLO
  is read, TODHI, TODMID and TODLO all report that value, while the counter
  runs on. The read of TODLO releases the latch, and later reads are live
  again. A read of TODMID or TODLO without a read of TODHI first is live.
- **Stop.** A write of TODHI replaces the high byte and stops the counter
  at the value it then has.
- **While stopped.** A write of TODMID replaces the middle byte, and the
  counter stays stopped.
- **Restart.** A write of TODLO replaces the low byte and starts the
  counter again from the resulting value.
- **While running.** A write of TODMID or TODLO replaces that byte, and the
  counter goes on from the new value without stopping.
- **The alarm.** While bit 7 of CRB is set, the three time of day writes go
  to the alarm instead and the counter is left alone. The alarm is kept but
  never compared, so it raises nothing.

### Port A

PRA reads its input bits as high, the idle level of inputs nothing drives:
bits 2 to 7 on CIA-A and bits 0 to 5 on CIA-B. The other bits, 0 and 1 on
CIA-A and 6 and 7 on CIA-B, read back what was last written; nothing acts
on them. Which bits are inputs is fixed by the board, not by DDRA.

### The interrupt mask

A write to ICR with bit 7 set sets the mask bits given in bits 0 to 4; with
bit 7 clear it clears them. The mask is kept, but nothing reads it: no CIA
event is ever pending, and ICR reads as 0.

## The Paula mixer

![The Paula mixer](images/hardware-paula.svg)

Sound does not go through the Paula registers. audio.device
(`common/libs/audio_device.cpp`) plays through a four-voice mixer,
`PaulaMixer` in `common/hardware/paula_mixer.hpp`, one voice for each of its
channels.

- **Buffers.** A `CMD_WRITE` becomes a buffer: `ioa_Data`, `ioa_Length`,
  `ioa_Period`, `ioa_Volume` and `ioa_Cycles`, where 0 cycles plays it
  forever. A voice holds the buffer it plays and one queued buffer, which
  follows without a gap. A buffer shorter than 2 bytes is refused, and an
  odd length loses its last byte.
- **Period and volume.** A write with `ADIOF_PERVOL` loads its period and
  volume when it starts; one without keeps the voice's. `ADCMD_PERVOL`
  changes them at once, or at the end of the cycle with `ADIOF_SYNCCYCLE`.
  The period is at least 124 and the volume at most 64.
- **Rate.** A voice moves 3 579 545 / (period × 48 000) bytes of its buffer
  for each output frame, kept as a 16.16 fixed-point step. Each frame takes
  the byte the voice is on; there is no interpolation. What is left over at
  the end of a buffer carries into the next one, so repeats and queued
  buffers join without a click.
- **Mixing.** Each sample is multiplied by its volume. Voices 0 and 3 add up
  on the left, 1 and 2 on the right. Each sum is doubled and clamped to 16
  bits.
- **Events.** A buffer that starts, ends a cycle or finishes gives an
  event, and audio.device turns the events into replies to the waiting
  requests. `CMD_STOP` pauses voices, `CMD_START` resumes them, and
  `ADCMD_FINISH` ends a buffer at once or at the end of its cycle.

The output is 48 000 stereo frames a second, rendered 32 frames at a time
as the HD Audio controller asks for them. Without a sound card audio.device
still renders in real time and drops the frames, so programs that wait for
a sound to end go on. The sample bytes are read from guest memory as they
play.

## Processor exceptions and tc_TrapCode

![A processor exception, delivered](images/hardware-trap-frame.svg)

Programs that probe the processor, as SysInfo does, install a trap handler
in their task's `tc_TrapCode` and run an instruction that may fault. Hombre
calls the handler as exec does on a 68000.

These exceptions go to the handler:

| Vector | Cause | pc stacked |
|---|---|---|
| 4 | `ILLEGAL` and opcodes the 68000 does not have | the instruction |
| 5 | Division by zero | the next instruction |
| 6 | `CHK` out of bounds | the next instruction |
| 7 | `TRAPV` with V set | the next instruction |
| 8 | A privileged instruction in user mode, `RTE` included | the instruction |
| 11 | A line F opcode | the instruction |
| 32 to 47 | `TRAP #0` to `TRAP #15` | the next instruction |

Bus errors and address errors never go to the handler: they stop the
program. Line A opcodes are how 68000 code calls Hombre's libraries, so
they do not reach it either.

When one of these exceptions happens, exec:

1. Checks that the task has a handler of its own, that A7 is even, and that
   10 bytes below A7 are guest memory. When A7 lies inside the task's stack,
   the 10 bytes must lie inside it too, so a handler that faults again stops
   at the bottom of the stack instead of running down through memory.
2. Saves A7 in USP when the task was in user mode.
3. Pushes the frame: the pc as a long, then SR as a word, then the vector
   number as a long, which ends up at the new A7.
4. Sets the S bit, clears the T bit, leaves the interrupt mask as it was,
   and continues at `tc_TrapCode`.

A7 is not banked: there is no separate supervisor stack, and the frame lies
on the task's own stack. The handler takes the vector number off with
`ADDQ.L #4,SP` and returns with `RTE`. `RTE` pops SR and then the pc, adds
6 to A7, and keeps the SR bits a 68000 has (`$A71F`). In user mode it is a
privilege violation.

A task added without a handler of its own is given exec's in `tc_TrapCode`,
which ExecBase also holds in `TaskTrapCode`. A program's handler can pass an exception on
by jumping there with the frame as it found it. exec's handler stops the
program the way the exception would have without a handler. A task whose
`tc_TrapCode` is still exec's, or is 0, gets no frame: it is stopped at
once.

## What reads as zero

- Every address from `$C00000` to `$DFEFFF` and from `$E00000` to
  `$FFFFFF`.
- Every custom chip register not in the table above, including the write
  registers.
- A CIA byte that reaches neither chip.
- A CIA's ICR.

Writes to all of these are ignored, except that the CIA registers outside
port A, the time of day counter and ICR keep what is written.

## What is not modelled yet

- **CIA timers.** Timer A and B read back what was written and do not
  count. CRA and CRB start nothing.
- **Interrupts.** Neither the custom chips nor the CIAs raise any. INTENA,
  INTREQ and the CIA interrupt masks keep their bits and nothing else; no
  INTREQ bit or ICR bit is ever set by the hardware, and the alarm is never
  compared.
- **DMA.** No bitplanes, copper, blitter, sprites, disk or audio DMA.
  DMACON keeps its bits. The registers that would drive them, from the
  blitter's to the colour registers and the Paula audio registers, read 0
  and ignore writes. The screen is drawn by graphics.library and Intuition,
  not from chip registers.
- **Serial port, pot ports and keyboard.** SERDATR and POTGOR report idle
  inputs. Nothing is sent or received through SERDAT or CIA-A's SDR.
- **The clock chip.** The battery-backed clock at `$DC0000` reads 0, so
  programs find none.
- **Gary, Ramsey and other board logic.** Their registers read 0.
- **Autoconfig and ROM.** Nothing answers in the expansion space at
  `$E80000`, so there are no boards to find, and there is no Kickstart ROM
  at `$F80000`.
- **Instruction fetches and native code.** Only data accesses of translated
  68000 code reach the model. Code run from the range, and Hombre's
  libraries given a pointer into it, see the guest memory under the range.
  So do audio.device's sample reads.
- **Read-modify-write.** `TAS`, `BCHG`, `BCLR` and `BSET` on a hardware
  address are a read and a separate write.
- **Frames.** Every frame is a long PAL frame of 313 lines. There is no
  interlace, NTSC timing or short frame, and the beam is not tied to what
  the PC's display shows.
- **One state for all programs.** The model is set up once at boot and not
  reset when a program ends.

## Limits

- The horizontal position moves in steps of 3 or 4 colour clocks, as the
  clock counts whole microseconds.
- The mixer counts periods against a clock of 3 579 545 Hz, while the
  chipset answers as PAL. A sound whose period was worked out for a PAL
  Amiga plays about 0.9 % higher than it would there.
- The default screen modes are named after the NTSC monitor, so a program
  that prints such a name says NTSC although VPOSR and ExecBase say PAL.

## In the source

| File | What is there |
|---|---|
| `common/hardware/address_map.hpp` | The hardware range. |
| `common/hardware/chipset.hpp` | The PAL ECS timing and identities, and the beam position. |
| `common/hardware/custom_chips.cpp` | The custom chip registers. |
| `common/hardware/cia.cpp` | One 8520: time of day, port A, the interrupt mask. |
| `common/hardware/amiga_hardware.cpp` | The address decoding and the split into words and bytes. |
| `common/hardware/paula_mixer.hpp` | The four-voice mixer. |
| `common/hardware/relaxed.hpp` | The relaxed atomic values the registers are kept in. |
| `common/m68k_jit.cpp` | The access routines and the hook, the exception exits and `RTE`. |
| `common/libs/exec.cpp` | The chip memory regions and the delivery to `tc_TrapCode`. |
| `kernel/m68k_run.cpp` | Connects the model to the translator and the clock. |

The tests are `tests/test_chipset.cpp`, `tests/test_custom_chips.cpp`,
`tests/test_cia.cpp`, `tests/test_amiga_hardware.cpp` and
`tests/test_paula_mixer.cpp`, with the exception delivery in
`tests/test_exec.cpp`.
