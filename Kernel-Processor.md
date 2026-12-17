# Processor and tasks

How [the kernel](Kernel) sets up the processor, takes interrupts, keeps
time, starts the other cores and switches between tasks. It is also where
Hombre bends an AmigaOS rule on purpose: see
[a Forbid that waits for itself](#tasks).

## Segments and the TSS

The GDT has a null entry, one 64-bit code segment, one data segment and
the TSS. There are no user segments and no system call entry. The TSS only
holds the addresses of five interrupt stacks. Each core has its own GDT,
TSS and interrupt stacks; all share one IDT.

## Interrupts and their stacks

The IDT has 256 gates. Each leads to a small stub that saves the registers
in the same 176-byte frame and calls one dispatcher, with interrupts off.

- **Breakpoint (3):** logged, then the kernel returns. The boot uses it to
  test the IDT.
- **Non-maskable interrupt, double fault, machine check (2, 8, 18):** each
  on a stack of its own. The kernel prints the registers and
  [stops the machine](Kernel#when-something-goes-wrong). A non-maskable
  interrupt sent by a core that has crashed halts the core without a word.
  One sent by a core that watches another's timer tells where a core with
  interrupts off is, and stops the machine when it has hung.
- **Other exceptions,** such as a page fault: one that translated code
  causes on Amiga memory ends only the program, with a bus error. Anywhere
  else the kernel prints the registers and stops the machine.
- **Timer (`0x40`):** on a stack of its own. Handles the tick, see
  [Tasks](#tasks), or ends a halt early, see [Time](#time).
- **Wake-up (`0xC0`) and flush request (`0xE0`) from another core:** on a
  stack they share. They end a halt, or drop old page translations.
- **Any other vector:** `unexpected interrupt`, and the machine stops.

Before a core prints its registers and stops the machine, it stops all the
others with a non-maskable interrupt. The timer has a stack of its own so
that its work takes no room from the task it interrupts.

## Time

- **The clock** is the time stamp counter, measured at boot against the
  PC's timer chip. Where that gives no rate, the HPET, the ACPI timer and
  the rate the processor reports are tried in turn. A rate outside 100 MHz
  to 10 GHz is refused. The
  kernel's delays and the Amiga timers count microseconds on it. Where the
  counters of the cores differ, the kernel keeps the clock from going
  backwards.
- **The timer** is the local APIC's, in x2APIC mode when the processor has
  it. It interrupts 1000 times a second on every core; a core other than
  core 0 that halts with nothing to run slows it to 10 a second. Core 0
  slows it to 100 a second while
  [the whole machine idles](Scheduler#the-tick-of-core-0).
- **The date** comes from the PC's CMOS clock, read once at boot and
  advanced by the clock from then on.

Without a timer the kernel runs on with interrupts off: tasks switch only
when they wait, and the system monitor does not open.

## The other cores

The kernel reads the ACPI processor table, remembers up to 64 cores and
starts those the firmware marks enabled, up to 32 with the boot core.
Without x2APIC, cores with an APIC number above 254 are left out. With four
cores the boot log holds, among others:

```
acpi: 4 cpus, 4 enabled
smp: 4 cpus online
smp: 4 cpus run tasks
```

A core that does not answer is logged as
`smp: cpu <n> apic <id> did not start`, and the
[system monitor](System-Monitor) shows it as `off`.

Each core is started with INIT and STARTUP interrupts, gets its own
descriptor tables, interrupt stacks and timer, and enters exec's idle loop.

The [library lock](Multiple-Cores#what-runs-side-by-side) is one word that
names the core that holds it and the core that owns it. `Forbid` makes its
core the owner, which keeps every other core out even while the owner runs
68000 code without the lock. A core that halts for the lock is noted
beside it, and whoever drops the lock wakes the next one. With one core
there is no library lock.

All cores share one cache of translated code. With several cores a core
drops the lock while it runs that code, unless the code has to keep it.

## Tasks

exec decides which task runs ([The scheduler](Scheduler) shows how). The
kernel gives it what that takes: a stack for each task, a way to swap
stacks, the end of a time slice, the time, and a way to sleep.

![What happens on a timer tick](images/kernel-timer-tick.svg)

- **Stacks.** Each task gets 64 KiB in the stack window, the boot shell
  120 KiB. The page below a stack is not mapped, so a stack that overflows
  faults instead of writing over its neighbour.
- **Supervisor stacks.** A program's own interrupt and exception handlers
  run in 68000 supervisor mode. The first time a task enters it from user
  mode, exec gives the task a supervisor stack of its own in Amiga memory,
  as large as the task's stack, but at least 8 KiB and at most 64 KiB. The
  frame goes there,
  never below the program's user stack pointer, which the program may
  point at its data. The stack is freed when the command ends. A boot
  block's program has one from its start.
- **Switching.** A switch saves RFLAGS and six registers on the old stack
  and loads them from the new one. A new task starts in a small entry
  routine that turns interrupts on and calls exec.
- **Preemption.** The timer interrupt switches nothing. Every fourth tick
  it sets a flag and ends the chain of translated blocks the core runs,
  and the task gives up the core after the block it is in. A chain also
  ends at a call into the system, at a block not yet translated, at a
  store to a nest count and at a flag from another core.
- **Forbid and Disable** are counters in exec. While one is held, the task
  does not look at the flag, and
  [every other core stands still](Multiple-Cores#forbid-and-disable).
  Neither turns the PC's interrupts off, so the ticks and the system
  monitor keep running.
- **A Forbid that waits for itself** is ended, which AmigaOS would not do.
  Under `Forbid` no input is polled, so a program that holds `Forbid` and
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
  interrupted by a switch; it runs until it waits or yields. A command that
  `System()`, `Execute()` or `RunCommand()` runs from a program's own code
  is preempted like the program;
  [The scheduler](Scheduler#commands-from-system) says when it is not.
- **Idle.** A core with no task to take
  [halts](Scheduler#idle-cores).

Each task has three kinds of state: the Amiga `Task` structure in Amiga memory, with the name, priority and
signals that programs read; the task context in exec, with the 68000
registers, the Forbid and Disable counts and when its sleep ends; and the
stack, which holds the x86-64 registers of a task that is not running.

## Next

[Devices](Kernel-Devices) covers the drivers, input and disks, and
[Display and graphics drivers](Kernel-Display) the picture. [When something goes wrong](Kernel#when-something-goes-wrong) says
what stops a program or the machine.
