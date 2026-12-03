# Devices

What [the kernel](Kernel) drives, how it shows the screen, reads input and
disks, and where the system monitor runs.

## What is driven

Every driver polls. It asks the device whether it is done and gives up
after a set time. Input, sound and floppy changes are looked after by core 0.
A disk is read and written by the core whose task asks.

| Device | How the kernel finds it | What it is used for |
|---|---|---|
| PCI bus | Configuration ports, all buses | Finding the devices below. Each one is logged as a `pci:` line. |
| virtio block device | Vendor `1AF4` | Floppies in device slots `0x10` to `0x13`, hard disks in slots `0x18` to `0x1F`. One request at a time, 64 KiB at most. |
| AHCI controller | PCI class | SATA hard disks. The driver takes the controller over from the firmware and resets a link that is down. |
| NVMe controller | PCI class | NVMe hard disks. |
| xHCI controller | PCI class, up to four | One USB keyboard and one USB mouse. |
| i8042 controller | Fixed ports `0x60` and `0x64` | A PS/2 keyboard and mouse. |
| HD Audio controller | PCI class, the first one | 48 kHz stereo sound, written about 43 ms ahead of what plays. |
| Bochs display adapter | Device `1234:1111` | Changing the resolution while Hombre runs. |
| Framebuffer | `BootInfo` | The screen. |
| Local APIC | The processor | The timer. |
| Timer chip, CMOS clock | Fixed ports | Measuring the clock, reading the date. |
| Serial port | Fixed port | The log. |

[Supported hardware](Supported-Hardware) lists what this means for a PC.

## Display

The kernel draws into one linear framebuffer of 32-bit pixels. Every
drawing call is clipped to it. Three things draw, one after the other:

1. **The splash.** The picture is part of the kernel file. The progress
   bar fills as the boot steps pass.
