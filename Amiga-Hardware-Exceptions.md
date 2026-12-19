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
| 9 | The trace exception, with T set (see [Trace](#trace)) | the next instruction |
| 11 | A line F opcode | the instruction |
| 14 | A 68020's `RTE` from a frame of a format other than 0 and 2 | the instruction |
| 32 to 47 | `TRAP #0` to `TRAP #15` | the next instruction |

Bus errors and address errors never reach the handler: they stop the
program. Nor do line A opcodes, which are how 68000 code calls Hombre's
libraries.

## Trace

While the T bit of SR is set (T1 and T0 on a 68020, T0 only for an
instruction that changed the flow), Hombre runs the program one
instruction at a time and takes vector 9 after each one: the frame holds
SR as it is after the instruction and the pc of the next one, and the
handler runs with T clear. The instruction that sets T is not traced, the
one that clears it is. A `TRAP`, `CHK` or division by zero takes its own
exception first and is traced after, so the trace handler stacks the first
instruction of the trap handler. A pending interrupt is taken after the
trace exception. Tracing is slow, as on the processor, and protection
schemes that decode their code under trace work.

## Delivery

When one of these exceptions happens, exec:

1. Checks that the task has a handler of its own.
2. Picks the stack. An exception taken in user mode goes on the task's
   supervisor stack, which exec gives the task the first time; one taken
   in supervisor mode goes below A7.
3. Checks that the stack is even and that the bytes of the frame are guest
   memory. A frame that would reach below the supervisor stack, or below
   the task's own stack when A7 lies inside that, is refused, so a handler
   that faults again stops at the bottom of the stack instead of running
   down through memory.
4. Saves A7 in USP when the task was in user mode.
5. Pushes the processor's frame, then the vector number as a long, which
   ends up at the new A7.
6. Sets the S bit, clears the T bit, leaves the interrupt mask as it was,
   and continues at `tc_TrapCode`.

The frame above the vector number is the processor's own:

| Processor | Frame | Bytes with the number |
|---|---|---|
| 68000 | SR as a word, the pc as a long | 10 |
| 68020 | SR, the pc, and a word of format 0 and the vector's offset | 12 |
| 68020, vectors 5, 6 and 7 | SR, the pc, a word of format 2 and the offset, and the address of the instruction as a long | 16 |

### The supervisor stack

A task starts on one stack, with the same A7 in both modes. The first time
it enters supervisor mode from user mode, through `tc_TrapCode`, a vector
or an autovector of its own, `Supervisor` or `SuperState`, exec gives it a
supervisor stack, and from then on A7 is banked as on a 68000: the
supervisor stack pointer in supervisor mode and the user stack pointer in
user mode. Exceptions and interrupts taken in user mode therefore never
write below the user stack pointer, which a program may point at its own
data.

The supervisor stack is as large as the task's own stack, but at least
8 KiB and at most 64 KiB; when memory is short it is 8 KiB. A task that
can get none stays on one stack, and its frames go below A7. The stack is
freed when the task ends. An AmigaDOS command's is freed as the command ends, so the next one
starts on one stack in user mode.

## The handler

- **Return.** The handler takes the vector number off with
  `ADDQ.L #4,SP` and returns with `RTE`, which pops SR and then the pc,
  adds 6 to A7 and keeps the SR bits a 68000 has (`$A71F`). A 68020's
  `RTE` reads the format word first, adds 8 or 12 to A7 and keeps
  `$F71F`. An `RTE` that clears S goes back to the user stack. In user
  mode `RTE` is a privilege violation.
- **exec's handler.** A task added without a handler of its own gets exec's
  in `tc_TrapCode`, which ExecBase also holds in `TaskTrapCode`. It stops
  the program the way the exception would have without a handler.
- **Passing on.** A program's handler can pass an exception on by jumping
  to exec's with the frame as it found it.
- **A taken vector.** When a program has put its own handler in the
  exception's vector, the exception goes there instead, as on the
  processor: its frame with no vector number, 6 bytes of SR and pc on a
  68000, and `RTE` back. A 68020 finds the table at VBR. The frame goes on
  the same stack as above. The system's vectors are put back when the
  program ends.
- **No frame.** A task whose `tc_TrapCode` is still exec's, or is 0, gets
  no frame: it is stopped at once.

## A boot block program

![A boot block program's two stacks](images/hardware-boot-block-stacks.svg)

A program started from a disk's
[boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block)
owns the machine, so its exceptions go through the processor's vector
table instead: a 6-byte frame of SR and pc on the 68000 such a disk gets
unless the [Hardware tab](System-Monitor#hardware) picks a 68020,
supervisor mode, and `RTE` back.

Such a program has its two stacks from the start, where other tasks get
their [supervisor stack](#the-supervisor-stack) at the first entry. A7 is
the supervisor stack pointer in supervisor mode and the user stack pointer
in user mode, so exceptions and interrupts taken in user mode stack their
frames on the supervisor stack, 8 KiB at the start. A program may therefore
point its user stack pointer at its own data and read it through A7. A
vector that is missing or odd ends the program as the exception would have.
On such a machine every other task keeps `tc_TrapCode`, even when the table
holds vectors.

## STOP, RESET and the prefetch

- **STOP** loads SR from its immediate, continues at the next instruction
  and waits, without using the processor, until an interrupt the new mask
  lets in enters its handler. The handler returns to the instruction after
  the `STOP`. A trace exception ends it too. In user mode it is a
  privilege violation.
- **RESET** in a boot block program reboots the machine, as the reset line
  of the chips would: the monitor logs `disk: the program reset the machine`
  and restarts, keeping the disks. In user mode it is a privilege
  violation.
- **The 68000's prefetch.** On the 68000 model, a store to the one word
  that is the next instruction's opcode does not change what runs next, as
  the processor has fetched it already. A store further ahead is seen. The
  68020 model sees both. The CIA interrupts and the 68000 timings are not
  counted in processor cycles, so a program whose result depends on the
  exact instruction an interrupt arrives at, such as one decrypting its
  code from the registers of its interrupt handlers, does not run.

## Supervisor

exec's `Supervisor` enters supervisor mode the same way, for the function
at A5:

- **Entry.** It takes the return address off A7 and stacks a frame of the
  caller's SR and that address, 6 bytes on a 68000 and 8 on a 68020, sets
  S, clears T and continues at the function.
- **Return.** The function ends with `RTE`, which returns to the caller
  with its SR as it was and A7 as after an `RTS`. The registers are the
  function's result; Forbid and Disable stay as they were.
- **USP.** Called in user mode, USP holds A7 as the caller has it once the
  call is over; called in supervisor mode, USP is left alone.
- **Two stacks.** Called in user mode, the frame lies on the task's
  [supervisor stack](#the-supervisor-stack). Called in supervisor mode, or
  by a task that could get no supervisor stack, it lies where the return
  address was and reaches below it.
- **Failures.** A frame that would go below the supervisor stack or the
  task's stack stops the program as a privilege violation, and a function
  at an odd address or outside memory stops it at the fetch, as on a 68000.
- **Exceptions inside.** An exception inside the function, such as `MOVEC`
  on a 68000, goes to `tc_TrapCode` as above.

`SuperState` puts the caller in supervisor mode on the stack it is on and
returns the task's supervisor stack pointer, or 0 when it was in
supervisor mode already. A task that could get no supervisor stack gets
the stack it is on instead. `UserState` goes back to user mode, keeping
the interrupt level and the condition codes, and takes the supervisor
stack pointer back.

[When something goes wrong](Kernel#when-something-goes-wrong) lists what
stops a program.

Next: [interrupts](Amiga-Hardware-Interrupts).
