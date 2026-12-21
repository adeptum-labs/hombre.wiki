# Interrupts

A program that takes the machine over gets its own interrupt handlers
entered, as on a 68000. exec's vertical blank servers and software
interrupts run beside them.

## Hardware interrupts

At power-on the machine is as a Kickstart leaves it: INTENA is `$602C`,
the vectors `$08` to `$BC` name a system handler in the ROM range, and the
autovectors `$64` to `$7C` name stubs there that acknowledge their level
and return, for a program that chains to the old vector.

![From an interrupt request to a handler](images/hardware-interrupt-levels.svg)

A program that takes the machine over, as a game or demo does, puts its own handlers at the autovectors and enables what it wants in
INTENA. Hombre delivers levels 1 to 6 to the task that last wrote INTENA:

- **When.** A level is requested when the master bit is set and a request
  enabled in INTENA is pending: a bit of INTREQ, a new frame's vertical
  blank, or a CIA's interrupt line. The program takes it before its next
  block of code: after its own write to INTENA or INTREQ, after the
  tick's run of the copper and blitter, or at the 1 kHz tick. A program
  halted in a
  [wait loop](Multiple-Cores-Wait-Loops#a-program-that-waits-in-a-loop) is woken for
  its next timed interrupt. A program with its own handler at the level 4
  autovector is also woken by the processor's timer when the next of
  Paula's [audio requests](Amiga-Hardware-Paula#audio-interrupts) comes. A
  system stub left at an autovector is never entered by itself.
- **Held off.** Not while the task is in `Disable()`, which on an Amiga
  turns INTENA's master bit off, or while the mask holds the level off. A
  program that enables a request and disables it again within one block
  of code misses it.
- **Priority.** The highest level above the mask goes first. A higher
  level comes in over a lower level's handler; a lower one waits.
- **Once a frame.** The vertical blank enters level 3 once a frame. A
  write to INTREQ that clears VERTB ends the request until the next
  frame; one that leaves it set is still entered only once a frame, where
  a 68000 would take it again at once.
- **After the copper.** On the chips the copper starts its list again as a
  frame begins and runs the moves at its top before the processor can take
  the vertical blank. While a program's
  [copper list](Amiga-Hardware-Copper#running-the-list) runs, Hombre holds
  the program's vertical blank until the copper has started the frame, at
  most 1.25 ms. So a handler that rewrites the list or its bitplane
  pointers acts after the copper read them. Lower levels wait with it; a
  higher level still comes in.
  A request the copper itself raises with a MOVE to INTREQ, such as a
  line's RBF, holds the copper too until the program's handler for it has
  returned, so the handler's edits to the rest of the list come before the
  copper reads them, as on the chips.
- **Entry.** exec checks the handler at the autovector (non-zero, even, in
  memory) and the stack, pushes the processor's frame, the pc as a long
  and then SR on a 68000 and two bytes more on a 68020, sets S, clears T,
  raises the interrupt mask to the level and continues at the handler,
  which ends with `RTE`. A 68020 finds the autovectors at VBR. An
  interrupt taken in user mode stacks its frame on the task's
  [supervisor stack](Amiga-Hardware-Exceptions#the-supervisor-stack),
  never below the program's user stack pointer.
- **Other programs.** The interrupts never reach another task. A task
  that ends, or is ended, gives INTENA's ownership back with the hardware
  as the system had it: INTENA as before the program first wrote it,
  CIA-B's timers stopped with no source enabled or pending, and the
  system's vectors back. A program that writes INTENA after it
  does not reach a handler in the freed memory of the one before.

exec's
[vertical blank servers](#vertical-blank-servers) keep running
beside a program's level 3 handler, which on an Amiga would have replaced
them.

## SetIntVector

A program that leaves the autovectors alone and gives exec a handler with
`SetIntVector` has the system call it:

- **Which.** Any line of INTREQ but SOFTINT, which is `Cause`'s. The
  handler is called when its line is enabled and asks, while the level's
  autovector is still the system's. A program with its own handler at the
  autovector takes the level's requests itself.
- **Called** by a task of exec's, "interrupts", on a stack of its own, in
  supervisor mode with the mask at the line's level: A0 `$DFF000`, A1 its
  `is_Data`, A5 its `is_Code`, A6 ExecBase and D1 the requests that are
  enabled and pending. The highest level goes first, and the lowest line
  first within a level. No other task runs meanwhile, as with interrupts
  off.
- **Held off** while a task holds `Disable`. A task that holds only
  `Forbid` has its own core call the handlers.
- **The request.** The handler clears its request in INTREQ. One that
  leaves it set, and writes neither INTENA nor INTREQ, is not called again
  until such a write.
- **A handler that fails,** by not returning or faulting, is taken off its
  line.
- **At the end.** A program that ends with a handler in place has the line
  given back to the `Interrupt` that held it before.

## Vertical blank servers

![The start of a frame and the vertical blank servers](images/hardware-vblank.svg)

SysInfo times its speed test by counting frames with a vertical blank
server, while it holds `Forbid`. On Hombre no interrupt runs the server
chain, so exec calls the servers itself, once a frame.

`AddIntServer` and `RemIntServer` keep the server chains of PORTS, COPER,
VERTB, EXTER and NMI, by priority, as lists in ExecBase's `IntVects`. Only
the VERTB chain is ever called: nothing raises the others.

- **Once a frame.** A task of exec's, "vertical blank", waits for the start
  of each frame of the standard the machine runs at and calls every server
  of the chain in turn, on a stack of its own. The task starts with the
  first VERTB server and sleeps while the chain is empty. It also runs
  [software interrupts](#software-interrupts)
  that nothing else would run, on that stack.
- **Registers.** A server is called with A0 `$DFF000`, A1 its `is_Data`,
  A5 its `is_Code` and A6 ExecBase.
- **As with interrupts off.** The chain runs under Disable, so no other
  task runs meanwhile, on any core. A task that holds Disable keeps it
  out, as it keeps out a real interrupt.
- **Under Forbid.** Forbid keeps the task out, but not a real interrupt.
  So while a task holds Forbid and not Disable, its own core calls the
  servers of each new frame when it checks for preemption, at least once a
  millisecond. A frame's servers run once, by one or the other.
- **The Z flag.** VERTB servers return with Z set, and every server of the
  chain is called whatever it returns.
- **A server that fails,** by not returning, faulting or running too long,
  is taken off its chain, and the others run on.

`WaitTOF` waits for the start of the next frame, and `VBeamPos` gives the
line the beam is on.

A program that polls the chips sees INTREQR's VERTB bit set from the start
of each frame until it clears the bit with INTREQ. A program that has taken
the machine over, with its own handler at `$6C` and VERTB and the master
bit enabled in INTENA, has that handler entered once a frame as a level 3
interrupt ([hardware interrupts](#hardware-interrupts)),
and the servers run on beside it.

## Software interrupts

`Cause` puts an `Interrupt` on the SoftInts list of its priority, and a
message to a `PA_SOFTINT` port causes the port's `mp_SoftInt`. Each runs
once, the highest priority first, as at level 1: in supervisor mode, with
A0 `$DFF000`, A1 `is_Data`, A5 `is_Code` and A6 ExecBase.

- **When.** As soon as interrupts allow: before `Cause` or `Enable` returns
  to the program, between two chains of translated blocks, or after the
  vertical blank servers. When nothing else would run it, as when every
  task waits, exec's "vertical blank" task does.
- **Held off.** `Disable()`, an interrupt level of 1 or above, a running
  vertical blank server and a running software interrupt keep the next one
  waiting, so they never nest.
- **Limits.** One round runs at most 64. A handler that does not return is
  stopped and logged, and a broken SoftInts list is emptied.

[When something goes wrong](Kernel#when-something-goes-wrong) lists what
stops a program.
