# The blitter

On Hombre a program's blit is done before the instruction that started it
has finished, yet BBUSY stays set for as long as a real blitter would take.
A program that times its frame by its blits runs at the speed it does on
an Amiga.

![The data path of a blit](images/hardware-blitter.svg)

The blitter copies and combines rectangles of words in chip memory. Hombre
has its area mode, fills included, `Blitter` in
`common/hardware/blitter.cpp`, for
programs that write its registers and for the
[copper](Amiga-Hardware-Copper). Hombre's own drawing does not use it:
graphics.library and Intuition draw in native code.

## The registers

Offsets are from `$DFF000`. All are write-only and read as 0.

| Offset | Name | Use |
|---|---|---|
| `$040` | BLTCON0 | A's shift in bits 12 to 15, the channels A, B, C and D in bits 11 to 8, the minterm in bits 0 to 7. |
| `$042` | BLTCON1 | B's shift in bits 12 to 15, bit 1 descending, bit 0 line mode, bits 3 (IFE) and 4 (EFE) fill and bit 2 (FCI) its first bit (see [below](#the-data-path)). |
| `$044`, `$046` | BLTAFWM, BLTALWM | The masks for the first and the last word of A's rows. |
| `$048`, `$04A` | BLTCPTH, BLTCPTL | C's address. |
| `$04C`, `$04E` | BLTBPTH, BLTBPTL | B's address. |
| `$050`, `$052` | BLTAPTH, BLTAPTL | A's address. |
| `$054`, `$056` | BLTDPTH, BLTDPTL | D's address. |
| `$058` | BLTSIZE | The height in lines in bits 6 to 15, the width in words in bits 0 to 5. Writing it starts the blit. |
| `$060` to `$066` | BLTCMOD, BLTBMOD, BLTAMOD, BLTDMOD | The modulos of C, B, A and D, in bytes. |
| `$070` to `$074` | BLTCDAT, BLTBDAT, BLTADAT | What C, B and A give while their channel is off (see [below](#the-data-path)). |

## The data path

- **Channels.** A, B and C are sources, D the destination. An enabled
  source fetches a word from its pointer for each word of the blit; a
  disabled one gives its data register. With D off nothing is written.
- **Minterm.** For each of the 16 bit positions, the bits of A, B and C
  form a number from 0 to 7, A the highest, and the result bit is that bit
  of the minterm. `$F0` copies A; `$CA` takes B where A is set and C where
  it is clear.
- **Masks.** BLTAFWM is ANDed with the first word A fetches in each row,
  BLTALWM with the last, before the shift. In a blit one word wide both
  apply.
- **Shifts.** A and B shift right by 0 to 15 bits. The bits shifted out of
  one word enter the next, from one row into the next too, and each blit
  starts with zeros.
- **Channels that are off.** A disabled A takes BLTADAT through the same
  masks and shift as a fetched word. A disabled B takes BLTBDAT as it was
  shifted when written: by BLTCON1's B shift at the time of the write,
  with zeros shifted in. A disabled C gives BLTCDAT as
  written.
- **Modulos.** After each row the modulo, signed and even, is added to the
  pointer of an enabled channel.
- **Descending.** With bit 1 of BLTCON1 the pointers step down, the modulos
  are subtracted and A and B shift left. A program points at the last word
  of the rectangle, and the first word mask falls on the rightmost word.
- **Area fill.** In a descending blit, bit 3 (IFE) or bit 4 (EFE) of
  BLTCON1 fills the minterm's result before D stores it. Each row starts
  its carry at FCI, bit 2, and runs from bit 0 of its first word towards
  lower addresses. A set bit turns the carry over, and the result is the
  carry; with IFE the set bit stays set as well. An ascending blit does not
  fill, and FCI alone is no fill.
- **Size.** A width of 0 means 64 words, a height of 0 means 1024 lines.
- **Pointers.** Bit 0 is ignored. After a blit an enabled channel's
  pointer is where the blit left it, a disabled one's unchanged.
- **Memory.** Blits reach chip memory only. A fetch from elsewhere, the
  hardware's addresses included, gives 0, and a write there reaches
  nothing. The pointers move all the same.
- **Wrap.** For a
  [boot block program](Compatibility-and-Status-Programs#disks-with-their-own-boot-block),
  the address bits from 2 MiB up are not driven: a pointer past that
  reaches the lower address, as on the chips. Other programs' pointers
  reach all of chip memory.
- **Code.** The translator is told of each row D stores, so a program may
  blit over its own code, or new values into it.

## Start and finish

- **From the processor, all at once.** The processor's write of BLTSIZE
  runs the whole blit in memory before that instruction is done. BBUSY
  (DMACONR bit 14) still reads 1 for as long as the chips would take: the
  cycles a word of HRM Table 6-2 for the channels BLTCON0 uses, from 2 for
  D only to 4 for A, B, C and D, times the words and the lines, or 4 a line
  in line mode, at the colour clock of the running standard, rounded up to
  whole microseconds. A 400 line clear of 23 words, D only, reads busy for
  5 188 µs on PAL.
- **What the screen shows.** While a program has the display, the picture
  does not show such a blit all at once. The words it overwrites are kept,
  and a line the beam fetches reads each as it was until the blitter would
  have written it: one blit after the other, each word taking its cycles on
  the bus cycles that bitplane fetch and refresh leave. A game that redraws
  a buffer still on show, below the beam, looks as it should. The processor
  sees the blit done at once.
- **From the copper, a part at a time.** The copper's write of BLTSIZE only
  starts the blit. The boot processor's 1 kHz tick runs it on, whole rows
  of at most 4 096 words a tick in all, so a 64 by 1 024 word blit takes 16
  ticks; a tick in which the copper does not run goes on with it too.
  BBUSY reads 1 until it ends. A processor's write to the blitter
  meanwhile does not wait for it: a program waits for BBUSY first, as on an
  Amiga.
- **DMACON.** BLTEN and DMAEN are not looked at: a blit runs with them off.
  BLTPRI is only kept.
- **BZERO.** DMACONR bit 13 is set when every result word of the last blit
  was 0, with D on or off.
- **Interrupt request.** A finished blit sets BLIT, bit 6, in INTREQ, until
  a write to INTREQ clears it. A program that polls INTREQR sees it, and one
  that enables BLIT gets a
  [level 3 interrupt](Amiga-Hardware-Exceptions#hardware-interrupts). exec
  does not call the servers of the BLIT chain.
- **The copper waits.** The blitter registers lie below `$080`, so the
  copper needs CDANG to write them. While a blit it started runs, the
  [copper](Amiga-Hardware-Copper) waits before a MOVE to a blitter
  register, and at a WAIT or SKIP whose BFD bit, bit 15 of the second word,
  is clear, until the blit ends.

## OwnBlitter and WaitBlit

`OwnBlitter`, `DisownBlitter` and `WaitBlit` do nothing, though programs
can patch them as any library function. `WaitBlit` returns at once even
while a blit the copper started runs; a program that waits for one polls
BBUSY. There is one blitter for all programs, and a blit runs on the core
that wrote BLTSIZE without a lock, so `OwnBlitter` does not keep another
task's register writes out. `QBlit` and `QBSBlit` are not implemented.

## A copy

A copy of 64 lines of 320 pixels, one bitplane, both rectangles in chip
memory and as wide as the blit. `a2` holds the source, `a3` the
destination and `a6` GfxBase. The waits and the ownership are what an
Amiga needs.

```asm
_LVOWaitBlit        equ     -228
_LVOOwnBlitter      equ     -456
_LVODisownBlitter   equ     -462

copy:   jsr     _LVOOwnBlitter(a6)
        jsr     _LVOWaitBlit(a6)
        lea     $DFF000,a5
        move.l  #$09F00000,$040(a5)     ; BLTCON0: A and D, D = A; BLTCON1: 0
        move.l  #$FFFFFFFF,$044(a5)     ; BLTAFWM, BLTALWM
        move.l  a2,$050(a5)             ; BLTAPT
        move.l  a3,$054(a5)             ; BLTDPT
        move.w  #0,$064(a5)             ; BLTAMOD
        move.w  #0,$066(a5)             ; BLTDMOD
        move.w  #(64<<6)|20,$058(a5)    ; BLTSIZE: 64 lines of 20 words
        jsr     _LVOWaitBlit(a6)
        jsr     _LVODisownBlitter(a6)
        rts
```

## What is missing

- **Line mode.** A BLTSIZE write with bit 0 of BLTCON1 set does nothing: no
  memory, pointer, BZERO or BLIT changes.
- **The ECS size registers.** BLTCON0L, BLTSIZV and BLTSIZH are ignored,
  though the Agnus identity is an ECS one.
- **Time.** A blit takes no cycles from the beam, the bitplanes or the
  processor. The processor's blit is done in memory before its next
  instruction; the modelled pace on screen leaves out the processor's own
  bus cycles and sprite, audio and disk DMA. BBUSY's time leaves out the DMA it would compete with, BLTPRI and fill
  mode's extra cycles. BLIT is set when the blit is done in memory, not
  when BBUSY clears. The copper's blit runs at a pace of its own, not the
  chip's.

`common/hardware/custom_chips.cpp` passes the blitter the register writes,
shows BZERO and BBUSY and sets BLIT; `common/hardware/copper.cpp` starts
the copper's blits and waits for them; `tests/test_blitter.cpp` tests it.

Next: [the CIAs](Amiga-Hardware-CIA).
