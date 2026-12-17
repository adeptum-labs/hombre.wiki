# The blitter

On Hombre a program's blit is done before the instruction that started it
has finished, yet BBUSY stays set for as long as a real blitter would take.
A program that times its frame by its blits runs at the speed it does on
an Amiga. Only a big blit of more than 65 536 words
[runs on after it](Amiga-Hardware-Blitter-Timing#start-and-finish).

![The data path of a blit](images/hardware-blitter.svg)

The blitter copies and combines rectangles of words in chip memory and
draws lines. Hombre has its area mode, fills included, its
[line mode](#lines) and an ECS Agnus's big blits, `Blitter` in
`common/hardware/blitter.cpp`, for
programs that write its registers and for the
[copper](Amiga-Hardware-Copper). Hombre's own drawing does not use it:
graphics.library and Intuition draw in native code.

## The registers

Offsets are from `$DFF000`. All are write-only and read as 0.

- `$040` BLTCON0: A's shift in bits 12 to 15, the channels A, B, C and D
  in bits 11 to 8, the minterm in bits 0 to 7.
- `$042` BLTCON1: B's shift in bits 12 to 15, bit 1 descending, bit 0 line
  mode, bits 3 (IFE) and 4 (EFE) fill and bit 2 (FCI) its first bit. In
  line mode bit 6 is SIGN, bits 4, 3 and 2 SUD, SUL and AUL, and bit 1
  SING.
- `$044`, `$046` BLTAFWM, BLTALWM: the masks for the first and the last
  word of A's rows.
- `$048` to `$056` BLTCPT, BLTBPT, BLTAPT, BLTDPT: the addresses of C, B, A
  and D, a high and a low word each.
- `$058` BLTSIZE: the height in lines in bits 6 to 15, the width in words
  in bits 0 to 5. Writing it starts the blit.
- `$05A` BLTCON0L, with ECS chips or later: the minterm of BLTCON0 alone;
  its shift and channels stay.
- `$05C` BLTSIZV, with ECS chips or later: the height in lines of a big
  blit, in bits 0 to 14. A write of BLTSIZE sets it too.
- `$05E` BLTSIZH, with ECS chips or later: the width in words of a big
  blit, in bits 0 to 10. Writing it starts the blit. With OCS chips these
  three are ignored.
- `$060` to `$066` BLTCMOD, BLTBMOD, BLTAMOD, BLTDMOD: the modulos of C, B,
  A and D, in bytes.
- `$070` to `$074` BLTCDAT, BLTBDAT, BLTADAT: what C, B and A give while
  their channel is off.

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
  A big blit, started by BLTSIZH, is up to 2 048 words wide and 32 768
  lines high, a field of 0 the largest. Its height is the one BLTSIZV or
  BLTSIZE set last.
- **Pointers.** Bit 0 is ignored. After a blit an enabled channel's
  pointer is where the blit left it, a disabled one's unchanged.
- **Memory.** Blits reach chip memory only. A fetch from elsewhere, the
  hardware's addresses included, gives 0, and a write there reaches
  nothing. The pointers move all the same.
- **Wrap.** For a
  [boot block program](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block),
  the address bits from 2 MiB up are not driven: a pointer past that
  reaches the lower address, as on the chips. Other programs' pointers
  reach all of chip memory.
- **Code.** The translator is told of each row D stores, so a program may
  blit over its own code, or new values into it.

![How the blitter fills a row](images/hardware-blitter-fill.svg)

## Lines

With bit 0 of BLTCON1 set, a write of BLTSIZE draws a line. Its height is
the number of pixels, and its width is not used.

- **A pixel.** Each pixel reads the word at BLTCPT as C. A is BLTADAT
  through both masks, shifted right by BLTCON0's shift, and B is all ones
  or all zeros, by one bit of BLTBDAT, the pattern. The minterm's word is
  written back: the first pixel's to BLTDPT, each later one's to the word
  it read.
- **The error term.** BLTAPT holds it. While SIGN is clear, BLTAMOD is
  added and the pixel takes the sometimes step and the always step; while
  it is set, BLTBMOD is added and the pixel takes the always step alone.
  SIGN then follows bit 15 of the sum.
- **The octant.** SUD, SUL and AUL say which way each step goes, as in HRM
  Table 6-3. A step across moves the shift by one, and BLTCPT a word on as
  the shift wraps. A step to another row adds or subtracts BLTCMOD.
- **The pattern.** B's shift counts down a pixel at a time, so the 16 bits
  of BLTBDAT repeat along the line.
- **One pixel a row.** With SING only the first pixel of each row is set,
  for the outlines the area fill needs.
- **After the line.** The pointers, both shifts and SIGN stay as the line
  leaves them, so the next BLTSIZE draws on from there. BLTCON0's channel
  bits are not looked at. BZERO, chip memory and the wrap work as for a
  blit.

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

Next: [blitter timing and limits](Amiga-Hardware-Blitter-Timing) covers
when a blit starts and ends, what BBUSY shows meanwhile, and what is
missing.
