# Multiple cores

Hombre runs Amiga tasks on every core of the PC at once. Two programs that
compute each get a core of their own.

AmigaOS was written for one processor, and its programs count on that. This
page takes each thing they count on and shows how Hombre keeps it working.

![The system monitor with three busy tasks on four cores](images/system-monitor-cores.png)

## What programs count on

| On one 68000 | On Hombre |
|---|---|
| The system's lists are safe. | [One lock](#what-runs-side-by-side) lets one core at a time into the system. |
| Priority decides who runs. | [The scheduler](#the-scheduler) runs only the highest ready priority, across all cores. |
| `Forbid` and `Disable` stop everyone. | [The other cores stand still](#forbid-and-disable) until `Permit` or `Enable`. |
| `ThisTask` in ExecBase is me. | [Each task sees its own](#execbase). |
| A lock keeps other tasks out. | [The system takes the same locks](#the-amigaos-locks). |
| A command I run with `System()` is my code. | [It takes turns as my code does](#commands-from-system). |
| Only one task runs at a time. | Not kept: tasks of one priority really run at once. [Shared data needs protection](#shared-memory). |

## What runs side by side

![Programs on every core, the system on one](images/cores-lock.svg)

The 68000 code of every task runs side by side: programs, the tasks they
start, and the libraries they load from disk.

Hombre's own code runs on one core at a time, behind a single **library
lock**: the built-in libraries and devices, the translator, the scheduler,
and native tasks such as HombreShell, the Workbench and the input tasks.
The system's lists are therefore changed by one core at a time, as on a
single 68000.

A core takes the lock when its task calls into the system, and drops it when
the task's own code goes on. 68000 code that the system calls in the middle
of its own work keeps the lock: hooks, BOOPSI dispatchers, `BeginIO`, and a
library's `Open` and `Close`.

### Waiting for the lock

![A core that waits for the lock halts](images/cores-wait.svg)

A core that finds the lock taken looks for it for 50 microseconds. Then it
halts until a core that lets go wakes it. Behind another task's `Forbid` it
halts at once. A halted core costs the host little.

The wait has an end. A core that has waited a millisecond gets a turn: then
only the core that holds `Forbid`, and other cores with a turn, may take the
lock before it. A halted core also looks again at each tick of its timer. The
system monitor counts the wait as idle.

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

## The scheduler

AmigaOS has one running task. Hombre has one for each core, and applies the
AmigaOS rules to all cores together.

### Priority decides

![Only the highest ready priority runs](images/cores-priority.svg)

A core takes a ready task only when no other core runs a higher priority.
So the tasks that run together share the highest ready priority, and a lower
task waits even while a core is free. Tasks of one priority take turns every
4 milliseconds when there are more of them than cores.

The system's tasks count too: input.device and Intuition's input task run at
priority 20, the Workbench at 1.

### Picking the next task

![How a core picks its next task](images/cores-pick.svg)

A new task runs first on the core that created it, and after that on any
core.

### Making another core switch

![How one core makes another switch](images/cores-switch.svg)

A core finishes the block of translated code it is in, a few instructions,
before it looks at its flag. For that short time a lower task can still run
beside a higher one.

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

## Forbid and Disable

![Forbid stops every other core](images/cores-forbid.svg)

`Forbid` and `Disable` stop every other core, as they stop every other task
on an Amiga. The other cores halt meanwhile. A task that waits lets the
others run, and gets its exclusion back when it wakes. A task that ends
gives it up.

Opening or closing a library or device stops the other cores for a moment
too, as AmigaOS does that under `Forbid`. While a task holds `Forbid`, no
device is polled and no timer request completes. `Disable` does not mask the
PC's interrupts.

The tasks the other cores ran wait on `TaskReady` meanwhile, so code that
walks the task lists under `Forbid` finds every task but itself. The system
monitor shows them at 0 percent:

![A task holding Forbid while the others are paused](images/system-monitor-forbid-cores.png)

`Forbid` waits for each core to finish its block. A core that has not stopped
within five seconds is a fault: the machine panics, and the log line
`m68k: no answer from cpu mask` names it. Time in which a virtual machine was
paused does not count.

## ExecBase

![One ExecBase, a few fields for each task](images/cores-execbase.svg)

`ThisTask`, `IDNestCnt` and `TDNestCnt` are each task's own, whatever the
other cores run. The inline `FORBID`, `PERMIT`, `DISABLE` and `ENABLE`
macros work like the calls. Writing to `INTENA` excludes nobody: there are
no custom chips.

Without `Forbid`, a task that runs on another core is on neither task list,
and more than one task can be `TS_RUN`.

## The AmigaOS locks

![A program's lock holds off the system's drawing](images/cores-amiga-locks.svg)

A task that holds a lock runs its own code without the library lock, so
another core can be inside the system meanwhile. The system therefore takes
the same locks, as AmigaOS does: graphics takes the RastPort's layer before
it draws, Intuition a window's layers, and DOS the semaphores of its list.

These calls lock: `LockLayer`, `LockLayerRom`, `AttemptLockLayerRom`,
`LockLayerInfo`, `LockLayers`, `ObtainGIRPort`, `BeginRefresh`, `LockIBase`,
`LockPubScreen`, `LockPubScreenList`, `LockDosList`, `AttemptLockDosList`
and `LockBitMapTagList`. A program that ends gives back the locks it still
holds. Calls that only read, such as `ReadPixel`, take none.

## Shared memory

![All cores share the same Amiga memory](images/cores-memory.svg)

Two tasks of the same priority really run at the same moment. `TAS`, `BSET`,
`BCLR` and `BCHG` on memory happen in one step, as on a 68000, so locks built
on them work. Other shared data needs a semaphore or `Forbid`. Locks made of
plain reads and writes, such as Peterson's, are not safe: an x86 core may read
before its own earlier write reaches the others.

## How many tasks

As on AmigaOS, memory limits the number of tasks and DOS processes. Each
task takes a stack of 64 KiB from the kernel's memory: what the PC has beyond
Amiga memory, and at least 64 MiB.

A task there is no room for is refused: `AddTask` returns 0 and the log says
why. The system monitor lists the first 512 tasks.

## In the system monitor

Press **F12**. The [system monitor](System-Monitor#cores) shows the load of
each core, and a `core` column: the core a task runs on, or in brackets the
one it ran on last.

![The same tasks sharing core 0](images/system-monitor-one-core.png)

**One core**, or the `C` key, puts every task on core 0, and **All cores**
spreads them again. Use it to find out whether a program fails only because
tasks run side by side. Every boot starts on all cores.

The monitor also works while a core stays inside the system, for example when
a program calls `Forbid` and then hangs in a command it started. After half a
second it lists the tasks and their cores, and **End** reaches the stuck one.

## Which cores start

The kernel starts every core that the ACPI tables mark enabled, up to 32.
Without x2APIC, cores with an APIC number above 254 are left out. A core
that does not answer is logged as `smp: cpu <n> apic <id> did not start`.
With four cores the serial log holds these lines, among others:

```
acpi: 4 cpus, 4 enabled
smp: 4 cpus online
smp: 4 cpus run tasks
```

With one core there is no library lock.

## Try it

`make run` gives the machine four cores, and `make run SMP=8` or `SMP=1`
another number. The test disk has four programs for this:

- `run mpbusy a`, then `run mpbusy b` within twenty seconds, print
  `mpbusy: A ran alongside B` on several cores.
- `mpstress` adds to shared counters with and without protection. With
  several cores the unprotected one reads `unguarded total lost updates`.
- `manytest` starts 48 commands at once and prints
  `manytest: 48 commands run at once`.
- `run spintest n` loops for good: start a few and watch them spread in the
  monitor. `run spintest t` holds `Forbid` for eight seconds first.
  `run spintest s` loops in a command started with `System()`.

The boot checks run on four cores, and `make check` ends with a few boots on
one. `make check-smp` starts machines of 1 to 8 cores. `make check-mp` runs
the programs above, `manytest` on four cores and on one, and `mpstress` on 16
and 32. `make check-idle` fails if an idle machine takes the lock more than
2500 times a second. The [developer notes](Developer-Notes#several-cores)
have the details.

## What programs can notice

- Programs at low priority pause on all cores while a task above them runs,
  the input tasks included.
- Programs that spend their time in library calls gain little, and each
  `Forbid` stops every core.
- `LockDosList` does not `Forbid`, so programs for AmigaOS 1.3 that count on
  it are not protected.

## Known limits

- A task that holds `Forbid`, or a hook or library function that runs long,
  keeps the other cores waiting until it is done. Input and sound can stall
  meanwhile.
- While a core other than core 0 stays inside the system, the monitor's
  memory and drive figures are old, and **Inspect** does not update.

## How it is built

The kernel starts each core with INIT and STARTUP interrupts. A core gets
its own descriptor tables, interrupt stacks and timer, then enters exec's
idle loop. Core 0 polls the devices. Every core has a timer of its own.

The library lock is one word that names the core that holds it and the core
that owns it. `Forbid` makes its core the owner, which keeps every other
core out, even while the owner runs 68000 code without the lock. A core that
halts for the lock is noted beside it, and whoever drops the lock wakes the
next one.

All cores share one cache of translated code. A core runs blocks in a chain
until a call into the system, a block not yet translated, a store to a nest
count, or a flag from its timer at a slice's end or from another core. With
several cores it drops the lock for the chain, unless the code has to keep
it; a single core chains blocks the same way. `test_library_lock`,
`test_sched`, `test_tick_pace` and `test_exec_cores` check these parts on
the host.

## See also

- [The kernel](Kernel): memory, interrupts and tasks as a whole.
- [System monitor](System-Monitor): what F12 shows and does.
- [Developer notes](Developer-Notes): make targets and boot checks.
