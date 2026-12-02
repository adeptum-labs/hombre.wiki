# The copper

How [the Amiga hardware](Amiga-Hardware) runs a program's copper list and
shows the chip set's display.

![The copper and the chip set's display](images/hardware-copper.svg)

A program that takes the display over, as a demo does, points COP1LC at a
copper list of its own in chip memory and turns copper DMA on. While DMAEN
and COPEN are set and COP1LC is neither 0 nor the system's list, Hombre
shows the chip set's display in place of the Intuition screen.

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, is such a program: it shows
copper bars on an NTSC display and gives the display back when the left
mouse button is pressed. `make check-copper` runs it on one and four
processors.

- **Once a frame.** The boot processor's 1 kHz tick runs the whole list
  once a frame, at the first tick past line 20, after a program that waits
  for the vertical blank has changed its list. The tick comes under
  `Forbid()` too.
- **From COP1LC.** Every frame starts at COP1LC, as the chip restarts there.
  The copper's own writes to COPJMP1 and COPJMP2 jump; the processor's do
  nothing that lasts, as they only move the copper within one frame.
- **The beam.** Each instruction moves the beam on by 4 colour clocks, a
  WAIT to its place, compared as the chip does: the low 8 bits of the line,
  bit 7 always, the masks of the others.
- **The end.** `$FFFF,$FFFE` ends the list, and a list that loops ends with
  the frame or after 16 384 instructions.
- **Registers.** The copper's MOVEs write the registers the processor
  writes, so the colour a frame ends with starts the next. Below `$080` a
  MOVE needs CDANG, as on an ECS Agnus.
- **A stop for the frame.** A MOVE below `$080` without CDANG stops the
  copper for the frame, as does a fetch outside chip memory or from the
  hardware's addresses.
- **What shows.** The 200 NTSC or 256 PAL lines from line `$2C`, 320 low
  resolution pixels wide from position `$81`, scaled to the framebuffer:
  the background colour, COLOR00, as the beam meets it, and the bitplanes
  over it. Only the lines that changed since the last frame are drawn.
  The pointer is hidden.
- **Bitplanes.** With DMAEN and BPLEN set, each line inside the display
  window fetches BPLCON0's 1 to 6 low resolution planes from DDFSTRT to
  DDFSTOP, a word a plane every 8 colour clocks; the first pixel lands on
  position 2 × DDFSTRT + 17, so `$38` lines up with DIWSTRT's `$81`. Each
  plane pointer then moves on by the words fetched and its modulo, BPL1MOD
  for the odd planes and BPL2MOD for the even ones, so a list loads them
  every frame, as on the chips. A line shows the colours set when its
  fetch starts; COLOR00 changes within a line show around the planes.
  High resolution lines fetch but show only the background. Hold and
  modify, extra half bright, dual playfield, BPLCON1's scroll and sprites
  are not shown.
- **PAL or NTSC.** While the program has the display, BEAMCON0's PAL bit
  picks the standard of the beam, so a program that sets it on an NTSC
  machine gets 50 frames a second and 256 lines. The system keeps the bit
  at its own standard, so a program that leaves BEAMCON0 alone keeps that.
  Exec and graphics.library are not told. The system's standard comes
  back with the display.
- **Back to the screen.** When the program points COP1LC back at
  `gb_copinit` or turns copper DMA off, the front screen is drawn whole
  again. A program that ends without doing so, or is ended from the system
  monitor, gets COP1LC pointed back.

## See also

- [The custom chip registers](Amiga-Hardware-Custom-Chips) for the
  registers the copper reads and writes.
- [Video standard and beam](Amiga-Hardware-Video) for the beam the copper
  waits on.
- [The custom chip registers](Amiga-Hardware-Custom-Chips) for the
  display registers the bitplanes are fetched by.
