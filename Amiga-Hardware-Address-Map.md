# Address map and accesses

Where [the Amiga hardware](Amiga-Hardware) lies in the address space, how
an access reaches it, how several cores share it, and what reads as zero.

## Where the hardware lives

![The hardware in the address space](images/hardware-memory-map.svg)

The 6 MiB from `$A00000` to `$FFFFFF` are the hardware's (`kHardwareStart`
and `kHardwareEnd` in `common/hardware/address_map.hpp`):

| Addresses | What answers |
|---|---|
| `$A00000`–`$BFFFFF` | The two CIAs, [decoded](Amiga-Hardware-CIA#address-decoding) from bits 13, 12, 11 to 8 and 0. |
| `$C00000`–`$DFEFFF` | Nothing: reads are 0, writes are ignored. |
| `$DFF000`–`$DFFFFF` | The custom chips. Only address bits 1 to 8 pick the register, so the 256 registers repeat every `$200`: `$DFF204` reads VPOSR too. |
| `$E00000`–`$F7FFFF` | Nothing: reads are 0, writes are ignored. |
| `$F80000`–`$FFFFFF` | The [ROM header](Amiga-Hardware#what-is-not-modelled-yet) and exec's ID string; the rest is empty. Writes are ignored. |

Hombre's guest memory is one block: 64 MiB of chip memory from address 0,
then up to 512 MiB of fast memory.

- **The range is not memory.** It lies inside the chip area, so the area
  ends 6 MiB further up, at `$45FFFFF`, and fast memory starts at
  `$4600000`.
- **Two chip regions.** exec builds chip memory from `$10000` to `$9FFFFF`
  and from `$1000000` to `$45FFFFF`. `AllocMem` never returns an address in
  between, and all of the 64 MiB can be allocated.
- **Displays at the top.** `AllocMem` takes a block from the bottom of the
  first region that holds it, or from the top with `MEMF_REVERSE`, as exec
  does since V36. The planes of screens and windows, and what a window
  hides, are taken from the top of a chip region. They are far larger
  than on an Amiga, and from the bottom they would fill the low chip
  memory that programs written for a 512K machine write to at fixed
  addresses: the UnitA cracktro clears `$50000` and unpacks its music to
  `$57000`. Programs' own blocks and their hunks still come from the
  bottom, as on an Amiga.
- **ExecBase's memory list.** Programs that walk it keep a table of the
  first 16 MiB. The second chip region lies above that, so it is left out
  of the list; it is still chip memory for `AllocMem`, `AvailMem` and
  `TypeOfMem`. A program that walks the list itself sees the chip memory
  below the hardware range, 10 MiB, and the fast memory.
- **32-bit addresses.** The range is not repeated higher up: `$FFBFE001` is
  not a CIA, and lies outside guest memory.

## The path of an access

![The path of a register access](images/hardware-access-path.svg)

The translator turns every 68000 memory access into a call of a shared
access routine, one for each size. When the hardware is present, these
routines check the range before anything else:

1. A word or long at an odd address is an address error, as on a 68000,
   and stops the program. That check comes first, so it holds in the
   hardware range too.
2. An access that **starts** in `$A00000`–`$FFFFFF` goes to the hardware
   routine. A long read at `$9FFFFE` starts below the range and reads
   memory.
3. Everything else goes on to the usual checks and to guest memory. For
   those accesses the range check is two compares.

The hardware routine calls the hook the kernel registered in
`kernel/m68k_run.cpp`, with the address and 1, 2 or 4 bytes. A write
passes only the bytes written: a byte write is masked to 8 bits, a word
write to 16. The value comes back in a register, and the block goes on.
Translated code does not leave its chain of blocks for this, and no task
switch happens.

Inside the model (`AmigaHardware` in `common/hardware/amiga_hardware.cpp`)
an access is cut to the width of the chip:

- **Custom chips** work in words. A long is two words, at the address and
  the address plus 2. A byte read takes the matching half of the word: the
  high byte at an even address, the low byte at an odd one. A byte write
  puts the byte in both halves, so `MOVE.B #$81,$DFF097` writes `$8181` to
  DMACON.
- **CIAs** work in bytes. A word is two bytes and a long four, each decoded
  on its own, which is how a word access can reach both chips.
- **Every other address** ignores the write and reads as 0, or as the ROM
  header from `$F80000`.

Two kinds of access differ from memory:

- **Read-modify-write.** `TAS`, `BCHG`, `BCLR` and `BSET` on a hardware
  address read the byte and then write it back changed: two separate
  accesses. For memory the same instructions use one locked exchange.
- **Instruction fetches and Hombre's own native code** do not take this
  path. They see the guest memory that lies under the range, which
  nothing uses but the ROM header and ID string at `$F80000`.

## Several cores

Tasks run on all cores at once (see [Multiple cores](Multiple-Cores)), so
two cores may read the hardware at the same moment. The model is built for
that:

- **No lock.** The hook is called from any core, without the library lock,
  and does not stop the other cores.
- **One moment for each access.** An access reads the clock and the
  [video timing](Amiga-Hardware-Video#changing-without-a-jump) once. A long
  read at `$DFF004` gets VPOSR and VHPOSR from the same moment and the same
  standard, so the line in the high word always matches the position in
  the low word.
- **Atomic registers.** Every register is kept in its own atomic value,
  read and changed with relaxed atomic operations. A set or clear of
  DMACON, INTENA, INTREQ, ADKCON or a CIA's interrupt mask is a single
  atomic OR or AND, so bits set by two cores at once are both kept.
- **One clock.** The clock is the same on every core and never goes back,
  so a program that polls the beam on one core and then on another never
  sees the time run backwards.

Two things are shared that a program may expect to be its own:

- A CIA's time of day latch and its stopped value belong to the chip, so a
  read of TODHI on one core and of TODLO on another release each other's
  latch.
- A write to the time of day counter changes several values one after the
  other, so two cores that write the counter at the same moment can leave
  a mix of both.

## What reads as zero

- Every address from `$C00000` to `$DFEFFF` and from `$E00000` to
  `$F7FFFF`.
- Every custom chip register the [table](Amiga-Hardware-Custom-Chips) does
  not give as a read register: the unknown ones and the write registers.
- A CIA byte that reaches neither chip.
- A CIA's ICR.

Writes to all of these are ignored, except to the write registers of the
table and to ICR, which act as the table and
[the CIAs](Amiga-Hardware-CIA#the-interrupt-mask) say. The CIA registers
outside port A, the time of day counter and ICR keep what is written and
read it back.

## See also

- [The custom chip registers](Amiga-Hardware-Custom-Chips) and
  [the CIAs](Amiga-Hardware-CIA) for what answers in the range.
- [Multiple cores](Multiple-Cores) for how tasks share the cores.
