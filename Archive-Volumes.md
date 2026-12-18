# Archive volumes

Most Amiga software is kept in `.lha` and `.lzx` archives. Hombre mounts
such an archive as a disk of its own: `LH0:` for an LHA archive, `LZ0:`
for an LZX one. You list it, copy from it and start programs straight
from it, and nothing has to be unpacked first.

![An LHA archive open on the Workbench](images/archive-volumes-workbench.png)

Here `Nexus7.lha` is the volume `Nexus7` and `RP-XAD90.LZX` the volume
`RP-XAD90`. In the shell:

```
dir LH0:
copy LZ0:xad/Install RAM:
Nexus7:Nexus7
```

## Mounting an archive

- **With `make run`:** `make run LH0=game.lha LZ0=tools.lzx`
  ([Getting started](Getting-Started#archives)).
- **While Hombre runs:** press **F12**, pick the **Disks** tab and open
  `<mount an archive>`
  ([the Disks tab](System-Monitor-Disks#archives)).
- **From a PC:** `devlink.py insert game.lha`
  ([Development link](Development-Link)).
- **At every boot:** put the file in the
  [`ARCHIVES` folder](#the-archives-folder) of the boot volume.

An LHA archive becomes `LH<n>:` and an LZX archive `LZ<n>:`, with the
lowest free number. Hombre tells the two apart by the first bytes of the
file, not by its name: an LZX archive named `.lha` is still an `LZ<n>:`.

The **volume name** is the file name without `.lha`, `.lzh` or `.lzx`:

- `Nexus7.lha` is `Nexus7:`, so `Nexus7:Nexus7` works as on a real disk.
- `Nexus 7 (The Party 1994).lha` is `Nexus 7 (The Party 1994):`.
- A `:` or `/` becomes `_`, and the name is cut at 30 characters.
- Two archives may have the same volume name. The device name, `LH0:`,
  always names one of them.

The Workbench shows each archive as a disk, after the hard disk partitions
and before the Ram Disk. `Info` lists it as full: its size is what it
holds.

### The ARCHIVES folder

Hombre mounts what lies in the folder `ARCHIVES` of the boot volume,
`BOOT:`, at every start and before the Startup-Sequence runs. Each
archive has a folder of its own there, named after the device it should
be:

```
ARCHIVES/LH0/game.lha
ARCHIVES/LZ0/tools.lzx
```

- A folder holds exactly one file. One that is empty or holds several is
  skipped.
- The file name is plain ASCII, without accented letters, and at most 63
  characters long.
- When the number is taken, or the file is of the other kind, the archive
  takes the lowest free number of its own kind.
- The serial log names each archive it mounts and says why it skipped
  one: `archive: LH0: mounted game from BOOT:ARCHIVES/LH0/game.lha, 12
  files`.

`make run LH0=` builds a boot image with this folder in it.

## Where the archive lies

The archive stays a file where it is, and Hombre reads from it as
programs ask. **It must stay in place while it is mounted.**

- **The boot medium (`BOOT:`).**
- **A USB stick.** Leave the stick in. This is unlike a
  [floppy image](System-Monitor-Disks#usb-sticks), which is copied into
  memory.
- **A hard disk partition.** While the archive is mounted, the file
  cannot be deleted or written: `Delete` says `busy, in use elsewhere`.
  Do not rename or move it either.
- **Memory**, for an archive sent over the development link.

An archive on a floppy, in `RAM:` or inside another archive cannot be
mounted.

### When the archive goes away

Pull the stick, or rename the file on its partition, and the volume has
lost its archive:

- Reading a file fails with `drive is empty`.
- The drawers can still be listed, and files written to the volume since
  it was mounted can still be read.
- The Disks tab shows the archive as `gone`, and the serial log says
  `archive: LH1: source gone`.
- Putting the stick back does not help. Unmount the archive and mount it
  again.

## Writing

The archive file is never changed. What programs write goes to memory,
as on the Ram Disk:

- New files and drawers are kept in memory.
- A file of the archive that is written to is copied to memory first.
  Opening it does not copy it.
- Deleting a file hides it. Rename, `Protect`, `Filenote` and `SetDate`
  work.
- `Relabel` renames the volume until it is unmounted.
- `Format` fails with `volume is read-only`.

All of it is gone when the archive is unmounted, and after a restart.
Copy what you want to keep to a hard disk partition.

## Formats

**LHA** archives with headers of level 0, 1, 2 or 3. The file notes and
protection bits that Amiga LhA stores are kept. These methods are read:

- `-lh0-`, `-lh1-`, `-lh4-`, `-lh5-`, `-lh6-` and `-lh7-`;
- `-lhd-`, a drawer;
- `-lzs-`, `-lz4-` and `-lz5-`;
- `-pm0-`, `-pm1-`, `-pm2-` and `-lk7-`.

**LZX** archives of the Amiga: stored and compressed files, and files
merged into one compressed group.

A file is unpacked when it is read, from any position, and its checksum
is verified when a read reaches its end.

### What cannot be read

Such a file is listed, and reading it fails:

- **Another LHA method**, such as `-lh2-` or `-lh3-`: `operation not
  available`.
- **`-lhx-`**: its unpacker needs more memory in one piece than Hombre
  hands out, so the read fails with `out of memory`.
- **A damaged file**, whose data or checksum is wrong:
  `volume format not recognised`.

An archive cut short, as by a broken download, mounts with the files
before the damage, and the Disks tab shows it as `damaged`. An archive
must start with its first header: a self-extracting program is not
mounted, and neither is ZIP or any other format.

## Limits

No number of archives, files or drawers is fixed, and an archive may be
of any size: mounting reads only the headers. What remains is what
AmigaDOS itself sets:

- **Names of 30 characters.** A longer name is cut to 30. When that name
  is taken, it ends in `~1`, `~2` and so on. The serial log lists each
  one: `archive: LH0: name shortened: <name> as <short name>`.
- **File notes of 79 characters.**
- **Files under 4 GB.** A larger one is left out.
- **Paths of 255 characters**, the device name included. A longer one is
  left out, and the log names it.

A `:` or a control character in a name becomes `_`.

## Memory

Hombre keeps recently unpacked data in a cache, so reading on in a file
does not unpack it again. The cache takes about an eighth of the memory
that is free, and always enough for the read in progress.

- **With [memory above 2 GB](High-Memory#archive-volumes):** the cache,
  what programs write and an archive sent over the development link all
  lie in the high memory pool. The cache gives memory back when the Ram
  Disk or a write to an archive volume needs it.
- **Without it:** what programs write takes fast memory, as on the Ram
  Disk. The cache and an archive sent over the development link take
  the kernel's free memory, of which the kernel keeps 16 MB for itself.

Nothing refuses to mount for want of high memory. When memory does run
out, a mount says `mount: no memory`, a read fails with `out of memory`
and a write with `no space left on the volume`.

## Unmounting

**E** on the archive's row of the Disks tab unmounts it, and so does
`devlink.py eject LH0`. While a program has a file or a lock on the
volume, such as a shell whose current directory is there, the unmount
waits: the row reads `waiting` and the status line says how many files
and locks are open. It goes through by itself once they are closed. **E**
on the waiting row gives the wait up.

After **Reboot**, the archives of the `ARCHIVES` folder are mounted again.
Those mounted from the Disks tab or over the development link are not.

## Third-party code

LHA files are unpacked with the decoders of
[lhasa](https://github.com/fragglet/lhasa) 0.6.0, which are in
`third_party/lhasa` unmodified. lhasa is under the ISC licence,
"Copyright (c) 2011-2025, Simon Howard"; see
`third_party/lhasa/COPYING.md`. The LHA header reader and the LZX unpacker
are Hombre's own.
