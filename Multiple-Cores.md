# Multiple cores

Hombre runs Amiga tasks on all the cores of the PC at once. Two programs
that compute run side by side, each on a core of its own.

AmigaOS programs were written for one processor, so Hombre keeps what they
rely on: priority still decides who runs, `Forbid` and `Disable` still stop
every other task, and the system's locks keep other tasks out. This page
says what runs side by side, what does not, and what a program can still
notice.

## At a glance

| | |
|---|---|
| Cores | Every core the firmware enables, up to 32. |
| Side by side | The 68000 code of different tasks. |
| One core at a time | The system's own code: libraries, translator and scheduler, behind one lock. |
| Priority | Only tasks of the highest ready priority run together. |
| `Forbid`, `Disable` | Every other core stands still until `Permit` or `Enable`. |
| Locks | `LockLayer`, `LockIBase`, `LockDosList` and their relatives exclude other tasks. |
| Devices | Served by core 0. |
| Turning it off | **One core** in the [system monitor](System-Monitor#cores) puts all tasks on core 0. |

![The system monitor with three busy tasks on four cores](images/system-monitor-cores.png)

## Which cores start

- The kernel reads the processor list in the ACPI tables and starts every
  core whose entry is marked enabled, up to 32 with the one it booted on.
- Entries that are only "online capable", places for processors that could
  be added while the machine runs, are not started. Neither are cores
  beyond the 32nd, nor, on a PC without x2APIC, cores with an APIC number
  above 254.
- A core that does not answer is logged as
  `smp: cpu <n> apic <id> did not start`, and Hombre goes on without it.
- The cores that run tasks are numbered from 0, the boot core. The system
  monitor shows the others as `off`.

The serial log of a machine with four cores holds these lines:

```
acpi: 4 cpus, 4 enabled
smp: cpu 1 apic 1 online
smp: cpu 2 apic 2 online
smp: cpu 3 apic 3 online
smp: 4 cpus online
smp: 4 cpus run tasks
```

With one core there is no library lock and nothing below about other cores
applies. The [AmigaOS locks](#the-amigaos-locks) work the same.

## What runs side by side

![Four cores and the library lock](images/cores-lock.svg)

**Side by side** runs the 68000 code of different tasks: commands started
from a shell, programs started from the Workbench, the tasks and processes
programs create, and the code of the libraries from disk that they call.

**One core at a time** runs everything Hombre itself does, behind a single
**library lock**:

- every call into a native library or device,
- translating 68000 code that has not run before,
- the scheduler, timer replies and the device polls,
- the tasks that are native code, such as HombreShell, the Workbench and
  the input tasks of Intuition and input.device.

A core takes the lock when its task calls into the system and drops it when
the task's own code goes on. A core with nothing to do drops it too, and
halts.

Some 68000 code keeps the lock, because the system calls it in the middle of
its own work:

- code that runs inside a library call of a program: a hook or a BOOPSI
  class dispatcher the library calls, the `BeginIO` that `DoIO` or `SendIO`
  calls, and the init, `Open`, `Close` and `Expunge` of a library or device;
- a command a program runs with `System()`, `Execute()` or `RunCommand()`,
  other than with `SYS_Asynch`;
- a [patch](#what-a-patch-runs-under) that Hombre's own code calls;
- code that runs from a device poll or a timer reply.

Code that one of the system's own tasks calls, and that is not inside
another run of 68000 code, is treated like a program's own: an input
handler, which input.device's task calls, runs without the lock.

The lock has no queue. A core that finds it taken spins until it is free.
Long system work, such as decoding a picture, lets the waiting cores in at
the points where it would give up the processor.

### What a patch runs under

A function replaced with `SetFunction` that a program calls through the jump
table is part of that program's code and runs without the lock. The same
patch reached from inside the system, because Hombre's own code calls the
function, runs with it.

## Priorities

Priority works across all cores, not per core.

- A core takes a ready task only when no other core runs a task of higher
  priority. The tasks that run together therefore share the highest
  priority. Tasks below it wait, even while cores are idle.
- When a task of higher priority starts to run, every core that runs a lower
  one leaves it at the end of its current block of translated code. For that
  long the two can overlap.
- With more tasks of one priority than there are cores, they take turns in
  slices of 4 milliseconds.
- A new task runs first on the core that created it, and after that on any
  core.

The system's own tasks count like any other. input.device and Intuition's
input task run at priority 20 and the Workbench at 1, so while they work,
programs at priority 0 pause on all cores. One busy task at priority 1 keeps
every task at 0 from running, as it does on an Amiga.

## Forbid and Disable

On an Amiga, nothing else runs while a task holds `Forbid` or `Disable`.
That holds on Hombre too: the other cores stand still until `Permit` or
`Enable`.

- Before `Forbid` or `Disable` takes effect, every core that runs translated
  code leaves it at its next block, and no other core can take the library
  lock until the holder lets go. Meanwhile none of them runs a program or the
  system's code.
- A task that blocks, in `Wait`, `WaitPort`, `Delay` or on a semaphore, lets
  the others run again, and gets its exclusion back when it resumes. A task
  that ends or crashes, or that the system monitor suspends or ends, gives
  it up.
- While a library or device is initialised, opened, closed or expunged, the
  other cores stand still too, as AmigaOS calls these under `Forbid`. Every
  `OpenLibrary` therefore pauses them for a moment.
- Nothing polls the devices and no timer request completes while a task holds
  `Forbid` or `Disable`. USB input is collected and delivered afterwards.
- `Disable` does not mask the PC's interrupts. The timers and the system
  monitor keep running.

### The inline macros

The `FORBID`, `PERMIT`, `DISABLE` and `ENABLE` macros change `TDNestCnt` and
`IDNestCnt` in ExecBase without calling exec. Hombre sees the store. A block
of translated code ends right after an instruction such as
`ADDQ.B #1,TDNestCnt(A6)`, and the other cores stand still before the next
instruction. A store to a nest count made with another addressing mode counts
too, from the end of its block.

Writing to `INTENA` alone excludes nobody: there are no custom chips, and the
write only changes memory.

### The task lists

While a task holds `Forbid` or `Disable`, the tasks that were running on the
other cores are on `TaskReady`, with the state `TS_READY`. Code that walks
`TaskReady` and `TaskWait` under `Forbid` finds every task but itself.

Without it, a task that runs on another core is on neither list, and more
than one task can be in the state `TS_RUN`. `FindTask` finds a running task
by its name all the same.

![A task holding Forbid while two others are paused](images/system-monitor-forbid-cores.png)

## The AmigaOS locks

These calls exclude other tasks. All but the visits to a public screen are
exec semaphores: a task waits for one as in `ObtainSemaphore`, and can take
it again while it holds it.

| Calls | What they lock |
|---|---|
| `LockLayer`, `UnlockLayer`, `LockLayerRom`, `UnlockLayerRom`, `AttemptLockLayerRom` | The layer's semaphore. |
| `LockLayerInfo`, `UnlockLayerInfo` | The `Layer_Info`'s semaphore. |
| `LockLayers`, `UnlockLayers` | The `Layer_Info` and all its layers. |
| `ObtainGIRPort`, `ReleaseGIRPort` | The layer of the gadget's RastPort. |
| `BeginRefresh`, `EndRefresh`, `GT_BeginRefresh`, `GT_EndRefresh` | The window's layers, from the first call to the second. |
| `LockIBase`, `UnlockIBase` | Intuition's own semaphore, which input handling and changes to screens and windows wait for. |
| `LockPubScreen`, `UnlockPubScreen` | A visit to a public screen. A screen with visitors cannot be closed or made private. |
| `LockPubScreenList`, `UnlockPubScreenList` | The list of public screens. |
| `LockDosList`, `AttemptLockDosList`, `UnLockDosList` | The semaphores of the DOS list, shared unless the flags ask to write. `LockDosList` does not `Forbid`. |
| `LockBitMapTagList`, `UnLockBitMap`, `UnLockBitMapTagList` | A deep bitmap and, for a window's, its layer (cybergraphics.library). Other bitmaps give 0. |

`WaitBlit` returns at once: a blit is done when its call returns.

A task that holds one of these runs its own code with the library lock free,
so another core can be inside the system meanwhile. The system's own code
therefore takes the same semaphores, as AmigaOS does:

- The drawing calls of graphics.library and cybergraphics.library take the
  lock of the RastPort's layer, and that of the bitmap if a program has
  locked it, and wait while another task holds them. `BltBitMap` takes only
  the destination's.
- Intuition takes a window's layers before it draws its frame, gadgets or
  requesters. While a task holds a screen's bitmap, the screen is not put
  together anew; what changed shows once the task lets go.
- Calls that change the DOS list, such as `AssignLock` and `AddDosEntry`,
  take its semaphores.
- `OpenWindow` and `CloseWindow` wait until they have the screen's locks.
- `MoveWindow`, `SizeWindow`, `ChangeWindowBox`, `ZipWindow`,
  `ActivateWindow` and the calls that move windows and screens to the front
  or back act at once when the locks are free. Otherwise Intuition's input
  task carries them out later, as the changes are asynchronous on AmigaOS
  too.

Code that cannot wait, such as a device poll, leaves the work for later:
input stays queued, a shell window and Intuition's frames and gadgets are
redrawn afterwards, and a disk change waits for the DOS list. Other drawing
of that kind is left out.

A task that is removed, and a program that ends, give back the system locks
they still hold, and the tasks that waited for them go on. A task removed by
another, and a program ended from the system monitor, give up their public
screen visits as well.

Calls that only read take no lock: `ReadPixel` and the other pixel reads,
the source of a blit, walking the DOS list. Adding and removing gadgets
takes none either.

## Memory

All cores see the same Amiga memory.

- A word, and a long at an address that is a multiple of four, is read or
  written in one access: another core never sees half of it. So is a long at
  another even address, unless it crosses a multiple of eight.
  `MOVEM` moves one register at a time.
- `TAS` is atomic between cores.
- No other instruction that reads and writes memory is. `ADDQ`, `SUBQ`,
  `OR`, `AND`, `BSET`, `BCLR` and the rest load, compute and store, and
  another core can store in between.
- The x86 processor may let a core read an address before its own earlier
  write to another one has reached the other cores. Locks built from plain
  reads and writes, such as Peterson's, are not safe. `TAS`, semaphores and
  `Forbid` are.
- `ThisTask`, `TDNestCnt` and `IDNestCnt` in ExecBase are each task's own:
  a program that reads them finds its own values, whatever the other cores
  run.

## Interrupts and devices

Every core has its own timer, 1000 interrupts a second, and ends a time
slice every 4 milliseconds. The cores interrupt one another to wake a halted
core, to make one give up its task and to have it forget old page
translations.

Core 0 looks after the devices. Its timer fetches the USB reports and runs
the system monitor, and the device polls run on it alone: mouse, keyboard,
sound, floppy changes, Intuition's ticks and the shell windows. While
another core keeps the library lock, they wait. A disk read or write is done
by whichever core runs the task that asks. Timer requests are completed by
any core. No device raises an interrupt.

## In the system monitor

Press **F12**. The [system monitor](System-Monitor#cores) shows:

- the load of every core that runs tasks, with the other cores `off`;
- a `core` column in the task list: the core a task runs on, in brackets the
  one it ran on last, and `-` for a task that has not run;
- each task's share of one core, added up over the cores it ran on.

While a task holds `Forbid` or `Disable`, the paused tasks still read `run`
on their cores, at 0.0 percent, and those cores show no load. A core that
spins while it waits for the library lock counts as busy.

**One core**, or the `C` key, puts every task on core 0. **All cores**, the
same key, spreads them again. Use it to find out whether a program fails only
because tasks run side by side.

- Every task on another core moves to core 0 as soon as it can be switched
  out. Waiting tasks run there when they wake.
- A task that holds `Forbid` or `Disable` stays on its core until it lets
  go, and meanwhile nothing else runs.
- A patched function that the system is calling finishes before its task
  moves, unless it waits or yields.
- Priorities and the library lock work as before. The other cores stay
  started and idle.
- The button is there only on a machine with several cores. Every boot starts
  on all of them.

## When a core crashes

A processor exception in the kernel or a library halts the machine,
whichever core it happens on. That core stops the others with a non-maskable
interrupt, prints its registers on the serial port and then `halting`,
`panic: cpu <n>` and `smp: stopped <n> cpus`. An Amiga program that crashes
still ends alone, and the rest runs on.

## Try it

`make run` gives the machine four cores. `SMP=` sets another number.

```sh
make run
make run SMP=8
make run SMP=1
```

The test disk, which `make run` boots without `DISK=`, has three programs for
this.

Two programs that watch each other count tell whether they run at the same
moment. Type the second command within twenty seconds of the first:

```
run mpbusy a
run mpbusy b
```

With several cores they print `mpbusy: A ran alongside B` and
`mpbusy: B ran alongside A`. With `SMP=1` they print `never ran alongside`.

`mpstress` has tasks add to shared counters under `Forbid`, `Disable`, a
semaphore, the inline `FORBID` and `LockDosList`, and one with no protection.
Each protected total must read `ok`. With several cores the unprotected one
reads `unguarded total lost updates`, which is what it is there to show.

`run spintest n` starts a program that loops for good. Start a few, open the
monitor and watch them spread over the cores. `run spintest t` holds
`Forbid` for eight seconds first.

Two make targets check all this headless:

| Target | What it does |
|---|---|
| `make check-smp` | Boots with 1, 2, 4 and 8 cores, and with places for cores that are not enabled, and crashes a core other than the first on purpose. |
| `make check-mp` | Runs `mpbusy`, `mpstress` and four spinning programs on four cores, and switches to one core and back. |

The other boot checks give the machine one core, except the few that name a
count of their own. `CORES=` gives the rest more, for example
`make check CORES=4`.

## What programs can notice

- Tasks of equal priority run at the same instant. A counter that two tasks
  raise with `ADDQ` and no protection loses counts, which a single 68000
  cannot do. Use a semaphore or `Forbid`.
- A task of higher priority can start while a lower one on another core
  finishes its block.
- Work at low priority pauses on all cores while a task above it runs, the
  input tasks included.
- A program that spends its time in library calls gains little: the calls run
  one at a time.
- A program that uses `Forbid` often gains less, and slows the others,
  because each one stops every core.
- More than one task can be `TS_RUN`, and without `Forbid` the running ones
  are on no task list.
- `LockDosList` does not `Forbid`. Code that counts on it, as programs for
  AmigaOS 1.3 may, is not protected from other tasks.
- A window that is moved or sized while its screen is locked changes a little
  later.

## Known limits

- All the system's own code shares one lock, and the lock has no queue. Under
  heavy load one core can wait much longer than another.
- A command run with `System()`, `Execute()` or `RunCommand()` runs inside
  that call. No time slice ends it, and it keeps the library lock except
  where it waits or a library call yields. While it computes, the other cores
  stop at their next call into the system, input and sound can stall, and the
  system monitor goes on showing its last picture.
- An idle core wakes with every tick of its timer and takes the lock to look
  for work.
- Reads and gadget list changes take no lock, see
  [above](#the-amigaos-locks).

## How it is built

This part is for people who work on Hombre.

| File | Holds |
|---|---|
| `kernel/smp.cpp` | Starting the other cores. |
| `kernel/task_cores.cpp` | The cores that run tasks: numbers, the lock, wake-ups, tick samples, halting. |
| `kernel/tlb.cpp`, `kernel/panic.cpp` | Flushing translations on all cores, and stopping them after a crash. |
| `common/library_lock.hpp` | The library lock. |
| `common/sched.hpp` | The scheduler, with a current task per core. |
| `common/m68k_jit.cpp` | The translator shared by the cores. |
| `common/libs/exec.cpp` | Tasks on several cores, `Forbid` and `Disable`. |
| `common/libs/lock_set.cpp` | How the libraries take several semaphores. |

**Starting.** The loader sets aside four pages below 1 MiB. The kernel puts
the start-up code there and sends each core an INIT and a STARTUP interrupt.
A core gets its own GDT, TSS, interrupt stacks and local APIC timer, and
halts. The kernel compares its time stamp counter with the boot core's, and
if the cores differ by more than 2 microseconds it keeps the clock from
going backwards. Once exec and the libraries are set up, each core moves to a
guarded stack of its own and enters exec's idle loop. With one core exec is
given no lock.

**The lock.** One word holds the core that has the lock and the core that
owns it. An owner, which `Forbid` and `Disable` make, shuts every other core
out even while it does not hold the lock. It still drops the lock while its
own 68000 code runs. There is no queue, because a core waiting in one would
stand in front of the owner. Dropping the lock saves the running task's
registers, run state and nest counts, and taking it loads them, so the
libraries see one machine and one current task.

**Translated code.** All cores share the code cache. A block is looked up
without the lock and translated with it. Only an outermost run of 68000 code
drops the lock and chains blocks, and only where the task could be switched
out or its core owns the lock. The chain ends, and the core takes the lock
again, at a native call, an exit, the end of its budget, a block not yet
translated, a store to a nest count or `ThisTask`, or an event for the
core. A core serialises before it enters code translated since it last did.
Flushing the cache first waits for every core to leave translated code. The
bytes of ExecBase that each task has of its own are reached through a pointer
per core, which aims at a private copy only while the core runs without the
lock.

**Scheduling.** Each core has a current task. A ready task can be tied to one
core: a new one to its creator's until it has run, and one whose core halted
on its stack, with nothing else to run, to that core. A core is woken with a
counter and an interrupt, and halts only if the counter is unchanged.
Removing, suspending or ending a task that runs on another core first brings
that core out of translated code. A removed task then runs no further, so its
memory can be freed.

**Memory management.** The page allocator, the kernel heap and the serial
port each have a small lock that interrupts cannot break into. Before an
unmapped or narrowed page is used again, every core flushes its translation.

**The monitor.** It runs in core 0's timer interrupt and takes the library
lock only if no core holds it at that moment; an owner does not keep it out.
Otherwise it skips the tick, and after half a second shows its last picture
of tasks and memory with the loads of the moment. Requests to suspend, resume
or end a task, or to change the cores, wait in a queue of four until a core
with the lock carries them out; **Reboot** needs none. When it opens it logs
`monitor: lock taken <n> waited <n> for <n> us max <n> us`. It also logs
`watchdog: task <name> ready for cpu core <n> not run for <n> ms` for a task
that one core alone may run and that has waited a second for it.

**Tests.** `test_library_lock`, `test_sched`, `test_exec_cores`,
`test_m68k_jit`, `test_amiga_locks`, `test_tlb` and `test_ap_trampoline`
run these parts on the host, some with a thread for each core.

## See also

- [The kernel](Kernel): memory, interrupts and tasks as a whole.
- [System monitor](System-Monitor): what F12 shows and does.
- [Developer notes](Developer-Notes): make targets and boot checks.
