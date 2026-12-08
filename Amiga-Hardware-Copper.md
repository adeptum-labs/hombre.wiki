# The copper and the display

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, points the copper at a list
of its own and paints these bars line by line, as Amiga demos do. On
Hombre the list runs with the beam, and the chip set's display replaces
the Intuition screen until the left mouse button gives it back.

![The copper and the chip set's display](images/hardware-copper.svg)

## Taking the display

A program takes the display by pointing COP1LC or COP2LC at a copper list
of its own in chip memory, with copper DMA on. The system's own list ends
with a jump to the view's list through COP2LC, as on Kickstart 2.0 and
later, so a program that only loads COP2LC takes the display too.

While the copper runs a list that is not the system's, Hombre shows the
chip set's display in place of the Intuition screen.

## Running the list

- **With the beam.** Core 0's 1 kHz tick runs the list up to the line the
  beam is on, so a program that changes its list at line 20 changes the
  lines after it. The tick comes under `Forbid` too. A program that starts
  a blit or reads the beam position first brings the list up to the beam.
- **From COP1LC.** Every frame starts at COP1LC. The copper's own writes
  to COPJMP1 and COPJMP2 jump.
- **Timing.** Each instruction moves the beam on by 4 colour clocks. A
  WAIT compares as the chip does.
- **The end.** `$FFFF,$FFFE` ends the list. A list that loops ends with
  the frame.
- **Registers.** The copper's MOVEs write the registers the processor
  writes. Below `$080` a MOVE needs COPCON's CDANG bit, as on an ECS
  Agnus; without it the copper stops for the frame.
- **Blits.** With CDANG the copper can start a
  [blit](Amiga-Hardware-Blitter#start-and-finish), and waits for it as on
  the chips.

## What shows

- **The window.** The 200 NTSC or 256 PAL lines from line `$2C`, 320 low
  resolution pixels wide. A frame with planes or sprites outside that
  window shows an overscan window of 384 pixels instead. The window is
  fitted to the framebuffer with square pixels and black beside it.
- **Bitplanes.** 1 to 6 low resolution planes or 1 to 4 high resolution
  ones, fetched from DDFSTRT to DDFSTOP on each line of the display
  window. BPLCON1 scrolls them, and the modulos move the pointers on after
  each line, so a list reloads the pointers every frame, as on the chips.
- **Dual playfields.** With BPLCON0's DBLPF the odd planes are playfield 1
  and the even planes playfield 2. BPLCON2's PF2PRI says which is in
  front.
- **Colours.** A line shows the colours set when its fetch starts. COLOR00
  changes within a line show around the planes.
- **Sprites.** All eight show, 16 low resolution pixels wide, from sprite
  DMA or from registers the program or the list writes. An attached pair
  has 15 colours. BPLCON2 says which pairs lie in front of the planes. A
  sprite can be used again on later lines. The system's pointer is hidden;
  a program's own sprites show.
- **PAL or NTSC.** While the program has the display, BEAMCON0's PAL bit
  picks the beam's standard, so a program that sets it on an NTSC machine
  gets 50 frames a second and 256 lines. A program that leaves BEAMCON0
  alone keeps the system's standard, which also comes back with the
  display.
- **Not shown:** super high resolution, hold and modify, extra half bright
  and sprite collisions.

## How the picture is drawn

Core 0's tick draws the frame as the beam leaves its lines, so a row shows
about a millisecond after the beam passed it, and only the lines that
changed since the last frame are drawn. Each tick draws for a bounded
time, which keeps short what a program on that core loses to it. A frame
the drawing could not keep up with is finished once the copper ends it.

With more than one core, the program's task runs on another core than the
one that draws
([Multiple cores](Multiple-Cores#a-program-that-holds-the-display)). The
[chip set figures](System-Monitor#chip-set-figures) on F11 show what the
display costs.

## Back to the screen

When the program points the copper back at the system's lists, or turns
copper DMA off, the front screen is drawn whole again. GfxBase's
`gb_LOFlist` holds the view's list, so a program that writes it to COP2LC
gives the display back, as on an Amiga. `LoadView` does too. A program
that ends without doing so, or is ended from the system monitor, gets both
pointers put back.

A [boot block program](Compatibility-and-Status#disks-with-their-own-boot-block)
owns the machine: its chip set picture stays even while it has the copper
off.

`make check-copper` runs `copperbars` on one and four cores.
`make check-sprites` does the same with `spritetest`, which moves a sprite
and an attached pair over such a display.

Next: [the blitter](Amiga-Hardware-Blitter).
