# How it works

Hombre is built on one idea: **translate the program, not the operating
system.**

An Amiga program is 68000 code, so Hombre translates it to x86-64 code. But
the operating system the program talks to does not need translating.
Hombre's AmigaOS libraries are written in C++ and compiled for the PC. The
moment a program calls the system, it runs native code.

This page explains the design in four pictures.

## The stack

![The Hombre stack](images/stack.svg)

From the bottom up:

- **Hardware.** An x86-64 PC, or QEMU/KVM, started by UEFI firmware.
- **The Hombre kernel.** A 64-bit kernel that owns the machine: memory,
  the timer, tasks, USB keyboard and mouse, the disk and the screen.
- **The native AmigaOS libraries.** exec, dos, intuition, graphics, layers,
  gadtools, icon, workbench, utility, keymap, version and timer.device.
  They offer the interfaces Amiga software expects, and they keep their
  data in the layout Amiga software expects.
- **Programs.** Amiga programs run through the 68k translator. Native
  programs, such as HombreShell and the Workbench desktop, call the
  libraries directly.

The dashed boxes show planned work: a PowerPC translator beside the 68k
one, so PPC Amiga and MorphOS programs run the way 68k programs do today.
Hombre itself stays an x86-64 operating system.

## From power-on to the Workbench

![The boot path](images/boot-path.svg)

1. **UEFI firmware** starts the Hombre loader from the boot disk, like any
   modern operating system.
2. **The loader** reads the kernel, prepares memory for 64-bit mode and
   passes on what the firmware knows: the memory map and the screen.
3. **The kernel** shows the splash, takes over the processor, starts a
   1000 Hz timer and brings up multitasking, the USB keyboard and mouse,
   and the disk. The splash's progress bar fills as it goes.
4. **The disks** are found: the floppy in DF0: is unpacked if it is a DMS
   archive and its Amiga volume mounted, and every hard disk's partitions
   are mounted. The boot volume is the one with the highest boot priority,
   the floppy counting as 5.
5. **The Startup-Sequence** runs in HombreShell, as on an Amiga: its
   Amiga programs, `C:Version` first, run through the 68k translator.
6. **The desktop** is ready: the Startup-Sequence's `LoadWB` brings up the
   Workbench, and `EndCLI` closes the shell.

If something is missing, Hombre says so. Without a disk, or with a disk it
cannot read, it logs the reason and carries on.

## How an Amiga program runs

![How an Amiga program runs](images/program-flow.svg)

1. **Load.** Hombre loads the program file from the floppy into Amiga
   memory, the way AmigaDOS does.
2. **Translate.** The translator takes the next block of 68000
   instructions and writes x86-64 code that does the same thing. A block is
   a short straight run of code, up to the next branch or call.
3. **Run.** The x86-64 code runs on your processor. Translated blocks are
   kept, so a loop is translated once and then runs as native code.
4. **Call the system.** When the program calls a library, for example
   `OpenLibrary` or `OpenWindow`, the call goes straight into Hombre's C++
   code. The 68000 registers carry the arguments, as the AmigaOS calling
   convention says, and the result comes back in D0.

What this gives you:

- **Unmodified programs.** The program sees a 68000 processor and the
  AmigaOS libraries it expects, so it needs no patches.
- **Native system code.** Window drawing, file access, memory management
  and multitasking are compiled C++, not translated 68000 code.
- **No ROM image.** Hombre does not load or translate a Kickstart ROM.
- **A safety net.** Every memory access of a translated program is checked.
  A program that reads or writes where it should not is stopped, and the
  shell stays up for the next command.

A program may also bring its own 68000 libraries. A library opened from
the disk's `LIBS:` drawer is loaded and translated like the program itself.

### Planned: PowerPC programs

The same design leaves room for a second translator. Planned: a PowerPC
translator beside the 68k one, so PPC Amiga and MorphOS programs run the
way 68k programs do today. Their system calls would land in the same native
libraries.

## Multitasking

Hombre's exec runs tasks preemptively. Each task gets a time slice of 4
milliseconds and its own stack with a guard page. There is no fixed number
of tasks: memory decides. Signals, message ports, semaphores, devices and
timer.device work across tasks, as on an Amiga.

That is why Clock keeps ticking while you type in the shell, why `Run`
puts a command in the background, and why each `NewShell` window works on
its own.

On a PC with several cores, the tasks of the highest ready priority run at
the same moment, one on each core. Their translated code runs side by side,
while the native libraries run on one core at a time. `Forbid` and `Disable`
still stop every other task. A core with nothing to run sleeps, so an idle
machine costs the host little. See [Multiple cores](Multiple-Cores).

## Disks and volumes

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- QEMU hands each disk image to Hombre as a small disk. The kernel reads
  it, unpacks it if it is a DMS archive and mounts the OFS or FFS volume
  inside.
- The floppy images are attached read-only. Hombre never changes them.
- Hard disks come from virtio, SATA or NVMe. The kernel finds the Amiga
  partitions on each: an RDB at the start of the disk, or inside an MBR or
  GPT partition. Each partition becomes a drive, DH0: and on, read and
  written through a block cache shared by the whole disk.
- The same disks are units of `scsi.device`, through the same cache, so
  tools such as HDToolBox see them as an Amiga would see a SCSI disk. A
  unit covers only the part of a disk that belongs to the Amiga.
- The Ram Disk is a volume that lives in memory, the place for `T:` and
  `ENV:`.
- dos gives every volume and drive its AmigaDOS name, so `DF0:`,
  `Workbench3.1:`, `SYS:`, `C:` and `RAM:` work in the shell, on the
  Workbench and inside Amiga programs.

## The screen

Hombre opens a 640x400 Workbench screen in 256 colours. Amiga programs draw
into Amiga-style bitmaps through graphics.library. Intuition gives every
window its own bitmap and composes the screen from back to front, shadows
included. The result goes to the PC's framebuffer.

## Want the details?

The [kernel](Kernel) page says what the kernel does and what data it
keeps. The [Developer notes](Developer-Notes) page has the boot sequence
step by step, the source layout and the test suites.
