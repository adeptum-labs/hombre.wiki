# Feature tour

Everything on this page runs today. Every screenshot comes from Hombre
itself, booted with the AmigaOS 3.1 Workbench and Extras disks and a hard
disk image with one empty partition, Work.

## Booting

![The boot splash with its progress bar](images/splash.png)

The bar fills while the kernel starts. Then the Hombre Workbench screen
opens and HombreShell runs the boot disk's `S:Startup-Sequence`, as an
Amiga does. The Workbench 3.1 script ends with `LoadWB` and `EndCLI`:
`LoadWB` starts Hombre's own Workbench desktop, and the boot shell closes.

Hombre starts as a PAL machine, so the Workbench screen is PAL High Res
Laced, 640x512. The Workbench screenshots on this page show it, all but
the one in `HOMBRE:800x600`.

Press **Ctrl+D** during the boot to stop the script and keep the shell
prompt. Type `loadwb` there to start the Workbench yourself.

## The Workbench

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

- **Disks on the desktop.** Every floppy, hard disk partition and the Ram
  Disk gets the icon stored on it.
- **Drawers.** Double-click a disk or drawer and it opens in its own
  window, with sliders and arrow buttons.
- **Drag and drop.** Drag an icon to a new place. Drop it on another drawer
  or disk and the file moves there, or is copied when the target is another
  volume.
- **Snapshot** keeps an icon's place, or a drawer window's position, size
  and scroll, in the `.info` file. Unsnapshot puts an icon back on the grid.
- **Programs.** A double-clicked program gets a proper Workbench startup
  message, as Amiga programs expect.
- **Windows.** Drag a window by its title bar, resize it live from the
  bottom-right corner, and bring it forward or send it back with the depth
  button.
- **List view.** **Window > View By** shows a drawer as icons, or as a list
  by name, date, size or type.
- **Toolbar.** **Window > Toolbar** gives a drawer window buttons for its
  parent, both views, a new drawer, Information and Delete. It is off until
  picked, and **Snapshot** keeps it with the drawer.

![A drawer shown as a list, with its toolbar](images/workbench-list-view.png)

