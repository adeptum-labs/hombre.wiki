# Feature tour

Everything on this page runs today. The screenshots come from Hombre itself,
booted with the AmigaOS 3.1 Workbench and Extras disks and a hard disk
image with one empty partition, Work.

## Booting

Hombre starts with a splash. The bar under the logo fills while the kernel
brings up memory, the timer, the boot disk and the screen.

![The boot splash with its progress bar](images/splash.png)

Then the Hombre Workbench screen opens and HombreShell runs the boot disk's
`S:Startup-Sequence`, as an Amiga does. Press **Ctrl+D** while Hombre boots
to stop the script and keep the shell prompt.

## The Workbench

The Startup-Sequence of the Workbench 3.1 disk ends with `LoadWB` and
`EndCLI`. `LoadWB` starts Hombre's own Workbench desktop, and the boot
shell closes. At a shell prompt, type `loadwb` yourself.

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

- **Disks on the desktop.** Every floppy in DF0: to DF3:, every hard disk
  partition and the Ram Disk gets an icon. A disk shows the icon stored on
  it.
- **Framed icons.** Every icon sits in a raised frame, as on Workbench 3.1.
  A selected icon turns the frame inside out and shows its second image,
  or its own image in complemented colours when it has none.
- **Drawers.** Double-click a disk or a drawer and it opens in its own
  window, with the icons of its `.info` files. The window scrolls with
  proportional sliders and arrow buttons. A double-clicked icon opens when
  the button comes up.
- **Drag and drop.** Drag an icon to a new place in its window. Drop it on
  another drawer or disk and the file moves there, or is copied when the
  target is another volume. Dropping onto the Ram Disk is a quick way to
  copy a file off a floppy.
- **Snapshot.** Snapshot keeps the place of an icon, or the position, size
  and scroll of a drawer window, in the `.info` file. Unsnapshot puts an
  icon back on the grid.
- **Start programs.** Double-click a program icon and it starts with a
  proper Workbench startup message, as Amiga programs expect.
- **Move, resize, reorder.** Drag a window by its title bar, resize it live
  with the size gadget in the bottom-right corner, and bring it to the
  front or send it back with the depth button.

Floppies are read-only. Whatever changes a disk, such as Snapshot, Rename
or Delete, works on hard disk partitions and the Ram Disk.

### Menus

Hold the right mouse button and the menus appear in the screen title bar.
Release over an item to pick it. This works for every window that has a
menu strip, the windows of Amiga programs included. An item that shows a
key is also picked with the right Amiga key and that key. On a PC keyboard
the right Windows key is the right Amiga key.

![The Workbench menu](images/workbench-menu.png)

The menus follow Workbench 3.1. These items work today:

| Menu | Items |
|---|---|
| Workbench | Backdrop, Execute Command..., Redraw All, Update All, Last Message, About..., Quit |
| Window | New Drawer, Open Parent, Close, Update, Select Contents, Clean Up, Snapshot (Window, All), Show (Only Icons, All Files) |
| Icons | Open, Copy, Rename..., Information..., Snapshot, Unsnapshot, Leave Out, Put Away, Delete..., Empty Trash |
| Tools | ResetWB |

View By and Format Disk are shown ghosted. An item of the Icons menu works
on the one selected icon.

- **New Drawer** makes a drawer with its icon in the active window.
- **Copy** duplicates a file or drawer under a `copy_of_` name.
- **Rename** and **Delete** take the `.info` file along. Delete asks first,
  and a drawer goes with everything in it.
- **Leave Out** keeps an icon on the backdrop, listed in the disk's
  `.backdrop` file. **Put Away** takes it back.
- **Empty Trash** deletes what the selected Trashcan holds.
- **Execute Command** runs a command line in a shell of its own.
- **Quit** closes the desktop once the programs it started have ended.

### Show All Files

![The disk window showing all files](images/show-all.png)

**Window > Show > All Files** also shows the files and drawers that have no
icon of their own, with default icons, in rows across the window. They open,
drag, copy, rename and delete like any other. **Only Icons** hides them
again. A drawer opens the way its icon says, or the way the window it came
from shows, and **Snapshot** keeps the setting. **Snapshot > All** leaves
these files without icons.

### Information

![The Information window of Clock](images/information.png)

**Information** is laid out as on Workbench 3.1. It saves the protection
bits and the comment, and for the icon the stack, the default tool of a
project and the tool types. For a disk it shows the blocks, the free space
and whether the disk can be written.

