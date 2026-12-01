# Supported hardware

Hombre is an operating system for 64-bit x86 PCs. Today it runs in QEMU
with KVM; booting on real PCs is a goal. This page lists the hardware
Hombre drives, what it needs from the machine, and what it does not
support yet.

## At a glance

| Area | Supported | Notes |
|---|---|---|
| Processor | x86-64 (64-bit Intel or AMD), up to 32 cores | Local APIC timer, x2APIC when present. The TSC is the clock. |
| Firmware | UEFI | Hombre boots through its own UEFI loader. No BIOS boot. |
| Memory | 1 GB in QEMU | Amiga programs get 64 MB chip and up to 512 MB fast memory. The kernel keeps the rest, at least 64 MB, for its task stacks, translated code and disk buffers. 16 and 24-bit screens live in fast memory; a mode whose screen would take more than a quarter of it is not offered. |
| Display | UEFI framebuffer (GOP) | 32-bit RGBX or BGRX, in the resolution the firmware set up. |
| Keyboard | USB keyboard on an xHCI controller | Boot-protocol HID. |
| Mouse | USB mouse on an xHCI controller | Boot-protocol HID, with wheel. |
| Floppies | virtio block devices | One per floppy drive, DF0: to DF3:. |
| Hard disks | virtio, SATA through AHCI, NVMe | 512 or 4096 byte sectors. Amiga partitions on the whole disk, in an MBR or in a GPT. |
| Real-time clock | PC CMOS clock | Time and date at boot. |
| Sound | Intel HD Audio | 48 kHz stereo output on the first codec's output pin. |
| Network | No | |

## Processor

- A 64-bit x86 processor. The kernel runs in long mode with 2 MiB pages.
- The local APIC of each core drives a 1000 Hz timer for multitasking. A
  core other than core 0 that has nothing to run halts and slows its timer to
  10 Hz; core 0 keeps 1000 Hz to poll the devices. Hombre uses x2APIC when
  the processor has it and the classic xAPIC otherwise.
