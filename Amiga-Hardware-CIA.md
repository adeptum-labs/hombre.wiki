# The CIAs

Two 8520 CIAs carry the Amiga's odds and ends: the time of day counters
that count frames and lines, the timers that count E clocks, the mouse and
joystick buttons, the floppy lines and the keyboard. On Hombre both are
the same model, `common/hardware/cia.cpp`, which the board wires up with
its own rate and inputs.

| | CIA-A | CIA-B |
|---|---|---|
| Base address | `$BFE001`, odd bytes | `$BFD000`, even bytes |
| Time of day counts | once a frame | once a line |
| Time of day wraps after, PAL | 3 days, 21 hours and 21 minutes | 17 minutes and 54 seconds |
| Time of day wraps after, NTSC | 3 days, 5 hours and 54 minutes | 17 minutes and 46 seconds |
| Port A inputs pulled high | bits 2 to 7 | bits 0 to 5 |
| Port A bits that read back | bits 0 and 1 | bits 6 and 7 |
| Interrupt | level 2, PORTS | level 6, EXTER |

## Address decoding

![Decoding a CIA address](images/hardware-cia-decode.svg)

Any address from `$A00000` to `$BFFFFF` reaches the CIAs:

- Bits 8 to 11 are the register number, 0 to 15, so the registers lie
  `$100` apart.
- An odd address with bit 12 clear reaches CIA-A.
- An even address with bit 13 clear reaches CIA-B.
- Every other bit is ignored.

A byte that reaches neither chip, such as `$BFF000` or `$BFD001`, reads as
0 and its write is lost. A word at an address with both bits 12 and 13
clear, such as `$BFC100`, reaches both chips: its high byte is CIA-B's
register and its low byte CIA-A's.

## The registers

Register n is at `$BFEn01` on CIA-A and `$BFDn00` on CIA-B. "Kept" means
that the register reads back what was written and does nothing else.

- **0, PRA:** [port A](#port-a). The input bits read high, the others are
  kept.
- **1, PRB:** kept. On CIA-B it also drives the
  [floppy drives](Amiga-Hardware-Custom-Chips#disk-dma).
- **2, DDRA** and **3, DDRB:** kept. DDRA does not change which bits of
  PRA are inputs.
- **4 to 7, TALO to TBHI:** [the timers](#the-timers). A write sets the
  latch, a read gives the count.
- **8 to 10, TODLO, TODMID, TODHI:** the
  [time of day](#the-time-of-day-counter), 24 bits.
- **11:** kept.
- **12, SDR:** kept. On CIA-A, a program that has taken the machine reads
  [the keyboard](#the-keyboard) here.
- **13, ICR:** a read gives and clears the
  [sources that happened](#the-interrupt-mask); a write sets or clears
  mask bits.
- **14, CRA** and **15, CRB:** the timers' start, one-shot and load bits;
  the others are kept. Bit 7 of CRB sends time of day writes to the alarm.

Every register starts at 0 at boot, except CIA-B's PRB and DDRB, which
start at `$FF` as Kickstart leaves them: every drive deselected and the
step line high, so a loader's first step counts.

## The time of day counter

![The time of day counters](images/hardware-tod-rates.svg)

The counter is 24 bits wide and, like the beam, worked out when it is
read: the frames (CIA-A) or lines (CIA-B) the video timing has counted
since boot, plus an offset a write sets. A change of standard changes the
rate, never the count. After a wrap each counter counts on from 0.

![The latch, the stop and the restart](images/hardware-tod-latch.svg)

Reading and writing work in a set order:

- **Read TODHI:** the latch. It takes the whole 24-bit value. Until TODLO
  is read, all three registers report that value, while the counter runs
  on. A read of TODMID or TODLO without a read of TODHI first is live.
- **Write TODHI:** stop. It replaces the high byte and stops the counter.
- **Write TODMID:** replaces the middle byte; a stopped counter stays
  stopped.
- **Write TODLO:** restart. It replaces the low byte and starts a stopped
  counter again from the resulting value.
- **With bit 7 of CRB set,** a write goes to the alarm instead and the
  counter is left alone. The alarm is kept but never compared, so it
  raises nothing.

## The timers

Timers A and B count E clocks down from their latch, worked out from the E
clock count when read rather than ticked. A one-shot timer stops at its
underflow; a continuous one reloads its latch. Writing the high byte loads
the latch into a stopped timer and also starts a one-shot one, running or
not; CRA's or CRB's load bit loads the latch at once. Each underflow sets
the timer's bit in ICR. Timer B counting timer A's underflows or the CNT
pin is not modelled.

## Port A

PRA reads its input bits as high, the idle level of inputs nothing drives.
The board fixes which bits are inputs, not DDRA.

CIA-A's bit 6 is low while the left mouse button is held. Core 0's tick
sets it from the newest mouse report, USB or PS/2, so a program that polls
`$BFE001` under `Forbid()` sees the click and its release, however long
the `Forbid()` lasts. For a program that has taken the machine, bit 7 is
the joystick's fire button, Right Ctrl or Space, unless the
[keyboard joystick](System-Monitor#hardware) is off. CIA-A's bits 2 to 5 give
a program the floppy lines. CIA-A's bit 1, the power light's,
switches one of [Paula's output filters](Amiga-Hardware-Paula#filters).

A processor access to a CIA waits for the E clock, about 1.4 µs a cycle,
so a loop that gives up after so many reads of a port waits as long as it
does on an Amiga, however fast the processor is. CIA-B's `FLG` bit rises
once for each turn of the disk in the selected drive, while its motor runs
and a disk is in: a track loader waits for it. That is five times a second
at the Normal [floppy speed](Amiga-Hardware-Custom-Chips#floppy-speed)
and 30 times at Turbo.

## The keyboard

A [program that has taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over)
reads the keyboard as an Amiga's keyboard sends it: each key as a raw key
code, rotated left one bit and inverted, in CIA-A's SDR, with ICR bit 3
set until the byte is read. A change of CRA's serial mode bit, the
handshake, takes the next byte from a queue of 64. Other programs get
their keys from input.device; their SDR is only kept.

Once a program reads the joystick, the cursor keys, Space and Right Ctrl
send no key codes, as an Amiga's joystick sends none, unless the
[keyboard joystick](System-Monitor#hardware) is off.

## The interrupt mask

A write to ICR with bit 7 set sets the mask bits given in bits 0 to 4;
with bit 7 clear it clears them. A read of ICR gives the sources that
happened, enabled or not, with bit 7 set when an enabled one is among
them, and clears them; a keyboard byte not read yet still shows.

An enabled source that happened is the chip's interrupt request: CIA-A's
shows as PORTS and CIA-B's as EXTER in INTREQR. CIA-B's request reaches a
program as a level 6 interrupt, and CIA-A's as level 2; see
[hardware interrupts](Amiga-Hardware-Interrupts#hardware-interrupts).

Next: [the Paula mixer](Amiga-Hardware-Paula).
