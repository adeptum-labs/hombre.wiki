# Supported hardware

Hombre is an operating system for 64-bit x86 PCs. Today it runs in QEMU
with KVM; booting on real PCs is a goal. This page lists the hardware
Hombre drives, what it needs from the machine, and what it does not
support yet.

## At a glance

| Area | Supported | Notes |
|---|---|---|
| Processor | x86-64 (64-bit Intel or AMD) | Local APIC timer, x2APIC when present. The TSC is the clock. |
| Firmware | UEFI | Hombre boots through its own UEFI loader. No BIOS boot. |
| Memory | 1 GB in QEMU | Amiga programs get 64 MB chip and up to 512 MB fast memory. |
| Display | UEFI framebuffer (GOP) | 32-bit RGBX or BGRX, any resolution. |
| Keyboard | USB keyboard on an xHCI controller | Boot-protocol HID. |
| Mouse | USB mouse on an xHCI controller | Boot-protocol HID, with wheel. |
| Disks | virtio block devices | One per floppy drive, DF0: to DF3:. |
| Real-time clock | PC CMOS clock | Time and date at boot. |
| Sound | Intel HD Audio | 48 kHz stereo output on the first codec's output pin. |
| Network | No | |

## Processor

- A 64-bit x86 processor. The kernel runs in long mode with 2 MiB pages.
- The local APIC drives a 1000 Hz timer for multitasking. Hombre uses
  x2APIC when the processor has it and the classic xAPIC otherwise.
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
- Any resolution works. Every Amiga screen mode fills the largest 16:10
  area of the framebuffer, centred; on a 1280x800 framebuffer the 640x400
  Workbench is drawn at exactly twice its size.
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
- SATA, NVMe, USB storage and real floppy drives are not supported yet.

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
| Memory | `-m 1G` |
| Firmware | OVMF |
| Disks | `virtio-blk-pci` |
| USB | `qemu-xhci` with `usb-kbd` and `usb-mouse` |
| Sound | `ich9-intel-hda` with `hda-output`, through `-audiodev` |

`make run` sets all of this up. Its sound goes to PulseAudio or PipeWire;
`make run AUDIODEV=alsa` (or `sdl`, or `none` for silence) picks another
QEMU sound backend. `-pdpe1gb` hides 1 GiB pages from the
guest: with them exposed, KVM fails with an internal error on some hosts.

## Real machines

Booting on real x86-64 PCs is a goal, not tested yet. A PC with UEFI, a
USB keyboard and mouse on an xHCI controller and a GOP framebuffer has
what Hombre needs to start, but its disks are not reachable yet: Hombre
has no drivers for SATA, NVMe or USB storage.

## See also

- [Getting started](Getting-Started): building and booting in QEMU.
- [Compatibility and status](Compatibility-and-Status): what runs today.