### Backdrop on, backdrop off

The Workbench starts as a backdrop behind every other window. Pick
**Workbench > Backdrop** and it becomes an ordinary window with a title bar,
a depth button, a size gadget and scroll bars. Pick it again to go back.

![The Workbench as an ordinary window](images/backdrop-off.png)

### Requesters

![The About Workbench requester](images/about-workbench.png)

Requesters are real Intuition requesters. Programs that call
`EasyRequest` get the same, and so do programs that build their own with
`Request`, such as the help of HDToolBox.

## Amiga programs

Hombre runs programs from the original disks without changing them.
[How it works](How-It-Works) explains the translator behind this.

![Calculator from the Extras disk, showing 42](images/calculator.png)

- **Calculator** from the Extras disk (`Tools/Calculator`). Its buttons and
  display are GadTools gadgets, drawn and handled by Hombre's native
  gadtools library.
- **Clock** from the Workbench disk (`Utilities/Clock`). It opens its
  analogue clock window on the Workbench screen and shows the PC's real
  time and date.
- **The Workbench 3.1 `C:` commands**, such as `Dir`, `List`, `Type`,
  `Info`, `Copy` and `Version`.

[Programs that run](Compatibility-and-Status-Programs) has the full list.

Programs run side by side. Hombre multitasks preemptively, so Clock keeps
ticking while you work in the shell or open drawers. On a PC with several
cores, programs that compute run at the same moment, one on each
([Multiple cores](Multiple-Cores)).

## Preferences

The Preferences editors live in the **Prefs** drawer of the Extras disk.
Palette, WBPattern, Input, Font, Pointer, ScreenMode, Overscan and Locale
run today. Open the drawer and double-click one.

### Palette

Palette changes the colours of the Workbench screen. Pick one of the eight
colours, click in the colour wheel and watch the sample windows at the
bottom.

![Palette Preferences with two colours changed](images/palette.png)

Click **Use** and the Workbench closes and opens again in the new colours,
with its drawers where they were. `IPrefs`, which the Startup-Sequence
starts, stays in the background and applies the palette.

![The Workbench in the new colours](images/palette-applied.png)

The whole system follows the palette, not only the programs: window title
bars, frames and buttons, sliders and scroll arrows, the menus, and the
screen title bar with its shading.

### WBPattern

WBPattern gives the Workbench a backdrop. Pick a preset pattern, or choose
an IFF picture with **Select Picture...**, and click **Test** or **Use**.
The backdrop changes at once.

![A WBPattern preset as the Workbench backdrop](images/wbpattern.png)

### Input

Input opens with the built-in American keymap in its list. Its
Double-Click Delay sets the double-click time that Intuition's
`DoubleClick` goes by.

![Input Preferences](images/input.png)

### HOMBRE screen modes

Beside the Amiga's own modes, ScreenMode lists the modes of the HOMBRE
monitor: fifteen PC and widescreen sizes from 800x600 to 3840x2160, plus
the monitor's own size when it is not one of them. Each is listed with its
shape, as `HOMBRE:1920x1080 (16:9)`. The Colors slider picks the depth: up
to 256 colours gives an 8-bit screen, up to 65536 a 16-bit one, and more a
24-bit one.

![The Workbench in HOMBRE:800x600, 24-bit](images/hombre-mode.png)

- **Square pixels.** A HOMBRE mode of the display's own size is shown
  pixel for pixel; any other is scaled to fit with its shape kept and black
  bars beside it. In QEMU and VirtualBox the display instead takes the
  screen's own size. [Supported hardware](Supported-Hardware#display) has
  the details.
- **The whole system in true colour.** Windows, menus, requesters, icons,
  shadows and text draw on 16 and 24-bit screens; antialiased text blends
  real colours there.
- **CyberGraphX programs.** cybergraphics.library finds the modes, locks
  a screen's bitmap for a program to write into, and moves pixel arrays
  in RGB, ARGB, RGBA, grey and palette formats. A program asks for a depth
  and gets a mode of that format, such as `HOMBRE:1920x1080 24bit`.

