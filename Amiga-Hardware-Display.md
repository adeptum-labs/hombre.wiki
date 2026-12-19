# The chip set's display

While a program has [taken the display](Amiga-Hardware-Copper), Hombre
draws what the chips would show in place of the Intuition screen: the
background colour, COLOR00, as the beam meets it, with the bitplanes and
the sprites over it. **F11** shows what that
[costs](System-Monitor-Chip-Set-Figures).

What the chips can show follows the chip set picked on the
[Hardware tab](System-Monitor#hardware): OCS, ECS, AGA or Hombre. "Under
AGA" below means the AGA and the Hombre chip set, which shows a program
the same.

## The window

![The display window in a PAL frame](images/hardware-display-window.svg)

- The normal window is the 200 NTSC or 256 PAL lines from line `$2C`, 320
  low resolution pixels wide from position `$81`.
- A frame with planes or sprites outside that window shows the overscan
  window instead, until the program gives the display back: PAL lines
  `$1A` to `$137` or NTSC `$15` to `$105`, 384 pixels from position `$58`.
- The window is fitted to the framebuffer with square pixels and black
  beside it. A normal display lies 41 pixels from the left of the overscan
  window but 23 from its right, so the part shown is centred on the normal
  window and reaches as far from its middle as the window does on its
  nearer side: 366 by 280 pixels and lines on PAL, 366 by 236 on NTSC. A
  normal display has the same border on both sides and above and below,
  and the window's farther side is cut, not padded with black, so a
  coloured border reaches both edges.
- The system's pointer is hidden; a program's own sprites show.

## Drawing

Core 0's tick renders the frame as the beam leaves its lines, into a
back buffer in memory, and shows it whole once it is complete. Only the
lines that changed since the last frame are rendered. Whole-frame drawing
is always on; there is no setting for it.

- A tick draws for 300 µs, which keeps short what a program on that core
  loses to it, and goes on to 750 µs while it is behind the beam. The time
  is checked between rows.
- A frame the drawing could not keep up with is finished as a whole frame
  once the copper ends it, from the row it stopped at. The drawing follows
  the beam again only after its last row, so a slow framebuffer still has
  every row drawn in turn.
- **Showing the frame.** The tick that sees the beam pass line 0 renders
  the rest of the finished frame at once, then copies the rows that
  changed since the last present from the back buffer to the framebuffer in
  one go, before it starts following the next frame. A frame the drawing
  fell behind on is presented when its last row is done. A frame that the
  next one replaces first is never shown. The copy takes 0.1 to 0.5 ms on
  average (QEMU, 1280x1024), and the longest tick grows by up to 1.9 ms.
  Copper colour splits are not affected: the colours and planes of every
  line are recorded before the copy.
- **Latency.** A row appears at the end of its frame plus at most one tick,
  up to 20 ms later than when it was drawn row by row, 10 ms on average.
  The beam and the program's timing do not change.
- **The back buffer** is the memory the mouse pointer's copy uses on the
  front screen ([Kernel display](Kernel-Display#the-mouse-pointer)), which
  is free while the chip set's display is shown: the box's size in host
  pixels, 4.9 MB for 1280x953, and one dirty byte per framebuffer row. If
  there is none, rows go straight to the framebuffer and the log says
  `display: no back buffer, rows drawn as they come`.
- **What still tears.** The framebuffer has no flip, so a scanout that
  crosses the copy still shows a split: about 1 to 3% of the frames on
  QEMU, more where the copy is slow. TODO: flip between two buffers
  (Bochs VBE `VIRT_HEIGHT`/`Y_OFFSET`, the G80's scanout base).
- A frame that turns out to need the overscan window is drawn whole again.
- With more than one core, the program's task runs on
  [another core](Multiple-Cores-Wait-Loops#a-program-that-holds-the-display)
  than the one that draws.

## Bitplanes

With DMAEN and BPLEN set, each line inside the display window fetches
BPLCON0's planes. Under OCS and ECS that is 1 to 6 low resolution planes
or 1 to 4 high resolution ones. Under AGA it is up to 8, in super high
resolution too.

- **The display window.** DIWSTRT and DIWSTOP give the lines that fetch
  and the edges that clip the pixels. From ECS on DIWHIGH adds their high
  bits, until DIWSTRT or DIWSTOP is written again. Under AGA it also moves
  each edge by quarters of a low resolution pixel.
- **The fetch** runs from DDFSTRT to DDFSTOP, up to 100 words a plane, in
  units of 8 colour clocks. A unit that DDFSTOP falls inside counts whole.
- **Wide fetches.** Under AGA FMODE's bits 0 and 1 make a fetch 32 or 64
  bits wide. The units grow with it, to 16 or 32 colour clocks in low
  resolution, and a fetch reads from the pointer rounded down to its
  width. With a 16-bit fetch a high resolution line has at most 4 planes
  and a super high resolution one 2; 32 bits give 8 and 4, and 64 bits 8
  in every resolution. A line that asks for more fetches nothing.
- **Position.** Positions count low resolution pixels. A low resolution
  line's first pixel lands on 2 × DDFSTRT + 17, so `$38` lines up with
  DIWSTRT's `$81`. With a 16-bit fetch a high resolution line's lands on
  2 × DDFSTRT + 9, 8 pixels earlier, so `$3C` lines up there, and a super
  high resolution line's on 2 × DDFSTRT + 5. A wide fetch starts later:
  a high resolution line with a 32 or 64-bit fetch and a super high
  resolution line with a 64-bit one land on 2 × DDFSTRT + 17, a super
  high resolution line with a 32-bit fetch on 2 × DDFSTRT + 9.
- **Delay.** BPLCON1 delays the odd and the even planes, each line by the
  value it has when the line's fetch starts. Under AGA each of the two has
  8 bits, counted in super high resolution pixels; low and high resolution
  lines show them to the high resolution pixel.
- **Pointers.** Each plane pointer moves on by the words fetched and its
  modulo, BPL1MOD for the odd planes and BPL2MOD for the even, so a list
  reloads them every frame, as on the chips. Under AGA with FMODE's BSCAN2
  set, every other line takes BPL1MOD for all its planes and the lines
  between take BPL2MOD.
- **Writes during a fetch.** The modulo is added when the line's fetch
  ends, so a value a list writes during the fetch already counts for that
  line. A pointer written during a fetch misses the words not yet fetched.
- **A start the beam has passed.** A line fetches only if the beam meets
  DDFSTRT on it. A list that writes DDFSTRT to a position already passed
  gets no planes on that line, and the pointers do not move.

**Dual playfields.** With BPLCON0's DBLPF, planes 1, 3 and 5 are playfield
1, in colours 1 to 7, and planes 2, 4 and 6 playfield 2, in colours 9 to
15. A value of 0 is transparent, and the background shows where both are.
Where both show, playfield 1 is in front unless BPLCON2's PF2PRI is set.
Under AGA the odd and the even planes, up to four each, give values of 1 to
15, and BPLCON3's PF2OF says how far up the palette playfield 2's colours
start: 0, 2, 4, 8, 16, 32, 64 or 128, and 8 after a reset.

**Extra half bright.** Six low resolution planes of one playfield, with
BPLCON0's HAM bit clear, show 64 colours: where plane 6 is set, the colour
the other five pick shows at half its level. Under AGA six planes do so in
every resolution, unless BPLCON2's KILLEHB is set, and all 8 bits of each
level are halved.

**Hold and modify.** With BPLCON0's HAM bit set and DBLPF clear, a line of
up to six planes is HAM6: the top two bits of a pixel either pick one of
16 colours or keep the pixel before and replace its blue, red or green
level with the other four bits. Under OCS and ECS only low resolution lines
do so. Under AGA every resolution does, and a line of 7 or 8 planes is
HAM8: the low two bits pick one of 64 colours or replace the top six bits
of a level. Each line starts from the background colour.

**The palette.** Under AGA a pixel of up to 8 planes picks one of 256
colours of 24 bits, and BPLCON4's BPLAM is XORed with its value first. With
BPLAM set, a pixel of value 0 inside the window shows the entry BPLAM
picks and not the background.

**Super high resolution** shows under AGA, with four pixels to a low
resolution one. The picture has two columns to a low resolution pixel, so
each column shows the mean of its two super high resolution pixels.

**The border.** From ECS on, with BPLCON0's ECSENA and BPLCON3's BRDRBLNK
set, the border around the display window is black instead of COLOR00.

![How a pixel picks its colour](images/hardware-pixel-colour.svg)

**Colours.** A line shows the colours set when its fetch starts. COLOR00
changes within a line show around the planes.

## Sprites

All eight show.

- **DMA.** With DMAEN and SPREN set, sprite DMA fetches the control words
  on line 25 (PAL) or 20 (NTSC) from the pointers loaded before it, then
  the data line by line from VSTART to VSTOP.
- **By hand.** The processor or the list can also write SPRxPOS, SPRxCTL,
  SPRxDATA and SPRxDATB itself: a write of DATA arms a sprite and one of
  CTL disarms it.
- **Place.** An armed sprite shows 16 low resolution pixels from position
  HSTART + 1, inside the display window, in high resolution too.
- **Attached.** An odd sprite with ATTACH set joins the even one before it
  into 15 colours.
- **Priority.** BPLCON2's playfield 2 code says which pairs lie in front
  of the planes. With dual playfields each playfield has its own code, and
  the one that shows at a pixel decides. Colour 0 of the planes is behind
  every sprite.
- **Reuse.** A sprite is used again on later lines, or again on the same
  line when the list moves it, up to 16 starts a line for all eight.
- **Lost DMA.** A DDFSTRT of `$30` or less costs the last sprites their
  DMA on the lines that fetch planes.
- **Per line.** COLOR16 to COLOR31, BPLCON2's two codes and the window's
  left and right edges count for a line as they are at its first sprite.
- **Wider and finer.** Under AGA FMODE's SPR32 and SPAGEM make the sprites
  32 or 64 pixels wide, fetched 32 or 64 bits at a time. BPLCON3's SPRES
  makes their pixels low, high or super high resolution; left at 0 they
  are low resolution, and high resolution on a super high resolution
  line. SPRxCTL's SH1 and SH0 place a sprite to the super high resolution
  pixel.
- **Colours.** Under AGA BPLCON4's ESPRM and OSPRM pick the 16 colours of
  the even and of the odd sprites; an attached pair uses the odd ones.
  After a reset both are COLOR16 to COLOR31.
- **In the border.** Under AGA, with BPLCON0's ECSENA and BPLCON3's BRDSPRT
  set and BRDRBLNK clear, sprites show outside the display window too.
- **Scan doubling.** Under AGA, with FMODE's SSCAN2, a sprite with the top
  bit of its HSTART set fetches data on every other line only, and the
  lines between show the same data again.

## PAL or NTSC

The machine starts as a PAL one under every chip set, so a program that
takes the display gets 50 frames a second and 256 lines, unless an NTSC
screen at the front has made the machine NTSC
([which standard](Amiga-Hardware-Video#which-standard)).

While the program has the display, BEAMCON0's PAL bit picks the beam's
standard: a program that clears it gets 60 frames a second and 200 lines,
and one that sets it on an NTSC machine gets PAL. The OCS chip set has no
BEAMCON0, and a write of it picks nothing there.

The system keeps the bit at its own standard. A bit still as the system
last wrote it follows the system's standard, so a program that leaves
BEAMCON0 alone keeps that even when the standard changed as it took the
display. Exec and graphics.library are not told. The system's standard
comes back with the display.

Older programs made for PAL never write BEAMCON0. So on a machine that an
NTSC screen has made NTSC, a display window that stops past the 263 lines
of an NTSC frame makes the machine PAL too, under the OCS chip set as
well. It stays PAL,
whatever window the program opens next, until the program gives the display
back or picks a standard with BEAMCON0 itself. A program from an AmigaDOS
disk then shows its whole picture, as on a PAL Amiga.

## Sprite collisions

`CLXCON` picks the planes and sprites that count, and a read of `CLXDAT`
returns what the lines the beam has passed found, then clears it. Sprite
pairs, the odd and even planes, and the planes against each other are
compared line by line, in single and dual playfield, low and high
resolution. Under AGA `CLXCON2` adds planes 7 and 8, until a write of
`CLXCON` clears it, and wide sprites collide over their whole width.
Nothing collides in the border or on a line without planes.
Lines are compared only once a program has read `CLXDAT`, so a program
that never does pays nothing, and a loop that polls it is never taken
for an idle one.

## Not shown

- **Interlace.** Every frame is a long one, so a laced display shows the
  same field each frame.
- **Under OCS and ECS,** super high resolution lines, and high resolution
  lines of 5 or 6 planes: they fetch, so the pointers move, but show only
  the background. A line that asks for 7 planes fetches nothing.
- **BEAMCON0's other bits.** Only the PAL bit acts, so a program cannot
  set up a beam of its own. Genlock and the light pen are not there.
- **Under AGA,** the scroll a wide fetch gets from a DDFSTRT that is not a
  multiple of its unit, and what the chips add to a plane pointer that is
  not a multiple of the fetch width.

Intuition's own screens are drawn from their bitmaps, not by this display.
A screen in a hold and modify mode is not decoded as one yet.

Next: [the blitter](Amiga-Hardware-Blitter), which a copper list can
start.
