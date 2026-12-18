# Installation

Hombre starts from a USB stick or a CD, and its loader can copy that
medium onto a hard disk, after which the machine boots without it. Nothing
else has to be running: no Linux, no installer program.

This page makes the medium and boots from it.
[Install to a hard disk](Installation-Hard-Disk) covers the copy onto a
disk. **An install erases the whole target disk.**

## Which image

Build the image that fits the PC:

- **A PC with UEFI, Secure Boot off:** `make image` builds
  `build/hombre.img` for a USB stick. It can install.
- **A PC with a legacy BIOS:** `make image-bios` builds
  `build/hombre-bios.img` for a USB stick. It can install.
- **One stick for both:** `make image-stick` builds
  `build/hombre-stick.img`, the BIOS image with the UEFI loader added, so
  it boots under either firmware.
- **Either, with a CD or DVD drive:** `make iso` builds `build/hombre.iso`,
  which holds both. It can install only when booted through the BIOS.

Firmware that offers both ways, as most PCs from 2012 on do, can use
any of the stick images. A stick image is 64 MiB.

## Make the medium

Put the Amiga disks you want on it at the same time:

```
make image image-bios iso DISKS="wb31.adf extras.dms"
```

**USB stick.** Check the device name with `lsblk` first: **`dd` overwrites
the disk it is given without asking.**

```
sudo dd if=build/hombre-bios.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Use `build/hombre.img` for a UEFI PC.

**CD or DVD.** Burn `build/hombre.iso` as an image, not as a file on a
data disc:

```
xorriso -as cdrecord -v dev=/dev/sr0 build/hombre.iso
```

### Amiga disks on the medium

Both loaders read the `.adf`, `.adz` and `.dms` files in the top folder of the
boot partition into memory, and Hombre offers them as the drive `BOOT:`.
What is written to an ADF from there is
[saved into the file](System-Monitor-Disks#writing-to-floppies) when the
boot volume can be written, as on a USB stick; from a CD it is
write-protected.

- **USB stick:** copy the files into the stick's top folder from any
  computer, or give them to the build with `DISKS=`. A path with spaces
  does not work in `DISKS=`; copy such files to the stick afterwards. They
  appear at the next boot.
- **CD:** the disks go in with `DISKS=`. Files added beside the image on
  the disc are not seen, because the loader reads the image inside it.
- **Limits:** 32 files, 4 MiB each, 56 MiB together, names cut to 31
  characters. Two names that end up equal get `~1`, `~2` before the
  extension. A file that does not fit is skipped, and the loader logs why
  on the screen (BIOS) or the serial port (UEFI).
- **Archives:** an `.lha` or `.lzx` file in a folder such as
  `ARCHIVES/LH0/` or `ARCHIVES/LZ0/` of the stick is mounted as that
  volume at every boot. The limits above do not hold for it: the file is
  read where it lies. See
  [The ARCHIVES folder](Archive-Volumes#the-archives-folder).

Once Hombre runs it also reads USB sticks itself: a FAT stick you plug in
later shows up in the monitor as
[`USB0:`](System-Monitor-Disks#usb-sticks).

## Boot and use the disks

Set the firmware up first:
[Secure Boot off, or legacy USB on and, where offered, SATA mode AHCI](Boot#firmware-settings).
Then start the PC from the medium; `F12` or `Esc` at power-on usually
opens a boot menu. Hombre finds no Amiga disk to boot and shows the sad
disk. Open the [system monitor](System-Monitor) with `F12`:

1. `Tab` to the drives, then `Enter` on **DF0:**.
2. Pick `BOOT:`.

   ![The partition list with BOOT: first](images/install-boot-partitions.png)

3. Pick the disk and press `Enter`.

   ![A disk on the boot medium](images/install-boot-files.png)

4. Close the monitor with `F12`. A bootable disk in DF0: starts.

   ![The disk booted](images/install-booted.png)

`BOOT:` sits next to any hard disk partitions Hombre finds, so a disk can
be taken from either. [Floppy disks and USB sticks](System-Monitor-Disks)
describes the drive controls.

## When the boot stops

Each stage writes a line on the screen and on the serial port before it
starts, so the last line says how far the boot got. On a PC without a
serial port, press Shift while the boot bar shows and the kernel's log
comes up on screen. [Reading a boot that stops](Boot#reading-a-boot-that-stops)
explains each stage's messages, and what to do about
[a black or wrong picture on a GeForce 8600M](Boot#a-black-or-wrong-picture-on-a-geforce-8600m).

Next: [install to a hard disk](Installation-Hard-Disk), or see what
Hombre drives on [Supported hardware](Supported-Hardware).
