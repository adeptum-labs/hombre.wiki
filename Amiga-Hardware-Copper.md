# The copper

How [the Amiga hardware](Amiga-Hardware) runs a program's copper list and
shows the chip set's display.

![The copper and the chip set's display](images/hardware-copper.svg)

A program that takes the display over, as a demo does, points COP1LC or
COP2LC at a copper list of its own in chip memory and turns copper DMA on.
The system's list, `gb_copinit`, is a COPJMP2 to the view's list, which
COP2LC points at, as on Kickstart 2.0 and later, so a program that only
loads COP2LC takes the display too. While DMAEN and COPEN are set and
COP1LC is not the system's list, or COP2LC is set and not the view's,
Hombre shows the chip set's display in place of the Intuition screen.

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, is such a program: it shows
copper bars on an NTSC display and gives the display back when the left
mouse button is pressed. `make check-copper` runs it on one and four
processors.

- **With the beam.** The boot processor's 1 kHz tick runs the list on up
  to the line the beam is on, so each instruction reads the list when the
  chip would, and a program that changes its list at line 20 changes the
  lines after it. A finished frame is drawn while the next one runs, a
  bounded number of host pixels a tick. A frame that comes before the
  drawing got to its last row is drawn from the row it stopped at, so on
  a large framebuffer every row is drawn in turn. The tick comes under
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
- **Blits.** With CDANG the copper can write the
  [blitter's](Amiga-Hardware-Blitter) registers. Its write of BLTSIZE
  starts a blit that runs on at most 4 096 words a tick, so a list that
  starts many blits keeps the tick short. The copper waits for that blit
  before a MOVE to a blitter register and at a WAIT or SKIP with BFD
  clear, as on the chips, and goes on with the beam where it is.
- **A stop for the frame.** A MOVE below `$080` without CDANG stops the
  copper for the frame, as does a fetch outside chip memory or from the
  hardware's addresses.
- **What shows.** The 200 NTSC or 256 PAL lines from line `$2C`, 320 low
  resolution pixels wide from position `$81`. A frame with planes outside
  that window shows the overscan one instead until the program gives the
  display back: PAL lines `$1A` to `$137` or NTSC `$15` to `$105`, 384
  pixels from position `$58`. The window is fitted to the framebuffer with
  its pixels square, black beside it:
  the background colour, COLOR00, as the beam meets it, and the bitplanes
  over it. Only the lines that changed since the last frame are drawn.
  The pointer is hidden.
- **Bitplanes.** With DMAEN and BPLEN set, each line inside the display
  window fetches BPLCON0's 1 to 6 low resolution planes, or 1 to 4 high
  resolution ones, from DDFSTRT to DDFSTOP, up to 50 words a plane; the
  first low resolution pixel lands on position 2 × DDFSTRT + 17, so `$38`
  lines up with DIWSTRT's `$81`, a high resolution one 4 pixels earlier.
  BPLCON1 delays the odd and the even planes, each line by the value it
  has when the line's fetch starts. Each
  plane pointer then moves on by the words fetched and its modulo, BPL1MOD
  for the odd planes and BPL2MOD for the even ones, so a list loads them
  every frame, as on the chips. A line shows the colours set when its
  fetch starts; COLOR00 changes within a line show around the planes.
  Super high resolution, hold and modify, extra half bright, dual
  playfield and sprites are not shown.
- **PAL or NTSC.** While the program has the display, BEAMCON0's PAL bit
  picks the standard of the beam, so a program that sets it on an NTSC
  machine gets 50 frames a second and 256 lines. The system keeps the bit
  at its own standard, and a bit still as the system last wrote it follows
  the system's standard, so a program that leaves BEAMCON0 alone keeps
  that even when the standard changed as it took the display.
  Exec and graphics.library are not told. The system's standard comes
  back with the display.
- **Back to the screen.** When the program points COP1LC back at
  `gb_copinit` and COP2LC at the view's list, or turns copper DMA off, the
  front screen is drawn whole again. GfxBase's `gb_LOFlist` holds the
  view's list, so a program that writes it to COP2LC gives the display
  back, as on an Amiga. `LoadView` points COP2LC at the view's list too,
  as it does on an Amiga, so a program that restores the display with
  `LoadView` and COP1LC and runs on gives it back. A program that ends
  without doing so, or is ended from the system monitor, gets both
  pointed back.

## See also

- [The custom chip registers](Amiga-Hardware-Custom-Chips) for the
  registers the copper reads and writes, and the display registers the
  bitplanes are fetched by.
- [Video standard and beam](Amiga-Hardware-Video) for the beam the copper
  waits on.
- [The blitter](Amiga-Hardware-Blitter) for the blits a copper list
  starts.
