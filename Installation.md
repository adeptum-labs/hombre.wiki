# Installation

Hombre starts from a USB stick or a CD, and its loader can copy that
medium onto a hard disk, after which the machine boots without it. Nothing
else has to be running: no Linux, no installer program.

**An install erases the whole target disk.** It cannot go beside another
system or keep what is on the disk.

## Which image

Build the image that fits the PC:

- **A PC with UEFI, Secure Boot off:** `make image` builds
  `build/hombre.img` for a USB stick. It can install.
- **A PC with a legacy BIOS:** `make image-bios` builds
  `build/hombre-bios.img` for a USB stick. It can install.
- **Either, with a CD or DVD drive:** `make iso` builds `build/hombre.iso`,
  which holds both. It can install only when booted through the BIOS.

Firmware that offers both ways, as most PCs from 2012 on do, can use
either stick image. A stick image is 64 MiB.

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

Both loaders read the `.adf` and `.dms` files in the top folder of the
boot partition into memory, and Hombre offers them as the read-only drive
`BOOT:`.

- **USB stick:** copy the files into the stick's top folder from any
  computer, or give them to the build with `DISKS=`. A path with spaces
  does not work in `DISKS=`; copy such files to the stick afterwards. They
  appear at the next boot.
- **CD:** the disks go in with `DISKS=`. Files added beside the image on
  the disc are not seen.
- **Limits:** 32 files, 4 MiB each, 56 MiB together, names cut to 31
  characters. A file that does not fit is skipped, and the loader logs why
  on the screen (BIOS) or the serial port (UEFI).

Once Hombre runs it also reads USB sticks itself: a FAT stick you plug in
later shows up in the monitor as [`USB0:`](System-Monitor#usb-sticks).

## Firmware settings

- **UEFI:** Secure Boot off, the stick first in the boot order.
- **BIOS:** SATA mode AHCI (not IDE or RAID), legacy USB support on, the
  stick first in the boot order.
- **Worked example, HP Compaq dc7900 / 7900 Elite** (BIOS only): F10 for
  the setup. Storage, Storage Options, SATA Emulation: AHCI. Advanced,
  Device Options (on some versions Security, USB Security): legacy USB
  support on. Storage, Boot Order: the USB device first, or F9 at power-on
  for the boot menu.

## Boot and use the disks

Start the PC from the medium; `F12` or `Esc` at power-on usually opens a
boot menu. Hombre finds no Amiga disk to boot and shows the sad disk. Open
the [system monitor](System-Monitor) with `F12`:

1. `Tab` to the drives, then `Enter` on **DF0:**.
2. Pick `BOOT:`.

   ![The partition list with BOOT: first](images/install-boot-partitions.png)

3. Pick the disk and press `Enter`.

   ![A disk on the boot medium](images/install-boot-files.png)

4. Close the monitor with `F12`. A bootable disk in DF0: starts.

   ![The disk booted](images/install-booted.png)

## Install to a hard disk

Connect the target disk before starting. The loader offers an install only
when it finds a disk it can write: not the medium itself, at least 64 MiB,
with 512-byte sectors. USB sticks and cards count as disks too, and are
marked `removable`. A machine with such a disk shows the prompt at every
boot, also from the installed disk.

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

4. A dot is printed for every megabyte copied. At the end the loader says
   so and carries on booting from the medium.

   ![A finished install](images/install-bios-installed.png)

5. Remove the medium and restart. The disk boots by itself.

Under BIOS the copy goes through the firmware in small pieces, so expect
minutes rather than seconds. The UEFI loader asks the same questions in its
own text console:

![The confirmation under UEFI](images/install-uefi-confirm.png)

### What is written

The loader copies the medium's 64 MiB disk image to the start of the
target disk: the partition table, the boot code and the FAT32 partition
with the kernel and your Amiga disks. The rest of the disk is left as it
was, apart from the end, which is cleared so that no old backup partition
table remains. A UEFI install also moves the GPT's backup table there.

The disks on the stick are on the installed system too, under `BOOT:`. To
change them later, put the disk in a computer and copy files to that
partition, or install again from a newer medium.

### How it protects the disk

- The medium is never listed, so it cannot be erased by mistake.
- Nothing is written before the medium's own partition table has been
  checked and the whole image has been read once.
- The first sector of the target is cleared first and written last. An
  install that stops part way leaves a disk that does not boot rather than
  one that half boots.
- Every write is read back and compared.
- `Esc` or anything but `YES` leaves the disk untouched.

### Messages

- `Installation cancelled.` Nothing was written.
- `Installation failed: ... The disk was not changed.` The medium could
  not be read through, so nothing was written.
- `Installation failed: ... at sector N. The disk will not boot.` A write
  or compare failed once the install had begun, a write-protected disk
  included. Try again or use another disk.

### When the prompt does not appear

- There is no other disk, or it is smaller than 64 MiB.
- The disk has sectors that are not 512 bytes, or is write protected.
- The medium's own partition table is one the installer will not copy: an
  extended partition, no used partition, or an image over 1 GiB.
- Under UEFI the loader could not tell for certain which disk it came
  from.
- The medium is a CD booted under UEFI. Use the USB stick for a UEFI
  install.

## A disk controller in IDE mode

A machine whose disk controller is in IDE (compatibility) mode boots and
installs, because the BIOS reads and writes the disk for the loader. Once
Hombre itself runs, it does not drive such a controller, so the installed
disk is not a volume there: the `BOOT:` disks work, but nothing can be
saved on it. Switch the controller to AHCI in the BIOS setup when it has
the option. The log says so when it finds a controller in IDE mode.

## When the boot stops

Each stage writes a line on the screen and on the serial port COM1
(115200 8N1) before it starts, so the last line says how far the boot got.

- **No serial port?** Press Shift while the boot bar shows. The kernel's
  log comes up on screen, with a report of the PCI devices, memory, screen
  mode and sound codecs, and waits for one more key so the screen can be
  photographed. A crash shows the log by itself.
- **BIOS stage 1** prints letters: `HEPFL` when all is well. A `!` and a
  letter mean it stopped: `!x` the BIOS has no INT 13h extensions, `!p` no
  active partition, `!f` a bad boot sector, `!r` a disk read failed three
  times, `!m` no stage 2, `!s` a bad stage 2 length.
- **BIOS stage 2** logs `bios: <step>` before each step. On a failure it
  prints `bios: error: <why>` and `bios: stopped while <step>` in red.
- **The UEFI loader** prints a line on screen and COM1, then stops.
- **No keyboard.** Without a USB or PS/2 keyboard Hombre says so on the
  screen and the boot ends. See
  [Supported hardware](Supported-Hardware#keyboard-and-mouse).

### A black or wrong picture on a GeForce 8600M

On this card Hombre takes the screen over itself. If the picture goes
black or wrong, boot the BIOS image and hold **Alt** while the loader
picks the display mode: Hombre then leaves the card in the firmware's
mode.

Hold **Ctrl** instead for a careful boot. The log shows the card's
registers before the driver changes anything and waits for a key. Then the
new mode must be confirmed with a key within 10 seconds, or the firmware's
mode comes back. [Devices](Kernel-Devices#graphics-drivers) has the
details.

Next: [Supported hardware](Supported-Hardware) lists what Hombre drives.
