# Processor and tasks

How [the kernel](Kernel) sets up the processor, takes interrupts, keeps time,
starts the other cores and switches between tasks.

## Segments and the TSS

The GDT has a null entry, one 64-bit code segment, one data segment and
the TSS. There are no user segments and no system call entry. The TSS only
holds the addresses of five interrupt stacks. Each core has a GDT, a TSS and
interrupt stacks of its own; all share one IDT.

## Interrupts and their stacks

The IDT has 256 gates. Each leads to a small stub that saves the registers
in the same 176-byte frame and calls one dispatcher. Interrupts stay off
inside it.

| Vector | Event | Stack | What the kernel does |
|---|---|---|---|
| 3 | Breakpoint | The one in use | Logs it and returns. The boot uses it to test the IDT. |
| 2, 8, 18 | Non-maskable interrupt, double fault, machine check | Each its own, 32 KiB | Prints the registers and halts. A non-maskable interrupt sent by a core that has crashed halts without a word. |
| Other exceptions | Page fault, general protection fault and so on | The one in use | Prints the registers and halts. |
| `0x40` | Timer | Its own, 32 KiB | Handles the tick, see [Tasks](#tasks). |
| `0xC0` | Wake-up from another core | One of 32 KiB for both of these | Ends a halt. |
| `0xE0` | Flush request from another core | The same | Drops old page translations. |
| `0xFF` | Spurious APIC interrupt | The one in use | Returns. |
| Any other | | The one in use | Prints `unexpected interrupt` and halts. |

Before a core prints its registers and halts, it stops all the others with a
non-maskable interrupt. The timer has a stack of its own so that its work
takes no room from the task it interrupts.

## Time

- **The clock** is the time stamp counter, measured at boot against the
  PC's timer chip. A rate outside 100 MHz to 10 GHz is refused. The
  kernel's delays and the Amiga timers count microseconds on this clock.
  Where the counters of the cores differ, the kernel keeps the clock from
  going backwards.
- **The timer** is the local APIC's, in x2APIC mode when the processor has
  it. It interrupts 1000 times a second on every core. A core other than
  core 0 that halts with nothing to run slows it to 10 a second.
- **The date** comes from the PC's CMOS clock, read once at boot. From
  then on the clock above advances it.

Without a timer the kernel runs on with interrupts off: tasks switch only
when they wait, and the system monitor does not open.

## The other cores

The kernel reads the ACPI processor table and remembers up to 64
processors. It starts those the firmware marks enabled, up to 32 with the
boot core. Without x2APIC, cores with an APIC number above 254 are left
out. With four cores the boot log holds these lines, among others:

```
acpi: 4 cpus, 4 enabled
smp: 4 cpus online
smp: 4 cpus run tasks
```

A core that does not answer is logged as
`smp: cpu <n> apic <id> did not start`. The
[system monitor](System-Monitor) shows a core that was not started as `off`.

The kernel starts each core with INIT and STARTUP interrupts. A core gets
its own descriptor tables, interrupt stacks and timer, then enters exec's
idle loop.

The [library lock](Multiple-Cores#what-runs-side-by-side) is one word that
names the core that holds it and the core that owns it. `Forbid` makes its
core the owner, which keeps every other core out, even while the owner runs
68000 code without the lock. A core that halts for the lock is noted beside
it, and whoever drops the lock wakes the next one. With one core there is
no library lock.

All cores share one cache of translated code. With several cores a core
drops the lock while it runs that code, unless the code has to keep it.

## Tasks

exec decides which task runs; [The scheduler](Scheduler) shows how. The
kernel gives it what that takes: a stack for each task, a way to swap
stacks, the end of a time slice, the time, and a way to sleep.

![What happens on a timer tick](images/kernel-timer-tick.svg)

- **Slots.** The scheduler's table of slots grows as tasks are added, up to
  65536, so memory limits the number of tasks first on most PCs.
- **Stacks.** Each task gets 64 KiB in the stack window, the boot shell
  120 KiB. The page below a stack is not mapped, so a stack that overflows
  faults instead of writing over its neighbour.
- **Switching.** A switch saves RFLAGS and six registers on the old stack
  and loads them from the new one. A new task starts in a small entry
  routine that turns interrupts on and calls exec.
- **Preemption.** The timer interrupt switches nothing. Every fourth tick
  it sets a flag and ends the chain of translated blocks the core runs. The
  task gives up the core after the block it is in. A chain also ends at a
  call into the system, at a block not yet translated, at a store to a nest
  count and at a flag from another core.
- **Forbid and Disable** are counters in exec. While one is held, the task
  does not look at the flag, and
  [every other core stands still](Multiple-Cores#forbid-and-disable).
  Neither turns the PC's interrupts off, so the ticks and the system
  monitor keep running.
- **A Forbid that waits for itself** is ended, which AmigaOS would not do.
  Under `Forbid` no device is polled, so a program that holds `Forbid` and
  loops until the user lets go of its gadget never sees the release. Exec
  ends such a Forbid, as a `Permit` to the end would, only when all of
  these hold:
  - The task has held `Forbid` for more than 2 seconds without leaving it.
    A `Permit` that ends it, a `Wait` or a switch to another task starts
    the clock again.
  - A gadget in one of the task's windows is held pressed, such as the
    knob of a scroller.
  - A mouse report waits that the poll could not read. Looking takes no
    report.

  The serial log then shows `exec: Forbid of <task> broken: gadget press
  waiting for input`, once for each task. A demo or a game that holds
  `Forbid` on purpose has no gadget pressed and keeps its Forbid. SysInfo
  4.4 needs the rule: on a fast processor its speed test leaves one
  `Forbid` more than it gives back, and then waits under it for the knob
  of its lists to be let go.
- **Native code,** such as HombreShell or a library call, is not
  interrupted by a switch. It runs until it waits or yields. A command that
  `System()`, `Execute()` or `RunCommand()` runs from a program's own code
  is preempted like the program.
  [The scheduler](Scheduler#commands-from-system) says when it is not.
- **Idle.** A core with no task to take
  [halts](Scheduler#idle-cores).

Each task has three kinds of state:

| State | Kept in | Holds |
|---|---|---|
| The Amiga `Task` structure | Amiga memory | Name, priority, signals: what Amiga programs read. |
| The task context | exec, in the kernel | The 68000 registers, how deep the task is in library calls, its Forbid and Disable counts, when its sleep ends. |
| The stack | The stack window | The x86-64 registers of a task that is not running. |

## See also

- [Multiple cores](Multiple-Cores) for how programs stay correct on several
  cores.
- [The scheduler](Scheduler) for which task runs where.
- [When something goes wrong](Kernel#when-something-goes-wrong) for what
  stops a program or the machine.
