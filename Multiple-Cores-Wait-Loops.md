# Wait loops and the display core

Games and demos wait a lot: for a line of the beam, for the blitter, for a
button. Two rules keep such programs on time without burning a core. They
come on top of what [Multiple cores](Multiple-Cores) describes.

![How a wait loop halts: on memory, on the beam, on an input](images/cores-wait-loop.svg)

## A program that waits in a loop

A loop of a test and a branch back to it, such as a wait for a line of the
beam, a button or a flag, halts its core instead of spinning, until
something could change what the test finds. `bra.s *` halts too. A halted
core uses no time, and the
[system monitor](System-Monitor#what-it-shows) counts it as idle.

- **A wait on memory** spins for 100 µs, then halts until the next timer
  tick. A store by another core can be seen up to a millisecond late.
- **A wait on hardware** halts at once (see below). When it ends at a
  known moment, such as a line of the beam, the end of a blit or a CIA
  timer, a timer wakes the core 250 µs before it. Closer than that the loop
  spins.
- **Anything that could change the test ends the halt at once:** an
  interrupt for the program, a task switch, a request from the monitor,
  code written over, the mouse, a button, a key, the joystick, a write to
  `INTENA`, `INTREQ` or a CIA, the end of the copper's blit, or another
  video standard.
- **A cache clear does not end it:** a program on a 68020 clears the
  instruction cache after it loads code (`MOVEC` to `CACR` with the clear
  bit, `CacheClearU`, `CacheClearE`, `CacheControl` with `ClearI`). Hombre
  then compares the source bytes of every translated block with the copy
  it kept when it translated the block, and drops only the blocks whose
  code really changed. A wait loop whose code is as it was stays
  recognised and halted; one whose code was written over ends its halt and
  runs the new code. A demo that clears the cache after each track it
  reads, such as Sanity's Arte, no longer has to find its wait loops
  again each time.

Which loops count:

- **The operands a wait may read:** an absolute address, `(An)`, `(d16,An)`
  and `(d16,PC)`, such as `cmp.b count(pc),d0` or `move.l hook(pc),d0`. A
  PC-relative address counts from the word that holds the displacement. An
  indexed `(d8,PC,Xn)` is not a wait.

- **A short loop:** up to 32 instructions from the first to a branch back
  to it, all of whose other branches leave it, such as a menu that waits for
  one of two flags. It may load registers from memory and work on them, but
  not keep a count from one turn to the next, except as the next bullet
  says, or store to memory. It may read one hardware register, at one
  address and size.
- **Shifts and rotates:** a short loop may shift or rotate a data register
  by an immediate count, or swap its halves, as demos do to get at the beam's
  line: `move.l 4(a6),d0; ror.l #8,d0; cmpi.w #240,d0; bne.s`. A shift by a
  register count, a shift of memory, `ROXL` and `ROXR` make the loop spin.
- **A counted wait:** a short loop that also counts one data register
  down, a `subq` or `subi` of an immediate, second to last, with a closing
  `bne` that tests it, such as a loader's `btst #1,$1f(a6); bne.s done;
  subq.l #1,d2; bne.s back` with `d2` as its timeout. Nothing else may
  read or write that register. The loop must read memory or hardware: a
  delay that reads nothing is the next bullet's. The counter runs down at
  the emulated processor's speed, the cycles a turn takes in the
  processor's own table (a 68000's or a 68020's) on its clock, while the
  core halts: a halt ends no later than the turn on which
  the counter would reach zero, and the turns that passed come off it. So a
  timeout lasts as long as on a real machine, and the loader finds the disk
  read done within it.
- **A delay:** a plain delay loop, one that reads nothing, such as
  `dbf d7,*` or a `subq` and `bne` counting down, halts the core for the
  turns it counts, on a 68000 and on a 68020 alike. At the real speed it
  takes the processor's own time (cycles of its table on its clock) plus
  its share of the chip bus, and at maximum speed it halts only for the
  time its chip RAM accesses take: a 68000 loop in chip RAM has those for
  its code, a 68020 one only for the data it touches. A loop with none
  runs as before, as does one in fast RAM at maximum speed
  ([processor speed](Processor-Speed)).
- **A loop that calls a routine:** at most 16 instructions with the call as
  its first branch. Hombre works a turn out on the side and halts only when
  it ends with every register and the condition codes as they began. A turn
  is at most 96 instructions and 256 bytes of stack; it may push to the
  stack, but store nothing else.
- **A loop that writes constants to `INTENA`**, as a game does that holds
  an interrupt off around its look at a counter. It halts if a turn leaves
  `INTENA` as it found it and enables nothing that is off between turns. A loop that opens interrupts for one look and
  closes them again spins, since a halted core would never take them. Such a
  loop cannot also read a hardware register.

Only a task's own code halts, never code a library calls back, and never a
loop that stores to a hardware register other than `INTENA`.

Up to 255 loops that only wait can halt the core. A further one spins.

### Hardware a loop can wait for

- `VPOSR`, `VHPOSR`, the beam: until it reaches a position that ends the
  loop. Only the horizontal bits the loop tests count: a loop that tests
  none of the low six is looked ahead two frames, otherwise 18 lines.
- `DMACONR`, for the blitter: until the blit ends. A blit that ends within
  250 µs is spun for.
- `INTREQR`: until a request it looks for can come due. A wait on `DSKSYNC`
  spins.
- A CIA's ICR: until a timer it looks for underflows, or a key arrives. A
  wait on the alarm bit spins.
- CIA-A's PRA, `$BFE001`, for the left or fire button: until an input
  changes. A wait on the floppy lines spins.
- `POTGOR`, `JOY0DAT`, `JOY1DAT`: until an input changes. The joystick
  counters spin for a program that has not
  [taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over).

A loop that reads any other hardware register spins.

## A program that holds the display

Core 0's timer interrupt runs the copper and draws the
[chip set's display](Amiga-Hardware-Display), for up to 750 µs a tick. A
game that waits for one line of the beam, 64 µs, can miss it there and wait
a whole frame, and its music slows down with it.

So while a program shows a copper list of its own, or a boot block program
owns the machine, and other cores run tasks too, the program's task runs on
one of those. It moves at its next block of translated code.

- Other tasks, the program's own included, still run on core 0.
- A task that holds `Forbid` or `Disable` stays where it is until it lets
  go.
- With **One core**, or on a PC with a single core, it stays on core 0.
- On core 0 its wait loops halt only until the next tick, never until a
  timer set for them: the tick runs the copper and draws, and a one-shot
  timer on that core came late. A wait for a beam line that ends before
  the tick after the next one spins, as before. The core then shows 40 to
  50% of a host thread on a program such as the Nexus 7 demo, which was 100%.
  The `halt` figure of the chip set shows the share halted.
- When the program gives the display back, its task runs on any core again.

The `core` figure of the
[system monitor's chip set figures](System-Monitor-Chip-Set-Figures)
shows where it runs.
