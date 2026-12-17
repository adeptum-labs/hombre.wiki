# Private memory

A program written for Hombre can have far more memory than the 1914 MB of
fast memory. It asks exec for **private memory**, which only its own tasks
see. Old programs see no change. It needs a PC with
[memory above 2 GB](High-Memory), and it has been tested in QEMU only.

## How it works

- **The window.** Private memory shows at addresses `$80000000` to
  `$EFFFFFFF`, 1792 MB. Two programs can use the same address and each sees
  its own memory there.
- **Units.** It comes in units of 2 MB. Sizes are rounded up to whole
  units, and new memory is cleared.
- **Stores.** For more than the window holds, create stores of up to 4 GB
  each, and map parts of them into the window as you need them.
- **Who it belongs to.** All the tasks of one program share it. Another
  program, a process started with code of its own included, cannot see it.
  It goes back to Hombre when the program ends, crashes or is ended from
  the [system monitor](System-Monitor), so there is nothing to leak.

## The functions

exec.library 60.1 adds seven functions.

| Offset | Function | What it does |
|---:|---|---|
| -3000 | `AllocPrivate(byteSize, flags)` | Memory that stays mapped in the window. Returns its address, or 0. |
| -3006 | `FreePrivate(memory)` | Frees it. Takes the address `AllocPrivate` returned; anything else is ignored. |
| -3012 | `CreatePrivateStore(byteSize, flags)` | A store of up to 4 GB, not mapped yet. Returns a handle, or 0. |
| -3018 | `DeletePrivateStore(store)` | Unmaps the store and frees it. |
| -3024 | `MapPrivate(store, offset, byteSize, address)` | Maps a part of a store. Returns its address, or 0. |
| -3030 | `UnmapPrivate(address, byteSize)` | Unmaps a range. The store keeps its contents. |
| -3036 | `PrivateInfo(info)` | Fills in a `struct PrivateInfo`. Returns the bytes filled, or 0. |

- `flags` must be 0.
- A store counts against the pool as soon as it is created, mapped or not.
- `offset`, `byteSize` and `address` of `MapPrivate` and `UnmapPrivate`
  are whole multiples of 2 MB.
- `MapPrivate` with address 0 picks a free place. With an address, that
  place must be free. A part of a store can be mapped in one place at a
  time.
- `UnmapPrivate` does nothing at all if the range holds memory from
  `AllocPrivate`.
- Set `pi_Size` to the size of your structure before `PrivateInfo`. All its
  sizes are in units of `pi_UnitSize`.

## Why functions and not a memory flag

AmigaOS marks memory that other tasks may use with `MEMF_PUBLIC`, and
AmigaOS 4 has `MEMF_PRIVATE` for the opposite. Hombre uses neither for
private memory, and adds functions of its own to exec instead:

- **A missing `MEMF_PUBLIC` cannot mean private.** Programs have long
  shared memory that they allocated without the flag, and it worked. So
  what `AllocMem` gives has to stay in every task's reach, whatever its
  flags.
- **AmigaOS 4's `MEMF_PRIVATE` is something else.** There it is ordinary
  memory, protected for the task that asked for it, and system calls
  accept it. Hombre's private memory belongs to a whole program, and
  [most calls reject it](#what-may-touch-it). The same name for it would
  mislead.
- **A flag can only place memory.** `AllocMem` returns an address of 32
  bits, so a flag could put a block inside the window and do no more.
  A store that is larger than the window needs calls that map parts of it
  in and out.

A `MEMF_PRIVATE` that a program opts into could be added later, beside
these functions.

## Using it

The headers are in [`sdk/`](https://github.com/adeptum-labs/hombre/tree/master/sdk)
of the source tree, under the MIT licence, so a program under any licence
can use them.

| File | Holds |
|---|---|
| `include/proto/exec_hombre.h` | the header to include from C, for vbcc and gcc |
| `include/exec/private.h`, `private.i` | the constants and `struct PrivateInfo`, for C and assembly |
| `include/lvo/exec_hombre_lib.i` | the offsets for assembly |
| `fd/exec_hombre_lib.fd` | the FD file |

Check for the functions before you call them: exec must be 60.1 or later
**and** its `lib_IdString` must contain `(Hombre)`. On any other exec the
offsets hold something else or nothing. `PRIVATE_EXEC_OK` checks the
version number only.

```c
#include <string.h>
#include <exec/execbase.h>
#include <proto/exec_hombre.h>

extern struct ExecBase *SysBase;

if (PRIVATE_EXEC_OK(&SysBase->LibNode) &&
    strstr((char *)SysBase->LibNode.lib_IdString, "(Hombre)")) {
    APTR memory = AllocPrivate(64UL << 20, 0);
    if (memory) {
        /* use it */
        FreePrivate(memory);
    }
}
```

On a PC without the memory the functions are there, but `AllocPrivate`
and `PrivateInfo` return 0. Always keep a way to run without.

## What may touch it

Your own 68000 and 68020 code reads and writes it like any memory. Of the
system, only these take a private address:

- `CopyMem` and `CopyMemQuick`;
- the list functions: `Insert`, `AddHead`, `AddTail`, `Remove`, `RemHead`,
  `RemTail`, `Enqueue`, `FindName` and `NewMinList`;
- dos `Read`, `Write` and `WriteChars`;
- `PrivateInfo`.

To every other library call a private address is outside memory: do not
pass one, the call usually ends the program with a bus error. `DoIO` and `SendIO` fail a request whose
`io_Data` points there with `IOERR_BADADDRESS`.

## Limits

- Never put a stack, task, message port, message or `IORequest` in private
  memory, give it to a device, or run code from it.
- Interrupt servers and software interrupts cannot use it.
- A pointer into it means nothing to another program. Do not pass one in a
  message.
- Reading an address where nothing is mapped, freed memory included, ends
  the program with a bus error.
- One program can hold as much as the pool has. Stores, the
  [Ram Disk](High-Memory#the-ram-disk) and the disk caches share it, so
  ask `PrivateInfo` for `pi_PoolUnits` and expect 0 from the functions.
- From the shell, [`Avail`](HombreShell#avail) shows the pool: what is
  free, the largest block and the largest store a program could get now,
  and what all programs hold.
- Nothing counts the programs that have private memory, or their stores
  and allocations: memory alone limits them. Hombre takes the memory for
  its own records of them as they are made, so on a nearly full machine
  `AllocPrivate` and `CreatePrivateStore` can return 0 while the pool
  still has units left. A call that returns 0 has taken nothing.
