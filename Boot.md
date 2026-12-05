# Boot

Hombre boots on a UEFI PC from `build/hombre.img` (`make image`) and on a
legacy BIOS PC from `build/hombre-bios.img` (`make image-bios`). Both
load the same `KERNEL.ELF` and hand it the same BootInfo.

![UEFI and BIOS boot](images/boot-flow.svg)

![The disk images](images/boot-disk-layout.svg)

## The two ways

| | UEFI | Legacy BIOS |
|---|---|---|
| Firmware | UEFI 64-bit, Secure Boot off | BIOS with CSM or a plain BIOS |
| Image | `hombre.img`: GPT, FAT32 ESP | `hombre-bios.img`: MBR, one active FAT32 partition |
| What starts | `EFI/BOOT/BOOTX64.EFI` on the ESP | Stage 1 in the MBR, then stage 2 in the partition's reserved sectors |
| Kernel | `KERNEL.ELF` on the ESP | `KERNEL.ELF` in the partition's root |
| Display | GOP | VESA VBE 2.0 or later, 32-bit linear mode, the monitor's EDID size if offered |
| Input | USB on xHCI, or PS/2 | PS/2, or USB through the BIOS's legacy USB emulation |

## Write the image to a USB stick

```
sudo dd if=build/hombre-bios.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Use `build/hombre.img` for a UEFI PC. Check the device name with `lsblk`
first: `dd` overwrites the disk it is given without asking.

## Floppy images on the boot medium

Copy `.adf` and `.dms` files to the top folder of the stick's partition,
on any PC, or let the build do it for paths without spaces:

```
make image-bios DISKS="wb31.adf extras.adf"
```

The loader reads them into memory before Hombre starts, so no USB or CD
driver is involved. At the sad disk, press `F12`, `Tab` to the drives,
`Enter` on DF0:, open `BOOT:`, pick the disk and press `F12` again: it
boots. Limits: 32 files, 4 MiB each, 56 MiB together, names cut to 31
characters. Disks added to the stick appear at the next boot.

## Booting from a CD or DVD

```
make iso DISKS="wb31.adf extras.adf"
```

builds `build/hombre.iso` with both loaders. Burn it as an image, not as a
file on a data disc. The disk images must be given to the build: the loader
reads them from the image inside the CD, so files added beside it are not
seen.

Under legacy BIOS the CD boots, lists its disks under `BOOT:` and installs.
Under UEFI it boots and lists them, but offers no install: use the USB stick
for that.

## Installing to a hard disk

Both loaders can copy the medium they booted from onto an internal disk,
which then boots without the stick. No other system is needed.

**This erases the whole target disk.** There is no way to install beside
another system.

1. Copy the `.adf` and `.dms` files you want to keep to the stick first.
   They are installed with it and stay under `BOOT:`.
2. Boot from the stick. When a disk can be installed to, the loader prints
   `Press I within 3 seconds to install Hombre to a hard disk`.
3. Press `I`, then the number of the disk. `Esc` cancels.
4. Type `YES` in capitals and press `Enter`. Anything else cancels.
5. At `Installed. Remove the boot medium before the next start.`, Hombre
   boots on from the stick. Remove it before the next start.

The medium itself is never listed. Every write is read back, and an install
that stops part way leaves a disk that does not boot. Copying the 64 MiB
image can take several minutes on a disk the firmware drives without DMA.

Use the stick built for your firmware: `hombre.img` installs a UEFI disk
(GPT), `hombre-bios.img` a legacy BIOS disk (MBR). A machine with a second
disk shows the three second prompt at every boot.

## Firmware settings

- **UEFI:** Secure Boot off, the stick first in the boot order.
- **BIOS:** SATA mode AHCI (not IDE or RAID), legacy USB support on, the
  stick first in the boot order. Hombre sees only AHCI and NVMe disks.
- **Worked example, HP Compaq dc7900 / 7900 Elite** (BIOS only): F10 for
  the setup. Storage, Storage Options, SATA Emulation: AHCI. Advanced,
  Device Options (on some versions Security, USB Security): legacy USB
  support on. Storage, Boot Order: the USB device first, or F9 at power-on
  for the boot menu.

## Reading a boot that stops

Each stage writes a line on the screen and on COM1 (115200 8N1) before it
starts, so the last line says how far the boot got. The kernel's own lines
follow, `ps2:` and `usb:` among them.

**On a PC without a serial port**, press Shift while the boot bar shows.
The kernel's log comes up on screen, with a report of the PCI devices,
memory, screen mode and sound codecs. The boot waits there for one more
key, so the screen can be photographed. A CPU exception, a panic or a halt
shows the log by itself.

**On a PC with a GeForce 8600M**, Hombre takes the screen over when a
program first shows, or at the sad disk when there is nothing to start. If
the picture goes black or wrong, boot
the BIOS image and hold Alt while the loader picks the display mode.
Hombre then leaves the card in the firmware's mode. Hold Ctrl instead for a
careful boot: the log comes up with the card's registers before the
driver changes anything and waits for a key, then the new mode must be
confirmed with a key within 10 seconds, or the firmware's mode comes back.
When the driver gives up while taking the panel over, the log comes up on
screen with a register dump and the reason, and the boot waits for a key.
See [Devices](Kernel-Devices#graphics-drivers).

| Where | What is shown |
|---|---|
| Stage 1 | Letters on screen and COM1, `HEPFL` when all is well |
| Stage 2 | `bios: error: <why>`, then `bios: stopped while <step>`, in red |
| Loader (UEFI) | A line on screen and COM1, then it stops |

Stage 1 prints `H` when it starts, `E` when the disk extensions are there,
`P` for the active partition, `F` for its checked boot sector and `L` when
stage 2 is loaded. A `!` and a letter mean it stopped:

| Error | Meaning |
|---|---|
| `!x` | The BIOS has no INT 13h extensions |
| `!p` | No active partition in the MBR |
| `!f` | The partition's boot sector is not valid, or has too few reserved sectors |
| `!r` | A disk read failed three times |
| `!m` | No stage 2 at reserved sector 32 |
| `!s` | Stage 2's length is 0 or too large |

Stage 2 logs `bios: <step>` before each step: checking the processor,
enabling the A20 line, reading the memory map, opening the boot disk,
reading KERNEL.ELF, loading the kernel, finding the ACPI tables, choosing
a display mode, building the page tables, starting the kernel.

## Try it in QEMU

- UEFI: `make run` boots in OVMF; `tools/boot_check.sh` is the headless
  check.
- BIOS: SeaBIOS is QEMU's default firmware. `make check-bios` boots
  `hombre-bios.img` on the q35 and pc machines with 1 and 4 cores, to the
  Workbench, without VBE and without a kernel.
  `tools/boot_check.sh --bios [--machine pc]` is the headless check.
- Input without USB: `tools/check_ps2.sh <build-dir>` boots with only the
  PS/2 keyboard and mouse and types through the QEMU monitor.

## Limits

- No UHCI or EHCI driver. A USB keyboard works only on xHCI, or through
  the BIOS's PS/2 emulation.
- No IDE-mode SATA: set the controller to AHCI. The log says so when it
  finds one in IDE mode.
- After boot, the Amiga volumes must be on an AHCI or NVMe disk, even when
  Hombre booted from a USB stick.

Next: [the kernel](Kernel#the-hand-off-from-the-loader) takes over from
the loader.
