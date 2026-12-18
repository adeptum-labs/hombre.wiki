# Floppy disks and USB sticks

The [system monitor](System-Monitor) changes the disks in DF0: to DF3:
while Hombre runs. It takes the images from the
[boot medium](Installation#amiga-disks-on-the-medium) (`BOOT:`), from a
[USB stick](#usb-sticks) (`USB0:`) or from a hard disk partition. Its
**Disks** tab also mounts [LHA and LZX archives](#archives) as volumes.

## Insert and eject

1. Select a drive: click it, or press `Tab` and move with the arrow keys.
2. Press **Insert**, `Enter` or double-click the drive.
3. Pick `BOOT:`, a `USB` volume or a partition, then open drawers down to
   the image. **Up** or `Backspace` goes back one level.
4. Open the `.adf`, `.adz` or `.dms` file.

![Floppy images on a hard disk partition](images/system-monitor-browse.png)

The browser lists drawers, then `.adf`, `.adz` and `.dms` files, up to 256
entries. Hombre reads the image a piece at a time while the machine runs
on, and the status line names the volume once it is in.

![HombreTest in DF1: and Pics in DF2:](images/system-monitor-inserted.png)

Close the monitor and the new disks are on the Workbench.

![The inserted disks on the Workbench](images/system-monitor-workbench.png)

**Eject** (`E`) takes the disk out of the selected drive. Ejecting DF0:
asks first.

To get images onto a partition, add them when you make the disk with
`mkhdf --add <partition>:<path>=<file>`, or copy them inside Hombre
([Getting started](Getting-Started#hard-disk-images)).

## Writing to floppies

Programs, the shell and the Workbench write to a floppy through AmigaDOS, on
OFS and FFS disks, and through `trackdisk.device`. A
[boot block program](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block)
writes with disk DMA. Each change is saved into the ADF the disk came from,
so it is there the next time.

A disk can be written when it is a plain ADF of 901 120 or 1 802 240 bytes
and came from one of these:

- a file on an FFS hard disk partition that can be written;
- a file on a USB stick that can be written;
- a file on the boot medium (`BOOT:`), when the boot volume can be written;
- in QEMU, a drive that is not read-only and holds nothing but the image.

Any other disk is write-protected, as with the tab of a real floppy: a DMS
or ADZ archive, an image sent over the
[development link](Development-Link), a file on an OFS partition or a CD,
and a file that a program has open or locked when it is inserted. The same
file in a second drive is write-protected there.

The status line says `(write-protected)` when such a disk goes in, and the
serial log says where a disk is saved to, or why it is not. When a save
fails, as after pulling the stick the file is on, the disk is
write-protected until a new one is inserted, and the log says
`saving failed, now write-protected`.

Only the image's own data is overwritten: the file keeps its size, date and
place. A power cut can leave the last change partly written, as pulling a
real floppy during a write does. While a drive saves to a file of a hard
disk partition, the file cannot be opened or deleted, and the partition
cannot be inhibited.

## When an insert fails

An image must be an ADF, or a DMS or ADZ archive of 4 MiB or less that
unpacks to a whole disk. It need not hold an AmigaDOS file
system: see [Disks without a file system](#disks-without-a-file-system).
The status line says what went wrong:

- `insert: file larger than 4 MiB`: too large to be a floppy.
- `insert: empty file`: the file holds nothing.
- `insert: unknown format`: neither an ADF nor a DMS or ADZ archive.
- `insert: DMS unpack failed` or `insert: ADZ unpack failed`: the archive
  is damaged.
- `insert: mount not a floppy image size`: the archive does not unpack to
  the size of a floppy.
- `insert: no memory`: no room to hold the image.
- `disk request waiting: Forbid held`: a task holds `Forbid`. Suspend or
  end it.
- `disk request waiting: DOS list locked`: a task holds the DOS list. The
  change happens once it lets go.

## Archives

The **Disks** tab (`5`) lists the four floppy drives and, under them, the
[archive volumes](Archive-Volumes) that are mounted: LHA archives as
`LH0:`, `LH1:` and on, LZX archives as `LZ0:` and on.

![The Disks tab with three archives mounted](images/system-monitor-archives.png)

A row shows the device, the volume name, the state, the number of files
and where the archive file lies. The state is `ok`, or one of these in
the warning colour:

- `damaged`: the archive is cut short or broken. The files before the
  damage are there.
- `gone`: the archive file is no longer there, as after its stick was
  pulled. Reading from the volume fails; unmount it.
- `waiting`: the volume waits to be unmounted.

Up, Down, `PgUp`, `PgDn`, `Home` and `End` move through the drives and
the archives, and a click selects a row. `Escape` goes back to the System
Monitor tab. On a drive, `Enter` opens the browser for a floppy image and
`E` ejects the disk, as described above.

### Mount

1. Select `<mount an archive>`, the last row: `End` goes there.
2. Press `Enter` or `Insert`, or double-click the row.
3. Pick `BOOT:`, a `USB` volume or a partition, and open drawers down to
   the archive.
4. Open the `.lha`, `.lzh` or `.lzx` file.

This browser lists drawers and the files with those three endings, of any
size. Under `BOOT:` it shows every folder of the boot volume, not only
the floppy images in its top folder.

The archive takes the lowest free number of its kind, and the status line
names it: `mount: LH1: xad_bzip2_mos, 6 files`. Close the monitor and the
volume is on the Workbench.

The archive file is read as programs use the volume, so a stick has to
stay in while an archive on it is mounted
([Where the archive lies](Archive-Volumes#where-the-archive-lies)).

### Unmount

Select the archive and press `E`. The status line says
`eject LH1: unmounted`, and the volume leaves the Workbench.

While a program has a file open or a lock on the volume, the unmount
waits instead, as with a shell whose current directory is there:

    eject LH0: waiting, 0 files and 1 lock open

The row reads `waiting`. Once the files and locks are closed, the archive
is unmounted by itself. `E` on the waiting row gives the wait up, with
`eject LH0: cancelled`.

### When a mount fails

- `mount: not an LHA or LZX archive`: the file does not start as either
  kind does, whatever its name.
- `mount: archive damaged`: not one file of it can be read.
- `mount: LH0: damaged after 3 entries`: the archive is mounted with the
  3 entries before the damage; the rest is cut off or broken.
- `mount: no memory`: no room for the list of its files.
- `mount: no such file`, `mount: no such partition` or
  `mount: the volume cannot be read`: the file or its disk went away
  after it was listed.
- `mount: DOS is not running`: there is no AmigaDOS to mount it in, as at
  the [sad disk](Getting-Started#when-nothing-can-start) or while a boot
  block program has the machine.

The two `disk request waiting` lines above hold for archives too.

## USB sticks

A stick with a FAT16 or FAT32 file system (MBR, GPT or no partition table)
shows up in the same list as `USB0:`, `USB1:` and so on, one name for each
FAT volume, lowest free number first. Plug it in at any time: it appears
within a second or two and goes when you pull it.

Drawers work as on a hard disk, and only `.adf`, `.adz` and `.dms` files of
1 byte to 4 MiB are listed. Hombre copies the image into memory, so the stick can
come out once the disk is in the drive. An [archive](#archives) is not
copied: its stick stays in. An insert that is still reading
when the stick is pulled stops with an error, and an image already in the
drive stays.

Up to 4 sticks and 8 volumes are kept. exFAT sticks (most of 64 GB and up)
are not read: format them FAT32. A stick that holds an Amiga RDB at boot
is also a hard disk like any other. See
[Supported hardware](Supported-Hardware#usb-storage).

## Disks without a file system

Many games load their data themselves and keep no AmigaDOS file system on
the disk, or only a `DOS` boot block with no usable root block behind it.
Such a disk goes into the drive like any other. As on an Amiga:

- The Workbench shows an icon named after the drive, such as `DF1:NDOS`.
  It does not open.
- The monitor shows `NDOS` for the drive.
- `Info` lists the drive as `Not a DOS disk`. A packet that asks the drive
  about its disk gets `ID_NOT_REALLY_DOS`.
- Opening, listing or writing a file on it fails with
  `ERROR_NOT_A_DOS_DISK`.
- `trackdisk.device` and the floppy drive model still read the disk.

When it is [not write-protected](#writing-to-floppies), dos `Format` can make
a DOS disk of it, with the drive inhibited. The Workbench's Format Disk does
not format yet.

## Restarting with a disk in DF0:

To start a disk from its
[boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block),
put it into DF0: and press **Reboot** and `Y`. Hombre restarts and boots
from that disk.

The disks in the other drives are kept too. A disk that came from `BOOT:`,
a stick or a hard disk partition is inserted again from its file, so what
was saved is there and a disk that could be written still can. An image read
from the
drive's own device is read again by the new start. A disk whose save failed
is carried across as it is in memory.

Back to the [system monitor](System-Monitor).
