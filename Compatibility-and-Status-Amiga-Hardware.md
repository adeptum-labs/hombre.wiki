# Programs on the Amiga hardware

These screenshots show two cracktros, from Fairlight and Quartex, started
from the shell on a PAL machine. Neither asks the system to draw: both
drive the display through the chips themselves, and Hombre's model of
those chips shows it.

<p align="center">
  <img src="images/cracktro-fairlight.png" alt="The Fairlight cracktro's picture" width="45%">
  <img src="images/cracktro-fairlight-text.png" alt="The Fairlight cracktro's text" width="45%">
</p>
<p align="center">
  <img src="images/cracktro-quartex.png" alt="The Quartex cracktro's release notes" width="45%">
  <img src="images/cracktro-quartex-members.png" alt="The Quartex cracktro's member list" width="45%">
</p>

## Programs that run on it

- SysInfo 4.4, its speed test included. [Performance](Performance) has its
  figures.
- Cracktros such as these, from the shell or the Workbench. They want a
  PAL machine: pick a `PAL:` mode in ScreenMode first.
- Lotus Esprit Turbo Challenge and Lotus Turbo Challenge 2, as
  [far as a race](Compatibility-and-Status-Programs#programs-that-take-the-machine-over).
- Toki, from its own
  [boot block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block).
- Sanity's Arte demo, from its boot block too, with some
  [glitches](Compatibility-and-Status-Programs#disks-with-their-own-boot-block).

## What the model has today

Hombre models a first part of an ECS machine, PAL or NTSC after the screen
in front:

- The beam position, the chip identities and the time of day counters and
  timers of both CIAs.
- Vertical blank servers, called once a frame.
- Interrupt levels 1 to 6, for the program that takes them over, with the
  keyboard, mouse and joystick on the chips.
- The blitter's area mode, fills included.
- Paula's four channels, driven through the registers.
- A copper that can take the display over, with the background colour,
  sprites and low and high resolution bitplanes, scrolled, in overscan, as
  dual playfields and in extra half bright.
- Floppy disk DMA, reading, for a boot block program.
- Processor exceptions, delivered to a program's own trap handler,
  `tc_TrapCode`, and ended with `RTE`. See
  [Processor exceptions](Amiga-Hardware-Exceptions).

There is no hold and modify, no sprite collisions, no other interrupts
and no other DMA yet.
[What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet) lists
the rest, and [The Amiga hardware](Amiga-Hardware) describes how the model
works.

## Next

[The copper](Amiga-Hardware-Copper) shows how a program takes the display
over.
