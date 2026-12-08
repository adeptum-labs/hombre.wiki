# The kernel

The kernel owns the PC. It sets up the processor, hands out memory, keeps
time, drives the devices and switches between tasks. The AmigaOS libraries
and the 68k translator are linked into it and run beside it, in ring 0, in
one address space, with no system calls in between.

- **Code:** freestanding C++23 in `kernel/`, built into `KERNEL.ELF`.
- **Processors:** every core the firmware enables, up to 32.
- **Interrupts:** each core's timer, and those the cores send one another.
  No device raises an interrupt: [drivers](Kernel-Devices) poll.
- **Tasks:** as many as memory allows, in slices of 4 ms.
- **Log:** the serial port COM1 at 115200 baud.

## The two loaders

![UEFI and BIOS boot](images/boot-flow.svg)

Hombre boots on a UEFI PC from `hombre.img` and on a legacy BIOS PC from
`hombre-bios.img`. Both loaders read the same `KERNEL.ELF` and hand it the
same `BootInfo`.

![The disk images](images/boot-disk-layout.svg)

- **UEFI:** the firmware starts `EFI/BOOT/BOOTX64.EFI` from the EFI system
  partition of a GPT disk. The display comes from GOP.
- **BIOS:** stage 1 in the MBR loads stage 2 from the reserved sectors of
  the one active FAT32 partition. Stage 2 reads the memory map, picks a
  VESA VBE mode, the monitor's own size if offered, and enters long mode.

Both loaders also read the Amiga disk images on the boot partition for
`BOOT:`, and can [install](Installation) the medium to a hard disk.

## From the loader to the kernel

![The hand-off from the loader to the kernel](images/kernel-handoff.svg)

The kernel stops if `BootInfo` is not as expected. Then it:

1. Opens the serial port and draws the splash.
2. Loads its own GDT, TSS and IDT.
3. Clears the lower half of the address space, so the loader's identity
   map is gone and a null pointer faults.
4. Reads the processor list from the ACPI tables.
5. Starts the page allocator and the kernel heap, and turns on no-execute.
6. Measures the clock and starts the timer.
7. Starts the other cores, which wait with their timers running.
8. Scans the PCI bus and opens the disks, the USB controllers and the
   sound card.
9. Sets up Amiga memory, the translator, exec, dos and the other
   libraries, lets the other cores take tasks, and runs the
   `S:Startup-Sequence`, or `C:Version` when the boot disk has none.

