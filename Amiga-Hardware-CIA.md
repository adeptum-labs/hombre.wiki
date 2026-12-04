# The CIAs

Two 8520 CIAs carry the Amiga's odds and ends: the time of day counters
that count frames and lines, the timers that count E clocks, the mouse
and joystick buttons, the floppy lines and the keyboard. On Hombre both are
the same model, `common/hardware/cia.cpp`, which the board wires up with
its own rate and inputs.

| | CIA-A | CIA-B |
|---|---|---|
| Base address | `$BFE001`, odd bytes | `$BFD000`, even bytes |
| Register spacing | `$100` | `$100` |
| Time of day counts | once a frame: 49.92 (PAL) or 59.83 (NTSC) a second | once a line: 15 625 (PAL) or 15 734 (NTSC) a second |
| Time of day wraps after, PAL | 3 days, 21 hours and 21 minutes | 17 minutes and 54 seconds |
| Time of day wraps after, NTSC | 3 days, 5 hours and 54 minutes | 17 minutes and 46 seconds |
| Port A inputs pulled high | bits 2 to 7 | bits 0 to 5 |
| Port A bits that read back what was written | bits 0 and 1 | bits 6 and 7 |

## Address decoding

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

## The registers

Every register starts at 0 at boot, except CIA-B's PRB and DDRB, which
start at `$FF` as Kickstart leaves them: every drive deselected and the
step line high, so a loader's first step counts. "Kept" means that the register reads
back what was written and does nothing else.

| Register | CIA-A | CIA-B | Behaviour |
|---|---|---|---|
| 0, PRA | `$BFE001` | `$BFD000` | [Port A](#port-a). The input bits read high, the others are kept. |
| 1, PRB | `$BFE101` | `$BFD100` | Kept. On CIA-B it also drives the [floppy drives](Amiga-Hardware-Custom-Chips#disk-dma). |
| 2, DDRA | `$BFE201` | `$BFD200` | Kept. Does not change which bits of PRA are inputs. |
| 3, DDRB | `$BFE301` | `$BFD300` | Kept. |
| 4 to 7, TALO to TBHI | `$BFE401`–`$BFE701` | `$BFD400`–`$BFD700` | [The timers](#the-timers): a write sets the latch, a read the count. |
| 8, TODLO | `$BFE801` | `$BFD800` | [Time of day](#the-time-of-day-counter), bits 0 to 7. |
| 9, TODMID | `$BFE901` | `$BFD900` | Time of day, bits 8 to 15. |
| 10, TODHI | `$BFEA01` | `$BFDA00` | Time of day, bits 16 to 23. |
| 11 | `$BFEB01` | `$BFDB00` | Kept. |
| 12, SDR | `$BFEC01` | `$BFDC00` | Kept. On CIA-A, a program that has taken the machine reads [the keyboard](#the-keyboard) here. |
| 13, ICR | `$BFED01` | `$BFDD00` | A read gives and clears the [sources that happened](#the-interrupt-mask); a write sets or clears mask bits. |
| 14, CRA | `$BFEE01` | `$BFDE00` | Timer A's start, one-shot and load bits; the others are kept. |
| 15, CRB | `$BFEF01` | `$BFDF00` | The same for timer B. Bit 7 sends time of day writes to the alarm. |

## The time of day counter

![The time of day counters](images/hardware-tod-rates.svg)

The counter is 24 bits wide and, like the beam, worked out when it is
read: the frames (CIA-A) or lines (CIA-B) the video timing has counted
since boot, plus an offset a write sets. A change of standard changes the
rate, never the count. After a wrap each counter counts on from 0.

![The latch, the stop and the restart](images/hardware-tod-latch.svg)

Reading and writing work in a set order:

| Access | While | What happens |
|---|---|---|
| Read TODHI | | **The latch.** Takes the whole 24-bit value. Until TODLO is read, TODHI, TODMID and TODLO all report that value, while the counter runs on. |
| Read TODLO | latched | Releases the latch; later reads are live again. |
| Read TODMID or TODLO | not latched | Live: a read without a read of TODHI first is not latched. |
| Write TODHI | | **Stop.** Replaces the high byte and stops the counter at the value it then has. |
| Write TODMID | stopped | Replaces the middle byte; the counter stays stopped. |
| Write TODLO | stopped | **Restart.** Replaces the low byte and starts the counter again from the resulting value. |
| Write TODMID or TODLO | running | Replaces that byte; the counter goes on from the new value without stopping. |
| Write any of the three | bit 7 of CRB set | **The alarm.** The write goes to the alarm instead and the counter is left alone. The alarm is kept but never compared, so it raises nothing. |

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
The board fixes which bits are inputs, as the table at the top shows, not
DDRA. Nothing acts on the bits that read back what was last written.

CIA-A's bit 6 is low while the left mouse button is held. The boot
processor's tick sets it from the newest mouse report, USB or PS/2, so a
program that polls `$BFE001` under `Forbid()` sees the click and its
release, however long the `Forbid()` lasts. For a program that has
taken the machine, bit 7 is the joystick's fire button, Right Ctrl or
Space. CIA-A's bits 2 to 5 give a boot block program the floppy lines.

## The keyboard

A [program that has taken the machine](Compatibility-and-Status-Programs#programs-that-take-the-machine-over)
reads the keyboard as an Amiga's keyboard sends it: each key as a raw key
code, rotated left one bit and inverted, in CIA-A's SDR, with ICR bit 3
set until the byte is read. A change of CRA's serial mode bit, the
handshake, takes the next byte from a queue of 64. Other programs get
their keys from input.device; their SDR is only kept.

## The interrupt mask

A write to ICR with bit 7 set sets the mask bits given in bits 0 to 4;
with bit 7 clear it clears them. A read of ICR gives the sources that
happened, enabled or not, with bit 7 set when an enabled one is among
them, and clears them; a keyboard byte not read yet still shows.

An enabled source that happened is the chip's interrupt request: CIA-A's
shows as PORTS and CIA-B's as EXTER in INTREQR. Each chip works its
accesses out under a lock of its own, held with interrupts off so that a
timer interrupt never finds it taken on its own processor, and leaves
behind the E clock count at which it requests, so an interrupt is checked
without the lock.

CIA-B's request reaches a program as a level 6 interrupt, and CIA-A's as
level 2; see
[hardware interrupts](Amiga-Hardware-Exceptions#hardware-interrupts). The
alarm is never compared.

Next: [the Paula mixer](Amiga-Hardware-Paula).
