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
| Priority decides who runs. | [The scheduler](Scheduler#priority-decides) runs only the highest ready priority, across all cores. |
| `Forbid` and `Disable` stop everyone. | [The other cores stand still](#forbid-and-disable) until `Permit` or `Enable`. |
| `ThisTask` in ExecBase is me. | [Each task sees its own](#execbase). |
| A lock keeps other tasks out. | [The system takes the same locks](#the-amigaos-locks). |
| A command I run with `System()` is my code. | [It takes turns as my code does](Scheduler#commands-from-system). |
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

## The scheduler

Each core runs a task of its own, and priority counts across all cores. A
core with nothing to run halts. [The scheduler](Scheduler) shows how tasks
are picked and switched, how commands from `System()` take turns, what idle
cores cost and how many tasks there can be.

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

All cores share one cache of translated code. With several cores a core drops
the lock while it runs that code, unless the code has to keep it.
`test_library_lock` and `test_exec_cores` check these parts on the host.

## See also

- [The scheduler](Scheduler): which task runs on which core.
- [The kernel](Kernel): memory, interrupts and tasks as a whole.
- [System monitor](System-Monitor): what F12 shows and does.
- [Developer notes](Developer-Notes): make targets and boot checks.
