# Devices

No device in Hombre raises an interrupt. Every driver polls: it asks the
device whether it is done and gives up after a set time. Core 0's timer
tick does much of that polling, which is why the mouse pointer moves even
while a program holds `Forbid`. The tick comes every millisecond, or every
10 ms while [the whole machine idles](Scheduler#the-tick-of-core-0).

The display has a page of its own:
[Display and graphics drivers](Kernel-Display).

## What is driven

Core 0 looks after input, sound and floppy changes. A disk is read and
written by the core whose task asks. The PCI bus is scanned on all buses,
and each device found is logged as a `pci:` line.

- **virtio block devices:** floppies in device slots `0x10` to `0x13`,
  hard disks in slots `0x18` to `0x1F`. One request at a time, 64 KiB at
  most.
- **AHCI controllers:** SATA hard disks. The driver takes the controller
  over from the firmware and resets a link that is down.
- **IDE controllers:** ATA hard disks by programmed I/O, on real IDE
  controllers and SATA ones left in IDE mode.
- **NVMe controllers:** NVMe hard disks.
- **xHCI controllers,** up to four: USB keyboards and mice, USB mass
  storage sticks, and USB 2 hubs with the devices on their ports.
- **EHCI controllers,** up to four: high speed USB mass storage sticks in
  root ports. Full and low speed devices are left to the companion
  controller.
- **The i8042 controller:** a PS/2 keyboard and mouse.
- **Network cards** ([Networking](Networking)): virtio-net or the Broadcom
  BCM5787M by cable, and the Intel 4965AGN or Wi-Fi 6 AX200 for WiFi. The
  AX200 driver has not yet been tried on a real card.
- **The first HD Audio controller:** 48 kHz stereo sound, written about
  43 ms ahead of what plays. The stream stops after a second of silence
  and starts again with the next sound.
- **The rest:** the local APIC for the timer, the PC's timer chip and CMOS
  clock for measuring the clock and reading the date, and the serial port
  for the log.

[Supported hardware](Supported-Hardware) lists what this means for a PC.

## Waiting for a device

The virtio, AHCI, NVMe, xHCI and EHCI drivers wait for a transfer in two
steps:

1. They look again and again for up to 200 µs, or 500 µs for an AHCI
   command. A short transfer ends in that time, and waking from a halt
   would cost more.
2. Then the core halts between looks. Its timer wakes it after 20 µs at
   first, then twice as long each time, up to 1 ms.

Where interrupts are off, or no timer runs, they spin.

## Input

![From a key press to a program](images/kernel-input.svg)

- The xHCI driver brings up every USB keyboard and mouse it finds, in a
  root port or behind a USB 2 hub, and all of them feed the same queues.
  One plugged in later is brought up too.
- Typed characters use the Swedish layout.
- A key for a shell goes to the shell of the active window, or to the
  shell whose program opened that window.
- The last keyboard pulled out is logged as `usb: keyboard removed`, and
  the next one plugged in as `usb: keyboard ready`. Where no keyboard can
  come, with no PS/2 keyboard and no xHCI controller running, the boot
  shell shows the `usb:` line that says why and reads no more.
- USB sticks run on the same controllers, through a Bulk-Only Transport
  and SCSI layer (`kernel/usb_storage.cpp`). Ports are watched every
  100 ms, and a removed stick has its disk marked gone before the
  controller frees the device.

### PS/2

The i8042 driver (`kernel/ps2.cpp`) serves a PC with PS/2 ports, and USB
keyboards and mice that the BIOS emulates on them. It runs beside the USB
driver, and both feed the same queues.

- Every wait is bounded, so a PC with no 8042 logs `ps2: no controller`
  and the boot goes on.
- Core 0 polls the controller from its timer tick, 16 bytes at most: every
  8 ms while it is quiet, and on every tick for a second after a byte came in.
  Under a hypervisor each look at port `0x64` is a costly exit, and a key or
  the mouse waits about 10 ms at most.
- The keyboard sends scancode set 1, which becomes the USB report the rest
  of the system already knows. As on USB, a held key types once and the
  LEDs are not set.
- The mouse is asked for a wheel at start-up. A packet is 3 or 4 bytes; a
  first byte without bit 3 is skipped to find the sync again.
- The log shows each stage: `ps2: keyboard ok`, `ps2: mouse id 3`,
  `ps2: self-test failed (0x..)`, `ps2: no keyboard`, `ps2: no mouse`.

## Disks

- **Floppies.** The kernel reads a floppy whole into memory, 8 MiB at
  most, unpacks a DMS archive and mounts the volume from the copy. A disk
  without a volume stays in its drive, and dos reports it as
  [not a DOS disk](System-Monitor-Disks#disks-without-a-file-system). Once
  a second it reads seven sectors of each drive; if they changed, the disk
  was swapped, and the kernel reads the new one and tells dos. The four
  images are also units 0 to 3 of `trackdisk.device`, with 80 cylinders and
  two heads. Each unit counts the disks put in and taken out, which
  `TD_CHANGENUM` reports and the `ETD_` commands check. Drives turn a disk
  at the real speed or 6 times faster, as the
  [Hardware tab](System-Monitor#hardware) picks; head steps are instant.
- **Floppy writes.** dos, `trackdisk.device` and disk DMA change the image
  in memory, and each sector is saved to the image's file or drive: to the
  file first and to memory only once that took it, except for disk DMA,
  which is saved from memory at the next poll. Only the image's own data is
  overwritten; no FAT, directory entry or file header of the volume that
  holds the file changes. A partition file is checked again once it has been
  read, and one that changed meanwhile is not saved to; neither is a FAT
  file whose chain gives a sector twice. A drive's own device is compared
  again before the first write after each poll and flush, so a write never
  goes onto a disk the host swapped in.
- **Hard disks.** Up to eight: the virtio ones by their slot, then AHCI,
  IDE and NVMe ones in the places left. Each is a
  small record: how to read, write and flush a 512-byte sector, the size,
  and whether it is read-only. A disk with larger sectors is still seen in
  512-byte pieces.
- **The cache.** Each hard disk has a cache of 4096 sectors, or a much
  larger one on a PC with
  [memory above 2 GB](High-Memory#disk-caches). Reads fill it, and the sector unused longest makes room. A write goes to the disk
  at once, so the cache never holds anything the disk does not.
- **Partitions.** The kernel finds the Amiga partitions and mounts up to
  eight volumes. A partition keeps its own name, or gets `DH0` and on when
  the name is taken. Volumes with a directory cache mount read-only.
- **Units.** Each stretch of a disk that belongs to the Amiga becomes a
  unit of `scsi.device`, up to eight, through the same cache.
- **Log.** The serial log describes the disks and what was found on them
  in `hd<n>:` lines.

dos gives every volume and drive its AmigaDOS name, so `DF0:`,
`Workbench3.1:`, `SYS:`, `C:` and `RAM:` work in the shell, on the
Workbench and inside Amiga programs.

## The system monitor's place

The [system monitor](System-Monitor) runs inside core 0's timer interrupt,
on the timer's stack. That is why it opens over a program that never gives
up its core.

- It sees every keyboard and mouse report first. F12 never reaches the
  Amiga side.
- It reads the scheduler, the allocators and the drives, and changes
  nothing. With several cores it reads them while it can take the library
  lock, and never waits for it. When another core has held the lock for
  half a second, it reads only the tasks and their cores.
- It paints for at most 250 microseconds a tick, 16 rows at a time, and
  refreshes its numbers every 50 ms.
- What it cannot do from an interrupt, it asks a task to do: suspend,
  resume or end a task, run tasks on one core or all, list a drawer,
  insert or eject a disk.
- Reboot does not wait for a task: the interrupt restarts Hombre itself.
  It stops the other cores, the timer and every driver that moves
  data by itself, copies a fresh kernel over the old one from the image
  the loader kept, and starts it with a new boot record. The disks in the
  floppy drives travel with the record. If anything about that cannot be
  done safely, or Shift+`Y` was pressed, it resets the PC instead.

Next: [Display and graphics drivers](Kernel-Display).
