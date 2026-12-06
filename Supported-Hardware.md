# Supported hardware

Amiga programs need nothing special from the PC: their 68000 code is
translated to plain x86-64 code. Hombre itself needs a 64-bit x86 processor
and a handful of common devices. Today it runs in QEMU with KVM; booting on
real PCs is a goal.

## At a glance

| Area | Supported |
|---|---|
| Processor | x86-64 (64-bit Intel or AMD), up to 32 cores |
| Firmware | UEFI, or a legacy BIOS (separate image) |
| Memory | 64 MB chip and up to 512 MB fast memory for Amiga programs |
| Display | UEFI framebuffer (GOP) or VESA VBE linear framebuffer, 32-bit RGBX or BGRX |
| Keyboard and mouse | USB on an xHCI controller, or PS/2 |
| Floppies | virtio block devices, one per drive, DF0: to DF3: |
| Hard disks | virtio, SATA through AHCI, NVMe |
| Real-time clock | PC CMOS clock |
| Sound | Intel HD Audio |
| Network | No |

## Processor

- Every core the firmware's ACPI tables mark enabled is started, up to 32.
  Without x2APIC, cores with an APIC number above 254 are left out. Cores
  cannot be added while Hombre runs.
- Each core's local APIC drives its timer, through x2APIC when the
  processor has it and the classic xAPIC otherwise.
- The time stamp counter (TSC) is Hombre's clock.

[Processor and tasks](Kernel-Processor) has the details.

## Firmware and boot

- **UEFI**, OVMF in QEMU: `build/hombre.img` is a GPT disk with an EFI
  system partition, from which the firmware starts Hombre's loader. Secure
  Boot is not supported: the loader is not signed.
- **Legacy BIOS**, SeaBIOS in QEMU: `build/hombre-bios.img`
  (`make image-bios`) is an MBR disk with one active FAT32 partition.
  Hombre's own two-stage loader starts the same kernel. See [Boot](Boot).

## Memory

- Amiga programs get 64 MB of chip memory ("graphics mem" on the
  Workbench) and 512 MB of fast memory ("other mem"), with 32-bit
  addresses as on a 68020 or later Amiga. The 6 MB from `$A00000` to
  `$FFFFFF` belong to the [Amiga hardware](Amiga-Hardware-Address-Map), so
  58 MB of the chip memory can be used.
- The kernel keeps the rest, at least 64 MB, for task stacks, translated
  code and disk buffers. On a PC with less room, fast memory shrinks in
  64 MB steps: with 512 MB in QEMU, programs get 320 MB of fast memory.
- 16 and 24-bit screens live in fast memory. A mode whose screen would take
  more than a quarter of it is not offered.
- 68000 programs that keep flags in the top byte of a pointer do not run,
  as on an A1200 or A4000.

## Display

- Hombre draws into the framebuffer that UEFI sets up through the Graphics
  Output Protocol, or the BIOS loader through VESA VBE 2.0 or later, in
  32-bit RGBX or BGRX pixels, at the resolution set up there: 1280x800 in
  QEMU, the monitor's own on most PCs.
- Every Amiga screen mode fills the largest 16:10 area of the framebuffer,
  centred.
- HOMBRE modes have square pixels: the mode of the framebuffer's size is
  drawn pixel for pixel, others are scaled with their shape kept and black
  bars beside them.
- On the Bochs VGA adapter of QEMU's standard display and VirtualBox, a
  HOMBRE screen switches the display to its own size, so QEMU's window
  follows ScreenMode; Amiga screens switch it back. A size the adapter's
  video memory cannot hold is scaled into the firmware's resolution.
