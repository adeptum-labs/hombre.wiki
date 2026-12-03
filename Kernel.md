# The kernel

The kernel is the part of Hombre that owns the PC. It sets up the
processor, hands out memory, keeps time, drives the devices and switches
between tasks. The AmigaOS libraries and the 68k translator are linked into
it and ask it for these things.

[How it works](How-It-Works) shows where the kernel sits. This page covers
the boot, memory and faults. [Processor and tasks](Kernel-Processor) and
[Devices](Kernel-Devices) cover the rest.

## At a glance

| | |
|---|---|
| Code | Freestanding C++23 in `kernel/`, without exceptions and without the C++ runtime library. Global objects are constant-initialised; no constructor runs at boot. |
| File | `KERNEL.ELF`, loaded at physical address 1 MiB and linked at `0xFFFFFFFF80100000`. |
| Privilege | Everything runs in ring 0, in one address space: the kernel, the libraries and the translated programs. |
| Processors | Every core the firmware enables, up to 32. |
| Interrupts | Each core's local APIC timer, and those the cores send one another. A processor exception stops the machine. |
| Devices | Polled, by core 0. No device raises an interrupt. |
| Tasks | As many as memory allows, in slices of 4 ms. A switch happens between two blocks of translated code, never inside one. |
| Log | The serial port COM1 at 115200 baud. |

## The hand-off from the loader

![The hand-off from the loader to the kernel](images/kernel-handoff.svg)

The loader, `BOOTX64.EFI`, is a UEFI program. Besides what the picture
shows:

- The kernel is linked for 1 MiB, so that memory has to be free.
- The loader takes a framebuffer only in 32-bit BGRX or RGBX pixels. A
  framebuffer address of 0 in `BootInfo` means there is none.
- It sets aside four pages below 1 MiB from which the other cores start.
- It maps memory in 2 MiB pages. After `ExitBootServices` nothing of the
  firmware is called again.
- The kernel stops if `magic` or `version` is wrong.

The kernel then starts in this order:

1. Opens the serial port and checks `BootInfo`.
2. Draws the splash on the framebuffer.
3. Loads its own GDT, TSS and IDT, and tests them with a breakpoint.
4. Clears the lower half of the address space. The loader's identity map
   is gone, and a null pointer faults.
5. Reads the processor list from the ACPI tables.
6. Starts the page allocator, turns on no-execute and starts the kernel
   heap.
7. Masks the legacy interrupt controllers, measures the clock and starts
   the timer.
8. Starts the other cores, which wait with their timers running.
9. Scans the PCI bus, opens the disks, the USB controller and the sound
   card.
10. Sets up Amiga memory, the translator, exec, dos and the other
    libraries, lets the other cores take tasks, and runs the
    `S:Startup-Sequence`, or `C:Version` when the boot disk has none.

A step that fails logs one line. The kernel halts when it has no usable
`BootInfo`, no memory allocator or no boot disk. It carries on without a
timer, a sound card or a core that does not start. Without a framebuffer or
a keyboard it runs the Startup-Sequence and then halts.

## Memory

