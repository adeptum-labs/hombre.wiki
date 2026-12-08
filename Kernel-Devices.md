# Devices

No device in Hombre raises an interrupt. Every driver polls: it asks the
device whether it is done and gives up after a set time. Core 0's timer
tick does much of that polling, which is why the mouse pointer moves even
while a program holds `Forbid`. The tick comes every millisecond, or every
10 ms while [the whole machine idles](Scheduler#the-tick-of-core-0). This
page covers what
[the kernel](Kernel) drives, how it shows the screen, reads input and
disks, and where the system monitor runs.

## What is driven

Core 0 looks after input, sound and floppy changes. A disk is read and
written by the core whose task asks.

| Device | How the kernel finds it | What it is used for |
|---|---|---|
| PCI bus | Configuration ports, all buses | Finding the devices below. Each one is logged as a `pci:` line. |
| virtio block device | Vendor `1AF4` | Floppies in device slots `0x10` to `0x13`, hard disks in slots `0x18` to `0x1F`. One request at a time, 64 KiB at most. |
| AHCI controller | PCI class | SATA hard disks. The driver takes the controller over from the firmware and resets a link that is down. |
| NVMe controller | PCI class | NVMe hard disks. |
| xHCI controller | PCI class, up to four | One USB keyboard and one USB mouse, and USB mass storage sticks. |
| EHCI controller | PCI class, up to four | High speed USB mass storage sticks in root ports. Full and low speed devices are left to the companion controller. |
| i8042 controller | Fixed ports `0x60` and `0x64` | A PS/2 keyboard and mouse. |
| HD Audio controller | PCI class, the first one | 48 kHz stereo sound, written about 43 ms ahead of what plays. The stream stops after a second of silence and starts again with the next sound. |
| Bochs display adapter | Device `1234:1111` | Changing the resolution while Hombre runs. |
| Framebuffer | `BootInfo` | The screen. |
| Local APIC | The processor | The timer. |
| Timer chip, CMOS clock | Fixed ports | Measuring the clock, reading the date. |
| Serial port | Fixed port | The log. |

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

## Display

The kernel draws into one linear framebuffer of 32-bit pixels, every call
clipped to it. Three things draw, one after the other:

1. **The splash,** a picture inside the kernel file, with a progress bar
   that fills as the boot steps pass.
2. **The Amiga screen.** Intuition tells the kernel which rectangle of the
   front screen changed. The kernel turns the screen's bitplanes into
   pixels, scales them into the largest 16:10 area of the framebuffer and
   draws the mouse pointer on top. While a program has the display, the
   [copper's lines](Amiga-Hardware-Copper) are drawn instead.
3. **The system monitor.** While it is open it covers the Amiga screen,
   which draws nothing.

A program may write straight into the front screen's planes. The kernel
keeps a copy of the planes as drawn; each tick, the boot processor
compares about 4 KiB with it and draws up to eight rows that differ. This
covers screens whose shown planes fit 256 KiB. The compare pauses while
Intuition composes in the front screen's planes, so that a window being
moved or sized does not show half built.

A screen larger than its display mode, as a viewer's own screen for a
large picture is, is shown whole and scaled to fit; there is no scrolling
over it. A screen larger than 4096 pixels on a side is not drawn. On the Bochs
display adapter the kernel can change the resolution, which ScreenMode
uses.

### Graphics drivers

At boot the kernel chooses once what scans out the picture and what draws,
and logs both on COM1.

| Adapter | Log lines | Mode switching | Drawing in video memory |
|---|---|---|---|
| GeForce 8600M (G84) | `display: g84`, `2d: g84` | Display engine | 2D engine |
| Bochs VGA (QEMU) | `display: vesa`, `2d: cpu` | Bochs registers | Processor |
| Any other | `display: vesa`, `2d: cpu` | None | Processor |

On a G84:

- **Display.** The driver takes over the mode the firmware set up. It
  moves the picture and colour table to its own video memory and uses the
  panel's scaler for HOMBRE modes of other sizes. Clocks, panel power and
  backlight stay as the firmware left them. If the hardware is not as
  expected, the firmware's mode is kept and the log says why: a dump of
  the display engine's registers, the panel's head and output last, then
  the reason and the values that did not match. A clock or the panel's
  output that moves during a change counts as a failure, and the firmware's
  mode comes back. When the takeover fails at boot, the log comes up on
  screen and the boot waits for a key, so it can be photographed.
- **2D engine.** `graphics.library` and `cybergraphics.library` fill, copy
  and upload in a window of video memory, up to 64 MiB. A self test at boot
  turns off each operation whose result differs; the processor does those.
  The test first runs the engine's command ring once around. The engine is
  used only when the display takeover succeeded.
- **Forcing the firmware's mode.** On a BIOS boot, hold Alt while the
  loader picks the display mode: no GPU driver starts. UEFI boots have no
  such key.
- **Careful boot.** On a BIOS boot, hold Ctrl while the loader picks the
  display mode. The 2D engine stays off. Before the takeover the log shows
  the register dump and waits for a key (not Shift, Ctrl or Alt). After it
  the log shows in the new mode; press a key within 10 seconds to keep it,
  or the firmware's mode comes back and the log waits for a key once more.
  Without a keyboard the firmware's mode stays. Alt wins when both are
  held.

The G84 drivers have not run on the real chip yet. The screen is still
drawn by the processor into the picture the display engine shows: the 2D
engine cannot turn Amiga screen formats into that picture. The mouse
pointer is drawn in software.

### The mouse pointer

The pointer works like a sprite. The kernel keeps a copy of the picture
without the pointer; to move it, it puts back the old rectangle from the
copy and draws the new one, so only two small rectangles are written to
video memory and nothing is read back. Each screen update writes the copy
too.

Mouse reports reach the screen two ways:

- **The timer.** On every tick, the boot processor moves the new
  reports into a queue and moves the visible pointer, if nobody else is
  drawing. The pointer follows the mouse even while a task holds `Forbid`
  or never yields.
- **The poll.** Intuition hears of moves, buttons and the wheel only
  through the tasks' regular poll, which takes every queued report once
  and in order.

All drawing holds one lock, which the timer only tries. If it is taken, or
the system monitor covers the screen, the timer tries again on the next
tick. While an input handler is installed, the pointer waits for the poll,
because the handler may change or swallow the moves.

### Write-combining

When the processor has a page attribute table (PAT), the firmware's
framebuffer is mapped write-combining: the processor sends the writes in
bursts instead of one at a time. This is done only where the framebuffer's
2 MiB pages hold nothing else. Otherwise the mapping stays as it was, and
the boot log gives the reason after `framebuffer: write-combining off`.

## Input

![From a key press to a program](images/kernel-input.svg)

- The xHCI driver brings up the first USB keyboard it finds and, with it,
  the first mouse. Devices behind a hub are not found.
- Typed characters use the Swedish layout.
- Mass storage runs on the same controllers (xHCI, EHCI) through one pipe
  interface and a Bulk-Only Transport and SCSI layer on top
  (`kernel/usb_storage.cpp`). The calling task polls each transfer with a
  deadline; the timer interrupt also drains each xHCI controller's event ring, which carries the keyboard and mouse reports, port changes and transfer completions. Ports
  are watched from the main loop every 100 ms, a stable connection is
  brought up in small steps, and a removed stick has its disk marked gone
  before the controller frees the device.
- A key for a shell goes to the shell of the active window, or to the
  shell whose program opened that window.
- A lost keyboard is logged as `usb: keyboard lost`. The boot shell shows
  the line and the kernel halts.

### PS/2

The i8042 driver (`kernel/ps2.cpp`) serves a PC with PS/2 ports, and USB
keyboards and mice that the BIOS emulates on them. It runs beside the USB
driver, and with both, both feed the same queues.

- Start-up: flush the output buffer, ports off, configuration byte with
  interrupts off and translation on, self-test, port tests, ports on. The
  keyboard is reset and enabled; the mouse is reset, given its defaults,
  asked for a wheel (sample rates 200, 100 and 80, then id 3 means a wheel
  and 4-byte packets) and enabled.
- Every wait is bounded, so a PC with no 8042 logs `ps2: no controller`
  and the boot goes on.
- Core 0 polls the controller on its timer tick, 16 bytes at most. A
  report the queue has no room for waits for the next tick.
- The keyboard sends scancode set 1, which becomes the USB report the rest
  of the system already knows. As on USB, a held key types once and the
  LEDs are not set.
- A mouse packet is 3 or 4 bytes. A first byte without bit 3 is skipped to
  find the sync again. A packet that moves more than a signed byte holds
  comes out as several reports.
- The log shows each stage: `ps2: keyboard ok`, `ps2: mouse id 3`,
  `ps2: self-test failed (0x..)`, `ps2: no keyboard`, `ps2: no mouse`.

## Disks

- **Floppies.** The kernel reads a floppy whole into memory, 8 MiB at
  most, unpacks a DMS archive and mounts the volume from the copy. A disk
  without a volume stays in its drive, and dos reports it as
  [not a DOS disk](System-Monitor#disks-without-a-file-system). Once a
  second it reads five sectors of each drive; if they changed, the disk
  was swapped, and the kernel reads the new one and tells dos. The four
  images are also units 0 to 3 of `trackdisk.device`, read-only, with the
  geometry of an 880 KB disk.
- **Hard disks.** Up to eight, of which four may be virtio. Each is a
  small record: how to read, write and flush a 512-byte sector, the size,
  and whether it is read-only. A disk with larger sectors is still seen in
  512-byte pieces.
- **The cache.** Each hard disk has a cache of 4096 sectors. Reads fill
  it, and the sector unused longest makes room. A write goes to the disk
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
  lock, or while core 0 holds it, and never waits for it. When another
  core has held the lock for half a second, it reads only the tasks and
  their cores.
- It paints for at most 250 microseconds a tick, 16 rows at a time, and
  refreshes its numbers every 50 ms.
- What it cannot do from an interrupt, it asks a task to do: suspend,
  resume or end a task, run tasks on one core or all, list a drawer,
  insert or eject a disk. The task publishes the answer.
- Reboot does not wait for a task: the interrupt restarts Hombre itself.
  It stops the other processors, the timer and every driver that moves
  data by itself (xHCI, EHCI, virtio, AHCI, NVMe, HD Audio), copies a fresh
  kernel over the old one from the image the loader kept, and starts it
  with a new boot record. The disks in the floppy drives travel with the
  record. If anything about that cannot be done safely, or Shift+`Y` was
  pressed, it resets the PC instead.

## Next

[Multiple cores](Multiple-Cores) shows how programs written for one 68000
stay correct when tasks run on every core.
