# Boot

Hombre boots on a UEFI PC from `build/hombre.img` (`make image`) and on a
legacy BIOS PC from `build/hombre-bios.img` (`make image-bios`). Both load
the same `KERNEL.ELF` and hand it the same BootInfo. A third image,
`build/hombre-stick.img` (`make image-stick`), boots either way: it is the
BIOS image with the UEFI loader added as `EFI/BOOT/BOOTX64.EFI`.
[Installation](Installation) tells how to put an image on a stick or a CD.

![UEFI and BIOS boot](images/boot-flow.svg)

## The two ways

- **UEFI.** The firmware is 64-bit UEFI with Secure Boot off. The image
  has a GPT and a FAT32 system partition. `EFI/BOOT/BOOTX64.EFI` starts
  and reads `KERNEL.ELF` from the same partition. The display comes from
  GOP. Input is USB on xHCI, or PS/2.
- **Legacy BIOS.** The firmware is a plain BIOS, or UEFI with CSM. The
  image has an MBR and one active FAT32 partition. Stage 1 in the MBR
  starts stage 2 in the partition's reserved sectors, which reads
  `KERNEL.ELF` from the partition's root. The display is VESA VBE 2.0 or
  later in a 32-bit linear mode, at the monitor's EDID size if offered.
  Input is PS/2, or USB through the BIOS's legacy USB emulation.

![The disk images](images/boot-disk-layout.svg)

## Firmware settings

- **UEFI:** Secure Boot off, the stick first in the boot order.
- **BIOS:** SATA mode AHCI where there is a choice (IDE works, more
  slowly; RAID does not), legacy USB support on, the stick first in the
  boot order.
- **Worked example, HP Compaq dc7900 / 7900 Elite** (BIOS only): F10 for
  the setup. Storage, Storage Options, SATA Emulation: AHCI. Advanced,
  Device Options (on some versions Security, USB Security): legacy USB
  support on. Storage, Boot Order: the USB device first, or F9 at power-on
  for the boot menu.

## Reading a boot that stops

Each stage writes a line on the screen and on the serial port COM1
(115200 8N1) before it starts, so the last line says how far the boot got.
The kernel's own lines follow, `ps2:` and `usb:` among them.

**On a PC without a serial port**, press Shift while the boot bar shows.
The kernel's log comes up on screen, with a report of the PCI devices,
memory, screen mode and sound codecs. The boot waits there for one more
key, so the screen can be photographed. A processor exception, a panic or
a halt shows the log by itself. With the [development link](Development-Link)
on, a paired PC can save the screen with `devlink.py shot` instead of a
photo, even after a failure.

**BIOS stage 1** prints letters on screen and COM1, `HEPFL` when all is
well: `H` when it starts, `E` when the disk extensions are there, `P` for
the active partition, `F` for its checked boot sector and `L` when stage 2
is loaded. A `!` and a letter mean it stopped:

- `!x`: the BIOS has no INT 13h extensions.
- `!p`: no active partition in the MBR.
- `!f`: the partition's boot sector is not valid, or has too few reserved
  sectors.
- `!r`: a disk read failed three times.
- `!m`: no stage 2 at reserved sector 32.
- `!s`: stage 2's length is 0 or too large.

**BIOS stage 2** logs `bios: <step>` before each step: checking the
processor, enabling the A20 line, reading the memory map, opening the boot
disk, reading KERNEL.ELF, loading the kernel, reading the boot files,
finding the ACPI tables, choosing a display mode, building the page
tables, starting the kernel. Where the
[development link](Development-Link) has saved a newer kernel as
`HOMBRE.KRN`, both loaders read that file first and fall back on
`KERNEL.ELF` when it is not valid. On a failure stage 2 prints
`bios: error: <why>`, then `bios: stopped while <step>`, in red.

**The UEFI loader** prints a line on screen and COM1, then stops.

**No keyboard.** On a PC with an xHCI controller the shell waits for a USB
keyboard to be plugged in. With no keyboard and no xHCI controller to plug
one into, Hombre says so on the screen and the boot ends. See
[Supported hardware](Supported-Hardware#keyboard-and-mouse).

### A black or wrong picture on a GeForce 8600M

On this card Hombre takes the screen over itself, when a program first
shows or at the sad disk when there is nothing to start. If the picture
goes black or wrong, boot the BIOS image and hold **Alt** while the loader
picks the display mode: Hombre then leaves the card in the firmware's
mode.

Hold **Ctrl** instead for a careful boot. The log shows the card's
registers before the driver changes anything and waits for a key. Then the
new mode must be confirmed with a key within 10 seconds, or the firmware's
mode comes back. When the driver gives up while taking the panel over, the
log comes up on screen with a register dump and the reason, and the boot
waits for a key. [Display and graphics drivers](Kernel-Display#graphics-drivers)
has the details.

## Try it in QEMU

- **UEFI:** `make run` boots in OVMF; `tools/boot_check.sh` is the
  headless check.
- **BIOS:** SeaBIOS is QEMU's default firmware. `make check-bios` boots
  `hombre-bios.img` on the q35 and pc machines with 1 and 4 cores, to the
  Workbench, without VBE and without a kernel.
  `tools/boot_check.sh --bios [--machine pc]` is the headless check.
- **Input without USB:** `tools/check_ps2.sh <build-dir>` boots with only
  the PS/2 keyboard and mouse and types through the QEMU monitor.

## Limits

- A USB keyboard or mouse works only on an xHCI controller, or through the
  BIOS's PS/2 emulation. There is no UHCI or OHCI driver, and the EHCI
  driver reads sticks only.
- IDE disks are driven by programmed I/O, without DMA.

Next: [the kernel](Kernel#the-hand-off-from-the-loader) takes over from
the loader.
