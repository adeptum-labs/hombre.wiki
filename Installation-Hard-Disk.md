# Install to a hard disk

The loader on the [boot medium](Installation) can copy that medium onto a
hard disk. The machine then boots without the stick or the CD.

**An install erases the whole target disk.** It cannot go beside another
system or keep what is on the disk.

## Before you start

Connect the target disk first. The loader offers an install only when it
finds a disk it can write: not the medium itself, at least 64 MiB, with
512-byte sectors. At most 8 disks are looked at under BIOS and 9 under
UEFI.

USB sticks and cards count as disks too, and are marked `removable`. A
machine with such a disk shows the prompt at every boot, also from the
installed disk. One without shows nothing and waits for nothing.

## The steps

1. Boot from the medium. A line appears and waits three seconds:

   `Press I within 3 seconds to install Hombre to a hard disk`

2. Press `I`. Each disk is listed with a number, its size, its partition
   table (MBR, GPT or none) and where it sits (`BIOS drive 0x81`,
   `SATA port 1`, `USB`, ...). Two disks of the same size are told apart
   by that last part. Press the number, or `Esc` to cancel.

   ![The disk list under legacy BIOS](images/install-bios-choose.png)

3. The loader says which disk will be erased and asks for `YES`. Type it
   in capitals and press `Enter`. Anything else cancels.

   ![The confirmation under legacy BIOS](images/install-bios-confirm.png)

   The UEFI loader asks the same, in its own text console.

   ![The confirmation under UEFI](images/install-uefi-confirm.png)

4. A dot is printed for every megabyte copied. At the end the loader says
   so and carries on booting from the medium.

   ![A finished install](images/install-bios-installed.png)

5. Remove the medium and restart. The disk boots by itself.

Under BIOS the copy goes through the firmware 32 KiB at a time, or 16 KiB
from a CD, so it is slower than a normal disk copy. Expect minutes for the
64 MiB image rather than seconds.

## What is written

The loader copies the medium's 64 MiB disk image to the start of the
target disk: the partition table, the boot code and the FAT32 partition
with the kernel and your Amiga disks. The rest of the disk is left as it
was, apart from the end, which is cleared so that no old backup partition
table remains. A UEFI install also moves the GPT's backup table to the end
of the disk.

The image is copied as it is, so the disks on the stick are on the
installed system too, under `BOOT:`. To change them later, put the disk in
a computer and copy files to that partition, or install again from a newer
medium.

## How it protects the disk

- The medium is never listed, so it cannot be erased by mistake.
- Nothing is written before the medium's own partition table has been read
  and checked and the whole image has been read once. Extended partitions
  and images over 1 GiB are refused, and so is a medium shorter than its
  table says.
- The first sector of the target is cleared first and written last. An
  install that stops part way leaves a disk that does not boot rather than
  one that half boots.
- Every write is read back and compared.
- `Esc` or anything but `YES` leaves the disk untouched.

## Messages

- `Installation cancelled.` Esc, a wrong number or anything but `YES`.
  Nothing was written.
- `Installed. Remove the boot medium before the next start.` Done.
- `Installation failed: ... The disk was not changed.` The failure came
  before the first write: the medium could not be read through, so the
  disk is as it was.
- `Installation failed: ... at sector N. The disk will not boot.` A write
  or compare failed once the install had begun, a refused first write to a
  write-protected disk included. Try again or use another disk.

## When the prompt does not appear

- There is no other disk, or it is smaller than 64 MiB.
- The disk has sectors that are not 512 bytes, or is write protected.
  UEFI can tell; BIOS finds out at the first write.
- The medium's own partition table is one the installer will not copy: an
  extended partition, no used partition, or an image over 1 GiB. The
  loader then says nothing and boots on.
- Under UEFI the loader could not tell for certain which disk it came
  from. It then offers nothing.
- The medium is a CD booted under UEFI. A CD's sectors are not 512 bytes,
  so use the USB stick for a UEFI install.

## A disk controller in IDE mode

A machine whose disk controller is in IDE (compatibility) mode boots and
installs, because the BIOS reads and writes the disk for the loader. Once
Hombre itself runs, it does not drive such a controller, so the installed
disk is not a volume there: the `BOOT:` disks work, but nothing can be
saved on it. Switch the controller to AHCI in the BIOS setup when it has
the option. The log says so when it finds a controller in IDE mode.

Next: [Supported hardware](Supported-Hardware) lists what Hombre drives.
