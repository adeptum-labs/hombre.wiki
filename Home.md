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
running on an operating system written from scratch.

## Why Hombre

- **Your Amiga software, unmodified.** 68000 code is translated to x86-64
  as it runs.
- **Native, not emulated.** The AmigaOS libraries are written in C++ for
  the PC. No Kickstart ROM is needed.
- **Real Amiga disks.** ADF and DMS floppy images in DF0: to DF3:, and
  writable Amiga hard disk partitions you can boot from.
- **A Workbench you already know.** Drawers, icons, menus and the 3.1
  Preferences editors.
- **A shell that feels like home.** HombreShell runs the 3.1 `C:` commands
  and your scripts.
- **A fresh look.** Shaded windows, soft shadows and antialiased text.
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

More pictures are in the [Feature tour](Feature-Tour).

## Where it is going

- Classic Amiga 680x0 applications in general, beyond the 68000.
- PowerPC programs, through a second translator beside the 68k one.
- The MorphOS programming interfaces beside those of AmigaOS.
- Native software alongside Amiga programs, on the same libraries.
- Booting on real x86-64 machines. Today Hombre runs under KVM/QEMU.

Hombre is in early development and moves fast. The
[Compatibility and status](Compatibility-and-Status) page says what runs
today.

## Start here

| Page | What you find there |
|---|---|
| [Feature tour](Feature-Tour) | The boot, the Workbench, Amiga programs, Preferences, the shell, disks and the window look, with screenshots. |
| [Getting started](Getting-Started) | What to install, how to build, and how to boot your Workbench disks. |
| [HombreShell](HombreShell) | Builtins, commands, keys, history and scrollback. |
| [System monitor](System-Monitor) | F12: processor and memory use, tasks, hung programs, floppy swaps and sound volume. |
| [Compatibility and status](Compatibility-and-Status) | What runs today and what comes next. |
| [Programs that run](Compatibility-and-Status-Programs) | The AmigaOS 3.1 programs and commands that run, the Startup-Sequence, the Workbench and the shell. |
| [The system](Compatibility-and-Status-System) | Processor, memory, multitasking, libraries, sound, disks and file systems, the system monitor and resource tracking. |
| [Display and input](Compatibility-and-Status-Display-and-Input) | Screens, fonts, pictures, windows, gadgets, preferences, keyboard and mouse. |
| [Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware) | What programs that drive the chips find, SysInfo and the cracktros. |
| [Library coverage](Library-Coverage) | How much of each AmigaOS 3.9 library Hombre implements, in percent. |
| [Supported hardware](Supported-Hardware) | The processor, firmware, display, input and disks Hombre needs and drives. |
| [Boot](Boot) | Booting by UEFI or legacy BIOS: the image, a USB stick, firmware settings and what to do when it fails. |

How Hombre is built:

| Page | What you find there |
|---|---|
| [How it works](How-It-Works) | The design in three diagrams: the stack, the boot and the translator. |
| [Performance](Performance) | SysInfo's speed test on Hombre, and how to read its figures. |
| [The Amiga hardware](Amiga-Hardware) | The chips Amiga programs find, and what is not modelled yet. |
| [Address map and accesses](Amiga-Hardware-Address-Map) | Where the hardware lies, the path of an access and what reads as zero. |
| [Video standard and beam](Amiga-Hardware-Video) | PAL and NTSC, how the standard changes, and the beam position. |
| [Custom chip registers](Amiga-Hardware-Custom-Chips) | Every custom chip register and what it does. |
| [The copper](Amiga-Hardware-Copper) | A program's copper list and the chip set's display. |
| [The blitter](Amiga-Hardware-Blitter) | Area mode blits and what is missing. |
| [The CIAs](Amiga-Hardware-CIA) | Address decoding, registers, time of day counters, port A and the interrupt mask. |
| [The Paula mixer](Amiga-Hardware-Paula) | The four-voice mixer behind audio.device, and the channels a program drives through the registers. |
| [Vertical blank servers](Amiga-Hardware-Vertical-Blank) | The VERTB chain, called once a frame. |
| [Processor exceptions](Amiga-Hardware-Exceptions) | A task's own trap handler, `tc_TrapCode`, and `RTE`; the level 3 and level 6 interrupts of a program. |
| [The kernel](Kernel) | The boot hand-off, memory, faults and the data the kernel keeps. |
| [Processor and tasks](Kernel-Processor) | Interrupts, time, the other cores and task switching. |
| [Devices](Kernel-Devices) | Drivers, display, input, disks and the system monitor's place. |
| [Multiple cores](Multiple-Cores) | How Amiga programs stay correct when tasks run on all cores. |
| [The scheduler](Scheduler) | Which task runs on which core, commands from `System()`, idle cores and how many tasks there can be. |
| [Resource tracking](Resource-Tracking) | What Hombre gives back when a program ends or is ended. |
| [Developer notes](Developer-Notes) | Make targets, tests, boot checks, the probe script and tracing. |

## The name

Hombre was the codename of the next-generation Amiga chipset Commodore was
developing when it went bankrupt in 1994. The chipset was never released.
This operating system borrows its name.
