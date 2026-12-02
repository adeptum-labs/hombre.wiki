# The copper

How [the Amiga hardware](Amiga-Hardware) runs a program's copper list and
shows the chip set's display.

![The copper and the chip set's display](images/hardware-copper.svg)

A program that takes the display over, as a demo does, points COP1LC at a
copper list of its own in chip memory and turns copper DMA on. While DMAEN
and COPEN are set and COP1LC is neither 0 nor the system's list, Hombre
shows the chip set's display in place of the Intuition screen.

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, takes the display over this
way and gives it back on a left click.

- **Once a frame.** The boot processor's 1 kHz tick runs the whole list
  once a frame, at the first tick past line 20, after a program that waits
  for the vertical blank has changed its list. The tick comes under
  `Forbid()` too.
- **From COP1LC.** Every frame starts at COP1LC, as the chip restarts there.
  The copper's own writes to COPJMP1 and COPJMP2 jump; the processor's do
  nothing that lasts, as they only move the copper within one frame.
- **The beam.** Each instruction moves the beam on by 4 colour clocks, a
  WAIT to its place, compared as the chip does: the low 8 bits of the line,
  bit 7 always, the masks of the others. `$FFFF,$FFFE` ends the list, and a
  list that loops ends with the frame or after 16 384 instructions.
- **Registers.** The copper's MOVEs write the registers the processor
  writes, so the colour a frame ends with starts the next. Below `$080` it
  needs CDANG, as on an ECS Agnus; a MOVE without it stops the copper for
  the frame, as does a fetch outside chip memory or from the hardware's
  addresses.
- **What shows.** The background colour, COLOR00, of the 200 NTSC or 256
  PAL lines from line `$2C`, 320 low resolution pixels wide, scaled to the
  framebuffer. Only the lines that changed since the last frame are drawn.
  The pointer is hidden.
- **Back to the screen.** When the program points COP1LC back at
  `gb_copinit` or turns copper DMA off, the front screen is drawn whole
  again. A program that ends without doing so, or is ended from the system
  monitor, gets COP1LC pointed back.

`copperbars` on the test disk is such a program: copper bars on an NTSC
display until the left mouse button is pressed. `make check-copper` runs it
on one and four processors.

## See also

- [The custom chip registers](Amiga-Hardware-Custom-Chips) for the registers the copper
  reads and writes.
- [Video standard and beam](Amiga-Hardware-Video) for the beam the copper waits on.
- [The Amiga hardware](Amiga-Hardware) for the parts, what is not
  modelled yet and the source files.
