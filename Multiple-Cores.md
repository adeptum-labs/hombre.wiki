# Multiple cores

AmigaOS was written for one processor, and its programs count on that.
Hombre runs Amiga tasks on every core of the PC at once anyway: two
programs that compute each get a core of their own.

![The system monitor with three busy tasks on four cores](images/system-monitor-cores.png)

Hombre keeps what programs count on, with one exception:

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
HombreShell and the Workbench. So the system's lists are changed by one
core at a time, as on a single 68000.

68000 code that the system calls in the middle of its own work keeps the
lock: hooks, BOOPSI dispatchers, `BeginIO`, and a library's `Open` and
`Close`. A `Forbid` in such code takes effect at once, even while another
task changes the DOS list.

## Forbid and Disable

![Forbid stops every other core](images/cores-forbid.svg)

`Forbid` and `Disable` stop every other core, as they stop every other
task on an Amiga. A task that ends while it holds one gives it up.

Opening or closing a library or device stops the other cores for a moment
too, as AmigaOS does that under `Forbid`. Code that walks the task lists
under `Forbid` finds every task but itself: the tasks the other cores ran
wait on `TaskReady` meanwhile.

A task's first `Forbid` waits while a task on another core changes the DOS
list, so that it never stops that task halfway through
([below](#what-programs-can-notice)).

## ExecBase

![One ExecBase, a few fields for each task](images/cores-execbase.svg)

Two things differ from an Amiga. Without `Forbid`, a task that runs on
another core is on neither task list, and more than one task can be
`TS_RUN`. And writing to `INTENA` excludes nobody: its bits only turn on a
program's own [interrupts](Amiga-Hardware-Exceptions#hardware-interrupts).

## The AmigaOS locks

![A program's lock holds off the system's drawing](images/cores-amiga-locks.svg)

A task that holds a lock runs its own code without the library lock, so
another core can be inside the system meanwhile. The system therefore takes
the same locks, as AmigaOS does: graphics takes the RastPort's layer before
it draws, Intuition a window's layers, and DOS the semaphores of its list.

These calls lock: `LockLayer`, `LockLayerRom`, `AttemptLockLayerRom`,
`LockLayerInfo`, `LockLayers`, `ObtainGIRPort`, `BeginRefresh`,
`LockIBase`, `LockPubScreen`, `LockPubScreenList`, `LockDosList`,
`AttemptLockDosList` and `LockBitMapTagList`. Calls that only read, such
as `ReadPixel`, take none. A program that ends gives back the locks it
still holds.

## Shared memory

![All cores share the same Amiga memory](images/cores-memory.svg)

Two tasks of the same priority really run at the same moment, so data they
share needs a semaphore or `Forbid`. Locks built on `TAS` work. Locks made
of plain reads and writes, such as Peterson's, do not: an x86 core may read
before its own earlier write reaches the others.

## A program that holds the display

Core 0's timer interrupt runs the copper and draws the
[chip set's display](Amiga-Hardware-Copper#what-shows), for up to 750 µs
a tick, time the task it interrupts loses. A game that waits for one line
of the beam, 64 µs, can miss it there and wait a whole frame, and its
music slows down with it. So while a program shows a copper list of its
own, or a boot block program owns the machine, and other cores run tasks
too, the program's task runs on one of those. It moves at its next block
of translated code, also when it never waits.

- Other tasks, the program's own included, still run on core 0.
- A task that holds `Forbid` or `Disable` stays where it is until it lets
  go.
- With **One core**, or on a PC with a single core, it stays on core 0.
- Once the program gives the display back, its task runs on any core
  again.

The `core` figure of the
[system monitor's chip set figures](System-Monitor#chip-set-figures)
shows where it runs.

## A program that waits in a loop

A loop of one test and a branch back to it, such as a game's wait for a
line of the beam, for a button or for a flag that an interrupt or another
task sets, halts its core instead of spinning, until something could
change what the test finds. A branch to itself, `bra.s *`, halts too.

Core 0 does not halt so while a program has the display, as its tick then
runs the copper and draws. So with **One core**, or on a PC with a single
core, such a program's loops spin. Without a program on the display, core
0 halts like the others.

- A wait on memory spins for 100 µs, then halts until the next timer tick.
  A store by another core is therefore seen up to a millisecond late.
- A wait on [hardware](#hardware-a-loop-can-wait-for) halts at once.
- A longer loop halts the same way: up to 32 instructions straight from
  the first to a branch back to it, whose other branches all leave it,
  such as a menu that waits for one of two flags, or a frame wait that
  looks at two counters. It may load registers from memory and work on
  them, but not keep a count from one turn to the next, call a
  subroutine or store to memory. Another core or DMA may write the same
  place, which the loop's own store would then no longer write over. It
  may read one hardware register, at one address and size.
- A loop that writes constants to `INTENA`, as a game does that holds an
  interrupt off around its look at the counters, halts too if a turn
  leaves `INTENA` as it found it and enables nothing on the way that is
  not enabled between turns. A loop that opens interrupts for one look and
  closes them again spins, since halted it would never take them. This is
  checked before every halt, so a change by another task counts. The halt
  ends before the vertical blank, a CIA timer or the disk's DMA can come
  due. Such a loop cannot also read a hardware register.
- A halt that has to end at a known moment, such as a line of the beam,
  the end of a blit or a CIA timer's underflow, is ended by a timer wake
  250 µs before it, or by the tick if that comes first. Closer than that
  the loop spins.
- The program's next timed interrupt ends a halt the same way, so the
  program takes it on time.
- An interrupt for the program, a task switch, a request from the monitor
  and code written over end a halt at once. So does a change of the
  hardware that time does not foretell: the mouse, a button, a key or the
  joystick, a write to `INTENA`, `INTREQ` or a CIA, the end of the
  copper's blit, or another video standard.
- Only a task's own code halts, never code a library calls back, and
  never a loop that stores to any hardware register but `INTENA`.

### Hardware a loop can wait for

| The loop reads | It halts |
|---|---|
| `VPOSR` or `VHPOSR`, the beam, as a byte, word or long | Until the beam reaches a position that ends the loop, or sooner. |
| `DMACONR`, as in a wait for the blitter | Until the blit ends. A blit that ends within 250 µs is spun for. |
| `INTREQR` | Until a request it looks for can come due. A wait that depends on `DSKSYNC` spins. |
| A CIA's ICR | Until a CIA timer it looks for underflows, or a key arrives. A wait that depends on the alarm bit spins. |
| CIA-A's PRA, `$BFE001`, as in a wait for the left or fire button | Until an input changes. A wait that depends on the floppy lines spins. |
| `POTGOR`, `JOY0DAT`, `JOY1DAT` | Until an input changes. `JOY0DAT` and `JOY1DAT` spin for a program that has not [taken the machine](Compatibility-and-Status-Programs#programs-that-take-the-machine-over). |

A loop that reads any other hardware register spins.

The [system monitor](System-Monitor#what-it-shows) counts a halted core as
idle, so a game that waits for the beam or for its next frame shows its
core mostly idle.

## What programs can notice

- A program at low priority pauses on all cores while a task above it
  runs, the input tasks included ([The scheduler](Scheduler#priority-decides)).
- A program that spends its time in library calls gains little from more
  cores.
- While a task holds `Forbid`, or a hook or library function runs long, the
  other cores wait and input can stall. Sound stalls too while a hook or
  library function runs long, but plays on under `Forbid`. Under `Forbid`
  no other device is polled and no timer request completes, unless exec
  ends the Forbid of a task that
  [waits under it for its own gadget](Kernel-Processor#tasks).
- `LockDosList` does not also call `Forbid`, as it does on AmigaOS: that
  would stop every core for as long as a task holds the list. Instead a
  task's `Forbid` waits until no other task that runs, or is ready to,
  holds the DOS list for writing. So a program written for AmigaOS 1.3
  that walks the DOS list under `Forbid` alone never finds it half
  changed.
  - A writer that waits or is suspended does not hold `Forbid` up. It
    changes nothing until it runs again, and on AmigaOS a `Wait` ends the
    writer's `Forbid` too.
  - A writer that keeps the list for more than half a second does not hold
    `Forbid` up for good: the `Forbid` goes ahead, and the log names the
    writer once. Later `Forbid`s wait for that writer again only once it
    has let go of the list. Time that the waiting task spends behind
    another task's `Forbid` does not count towards the half second.
  - Two `Forbid`s do not wait at all: one a task takes up again when its
    `Wait` returns, and one it takes under `Disable`, which stays in force
    after the `Enable`. Nor does one in a hook, BOOPSI dispatcher or
    `BeginIO` ([above](#what-runs-side-by-side)).
  - The other way round, while a task holds `Forbid` no other task gets the
    DOS list. Its `LockDosList` or `AttemptLockDosList` runs only after the
    `Permit`, or once the forbidding task waits, as on AmigaOS. Under its own
    `Forbid` a task's `AttemptLockDosList` returns 0 while a waiting task
    holds the list for writing.
  - With tasks on one core, as the system monitor's **One core** leaves
    them, a task that holds the DOS list for writing keeps its core from
    the tasks of its own priority until it lets go. A task of higher
    priority can still interrupt it, and a writer on another core moves to
    the one core in the middle of its change when **One core** is chosen.
    A task that forbids while such a writer is ready to run hands it the
    core: the writer keeps it from every task until it lets go, for half a
    second at most, and only then does the `Forbid` take effect. On a PC
    with a single core none of this happens, and a `Forbid` can find the
    list half changed.
  - Only the DOS list works this way. The other locks, such as a layer's or
    `LockIBase`, never hold `Forbid` up, and the DOS list never waits for
    them.

To find out whether a program fails only because tasks run side by side,
put every task on one core with **One core** in the
[system monitor](System-Monitor#cores).

## Next

[The scheduler](Scheduler) shows which task runs on which core.
[Processor and tasks](Kernel-Processor#the-other-cores) shows how the
cores start and how the lock is built, and the
[developer notes](Developer-Notes#several-cores) list the test programs
for several cores.
