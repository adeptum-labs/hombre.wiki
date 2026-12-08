# Exceptions and interrupts

SysInfo finds out which processor it runs on by installing a trap handler
in its task's `tc_TrapCode` and running instructions that may fault.
Hombre delivers such an exception to the task's handler as exec does on a
68000, with the same frame and the same `RTE`. This page also covers how a
program's own interrupt handlers, vertical blank servers and software
interrupts are entered.

## Processor exceptions

![A processor exception, delivered](images/hardware-trap-frame.svg)

These exceptions reach a task's handler:

- `ILLEGAL` and opcodes the 68000 does not have (vector 4), and line F
  opcodes (vector 11);
- division by zero (5), `CHK` out of bounds (6) and `TRAPV` (7);
- a privileged instruction in user mode (8), `RTE` included;
- `TRAP #0` to `TRAP #15` (vectors 32 to 47).

Bus errors and address errors never reach the handler: they stop the
program. Nor do line A opcodes, which are how 68000 code calls Hombre's
libraries.

**Delivery.** exec checks that the task has a handler of its own and a
sound stack. It pushes the frame on the task's own stack: the pc, SR, then
the vector number. It sets the S bit and continues at `tc_TrapCode`. There
is no separate supervisor stack.

**The handler** takes the vector number off the stack and returns with
`RTE`. It can pass an exception on by jumping to exec's own handler, which
`TaskTrapCode` in ExecBase holds; that one stops the program. A task whose
`tc_TrapCode` is still exec's is stopped at once.

**A taken vector.** When a program has put its own handler in the
exception's vector, the exception goes there instead, as on a 68000, with
a 6-byte frame of SR and pc. The system's vectors are put back when the
program ends. A
[boot block program](Compatibility-and-Status#disks-with-their-own-boot-block)
owns the machine, so all its exceptions go through the vector table.

## Supervisor

exec's `Supervisor` enters supervisor mode the same way, for the function
at A5: it pushes a frame of the caller's SR and return address, sets S and
continues at the function, which ends with `RTE`. An exception inside the
function, such as `MOVEC` on a 68000, goes to `tc_TrapCode` as above.

`SuperState` puts the caller in supervisor mode on the stack it is on, and
`UserState` goes back to user mode.

## Hardware interrupts

At power-on the machine is as a Kickstart leaves it: INTENA is `$602C`,
and the autovectors name stubs in the ROM range that acknowledge their
level and return, for a program that chains to the old vector. A
program that takes the machine over, as a game or demo does, puts its own
handlers at the autovectors `$64` to `$7C` and enables what it wants in
INTENA. Hombre delivers levels 1 to 6 to the task that last wrote INTENA.

- **When.** A level is requested when INTENA's master bit is set and an
  enabled request is pending: a bit of INTREQ, a new frame's vertical
  blank, or a CIA's interrupt line. The program takes it before its next
  block of code, at the latest at the 1 kHz tick.
- **Held off.** Not while the task is in `Disable`, or while the
  interrupt mask in SR holds the level off.
- **Priority.** The highest level goes first. A higher level comes in over
  a lower level's handler; a lower one waits.
- **Entry.** exec pushes a 68000 frame, sets S, raises the interrupt mask
  to the level and continues at the handler, which ends with `RTE`.
- **Once a frame.** The vertical blank enters level 3 once a frame, also
  when the handler leaves VERTB set in INTREQ.
- **Other programs.** The interrupts never reach another task. A task that
  ends gives the hardware back as the system had it: INTENA as before,
  CIA-B's timers stopped and the system's vectors back.

A program that enables a request and disables it again within one block of
code misses it.

## Vertical blank servers

SysInfo times its speed test by counting frames with a vertical blank
server, while it holds `Forbid`. No interrupt runs the server chain on
Hombre, so exec calls the servers itself, once a frame.

- `AddIntServer` and `RemIntServer` keep the server chains of PORTS,
  COPER, VERTB, EXTER and NMI. Only the VERTB chain is ever called.
- A task of exec's, "vertical blank", waits for the start of each frame
  and calls every server in turn, with A0 `$DFF000`, A1 its `is_Data`, A5
  its `is_Code` and A6 ExecBase.
- The chain runs under `Disable`, so no other task runs meanwhile, on any
  core.
- `Forbid` keeps the task out, but not a real interrupt. So while a task
  holds `Forbid`, its own core calls the servers of each new frame.
- A server that does not return, faults or runs too long is taken off its
  chain, and the others run on.

The servers keep running beside a program's own level 3 handler, which on
an Amiga would have replaced them. `WaitTOF` waits for the start of the
next frame, and `VBeamPos` gives the line the beam is on.

## Software interrupts

`Cause` puts an `Interrupt` on the list of its priority, and a message to
a `PA_SOFTINT` port causes the port's interrupt. Each runs once, the
highest priority first, in supervisor mode, with the registers a server
gets.

They run as soon as interrupts allow: before `Cause` or `Enable` returns
to the program, between two chains of translated blocks, or after the
vertical blank servers. `Disable`, a running vertical blank server and a
running software interrupt keep the next one waiting, so they never nest.

[When something goes wrong](Kernel#when-something-goes-wrong) lists what
stops a program.
