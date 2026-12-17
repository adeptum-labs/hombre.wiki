# The scheduler

AmigaOS has one running task. Hombre has one for each core, and applies the
AmigaOS rules to all of them together. The pictures below show how.

## Priority decides

![Only the highest ready priority runs](images/cores-priority.svg)

The tasks that run together share the highest ready priority. A lower task
waits even while a core is free. The system's tasks count too:
input.device and Intuition's input task run at priority 20, the Workbench
at 1.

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

A command started by a plain task, one that is not a DOS process, keeps
its core as well. `System()` with `SYS_Asynch` starts a process of its
own, which takes turns like any other.

## Idle cores

![Idle cores sleep](images/cores-idle.svg)

A core with nothing to run halts and leaves the
[library lock](Multiple-Cores#what-runs-side-by-side) alone. A shell that
waits at its prompt sleeps until a key arrives, and so does a program that
waits for a line from its console.

### The tick of core 0

Core 0's timer polls the devices, so it ticks 1000 times a second. It
slows to 100 a second while the whole machine idles, which is while all of
these hold:

- Every core waits with nothing to run.
- No program has the display or takes the chips' interrupts.
- No sound plays, and the sound card's stream has stopped.
- The system monitor is closed.
- No key is held, and no input came for half a second.
- The network has been still for half a second.
- No sleeping task or timer request is due within 11 ms.

The fast tick comes back as soon as core 0's halt ends. Input that comes
while the tick is slow is read up to 10 ms late. The sad disk slows the
tick too while the system monitor is closed.

### Waiting for the lock

![A core that waits for the lock halts](images/cores-wait.svg)

A core that waits to enter the system halts too. The system monitor counts
the wait as idle.

### What an idle machine costs

![What Hombre costs the host](images/cores-cost.svg)

The [developer notes](Developer-Notes-Boot-Checks#host-cpu-use) show how to measure
your own PC.

## How many tasks

As on AmigaOS, memory limits the number of tasks and DOS processes. Each
task takes a stack of 64 KiB from the memory the
[kernel](Kernel#amiga-memory) keeps for itself. A task there is no room
for is refused: `AddTask` returns 0 and the log says why.

## Next

[Processor and tasks](Kernel-Processor#tasks) covers stacks, time slices
and the timer tick, and the [system monitor](System-Monitor) shows the
core each task runs on.