A step that fails logs one line. The kernel carries on without a timer, a
sound card or a core that does not start. Without a disk it can start it
shows the [sad disk](Getting-Started#when-nothing-can-start) and waits for
one.

## Memory

![The kernel's memory map](images/kernel-memory-map.svg)

One set of page tables serves the kernel, the libraries and every program,
on every core. Several allocators hand memory out:

- **The page allocator** hands out physical pages of 4 KiB, zeroed, from a
  bitmap.
- **The kernel heap** serves `new`. It grows by 2 MiB or more from the
  page allocator and never gives pages back. When it is empty the kernel
  halts.
- **exec** serves `AllocMem` from free lists inside Amiga memory, as on an
  Amiga: first fit, fast memory before chip.
- **The translator** fills a code region of 2 MiB. When it is full, every
  block is dropped and translation starts over.
- **Task stacks** are places of 64 KiB in a window of their own, each
  above an unmapped page, so a stack that overflows faults instead of
  writing over its neighbour.

### Amiga memory

Amiga memory is one run of physical pages, and a program's address is an
offset into it.

- Chip memory is the first 64 MiB. Fast memory follows, up to 512 MiB.
- The kernel keeps the rest of the PC's memory, at least 64 MiB. On a PC
  with less room, fast memory shrinks in steps of 64 MiB, down to none.
- The first 64 KiB hold the 68000 vectors and the stack exec starts on.
- Translated code checks every access against the size of the run, so a
  program cannot read or write outside Amiga memory.

[The Amiga hardware](Amiga-Hardware#where-the-hardware-lives) says where
the chips' addresses lie in it.

### The code region

The translator's output is mapped twice. The translator writes it through
the direct map, where it cannot run, and the processor runs it from the
code window, where it cannot be written. No address is both writable and
executable for these pages.

## Interrupts and time

There are no user segments and no system call entry.

- **Exceptions.** A processor exception in the kernel prints the registers
  on the serial port and halts the machine, all cores with it.
- **The timer** is the local APIC's. It interrupts 1000 times a second on
  every core, on a stack of its own. A core with nothing to run slows it
  down ([idle cores](Multiple-Cores#idle-cores)).
- **The clock** is the time stamp counter, measured at boot. The kernel's
  delays and the Amiga timers count microseconds on it, and it never goes
  backwards.
- **The date** comes from the PC's CMOS clock, read once at boot.

Without a timer the kernel runs on with interrupts off: tasks switch only
when they wait, and the system monitor does not open.

## The other cores

The kernel starts the cores the firmware's ACPI tables mark enabled, up to
32 with the boot core. Each gets its own interrupt stacks and timer, and
enters exec's idle loop. With four cores the boot log holds:

```
acpi: 4 cpus, 4 enabled
smp: 4 cpus online
smp: 4 cpus run tasks
```

A core that does not answer is logged as
`smp: cpu <n> apic <id> did not start`, and the system monitor shows it as
`off`. [Multiple cores](Multiple-Cores) describes the library lock that
lets one core at a time into the system.

## Tasks

exec decides which task runs. The kernel gives it what that takes: a stack
for each task, a way to swap stacks, the end of a time slice, the time,
and a way to sleep.

![What happens on a timer tick](images/kernel-timer-tick.svg)

- **Preemption.** The timer interrupt switches nothing. Every fourth tick
  it sets a flag and ends the chain of translated blocks the core runs,
  and the task gives up the core after the block it is in.
- **Forbid and Disable** are counters in exec. While one is held, the task
  does not look at the flag, and
  [every other core stands still](Multiple-Cores#forbid-and-disable).
  Neither turns the PC's interrupts off, so the ticks and the system
  monitor keep running.
- **Native code,** such as HombreShell or a library call, is not
  interrupted by a switch; it runs until it waits or yields.
- **Idle.** A core with no task to take halts.

Each task has three kinds of state: the Amiga `Task` structure in Amiga
memory, which programs read; a context in exec with the 68000 registers
and the Forbid and Disable counts; and its stack, which holds the x86-64
registers while it does not run.

### A Forbid that waits for itself

Here Hombre bends an AmigaOS rule on purpose. Under `Forbid` no input is
polled, so a program that holds `Forbid` and loops until the user lets go
of its gadget never sees the release. exec ends such a Forbid, as a
`Permit` would, only when all of these hold:

- the task has held `Forbid` for more than 2 seconds without leaving it;
- a gadget in one of the task's windows is held pressed;
- a mouse report waits that the poll could not read.

The serial log then shows `exec: Forbid of <task> broken: gadget press
waiting for input`. A demo or a game that holds `Forbid` on purpose has no
gadget pressed and keeps its Forbid. SysInfo 4.4 needs the rule: its speed
test leaves one `Forbid` too many, and then waits under it for the knob of
its lists to be let go.

## The data the kernel keeps

![The kernel's main data structures](images/kernel-data.svg)

## When something goes wrong

**The machine halts**, with the registers on the serial port, when:

- a processor exception happens in the kernel or a library, on any core;
- a task overflows its stack and hits the unmapped page below it;
- the kernel heap is empty (`kernel: out of heap memory`);
- a core does not stop within five seconds when `Forbid` or the translator
  waits for it (`m68k: no answer from cpu mask 0x...`).

**Only the program ends**, and the shell and the other tasks run on, when:

- it reads or writes outside Amiga memory, or a word at an odd address
  (`BusError`, `AddressError`);
- it runs an instruction the 68000 does not have, traps or divides by
  zero, without a [trap handler](Amiga-Hardware-Exceptions) of its own;
- it calls a library function Hombre does not have. The log names the
  library and the vector.

**Other cases:**

- A program that loops and never waits is preempted like any other. If it
  holds `Forbid`, the [system monitor](System-Monitor) can suspend or end
  it.
- With no memory for another task, `AddTask` returns 0 and the log says
  why.
- A disk that gives no answer in time fails the request.

Next: [Devices](Kernel-Devices) covers the drivers, the display, input and
disks.
