<p align="center">
  <img src="images/logo.png" alt="Hombre OS" width="480">
</p>

**The Amiga experience, on a modern 64-bit PC.**

Hombre is an operating system for x86-64 PCs that is compatible with AmigaOS
and MorphOS. It boots through UEFI, puts a Workbench on the screen and runs
unmodified Amiga 68000 programs straight from real Amiga floppy images.

![The Hombre Workbench with drawers open and Clock running](images/workbench.png)

Put a Workbench 3.1 disk in DF0:, let its Startup-Sequence bring up the
Workbench and double-click Clock. That is the real Clock from the real disk,
running on an operating system written from scratch, with no Kickstart ROM
anywhere.

## Why Hombre

- **Your Amiga software, unmodified.** 68000 code is translated to x86-64
  as it runs.
- **Native, not emulated.** The AmigaOS libraries are written in C++ for
  the PC. A program that calls the system runs native code from that
  moment on.
- **Real Amiga disks.** ADF and DMS floppy images in DF0: to DF3:, and
  writable Amiga hard disk partitions you can boot from.
- **A Workbench you already know.** Drawers, icons, menus and the 3.1
  Preferences editors, with shaded windows, soft shadows and antialiased
  text.
- **A shell that feels like home.** HombreShell runs the 3.1 `C:` commands
  and your scripts.
- **A modern foundation.** A 64-bit kernel with UEFI boot and preemptive
  multitasking on all processor cores.
- **Free software.** GNU General Public License, version 3 or later.

<p align="center">
  <img src="images/calculator.png" alt="Calculator from the Extras disk" width="45%">
  <img src="images/shell.png" alt="HombreShell running Workbench 3.1 commands" width="45%">
</p>

Hombre is in early development and moves fast. The
[Feature tour](Feature-Tour) shows it in screenshots, and
[Compatibility and status](Compatibility-and-Status) says what runs today.

## Where to read

**See it and run it**

1. [Feature tour](Feature-Tour): the Workbench, programs, Preferences and
   disks in screenshots.
2. [Getting started](Getting-Started): build Hombre and boot your own
   Workbench disks in QEMU.
3. [Installation](Installation): put Hombre on a USB stick or CD, boot a PC
   from it and install it to a hard disk.
4. [Supported hardware](Supported-Hardware): what Hombre needs from a PC.

**Use it**

5. [HombreShell](HombreShell): commands, scripts, keys and console windows.
6. [System monitor](System-Monitor): F12 shows the machine, ends a hung
   program, swaps floppies, and sets the theme and the sound volume.

**What runs**

7. [Compatibility and status](Compatibility-and-Status): the programs,
   disks, screens and hardware that work today, and what comes next.
8. [Library coverage](Library-Coverage): how much of each AmigaOS library
   Hombre has.

**How it works inside**

9. [How it works](How-It-Works): the design in three diagrams, and how fast
   it is.
10. [The kernel](Kernel) and its [devices](Kernel-Devices): boot, memory,
    tasks, drivers, display and input.
11. [Multiple cores](Multiple-Cores): how single-processor Amiga programs
    stay correct on every core.
12. [The Amiga hardware](Amiga-Hardware): the chip model that demos and
    games find.
13. [Theme engine](Theme-Engine): how themes are built, and how to add one.
14. [Resource tracking](Resource-Tracking): what Hombre gives back when a
    program ends.
15. [Developer notes](Developer-Notes): the source, the tests and the tools.

## Where it is going

- Classic Amiga 680x0 applications in general, beyond the 68000.
- PowerPC programs, through a second translator beside the 68k one.
- The MorphOS programming interfaces beside those of AmigaOS.
- Native software alongside Amiga programs, on the same libraries.
- More real x86-64 machines. Today Hombre is developed and tested under
  KVM/QEMU.

## The name

Hombre was the codename of the next-generation Amiga chipset Commodore was
developing when it went bankrupt in 1994. The chipset was never released.
This operating system borrows its name.
