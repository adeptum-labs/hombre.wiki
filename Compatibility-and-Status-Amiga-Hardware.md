# Programs on the Amiga hardware

What [Compatibility and status](Compatibility-and-Status) says about
programs that drive the Amiga's chips themselves: what they find today and
which of them run. [The Amiga hardware](Amiga-Hardware) describes how the
model works.

## What the model has today

Hombre models a first part of an ECS machine, PAL or NTSC after the screen
in front:

- The beam position, the chip identities and the time of day counters of
  both CIAs.
- Vertical blank servers, called once a frame.
- CIA timers.
- CIA-B's level 6 and the vertical blank's level 3 interrupt, for the
  program that enables them.
- The blitter's area mode.
- Paula's four channels, driven through the registers.
- A copper that can take the display over. It shows the background colour
  and low and high resolution bitplanes, scrolled and in overscan.
- Processor exceptions. A program's own trap handler, `tc_TrapCode`, gets
  them and returns with `RTE`. See
  [Processor exceptions](Amiga-Hardware-Exceptions).

There are no sprites, other interrupts or other DMA yet.
[What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet) lists
the rest.

## Programs that run on it

- SysInfo 4.4, its speed test included. [Performance](Performance) has its
  figures.
- Cracktros such as Fairlight's, from the shell or the Workbench. They want
  a PAL machine: pick a `PAL:` mode in ScreenMode first.

## Cracktros

Two cracktros, from Fairlight and Quartex, started from the shell on a PAL
machine. Both drive the display themselves.

| | |
|---|---|
| ![The Fairlight cracktro's picture](images/cracktro-fairlight.png) | ![The Fairlight cracktro's text](images/cracktro-fairlight-text.png) |
| Fairlight: the opening picture | Fairlight: the text that follows |
| ![The Quartex cracktro's release notes](images/cracktro-quartex.png) | ![The Quartex cracktro's member list](images/cracktro-quartex-members.png) |
| Quartex: the release notes | Quartex: the member list |

## See also

- [The copper](Amiga-Hardware-Copper) for how a program takes the display
  over.
- [The system](Compatibility-and-Status-System) for sound and the rest of
  the machine.
