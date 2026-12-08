# The CIAs and the floppy drives

Two 8520 CIAs carry the Amiga's odds and ends: the time of day counters
that count frames and lines, the timers that count E clocks, the mouse and
joystick buttons, the keyboard and the floppy lines. On Hombre both are
the same model, `common/hardware/cia.cpp`, wired up with its own rate and
inputs.

- **CIA-A** is at `$BFE001`, on odd addresses. Its time of day counter
  counts frames, and its interrupt is level 2 (PORTS).
- **CIA-B** is at `$BFD000`, on even addresses. Its time of day counter
  counts lines, and its interrupt is level 6 (EXTER).

## Addresses

![Decoding a CIA address](images/hardware-cia-decode.svg)

Any address from `$A00000` to `$BFFFFF` reaches the CIAs. Bits 8 to 11 are
the register number. An odd address with bit 12 clear reaches CIA-A, an
even address with bit 13 clear reaches CIA-B, and every other bit is
ignored. A byte that reaches neither chip reads 0. A word with both bits
clear, such as `$BFC100`, reaches both chips.

## The registers

- **PRA** is [port A](#port-a-buttons-and-the-keyboard). **PRB** on CIA-B
  drives the [floppy drives](#the-floppy-drives).
- **DDRA, DDRB** and register 11 only keep what is written. DDRA does not
  change which bits of PRA are inputs.
- **TALO to TBHI** are the timers, **TODLO to TODHI** the time of day.
- **SDR** on CIA-A holds the keyboard's byte.
- **ICR** gives and clears the interrupt sources that happened; a write
  sets or clears mask bits.
- **CRA, CRB** hold the timers' start, one-shot and load bits.

Every register starts at 0 at boot, except CIA-B's PRB and DDRB, which
start at `$FF` as Kickstart leaves them: every drive deselected.

## The time of day counter

![The time of day counters](images/hardware-tod-rates.svg)

The counter is 24 bits wide and, like the beam, worked out when it is
read: the frames (CIA-A) or lines (CIA-B) counted since boot, plus an
offset a write sets. A change of video standard changes the rate, never
the count.

![The latch, the stop and the restart](images/hardware-tod-latch.svg)

Reading and writing work as on the chip. A read of TODHI latches the whole
value until TODLO is read. A write of TODHI stops the counter, and a write
of TODLO starts it again. With bit 7 of CRB set, writes go to the alarm
instead, which is kept but never compared.

## The timers

Timers A and B count E clocks down from their latch, worked out from the E
clock count when read. A one-shot timer stops at its underflow; a
continuous one reloads its latch. Each underflow sets the timer's bit in
ICR. Timer B counting timer A's underflows or the CNT pin is not modelled.

## Port A, buttons and the keyboard

PRA reads its input bits as high, the idle level of inputs nothing drives.

- **The left mouse button** is CIA-A's bit 6, low while held. Core 0's
  tick sets it from the newest mouse report, so a program that polls
  `$BFE001` under `Forbid` sees the click and its release.
- **The fire button** is bit 7, Right Ctrl or Space, for a
  [program that has taken the machine](Compatibility-and-Status#programs-that-drive-the-chips).
- **The keyboard** reaches such a program as an Amiga's keyboard sends it:
  each key as a raw key code, rotated left one bit and inverted, in
  CIA-A's SDR, with ICR bit 3 set until the byte is read. The handshake on
  CRA takes the next byte from a queue. Other programs get their keys from
  input.device.

## Interrupts

A write to ICR with bit 7 set sets the mask bits given; with bit 7 clear
it clears them. A read gives the sources that happened, enabled or not,
with bit 7 set when an enabled one is among them, and clears them.

An enabled source that happened is the chip's interrupt request. CIA-A's
shows as PORTS and CIA-B's as EXTER in INTREQR, and reaches a program as a
level 2 or level 6
[interrupt](Amiga-Hardware-Exceptions#hardware-interrupts).

## The floppy drives

A program that starts from a disk's
[boot block](Compatibility-and-Status#disks-with-their-own-boot-block)
has the four floppy drives to itself, as a game's own loader expects.

- CIA-B port B selects a drive, starts its motor, picks the side and steps
  the head. CIA-A port A gives the track 0, ready, write protect and disk
  change lines. A motor is ready at once.
- A track is made from the ADF image in the AmigaDOS MFM format.
- DSKPT, DSKLEN, DSKSYNC and ADKCON's WORDSYNC read it into chip memory,
  with DMAEN and DSKEN set. As on the Amiga, the second write of DSKLEN
  starts the read.
- The DSKBLK interrupt is requested after about the time the drive takes,
  and DSKSYN marks the sync word.
- The disks are read-only.

Next: [sound](Amiga-Hardware-Paula).
