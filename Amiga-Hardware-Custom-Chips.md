# The custom chip registers

The custom chip registers of [the Amiga hardware](Amiga-Hardware), each
with what it does today.

The addresses are those of the registers in the first `$200` bytes from
`$DFF000`. A read register that is written, and a write register that is
read, behave like an unknown register: the read is 0, the write is ignored.

| Address | Register | Direction | Behaviour |
|---|---|---|---|
| `$DFF002` | DMACONR | read | The bits DMACON set, bits 0 to 10. |
| `$DFF004` | VPOSR | read | `$8000` (long frame), the Agnus identity in bits 8 to 14, and bit 8 of the line in bit 0. A PAL machine reads `$A000` on lines 0 to 255 and `$A001` on lines 256 to 312; an NTSC one `$B000` and `$B001` up to line 262. |
| `$DFF006` | VHPOSR | read | Bits 0 to 7 of the line in the high byte, the horizontal position in the low byte. |
| `$DFF010` | ADKCONR | read | The bits ADKCON set, bits 0 to 14. |
| `$DFF016` | POTGOR | read | Always `$FF00`: inputs nothing drives. |
| `$DFF018` | SERDATR | read | Always `$3800`: an idle serial port. |
| `$DFF01C` | INTENAR | read | The bits INTENA set, bits 0 to 14. |
| `$DFF01E` | INTREQR | read | The bits INTREQ set, bits 0 to 14. |
| `$DFF07C` | DENISEID | read | Always `$00FC`. |
| `$DFF02E` | COPCON | write | Kept; bit 1, CDANG, lets the copper write the registers below `$080`. |
| `$DFF080` to `$DFF086` | COP1LC, COP2LC | write | Kept, a high and a low word each. |
| `$DFF088`, `$DFF08A` | COPJMP1, COPJMP2 | strobe | A jump when the copper writes them; see [the copper](Amiga-Hardware-Copper). |
| `$DFF08E`, `$DFF090` | DIWSTRT, DIWSTOP | write | Kept. |
| `$DFF096` | DMACON | write | Bit 15 set: bits 0 to 10 of the value are set. Bit 15 clear: they are cleared. |
| `$DFF09A` | INTENA | write | The same, for bits 0 to 14. |
| `$DFF09C` | INTREQ | write | The same, for bits 0 to 14. |
| `$DFF09E` | ADKCON | write | The same, for bits 0 to 14. |
| `$DFF100` | BPLCON0 | write | Kept. |
| `$DFF180` to `$DFF1BE` | COLOR00 to COLOR31 | write | Kept, 12 bits each. |

All other registers read as 0 and ignore writes. The write registers read
as 0 too, as on the chips.

The four control registers only keep their bits. A set followed by a clear
reads back as it was, which is what programs that save and restore them
need. Of the DMA bits only DMAEN and COPEN act, on the
[copper](Amiga-Hardware-Copper); setting an interrupt bit raises no interrupt, and
the hardware never sets an INTREQ bit itself.

The model starts with every register at 0 when Hombre boots. graphics.library
then points COP1LC at its own copper list, `gb_copinit`, and sets DMAEN,
BPLEN, COPEN, BLTEN and SPREN, as on an Amiga at the Workbench. The
registers are not reset between programs: bits one program leaves set in
DMACON are still set for the next.

## See also

- [Address map and accesses](Amiga-Hardware-Address-Map#the-path-of-an-access) for how an
  access is cut into words.
- [The copper](Amiga-Hardware-Copper) for what COP1LC, COPCON and the colours drive.
- [The Amiga hardware](Amiga-Hardware) for the parts, what is not
  modelled yet and the source files.
