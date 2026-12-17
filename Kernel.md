# The kernel

The kernel owns the PC. It sets up the processor, hands out memory, keeps
time, drives the devices and switches between tasks. The AmigaOS libraries
and the 68k translator are linked into it and run beside it, in ring 0, in
one address space, with no system calls in between.

- **Code:** freestanding C++23 in `kernel/`, without exceptions and
  without the C++ runtime library.
- **File:** `KERNEL.ELF`, loaded at physical address 1 MiB and linked at
  `0xFFFFFFFF80100000`.
- **Processors:** every core the firmware enables, up to 32.
- **Interrupts:** each core's local APIC timer, and those the cores send
  one another. A processor exception stops the machine.
- **Devices:** polled. No device raises an interrupt.
- **Tasks:** as many as memory allows, in slices of 4 ms. A switch happens
  between two blocks of translated code, never inside one.
- **Log:** the serial port COM1 at 115200 baud.

This page covers the hand-off, memory and faults. The rest is on pages of
their own:

- [Boot](Boot): the UEFI and BIOS loaders that start the kernel.
- [Processor and tasks](Kernel-Processor): interrupts, time, the other
  cores and task switching.
- [Devices](Kernel-Devices): the drivers, input and disks.
- [Display and graphics drivers](Kernel-Display): how the picture reaches
  the screen.

## The hand-off from the loader

![The hand-off from the loader to the kernel](images/kernel-handoff.svg)

The kernel stops if `magic` or `version` in `BootInfo` is wrong. Then it:

1. Opens the serial port and checks `BootInfo`.
2. Draws the splash on the framebuffer.
3. Loads its own GDT, TSS and IDT, and tests them with a breakpoint.
4. Clears the lower half of the address space, so the loader's identity
   map is gone and a null pointer faults.
5. Reads the processor list from the ACPI tables.
6. Starts the page allocator, turns on no-execute and starts the kernel
   heap.
7. Masks the legacy interrupt controllers, measures the clock and starts
   the timer.
8. Starts the other cores, which wait with their timers running.
9. Scans the PCI bus and opens the disks, the USB controllers and the
   sound card.
10. Sets up Amiga memory, the translator, exec, dos and the other
    libraries, lets the other cores take tasks, and runs the
    `S:Startup-Sequence`, or `C:Version` when the boot disk has none.

A step that fails logs one line. The kernel halts without a usable
`BootInfo` or a memory allocator. Without a disk it can start it shows the
[sad disk](Getting-Started#when-nothing-can-start) and waits there for a
disk in DF0:. It carries on without a timer, a sound card or a core that
does not start. Without a framebuffer or a keyboard it runs the
Startup-Sequence and then halts.

## Memory

![The kernel's memory map](images/kernel-memory-map.svg)

The kernel, the libraries and every program share one address space. The
loader builds the kernel window and the direct map; the kernel adds the
windows for task stacks, translated code and device registers. On a PC that
offers [private memory](Private-Memory), each core that runs tasks has a
top table of its own, which differs only in what the guest sees above 2 GiB: the
window of the program the core last ran. An unmap flushes only the cores
that show that window.

Several allocators hand memory out:

- **The page allocator** hands out physical pages of 4 KiB, zeroed, in
  runs of any length, from two bitmaps with one bit a page. When it is
  empty the caller gets 0, logs it and goes on without.
- **The kernel heap** serves `new`: first fit over a free list. It grows
  by 2 MiB or more from the page allocator and never gives pages back.
  When it is empty the kernel halts.
- **The high pool** is the free memory past the guest, in whole 2 MiB
  blocks, taken at boot. `RAM:`, the disk caches and private memory share
  it ([Memory above 2 GB](High-Memory)).
- **The device mapper** hands out addresses for device registers and video
  memory, 64 pages of 2 MiB, never unmapped.
- **exec** serves `AllocMem` from free lists inside Amiga memory, as on an
  Amiga: first fit, fast memory before chip. `MEMF_REVERSE` fits from the
  top, as display planes do.
- **The translator** fills its code region from the start. When it is
  full, every block is dropped and translation starts over.
- **Task stacks** are places of 128 KiB in the stack window, one for each
  task and each core. Each holds 16 mapped pages above one unmapped page;
  the boot task's holds 30.

### Amiga memory

Amiga memory is one window of guest addresses, laid over whole 2 MiB
blocks of physical memory taken from the top down; a program's address is
an offset into the window.

- Chip memory is the first 64 MiB. Fast memory follows, up to 1914 MiB, so
  that every address stays below 2 GiB.
- The kernel keeps 64 MiB below 4 GiB, plus the display's shadow, for the
  translator's code, the task stacks, the disk images and the driver
  buffers; the guest takes the rest. Allocations that may fail stop 16 MiB
  short, which stays for those that may not.
- The first megabyte holds the 68000 vectors, two small stubs and the
  stack exec starts on, and is otherwise left to programs. Free memory
  begins at `0x100000`.
- Translated code checks every access against the size of the window, so a
  program cannot read or write outside Amiga memory. For a program with
  [private memory](Private-Memory) the limit is `0xF0000000`, and an
  address with nothing mapped faults. Either ends the program with a bus
  error.

The [address map](Amiga-Hardware-Address-Map#where-the-hardware-lives)
says where the Amiga hardware's addresses lie in it.

### The code region

The translator's output lives in 2 MiB of physical memory, mapped twice.
The translator writes it through the direct map, where it cannot run, and
the processor runs it from the code window, where it cannot be written. No
address is both writable and executable for these pages.

## The data the kernel keeps

![The kernel's main data structures](images/kernel-data.svg)

Most of it is a fixed table in the kernel image; the tables that grow with
the tasks and processes lie on the heap.

## When something goes wrong

**The machine stops**, with the registers on the serial port, when:

- a processor exception happens in the kernel or a library, on any core.
  The other cores are stopped first;
- a task overflows its stack and hits the unmapped page below it;
- the kernel heap is empty (`kernel: out of heap memory`);
- a core does not stop within five seconds when `Forbid` or the translator
  waits for it (`m68k: no answer from cpu mask 0x...`). Time in which a
  virtual machine was paused does not count;
- a core runs with interrupts off for four seconds. The other cores watch
  its timer, and the log says where it hung.

Every task then stops for good. The boot core goes on alone and keeps the
keyboards, the boot log on the screen, the
[system monitor](System-Monitor) on F12 and the
[development link](Development-Link#after-a-crash). Nothing is written to
a disk any more. Ctrl+Alt+Del or the monitor restarts the machine.

**Only the program ends**, and the shell and the other tasks run on, when:

- it reads or writes outside Amiga memory, or a word at an odd address
  (`BusError`, `AddressError`);
- it runs an instruction its processor does not have, traps or divides by
  zero, without a [trap handler](Amiga-Hardware-Exceptions) of its own.
  The log says why and where;
- it calls a library function Hombre does not have. The log names the
  library and the vector.

**Other cases:**

- A program that loops and never waits is preempted like any other. If it
  holds `Forbid`, the [system monitor](System-Monitor) can suspend or end
  it.
- With no memory for another task, `AddTask` returns 0, and the log says
  `exec: no stack for <name>` or `exec: no memory for another task`.
- A virtio disk that gives no answer in time fails the request, and the
  driver resets the device.

The [boot checks](Developer-Notes-Boot-Checks) cause these faults on
purpose.

Next: [Processor and tasks](Kernel-Processor).
