# Compatibility and status

Hombre is in early development, and it already does real work: it boots a
stock AmigaOS 3.1 Workbench disk through its Startup-Sequence, runs its
commands and puts its programs on a Workbench desktop.

These pages list what runs today. This one sums them up and says where
the project goes next.

## The pages

| Page | What runs today |
|---|---|
| [Programs that run](Compatibility-and-Status-Programs) | The AmigaOS 3.1 programs and commands that run, the Startup-Sequence, what happens to other programs, the Workbench and the shell. |
| [The system](Compatibility-and-Status-System) | Processor, memory, multitasking, multiple cores, libraries, sound, disks, file systems and drives, the system monitor and resource tracking. |
| [Display and input](Compatibility-and-Status-Display-and-Input) | Screens, fonts, deep bitmaps, pictures, windows, requesters, gadgets, BOOPSI, preferences, the keyboard and the mouse. |
| [Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware) | What programs that drive the chips themselves find, SysInfo and the cracktros, with screenshots. |

## At a glance

| Area | Today |
|---|---|
| Programs | Programs from the AmigaOS 3.1 Workbench, Extras and Install disks, and the `C:` commands. A program that needs a library call Hombre does not have yet is stopped, and the log names the call. |
| Processor | x86-64, up to 32 cores, running 68000 programs through a translator. |
| Libraries | Most Kickstart ROM libraries are native. A 68000 library in `LIBS:` runs like a program. See [Library coverage](Library-Coverage). |
| Disks | ADF, DMS and HDF images. OFS and FFS, read and written on hard disk partitions, read-only on floppies. |
| Screens | Every standard PAL and NTSC mode up to 256 colours, and PC and widescreen modes up to 3840x2160 in 24-bit. |
| Amiga hardware | A first part of an ECS machine: beam, CIAs, copper, bitplanes, the blitter's area mode, Paula and two interrupts. No sprites yet. |
| Where it runs | QEMU with KVM. See [Supported hardware](Supported-Hardware). |

## What comes next

- **More programs.** Every library call that is added lets more Amiga
  software run.
- **More of the Workbench.** View By and Format Disk are still ghosted,
  and the Icons menu works on one icon at a time.
- **More of the 680x0 family.** The translator covers the 68000 today. The
  goal is classic Amiga 680x0 applications in general.
- **PowerPC programs.** Planned: a PowerPC translator beside the 68k one,
  so PPC Amiga and MorphOS programs run the way 68k programs do today.
  Hombre itself stays an x86-64 operating system.
- **MorphOS interfaces.** Compatibility with the MorphOS programming
  interfaces is a goal next to AmigaOS compatibility.
- **More of the Amiga hardware.** Planned: the rest of the custom chips
  and expansion boards emulated, so more programs that use the hardware
  directly run too.
  [The Amiga hardware](Amiga-Hardware#what-is-not-modelled-yet) lists what
  is missing today.
- **Real machines.** Booting on real x86-64 PCs is a goal. The drivers
  have been tested in QEMU only.
- **Writable floppies.** Floppies stay read-only for now. The writer the
  hard disks use can write them back too.
- **Native software.** Amiga programs and native x86-64 programs side by
  side, on the same libraries.

## Found something?

Try your favourite program and see how far it gets. The
[Developer notes](Developer-Notes) explain how to probe a command and how
to log every library call it makes. The source is in the
[project repository](https://github.com/adeptum-labs/hombre).
