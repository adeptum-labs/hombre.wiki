<p align="center">
  <img src="images/logo.png" alt="Hombre OS" width="480">
</p>

**The Amiga experience, on a modern 64-bit PC.**

Hombre is an operating system for x86-64 PCs that is compatible with AmigaOS
and MorphOS. It boots through UEFI, puts a Workbench on the screen and runs
unmodified Amiga 68000 and 68020 programs straight from real Amiga floppy
images.

![The Hombre Workbench with drawers open and Clock running](images/workbench.png)

Put a Workbench 3.1 disk in DF0:, let its Startup-Sequence bring up the
Workbench and double-click Clock. That is the real Clock from the real disk,
running on an operating system written from scratch, with no Kickstart ROM
anywhere.

## Why Hombre

- **Your Amiga software, unmodified.** 68000 and 68020 code is translated
  to x86-64 as it runs.
- **Native, not emulated.** The AmigaOS libraries are written in C++ for
  the PC. A program that calls the system runs native code from that
  moment on.
- **Real Amiga disks.** ADF, ADZ and DMS floppy images in DF0: to DF3:, and
  writable Amiga hard disk partitions you can boot from. What you write to
  an ADF can be saved into it. LHA and LZX archives mount as
  [disks of their own](Archive-Volumes), with nothing unpacked.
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

Each page is short. The longer subjects have a parent page that links to
its parts, and the sidebar shows them all.

**See it and run it**

1. [Feature tour](Feature-Tour): the Workbench, programs and disks in
   screenshots.
2. [Getting started](Getting-Started): build Hombre and boot your own
   Workbench disks in QEMU.
3. [Installation](Installation): put Hombre on a USB stick or CD and boot
   a PC from it. Then [install it to a hard disk](Installation-Hard-Disk).
   [Boot](Boot) has the firmware settings and what to do when a boot
   stops.
4. [Supported hardware](Supported-Hardware): what Hombre needs from a PC.

**Use it**

5. [Preferences](Preferences): the 3.1 Preferences editors and the screen
   modes.
6. [HombreShell](HombreShell): commands, scripts and keys, and the
   [console windows](Console-Windows) of other programs.
7. [System screen](System-Monitor): F12 shows the machine and ends a hung
   program. It also swaps [floppies](System-Monitor-Disks), mounts
   [LHA and LZX archives](Archive-Volumes), sets the
   [theme and the sound volume](System-Monitor-Settings), picks the
   [processor and the chip set](System-Monitor#hardware) programs find,
   OCS, ECS, AGA or Hombre, and shows the
   [chip set figures](System-Monitor-Chip-Set-Figures). Its network
   settings are under [Networking](Networking). With the
   [development link](Development-Link), a PC drives Hombre over the
   network, can type, move the mouse and work the joysticks for it, and saves
   screenshots of it. On a PC with much memory, see what Hombre does with the
   [memory above 2 GB](High-Memory), and how a program gets
   [private memory](Private-Memory) there.

**What runs**

8. [Compatibility and status](Compatibility-and-Status): what works today
   and what comes next, with pages for the
   [programs](Compatibility-and-Status-Programs), the
   [system](Compatibility-and-Status-System) and
   [programs that drive the chips](Compatibility-and-Status-Amiga-Hardware).
9. [Library coverage](Library-Coverage): how much of each AmigaOS library
   Hombre has, and the [functions still missing](Library-Coverage-Missing).

**How it works inside**

10. [How it works](How-It-Works): the design in three diagrams,
    [how fast it is](Performance) and [processor speed](Processor-Speed).
11. [The kernel](Kernel): the hand-off, memory and faults, with pages for
    the [processor and tasks](Kernel-Processor), the
    [devices](Kernel-Devices) and the [display](Kernel-Display).
12. [Multiple cores](Multiple-Cores): how single-processor Amiga programs
    stay correct on every core, with [the scheduler](Scheduler) and
    [wait loops](Multiple-Cores-Wait-Loops).
13. [The Amiga hardware](Amiga-Hardware): the chip model that demos and
    games find, a page for each part, registers included.
14. [Theme engine](Theme-Engine): how to add a theme, with a
    [theme.json reference](Theme-Engine-Reference) and pages on skins,
    pictures, the build and the internals.
15. [Resource tracking](Resource-Tracking): what Hombre gives back when a
    program ends.
16. [Developer notes](Developer-Notes): the source, the tests and the
    tools, and what the [boot checks](Developer-Notes-Boot-Checks) cover.

## Where it is going

- Classic Amiga 680x0 applications in general, beyond the 68000 and 68020.
- PowerPC programs, through a second translator beside the 68k one.
- The MorphOS programming interfaces beside those of AmigaOS.
- Native software alongside Amiga programs, on the same libraries.
- More real x86-64 machines. Today Hombre is developed and tested under
  KVM/QEMU.

## The name

Hombre was the codename of the next-generation Amiga chipset Commodore was
developing when it went bankrupt in 1994. The chipset was never released.
This operating system borrows its name.
