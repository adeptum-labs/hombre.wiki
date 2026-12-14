# Floppy disks and USB sticks

The [system monitor](System-Monitor) changes the disks in DF0: to DF3:
while Hombre runs. It takes the images from the
[boot medium](Installation#amiga-disks-on-the-medium) (`BOOT:`), from a
[USB stick](#usb-sticks) (`USB0:`) or from a hard disk partition.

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

## USB sticks

A stick with a FAT16 or FAT32 file system (MBR, GPT or no partition table)
shows up in the same list as `USB0:`, `USB1:` and so on, one name for each
FAT volume, lowest free number first. Plug it in at any time: it appears
within a second or two and goes when you pull it.

Drawers work as on a hard disk, and only `.adf`, `.adz` and `.dms` files of
1 byte to 4 MiB are listed. Hombre copies the image into memory, so the stick can
come out once the disk is in the drive. An insert that is still reading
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
