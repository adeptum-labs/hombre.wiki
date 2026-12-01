# The scheduler

AmigaOS has one running task. Hombre has one for each core, and applies the
AmigaOS rules to all cores together.

## Priority decides

![Only the highest ready priority runs](images/cores-priority.svg)

A core takes a ready task only when no other core runs a higher priority.
So the tasks that run together share the highest ready priority, and a lower
task waits even while a core is free. Tasks of one priority take turns every
4 milliseconds when there are more of them than cores.

The system's tasks count too: input.device and Intuition's input task run at
priority 20, the Workbench at 1.

## Picking the next task

![How a core picks its next task](images/cores-pick.svg)

A new task runs first on the core that created it, and after that on any
core.

## Making another core switch

![How one core makes another switch](images/cores-switch.svg)

A core finishes the block of translated code it is in, a few instructions,
before it looks at its flag. For that short time a lower task can still run
beside a higher one.

## Commands from System()

![Commands started by System()](images/cores-system.svg)

`Execute()`, `RunCommand()` and `System()` run a command on the caller's
task. Called from the program's own code, the command takes turns with
other tasks and runs without the lock, as its caller does.

Under `Forbid` or `Disable`, or called by a hook, a BOOPSI dispatcher or a
library's `Open` or `Close`, the command keeps the lock. So does one that a
plain task, not a DOS process, starts. No time slice ends it then: it runs
until it ends or waits. `System()` with `SYS_Asynch` starts a process of its
own, which takes turns like any other.

## Idle cores

![Idle cores sleep](images/cores-idle.svg)

A core with nothing to run halts and leaves the lock alone. Any core but
core 0 also slows its timer from 1000 ticks a second to 10, until another
core wakes it with work. Core 0 keeps the fast timer: at each tick it polls
the keyboard, the mouse and the disks.

A shell that waits at its prompt sleeps until a key arrives. So does a
program that waits for a line from its console.

### What an idle machine costs

![What Hombre costs the host](images/cores-cost.svg)

Extra cores therefore add little to what an idle machine costs the host.
For example, on one PC under KVM, the shell at its prompt took 13.3 % of
one host thread on one core, 14.6 % on four and 14.2 % on eight.

A program that spins under `Forbid`, or inside `System()`, took about 105 %
on four cores and on eight: one thread for the busy core, while the others
halt. Other PCs give other figures; the
[developer notes](Developer-Notes#host-cpu-use) say how to measure yours.

## How many tasks

As on AmigaOS, memory limits the number of tasks and DOS processes. Each
task takes a stack of 64 KiB from the kernel's memory: what the PC has beyond
Amiga memory, and at least 64 MiB.

A task there is no room for is refused: `AddTask` returns 0 and the log says
why. The system monitor lists the first 512 tasks.

## How it is built

A core runs translated blocks in a chain until a call into the system, a
block not yet translated, a store to a nest count, or a flag from its timer
at a slice's end or from another core. One core and several chain them the
same way. `test_sched` and `test_tick_pace` check the scheduler and the
timer's pace on the host.

## See also

- [Multiple cores](Multiple-Cores): what programs count on and how it is
  kept.
- [The kernel](Kernel): memory, interrupts and tasks as a whole.
- [System monitor](System-Monitor): the core each task runs on.