2. **The Amiga screen.** Intuition tells the kernel which rectangle of the
   front screen changed. The kernel turns the screen's bitplanes into
   pixels, scales them into the largest 16:10 area of the framebuffer and
   draws the mouse pointer on top. While a program has the display, the
   [copper's lines](Amiga-Hardware-Copper) are drawn instead.
3. **The system monitor.** While it is open the Amiga screen is covered
   and draws nothing.

A program may write straight into the front screen's planes. The kernel
keeps a copy of the planes as drawn, and each tick of the boot processor
compares about 4 KiB with it and draws up to eight rows that differ. This
covers screens of bitplanes whose shown planes fit 256 KiB.

A screen larger than 4096 pixels on a side is not drawn. On the Bochs
display adapter the kernel can change the resolution, which ScreenMode uses.

### The mouse pointer

The pointer works like a sprite laid over the screen. The kernel keeps a
copy in memory of the picture as drawn without the pointer. To move the
pointer it puts back the old rectangle from that copy and draws the new one.
Only those two small rectangles are written to video memory, and nothing is
read back from it. Each screen update writes the copy as well, so the copy
always shows what is on the screen.

Mouse reports reach the screen in two ways:

- **The timer.** On every 1 ms timer tick, the boot processor moves the new
  reports into a queue and moves the visible pointer, if nobody else is
  drawing. The pointer follows the mouse even while a task holds `Forbid`
  or never yields.
- **The poll.** Intuition hears of moves, buttons and the wheel only through
  the tasks' regular poll. It takes every queued report once and in order.

All drawing holds one lock. The timer only tries it. If the lock is taken,
or the system monitor covers the screen, the timer tries again on the next
tick. While an input handler is installed, the pointer waits for the poll,
because the handler may change or swallow the moves.

### Write-combining

When the processor has a page attribute table (PAT), the firmware's
framebuffer is mapped write-combining. The processor collects the writes and
sends them in bursts instead of one at a time. This is done only where the
framebuffer's 2 MiB pages hold nothing else. Otherwise the mapping stays
as it was, and the boot log gives the reason after
`framebuffer: write-combining off`.

## Input

![From a key press to a program](images/kernel-input.svg)

- The xHCI driver brings up the first USB keyboard it finds and, with it,
  the first mouse. Devices behind a hub are not found.
- Typed characters use the Swedish layout.
- A key for a shell goes to the shell of the active window, or to the shell
  whose program opened that window.
- A lost keyboard is logged as `usb: keyboard lost`. The boot shell shows
  the line and the kernel halts.

### PS/2

The i8042 driver (`kernel/ps2.cpp`) serves a PC with PS/2 ports, and USB
keyboards and mice that the BIOS emulates on them. It runs beside the USB
driver: with both, both feed the same queues.

- Start-up: flush the output buffer, ports off, configuration byte with
  the interrupts off and the translation on, self-test, port tests, ports
  on. The keyboard is reset and enabled. The mouse is reset, given its
  defaults and asked for a wheel (sample rates 200, 100 and 80, then its
  id: 3 means a wheel and 4-byte packets), then enabled.
- Every wait is bounded, so a PC with no 8042 logs `ps2: no controller`
  and the boot goes on.
- Core 0 polls the controller on its 1 kHz tick, 16 bytes at most, no
  interrupts. A report the queue has no room for waits for the next tick.
- The keyboard sends scancode set 1, which becomes the USB report the
  rest of the system already knows. The key repeat is not the keyboard's:
  a held key types once, as on USB. The LEDs are not set, as on USB.
- A mouse packet is 3 or 4 bytes. A first byte without bit 3 is skipped to
  find the sync again. A packet that moves more than a signed byte holds
  comes out as several reports.
- The log shows each stage: `ps2: keyboard ok`, `ps2: mouse id 3`,
  `ps2: self-test failed (0x..)`, `ps2: no keyboard`, `ps2: no mouse`.

## Disks

- **Floppies.** The kernel reads a floppy whole into memory, 8 MiB at
  most, unpacks a DMS archive and mounts the volume from the copy. Once a
  second it reads five sectors of each drive. If they have changed, the
  disk was swapped, and the kernel reads the new one and tells dos.
- **Hard disks.** Up to eight, of which four may be virtio. Each is a
  small record: how to read, write and flush a 512-byte sector, the size,
  and whether it is read-only. A disk with larger sectors is still seen in
  512-byte pieces.
- **The cache.** Each hard disk has a cache of 4096 sectors. Reads fill
  it, and the sector unused for longest makes room. A write goes to the
  disk at once, so the cache never holds anything the disk does not.
- **Partitions.** The kernel finds the Amiga partitions and mounts up to
  eight volumes. A partition keeps its own name, or gets `DH0` and on when
  the name is taken. Volumes with a directory cache mount read-only.
- **Units.** Each stretch of a disk that belongs to the Amiga becomes a
  unit of `scsi.device`, up to eight, through the same cache.
- **Floppies.** The four floppy images are units 0 to 3 of
  `trackdisk.device`, read-only, with the geometry of an 880 KB disk.
- **Log.** The serial log describes the disks and what was found on them in
  `hd<n>:` lines.

[How it works](How-It-Works#disks-and-volumes) describes what dos does
with the volumes.

## The system monitor's place

The [system monitor](System-Monitor) runs inside core 0's timer interrupt,
on the timer's stack. That is why it opens over a program that never gives up
its core.

- It sees every keyboard and mouse report first. F12 never reaches the
  Amiga side.
- It reads the scheduler, the allocators and the drives, and changes
  nothing. With several cores it reads them while it can take the library
  lock, or while core 0 holds it, and never waits for it. When another core
  has held the lock for half a second, it reads only the tasks and their
  cores.
- It paints for at most 250 microseconds a tick, 16 rows at a time, and
  refreshes its numbers every 50 ms.
- What it cannot do from an interrupt, it asks for: suspend, resume or end
  a task, run tasks on one core or all, list a drawer, insert or eject a
  disk. A task carries the request out and publishes the answer.
- Reboot does not wait for a task. It resets the PC from the interrupt.

## See also

- [Supported hardware](Supported-Hardware) for the devices in user terms.
- [System monitor](System-Monitor) for what the kernel shows about itself.