![A CyberGraphX test program's gradient on a 24-bit screen](images/cgxtest.png)

## HombreShell

HombreShell is Hombre's native shell. It opens at boot and runs the
Startup-Sequence. It has the Workbench 3.1 builtins, runs the commands in
`C:` and AmigaDOS scripts, and keeps a history and a scrollback.

![HombreShell running Version, Date, Info, Avail and Dir](images/shell.png)

`NewShell` opens another shell window with its own CLI. Each one runs its
commands on its own.

![Two HombreShell windows](images/two-shells.png)

The [HombreShell](HombreShell) page lists the commands and keys.

## Floppy disks

- **ADF and DMS.** Give Hombre a raw ADF image or a DMS archive. It unpacks
  DMS by itself. No conversion step is needed.
- **Four drives.** DF0:, the boot disk, to DF3:. The
  [system monitor](System-Monitor#floppy-disks) swaps disks while Hombre
  runs.
- **OFS and FFS.** Both classic Amiga file systems are read.
- **Ram Disk.** `RAM:` is always there and can be written. `T:` and `ENV:`
  live there, as on a real Workbench.
- **AmigaDOS paths.** `DF0:`, `DH0:`, `RAM:`, `SYS:`, `C:`, `LIBS:`, `S:`,
  volume names such as `Workbench3.1:` and your own assigns all work.

[Getting started](Getting-Started#boot) shows how to put disks in the
drives.

## Hard disks

Hombre mounts hard disks as an Amiga does: every partition of a Rigid Disk
Block (RDB) becomes a drive, DH0: and on, with its own icon on the
Workbench.

- **Hard disk images.** An HDF holds an RDB-partitioned disk or a single
  bare DOS volume. [Getting started](Getting-Started#hard-disks) shows how
  to make and attach one.
- **Read and write.** OFS and FFS partitions with 512 byte blocks can be
  written: `Copy`, `MakeDir`, `Rename`, `Delete`, Prefs that save to
  `ENVARC:`, Workbench snapshots and your own programs. A new file,
  directory, name or comment is on the disk when the call that made it
  returns, and the data of a file when the file is closed.
- **Boot from the hard disk.** Without a floppy in DF0:, Hombre boots from
  the bootable partition with the highest boot priority. A floppy in DF0:
  counts as priority 5, as on an Amiga, so it still wins over a partition
  of priority 0.
- **PC disks, SATA and NVMe.** Amiga partitions are also found inside the
  MBR or GPT of a PC disk, and partitions of other systems are never
  touched. [Supported hardware](Supported-Hardware#disks) lists the disks
  and partition types.

### HDToolBox

The disks are units of `scsi.device`, so HDToolBox from the 3.1 Install
disk finds them. It reads the drive and its partitions and shows its help.

![HDToolBox listing the hard disk](images/hdtoolbox.png)

![The help requester of HDToolBox](images/hdtoolbox-help.png)

HDToolBox may partition a disk that already has an RDB, a disk that is
still blank, and an MBR partition of an Amiga type. Disks with any other
data stay out of its reach. New partitions mount after a restart.

## System monitor

Press **F12** at any time to open the system monitor. It runs in the kernel,
outside the Amiga system, so it opens even over a program that hangs the
Amiga side.

![The system monitor](images/system-monitor.png)

It shows the load of each core, memory use and the tasks, inspects, suspends
and ends them, reboots the machine, swaps the floppies in DF0: to DF3: and
sets the sound volume.
The [System monitor](System-Monitor) page has the whole story.

## The window look

Hombre keeps the Amiga window layout and gives it a modern finish.

![Close-up of the Calculator window](images/window-look.png)

- A shaded title bar: blue for the active window, grey for the others.
- Close and depth buttons shaped like the slider knobs, with the Workbench
  3.1 symbols on them. They take the title bar's colour while you hold
  them.
- Rounded top corners and a soft shadow under every window.
- Scroll arrows and sliders in the same knob style, with the 3.1 size
  gadget in the corner.
- A screen title bar shaded from light to dark.
- Colours taken from the palette. Change it with
  [Palette](#palette) and the window look changes with it.

The system images a program gets from Intuition's `sysiclass` match this
look. On a screen with fewer than 256 colours the windows are drawn flat
instead.

## Mouse and keyboard

- A USB mouse moves an Amiga pointer. Amiga programs receive mouse events
  in the windows that ask for them.
- The mouse wheel scrolls the shell. Over another window, the program
  receives NewMouse wheel events on the window's IDCMP port.
- A USB keyboard types at the active shell window.
- **Left Amiga with M** sends the screen in front to the back, and **left
  Amiga with N** brings the Workbench screen to the front, as on an Amiga.
  The left Windows key is the left Amiga key. Intuition takes these keys, so
  no program sees them.

## Next

- [Getting started](Getting-Started): build Hombre and boot your own disks.
- [How it works](How-It-Works): the design behind all of this.
