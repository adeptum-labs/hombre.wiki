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

## The vision

- Compatibility with the AmigaOS and MorphOS programming interfaces: exec,
  dos, intuition, graphics and the rest of the familiar libraries.
- Unmodified Amiga 680x0 applications running through a built-in 68k CPU
  translation layer, alongside native software.
- A modern 64-bit foundation, built for today's hardware.
- Booting on real x86-64 machines and running under KVM/QEMU.
- PowerPC programs too. Planned: a PowerPC translator beside the 68k one,
  so PPC Amiga and MorphOS programs run the way 68k programs do today.

Hombre is in early development and moves fast. The
[Compatibility and status](Compatibility-and-Status) page says what runs
today.

## Start here

| Page | What you find there |
|---|---|
| [Feature tour](Feature-Tour) | The boot, the Workbench, Amiga programs, Preferences, the shell, disks and the window look, with screenshots. |
| [Getting started](Getting-Started) | What to install, how to build, and how to boot your Workbench disks. |
| [How it works](How-It-Works) | The design in four diagrams: the stack, the boot, the translator and the disks. |
| [Compatibility and status](Compatibility-and-Status) | What runs today and what comes next. |
| [Library coverage](Library-Coverage) | How much of each AmigaOS 3.9 library Hombre implements, in percent. |
| [Supported hardware](Supported-Hardware) | The processor, firmware, display, input and disks Hombre needs and drives. |
| [The kernel](Kernel) | What the kernel does and what data it keeps: boot hand-off, memory, the timer, tasks, devices and faults. |
| [Multiple cores](Multiple-Cores) | How Amiga tasks run on all cores, what still runs one at a time and what programs can notice. |
| [The scheduler](Scheduler) | Which task runs on which core, commands from `System()`, idle cores and how many tasks there can be. |
| [System monitor](System-Monitor) | F12: processor and memory use, tasks, hung programs and floppy swaps. |
| [Resource tracking](Resource-Tracking) | What Hombre gives back when a program ends or is ended. |
| [HombreShell](HombreShell) | Builtins, commands, keys, history and scrollback. |
| [Developer notes](Developer-Notes) | Make targets, tests, boot checks, the probe script and tracing. |

## The name

Hombre was the codename of the next-generation Amiga chipset Commodore was
developing when it went bankrupt in 1994. The chipset was never released.
This operating system borrows its name.
