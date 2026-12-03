# Programs on the Amiga hardware

Some programs drive the Amiga's chips themselves. Hombre models a first
part of an ECS machine for them. Part of
[Compatibility and status](Compatibility-and-Status); how the model works
is on [The Amiga hardware](Amiga-Hardware).

## What the model has today

The machine is PAL or NTSC after the screen in front. It has:

- the beam position, the chip identities and the time of day counters of
  both CIAs;
- vertical blank servers called once a frame;
- CIA timers;
- CIA-B's level 6 and the vertical blank's level 3 interrupt, for the
  program that enables them;
- the blitter's area mode;
- Paula's four channels driven through the registers;
- a copper that can take the display over, showing the background colour
  and low and high resolution bitplanes, scrolled and in overscan.

No sprites, other interrupts or other DMA yet.
[What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet)
lists the rest.

Processor exceptions go to a program's own trap handler, `tc_TrapCode`,
which returns with `RTE`. See
[Processor exceptions](Amiga-Hardware-Exceptions).

## Programs that run on it

SysInfo 4.4 runs on it, its speed test included, and so do cracktros such
as Fairlight's, from the shell or the Workbench. They want a PAL machine:
pick a `PAL:` mode in ScreenMode first.

## Cracktros on the Amiga hardware

Two cracktros, from Fairlight and Quartex, started from the shell on a PAL
machine. Both drive the display themselves through the
[Amiga hardware](Amiga-Hardware).

| | |
|---|---|
| ![The Fairlight cracktro's picture](images/cracktro-fairlight.png) | ![The Fairlight cracktro's text](images/cracktro-fairlight-text.png) |
| Fairlight: the opening picture | Fairlight: the text that follows |
| ![The Quartex cracktro's release notes](images/cracktro-quartex.png) | ![The Quartex cracktro's member list](images/cracktro-quartex-members.png) |
| Quartex: the release notes | Quartex: the member list |
