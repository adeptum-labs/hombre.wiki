# The kernel

The kernel is the part of Hombre that owns the PC. It sets up the
processor, hands out memory, keeps time, drives the devices and switches
between tasks. The AmigaOS libraries and the 68k translator are linked into
it and ask it for these things.

[How it works](How-It-Works) shows where the kernel sits. This page says
what it does and what data it keeps.

## At a glance

| | |
|---|---|
| Code | Freestanding C++23 in `kernel/`, without exceptions and without the C++ runtime library. Global objects are constant-initialised; no constructor runs at boot. |
| File | `KERNEL.ELF`, loaded at physical address 1 MiB and linked at `0xFFFFFFFF80100000`. |
| Privilege | Everything runs in ring 0, in one address space: the kernel, the libraries and the translated programs. |
| Processors | Every core the firmware enables, up to 32. [Multiple cores](Multiple-Cores) tells how tasks use them. |
| Interrupts | On each core its local APIC timer at 1000 Hz, or 10 Hz while a core other than core 0 has nothing to run, and those the cores send one another. A processor exception stops the machine. |
| Devices | Polled, by core 0. No device raises an interrupt. |
| Tasks | As many as memory allows, each with a stack of 64 KiB, in slices of 4 ms. A switch happens between two blocks of translated code, never inside one. |
| Log | The serial port COM1 at 115200 baud. |

## The hand-off from the loader

![The hand-off from the loader to the kernel](images/kernel-handoff.svg)

The loader, `BOOTX64.EFI`, is a UEFI program. It does five things:

1. It reads `KERNEL.ELF` from the boot volume and copies each segment to
   the physical address the file names. The kernel is linked for 1 MiB, so
   that memory has to be free.
2. It asks the firmware for the framebuffer and for the ACPI tables. It
   takes a framebuffer only in 32-bit BGRX or RGBX pixels.
3. It allocates the page tables, a 64 KiB stack and one page for `BootInfo`,
   and sets aside four pages below 1 MiB from which the other cores start.
4. It reads the memory map and leaves the firmware with
   `ExitBootServices`. From here interrupts are off and nothing of the
   firmware is called again.
5. It builds the page tables with 2 MiB pages, loads them and jumps to the
   kernel's entry, `kmain`, with the address of `BootInfo` in RDI.

`BootInfo` is all the kernel learns from the loader:

| Field | Holds |
|---|---|
| `magic`, `version` | The bytes `HOMBRE` and a format number, 2. The kernel stops if either is wrong. |
| `regions`, `region_count` | The memory map: start, page count and type of each region. The types are usable, reserved, ACPI, device memory and loader. |
| `fb` | The framebuffer: physical address, width, height, bytes per row and pixel order. Address 0 means there is none. |
| `rsdp_phys` | Where the ACPI tables start, or 0. |
| `direct_map_base` | The virtual address at which all physical memory is mapped. |
| `kernel_phys_start`, `kernel_phys_end` | The physical pages the kernel image takes. |
| `ap_trampoline_phys` | The four pages the other cores start from, or 0. |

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
    `S:Startup-Sequence`.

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
| `0xFFFFFFFF80000000` | The first 64 MiB of physical memory. The kernel image is linked here. | 2 MiB | read, write, execute |
| `0xFFFFC10000000000` | Task stacks | 4 KiB | read, write |
| `0xFFFFC08000000000` | Translated code | 2 MiB | read, execute |
| `0xFFFFC00000000000` | Device registers | 2 MiB | read, write, uncached |
| `0xFFFF800000000000` | Direct map: all physical memory, and the framebuffer | 2 MiB | read, write, execute |
| below `0x0000800000000000` | Nothing | | |

The loader builds the kernel window and the direct map, and the kernel
adds the other three. The kernel's sections do not get rights of their own
yet: the whole kernel window is writable.

### Who hands out memory

