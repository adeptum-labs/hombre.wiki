# Programs on the Amiga hardware

Games, demos and cracktros drive the display through the chips themselves.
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
  PAL machine, which Hombre is from its start. Once an `NTSC:` screen in
  front has made it an NTSC one, a program whose display window reaches
  past the NTSC frame
  [gets PAL by itself](Amiga-Hardware-Display#pal-or-ntsc); for others,
  pick a `PAL:` mode in ScreenMode again first.
- From their own [boot block](#disks-with-their-own-boot-block): Toki, Gravity Force,
  Alcatraz's Odyssey demo and Sanity's Arte demo, with some glitches.
- From the shell, as [far as a race](#programs-that-take-the-machine-over):
  Lotus Esprit Turbo Challenge and Lotus Turbo Challenge 2.
- With a [View of their own](Amiga-Hardware-Copper#a-programs-own-view),
  made by graphics.library: the Bar Games hard disk installer, and
  Southampton's title picture with its scrolling text.
- With the AGA chip set picked on the
  [Hardware tab](System-Monitor#hardware): Andromeda's Nexus 7 demo.

## Disks with their own boot block

Many games come on a disk with no file system, only a boot block. Hombre
runs it, as a real Amiga does:

- A disk that also mounts as a volume starts from its boot block too when
  the boot block holds code with a valid checksum, never mentions
  `dos.library`, and the disk has no `S/Startup-Sequence`. Game loaders are
  made like that.
- DF0: counts as boot priority 5, so only a bootable hard disk partition
  with a higher priority boots instead. A disk in DF0: that cannot boot is
  passed over for a hard disk.
- The program starts on a PAL machine and owns the first megabyte. There is
  no DOS and no Workbench.
- In exec's `MemList` it sees only the free end of fast memory. The
  system's own data lies below it
  ([address map](Amiga-Hardware-Address-Map)).
- The boot block gets an open trackdisk.device request in A1 and SysBase in
  A6. Returning 0 with an address in A0 goes on there.
- DF0: to DF3: hold the disks given at boot. Swap them while the program
  runs with the [system monitor](System-Monitor-Disks) (F12), from
  images on a hard disk. A drive shows the change to the program, as a real
  one does.
- A loader of the program's own can read the floppy images through
  [disk DMA](Amiga-Hardware-Custom-Chips#disk-dma), and write them when the
  disk is [not write-protected](System-Monitor-Disks#writing-to-floppies),
  as with high score tables and saved games kept in AmigaDOS sectors.
- `TRAP`, `ILLEGAL` and the other processor exceptions go to the program's
  own vectors. As on a 68000, supervisor and user mode each have a stack
  pointer of their own.
- A program may load or unpack new code over old without flushing a cache,
  whether its own instructions, `CopyMem`, trackdisk.device, the disk DMA
  or the blitter write it.
- The [blitter's pointers](Amiga-Hardware-Blitter#the-data-path) wrap at
  2 MiB, as on the chips.
- When it ends, or stops on something Hombre does not do yet, the
  [sad disk](Getting-Started#when-nothing-can-start) stays and the serial
  log says why.

Input comes from the PC, as for every
[program that takes the machine over](#programs-that-take-the-machine-over).

This is early. **Toki** can be played. Sanity's **Arte** demo runs
through, with some small glitches: on one real laptop a small black patch
shows in the dark red spiral, and moving objects may show a step where a
new frame meets the old one. **Gravity Force** loads and plays in its
mission, race and dogfight modes, ships dying on the cave walls as they
should. Other such disks are untested, and USB gamepads are not read.

Gravity Force on Hombre, its menu and a race:

<p align="center">
  <img src="images/gravity-force-menu.png" alt="Gravity Force's menu" width="48%">
  <img src="images/gravity-force-race.png" alt="A race in Gravity Force" width="48%">
</p>

Toki on Hombre, its first stage:

<p align="center">
  <img src="images/toki-game.png" alt="Toki's first stage" width="48%">
  <img src="images/toki-enemy.png" alt="Toki jumping over an enemy" width="48%">
</p>

Alcatraz's Odyssey demo also runs from its boot block. Its first parts
show the logo, the scrolling asteroids and the story text:

<p align="center">
  <img src="images/odyssey-logo.png" alt="The Alcatraz logo" width="32%">
  <img src="images/odyssey-asteroids.png" alt="Odyssey's title in front of asteroids" width="32%">
  <img src="images/odyssey-planet.png" alt="Odyssey's story text over a planet" width="32%">
</p>

Arte on Hombre:

<p align="center">
  <img src="images/arte-corridor.png" alt="Arte's corridor, textured floor and ceiling" width="32%">
  <img src="images/arte-portrait.png" alt="Arte's portrait picture" width="32%">
  <img src="images/arte-planet.png" alt="Arte's textured planet" width="32%">
</p>
<p align="center">
  <img src="images/arte-star-tunnel.png" alt="Arte's star tunnel" width="32%">
  <img src="images/arte-plasma.png" alt="Arte's sine plasma" width="32%">
  <img src="images/arte-vector.png" alt="One of Arte's vector scenes" width="32%">
</p>

## Programs that take the machine over

A game started from AmigaDOS can drive the chips itself. It gets its
interrupts, and while it runs its own copper list or has the level 2
vector, the PC's input goes to the chips instead of to intuition:

- **Joystick in port 2:** the cursor keys; fire is Right Ctrl or Space. Once
  the program reads the joystick, these keys are the joystick alone and are
  no longer sent to it as keys. The
  [Hardware tab](System-Monitor#hardware) can switch the keyboard joystick
  off: they are then only keys, and port 2 is idle.
- **Mouse in port 1:** the mouse.
- **Keyboard, through CIA-A:** the keyboard, with a level 2 interrupt for
  the program that enables it.

F12 still opens the system monitor.

A program that has taken the machine over runs at the speed of the real
processor unless Maximum speed is ticked: a 68000 at the speed of
an A500, a 68020 at that of an A1200. Ticked, the processor's clock no
longer limits it, but code in chip RAM still waits for the chip bus.
[Processor speed](Processor-Speed) has the details.

The program's interrupts and exceptions are taken on a supervisor stack of
its own, not on its user stack, which a game may point at its data. Exec
gives a task that stack the first time it enters supervisor mode, as
large as the task's own stack, but at least 8 KiB and at most 64 KiB.

**Lotus Esprit Turbo Challenge** starts from its disk: the cracktro (left
click leaves it), the attract sequence, the options menu and a race with
its striped road. The dashboard, made of sprites, shows at the right of the
road: gear, speed, revs, fuel and position. It is a PAL game and finds a
PAL machine, as the Workbench screen is a PAL one. Its disk also runs a
command from AmigaDOS 1.3 written in BCPL.

<p align="center">
  <img src="images/lotus1-options.png" alt="Lotus Esprit Turbo Challenge's options menu" width="48%">
  <img src="images/lotus1-race.png" alt="A race in Lotus Esprit Turbo Challenge, with the dashboard" width="48%">
</p>

**Lotus Turbo Challenge 2** reaches its options menu and a race.

<p align="center">
  <img src="images/lotus2-options.png" alt="Lotus Turbo Challenge 2's options menu" width="48%">
  <img src="images/lotus2-race.png" alt="A race in Lotus Turbo Challenge 2" width="48%">
</p>

## What the model has today

Hombre models the OCS, ECS and AGA chip sets. The
[Hardware tab](System-Monitor#hardware) picks the one programs find from
the next start, ECS unless you pick another. Each chip set has all of the
one before it, and Hombre's own is AGA to programs. The machine starts as
a PAL one. It turns NTSC with an `NTSC:` screen in front, or when a
program that has the display clears BEAMCON0's PAL bit, which the OCS
chips lack. The model has:

- The beam position, the chip identities and the time of day counters and
  timers of both CIAs.
- Vertical blank servers, called once a frame.
- Interrupt levels 1 to 6, for the program that takes them over, with the
  keyboard, mouse and joystick on the chips.
- The blitter's area mode, fills included, and its line mode. From ECS on,
  big blits through `BLTSIZV` and `BLTSIZH`.
- Paula's four channels, driven through the registers, with their
  [audio interrupts](Amiga-Hardware-Paula#audio-interrupts).
- A copper that can take the display over, with the background colour,
  sprites and low and high resolution bitplanes, scrolled, in overscan, as
  dual playfields, in extra half bright and in hold and modify (HAM6, in
  low resolution).
- From ECS on, a display window placed with `DIWHIGH` and a border blanked
  with `BRDRBLNK`.
- Under AGA, a palette of 256 colours of 24 bits, seven and eight
  bitplanes, HAM8, super high resolution, wide fetches through `FMODE`,
  `BPLCON3` and `BPLCON4`, dual playfields of four planes each with
  `PF2OF`, extra half bright and hold and modify in every resolution, and
  sprites 16, 32 or 64 pixels wide in the resolution `SPRES` picks, in the
  border too.
- Sprite collisions: `CLXCON` and `CLXDAT`, with `CLXCON2` under AGA.
- Floppy disk DMA, reading and writing, for a boot block program or a
  program started from AmigaDOS that loads by the hardware, with the index
  pulse a track loader waits for. The drives turn at
  [Turbo or Normal speed](Amiga-Hardware-Custom-Chips#floppy-speed), as the
  Hardware tab picks.
- Processor exceptions, delivered to a program's own trap handler,
  `tc_TrapCode`, and ended with `RTE`. See
  [Processor exceptions](Amiga-Hardware-Exceptions).

There is no interlace or short frame and no `ADKCON` modulation yet, and
Intuition's own HAM screens are not decoded.
[What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet) lists
the rest, and [The Amiga hardware](Amiga-Hardware) describes how the model
works.

## Next

[The copper](Amiga-Hardware-Copper) shows how a program takes the display
over.
