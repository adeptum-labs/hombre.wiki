# Boot

Hombre starts on a UEFI PC and on a legacy BIOS PC from the same disk image.

![UEFI and BIOS boot](images/boot-flow.svg)

![The disk image](images/boot-disk-layout.svg)

## The two ways

| | UEFI | Legacy BIOS |
|---|---|---|
| Firmware | UEFI 64-bit, Secure Boot off | BIOS with CSM or a plain BIOS |
| What starts | `EFI/BOOT/BOOTX64.EFI` on the ESP | Stage 1 in the MBR, then stage 2 in the EF02 partition |
| Kernel | `KERNEL.ELF` on the ESP | The same file |
| Input | USB on xHCI, or PS/2 | PS/2, or USB through the BIOS's legacy USB emulation |

## Write the image to a USB stick

```
sudo dd if=build/hombre.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Check the device name with `lsblk` first. `dd` overwrites the disk it is
given without asking.

## Firmware settings

- **UEFI:** Secure Boot off, the stick first in the boot order.
- **BIOS:** SATA mode AHCI (not IDE or RAID), legacy USB support on, the
  stick first in the boot order. Hombre sees only AHCI and NVMe disks.
- **Worked example, HP Compaq dc7900 / 7900 Elite:** F10 for the setup.
  Storage, SATA emulation: AHCI. Advanced, Device Options: legacy USB
  support on. F9 for the boot menu.

## What the log shows

Each stage writes a line on the screen and on COM1 (115200 8N1) before it
starts, so the last line says how far the boot got. The kernel's own lines
follow, `ps2:` and `usb:` among them.

## When a stage fails

| Where | What is shown |
|---|---|
| Stage 1 | One letter per step, an error letter at the end. TODO: list the letters. |
| Stage 2 | A message on screen and COM1. TODO: list the messages. |
| Loader (UEFI) | A line on screen and COM1, then it stops. |

## Try it in QEMU

- UEFI: `make run` boots in OVMF. `tools/boot_check.sh` is the headless check.
- BIOS: SeaBIOS is QEMU's default firmware: boot the image without the
  `pflash` drives. TODO: name the make target and the check switch.
- Input without USB: `tools/check_ps2.sh <build-dir>` boots with only the
  PS/2 keyboard and mouse and types through the QEMU monitor.

## Limits

- No UHCI or EHCI driver. A USB keyboard works only on xHCI, or through
  the BIOS's PS/2 emulation.
- No IDE-mode SATA: set the controller to AHCI.
- After boot, the Amiga volumes must be on an AHCI or NVMe disk, even
  when Hombre booted from a USB stick.

See also [Supported hardware](Supported-Hardware) and [Devices](Kernel-Devices).