| Allocator | Hands out | How | When it is empty |
|---|---|---|---|
| Page allocator | Physical pages of 4 KiB, zeroed, in runs of any length. A run can start on a 2 MiB boundary. | Two bitmaps with one bit a page: in use, and managed. It takes the lowest free run. Only usable memory at or above 1 MiB is managed. | The caller gets 0, logs it and goes on without. |
| Kernel heap | Memory for `new` | First fit over a free list, with a 16-byte header before each block. It grows by 2 MiB or more from the page allocator and never gives pages back. | `new` halts the kernel. |
| Device mapper | Addresses for device registers | 2 MiB pages, handed out upwards and never unmapped. A range that is already mapped is used again. 16 pages in all. | The driver does not start. |
| exec | `AllocMem` for programs and libraries | Free lists inside Amiga memory, as on an Amiga. First fit, fast memory before chip. | `AllocMem` returns 0. |
| Translator | Room for x86-64 code | The code region fills from the start. | Every block is dropped and translation starts over. |
| Task stacks | One stack for each task, and one for each core | A window of 512 GiB in places of 128 KiB. Each holds 16 mapped pages above one unmapped page; the boot task's holds 30. | The task does not start, or the core runs none. |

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

## The processor

### Segments and the TSS

The GDT has a null entry, one 64-bit code segment, one data segment and
the TSS. There are no user segments and no system call entry. The TSS only
holds the addresses of five interrupt stacks. Each core has a GDT, a TSS and
interrupt stacks of its own; all share one IDT.

### Interrupts and their stacks

The IDT has 256 gates. Each leads to a small stub that saves the registers
in the same 176-byte frame and calls one dispatcher. Interrupts stay off
inside it.

| Vector | Event | Stack | What the kernel does |
|---|---|---|---|
| 3 | Breakpoint | The one in use | Logs it and returns. The boot uses it to test the IDT. |
| 2 | Non-maskable interrupt | Its own, 32 KiB | Prints the registers and halts. One sent by a core that has crashed halts without a word. |
| 8 | Double fault | Its own, 32 KiB | Prints the registers and halts. |
| 18 | Machine check | Its own, 32 KiB | Prints the registers and halts. |
| Other exceptions | Page fault, general protection fault and so on | The one in use | Prints the registers and halts. |
| `0x40` | Timer | Its own, 32 KiB | Handles the tick, see below. |
| `0xC0` | Wake-up from another core | One of 32 KiB for both of these | Ends a halt. |
| `0xE0` | Flush request from another core | The same | Drops old page translations. |
| `0xFF` | Spurious APIC interrupt | The one in use | Returns. |
| Any other | | The one in use | Prints `unexpected interrupt` and halts. |

Before a core prints its registers and halts, it stops all the others with a
non-maskable interrupt. The timer has a stack of its own so that its work
takes no room from the task it interrupts. The two legacy interrupt
controllers are moved out of the way and fully masked.

### Time

- **The clock** is the time stamp counter. The kernel measures it twice
  against a 10 ms shot of the PC's timer chip and keeps the lower rate. A
  rate outside 100 MHz to 10 GHz is refused. The kernel's delays and the
  Amiga timers count microseconds on this clock. The kernel compares the
  counters of the cores as it starts them, and where they differ it keeps
  the clock from going backwards.
- **The timer** is the local APIC's, in x2APIC mode when the processor has
  it. The kernel measures it against the clock for 10 ms and sets it to
  1000 interrupts a second, on every core. A core other than core 0 that
  halts with nothing to run slows it to 10 a second, and has the rest of the
  millisecond it cut short when it goes on.
- **The date** comes from the PC's CMOS clock, read once at boot. From
  then on the clock above advances it.

Without a timer the kernel runs on with interrupts off: tasks switch only
when they wait, and the system monitor does not open.

### The other cores

