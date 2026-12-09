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
4. Open the `.adf` or `.dms` file.

![Floppy images on a hard disk partition](images/system-monitor-browse.png)

The browser lists drawers, then `.adf` and `.dms` files, up to 256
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

## When an insert fails

An image goes in read-only. It must be an ADF, or a DMS archive of 4 MiB
or less that unpacks to a whole disk. It need not hold an AmigaDOS file
system: see [Disks without a file system](#disks-without-a-file-system).
The status line says what went wrong:

- `insert: file larger than 4 MiB`: too large to be a floppy.
- `insert: empty file`: the file holds nothing.
- `insert: unknown format`: neither an ADF nor a DMS archive.
- `insert: DMS unpack failed`: the archive is damaged.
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

Drawers work as on a hard disk, and only `.adf` and `.dms` files of 1 byte
to 4 MiB are listed. Hombre copies the image into memory, so the stick can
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

The disk cannot be formatted: floppies are read-only.

## Restarting with a disk in DF0:

To start a disk from its
[boot block](Compatibility-and-Status-Amiga-Hardware#disks-with-their-own-boot-block),
put it into DF0: and press **Reboot** and `Y`. Hombre restarts and boots
from that disk.

The disks in the other drives are kept too. A disk that came from `BOOT:`,
a stick or a hard disk partition is carried across; an image read from the
drive's own device is read again by the new start.

Back to the [system monitor](System-Monitor).
