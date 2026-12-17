# Blitter timing and limits

When a blit of [the blitter](Amiga-Hardware-Blitter) starts and ends, what
BBUSY shows meanwhile, and what the model leaves out.

## Start and finish

![When a blit is done and when BBUSY clears](images/hardware-blit-timing.svg)

- **From the processor, all at once.** The processor's write of BLTSIZE,
  or of BLTSIZH for a big blit, runs the blit in memory before that
  instruction is done, up to 65 536 words of it. That is the whole of any
  blit BLTSIZE can ask for, and of any line. BBUSY
  (DMACONR bit 14) still reads 1 for as long as the chips would take: the
  cycles a word of HRM Table 6-2 for the channels BLTCON0 uses, from 2 for
  D only to 4 for A, B, C and D, times the words and the lines, or 4 a
  pixel of a line, at the colour clock of the running standard, rounded up
  to whole microseconds. A 400 line clear of 23 words, D only, reads busy for
  5 188 µs on PAL.
- **A big blit of more than 65 536 words.** The write runs the rows that
  fit in 65 536 words, and the program goes on. Core 0's 1 kHz tick runs
  the rows left, whole rows of at most 4 096 words a tick, as it runs the
  copper's blits. BBUSY reads 1 for the chips' time and until the last row
  is done. The tick is more than twice as fast as the chips' fastest blit,
  so the rows are normally done first.
- **What the screen shows.** While a program has the display, the picture
  does not show such a blit all at once. The words it overwrites are kept,
  and a line the beam fetches reads each as it was until the blitter would
  have written it: one blit after the other, each word taking its cycles on
  the bus cycles that bitplane fetch and refresh leave. A game that redraws
  a buffer still on show, below the beam, looks as it should. The processor
  sees the blit done at once. A line and a blit whose rows overlap show at
  once on the screen too. So does a blit of more than 65 536 words, as far
  as it has run in memory: the rows of the write at once, the rest as the
  tick writes them.
- **From the copper, a part at a time.** The copper's write of BLTSIZE or
  BLTSIZH only starts the blit. Core 0's 1 kHz tick runs it on, whole rows
  of at most 4 096 words a tick in all, so a 64 by 1 024 word blit takes 16
  ticks; a tick in which the copper does not run goes on with it too. A
  line runs on by whole pixels, each counted as 2 words.
  BBUSY reads 1 until it ends.
- **A write while a blit runs.** A processor's write of BLTSIZE or BLTSIZH
  does not wait for a blit that still has rows left, the copper's or a big
  one of its own. The new blit takes its place, and the rows left are
  never run. A program waits for BBUSY first, as on an Amiga.
- **DMACON.** BLTEN and DMAEN are not looked at: a blit runs with them off.
  BLTPRI is only kept.
- **BZERO.** DMACONR bit 13 is set when every result word of the last blit
  was 0, with D on or off.
- **Interrupt request.** A finished blit sets BLIT, bit 6, in INTREQ, until
  a write to INTREQ clears it: the processor's blit when BBUSY clears, the
  copper's when its last row is done in memory. A program that polls
  INTREQR sees it, and one that enables BLIT gets a
  [level 3 interrupt](Amiga-Hardware-Interrupts#hardware-interrupts), or
  has the handler it gave
  [`SetIntVector`](Amiga-Hardware-Interrupts#setintvector) called.
- **The copper waits.** The blitter registers lie below `$080`, so the
  copper needs CDANG to write them. While a blit has rows left, one it
  started or a processor's big one, the
  [copper](Amiga-Hardware-Copper) waits before a MOVE to a blitter
  register, and at a WAIT or SKIP whose BFD bit, bit 15 of the second word,
  is clear, until the rows are done.

## OwnBlitter and WaitBlit

`OwnBlitter` and `DisownBlitter` do nothing, though programs can patch
them, and `WaitBlit`, as any library function.

`WaitBlit` waits only for the rows of a big blit that a processor's write
left to the tick. It sleeps a millisecond at a time until they are done.
Otherwise it returns at once, also while BBUSY still shows the chips' time
and while a blit the copper started runs; a program that waits for those
polls BBUSY.

There is one blitter for all programs, and a blit runs on the core
that wrote BLTSIZE without a lock, so `OwnBlitter` does not keep another
task's register writes out. `QBlit` and `QBSBlit` are not implemented.

## What is missing

- **DOFF.** Bit 7 of BLTCON1, with which ECS chips turn D's writes off, is
  not looked at.
- **Lines on the screen.** The beam does not see a line being drawn: its
  pixels show at once.
- **Time.** A blit takes no cycles from the beam, the bitplanes or the
  processor. The processor's blit is done in memory before its next
  instruction, a big one as far as 65 536 words; the modelled pace on
  screen leaves out the processor's own
  bus cycles and sprite, audio and disk DMA. BBUSY's time leaves out the DMA it would compete with, BLTPRI and fill
  mode's extra cycles. The copper's blit runs at a pace of its own, not the
  chip's, and its BLIT request comes when it is done in memory.

`common/hardware/custom_chips.cpp` passes the blitter the register writes,
shows BZERO and BBUSY and sets BLIT; `common/hardware/copper.cpp` starts
the copper's blits and waits for them; `common/hardware/blit_shadow.cpp`
keeps the words the beam still sees; `tests/test_blitter.cpp` and
`tests/test_blit_shadow.cpp` test them.

Next: [the CIAs](Amiga-Hardware-CIA).
