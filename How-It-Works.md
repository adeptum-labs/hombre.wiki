# How it works

Hombre is built on one idea: **translate the program, not the operating
system.**

An Amiga program is 68000 code, so Hombre translates it to x86-64 code. The
operating system the program talks to needs no translating: Hombre's
AmigaOS libraries are written in C++ and compiled for the PC. The moment a
program calls the system, it runs native code.

## The stack

![The Hombre stack](images/stack.svg)

The libraries offer the interfaces Amiga software expects, and keep their
data in the layout it expects. Native programs, such as HombreShell and the
Workbench desktop, call them directly.

The dashed boxes are planned work: a PowerPC translator beside the 68k one,
so that PPC Amiga and MorphOS programs run the way 68k programs do today.
Their system calls would land in the same native libraries.

## From power-on to the Workbench

![The boot path](images/boot-path.svg)

Hard disk partitions are mounted beside the floppy. Hombre boots from the
volume with the highest boot priority, and the floppy in DF0: counts as 5.
The shell runs that volume's `S:Startup-Sequence`. On the Workbench 3.1
disk it ends with `LoadWB` and `EndCLI`, which bring up the Workbench and
close the shell.

Without a disk, or with a disk it cannot read, Hombre logs the reason and
carries on. [The kernel](Kernel#the-hand-off-from-the-loader) has the boot
step by step.

## How an Amiga program runs

![How an Amiga program runs](images/program-flow.svg)

- **Blocks.** The translator works a block at a time: a short straight run
  of 68000 code, up to the next branch or call. A block is kept once
  translated, so a loop is translated once and then runs as native code.
- **Library calls.** A call such as `OpenLibrary` or `OpenWindow` goes
  straight into Hombre's C++ code. The 68000 registers carry the arguments,
  as the AmigaOS calling convention says, and the result comes back in D0.
- **Libraries from disk.** A library opened from the disk's `LIBS:` drawer
  is loaded and translated like the program itself.
- **A safety net.** Every memory access of a translated program is checked.
  A program that reads or writes outside Amiga memory is stopped, and the
  shell stays up for the next command.

The program sees a 68000 processor and the AmigaOS libraries it expects, so
it needs no patches. Hombre loads no Kickstart ROM.

## The Amiga hardware

Some programs read the hardware instead of asking the system. The addresses
from `$A00000` to `$FFFFFF` are not memory: an access there calls a model of
an ECS Amiga's chips, PAL or NTSC after the screen in front, written in C++, directly from translated code on
whichever core runs the program. All other memory accesses only pay for the
range check. [The Amiga hardware](Amiga-Hardware) has the address map, every
register and what is not modelled yet.

## Multitasking

Hombre's exec runs tasks preemptively, in time slices of 4 milliseconds.
Signals, message ports, semaphores, devices and timer.device work across
tasks, as on an Amiga. That is why Clock keeps ticking while you type in
the shell, why `Run` puts a command in the background, and why each
`NewShell` window works on its own.

On a PC with several cores, tasks run at the same moment, one on each core.
[Multiple cores](Multiple-Cores) shows how Amiga programs stay correct
there, and [The scheduler](Scheduler) which task runs where.

## Disks and volumes

- QEMU hands each floppy image to Hombre as a small disk. The kernel reads
  it, unpacks it if it is a DMS archive and mounts the OFS or FFS volume
  inside. The images are attached read-only.
- Hard disks come from virtio, SATA or NVMe. The kernel finds the Amiga
  partitions on each: an RDB at the start of the disk, or inside an MBR or
  GPT partition. Each partition becomes a drive, DH0: and on, read and
  written through a block cache shared by the whole disk.
- The same disks are units of `scsi.device`, so tools such as HDToolBox see
  them as an Amiga would see a SCSI disk. A unit covers only the part of a
  disk that belongs to the Amiga.
- The Ram Disk is a volume that lives in memory, the place for `T:` and
  `ENV:`.
- dos gives every volume and drive its AmigaDOS name, so `DF0:`,
  `Workbench3.1:`, `SYS:`, `C:` and `RAM:` work in the shell, on the
  Workbench and inside Amiga programs.

## The screen

Hombre opens a 640x400 Workbench screen in 256 colours. Amiga programs draw
into Amiga-style bitmaps through graphics.library. Intuition gives every
window its own bitmap and composes the screen from back to front, shadows
included. What a program draws straight into the screen's bitmap stays: it
goes to the window it shows in, which keeps it when it moves. The result
goes to the PC's framebuffer. A program that writes into the front
screen's planes itself is shown too: the kernel compares the planes with
a copy of what it drew, a few rows every millisecond, and draws the rows
that changed.

## Want the details?

[The kernel](Kernel) says what the kernel does and what data it keeps. The
[developer notes](Developer-Notes) have the source layout and the tests.
