# The blitter

On Hombre a program's blit is done before the instruction that started it
has finished, yet BBUSY stays set for as long as a real blitter would
take. A program that times its frame by its blits runs at the speed it
does on an Amiga.

![The data path of a blit](images/hardware-blitter.svg)

The blitter copies and combines rectangles of words in chip memory. Hombre
has its area mode, fills included, for programs that write its registers
and for the [copper](Amiga-Hardware-Copper). Hombre's own drawing does not
use it: graphics.library and Intuition draw in native code.

## The data path

The registers at `$DFF040` to `$DFF074` work as the Amiga Hardware
Reference Manual describes: the channels A, B, C and D, the minterm, A's
first and last word masks, the shifts of A and B, the modulos, descending
mode and BLTSIZE, whose write starts the blit. A few points are worth
knowing:

- **Channels that are off.** A disabled A takes BLTADAT through the same
  masks and shift as a fetched word. A disabled B takes BLTBDAT as it was
  shifted when written. A disabled C gives BLTCDAT as written.
- **Area fill** works in a descending blit, with inclusive (IFE) or
  exclusive (EFE) fill and FCI as the first carry of each row. An
  ascending blit does not fill.
- **Memory.** Blits reach chip memory only. A fetch from elsewhere gives
  0, and a write there reaches nothing. The pointers move all the same.
- **Wrap.** For a
  [boot block program](Compatibility-and-Status#disks-with-their-own-boot-block)
  the pointers wrap at 2 MiB, as on the chips. Other programs' pointers
  reach all of chip memory.
- **Code.** The translator is told of what a blit writes, so a program may
  blit over its own code.

## Start and finish

- **From the processor, all at once.** The processor's write of BLTSIZE
  runs the whole blit in memory before that instruction is done. BBUSY
  (DMACONR bit 14) still reads 1 for as long as the chips would take, by
  the cycles the manual gives for the channels in use. A 400 line clear of
  23 words, D only, reads busy for 5 188 µs on PAL.
- **What the screen shows.** While a program has the display, the picture
  does not show such a blit all at once. A line the beam fetches reads
  each word as it was until the blitter would have written it. A game that
  redraws a buffer still on show, below the beam, looks as it should.
- **From the copper, a part at a time.** The copper's write of BLTSIZE
  only starts the blit. Core 0's tick runs it on, at most 4 096 words a
  tick, and BBUSY reads 1 until it ends. The copper waits for that blit
  before it writes a blitter register, and at a WAIT or SKIP with the BFD
  bit clear.
- **BZERO** (DMACONR bit 13) is set when every result word of the last
  blit was 0.
- **Interrupt.** A finished blit sets BLIT in INTREQ. A program that
  enables it gets a
  [level 3 interrupt](Amiga-Hardware-Exceptions#hardware-interrupts).
- **DMACON.** BLTEN and DMAEN are not looked at: a blit runs with them
  off.

## OwnBlitter and WaitBlit

`OwnBlitter`, `DisownBlitter` and `WaitBlit` do nothing, though programs
can patch them as any library function. `WaitBlit` returns at once even
while a blit the copper started runs; a program that waits for one polls
BBUSY. There is one blitter for all programs, and `OwnBlitter` does not
keep another task's register writes out. `QBlit` and `QBSBlit` are not
implemented.

## What is missing

- **Line mode.** A BLTSIZE write with BLTCON1's line bit set does nothing.
- **The ECS size registers.** BLTCON0L, BLTSIZV and BLTSIZH are ignored.
- **Bus time.** A blit takes no cycles from the processor. BBUSY's time
  leaves out the DMA a blit would compete with, BLTPRI and fill mode's
  extra cycles, and the copper's blit runs at a pace of its own.

Next: [the CIAs](Amiga-Hardware-CIA).
