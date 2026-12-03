# Multiple cores

Hombre runs Amiga tasks on every core of the PC at once. Two programs that
compute each get a core of their own.

![The system monitor with three busy tasks on four cores](images/system-monitor-cores.png)

AmigaOS was written for one processor, and its programs count on that.
Hombre keeps what they count on, with one exception:

| On one 68000 | On Hombre |
|---|---|
| The system's lists are safe. | [One lock](#what-runs-side-by-side) lets one core at a time into the system. |
| `Forbid` and `Disable` stop everyone. | [The other cores stand still](#forbid-and-disable) until `Permit` or `Enable`. |
| `ThisTask` in ExecBase is me. | [Each task sees its own](#execbase). |
| A lock keeps other tasks out. | [The system takes the same locks](#the-amigaos-locks). |
| Priority decides who runs. | [The scheduler](Scheduler#priority-decides) runs only the highest ready priority, across all cores. |
| Only one task runs at a time. | Not kept: tasks of one priority really run at once. [Shared data needs protection](#shared-memory). |

## What runs side by side

![Programs on every core, the system on one](images/cores-lock.svg)

The 68000 code of every task runs side by side: programs, the tasks they
start, and the libraries they load from disk.

Hombre's own code runs behind the **library lock**: the built-in libraries
and devices, the translator, the scheduler, and native tasks such as
HombreShell and the Workbench. The system's lists are therefore changed by
one core at a time, as on a single 68000.

68000 code that the system calls in the middle of its own work keeps the
lock: hooks, BOOPSI dispatchers, `BeginIO`, and a library's `Open` and
`Close`.

## Forbid and Disable

![Forbid stops every other core](images/cores-forbid.svg)

`Forbid` and `Disable` stop every other core, as they stop every other task
on an Amiga. A task that ends while it holds one gives it up.

Opening or closing a library or device stops the other cores for a moment
too, as AmigaOS does that under `Forbid`. Code that walks the task lists
under `Forbid` finds every task but itself: the tasks the other cores ran
wait on `TaskReady` meanwhile.

## ExecBase

![One ExecBase, a few fields for each task](images/cores-execbase.svg)

Two things differ from an Amiga. Without `Forbid`, a task that runs on
another core is on neither task list, and more than one task can be
`TS_RUN`. And writing to `INTENA` excludes nobody: its bits only turn on a
program's own
[interrupts](Amiga-Hardware-Exceptions#hardware-interrupts).

## The AmigaOS locks

![A program's lock holds off the system's drawing](images/cores-amiga-locks.svg)

A task that holds a lock runs its own code without the library lock, so
another core can be inside the system meanwhile. The system therefore takes
the same locks, as AmigaOS does: graphics takes the RastPort's layer before
it draws, Intuition a window's layers, and DOS the semaphores of its list.

These calls lock: `LockLayer`, `LockLayerRom`, `AttemptLockLayerRom`,
`LockLayerInfo`, `LockLayers`, `ObtainGIRPort`, `BeginRefresh`, `LockIBase`,
`LockPubScreen`, `LockPubScreenList`, `LockDosList`, `AttemptLockDosList`
and `LockBitMapTagList`. Calls that only read, such as `ReadPixel`, take
none. A program that ends gives back the locks it still holds.

## Shared memory

![All cores share the same Amiga memory](images/cores-memory.svg)

Two tasks of the same priority really run at the same moment, so data they
share needs a semaphore or `Forbid`. Locks built on `TAS` work. Locks made
of plain reads and writes, such as Peterson's, do not: an x86 core may read
before its own earlier write reaches the others.

## What programs can notice

- A program at low priority pauses on all cores while a task above it runs,
  the input tasks included. See [The scheduler](Scheduler#priority-decides).
- A program that spends its time in library calls gains little from more
  cores.
- While a task holds `Forbid`, or a hook or library function runs long, the
  other cores wait and input can stall. Sound can stall too while a hook
  or library function runs long; under `Forbid` it plays on. Under `Forbid`
  no other device is polled and no timer request completes, unless exec
  ends the Forbid of a task that
  [waits under it for its own gadget](Kernel-Processor#tasks).
- `LockDosList` does not also call `Forbid`, as it does on AmigaOS. A
  program written for AmigaOS 1.3 that walks the DOS list under `Forbid`
  alone is not protected from one that changes it under `LockDosList`.

To find out whether a program fails only because tasks run side by side,
put every task on one core with **One core** in the
[system monitor](System-Monitor#cores).

## See also

- [The scheduler](Scheduler): which task runs on which core, and what idle
  and waiting cores do.
- [The kernel](Kernel-Processor#the-other-cores): which cores start and how the lock
  is built.
- [Developer notes](Developer-Notes#several-cores): the test programs and
  boot checks for several cores.
