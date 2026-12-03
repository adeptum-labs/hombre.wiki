# Processor exceptions and tc_TrapCode

How [the Amiga hardware](Amiga-Hardware) delivers a processor exception
to a task's own trap handler.

![A processor exception, delivered](images/hardware-trap-frame.svg)

Programs that probe the processor, as SysInfo does, install a trap handler
in their task's `tc_TrapCode` and run an instruction that may fault. Hombre
calls the handler as exec does on a 68000.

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

Bus errors and address errors never go to the handler: they stop the
program. Nor do line A opcodes, which are how 68000 code calls Hombre's
libraries.

## Delivery

When one of these exceptions happens, exec:

1. Checks that the task has a handler of its own, that A7 is even, and that
   10 bytes below A7 are guest memory. When A7 lies inside the task's stack,
   the 10 bytes must lie inside it too, so a handler that faults again stops
   at the bottom of the stack instead of running down through memory.
2. Saves A7 in USP when the task was in user mode.
3. Pushes the frame: the pc as a long, then SR as a word, then the vector
   number as a long, which ends up at the new A7.
4. Sets the S bit, clears the T bit, leaves the interrupt mask as it was,
   and continues at `tc_TrapCode`.

A7 is not banked: there is no separate supervisor stack, and the frame lies
on the task's own stack.

## The handler

- **Return.** The handler takes the vector number off with
  `ADDQ.L #4,SP` and returns with `RTE`. `RTE` pops SR and then the pc,
  adds 6 to A7, and keeps the SR bits a 68000 has (`$A71F`). In user mode
  `RTE` is a privilege violation.
- **exec's handler.** A task added without a handler of its own is given
  exec's in `tc_TrapCode`, which ExecBase also holds in `TaskTrapCode`. It
  stops the program the way the exception would have without a handler.
- **Passing on.** A program's handler can pass an exception on by jumping
  to exec's with the frame as it found it.
- **No frame.** A task whose `tc_TrapCode` is still exec's, or is 0, gets
  no frame: it is stopped at once.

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

## Hardware interrupts

A program that takes the machine over, as a demo does, installs a handler
at the level 6 autovector, `$78`, enables EXTER and the master bit in
INTENA and starts a CIA-B timer. Hombre delivers that interrupt, and only
that level, to the task that last wrote INTENA:

- **When.** Each processor's 1 kHz tick checks whether the task it runs
  owns INTENA and whether CIA-B requests, or EXTER is set in INTREQ, with
  EXTER and the master bit enabled. The processor then takes the
  interrupt before its next block of code, unless the task is in
  `Disable()`, which on an Amiga turns INTENA's master bit off. A request
  lost to a task switch, or held off by `Disable()`, is raised again at
  the next tick.
- **Entry.** exec checks the handler at `$78` (non-zero, even, in memory)
  and the stack, pushes a 68000 frame, the pc as a long and then SR, sets
  S, clears T, raises the interrupt mask to 6 and continues at the
  handler, which ends with `RTE`.
- **Other programs.** The interrupt never reaches another task. A task
  that ends, or is ended, gives INTENA's ownership back with the hardware
  as the system had it: INTENA as before the program first wrote it,
  CIA-B's timers stopped with no source enabled or pending, and `$78` the
  system's vector again. A program that writes INTENA after it does not
  reach a handler in the freed memory of the one before.

Hombre's own interrupts serve the other levels; VERTB servers are called
by exec as [vertical blank servers](Amiga-Hardware-Vertical-Blank).

## See also

- [When something goes wrong](Kernel#when-something-goes-wrong) for what
  stops a program.
