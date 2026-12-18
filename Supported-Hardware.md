# Supported hardware

Amiga programs need nothing special from the PC: their 68000 code is
translated to plain x86-64 code. Hombre itself needs a 64-bit x86
processor and a handful of common devices.

In short: an x86-64 processor with up to 32 cores, UEFI or a legacy BIOS,
a framebuffer from the firmware, a USB (xHCI) or PS/2 keyboard and mouse,
disks on SATA, IDE, NVMe, virtio or USB, and Intel HD Audio for sound.
Wired [networking](Networking) works on virtio-net and has a driver for
the Broadcom BCM5787M. [WiFi](Networking#wifi) has drivers for the Intel
4965AGN (2.4 GHz) and the Intel Wi-Fi 6 AX200 (8086:2723, 2.4 and 5 GHz).
**The AX200 driver has not yet been tried on a real card.**

## Where it runs

QEMU with KVM is the supported way to run Hombre, and `make run` sets it
up ([Getting started](Getting-Started)). On real PCs Hombre is at an early stage: it boots from a USB stick
on a laptop, where Toki and the Arte demo run. A PC with the devices
above has what it needs to start, and its SATA, IDE and NVMe disks can hold the
Amiga partitions Hombre mounts and boots from. See
[Installation](Installation).

Some parts have so far run only in QEMU, not on a real PC:

- the AX200 WiFi driver;
- what PCs with Intel chipsets from Skylake and Kaby Lake on need: a clock
  measured without the old timer chip, and their sound controller's clock
  gating;
- [memory above 2 GB](High-Memory), a PC's memory above 4 GB included.

## Processor and firmware

- Every core the firmware's ACPI tables mark enabled is started, up to 32.
  Cores cannot be added while Hombre runs.
- **UEFI:** the firmware starts Hombre's loader from an EFI system
  partition. Secure Boot is not supported: the loader is not signed.
- **Legacy BIOS:** Hombre's own two-stage loader starts the same kernel
  from an MBR disk. It needs VESA VBE 2.0 or later.
- The kernel's clock is the processor's time stamp counter. Its rate is
  measured against the PIT, the HPET or the ACPI PM timer, or taken from
  CPUID, so a chipset that has switched the PIT off, as Intel ones from
  Skylake on may, still gives a clock.

## Memory

- Amiga programs get 64 MB of chip memory ("graphics mem" on the
  Workbench) and, as fast memory ("other mem"), all of the PC's memory
  the kernel does not need, up to 1914 MB, with 32-bit
  addresses as on a 68020 or later Amiga. All 64 MB of chip memory can be
  used: the 6 MB of addresses that belong to the
  [Amiga hardware](Amiga-Hardware-Address-Map#where-the-hardware-lives)
  lie inside it, and chip memory ends that much further up.
- The kernel keeps about 100 MB. With 1 GB in the PC programs get about
  800 MB of fast memory, with 2 GB about 1.8 GB, with 3 GB or more
  1914 MB. Memory beyond that holds the Ram Disk, larger disk caches and
  [private memory](Private-Memory) for programs that ask, see
  [Memory above 2 GB](High-Memory).
- The Workbench title bar shows both figures in KB, MB or GB with three
  decimals, cut and not rounded, as in `1.541 GB other mem`. "other mem"
  is the free fast memory plus the free memory above 2 GB, so it can read
  several GB. With NoFastMem running it reads `0.000 KB`.
  [`Avail`](HombreShell#avail) gives the figures in bytes.
- 16 and 24-bit screens live in fast memory. A mode whose screen would
  take more than a quarter of it is not offered.
- 68000 programs that keep flags in the top byte of a pointer do not run,
  as on an A1200 or A4000.

## Display

- Hombre draws into the framebuffer the firmware sets up, in 32-bit RGBX
  or BGRX pixels, at the firmware's resolution: 1280x800 in QEMU, the
  monitor's own on most PCs.
- Every Amiga screen mode fills the largest 16:10 area of the framebuffer,
  centred. HOMBRE modes have square pixels: the mode of the framebuffer's
  size is drawn pixel for pixel, others are scaled with their shape kept
  and black bars beside them.
- On the Bochs VGA adapter of QEMU and VirtualBox, a HOMBRE screen
  switches the display to its own size, so QEMU's window follows
  ScreenMode.
- On a GeForce 8600M GT (PCI 10de:0407, chip G84), as in the Zepto Znote
  6324W laptop, Hombre drives the display engine and the 2D engine itself.
  **This driver is written from public descriptions of the hardware and
  tested against stand-ins, not yet on the real chip.** See
  [Display and graphics drivers](Kernel-Display#graphics-drivers).
- No other graphics card is driven: the resolution stays as the firmware
  set it, and the processor does all drawing.

## Keyboard and mouse

- USB keyboards and mice on an xHCI (USB 3) controller, through the HID
  boot protocol that practically every keyboard and mouse supports. The
  wheel works. Every keyboard and mouse found is used, a receiver that is
  both included, and one plugged in after boot or pulled out and put back
  is taken on.
- PS/2 keyboards and mice work through the 8042 controller. On a PC with
  legacy USB support, the BIOS shows USB keyboards and mice as PS/2.
- Keyboards and mice behind a USB 2 hub on an xHCI controller are found,
  at boot and when plugged in later, with up to eight hubs on a
  controller.
- There is no keyboard driver for the older USB controllers (UHCI, OHCI,
  EHCI). On a PC without xHCI use a PS/2 keyboard. A USB keyboard that the
  BIOS emulates as PS/2 may stop working once Hombre takes an EHCI
  controller over from the BIOS.
- Without a keyboard Hombre cannot take input. On a PC with an xHCI
  controller the shell waits for one to be plugged in. Otherwise Hombre
  says so on the screen and the boot ends.
- The keyboard layout is Swedish.

## Disks

- **Hard disks**, up to eight: SATA disks on an AHCI controller, ATA
  disks on an IDE controller or a SATA one in IDE mode, NVMe drives and
  virtio block devices. ATAPI drives and port multipliers are skipped. An
  Intel SATA controller left in RAID mode is not driven: the log says so
  and asks for AHCI mode in the firmware setup.
- 512 and 4096 byte sectors both work. Amiga software always sees 512
  byte blocks.
- **Amiga partitions** are found as an Amiga, or a PC with AROS or
  Amithlon, finds them: an RDB or a bare DOS volume at the start of the
  whole disk, an RDB inside an MBR partition of type 0x30 or 0x76, or an
  RDB inside a GPT partition.
- **A disk or partition without an Amiga RDB is never written.** HDToolBox
  sees only the Amiga partitions of a disk with a PC partition table; a
  blank disk can be partitioned.
- **Floppies** are ADF, ADZ and DMS images: from the boot medium, from a hard
  disk partition or USB stick through the
  [system monitor](System-Monitor-Disks), or as virtio block
  devices in QEMU. Writes to an ADF are
  [saved](System-Monitor-Disks#writing-to-floppies) where that is safe.
  Real floppy drives are not supported.
- **LHA and LZX archives** on the boot medium, a hard disk partition or a
  USB stick mount as [archive volumes](Archive-Volumes). The disk or stick
  stays connected while one of its archives is mounted.

### USB storage

- USB sticks (Bulk-Only Transport, SCSI) work on xHCI (USB 3) and EHCI
  (USB 2.0) controllers, read and write.
- A stick that holds an Amiga RDB at boot is a hard disk like any other.
- Every FAT16 or FAT32 stick, present at boot or plugged in later, can be
  browsed from the system monitor as `USB0:` and on. Browsing writes
  nothing; only a floppy image in a drive
  [is saved](System-Monitor-Disks#writing-to-floppies) back into its file.
  A stick plugged in after boot is not mounted as an Amiga volume.
- Not supported: sticks behind a hub on an EHCI controller, sticks on UHCI
  or OHCI ports, and exFAT.
- A stick that does not answer costs up to a few seconds at boot before it
  is skipped.

## Sound

- Intel High Definition Audio controllers, as on most PCs since 2004.
  Hombre plays a 48 kHz 16-bit stereo stream through the first codec with
  an audio function group, from its speaker or line out pin and its
  headphone pin. Where the headphone jack reports a plug, the speakers go
  quiet while headphones are in.
- Codecs with unusual routing may stay silent.
- Older sound cards (AC97, Sound Blaster) are not supported.

## The QEMU machine

`make run` starts a `q35` machine with `-cpu host,-pdpe1gb`, four cores
(`SMP=<n>` sets another number), 1 GiB of memory and OVMF firmware. Disks
are `virtio-blk-pci`, or SATA, IDE or NVMe for hard disks
([Getting started](Getting-Started#hard-disk-images)). Input is a
`qemu-xhci` controller with `usb-kbd` and `usb-mouse`, sound an
`ich9-intel-hda` controller, and the network a `virtio-net-pci` card on
QEMU's user-mode network.

The display is 640x512 by default, so a PAL screen shows at exactly its own
size, one screen pixel to one host pixel, and an NTSC screen (640x400) gets
bars above and below. To enlarge it, zoom the QEMU window with its viewer: in
the GTK window choose View > Zoom In, or press Ctrl+Alt++ (Ctrl+Alt+- zooms
out and Ctrl+Alt+0 is Best Fit), or tick View > Zoom To Fit and drag the
window to any size. `make run RES=1280x1024` instead gives a window twice that
size, where a PAL pixel is two by two host pixels; `RES=<width>x<height>`
sets any other size.

Sound goes to PulseAudio or PipeWire. `make run AUDIODEV=alsa` (or `sdl`,
or `none` for silence) picks another QEMU backend. `-pdpe1gb` hides 1 GiB
pages from the guest: with them exposed, KVM fails with an internal error
on some hosts.
