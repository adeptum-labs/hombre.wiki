# Installation

Hombre starts from a USB stick or a CD, and its loader can copy that
medium onto a hard disk, after which the machine boots without it. This
page covers making the medium, putting Amiga disks on it, booting, and
installing. Nothing else has to be running: no Linux, no installer
program.

**An install erases the whole target disk.** It cannot go beside another
system or keep what is on the disk.

## What you need

| You have | Build | Boots | Installs |
|---|---|---|---|
| A PC with legacy BIOS | `make image-bios` (`hombre-bios.img`) | USB stick | yes |
| A PC with UEFI, Secure Boot off | `make image` (`hombre.img`) | USB stick | yes |
| Either, with a CD or DVD drive | `make iso` (`hombre.iso`) | CD or DVD | BIOS only |

Firmware that offers both ways, as most PCs from 2012 on do, can use
either image. The stick image is 64 MiB, and the CD image holds both.

## Make the medium

Put the Amiga disks you want on it at the same time (see
[Amiga disks on the medium](#amiga-disks-on-the-medium)), then:

```
make image image-bios iso DISKS="wb31.adf extras.dms"
```

**USB stick.** Check the device name with `lsblk` first: `dd` overwrites
the disk it is given without asking.

```
sudo dd if=build/hombre-bios.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Use `build/hombre.img` for a UEFI PC.

**CD or DVD.** Burn `build/hombre.iso` as an image, not as a file on a
data disc:

```
xorriso -as cdrecord -v dev=/dev/sr0 build/hombre.iso
```

## Amiga disks on the medium

The firmware can read the boot medium before Hombre runs, so both loaders
read the `.adf` and `.dms` files in the top folder of the boot partition
into memory, and Hombre offers them as the drive `BOOT:`. This is a copy
taken at power-on. Once Hombre runs it also drives USB sticks itself: a
stick you plug in later shows up in the monitor as
[`USB0:`](System-Monitor#usb-sticks), drawers and all.

- **USB stick:** copy the files into the stick's top folder from any
  computer, or give them to the build with `DISKS=`. A path with spaces
  does not work in `DISKS=`; copy such files to the stick afterwards.
- **CD:** the disks go in with `DISKS=`. Files added beside the image on
  the disc are not seen, because the loader reads the image inside it.
- **Limits:** 32 files, 4 MiB each, 56 MiB together, names cut to 31
  characters (two names that end up equal get `~1`, `~2` before the
  extension). A file that does not fit is skipped, and the loader logs
  why on the screen (BIOS) or the serial console (UEFI).
- Disks added to a stick appear at the next boot.

## Boot and use the disks

Start the PC from the medium (usually `F12` or `Esc` at power-on opens a
boot menu). Hombre finds no Amiga disk to boot and shows the sad disk.
Open the [System Monitor](System-Monitor) with `F12`:

1. `Tab` to the drives, then `Enter` on **DF0:**.
2. Pick `BOOT:`.

   ![The partition list with BOOT: first](images/install-boot-partitions.png)

3. Pick the disk and press `Enter`.

   ![A disk on the boot medium](images/install-boot-files.png)

4. Close the monitor with `F12`. A bootable disk in DF0: starts.

   ![The disk booted](images/install-booted.png)

`BOOT:` is read-only and sits next to any hard disk partitions Hombre
finds, so a disk can be taken from either. [System
Monitor](System-Monitor#floppy-disks) describes the drive controls.

## Install to a hard disk

Insert the target disk before starting. The loader offers an install only
when it finds a disk it can write: not the medium itself, large enough,
with 512-byte sectors. At most 8 disks are looked at under BIOS and 9
under UEFI. USB sticks and cards count as disks too, and are marked
`removable`. A machine with such a disk shows the prompt at every boot,
also from the installed disk, and one without shows nothing and waits for
nothing.

1. Boot from the medium. A line appears and waits three seconds:

   `Press I within 3 seconds to install Hombre to a hard disk`

2. Press `I`. Each disk is listed with a number, its size, MBR, GPT or no
   partition table, and where it sits (`BIOS drive 0x81`, `SATA port 1`,
   `USB`, ...). Two disks of the same size are told apart by that last
   part. Press the number, or `Esc` to cancel.

   ![The disk list under legacy BIOS](images/install-bios-choose.png)

3. The loader says which disk will be erased and asks for `YES`. Type it
   in capitals and press `Enter`. Anything else cancels.

   ![The confirmation under legacy BIOS](images/install-bios-confirm.png)

   The UEFI loader asks the same, in its own text console.

   ![The confirmation under UEFI](images/install-uefi-confirm.png)

4. A dot is printed for every megabyte copied. At the end the loader
   says so and carries on booting from the medium.

   ![A finished install](images/install-bios-installed.png)

5. Remove the medium and restart. The disk boots by itself.

### What is written

The loader copies the medium's disk image, 64 MiB, to the start of the
target disk: the partition table, the boot code and the FAT32 partition
with the kernel and your Amiga disks. The rest of the disk is left as it
was, apart from the end, which is cleared so that no old backup partition
table remains. A UEFI install also moves the GPT's backup table to the end
of the disk.

The image is copied as it is, so the disks on the stick are on the
installed system too, under `BOOT:`. To change them later, put the disk
in a computer and copy files to that partition, or install again from a
newer medium.

### How it protects the disk

- The medium is never listed, so it cannot be erased by mistake.
- Nothing is written before the medium's own partition table has been read
  and checked and the whole image has been read once. Extended partitions
  and images over 1 GiB are refused, and so is a medium shorter than its
  table says.
- The first sector of the target is cleared first and written last, so an
  install that stops part way leaves a disk that does not boot rather than
  one that half boots.
- Every write is read back and compared.
- `Esc` or anything but `YES` leaves the disk untouched.

### Messages

| Message | Meaning |
|---|---|
| `Installation cancelled.` | Esc, a wrong number or anything but `YES`. Nothing was written. |
| `Installed. Remove the boot medium before the next start.` | Done. |
| `Installation failed: ... The disk was not changed.` | The failure came before the first write: the medium could not be read through, so the disk is as it was. |
| `Installation failed: ... at sector N. The disk will not boot.` | A write or compare failed once the install had begun, including a refused first write (a write-protected disk). Try again or use another disk. |

When the prompt does not appear:

- There is no other disk, or it is smaller than 64 MiB.
- The medium's own partition table is one the installer will not copy: an
  extended partition, no used partition, or an image over 1 GiB. The
  loader then says nothing and boots on.
- The disk has sectors that are not 512 bytes, or is write protected
  (UEFI can tell, BIOS finds out at the first write).
- Under UEFI the loader could not tell for certain which disk it came
  from. It then offers nothing.
- The medium is a CD booted under UEFI. A CD's sectors are not 512 bytes,
  so use the USB stick for a UEFI install.

## Run it on an old laptop

A machine whose disk controller is in IDE (compatibility) mode boots and
installs, because the BIOS reads and writes the disk for the loader. Once
Hombre itself runs, it reads only AHCI, NVMe and virtio disks, so the
installed disk is not a volume there: the `BOOT:` disks work, but
nothing can be saved on it. Switching the controller to AHCI in the BIOS
setup, when it has the option, gives Hombre the disk.

Under BIOS the copy goes through the firmware 32 KiB at a time (16 KiB
from a CD), so it is slower than a normal disk copy. Expect minutes for the 64 MiB
image rather than seconds.
