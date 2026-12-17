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
  beside it.
- The system's pointer is hidden; a program's own sprites show.

## Drawing

Core 0's tick draws the frame as the beam leaves its lines. A row shows
about a millisecond after the beam passed it, and only the lines that
changed since the last frame are drawn.

- A tick draws for 300 µs, which keeps short what a program on that core
  loses to it, and goes on to 750 µs while it is behind the beam. The time
  is checked between rows.
- A frame the drawing could not keep up with is finished as a whole frame
  once the copper ends it, from the row it stopped at. The drawing follows
  the beam again only after its last row, so a slow framebuffer still has
  every row drawn in turn.
- A frame that turns out to need the overscan window is drawn whole again.
- With more than one core, the program's task runs on
  [another core](Multiple-Cores-Wait-Loops#a-program-that-holds-the-display)
  than the one that draws.

## Bitplanes

With DMAEN and BPLEN set, each line inside the display window fetches
BPLCON0's 1 to 6 low resolution planes, or 1 to 4 high resolution ones.

- **The fetch** runs from DDFSTRT to DDFSTOP, up to 50 words a plane. A
  block of 8 colour clocks that DDFSTOP falls inside counts whole.
- **Position.** The first low resolution pixel lands on position
  2 × DDFSTRT + 17, so `$38` lines up with DIWSTRT's `$81`. A high
  resolution one lands 4 pixels earlier.
- **Delay.** BPLCON1 delays the odd and the even planes, each line by the
  value it has when the line's fetch starts.
- **Pointers.** Each plane pointer moves on by the words fetched and its
  modulo, BPL1MOD for the odd planes and BPL2MOD for the even, so a list
  reloads them every frame, as on the chips.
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

**Extra half bright.** Six low resolution planes of one playfield, with
BPLCON0's HAM bit clear, show 64 colours: where plane 6 is set, the colour
the other five pick shows at half its level.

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

## PAL or NTSC

While the program has the display, BEAMCON0's PAL bit picks the beam's
standard, so a program that sets it on an NTSC machine gets 50 frames a
second and 256 lines.

The system keeps the bit at its own standard. A bit still as the system
last wrote it follows the system's standard, so a program that leaves
BEAMCON0 alone keeps that even when the standard changed as it took the
display. Exec and graphics.library are not told. The system's standard
comes back with the display.

Older programs made for PAL never write BEAMCON0. So on an NTSC machine a
display window whose `DIWSTOP` stops past the 263 lines of an NTSC frame
makes the machine PAL too, under the OCS chip set as well. It stays PAL,
whatever window the program opens next, until the program gives the display
back or picks a standard with BEAMCON0 itself. A program from an AmigaDOS
disk then shows its whole picture, as on a PAL Amiga.

## Sprite collisions

`CLXCON` picks the planes and sprites that count, and a read of `CLXDAT`
returns what the lines the beam has passed found, then clears it. Sprite
pairs, the odd and even planes, and the planes against each other are
compared line by line, in single and dual playfield, low and high
resolution. Nothing collides in the border or on a line without planes.
Lines are compared only once a program has read `CLXDAT`, so a program
that never does pays nothing, and a loop that polls it is never taken
for an idle one.

## Not shown

Super high resolution and hold and modify.

Next: [the blitter](Amiga-Hardware-Blitter), which a copper list can
start.
