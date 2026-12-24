# Address map and accesses

A 68000 program that writes `$DFF180` changes the background colour; one
that reads `$BFE001` learns whether the left mouse button is down. On
Hombre those addresses are not memory: every access to them leaves
translated code for a model of [the Amiga hardware](Amiga-Hardware), on
whichever core the program runs, without the library lock and without a
task switch.

## Where the hardware lives

![The hardware in the address space](images/hardware-memory-map.svg)

The 6 MiB from `$A00000` to `$FFFFFF` are the hardware's (`kHardwareStart`
and `kHardwareEnd` in `common/hardware/address_map.hpp`):

- `$A00000`–`$BFFFFF`: the two CIAs,
  [decoded](Amiga-Hardware-CIA#address-decoding) from bits 13, 12, 11 to 8
  and 0.
- `$C00000`–`$DFEFFF`: nothing. Reads are 0, writes are ignored.
- `$DFF000`–`$DFFFFF`: the custom chips. Only address bits 1 to 8 pick the
  register, so the 256 registers repeat every `$200`: `$DFF204` reads VPOSR
  too.
- `$E00000`–`$F7FFFF`: nothing. Reads are 0, writes are ignored.
- `$F80000`–`$FFFFFF`: the
  [ROM header](Amiga-Hardware#what-is-not-modelled-yet), exec's ID
  string and the system's exception handlers, in the first 256 bytes; the
  rest is empty. Writes are ignored.

Guest memory is one window: 64 MiB of chip memory from address 0, then
fast memory up to `$7BFFFFFF` (1914 MiB), as much as the PC can spare.
Every address stays below `$80000000`, with the video window after the
RAM. From `$80000000` to `$EFFFFFFF` shows a program's
[private memory](Private-Memory), for the programs that have it; the
256 MiB from `$F0000000` stay free for expansion boards.

- **The range is not memory.** It lies inside the chip area, so the area
  ends 6 MiB further up, at `$45FFFFF`, and fast memory starts at
  `$4600000`.
- **Two chip regions.** exec builds chip memory from `$100000` to `$9FFFFF`
  and from `$1000000` to `$45FFFFF`. `AllocMem` never returns an address
  in between. The first megabyte is left to programs that write there.
- **Displays at the top.** `AllocMem` takes a block from the bottom of the
  first region that holds it, or from the top with `MEMF_REVERSE`, as exec
  does since V36. The planes of screens and windows, and what a window
  hides, come from the top of a chip region. They are far larger than on
  an Amiga, and from the bottom they would fill the low chip memory that
  programs written for a 512K machine write to at fixed addresses: the
  UnitA cracktro clears `$50000` and unpacks its music to `$57000`.
  Programs' own blocks and hunks still come from the bottom.
- **ExecBase's memory list.** Programs that walk it keep a table of the
  first 16 MiB, so the second chip region, above that, is left out of the
  list. It is still chip memory for `AllocMem`, `AvailMem` and
  `TypeOfMem`. A program that walks the list sees the 10 MiB of chip
  memory below the hardware range, and the fast memory.
- **A boot block's program** may take what the list names as its own.
  Before it starts, exec moves the fast region's header past what is
  allocated there, so the list names only the free memory at the end of
  fast memory. What lies below, ExecBase among it, stays allocated and can
  be freed, and `AllocMem` uses its free parts after the other regions.
  Without fast memory nothing moves.
- **32-bit addresses.** The range is not repeated higher up: `$FFBFE001` is
  not a CIA, and lies outside guest memory.

## The path of an access

![The path of a register access](images/hardware-access-path.svg)

The translator turns every 68000 memory access into a call of a shared
access routine, one for each size. These check, in order:

1. With a 68000, a word or long at an odd address is an address error and
   stops the program, in the hardware range too. A 68020 may make one: the
   hardware gets it in parts, a byte first, for a long the word in the
   middle, then the last byte.
2. An access that **starts** in `$A00000`–`$FFFFFF` goes to the hardware.
   A long read at `$9FFFFE` starts below the range and reads memory.
3. Everything else goes on to the usual checks and to guest memory, for
   the cost of two compares.

The hardware routine calls the hook the kernel registered in
`kernel/amiga/chipset.cpp` with the address and 1, 2 or 4 bytes. A write passes
only the bytes written: a byte write is masked to 8 bits, a word write to
16. The value comes back in a register and the block goes on; translated
code does not leave its chain of blocks, and no task switch happens.

Inside the model (`AmigaHardware` in `common/hardware/amiga_hardware.cpp`)
an access is cut to the width of the chip:

- **Custom chips** work in words. A long is two words, at the address and
  the address plus 2. A byte read takes the matching half of the word, the
  high byte at an even address and the low byte at an odd one. A byte
  write puts the byte in both halves, so `MOVE.B #$81,$DFF097` writes
  `$8181` to DMACON.
- **CIAs** work in bytes. A word is two bytes and a long four, each decoded
  on its own, which is how a word access can reach both chips.
- **Every other address** ignores the write and reads as 0, or as the ROM
  header from `$F80000`.

Two kinds of access differ from memory:

- **Read-modify-write.** `TAS`, `BCHG`, `BCLR` and `BSET` on a hardware
  address read the byte and then write it back changed: two separate
  accesses, where memory gets one locked exchange. A 68020's `CAS` on a
  hardware address is a read and a separate write too.
- **Instruction fetches and Hombre's own native code** do not take this
  path. They see the guest memory under the range, which nothing uses but
  the ROM header and ID string at `$F80000`.

## Several cores

Tasks run on all cores at once ([Multiple cores](Multiple-Cores)), so two
cores may read the hardware at the same moment:

- **No library lock.** The hook is called from any core without the
  library lock and does not stop the other cores. A CIA or Paula holds a
  small lock of its own for the length of one access.
- **One moment for each access.** An access reads the clock and the
  [video timing](Amiga-Hardware-Video#changing-without-a-jump) once. A long
  read at `$DFF004` gets VPOSR and VHPOSR from the same moment and
  standard, so the line in the high word always matches the position in
  the low word.
- **Atomic registers.** Every register is its own atomic value, read and
  changed with relaxed operations. A set or clear of DMACON, INTENA,
  INTREQ, ADKCON or a CIA's interrupt mask is a single atomic OR or AND, so
  bits set by two cores at once are both kept.
- **One clock.** The clock is the same on every core and never goes back,
  so a program that polls the beam on one core and then another never sees
  time run backwards.

Two things are shared that a program may expect to be its own:

- A CIA's time of day latch and its stopped value belong to the chip, so a
  read of TODHI on one core and of TODLO on another release each other's
  latch.
- A write to the time of day counter changes several values one after the
  other, so two cores that write it at the same moment can leave a mix of
  both.

## What reads as zero

- Every address from `$C00000` to `$DFEFFF` and from `$E00000` to
  `$F7FFFF`.
- Every custom chip register the
  [register list](Amiga-Hardware-Custom-Chips) does not give as a read
  register: the unknown ones and the write registers.
- A CIA byte that reaches neither chip.

Writes to all of these are ignored, except to the write registers of the
table. The CIA registers keep what is written, as
[the CIAs](Amiga-Hardware-CIA#the-registers) describe.

Next: [Video standard and beam](Amiga-Hardware-Video).
