# Compatibility and status

Hombre is in early development, and it already does real work. It boots a
stock AmigaOS 3.1 Workbench disk through its Startup-Sequence, runs its
commands, puts its programs on a Workbench desktop, and plays at least one
game from its own boot block.

## At a glance

- **Programs:** those of the AmigaOS 3.1 Workbench, Extras and Install
  disks listed on [Programs that run](Compatibility-and-Status-Programs),
  and the `C:` commands. Others may well run.
- **Processor:** 68000 and 68020 programs, translated to x86-64, on up to
  32 cores. A disk with its own boot block gets a plain 68000. A program
  that takes the machine over runs at the real processor's speed by
  default ([processor speed](Processor-Speed)).
- **Libraries:** most Kickstart ROM libraries are native. A 68000 library
  in `LIBS:` runs like a program. See [Library coverage](Library-Coverage).
- **Disks:** ADF, DMS and HDF images, and real SATA, IDE, NVMe and USB disks.
  OFS and FFS, read and written on hard disk partitions and on
  [floppy images that can be saved](System-Monitor-Disks#writing-to-floppies).
  LHA and LZX archives mount as [volumes of their own](Archive-Volumes).
- **Screens:** every standard PAL and NTSC mode up to 256 colours, and PC
  and widescreen modes up to 3840x2160 in 24-bit.
- **Amiga hardware:** a model of the OCS, ECS and AGA chip sets on a PAL
  machine, for programs that drive the chips themselves.
- **Network:** wired and [WiFi](Networking#wifi), with a
  `bsdsocket.library` of Hombre's own. The driver for the Intel Wi-Fi 6
  AX200 has not yet been tried on a real card.
- **Where it runs:** QEMU with KVM. See
  [Supported hardware](Supported-Hardware).

The details are on three pages:

- [Programs that run](Compatibility-and-Status-Programs): the AmigaOS 3.1
  programs and commands, other programs, the Workbench and the shell.
- [The system, display and input](Compatibility-and-Status-System):
  memory, multitasking, libraries, sound, disks, screens, windows and
  input.
- [Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware):
  games, demos and cracktros that drive the chips, boot block disks, and
  what the model gives them, with screenshots.

## What comes next

- **More programs.** Every library call added lets more software run.
- **More of the Workbench.** Format Disk does not format yet, and the Icons
  menu acts on the icons selected in one window, where Workbench 3.1 also
  takes those selected in others.
- **More of the 680x0 family.** The translator covers the 68000 and
  68020 today.
- **PowerPC programs and MorphOS interfaces.** A PowerPC translator beside
  the 68k one is planned. Hombre itself stays an x86-64 operating system.
- **More of the Amiga hardware:** the rest of the custom chips and
  expansion boards.
  [What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet)
  lists what is missing.
- **Real machines.** One laptop boots from a USB stick and runs Toki and
  the Arte demo; more machines are to follow.
- **Native software,** side by side with Amiga programs on the same
  libraries.

## Found something?

Try your favourite program and see how far it gets. The
[Developer notes](Developer-Notes) show how to probe a command and log
every library call it makes. The source is in the
[project repository](https://github.com/adeptum-labs/hombre).
