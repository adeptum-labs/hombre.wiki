# Display and graphics drivers

How [the kernel](Kernel) puts the picture on the screen. The other drivers
are on [Devices](Kernel-Devices).

The kernel draws into one linear framebuffer of 32-bit pixels, every call
clipped to it. Three things draw, one after the other:

1. **The splash,** a picture inside the kernel file, with a progress bar
   that fills as the boot steps pass.
2. **The Amiga screen.** Intuition tells the kernel which rectangle of the
   front screen changed. The kernel turns the screen's bitplanes into
   pixels, scales them into the largest 16:10 area of the framebuffer and
   draws the mouse pointer on top. The mode's own size fills that area,
   whatever its shape: the Workbench opens as PAL High Res Laced, 640 by
   512, and fills it as a 640 by 400 screen does. A deep screen, which has a colour of
   its own in every pixel, has square pixels: it fills as much of the
   framebuffer as its shape allows, with black beside it. While a program
   has the display, the [copper's lines](Amiga-Hardware-Copper) are drawn
   instead.
3. **The system monitor.** While it is open it covers the Amiga screen,
   which draws nothing.

A program may write straight into the front screen's planes. The kernel
keeps a copy of the planes as drawn; each tick, core 0 compares about
4 KiB with it and draws the rows that differ, at least one and up to about
32768 pixels of the display. This
covers screens whose shown planes fit 256 KiB. The compare pauses while
Intuition composes in the front screen's planes, so that a window being
moved or sized does not show half built.

A screen larger than its display mode, as a viewer's own screen for a
large picture is, is shown whole and scaled to fit; there is no scrolling
over it. A screen larger than 4096 pixels on a side is not drawn. On the
Bochs display adapter the kernel can change the resolution, which ScreenMode
uses; a deep screen then gets a display of its own size.

## Graphics drivers

At boot the kernel chooses once what scans out the picture and what draws,
and logs both on COM1.

On a GeForce 8600M (G84) the log reads `display: g84` and `2d: g84`: the
display engine switches modes and the 2D engine draws in video memory. On
the Bochs VGA adapter of QEMU, and on any other adapter, it reads
`display: vesa` and `2d: cpu`: the processor draws, and only the Bochs
adapter can switch modes.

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

## The mouse pointer

The pointer works like a sprite. The kernel keeps a copy of the picture
without the pointer; to move it, it puts back the old rectangle from the
copy and draws the new one, so only two small rectangles are written to
video memory and nothing is read back. Each screen update writes the copy
too. While a program shows the chip set's display the copy is not needed,
and its memory holds the chip set's picture: rows are rendered into it and
the finished frame is copied to the framebuffer in one go (see
[the chip set's display](Amiga-Hardware-Display#drawing)). When the front
screen comes back it is redrawn whole, which rewrites the copy.

Mouse reports reach the screen two ways:

- **The timer.** On every tick, core 0 moves the new reports into a queue and moves the visible pointer, if nobody else is
  drawing. The pointer follows the mouse even while a task holds `Forbid`
  or never yields.
- **The poll.** Intuition hears of moves, buttons and the wheel only
  through the tasks' regular poll, which takes every queued report once
  and in order.

All drawing holds one lock, which the timer only tries. If it is taken, or
the system monitor covers the screen, the timer tries again on the next
tick. While an input handler is installed, the pointer waits for the poll,
because the handler may change or swallow the moves.

## Write-combining

When the processor has a page attribute table (PAT), the firmware's
framebuffer is mapped write-combining: the processor sends the writes in
bursts instead of one at a time. This is done only where the framebuffer's
2 MiB pages hold nothing else. Otherwise the mapping stays as it was, and
the boot log gives the reason after `framebuffer: write-combining off`.
