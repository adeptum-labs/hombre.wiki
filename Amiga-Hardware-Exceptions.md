# Processor exceptions and tc_TrapCode

SysInfo finds out which processor it runs on by installing a trap handler
in its task's `tc_TrapCode` and running instructions that may fault.
Hombre delivers such an exception to the task's handler as exec does on a
68000, with the same frame and the same `RTE`. This page also covers how a
program's own interrupt handlers and software interrupts are entered.

![A processor exception, delivered](images/hardware-trap-frame.svg)

## Which exceptions

| Vector | Cause | pc stacked |
|---|---|---|
| 4 | `ILLEGAL` and opcodes the 68000 does not have | the instruction |
| 5 | Division by zero | the next instruction |
| 6 | `CHK` out of bounds | the next instruction |
| 7 | `TRAPV` with V set | the next instruction |
| 8 | A privileged instruction in user mode, `RTE` included | the instruction |
| 11 | A line F opcode | the instruction |
| 32 to 47 | `TRAP #0` to `TRAP #15` | the next instruction |

Bus errors and address errors never reach the handler: they stop the
program. Nor do line A opcodes, which are how 68000 code calls Hombre's
libraries.

## Delivery

When one of these exceptions happens, exec:

1. Checks that the task has a handler of its own, that A7 is even, and that
   the 10 bytes below A7 are guest memory. When A7 lies inside the task's
   stack, the 10 bytes must too, so a handler that faults again stops at
   the bottom of the stack instead of running down through memory.
2. Saves A7 in USP when the task was in user mode.
3. Pushes the frame: the pc as a long, SR as a word, then the vector
   number as a long, which ends up at the new A7.
4. Sets the S bit, clears the T bit, leaves the interrupt mask as it was,
   and continues at `tc_TrapCode`.

A7 is not banked: there is no separate supervisor stack, and the frame
lies on the task's own stack.

## The handler

- **Return.** The handler takes the vector number off with
  `ADDQ.L #4,SP` and returns with `RTE`, which pops SR and then the pc,
  adds 6 to A7 and keeps the SR bits a 68000 has (`$A71F`). In user mode
  `RTE` is a privilege violation.
- **exec's handler.** A task added without a handler of its own gets exec's
  in `tc_TrapCode`, which ExecBase also holds in `TaskTrapCode`. It stops
  the program the way the exception would have without a handler.
- **Passing on.** A program's handler can pass an exception on by jumping
  to exec's with the frame as it found it.
- **No frame.** A task whose `tc_TrapCode` is still exec's, or is 0, gets
  no frame: it is stopped at once.

## A boot block program

A program started from a disk's
[boot block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block)
owns the machine, so its exceptions go through the 68000's vector table
instead: a 6-byte frame of SR and pc on its current stack, supervisor
mode, and `RTE` back. A7 is not banked here either. A vector that is
missing or odd ends the program as the exception would have. Every other
task keeps `tc_TrapCode`, even when the table holds vectors.

## Supervisor

exec's `Supervisor` enters supervisor mode the same way, for the function
at A5:

- **Entry.** It replaces the return address on A7 with a frame of the
  caller's SR and that address, sets S, clears T and continues at the
  function.
- **Return.** The function ends with `RTE`, which returns to the caller
  with its SR as it was and A7 as after an `RTS`. The registers are the
  function's result; Forbid and Disable stay as they were.
- **USP.** Called in user mode, USP holds A7 as the caller has it once the
  call is over; called in supervisor mode, USP is left alone.
- **Failures.** A frame that would go below the task's stack stops the
  program as a privilege violation, and a function at an odd address or
  outside memory stops it at the fetch, as on a 68000.
- **Exceptions inside.** An exception inside the function, such as `MOVEC`
  on a 68000, goes to `tc_TrapCode` as above.

`SuperState` puts the caller in supervisor mode on the stack it is on and
returns that stack, or 0 when it was there already. `UserState` goes back
to user mode, keeping the interrupt level and the condition codes.

## Hardware interrupts

A program that takes the machine over, as a demo does, installs handlers
at the level 3 and level 6 autovectors, `$6C` and `$78`, and enables
VERTB, EXTER and the master bit in INTENA, with a CIA-B timer started for
level 6. A boot block program may also install one at level 2, `$68`, and
enable PORTS for its keyboard. Hombre delivers those levels, and only
those, to the task that last wrote INTENA:

- **When.** Each processor's 1 kHz tick checks whether the task it runs
  owns INTENA and whether a level is requested:
  - level 6 when CIA-B requests, or EXTER is set in INTREQ, with EXTER and
    the master bit enabled;
  - level 3 when VERTB and the master bit are enabled and a frame has begun
    that the handler has neither cleared in INTREQ nor been entered for, or
    VERTB was set in INTREQ;
  - level 2, for a boot block program with a handler at `$68`, when CIA-A
    requests, or PORTS is set in INTREQ, with PORTS and the master bit
    enabled.

  The processor then takes the interrupt before its next block of code,
  unless the task is in `Disable()`, which on an Amiga turns INTENA's
  master bit off. A request lost to a task switch, or held off by
  `Disable()` or the mask, is raised again at the next tick.
- **Priority.** Level 6 goes first, then 3, then 2. A higher level comes
  in over a lower level's handler; a lower one waits while a higher
  handler runs.
- **Once a frame.** The level 3 handler is entered once a frame. Its write
  to INTREQ that clears VERTB ends the request until the next frame; one
  that leaves VERTB set is still entered only once a frame, where a 68000
  would take it again at once.
- **Entry.** exec checks the handler at the autovector (non-zero, even, in
  memory) and the stack, pushes a 68000 frame, the pc as a long and then
  SR, sets S, clears T, raises the interrupt mask to the level and
  continues at the handler, which ends with `RTE`.
- **Other programs.** The interrupts never reach another task. A task
  that ends, or is ended, gives INTENA's ownership back with the hardware
  as the system had it: INTENA as before the program first wrote it,
  CIA-B's timers stopped with no source enabled or pending, and `$6C` and
  `$78` the system's vectors again. A program that writes INTENA after it
  does not reach a handler in the freed memory of the one before.

Hombre's own interrupts serve the other levels, and exec's
[vertical blank servers](Amiga-Hardware-Vertical-Blank) keep running
beside a program's level 3 handler, which on an Amiga would have replaced
them.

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