- Every core the firmware's ACPI tables mark enabled is started, up to 32.
  Without x2APIC, cores with an APIC number above 254 are left out. Cores
  cannot be added while Hombre runs. See
  [Multiple cores](Multiple-Cores#which-cores-start).
- The time stamp counter (TSC) is Hombre's clock. It is measured against
  the PC's timer chip (PIT) at boot.
- Amiga programs need no special processor features: their 68000 code is
  translated to plain x86-64 code.

## Firmware and boot

- UEFI firmware. In QEMU that is OVMF.
- The boot image `build/hombre.img` is a GPT disk with an EFI system
  partition. The firmware starts Hombre's loader, which loads the kernel.
- Secure Boot is not supported: the loader is not signed.

## Memory

- Amiga programs get 64 MB of chip memory ("graphics mem" on the
  Workbench) and 512 MB of fast memory ("other mem"), with 32-bit
  addresses as on a 68020 or later Amiga.
- On a PC with less room, fast memory shrinks in 64 MB steps; 64 MB of
  chip memory and about 64 MB for the kernel are always needed. With
  512 MB in QEMU, programs get 320 MB of fast memory.
- 68000 programs that keep flags in the top byte of a pointer do not run,
  as on an A1200 or A4000.

## Display

- Hombre draws into the framebuffer UEFI sets up through the Graphics
  Output Protocol, in 32-bit RGBX or BGRX pixels.
- Hombre keeps the resolution the firmware set up: 1280x800 in QEMU, and
  on most PCs the monitor's own.
- On the Bochs VGA adapter of QEMU's standard display and VirtualBox, a
  HOMBRE screen switches the display to its own size, so QEMU's window
  follows ScreenMode; Amiga screens switch it back. A size the adapter's
  video memory cannot hold is scaled into the firmware's resolution.
- Every Amiga screen mode fills the largest 16:10 area of the framebuffer,
  centred.
- HOMBRE modes have square pixels: the mode of the framebuffer's size is
  drawn pixel for pixel, others are scaled to fit with their shape kept
  and black bars beside them. 16 and 24-bit screens are converted to the
  framebuffer's pixel format as they are drawn.
- No graphics card is driven directly, so there is no hardware
  acceleration and no mode switching after boot.

## Keyboard and mouse

- USB keyboard and USB mouse through an xHCI (USB 3) host controller.
- Both use the HID boot protocol, which practically every keyboard and
  mouse supports. The mouse wheel works.
- Devices must be plugged in directly: devices behind a USB hub are not
  supported yet.
- PS/2 keyboards and mice, and older USB controllers (UHCI, OHCI, EHCI),
  are not supported.
- Without a USB keyboard Hombre cannot take input. It says so on the
  screen and the boot ends.

## Disks

- Floppy images reach Hombre as virtio block devices (modern virtio PCI).
  `make run` attaches one per `DISK=`, `DISK1=`, `DISK2=` and `DISK3=`.
- Hombre reads ADF and DMS images in them, with OFS and FFS file systems,
  read-only.
- Hard disks reach Hombre in three ways, up to eight disks in all:
  - virtio block devices, as `make run` attaches `HDF=` to `HDF3=`;
  - SATA disks on an AHCI controller (PCI class 01, subclass 06). Every
    port with an ATA disk is used; ATAPI drives and port multipliers are
    skipped. A disk needs 48-bit addressing;
  - NVMe drives (PCI class 01, subclass 08), every active namespace.
- Both 512 and 4096 byte sectors work. Hombre always shows the Amiga 512
  byte blocks and reads and writes the larger sectors whole.
- Amiga partitions are found as an Amiga or a PC with AROS or Amithlon
  finds them: an RDB, or a bare DOS volume, at the start of the whole
  disk; an RDB inside an MBR partition of type 0x30 or 0x76; an RDB inside
  a GPT partition.
- A disk or partition without an Amiga RDB is never written. A disk with
  a PC partition table shows HDToolBox only its Amiga partitions; a blank
  disk can be partitioned.
- The drivers poll; no interrupts are used. They wait for the firmware to
  hand the SATA controller over, reset links that are down and time out
  disks that stop answering.
- USB storage and real floppy drives are not supported yet.

## Sound

- Intel High Definition Audio controllers (PCI class 04, subclass 03),
  as on most PCs since 2004, and QEMU's `ich9-intel-hda`.
- Hombre drives the first codec it finds. It follows the codec's widgets
  from an output pin, preferring line out, then speaker, then headphones,
  to an audio converter, and plays a 48 kHz 16-bit stereo stream.
- audio.device mixes the four Amiga channels like Paula: channels 0 and
  3 on the left, 1 and 2 on the right.
- The controller is polled; no interrupts are used.
- Codecs with unusual routing may stay silent; this has been tried in
  QEMU only.
- Older sound cards (AC97, Sound Blaster) are not supported.

## Virtual machines

QEMU with KVM is the supported way to run Hombre:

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

`make run` sets all of this up. Its sound goes to PulseAudio or PipeWire;
`make run AUDIODEV=alsa` (or `sdl`, or `none` for silence) picks another
QEMU sound backend. `-pdpe1gb` hides 1 GiB pages from the
guest: with them exposed, KVM fails with an internal error on some hosts.

## Real machines

Booting on real x86-64 PCs is a goal, not tested yet. A PC with UEFI, a
USB keyboard and mouse on an xHCI controller and a GOP framebuffer has
what Hombre needs to start. Its SATA and NVMe disks can hold the Amiga
partitions Hombre mounts and boots from: an RDB written to the whole disk,
or into a GPT partition or an MBR partition of type 0x30 or 0x76. The
drivers have been tested in QEMU only so far.

## See also

- [Getting started](Getting-Started): building and booting in QEMU.
- [Compatibility and status](Compatibility-and-Status): what runs today.
