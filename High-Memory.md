# Memory above 2 GB

Amiga programs see at most 1914 MB of fast memory, so that every address
stays below 2 GB. On a PC with more memory than that, Hombre puts the rest
to use:

- **The Ram Disk** keeps its files there.
- **Each hard disk** gets a much larger cache.
- **[Archive volumes](#archive-volumes)** keep their unpacked data there.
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

These uses share the pool. What one of them holds, the others cannot
have.

## How much is free

[`Avail`](HombreShell#avail) shows the pool on a machine that has one:

- The **`high`** row is the pool: what is still free, what is in use and
  its size.
- The **`all`** row adds the pool to chip and fast memory.
- **`High memory in use`** splits the used part between the Ram Disk, the
  disk caches and private memory.

The `chip`, `fast` and `total` rows are what `AllocMem` can give, as on an
Amiga. The pool is never part of them, and exec's `AvailMem` does not
count it either.

The Workbench title bar counts the free part of the pool in its
[`other mem`](Supported-Hardware#memory) figure. So that figure, and the
`high` and `all` rows, drop as `RAM:` fills, as a program takes private
memory, and with the disk caches.

## The Ram Disk

With a pool, `RAM:` keeps its files in it instead of in fast memory:

- Writing to `RAM:` does not lower the chip and fast memory that programs
  can allocate. It lowers the free
  [high memory](#how-much-is-free) instead, page by page.
- A file grows where it is and is never copied as it grows.
- The Ram Disk can hold as much as the pool has left. One file is still
  under 4 GB. The number of files and drawers has no limit but memory;
  names are at most 30 characters and comments 79.
- Without a pool it uses fast memory, as before.

It is empty after a restart, as before.

**A failed large write keeps its memory.** When a file that already has
some contents cannot grow because the pool is full, the write fails with
`no space left on the volume`. The memory the file got on the way stays with it until you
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

## Archive volumes

An [archive volume](Archive-Volumes) reads its `.lha` or `.lzx` file in
place and takes memory for three things. With a pool, all three lie in
it:

- **The cache of unpacked data,** in blocks of 2 MB. It grows to about an
  eighth of the pool's free memory. When the Ram Disk or a write to an
  archive volume finds the pool full, the cache gives blocks back first.
- **What programs write to the volume.** It is kept as the Ram Disk keeps
  its files, and `Avail` counts it as `Ram Disk`.
- **An archive sent over the [development link](Development-Link),**
  which is held whole until it is unmounted.

The cache and a sent archive are part of the `high` row's memory in use,
but of none of the three figures under `High memory in use`.

Without a pool, archive volumes work the same. What programs write takes
fast memory, and the cache and a sent archive take the kernel's own free
memory.
