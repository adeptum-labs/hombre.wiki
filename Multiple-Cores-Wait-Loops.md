# Wait loops and the display core

Games and demos wait a lot: for a line of the beam, for the blitter, for a
button. Two rules keep such programs on time without burning a core. They
come on top of what [Multiple cores](Multiple-Cores) describes.

## A program that holds the display

Core 0's timer interrupt runs the copper and draws the
[chip set's display](Amiga-Hardware-Display), for up to 750 µs
a tick, time the task it interrupts loses. A game that waits for one line
of the beam, 64 µs, can miss it there and wait a whole frame, and its
music slows down with it. So while a program shows a copper list of its
own, or a boot block program owns the machine, and other cores run tasks
too, the program's task runs on one of those. It moves at its next block
of translated code, also when it never waits.

- Other tasks, the program's own included, still run on core 0.
- A task that holds `Forbid` or `Disable` stays where it is until it lets
  go.
- With **One core**, or on a PC with a single core, it stays on core 0.
- Once the program gives the display back, its task runs on any core
  again.

The `core` figure of the
[system monitor's chip set figures](System-Monitor-Chip-Set-Figures)
shows where it runs.

## A program that waits in a loop

A loop of one test and a branch back to it, such as a game's wait for a
line of the beam, for a button or for a flag that an interrupt or another
task sets, halts its core instead of spinning, until something could
change what the test finds. A branch to itself, `bra.s *`, halts too.

Core 0 does not halt so while a program has the display, as its tick then
runs the copper and draws. So with **One core**, or on a PC with a single
core, such a program's loops spin. Without a program on the display, core
0 halts like the others.

- A wait on memory spins for 100 µs, then halts until the next timer tick.
  A store by another core is therefore seen up to a millisecond late.
- A wait on [hardware](#hardware-a-loop-can-wait-for) halts at once.
- A longer loop halts the same way: up to 32 instructions straight from
  the first to a branch back to it, whose other branches all leave it,
  such as a menu that waits for one of two flags, or a frame wait that
  looks at two counters. It may load registers from memory and work on
  them, but not keep a count from one turn to the next or store to
  memory. Another core or DMA may write the same
  place, which the loop's own store would then no longer write over. It
  may read one hardware register, at one address and size.
- A loop that calls a subroutine halts too, such as a demo's wait for a
  frame counter that also asks a routine about the button. Hombre works a
  turn out on the side, and halts only when it ends with every register and
  the condition codes as they began. The turn may push to the stack, also
  to save and restore data and address registers, but store nothing else.
  It may read one hardware register. The loop itself is at most 16
  instructions with the call as its first branch; a turn is at most 96
  instructions, 32 translated blocks and 256 bytes of stack.
- A loop that writes constants to `INTENA`, as a game does that holds an
  interrupt off around its look at the counters, halts too if a turn
  leaves `INTENA` as it found it and enables nothing on the way that is
  not enabled between turns. A loop that opens interrupts for one look and
  closes them again spins, since halted it would never take them. This is
  checked before every halt, so a change by another task counts. The halt
  ends before the vertical blank, a CIA timer or the disk's DMA can come
  due. Such a loop cannot also read a hardware register.
- A halt that has to end at a known moment, such as a line of the beam,
  the end of a blit or a CIA timer's underflow, is ended by a timer wake
  250 µs before it, or by the tick if that comes first. Closer than that
  the loop spins.
- The program's next timed interrupt ends a halt the same way, so the
  program takes it on time.
- An interrupt for the program, a task switch, a request from the monitor
  and code written over end a halt at once. So does a change of the
  hardware that time does not foretell: the mouse, a button, a key or the
  joystick, a write to `INTENA`, `INTREQ` or a CIA, the end of the
  copper's blit, or another video standard.
- Only a task's own code halts, never code a library calls back, and
  never a loop that stores to any hardware register but `INTENA`.

### Hardware a loop can wait for

- `VPOSR` or `VHPOSR`, the beam, as a byte, word or long: until the beam
  reaches a position that ends the loop, or sooner. A read that takes
  in the horizontal position is looked ahead only at the places where the
  tested bits change: two frames when the loop tests none of the position's
  low six bits, else 18 lines. A loop that calls a subroutine counts as
  testing every bit.
- `DMACONR`, as in a wait for the blitter: until the blit ends. A blit
  that ends within 250 µs is spun for.
- `INTREQR`: until a request it looks for can come due. A wait that
  depends on `DSKSYNC` spins.
- A CIA's ICR: until a CIA timer it looks for underflows, or a key
  arrives. A wait that depends on the alarm bit spins.
- CIA-A's PRA, `$BFE001`, as in a wait for the left or fire button: until
  an input changes. A wait that depends on the floppy lines spins.
- `POTGOR`, `JOY0DAT`, `JOY1DAT`: until an input changes. `JOY0DAT` and
  `JOY1DAT` spin for a program that has not
  [taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over).

A loop that reads any other hardware register spins.

The [system monitor](System-Monitor#what-it-shows) counts a halted core as
idle, so a game that waits for the beam or for its next frame shows its
core mostly idle.
