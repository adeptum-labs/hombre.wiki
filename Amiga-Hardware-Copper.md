# The copper

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, points the copper at a list
of its own and paints these bars line by line, as Amiga demos do. On
Hombre the list runs with the beam, and the chip set's display replaces
the Intuition screen until the left mouse button gives it back.
`make check-copper` runs it on one and four processors. `spritetest`, also
on the test disk, moves a [sprite](#what-shows) and an attached pair over
such a display, and `make check-sprites` runs it the same way.

![The copper and the chip set's display](images/hardware-copper.svg)

## Taking the display

A program takes the display by pointing COP1LC or COP2LC at a copper list
of its own in chip memory and turning copper DMA on. The system's list,
`gb_copinit`, points the eight sprites at a blank one and ends with a
COPJMP2 to the view's list, which COP2LC points at, as on Kickstart 2.0
and later, so a program that only loads COP2LC takes the display too. While DMAEN and COPEN are set and COP1LC is not the system's
list, or COP2LC is set and not the view's, Hombre shows the chip set's
display in place of the Intuition screen.

## Running the list

- **With the beam.** The boot processor's 1 kHz tick runs the list up to
  the line the beam is on, so each instruction reads the list when the
  chip would, and a program that changes its list at line 20 changes the
  lines after it. The tick comes under `Forbid()` too. A processor that
  starts a blit or reads the beam position first brings the list and the
  bitplane fetches up to the beam.
- **From COP1LC.** Every frame starts at COP1LC, as the chip restarts
  there. The copper's own writes to COPJMP1 and COPJMP2 jump; the
  processor's do nothing that lasts, as they only move the copper within
  one frame.
- **Timing.** Each instruction moves the beam on by 4 colour clocks, a WAIT
  to its place, compared as the chip does: the low 8 bits of the line, bit
  7 always, the masks of the others.
- **The end.** `$FFFF,$FFFE` ends the list; a list that loops ends with the
  frame or after 16 384 instructions.
- **Registers.** The copper's MOVEs write the registers the processor
  writes, so the colour a frame ends with starts the next. Below `$080` a
  MOVE needs CDANG, as on an ECS Agnus.
- **Blits.** With CDANG the copper can write the
  [blitter's](Amiga-Hardware-Blitter) registers. Its write of BLTSIZE
  starts a blit that runs on at most 4 096 words a tick, which keeps the
  tick short. The copper waits for that blit before a MOVE to a blitter
  register and at a WAIT or SKIP with BFD clear, as on the chips, and goes
  on with the beam where it is.
- **A stop for the frame.** A MOVE below `$080` without CDANG stops the
  copper for the frame, as does a fetch outside chip memory or from the
  hardware's addresses.

## What shows

- **The window.** The 200 NTSC or 256 PAL lines from line `$2C`, 320 low
  resolution pixels wide from position `$81`. A frame with planes or
  sprites outside that window shows the overscan one instead until the
  program gives the display back: PAL lines `$1A` to `$137` or NTSC `$15`
  to `$105`, 384 pixels from position `$58`. The window is fitted to the
  framebuffer with square pixels and black beside it: the background
  colour, COLOR00, as the beam meets it, with the bitplanes and the sprites
  over it. The system's pointer is hidden; a program's own sprites show.
- **Drawing.** The boot processor's tick draws the frame as the beam
  leaves its lines, so a row shows about a millisecond after the beam
  passed it, and only the lines that changed since the last frame. A tick
  draws for 300 µs, which keeps short what a program on that processor
  loses to it, and goes on to 750 µs while it is behind the beam. The time
  is checked between rows. A frame the drawing could not keep up with is
  finished as a whole frame once the copper ends it, from the row it
  stopped at, and the drawing follows the beam again only after its last
  row, so a slow framebuffer still has every row drawn in turn. A frame
  that turns out to need the overscan window is drawn whole again. With
  more than one core, the program's task runs on another core than the
  one that draws ([Multiple cores](Multiple-Cores#a-program-that-holds-the-display)).
- **Bitplanes.** With DMAEN and BPLEN set, each line inside the display
  window fetches BPLCON0's 1 to 6 low resolution planes, or 1 to 4 high
  resolution ones, from DDFSTRT to DDFSTOP, up to 50 words a plane, a block
  of 8 colour clocks that DDFSTOP falls inside counted whole. The
  first low resolution pixel lands on position 2 × DDFSTRT + 17, so `$38`
  lines up with DIWSTRT's `$81`; a high resolution one lands 4 pixels
  earlier. BPLCON1 delays the odd and the even planes, each line by the
  value it has when the line's fetch starts. Each plane pointer then moves
  on by the words fetched and its modulo, BPL1MOD for the odd planes and
  BPL2MOD for the even, so a list reloads them every frame, as on the
  chips. The modulo is added when the line's fetch ends, so a value a list
  writes during the fetch already counts for that line. A pointer written
  during a fetch misses the words not yet fetched.
- **Dual playfields.** With BPLCON0's DBLPF, planes 1, 3 and 5 are playfield
  1, in colours 1 to 7, and planes 2, 4 and 6 playfield 2, in colours 9 to
  15. A value of 0 is transparent, and the background shows where both are.
  Where both show, playfield 1 is in front unless BPLCON2's PF2PRI is set.
- **A start the beam has passed.** A line fetches only if the beam meets
  DDFSTRT on it. A list that writes DDFSTRT to a position already passed
  gets no planes on that line, and the pointers do not move.
- **Colours.** A line shows the colours set when its fetch starts; COLOR00
  changes within a line show around the planes.
- **Sprites.** All eight show. With DMAEN and SPREN set, sprite DMA fetches
  the control words on line 25 (PAL) or 20 (NTSC) from the pointers loaded
  before it, then the data line by line from VSTART to VSTOP. The processor
  or the list can also write SPRxPOS, SPRxCTL, SPRxDATA and SPRxDATB
  itself: a write of DATA arms a sprite and one of CTL disarms it. An armed
  sprite shows 16 low resolution pixels from position HSTART + 1, inside the
  display window, in high resolution too. An odd sprite with ATTACH set
  joins the even one before it into 15 colours. BPLCON2's playfield 2 code
  says which pairs lie in front of the planes; with dual playfields each
  playfield has its own code, and the one that shows at a pixel decides.
  Colour 0 of the planes is behind every sprite. A sprite is used again on
  later lines, or again on the same line when the list moves it, up to 16
  starts a line for all eight. A DDFSTRT of `$30` or less costs the last
  sprites their DMA on the lines that fetch planes. COLOR16 to COLOR31,
  BPLCON2's two codes and the window's left and right edges count for a
  line as they are at its first sprite.
- **Not shown:** super high resolution, hold and modify, extra half bright
  and sprite collisions.
- **PAL or NTSC.** While the program has the display, BEAMCON0's PAL bit
  picks the beam's standard, so a program that sets it on an NTSC machine
  gets 50 frames a second and 256 lines. The system keeps the bit at its
  own standard, and a bit still as the system last wrote it follows the
  system's standard, so a program that leaves BEAMCON0 alone keeps that
  even when the standard changed as it took the display. Exec and
  graphics.library are not told. The system's standard comes back with
  the display.

## Back to the screen

When the program points COP1LC back at `gb_copinit` and COP2LC at the
view's list, or turns copper DMA off, the front screen is drawn whole
again. GfxBase's `gb_LOFlist` holds the view's list, so a program that
writes it to COP2LC gives the display back, as on an Amiga. `LoadView`
points COP2LC at the view's list too, so a program that restores the
display with `LoadView` and COP1LC and runs on gives it back. A program
that ends without doing so, or is ended from the system monitor, gets both
pointed back. With the front screen back, no sprite is left armed and all
eight point at the blank one.

A [boot block program](Compatibility-and-Status-Programs#disks-with-their-own-boot-block)
owns the machine: its chip set picture stays, with the registers as they
are, even while it has the copper off.

Next: [the blitter](Amiga-Hardware-Blitter), which a copper list can
start.
