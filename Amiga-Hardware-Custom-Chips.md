# The custom chip registers

The custom chip registers of [the Amiga hardware](Amiga-Hardware), each
with what it does today.

The addresses are those of the registers in the first `$200` bytes from
`$DFF000`. "Kept" means that the write is stored for the
[copper](Amiga-Hardware-Copper), the display and the
[blitter](Amiga-Hardware-Blitter) to use.

| Address | Register | Direction | Behaviour |
|---|---|---|---|
| `$DFF002` | DMACONR | read | The bits DMACON set, bits 0 to 10, and bit 13, BZERO, from the [blitter](Amiga-Hardware-Blitter#start-and-finish), and bit 14, BBUSY, while a blit the copper started runs and for the time the chips take over one the processor started. |
| `$DFF004` | VPOSR | read | `$8000` (long frame), the Agnus identity in bits 8 to 14, and bit 8 of the line in bit 0. A PAL machine reads `$A000` on lines 0 to 255 and `$A001` on lines 256 to 312; an NTSC one `$B000` and `$B001` up to line 262. |
| `$DFF006` | VHPOSR | read | Bits 0 to 7 of the line in the high byte, the horizontal position in the low byte. |
| `$DFF010` | ADKCONR | read | The bits ADKCON set, bits 0 to 14. |
| `$DFF016` | POTGOR | read | `$FF00`, with bit 10 clear while the right mouse button is down. |
| `$DFF018` | SERDATR | read | Always `$3800`: an idle serial port. |
| `$DFF01C` | INTENAR | read | The bits INTENA set, bits 0 to 14. |
| `$DFF01E` | INTREQR | read | The bits INTREQ set, bits 0 to 14, bit 5, VERTB, from the start of each frame until INTREQ clears it, bit 6, BLIT, from each blit until INTREQ clears it, bit 3, PORTS, while CIA-A requests, and bit 13, EXTER, while CIA-B does. |
| `$DFF07C` | DENISEID | read | Always `$00FC`. |
| `$DFF02E` | COPCON | write | Kept; bit 1, CDANG, lets the copper write the registers below `$080`. |
| `$DFF040` to `$DFF074` | The BLT registers | write | Kept for the [blitter](Amiga-Hardware-Blitter#the-registers); a write of BLTSIZE, `$DFF058`, starts a blit. |
| `$DFF080` to `$DFF086` | COP1LC, COP2LC | write | Kept, a high and a low word each. |
| `$DFF088`, `$DFF08A` | COPJMP1, COPJMP2 | strobe | A jump when the copper writes them; see [the copper](Amiga-Hardware-Copper). |
| `$DFF08E`, `$DFF090` | DIWSTRT, DIWSTOP | write | Kept. |
| `$DFF0A0` to `$DFF0D8` | AUD0 to AUD3 LC, LEN, PER, VOL | write | Drive [Paula's channels](Amiga-Hardware-Paula#the-registers). |
| `$DFF092`, `$DFF094` | DDFSTRT, DDFSTOP | write | Kept, bits 2 to 7. |
| `$DFF096` | DMACON | write | Bit 15 set: bits 0 to 10 of the value are set. Bit 15 clear: they are cleared. |
| `$DFF09A` | INTENA | write | The same, for bits 0 to 14. |
| `$DFF09C` | INTREQ | write | The same, for bits 0 to 14. |
| `$DFF09E` | ADKCON | write | The same, for bits 0 to 14. |
| `$DFF0E0` to `$DFF0F6` | BPL1PT to BPL6PT | write | Kept, a high and a low word each; the bitplane DMA moves them on. |
| `$DFF100` to `$DFF104` | BPLCON0 to BPLCON2 | write | Kept. |
| `$DFF108`, `$DFF10A` | BPL1MOD, BPL2MOD | write | Kept, even. |
| `$DFF180` to `$DFF1BE` | COLOR00 to COLOR31 | write | Kept, 12 bits each. |
| `$DFF1DC` | BEAMCON0 | write | Kept; bit 5, PAL, picks the standard while a program has the display. |

- **Reads of 0.** All other registers read as 0 and ignore writes. A read
  register that is written, and a write register that is read, behave like
  such an unknown register: the write is ignored, the read is 0, as on the
  chips.
- **The four control registers** only keep their bits. A set followed by a
  clear reads back as it was, which is what programs that save and restore
  them need. Of the DMA bits DMAEN, COPEN, BPLEN and AUD0EN to
  AUD3EN act, on the copper, the bitplanes and Paula's channels; the
  blitter runs without BLTEN. Only EXTER, level 6, and VERTB, level 3,
  are delivered as interrupts, to the program that enabled them (see
  [hardware interrupts](Amiga-Hardware-Exceptions#hardware-interrupts)).
  VERTB, BLIT and the CIAs' PORTS and EXTER are the request bits the
  hardware sets itself, for programs that poll them.
- **At boot** the model starts with every register at 0. graphics.library
  then points COP1LC at its own copper list, `gb_copinit`, and sets DMAEN,
  BPLEN, COPEN, BLTEN and SPREN, as on an Amiga at the Workbench.
- **Between programs** the registers are not reset: bits one program leaves
  set in DMACON are still set for the next. There are three exceptions. A
  program that ends with the
  [interrupts](Amiga-Hardware-Exceptions#hardware-interrupts) gives INTENA
  back as it was before. One that ends with the
  [copper](Amiga-Hardware-Copper) gets COP1LC and COP2LC pointed back at
  the system's lists. One that ends with
  [Paula's channels](Amiga-Hardware-Paula#the-registers) on has their DMA
  bits cleared.

## See also

- [Address map and accesses](Amiga-Hardware-Address-Map#the-path-of-an-access)
  for how an access is cut into words.
- [The copper](Amiga-Hardware-Copper) for what COP1LC, COPCON and the
  colours drive.
- [The blitter](Amiga-Hardware-Blitter) for what the BLT registers do.

## Disk DMA

A program that starts from a disk's
[boot block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block)
has the four floppy drives for itself.

- CIA-B port B selects a drive, starts its motor, picks the side and steps
  the head. CIA-A port A gives the track 0, ready, write protect and disk
  change lines. A motor is ready at once.
- A track is made from the ADF image in the AmigaDOS MFM format.
- DSKPT, DSKLEN, DSKSYNC and ADKCON's WORDSYNC read it into chip memory. As
  on the Amiga, the second write of DSKLEN starts the read.
- DSKBLK is requested after 2 microseconds a word, about the time the drive
  takes. DSKSYN marks the sync word. DSKBYTR says only whether a transfer
  runs.
- The disks are read-only, and a copper write of DSKLEN starts nothing.

