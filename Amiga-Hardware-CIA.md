# The CIAs

The two 8520 CIAs of [the Amiga hardware](Amiga-Hardware): their
addresses, registers, time of day counters, port A and interrupt mask.

Each CIA is an 8520 as the board wires it (`common/hardware/cia.cpp`). Both
have the same model; the board gives each its rate and its inputs.

| | CIA-A | CIA-B |
|---|---|---|
| Base address | `$BFE001`, odd bytes | `$BFD000`, even bytes |
| Register spacing | `$100` | `$100` |
| Time of day counts | once a frame: 49.92 (PAL) or 59.83 (NTSC) a second | once a line: 15 625 (PAL) or 15 734 (NTSC) a second |
| Port A inputs pulled high | bits 2 to 7 | bits 0 to 5 |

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

## The time of day counter

![The time of day counters](images/hardware-tod-rates.svg)

The counter is 24 bits wide and, like the beam, is worked out when it is
read: the frames (CIA-A) or lines (CIA-B) the video timing has counted
since boot, plus an offset that a write sets. A change of standard changes
the rate, never the count. On a PAL machine CIA-A wraps after 3 days, 21
hours and 21 minutes and CIA-B after 17 minutes and 54 seconds; on an NTSC
one after 3 days, 5 hours and 54 minutes and after 17 minutes and 46
seconds. After a wrap each counts on from 0.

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

## Port A

PRA reads its input bits as high, the idle level of inputs nothing drives:
bits 2 to 7 on CIA-A and bits 0 to 5 on CIA-B. CIA-A's bit 6 is low while
the left mouse button is held: the boot processor's tick sets it from the
newest mouse report, USB or PS/2, so a program that polls `$BFE001` under
`Forbid()` sees the click. The other bits, 0 and 1 on
CIA-A and 6 and 7 on CIA-B, read back what was last written; nothing acts
on them. Which bits are inputs is fixed by the board, not by DDRA.

## The interrupt mask

A write to ICR with bit 7 set sets the mask bits given in bits 0 to 4; with
bit 7 clear it clears them. The mask is kept, but nothing reads it: no CIA
event is ever pending, and ICR reads as 0.

## See also

- [Video standard and beam](Amiga-Hardware-Video) for the frames and lines the time
  of day counters count.
- [Address map and accesses](Amiga-Hardware-Address-Map) for the CIAs' place in the range.
- [The Amiga hardware](Amiga-Hardware) for the parts, what is not
  modelled yet and the source files.
