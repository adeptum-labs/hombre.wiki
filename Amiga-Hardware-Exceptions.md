# Processor exceptions and tc_TrapCode

SysInfo finds out which processor it runs on by installing a trap handler
in its task's `tc_TrapCode` and running instructions that may fault.
Hombre delivers such an exception to the task's handler as exec does, with
the frame of the processor the machine has, a 68000 or a 68020, and the
same `RTE`. [Interrupts](Amiga-Hardware-Interrupts) covers a program's own interrupt
handlers, the vertical blank servers and software interrupts.

![A processor exception, delivered](images/hardware-trap-frame.svg)

## Which exceptions

| Vector | Cause | pc stacked |
|---|---|---|
| 4 | `ILLEGAL` and opcodes the processor does not have | the instruction |
| 5 | Division by zero | the next instruction |
| 6 | `CHK` out of bounds, and a 68020's `CHK2` | the next instruction |
| 7 | `TRAPV` with V set, and a 68020's `TRAPcc` | the next instruction |
| 8 | A privileged instruction in user mode, `RTE` included | the instruction |
| 11 | A line F opcode | the instruction |
| 14 | A 68020's `RTE` from a frame of a format other than 0 and 2 | the instruction |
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
- **A taken vector.** When a program has put its own handler in the
  exception's vector, the exception goes there instead, as on a 68000: a
  6-byte frame of SR and pc, and `RTE` back. The system's vectors are put
  back when the program ends.
- **No frame.** A task whose `tc_TrapCode` is still exec's, or is 0, gets
  no frame: it is stopped at once.

## A boot block program

![A boot block program's two stacks](images/hardware-boot-block-stacks.svg)

A program started from a disk's
[boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block)
owns the machine, so its exceptions go through the 68000's vector table
instead: a 6-byte frame of SR and pc on its current stack, supervisor
mode, and `RTE` back.

Such a program has two stacks, as a 68000 does. A7 is the supervisor stack
pointer in supervisor mode and the user stack pointer in user mode, so
exceptions and interrupts taken in user mode stack their frames on the
supervisor stack, 8 KiB at the start. A program may therefore point its
user stack pointer at its own data and read it through A7. A vector that is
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
- **Two stacks.** For a boot block program that calls in user mode, the
  frame lies on the supervisor stack instead.
- **Failures.** A frame that would go below the task's stack stops the
  program as a privilege violation, and a function at an odd address or
  outside memory stops it at the fetch, as on a 68000.
- **Exceptions inside.** An exception inside the function, such as `MOVEC`
  on a 68000, goes to `tc_TrapCode` as above.

`SuperState` puts the caller in supervisor mode on the stack it is on and
returns that stack, or 0 when it was there already. `UserState` goes back
to user mode, keeping the interrupt level and the condition codes. For a
boot block program, `SuperState` returns the supervisor stack pointer it
had, and `UserState` takes it back.

[When something goes wrong](Kernel#when-something-goes-wrong) lists what
stops a program.

Next: [interrupts](Amiga-Hardware-Interrupts).