- On a GeForce 8600M GT (PCI 10de:0407, chip G84), as in the Zepto Znote
  6324W laptop, Hombre drives the display engine and the 2D engine
  itself. This is **not tested on the real chip yet**: it is written from
  public descriptions of the hardware and tested only against stand-ins.
  See [Devices](Kernel-Devices#graphics-drivers).
- No other graphics card is driven. Without the Bochs adapter or a G84
  the resolution stays as the firmware set it, and the processor does all
  drawing.

## Keyboard and mouse

- USB keyboard and mouse through an xHCI (USB 3) host controller, using
  the HID boot protocol that practically every keyboard and mouse
  supports. The mouse wheel works.
- Devices must be plugged in directly: those behind a USB hub are not
  supported yet.
- PS/2 keyboards and mice work through the 8042 controller. On a PC with
  legacy USB support, the BIOS shows USB keyboards and mice as PS/2.
- Keyboards and mice need an xHCI controller. The older UHCI, OHCI and EHCI
  controllers carry USB sticks only, so on a PC without xHCI use the PS/2
  keyboard. A USB keyboard that the BIOS emulates as PS/2 may stop working
  once Hombre takes an EHCI controller over from the BIOS.
- Without a USB or PS/2 keyboard Hombre cannot take input. It says so on
  the screen and the boot ends.

## Disks

- Floppy images reach Hombre as virtio block devices (modern virtio PCI),
  one per drive. ADF and DMS images with OFS and FFS file systems are
  read, read-only.
- Hard disks come three ways, up to eight in all:
  - virtio block devices;
  - SATA disks on an AHCI controller (PCI class 01, subclass 06). Every
    port with an ATA disk is used; ATAPI drives and port multipliers are
    skipped. A disk needs 48-bit addressing;
  - NVMe drives (PCI class 01, subclass 08), every active namespace.
- 512 and 4096 byte sectors both work. Amiga software always sees 512
  byte blocks, and larger sectors are read and written whole.
- Amiga partitions are found as an Amiga, or a PC with AROS or Amithlon,
  finds them: an RDB or a bare DOS volume at the start of the whole disk,
  an RDB inside an MBR partition of type 0x30 or 0x76, or an RDB inside a
  GPT partition.
- A disk or partition without an Amiga RDB is never written. HDToolBox
  sees only the Amiga partitions of a disk with a PC partition table; a
  blank disk can be partitioned.
- Real floppy drives are not supported yet.

### USB storage

- USB mass storage sticks (Bulk-Only Transport, SCSI) work on xHCI (USB 3)
  and on EHCI (USB 2.0) controllers, read and write, with 512 and 4096 byte
  blocks. A stick holding an Amiga RDB at boot is used as a hard disk. Every
  FAT16 or FAT32 stick, present at boot or plugged in later, is browsable
  from the monitor as `USB0:` and on (read-only), see
  [System Monitor](System-Monitor#usb-sticks).
- EHCI takes the controller over from the BIOS, hands full and low speed
  devices to the companion controller and drives only high speed devices
  in root ports. Sticks behind a hub, on UHCI or OHCI ports, and exFAT
  sticks are not supported. Sticks plugged in after boot are offered to
  the monitor only: they are not mounted as Amiga volumes.
- A stick that does not answer costs up to a few seconds at boot before it
  is skipped. On real hardware these drivers have not been tried yet.

## Sound

- Intel High Definition Audio controllers (PCI class 04, subclass 03), as
  on most PCs since 2004, and QEMU's `ich9-intel-hda`.
- Hombre drives the first codec with an audio function group. It follows
  the codec's widgets from the speaker (or line out) pin and the headphone
  pin to audio converters, and plays a 48 kHz 16-bit stereo stream.
- Where the headphone jack reports a plug, the speakers go quiet while
  headphones are in.
- audio.device mixes the four Amiga channels like Paula: 0 and 3 on the
  left, 1 and 2 on the right.
- Codecs with unusual routing may stay silent; this has been tried in QEMU
  only.
- Older sound cards (AC97, Sound Blaster) are not supported.

## Virtual machines

QEMU with KVM is the supported way to run Hombre, and `make run` sets it
up:

| QEMU setting | Value |
|---|---|
| Machine | `q35` |
| Processor | `-cpu host,-pdpe1gb` |
| Cores | `-smp 4`; `make run SMP=<n>` sets another number |
| Memory | `-m 1G` |
| Firmware | OVMF |
| Disks | `virtio-blk-pci` for floppies; for hard disks `virtio-blk-pci`, the q35 SATA controller or `nvme` |
| USB | `qemu-xhci` with `usb-kbd` and `usb-mouse` |
| Sound | `ich9-intel-hda` with `hda-output`, through `-audiodev` |

Sound goes to PulseAudio or PipeWire; `make run AUDIODEV=alsa` (or `sdl`,
or `none` for silence) picks another QEMU backend. `-pdpe1gb` hides 1 GiB
pages from the guest: with them exposed, KVM fails with an internal error
on some hosts.

## Real machines

Booting on real x86-64 PCs is a goal, not tested yet. A PC with UEFI and a
GOP framebuffer, or a legacy BIOS with VBE, and a USB keyboard and mouse on
xHCI or PS/2 has what Hombre needs to start. Its SATA and NVMe disks can
hold the Amiga partitions Hombre mounts and boots from.

## Next

[Boot](Boot) shows how to put Hombre on a USB stick and what to do when a
boot fails.
