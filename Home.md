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

## See it in action

| | |
|---|---|
| ![Calculator from the Extras disk](images/calculator.png) | ![HombreShell running Workbench 3.1 commands](images/shell.png) |
| Calculator from the AmigaOS 3.1 Extras disk | The 3.1 `C:` commands in HombreShell |
| ![Palette Preferences](images/palette.png) | ![The Workbench in new colours](images/palette-applied.png) |
| Palette from the Extras disk | The Workbench in the colours it set |
| ![HDToolBox with the hard disk](images/hdtoolbox.png) | ![Two HombreShell windows](images/two-shells.png) |
| HDToolBox from the Install disk, with the hard disk | Two shells side by side |

The [Feature tour](Feature-Tour) has more.

## Where it is going

- Classic Amiga 680x0 applications in general, beyond the 68000.
- PowerPC programs, through a second translator beside the 68k one.
- The MorphOS programming interfaces beside those of AmigaOS.
- Native software alongside Amiga programs, on the same libraries.
- Booting on real x86-64 machines. Today Hombre runs under KVM/QEMU.

Hombre is in early development and moves fast.
[Compatibility and status](Compatibility-and-Status) says what runs today.

## Start here

| Page | Read it to |
|---|---|
| [Feature tour](Feature-Tour) | See the Workbench, programs, Preferences, shell and disks in screenshots. |
| [Getting started](Getting-Started) | Build Hombre and boot your own Workbench disks. |
| [HombreShell](HombreShell) | Learn the builtins, commands, keys and console windows. |
| [System monitor](System-Monitor) | Use F12 to watch the machine, end a hung program or swap floppies. |
| [Compatibility and status](Compatibility-and-Status) | Find out what runs today, with pages on [programs](Compatibility-and-Status-Programs), [the system](Compatibility-and-Status-System), [display and input](Compatibility-and-Status-Display-and-Input) and [programs that drive the chips](Compatibility-and-Status-Amiga-Hardware). |
| [Library coverage](Library-Coverage) | Count, library by library, the AmigaOS 3.9 functions Hombre has. |
| [Supported hardware](Supported-Hardware) and [Boot](Boot) | Check what Hombre needs from a PC, and boot it by UEFI or BIOS. |
| [Installation](Installation) | Make a USB stick or CD, put Amiga disks on it and install to a hard disk. |

How it is built:

| Page | Read it to |
|---|---|
| [How it works](How-It-Works) | See the design in three diagrams: the stack, the boot and the translator. |
| [Performance](Performance) | Read SysInfo's speed test on Hombre. |
| [The Amiga hardware](Amiga-Hardware) | Meet the chip model that demos and SysInfo find, register by register. |
| [The kernel](Kernel) | Follow the boot hand-off, memory, faults, [tasks](Kernel-Processor) and [devices](Kernel-Devices). |
| [Multiple cores](Multiple-Cores) and [The scheduler](Scheduler) | Learn how single-processor Amiga programs stay correct on every core. |
| [Resource tracking](Resource-Tracking) | See what Hombre gives back when a program ends or is ended. |
| [Developer notes](Developer-Notes) | Run the tests and boot checks, probe a command and trace it. |

## The name

Hombre was the codename of the next-generation Amiga chipset Commodore was
developing when it went bankrupt in 1994. The chipset was never released.
This operating system borrows its name.
