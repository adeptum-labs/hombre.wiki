# Vertical blank servers

How exec calls the vertical blank servers of [the Amiga
hardware](Amiga-Hardware) once a frame.

`AddIntServer` and `RemIntServer` keep the server chains of PORTS, COPER,
VERTB, EXTER and NMI, by priority, as lists in ExecBase's `IntVects`. Only
the VERTB chain is ever called: nothing raises the others.

- **Once a frame.** A task of exec's, "vertical blank", waits for the start
  of each frame of the standard the machine runs at and calls every server
  of the chain in turn, on a stack of its own. The task starts with the
  first VERTB server, and sleeps while the chain is empty. It also runs
  [software interrupts](Amiga-Hardware-Exceptions#software-interrupts) that
  nothing else would run, on that stack.
- **Registers.** A server is called with A0 `$DFF000`, A1 its `is_Data`,
  A5 its `is_Code` and A6 ExecBase.
- **As with interrupts off.** The chain runs under Disable, so no other task
  runs meanwhile, on any core. A task that holds Disable keeps it out, as it
  keeps out a real interrupt.
- **Under Forbid.** Forbid keeps the task out, but not a real interrupt.
  While a task holds Forbid and not Disable, its own core calls the
  servers of each new frame when it checks for preemption, at least once a
  millisecond. A frame's servers run once, by one or the other.
- **The Z flag.** VERTB servers return with Z set, and every server of the
  chain is called whatever it returns.
- **A server that fails.** One that does not return, faults or runs too
  long is taken off its chain, and the others run on.

SysInfo's speed test counts frames this way, while it holds Forbid.

`WaitTOF` waits for the start of the next frame, and `VBeamPos` gives the
line the beam is on.

A program that polls the chips instead sees INTREQR's VERTB bit set from
the start of each frame until it clears the bit with INTREQ. A program that
has taken the machine over, with its own handler at `$6C` and VERTB and the
master bit enabled in INTENA, has that handler entered once a frame as a
level 3 interrupt: see [Hardware
interrupts](Amiga-Hardware-Exceptions#hardware-interrupts). The servers run
on beside it.

## See also

- [Video standard and beam](Amiga-Hardware-Video) for the frames of each
  standard.
- [Multiple cores](Multiple-Cores#forbid-and-disable) for Forbid and
  Disable on several cores.
