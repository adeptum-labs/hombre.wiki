# Multiple cores

AmigaOS was written for one processor, and its programs count on that.
Hombre runs Amiga tasks on every core of the PC at once anyway: two
programs that compute each get a core of their own.

![The system monitor with three busy tasks on four cores](images/system-monitor-cores.png)

Hombre keeps what programs count on, with one exception:

- **The system's lists are safe.** One lock lets one core at a time into
  the system.
- **`Forbid` and `Disable` stop everyone.** The other cores stand still
  until `Permit` or `Enable`.
- **`ThisTask` in ExecBase is me.** Each task sees its own.
- **A lock keeps other tasks out.** The system takes the same locks.
- **Priority decides who runs.** Only the highest ready priority runs,
  across all cores.
- **Not kept: only one task runs at a time.** Tasks of one priority really
  run at once, so shared data needs protection.

To find out whether a program fails only because tasks run side by side,
put every task on one core with **One core** in the
[system monitor](System-Monitor#cores).

## What runs side by side

![Programs on every core, the system on one](images/cores-lock.svg)

The 68000 code of every task runs side by side: programs, the tasks they
start, and the libraries they load from disk.

Hombre's own code runs behind the **library lock**: the built-in libraries
and devices, the translator, the scheduler, and native tasks such as
HombreShell and the Workbench. So the system's lists are changed by one
core at a time, as on a single 68000. With one core there is no library
lock.

68000 code that the system calls in the middle of its own work keeps the
lock: hooks, BOOPSI dispatchers, `BeginIO`, and a library's `Open` and
`Close`.

## Forbid and Disable

![Forbid stops every other core](images/cores-forbid.svg)

`Forbid` and `Disable` stop every other core, as they stop every other
task on an Amiga. A task that ends while it holds one gives it up. Opening
or closing a library or device stops the other cores for a moment too, as
AmigaOS does that under `Forbid`.

![A task holding Forbid while the others are paused](images/system-monitor-forbid-cores.png)

Here the task marked **F** keeps core 2 and the others stand still on
theirs.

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
another core can be inside the system meanwhile. The system therefore
takes the same locks, as AmigaOS does: graphics takes the RastPort's layer
before it draws, Intuition a window's layers, and DOS the semaphores of
its list.

This covers the layer locks (`LockLayer`, `LockLayerInfo`, `LockLayers`
and their kin), `ObtainGIRPort`, `BeginRefresh`, `LockIBase`,
`LockPubScreen`, `LockDosList` and `LockBitMapTagList`. Calls that only
read, such as `ReadPixel`, take none. A program that ends gives back the
locks it still holds.

## Shared memory

![All cores share the same Amiga memory](images/cores-memory.svg)

Two tasks of the same priority really run at the same moment, so data they
share needs a semaphore or `Forbid`. Locks built on `TAS` work. Locks made
of plain reads and writes, such as Peterson's, do not: an x86 core may
read before its own earlier write reaches the others.

## Which task runs where

### Priority decides

![Only the highest ready priority runs](images/cores-priority.svg)

The tasks that run together share the highest ready priority. A lower task
waits even while a core is free. The system's tasks count too:
input.device and Intuition's input task run at priority 20, the Workbench
at 1. So a program at low priority pauses on all cores while a task above
it runs.

### Picking and switching

![How a core picks its next task](images/cores-pick.svg)

A new task runs first on the core that created it, and after that on any
core.

![How one core makes another switch](images/cores-switch.svg)

A core finishes the block of translated code it is in, a few instructions,
before it looks at its flag. For that short time a lower task can still
run beside a higher one.

### Commands from System()

![Commands started by System()](images/cores-system.svg)

A command started by a plain task, one that is not a DOS process, keeps
its core as well. `System()` with `SYS_Asynch` starts a process of its
own, which takes turns like any other.

### Idle cores

![Idle cores sleep](images/cores-idle.svg)

A core with nothing to run halts and leaves the library lock alone. A
shell that waits at its prompt sleeps until a key arrives. A core that
waits to enter the system halts too:

![A core that waits for the lock halts](images/cores-wait.svg)

Core 0's timer polls the devices, so it ticks 1000 times a second. It
slows to 100 a second while the whole machine idles: every core waits, no
program has the display, no sound plays, the system monitor is closed and
no input came for half a second. Input that comes while the tick is slow
is read up to 10 ms late.

![What Hombre costs the host](images/cores-cost.svg)

The [developer notes](Developer-Notes#host-cpu-use) show how to measure
your own PC.

### How many tasks

As on AmigaOS, memory limits the number of tasks and DOS processes. Each
task takes a stack of 64 KiB from the memory the kernel keeps for itself.
A task there is no room for is refused: `AddTask` returns 0 and the log
says why.

## A program that holds the display

Core 0's timer interrupt runs the copper and draws the
[chip set's display](Amiga-Hardware-Copper#what-shows), time the task it
interrupts loses. A game that waits for one line of the beam can miss it
there and wait a whole frame. So while a program shows a copper list of
its own, or a boot block program owns the machine, the program's task runs
on another core than core 0, when there is one. Once the program gives the
display back, its task runs on any core again.

## A program that waits in a loop

A game often waits in a short loop: for a line of the beam, for the
blitter, for a button, or for a flag that an interrupt sets. Such a loop
halts its core instead of spinning, until something could change what the
test finds.

- **What halts.** A short loop that only tests: it may read memory and
  one hardware register, but not store to memory, call a subroutine or
  keep a count from one turn to the next. A branch to itself, `bra.s *`,
  halts too.
- **Hardware a loop can wait for.** The beam position, the blitter's busy
  bit, interrupt requests, a CIA's interrupt register, and the mouse and
  joystick buttons. A loop that reads any other hardware register spins.
- **Waking.** A halt that has to end at a known moment, such as a line of
  the beam or a timer's underflow, is ended by a timer wake shortly before
  it. Input, an interrupt for the program, a task switch and a write to
  the hardware end a halt at once.
- **A wait on memory** halts until the next timer tick, so a store by
  another core is seen up to a millisecond late.
- **Core 0** does not halt so while a program has the display, as its tick
  then runs the copper and draws. On a PC with a single core such loops
  spin.

The system monitor counts a halted core as idle, so a game that waits for
its next frame shows its core mostly idle.

## What programs can notice

- A program that spends its time in library calls gains little from more
  cores.
- While a task holds `Forbid`, or a hook or library function runs long,
  the other cores wait and input can stall. Sound plays on under `Forbid`.
- `LockDosList` does not also call `Forbid`, as it does on AmigaOS: that
  would stop every core for as long as a task holds the list. Instead a
  task's `Forbid` waits until no other running task holds the DOS list for
  writing. So a program written for AmigaOS 1.3 that walks the DOS list
  under `Forbid` alone never finds it half changed. A writer that keeps
  the list for more than half a second does not hold `Forbid` up for good:
  the `Forbid` goes ahead, and the log names the writer.
- The other way round, while a task holds `Forbid` no other task gets the
  DOS list until the `Permit`, or until the forbidding task waits.

Next: the [developer notes](Developer-Notes#several-cores) list the test
programs for several cores.