Snapshot, Rename, Delete and whatever else changes a disk work on hard disk
partitions, the Ram Disk and floppies that are
[not write-protected](System-Monitor-Disks#writing-to-floppies).

### Menus

![The Workbench menu](images/workbench-menu.png)

Hold the right mouse button and the menus appear in the screen title bar,
for every window with a menu strip, those of Amiga programs included.
Release over an item to pick it. An item that shows a key is also picked
with that key and right Amiga, the right Windows key on a PC keyboard.

These Workbench 3.1 items work today:

- **Workbench:** Backdrop, Execute Command..., Redraw All, Update All, Last
  Message, About..., Quit.
- **Window:** New Drawer, Open Parent, Close, Update, Select Contents,
  Clean Up, Snapshot (Window, All), Show (Only Icons, All Files), View By
  (Icon, Name, Date, Size, Type), Toolbar.
- **Icons:** Open, Copy, Rename..., Information..., Snapshot, Unsnapshot,
  Leave Out, Put Away, Delete..., Empty Trash.
- **Tools:** ResetWB.

The **Icons** items act on every icon selected in the active window, picked
with Shift-click, a drag box or list rows. An item is ghosted unless it can
act on all of them, and the whole menu is ghosted while nothing is
selected. **Rename** and **Information** go through the icons one after
another. **Delete** asks once, naming how many files and drawers go, and a
drawer goes with everything in it. Delete and Leave Out do not take the
Trashcan. **Format Disk** is offered for a floppy or partition but does not
format yet.

**Backdrop** turns the Workbench from a backdrop behind all windows into
an ordinary window with a title bar, depth button, size gadget and scroll
bars, and back.

![The Workbench as an ordinary window](images/backdrop-off.png)

### Show All Files and Information

![The disk window showing all files](images/show-all.png)

**Window > Show > All Files** adds the files and drawers that have no
icon, with default icons. They open, drag, copy, rename and delete like any
other. **Only Icons** hides them again, and **Snapshot** keeps the setting.

![The Information window of Clock](images/information.png)

**Information** is laid out as on Workbench 3.1. It saves the protection
bits, the comment, and the icon's stack, default tool and tool types. For a
disk it shows the blocks, the free space and whether it can be written.

### Requesters

![The About Workbench requester](images/about-workbench.png)

These are real Intuition requesters. Programs that call `EasyRequest` get
the same, and so do programs that build their own with `Request`.

## Amiga programs

![Calculator from the Extras disk, showing 42](images/calculator.png)

Hombre runs programs from the original disks without changing them:
Calculator, Clock, MultiView, the Preferences editors, the `C:` commands
and more. [Compatibility and status](Compatibility-and-Status) has the
list, and [How it works](How-It-Works) explains the translator behind it.

Games and demos that drive the Amiga's chips themselves find a model of
them: an OCS, ECS or AGA chip set, picked on the
[Hardware tab](System-Monitor#hardware) of the system screen. ECS is the
default, and a new choice applies from the next start.
[Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware)
lists what runs.

Programs multitask preemptively, so Clock keeps ticking while you work in
the shell. On a PC with several cores, programs that compute run at the
same moment, one on each.

## Preferences

![Palette Preferences with two colours changed](images/palette.png)

Palette, WBPattern, Input, Font, Pointer, ScreenMode, Overscan and Locale
from the **Prefs** drawer of the Extras disk run today. A new palette
recolours the whole system, WBPattern changes the backdrop, and ScreenMode
offers PC sizes up to 3840x2160 in 8, 16 and 24 bits beside the Amiga's
own modes. [Preferences and screen modes](Preferences) shows them.

![The Workbench in HOMBRE:800x600, 24-bit](images/hombre-mode.png)

## The shell

![Two HombreShell windows](images/two-shells.png)

Hombre's native shell opens at boot. It runs the commands in `C:` and
AmigaDOS scripts, and keeps a history and a scrollback. `NewShell` opens
another window. See [HombreShell](HombreShell).

## Disks

- **Floppies.** ADF images and DMS and ADZ archives go straight into DF0:
  to DF3:.
  The [system monitor](System-Monitor-Disks) swaps disks while
  Hombre runs. What is written to an ADF is
  [saved into it](System-Monitor-Disks#writing-to-floppies) where Hombre can
  safely write the file.
- **Hard disks.** Every partition of a Rigid Disk Block (RDB) becomes a
  drive, DH0: and on, with its own icon. OFS and FFS partitions can be
  written, and Hombre boots from one when DF0: is empty.
- **Archives.** An `.lha` or `.lzx` file mounts as a disk, `LH0:` or
  `LZ0:`, with its own icon. Programs start straight from it, and nothing
  is unpacked first. See [Archive volumes](Archive-Volumes).
- **The Ram Disk.** `RAM:` is always there and writable.
- **Names.** `DF0:`, `DH0:`, `SYS:`, `C:`, `LIBS:`, `S:`, volume names such
  as `Workbench3.1:` and your own assigns all work.

[Getting started](Getting-Started#hard-disk-images) shows how to make a
hard disk image, and [Supported hardware](Supported-Hardware#disks) which
disks Hombre drives.

### HDToolBox

![HDToolBox listing the hard disk](images/hdtoolbox.png)

The disks are units of `scsi.device`, so HDToolBox from the 3.1 Install
disk finds them, reads the drive and its partitions, and shows its help.

![The help requester of HDToolBox](images/hdtoolbox-help.png)

**HDToolBox may partition a disk that already has an RDB, a blank disk,
and an MBR partition of an Amiga type. Disks with any other data stay out
of its reach.** New partitions mount after a restart.

## System screen

![The system monitor](images/system-monitor.png)

Press **F12** at any time. The monitor runs in the kernel, outside the
Amiga system, so it opens even over a program that hangs the Amiga side,
and ends that program. It also shows the load of each core, memory and the
tasks, swaps floppies, picks the theme and sets the sound volume. See
[System screen](System-Monitor), and [Networking](Networking) for its
Network tab.

## The window look

![Close-up of the Calculator window](images/window-look.png)

Hombre keeps the Amiga window layout and gives it a modern finish: shaded
title bars, blue for the active window and grey for the others, rounded
top corners, a soft shadow under every window, and knobs, arrows and
buttons in one style. The colours come from the Palette preferences. On a
screen with fewer than 256 colours the windows are drawn flat.

This is the default theme. The system monitor's Settings tab has others,
among them a plain [Workbench 3.1 look](System-Monitor-Settings#themes).

## Mouse and keyboard

- A USB or PS/2 mouse moves an Amiga pointer, and programs get mouse
  events in the windows that ask for them.
- The wheel scrolls the shell. Over another window, the program gets
  NewMouse wheel events.
- **Left Amiga with M** sends the front screen to the back, **left Amiga
  with N** brings the Workbench to the front. The left Windows key is left
  Amiga. Intuition takes these keys, so no program sees them.

Next: [Getting started](Getting-Started) builds Hombre and boots your own
disks.
