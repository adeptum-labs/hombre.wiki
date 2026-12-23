# The copper

![copperbars on an NTSC 320x200 display](images/copperbars-ntsc.png)

`copperbars`, a 68000 demo on the test disk, points the copper at a list
of its own and paints these bars line by line, as Amiga demos do. On
Hombre the list runs with the beam, and the chip set's display replaces
the Intuition screen until the left mouse button gives it back. The
machine stays PAL for it, so the bars fill the first 200 of a PAL frame's
256 lines. `copperbars ntsc` writes 0 to BEAMCON0 and gets the NTSC display
of the picture; `copperbars pal` opens a 256-line display window.
`make check-copper` runs it on one and four cores, and once more with
`ntsc`. `spritetest`, also
on the test disk, moves a [sprite](Amiga-Hardware-Display#sprites) and an attached pair over
such a display, and `make check-sprites` runs it the same way.

![The copper and the chip set's display](images/hardware-copper.svg)

## Taking the display

![How a program's copper list takes the display](images/hardware-copper-lists.svg)

A program takes the display by pointing COP1LC or COP2LC at a copper list
of its own in chip memory and turning copper DMA on. The system's list,
`gb_copinit`, points the eight sprites at a blank one and ends with a
COPJMP2 to the view's list, which COP2LC points at, as on Kickstart 2.0
and later, so a program that only loads COP2LC takes the display too.

While DMAEN and COPEN are set and COP1LC is not the system's list, or
COP2LC is set and not the view's, Hombre shows the chip set's display in
place of the Intuition screen.

## Running the list

![The copper's three instructions](images/hardware-copper-instructions.svg)

- **With the beam.** Core 0's 1 kHz tick runs the list up to
  the line the beam is on, so each instruction reads the list when the
  chip would, and a program that changes its list at line 20 changes the
  lines after it. The tick comes under `Forbid()` too. A processor that
  starts a blit or reads the beam position first brings the list and the
  bitplane fetches up to the beam.
- **From COP1LC.** Every frame starts at COP1LC, as the chip restarts
  there. The copper's own writes to COPJMP1 and COPJMP2 jump; the
  processor's do nothing that lasts, as they only move the copper within
  one frame.
- **Before the vertical blank.** The tick may start the copper's frame up to
  a millisecond after the beam did, so a program's
  [vertical blank interrupt](Amiga-Hardware-Interrupts#hardware-interrupts)
  waits for it. Games that rewrite their copper list in that interrupt
  would otherwise show wrong frames.
- **Timing.** Each instruction moves the beam on by 4 colour clocks, a WAIT
  to its place, compared as the chip does: the low 8 bits of the line, bit
  7 always, the masks of the others. Each of its two fetches waits for a
  memory cycle the bitplane fetch leaves free: the planes' slots, which the
  chip gives the bitplane DMA before the copper, hold it off the bus. Five or
  more low resolution planes, three or more high resolution ones and two
  super high resolution ones take slots on even colour clocks, so under them
  the copper runs slower than 4 colour clocks an instruction, and with four
  high resolution planes or two super high resolution ones it waits out the
  whole fetch. A MOVE to a plane pointer just after a line's fetch
  therefore lands after the fetch's last slot, and the pointer it writes does
  not get that fetch's modulo. The fixed slots of refresh, disk, audio
  and the sprites fall on odd colour clocks, which the copper never uses, so
  they cost it nothing.
- **Wide fetches.** Under AGA a 32 or 64-bit fetch (FMODE) packs the planes
  into fewer blocks. A low resolution line takes the first 8 colour clocks
  of every 16 at 2x and of every 32 at 4x, in the order of eight 16-bit
  planes, and leaves the rest to the copper; a high resolution line takes
  all 8 of every 8 at 2x and the first 8 of every 16 at 4x; a super high
  resolution one goes from blocks of 2 to blocks of 4 and 8. So eight 2x
  low resolution planes leave the copper half the fetch, where eight 16-bit
  ones leave it none. `make check-fetch-slots` boots a boot block disk,
  `tools/m68k/fetchslots.s`, whose list makes 12 MOVEs to COLOR00 from four
  places around the fetch start in each of 23 display modes, from no planes
  to eight super high resolution ones at 4x, and compares where the colour
  changes land with what an A1200 in FS-UAE showed for the same disk,
  `tests/fixtures/fetch_slots.txt`. `test_copper` checks the same lists on
  the host, and `tools/fetch_slots.py capture` takes the fixture again.
- **A late interrupt request.** A MOVE that sets bits in INTREQ is dropped
  when the beam left its place more than half a frame ago, which happens
  only when core 0 was held up. Run then, it would come right before the
  next frame's request.
- **A request the copper raises.** A MOVE that sets an INTREQ bit whose
  handler runs on the processor makes the copper wait right after it. On
  the chips the processor takes the interrupt at once, so a handler that
  edits the list, a WAIT's line or the colour of the next MOVE, is done
  before the copper reads those words again; here the handler may come a
  millisecond or more later. The copper waits for handlers exec calls and
  for the program's own, one it wrote at the level's autovector while it
  owns INTENA with the master bit and the line enabled. It waits there until
  the handler has returned (its `RTE` has run), not only until it was
  entered. A handler that has not returned in three quarters of a frame is
  not waited for any longer. The vertical blank is held at the start of the
  frame instead and let go when its handler is entered. `check-copperirq`
  runs a list that raises a request every line, with a handler of its own
  that prepares the next line's pass, and checks that every line gets its
  colours.
- **The end.** `$FFFF,$FFFE` ends the list; a list that loops ends with the
  frame or after 16 384 instructions.
- **Registers.** The copper's MOVEs write the registers the processor
  writes, so the colour a frame ends with starts the next. Below `$080` a
  MOVE needs CDANG, as on an ECS Agnus. Under the OCS chip set CDANG opens
  only `$040` and up, and a MOVE below that stops the copper as one
  without CDANG does.
- **Colours on a line.** A line takes its bitplane colours when its fetch
  starts. A MOVE to COLOR01 to COLOR31 after that and before the line's first
  plane pixel counts for the whole line: the line takes them again, as the
  chip applies a colour when a pixel is output. Once a plane pixel is out
  the line keeps its colours. COLOR00 changes the background from the
  place of the MOVE on.
- **Blits.** With CDANG the copper can write the
  [blitter's](Amiga-Hardware-Blitter) registers. Its write of BLTSIZE, or
  from ECS on of BLTSIZH, starts a blit that runs on at most 4 096 words a tick, which keeps the
  tick short. The copper waits for that blit before a MOVE to a blitter
  register and at a WAIT or SKIP with BFD clear, as on the chips, and goes
  on with the beam where it is.
- **A stop for the frame.** A MOVE below `$080` without CDANG stops the
  copper for the frame, as does a fetch outside chip memory or from the
  hardware's addresses.

[The chip set's display](Amiga-Hardware-Display) describes what shows
while the list runs: the window, the bitplanes, the sprites and how the
picture is drawn.

## Back to the screen

When the program points COP1LC back at `gb_copinit` and COP2LC at the
view's list, or turns copper DMA off, the front screen is drawn whole
again. GfxBase's `gb_LOFlist` holds the view's list, so a program that
writes it to COP2LC gives the display back, as on an Amiga. `LoadView`
of no view or of the screens' View points COP2LC there too, so a program
that restores the display with `LoadView` and COP1LC and runs on gives it
back. A program that ends without doing so, or is ended from the system
monitor, gets both pointed back. With the front screen back, no sprite is
left armed and all eight point at the blank one.

## A program's own View

A program can also leave the chips to graphics.library and build a View.
`MakeVPort` writes the copper instructions of one ViewPort, `MrgCop` puts
those of all the ViewPorts together, and `LoadView` points COP2LC at the
list, which the system's list then jumps to.

- **What a ViewPort can have:** low, high and, under AGA, super high
  resolution, hold-and-modify and extra half bright, as many planes as the
  chips fetch, a palette of up to 256 colours, a place on the display, and a
  bitmap larger than itself to scroll over with its RasInfo.
- **Several ViewPorts** stand one below the other. The registers of the lower
  one load in the lines above it. With fewer lines between them than that
  takes, the upper one ends early.
- **Colours:** `SetRGB4`, `LoadRGB4`, `SetRGB32` and `LoadRGB32` change the
  list shown as well as the ColorMap, so a fade needs no new `MakeVPort`.
- **Speed:** a program that only shows a View runs at full speed. One that
  writes the copper's registers itself runs at the speed of its Amiga.
- **The way back:** the View stays in front until the program loads the old
  one, or calls `RethinkDisplay` or `RemakeDisplay`. When the program ends
  the screens come back by themselves.
- **A screen's ViewPort** needs no list. `MakeVPort`, `MakeScreen` and
  `RemakeDisplay` show the bitmap its RasInfo has, so a program can flip
  between two bitmaps of its own.
- **Its screens:** from its first View until it ends, a program's own
  Intuition screens have the size and the place of the View, so one that goes
  back and forth between the two does not jump. The lines below a short screen
  show the screen's colour 0. This holds for the chip set's usual sizes, 320,
  640 or 1280 by 200, 256, 400 or 512. The Workbench and the screens of other
  programs look as before.
- **Nothing to show:** a View whose ViewPorts all hide, or have left the
  display, is blank.

Not made yet: the second field of a laced View, whose even rows show alone;
the second playfield of a dual playfield ViewPort; user copper lists,
sprites and GELs. `make check-view` shows a View of two ViewPorts.

A [boot block program](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block)
owns the machine: its chip set picture stays, with the registers as they
are, even while it has the copper off.

Next: [the chip set's display](Amiga-Hardware-Display).
