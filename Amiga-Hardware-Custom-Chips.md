# The custom chip registers

Every custom chip register of [the Amiga hardware](Amiga-Hardware) that
does something today. Offsets are from `$DFF000`. "Kept" means that the
write is stored for the [copper](Amiga-Hardware-Copper), the
[display](Amiga-Hardware-Display) and the
[blitter](Amiga-Hardware-Blitter) to use.

Which registers there are follows the chip set picked on the
[Hardware tab](System-Monitor#hardware): OCS, ECS, AGA or Hombre, ECS by
default. Each has everything of the one before it, and Hombre's chips
answer programs as AGA's. "From ECS on" below means ECS, AGA and Hombre;
"under AGA" means AGA and Hombre.

## Read registers

- `$002` DMACONR: the bits DMACON set, bits 0 to 10; bit 13, BZERO, and
  bit 14, BBUSY, from the
  [blitter](Amiga-Hardware-Blitter-Timing#start-and-finish).
- `$004` VPOSR: `$8000` (long frame), the Agnus identity in bits 8 to 14,
  and bit 8 of the line in bit 0. The identity is `$00` (PAL) or `$10`
  (NTSC) under OCS, `$20` or `$30` under ECS and `$23` or `$33` under AGA.
  An ECS machine on PAL reads `$A000` on lines 0 to 255 and `$A001` on
  lines 256 to 312; on NTSC `$B000` and `$B001` up to line 262.
- `$006` VHPOSR: bits 0 to 7 of the line in the high byte, the horizontal
  position in the low byte.
- `$00A` JOY0DAT: the mouse counters, Y in the high byte and X in the low,
  for a
  [program that has taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over);
  else 0.
- `$00C` JOY1DAT: the joystick in port 2, from the cursor keys, for such a
  program; else 0, and 0 too while the
  [keyboard joystick](System-Monitor#hardware) is off.
- `$00E` CLXDAT: the
  [collisions](Amiga-Hardware-Display#sprite-collisions) found since the
  last read, with bit 15 set; the read clears them.
- `$010` ADKCONR: the bits ADKCON set, bits 0 to 14.
- `$016` POTGOR: `$FF00`, with bit 10 clear while the right mouse button
  is down.
- `$018` SERDATR: always `$3800`, an idle serial port.
- `$01A` DSKBYTR: bit 14 while a [disk transfer](#disk-dma) runs, with bit
  13 when DSKLEN asked for a write; no data byte.
- `$01C` INTENAR: the bits INTENA set, bits 0 to 14.
- `$01E` INTREQR: the bits INTREQ set, bits 0 to 14. The hardware sets bit
  5, VERTB, from the start of each frame and bit 6, BLIT, after each blit,
  both until INTREQ clears them; bit 3, PORTS, while CIA-A requests; bit
  13, EXTER, while CIA-B does; bits 7 to 10, AUD0 to AUD3, for
  [Paula's channels](Amiga-Hardware-Paula#audio-interrupts); and the disk's
  DSKBLK and DSKSYN.
- `$07C` DENISEID: `$00FC` under ECS and `$00F8` under AGA. Under OCS,
  whose Denise has no such register, `$FFFF`.

## Write registers

- `$020` to `$024` DSKPTH, DSKPTL, DSKLEN: the [disk DMA](#disk-dma)
  pointer and length; the second write of DSKLEN starts a read or a write.
  `$07E` DSKSYNC is the sync word a read waits for.
- `$02E` COPCON: kept; bit 1, CDANG, lets the copper write the registers
  below `$080`, under OCS only those from `$040` up.
- `$040` to `$074`, the BLT registers: kept for the
  [blitter](Amiga-Hardware-Blitter#the-registers); a write of BLTSIZE,
  `$058`, starts a blit. From ECS on there are `$05A` BLTCON0L, the
  minterm alone, and `$05C` BLTSIZV and `$05E` BLTSIZH, the height and the
  width of a blit of up to 32 768 lines of 2 048 words, which the write of
  BLTSIZH starts.
- `$080` to `$086` COP1LC, COP2LC: kept, a high and a low word each.
  `$088` and `$08A`, COPJMP1 and COPJMP2, are strobes: a jump when the
  copper writes them.
- `$08E`, `$090` DIWSTRT, DIWSTOP: kept. `$092`, `$094` DDFSTRT, DDFSTOP:
  kept, bits 2 to 7.
- `$1E4` DIWHIGH, from ECS on: the high bits of the
  [display window's](Amiga-Hardware-Display#the-window) edges, and under
  AGA their fine ones. It counts until DIWSTRT or DIWSTOP is written
  again.
- `$096` DMACON: with bit 15 set, bits 0 to 10 of the value are set; with
  bit 15 clear, they are cleared. `$09A` INTENA, `$09C` INTREQ and `$09E`
  ADKCON work the same, for bits 0 to 14.
- `$098` CLXCON: kept, for the
  [collisions](Amiga-Hardware-Display#sprite-collisions). `$10E` CLXCON2,
  under AGA: kept, bits 0, 1, 6 and 7; a write of CLXCON clears it.
- `$0A0` to `$0DA` AUD0 to AUD3 LC, LEN, PER, VOL and DAT: drive
  [Paula's channels](Amiga-Hardware-Paula#the-registers).
- `$0E0` to `$0F6` BPL1PT to BPL6PT: kept, a high and a low word each; the
  bitplane DMA moves them on. Under AGA `$0F8` to `$0FE`, BPL7PT and
  BPL8PT, too.
- `$100` to `$104` BPLCON0 to BPLCON2: kept. Under OCS BPLCON0 keeps only
  bits 8 to 15 and 1 to 3, and before AGA BPLCON1 only its low byte.
  `$108`, `$10A` BPL1MOD, BPL2MOD: kept, even.
- `$106` BPLCON3, from ECS on: under ECS only the border and genlock bits
  are kept, of which BRDRBLNK acts; under AGA all of it. `$10C` BPLCON4 and
  `$1FC` FMODE, under AGA: kept. After a reset BPLCON3 is `$0C00` and
  BPLCON4 `$0011`.
- `$120` to `$13E` SPR0PT to SPR7PT: kept; the sprite DMA moves them on.
- `$140` to `$17E` SPRxPOS, SPRxCTL, SPRxDATA, SPRxDATB: kept; a write of
  CTL disarms the sprite, one of DATA arms it.
- `$180` to `$1BE` COLOR00 to COLOR31: kept, 12 bits each. Under AGA they
  reach a palette of 256 colours of 24 bits: BPLCON3's bank, bits 13 to
  15, picks which 32 they write, and with its LOCT bit a write sets the low
  4 bits of each level; without it, both halves.
- `$1DC` BEAMCON0, from ECS on: kept, bits 0 to 12; bit 5, PAL, picks the
  standard while a program has the display. A
  [display window past the NTSC frame](Amiga-Hardware-Display#pal-or-ntsc)
  picks PAL without it. Under OCS the write is lost.

## What else to know

![Setting and clearing DMACON's bits](images/hardware-set-clear.svg)

- **Reads of 0.** All other registers read as 0 and ignore writes. So does
  a read register that is written, or a write register that is read, as on
  the chips.
- **The four control registers** only keep their bits, so a set followed
  by a clear reads back as it was, as programs that save and restore them
  need. Of the DMA bits, DMAEN, COPEN, BPLEN, SPREN, DSKEN and AUD0EN to
  AUD3EN act; the blitter runs without BLTEN. Enabled requests are
  delivered as
  [interrupts](Amiga-Hardware-Interrupts#hardware-interrupts), levels 1 to
  6, to the program that last wrote INTENA.
- **At boot** INTENA is `$602C`, or 0 for a boot block's program. From ECS
  on BEAMCON0 has its PAL bit set, as the machine starts as a PAL one.
  BPLCON3 and BPLCON4 are as after a reset and the other registers are 0.
  graphics.library then points COP1LC at its own copper list, `gb_copinit`,
  and sets DMAEN, BPLEN, COPEN, BLTEN and SPREN, as on an Amiga at the
  Workbench.
- **Between programs** the registers are not reset: bits one program
  leaves set in DMACON are still set for the next. There are three
  exceptions. A program that ends with the interrupts gives INTENA back as
  it was. One that ends with the copper gets COP1LC and COP2LC pointed
  back at the system's lists. One that ends with Paula's channels on has
  their DMA bits cleared.

[Address map and accesses](Amiga-Hardware-Address-Map#the-path-of-an-access)
shows how an access is cut into words.

## Disk DMA

![Reading a track with disk DMA](images/hardware-disk-dma.svg)

A program that starts from a disk's
[boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block)
has the four floppy drives to itself, as a game's own loader expects. A
program started from AmigaDOS that loads by the hardware finds the same
drives.

- CIA-B port B selects a drive, starts its motor, picks the side and steps
  the head. CIA-A port A gives the track 0, ready, write protect and disk
  change lines. A motor is ready at once.
- A track is made from the ADF image in the AmigaDOS MFM format.
- DSKPT, DSKLEN, DSKSYNC and ADKCON's WORDSYNC read it into chip memory,
  with DMAEN and DSKEN set. As on the Amiga, the second write of DSKLEN
  starts the read.
- With bit 14 of DSKLEN set the transfer is a write. The sectors in the MFM
  whose header and data checksums hold go into the image of the selected
  drive, for the track under the head, while its motor runs, and are then
  [saved](System-Monitor-Disks#writing-to-floppies). The rest of what was
  written is dropped.
- A write-protected disk holds the write protect line low and keeps its
  contents.
- The disk turns with the E clock, and a read takes the words as they pass
  the head: from where the disk is, or from behind the next sync word.
  DSKBLK is requested once the last of them has passed, about 32
  microseconds a word in Normal speed (see [floppy speed](#floppy-speed)),
  and the next read goes on from there. A read with WORDSYNC that finds no
  sync word on the track does not start. A write requests DSKBLK after 2
  microseconds a word.
- DSKSYN marks the sync word. DSKBYTR says only whether a transfer runs.
- A copper write of DSKLEN starts nothing.

### Floppy speed

The [Hardware tab](System-Monitor#hardware) sets the speed of the floppy
drives, Normal or Turbo, Turbo by default; the choice applies from the next
start.

- **Normal** is the real drive: a disk turns in 200 ms, and a loader that
  reads 600 sectors takes about 11 seconds.
- **Turbo** turns the disk 6 times faster, a revolution in about 33 ms,
  and the same loader takes about 2 seconds. The index pulse, the words
  passing the head, the sync search and DSKBLK all run 6 times faster
  together, so a loader sees a drive that is simply quicker.

The CIA timers and the beam keep their real speed in both modes, and a head
step is instant in both. Some loaders and copy protections rely on real
timing; Normal is there for them.

Next: [the copper](Amiga-Hardware-Copper), which writes these registers
for a program a frame at a time.
