# Programs on the Amiga hardware

These screenshots show two cracktros, from Fairlight and Quartex, started
from the shell on a PAL machine. Neither asks the system to draw: both
drive the display through the chips themselves, and Hombre's model of
those chips shows it.

| | |
|---|---|
| ![The Fairlight cracktro's picture](images/cracktro-fairlight.png) | ![The Fairlight cracktro's text](images/cracktro-fairlight-text.png) |
| Fairlight: the opening picture | Fairlight: the text that follows |
| ![The Quartex cracktro's release notes](images/cracktro-quartex.png) | ![The Quartex cracktro's member list](images/cracktro-quartex-members.png) |
| Quartex: the release notes | Quartex: the member list |

## Programs that run on it

- SysInfo 4.4, its speed test included. [Performance](Performance) has its
  figures.
- Cracktros such as these, from the shell or the Workbench. They want a
  PAL machine: pick a `PAL:` mode in ScreenMode first.
- Toki, from its own [boot block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block).

## What the model has today

Hombre models a first part of an ECS machine, PAL or NTSC after the screen
in front:

- The beam position, the chip identities and the time of day counters and
  timers of both CIAs.
- Vertical blank servers, called once a frame.
- CIA-B's level 6 and the vertical blank's level 3 interrupt, for the
  program that enables them, and CIA-A's keyboard at level 2 for a boot
  block program.
- The blitter's area mode.
- Paula's four channels, driven through the registers.
- A copper that can take the display over, with the background colour and
  low and high resolution bitplanes, scrolled and in overscan.
- Floppy disk DMA, reading, for a boot block program.
- Processor exceptions, delivered to a program's own trap handler,
  `tc_TrapCode`, and ended with `RTE`. See
  [Processor exceptions](Amiga-Hardware-Exceptions).

There are no sprites, no other interrupts and no other DMA yet.
[What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet) lists
the rest, and [The Amiga hardware](Amiga-Hardware) describes how the model
works.

## Next

[The copper](Amiga-Hardware-Copper) shows how a program takes the display
over.