The kernel reads the ACPI processor table and remembers up to 64
processors. It starts those the firmware marks enabled, up to 32 with the
boot core. The boot log counts them, for example
`acpi: 4 cpus, 4 enabled` and `smp: 4 cpus online`. The
[system monitor](System-Monitor) shows a core that was not started as `off`.
[Multiple cores](Multiple-Cores#how-it-is-built) says how they start and
share the work.

## Tasks

exec decides which task runs. The kernel gives it what that takes: a
stack for each task, a way to swap stacks, the end of a time slice, the
time, and a way to sleep.

![What happens on a timer tick](images/kernel-timer-tick.svg)

- **Slots.** The scheduler's table of slots grows as tasks are added, up to
  65536, so memory limits the number of tasks first on most PCs. A task there
  is no memory for is refused: `AddTask` returns 0. Slot 0 is the boot
  shell, with a stack of 120 KiB in the stack window.
- **Stacks.** Every other task gets 64 KiB there. The page below a stack is
  not mapped, so a stack that overflows faults instead of writing over its
  neighbour. With no pages for a stack, the log says
  `exec: no stack for <name>`; when the tables cannot grow, it says
  `exec: no memory for another task`.
- **Order.** The tasks with the highest priority run, one on each core. A
  core takes none of lower priority than one running elsewhere. Tasks of the
  same priority take turns.
- **Switching.** A switch saves RFLAGS and six registers on the old stack
  and loads them from the new one. A new task starts in a small entry
  routine that turns interrupts on and calls exec.
- **Preemption.** The timer interrupt switches nothing. Every fourth tick
  it sets a flag and ends the chain of translated blocks the core runs. The
  task gives up the core after the block it is in.
- **Forbid and Disable** are counters in exec. While one is held, the task
  does not look at the flag, and every other core stands still. Neither
  turns the PC's interrupts off, so the ticks and the system monitor keep
  running.
- **Native code,** such as HombreShell or a library call, is not
  interrupted by a switch. It runs until it waits or yields, on one core at
  a time, behind the [library lock](Multiple-Cores#what-runs-side-by-side).
  A command that `System()`, `Execute()` or `RunCommand()` runs from a
  program's own code is not native code: it is preempted like the program.
  [The scheduler](Scheduler#commands-from-system) says when it is
  not.
- **Idle.** A core with no task to take drops the library lock and halts.
  Core 0 halts until its next tick, polls the devices and halts again. Any
  other core slows its timer to 10 Hz and stays halted until another core has
  a task for it and wakes it. A core that waits for the library lock halts as
  well. See [The scheduler](Scheduler#idle-cores).

Each task has three kinds of state:

| State | Kept in | Holds |
|---|---|---|
| The Amiga `Task` structure | Amiga memory | Name, priority, signals: what Amiga programs read. |
| The task context | exec, in the kernel | The 68000 registers, how deep the task is in library calls, its Forbid and Disable counts, when its sleep ends. |
| The stack | The stack window | The x86-64 registers of a task that is not running. |

## Devices

Every driver polls. It asks the device whether it is done and gives up
after a set time. Input, sound and floppy changes are looked after by core 0.
A disk is read and written by the core whose task asks.

| Device | How the kernel finds it | What it is used for |
|---|---|---|
| PCI bus | Configuration ports, all buses | Finding the devices below. Each one is logged as a `pci:` line. |
| virtio block device | Vendor `1AF4` | Floppies in device slots `0x10` to `0x13`, hard disks in slots `0x18` to `0x1F`. One request at a time, 64 KiB at most. |
| AHCI controller | PCI class | SATA hard disks. |
| NVMe controller | PCI class | NVMe hard disks. |
| xHCI controller | PCI class, up to four | One USB keyboard and one USB mouse. |
| HD Audio controller | PCI class, the first one | 48 kHz stereo sound, written about 43 ms ahead of what plays. |
| Bochs display adapter | Device `1234:1111` | Changing the resolution while Hombre runs. |
| Framebuffer | `BootInfo` | The screen. |
| Local APIC | The processor | The timer. |
| Timer chip, CMOS clock | Fixed ports | Measuring the clock, reading the date. |
| Serial port | Fixed port | The log. |

[Supported hardware](Supported-Hardware) lists what this means for a PC.

## Display

The kernel draws into one linear framebuffer of 32-bit pixels. Every
drawing call is clipped to it. Three things draw, one after the other:

1. **The splash.** The picture is part of the kernel file. The progress
   bar fills as the boot steps pass.
2. **The Amiga screen.** Intuition tells the kernel which rectangle of the
   front screen changed. The kernel turns the screen's bitplanes into
   pixels, scales them into the largest 16:10 area of the framebuffer and
   draws the mouse pointer on top.
3. **The system monitor.** While it is open the Amiga screen is covered
   and draws nothing.

On the Bochs display adapter the kernel can change the resolution, which
ScreenMode uses. Without a framebuffer no screen opens: the
Startup-Sequence runs, the log tells what happens, and the kernel halts.

## Input

![From a key press to a program](images/kernel-input.svg)

- The xHCI driver brings up the first USB keyboard it finds and, with it,
  the first mouse. Devices behind a hub are not found.
- Core 0's timer interrupt fetches the reports. Once the keyboard is ready,
  nothing else touches the controller.
- The running task decodes them. Typed characters use the Swedish layout;
  windows that ask for keys get Amiga raw key codes.
- A key goes to the shell of the active window, or to the shell whose
  program opened that window.
- A lost keyboard is logged as `usb: keyboard lost`. The boot shell shows
  the line and the kernel halts.

## Disks

- **Floppies.** The kernel reads a floppy whole into memory, 8 MiB at
  most, unpacks a DMS archive and mounts the volume from the copy. Once a
  second it reads five sectors of each drive. If they have changed, the
  disk was swapped, and the kernel reads the new one and tells dos.
- **Hard disks.** Up to eight, of which four may be virtio. Each is a
  small record: how to read, write and flush a 512-byte sector, the size,
  and whether it is read-only. A disk with larger sectors is still seen in
  512-byte pieces.
- **The cache.** Each hard disk has a cache of 4096 sectors. Reads fill
  it, and the sector unused for longest makes room. A write goes to the
  disk at once, so the cache never holds anything the disk does not.
- **Partitions.** The kernel finds the Amiga partitions and mounts up to
  eight volumes. A partition keeps its own name, or gets `DH0` and on when
  the name is taken. Volumes with a directory cache or long names mount
  read-only.
- **Units.** Each stretch of a disk that belongs to the Amiga becomes a
  unit of `scsi.device`, up to eight, through the same cache.

[How it works](How-It-Works#disks-and-volumes) describes what dos does
with the volumes.

## The system monitor's place

The [system monitor](System-Monitor) runs inside core 0's timer interrupt,
on the timer's stack. That is why it opens over a program that never gives up
its core.

- It sees every keyboard and mouse report first. F12 never reaches the
  Amiga side.
- It reads the scheduler, the allocators and the drives, and changes
  nothing. With several cores it reads them while it can take the library
  lock, or while core 0 holds it, and never waits for it. When another core
  has held the lock for half a second, it reads only the tasks and their
  cores.
- It paints for at most 250 microseconds a tick, 16 rows at a time, and
  refreshes its numbers every 50 ms.
- It writes its log lines only when the serial port is between two lines.
- What it cannot do from an interrupt, it asks for: suspend, resume or end
  a task, run tasks on one core or all, list a drawer, insert or eject a
  disk. A task carries the request out and publishes the answer. Disk
  requests and answers carry a counter, so neither side waits for a lock.
- Reboot does not wait for a task. It resets the PC from the interrupt.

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
| A core does not stop within five seconds when `Forbid` or the translator waits for it | `m68k: no answer from cpu mask 0x...`, and the machine panics with the other cores stopped. |
| There is no memory for another task | `AddTask` returns 0, and the log says `exec: no stack for <name>` or `exec: no memory for another task`. |
| The kernel heap is empty | `kernel: out of heap memory`, and the kernel halts. |
| A virtio disk gives no answer in time | The request fails and the driver resets the device. Later requests to it fail too. |

The [developer notes](Developer-Notes#boot-checks) list the boot checks
that cause these faults on purpose.

## The data the kernel keeps

![The kernel's main data structures](images/kernel-data.svg)

Most of it is a fixed table in the kernel image. The tables that grow with
the tasks and processes lie on the heap. The heap, the page tables, the task
stacks, the disk images and caches, the driver buffers and Amiga memory are
pages from the page allocator.

| Data | Holds | Size or limit | Written by |
|---|---|---|---|
| `BootInfo` and the memory map | What the loader found | 88 bytes, and 24 bytes a region | The loader. The kernel only reads it. |
| GDT, TSS, IDT | Segments, the interrupt stacks, 256 gates | 40 and 104 bytes a core, and one IDT of 4096 | The boot, once. |
| Interrupt stacks | Room for the timer, the other cores' interrupts and three fatal events | 5 of 32 KiB a core | The processor. |
| Processor list | The APIC number of each core | 64 | The boot, once. |
| Library lock | The core that holds it and the core that owns it; the cores that halt for it and those that have a turn | Four words | Every core. |
| Page bitmaps | For each physical page: in use, managed | 64 KiB for each GiB | Whoever takes or frees pages. |
| Heap | Free list and block headers | Grows by 2 MiB or more | `new` and `delete`. |
| Device mappings | Physical and virtual address of each mapped page | 16 pages of 2 MiB | Drivers as they start. |
| Clock | The counter's rate and its value at boot | | The boot, once. |
| Tick count, slice flag | For each core: ticks since its timer started; whether a slice is over | 32 cores | The core's timer interrupt. The task clears the flag. |
| Load meter | For each core, which of its ticks over a second found it busy, and with which task. A core that waits for the library lock or runs on slow ticks counts as idle. | 32 cores, a record for each task | Each core's timer interrupt. |
| Scheduler | For each slot: task, priority, state, place in the queue, suspended or not, its core. For each core: its task | A slot for each task, 32 cores | exec. |
| Task contexts | 68000 registers and run state of each task, and of each core while it has none | One for each task and core | exec. |
| Task stacks | Saved stack pointer and place in the window for each task and core | One for each task and core | exec, through the kernel. |
| Translator | Translated blocks by 68000 address; the native calls | 8192 blocks, 4094 calls, 2 MiB of code | The core that holds the library lock. |
| Amiga memory | ExecBase, lists, tasks, ports, libraries, programs and their data | 64 MiB chip, up to 512 MiB fast | Programs and libraries. |
| Shells | For each shell: window, typed keys, line editor, redirection | 4 shells, 64 keys each | Tasks. |
| Report queues | Keyboard and mouse reports not yet read | 16 and 32 reports | The interrupt fills, tasks empty. |
| Floppy drives | For each drive: the volume, its image pages, a checksum of five sectors | 4 drives | The boot, then a task once a second. |
| Hard disks | For each disk: its driver, size and sector size | 8 disks | The boot, once. |
| Disk caches | The sectors read last | 4096 sectors, about 2 MiB, a disk | Tasks, through the file system. |
| Hard disk volumes | Volume, device name, boot priority, unit | 8 volumes | The boot, once. |
| `scsi.device` units | The sectors a unit covers and how to reach them | 8 units | The boot, once. |
| Display state | Front screen, mode, palette, pointer, the framebuffer | Screens up to 4096 pixels a side | Tasks. The monitor sets one flag to cover it. |
| Monitor | Snapshot, two bitmaps of 640x400, pointer, 64 log lines | Fixed | The timer interrupt. |
| Monitor requests | Task requests, one disk request, one published answer | Four task requests, one each of the others | The interrupt asks, a task answers. |

## Where to read on

- [How it works](How-It-Works) for the design as a whole.
- [Multiple cores](Multiple-Cores) for how tasks share the cores.
- [The scheduler](Scheduler) for which task runs where.
- [System monitor](System-Monitor) for what the kernel shows about itself.
- [Supported hardware](Supported-Hardware) for the devices in user terms.
- [Developer notes](Developer-Notes) for the source layout, the boot
  sequence step by step and the tests.
