# How it works

Hombre is built on one idea: **translate the program, not the operating
system.**

An Amiga program is 68000 code, so Hombre translates it to x86-64 code.
The operating system it talks to needs no translating: Hombre's AmigaOS
libraries are written in C++ and compiled for the PC. The moment a program
calls the system, it runs native code.

## The stack

![The Hombre stack](images/stack.svg)

The libraries offer the interfaces Amiga software expects and keep their
data in the layout it expects. Native programs, such as HombreShell and
the Workbench desktop, call them directly.

The dashed boxes are planned: a PowerPC translator beside the 68k one, so
that PPC Amiga and MorphOS programs run the way 68k programs do today,
their system calls landing in the same native libraries.

## From power-on to the Workbench

![The boot path](images/boot-path.svg)

Hard disk partitions are mounted beside the floppy, and Hombre boots from
the volume with the highest boot priority; the floppy in DF0: counts as 5.
The shell runs that volume's `S:Startup-Sequence`, which on the Workbench
3.1 disk ends with `LoadWB` and `EndCLI`: up comes the Workbench, and the
shell closes.

With no disk it can start, Hombre shows the
[sad disk](Getting-Started#when-nothing-can-start), and the log says why.
[The kernel](Kernel#the-hand-off-from-the-loader) has the boot step by
step.

## How an Amiga program runs

![How an Amiga program runs](images/program-flow.svg)

- **Blocks.** The translator works a block at a time: a short straight run
  of 68000 code, up to the next branch or call. A block is kept once
  translated, so a loop is translated once and then runs as native code.
- **Code that changes.** A program may patch its own instructions or load
  new code over old, without flushing a cache. The translator watches for
  writes into code it has translated and translates those blocks again.
  A dropped block's other words are watched no longer, unless another block
  holds them, so a program that patches its code every frame stays fast.
- **Library calls.** A call such as `OpenLibrary` or `OpenWindow` goes
  straight into Hombre's C++ code. The 68000 registers carry the arguments
  as the AmigaOS calling convention says, and the result comes back in D0.
- **Libraries from disk.** A library opened from `LIBS:` is loaded and
  translated like the program itself.
- **A safety net.** Every memory access of a translated program is checked.
  A program that reads or writes outside Amiga memory is stopped, and the
  shell stays up for the next command.

The program sees a 68000 processor and the AmigaOS libraries it expects,
so it needs no patches, and no Kickstart ROM is loaded.

## The Amiga hardware

Some programs read the hardware instead of asking the system. The
addresses from `$A00000` to `$FFFFFF` are not memory: an access there
calls a C++ model of an ECS Amiga's chips, PAL or NTSC after the screen in
front, directly from translated code on whichever core runs the program.
All other accesses only pay for the range check.
[The Amiga hardware](Amiga-Hardware) has the address map, every register
and what is not modelled yet.

## Multitasking

Hombre's exec runs tasks preemptively, in time slices of 4 milliseconds.
Signals, message ports, semaphores, devices and timer.device work across
tasks, as on an Amiga. That is why Clock keeps ticking while you type in
the shell, why `Run` puts a command in the background, and why each
`NewShell` window works on its own.

On a PC with several cores, tasks run at the same moment, one on each.
[Multiple cores](Multiple-Cores) shows how Amiga programs stay correct
there, and [The scheduler](Scheduler) which task runs where.

## Disks and volumes

The kernel reads each floppy image whole, unpacks a DMS archive, and
mounts the OFS or FFS volume inside, read-only. On hard disks from virtio,
SATA or NVMe it finds the Amiga partitions, an RDB at the start of the
disk or inside an MBR or GPT partition, and makes each a drive, DH0: and
on, read and written through a block cache shared by the whole disk. The
same disks are units of `scsi.device`, so HDToolBox sees them as an Amiga
sees a SCSI disk, and dos gives every volume and drive its AmigaDOS name.
[Devices](Kernel-Devices#disks) has the details.

## The screen

Hombre opens a 640x400 Workbench screen in 256 colours. Programs draw into
Amiga-style bitmaps through graphics.library. Intuition gives every window
its own bitmap and composes the screen from back to front, shadows
included, into the PC's framebuffer. What a program draws straight into
the screen's bitmap goes to the window it shows in, which keeps it when it
moves. Even a program that writes into the front screen's planes itself is
shown: [the kernel](Kernel-Devices#display) compares them with what it
drew and redraws the rows that changed.

## Next

[The kernel](Kernel) says what the kernel does and what data it keeps;
[Performance](Performance) shows what translation buys.
