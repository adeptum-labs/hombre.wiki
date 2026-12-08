# Devices

No device in Hombre raises an interrupt. Every driver polls: it asks the
device whether it is done and gives up after a set time. Core 0's timer
tick does much of that polling, which is why the mouse pointer moves even
while a program holds `Forbid`.

## What is driven

Core 0 looks after input, sound and floppy changes. A disk is read and
written by the core whose task asks.

- **Disks:** virtio block devices, AHCI (SATA) controllers and NVMe
  controllers. The AHCI driver takes the controller over from the firmware
  and resets a link that is down.
- **USB:** up to four xHCI controllers, for one keyboard, one mouse and
  mass storage sticks; and up to four EHCI controllers, for high speed
  sticks in root ports.
- **PS/2:** the i8042 controller, for a keyboard and a mouse.
- **Sound:** the first HD Audio controller, 48 kHz stereo. The stream
  stops after a second of silence and starts again with the next sound.
- **Display:** the firmware's framebuffer, the Bochs display adapter for
  changing the resolution, and a GeForce 8600M
  ([below](#graphics-drivers)).
- **The rest:** the local APIC for the timer, the PC's timer chip and CMOS
  clock for the time, and the serial port for the log.

Every PCI device found is logged as a `pci:` line.
[Supported hardware](Supported-Hardware) lists what this means for a PC.

A disk or USB driver that waits for a transfer first looks again and again
for a few hundred microseconds. Then the core halts between looks.

## Display

The kernel draws into one linear framebuffer of 32-bit pixels. Three
things draw, one after the other:

1. **The splash,** a picture inside the kernel file, with a progress bar.
2. **The Amiga screen.** Intuition tells the kernel which rectangle of the
   front screen changed. The kernel turns the screen's bitplanes into
   pixels, scales them into the largest 16:10 area of the framebuffer and
   draws the mouse pointer on top. While a program has the display, the
   [copper's lines](Amiga-Hardware-Copper) are drawn instead.
3. **The system monitor.** While it is open it covers the Amiga screen.

**Programs that write the planes.** A program may write straight into the
front screen's planes. The kernel keeps a copy of the planes as drawn;
each tick it compares a part with the copy and draws the rows that
differ. This covers screens whose shown planes fit 256 KiB.

**Large screens.** A screen larger than its display mode is shown whole
and scaled to fit; there is no scrolling over it. A screen larger than
4096 pixels on a side is not drawn.

**The mouse pointer** works like a sprite. The kernel keeps a copy of the
picture without the pointer; to move it, it puts back the old rectangle
and draws the new one. The timer tick moves the visible pointer, so it
follows the mouse even while a task holds `Forbid`. Intuition hears of
moves, buttons and the wheel through the tasks' regular poll. While an
input handler is installed, the pointer waits for the poll, because the
handler may change or swallow the moves.

**Write-combining.** The framebuffer is mapped write-combining where the
processor allows it. Otherwise the boot log gives the reason after
`framebuffer: write-combining off`.

### Graphics drivers

At boot the kernel chooses once what scans out the picture and what draws,
and logs both: `display: g84` and `2d: g84` on a GeForce 8600M, else
`display: vesa` and `2d: cpu`. On the Bochs VGA adapter of QEMU the kernel
can also change the resolution, which ScreenMode uses.

On a GeForce 8600M (G84):

- **Display.** The driver takes over the mode the firmware set up and uses
  the panel's scaler for HOMBRE modes of other sizes. Clocks, panel power
  and backlight stay as the firmware left them.
- **Failures.** If the hardware is not as expected, the firmware's mode is
  kept, and the log holds a dump of the display engine's registers and the
  reason. When the takeover fails at boot, the log comes up on screen and
  the boot waits for a key, so it can be photographed.
- **2D engine.** graphics.library and cybergraphics.library fill, copy and
  upload in video memory. A self test at boot turns off each operation
  whose result differs; the processor does those.
- **Keys.** On a BIOS boot, **Alt** held while the loader picks the
  display mode starts no GPU driver, and **Ctrl** gives a
  [careful boot](Installation#a-black-or-wrong-picture-on-a-geforce-8600m)
  with the 2D engine off. UEFI boots have no such keys.

The G84 drivers have not run on the real chip yet. The screen is still
drawn by the processor into the picture the display engine shows, and the
mouse pointer is drawn in software.

## Input

![From a key press to a program](images/kernel-input.svg)

- **USB.** The xHCI driver brings up the first USB keyboard it finds and,
  with it, the first mouse. Devices behind a hub are not found.
- **PS/2.** The i8042 driver serves a PC with PS/2 ports, and USB
  keyboards and mice that the BIOS emulates on them. It runs beside the
  USB driver, and both feed the same queues. A PC without the controller
  logs `ps2: no controller` and the boot goes on.
- **Keys.** Typed characters use the Swedish layout. A held key types
  once, and the keyboard LEDs are not set.
- **Where a key goes.** A key for a shell goes to the shell of the active
  window, or to the shell whose program opened that window.
- **Log.** The serial log shows `usb:` and `ps2:` lines, such as
  `ps2: keyboard ok`, `ps2: mouse id 3` and `usb: keyboard lost`.

USB sticks run on the same controllers. Ports are watched every 100 ms,
so a stick can come and go while Hombre runs.

## Disks

- **Floppies.** The kernel reads a floppy whole into memory, unpacks a DMS
  archive and mounts the volume from the copy. A disk without a volume
  stays in its drive, and dos reports it as
  [not a DOS disk](System-Monitor#disks-without-a-file-system). The four
  images are also units 0 to 3 of `trackdisk.device`, read-only, with the
  geometry of an 880 KB disk.
- **Hard disks.** Up to eight. Each is a small record: how to read, write
  and flush a 512-byte sector, the size, and whether it is read-only.
- **The cache.** Each hard disk has a cache of 4096 sectors. A write goes
  to the disk at once, so the cache never holds anything the disk does
  not.
- **Partitions.** The kernel finds the Amiga partitions and mounts up to
  eight volumes. A partition keeps its own name, or gets `DH0` and on when
  the name is taken.
- **Units.** Each stretch of a disk that belongs to the Amiga becomes a
  unit of `scsi.device`, through the same cache.
- **Log.** The serial log describes the disks and what was found on them
  in `hd<n>:` lines.

## The system monitor's place

The [system monitor](System-Monitor) runs inside core 0's timer interrupt,
on the timer's stack. That is why it opens over a program that never gives
up its core.

- It sees every keyboard and mouse report first. F12 never reaches the
  Amiga side.
- It reads the scheduler, the allocators and the drives, and changes
  nothing. It never waits for the library lock.
- It paints for at most 250 microseconds a tick.
- What it cannot do from an interrupt, it asks a task to do: suspend,
  resume or end a task, list a drawer, insert or eject a disk.
- Reboot does not wait for a task. The interrupt stops the other cores,
  the timer and the drivers, copies a fresh kernel over the old one from
  the image the loader kept, and starts it with a new boot record. The
  disks in the floppy drives travel with the record. If that cannot be
  done safely, it resets the PC instead.

Next: [Multiple cores](Multiple-Cores).
