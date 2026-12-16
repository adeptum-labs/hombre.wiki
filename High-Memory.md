# Memory above 2 GB

Amiga programs see at most 1914 MB of fast memory, so that every address
stays below 2 GB. On a PC with more memory than that, Hombre puts the rest
to use:

- **The Ram Disk** keeps its files there.
- **Each hard disk** gets a much larger cache.
- **Programs written for it** get
  [private memory](Private-Memory).

This has been tested in QEMU only.

## What it takes

A PC with about 2.2 GB of memory or more. Under that there is nothing left
over, and everything works as before. There is nothing to set up.

At boot the kernel takes the free memory past the Amiga's share as one
pool, in blocks of 2 MB, and keeps a margin of 64 MB for itself. It takes a
pool only if that gives it at least 64 MB. The serial log says which:

    memory: high pool <size> MiB in <n> ranges
    memory: no high pool, <size> MiB past the guest

The three uses share the pool. What one of them holds, the others cannot
have.

## The Ram Disk

With a pool, `RAM:` keeps its files in it instead of in fast memory:

- Writing to `RAM:` no longer lowers the free memory that `Avail` and the
  Workbench show.
- A file grows where it is and is never copied as it grows.
- The Ram Disk can hold as much as the pool has left. One file is still
  under 4 GB, and there are 1023 files and drawers at most.
- Without a pool it uses fast memory, as before.

It is empty after a restart, as before.

**A failed large write keeps its memory.** When a file that already has
some contents cannot grow because the pool is full, the write fails with
`disk is full`. The memory the file got on the way stays with it until you
delete the file, or write it anew.

## Disk caches

Each hard disk normally has a
[cache](Kernel-Devices#disks) of 2 MB. With a pool, the disks share an
eighth of it, at most 512 MB each. A PC with 3 GB and one disk gets about
100 MB of cache.

- A share under 16 MB is not used: the disk keeps its 2 MB.
- The sizes are set at boot.
- Writes still go to the disk at once, so the cache holds nothing that a
  power cut could lose.
- The log shows `hd<n>: cache <size> MiB in high memory`.