![The kernel's memory map](images/kernel-memory-map.svg)

There is one set of page tables. The kernel, the libraries and every
program run in it, on every core. Before a page that was unmapped or lost a
right is used again, each core flushes its translation of it.

| Address | Window | Pages | Rights |
|---|---|---|---|
| `0xFFFFFFFF80000000` | Kernel window | 2 MiB | read, write, execute |
| `0xFFFFC10000000000` | Task stacks | 4 KiB | read, write |
| `0xFFFFC08000000000` | Translated code | 2 MiB | read, execute |
| `0xFFFFC00000000000` | Device registers | 2 MiB | read, write, uncached |
| `0xFFFF800000000000` | Direct map, with the framebuffer | 2 MiB | read, write, execute |

The loader builds the kernel window and the direct map, and the kernel
adds the other three. The kernel's sections do not get rights of their own
yet: the whole kernel window is writable.

### Who hands out memory

| Allocator | Hands out | How | When it is empty |
|---|---|---|---|
| Page allocator | Physical pages of 4 KiB, zeroed, in runs of any length | Two bitmaps with one bit a page. It takes the lowest free run. Only usable memory at or above 1 MiB is managed. | The caller gets 0, logs it and goes on without. |
| Kernel heap | Memory for `new` | First fit over a free list. It grows by 2 MiB or more from the page allocator and never gives pages back. | `new` halts the kernel. |
| Device mapper | Addresses for device registers | 16 pages of 2 MiB, handed out upwards and never unmapped. | The driver does not start. |
| exec | `AllocMem` for programs and libraries | Free lists inside Amiga memory, as on an Amiga. First fit, fast memory before chip; `MEMF_REVERSE` fits from the top, as display planes do. | `AllocMem` returns 0. |
| Translator | Room for x86-64 code | The code region fills from the start. | Every block is dropped and translation starts over. |
| Task stacks | One stack for each task, and one for each core | Places of 128 KiB in the stack window. Each holds 16 mapped pages above one unmapped page; the boot task's holds 30. | The task does not start, or the core runs none. |

The page allocator, the kernel heap and the serial port each have a small
lock, so that any core can use them.

### Amiga memory

Amiga memory is one run of physical pages. A program's address is an
offset into it.

- Chip memory is the first 64 MiB. Fast memory follows, up to 512 MiB.
- The kernel keeps the rest of the PC's memory for itself, at least 64 MiB:
  the translator's code, the task stacks, the disk images and the driver
  buffers come from it. On a PC with less room, fast memory shrinks in
  steps of 64 MiB, down to none.
- The first 64 KiB hold the 68000 vectors, two small stubs and the stack
  exec starts on. Free memory begins at `0x10000`.
- Translated code checks every access against the size of the run. A
  program cannot read or write outside Amiga memory.

### The code region

The translator's output lives in 2 MiB of physical memory, mapped twice.
The translator writes it through the direct map, where it cannot run. The
processor runs it from the code window, where it cannot be written. No
address is both writable and executable for these pages.

## The data the kernel keeps

![The kernel's main data structures](images/kernel-data.svg)

Most of it is a fixed table in the kernel image. The tables that grow with
the tasks and processes lie on the heap. The heap, the page tables, the task
stacks, the disk images and caches, the driver buffers and Amiga memory are
pages from the page allocator.

## When something goes wrong

| What happens | Result |
|---|---|
| A processor exception in the kernel or a library, on any core | The other cores are stopped, the registers are printed on the serial port and the machine halts. |
| A task overflows its stack | The write hits the unmapped page. The fault becomes a double fault on its own stack, and the kernel halts with the dump. |
| An Amiga program reads or writes outside Amiga memory, or at an odd address | The translator ends the program with `BusError` or `AddressError`. The shell and the other tasks run on. |
| An Amiga program runs an instruction the 68000 does not have, traps or divides by zero | The same: the program ends, the log says why and where. |
| A program calls a library function Hombre does not have | The program ends and the log names the library and the vector. |
| A command in the foreground of a shell runs more than 2^24 blocks | It ends with `budget exhausted`. Tasks started through exec have no such limit. |
| A program loops and never waits | It is preempted like any other. If it holds `Forbid`, the system monitor can suspend or end it. |
| A core does not stop within five seconds when `Forbid` or the translator waits for it | `m68k: no answer from cpu mask 0x...`, and the machine panics with the other cores stopped. Time in which a virtual machine was paused does not count. |
| There is no memory for another task | `AddTask` returns 0, and the log says `exec: no stack for <name>` or `exec: no memory for another task`. |
| The kernel heap is empty | `kernel: out of heap memory`, and the kernel halts. |
| A virtio disk gives no answer in time | The request fails and the driver resets the device. Later requests to it fail too. |

The [developer notes](Developer-Notes#boot-checks) list the boot checks
that cause these faults on purpose.

## Where to read on

- [How it works](How-It-Works) for the design as a whole.
- [Processor and tasks](Kernel-Processor) for interrupts, time, cores and
  task switching.
- [Devices](Kernel-Devices) for drivers, display, input and disks.
- [Multiple cores](Multiple-Cores) for how tasks share the cores.
- [The scheduler](Scheduler) for which task runs where.
- [Developer notes](Developer-Notes) for the source layout and the tests.
