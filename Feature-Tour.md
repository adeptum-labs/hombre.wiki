# Feature tour

Everything on this page runs today, and every screenshot comes from Hombre
itself: booted with the AmigaOS 3.1 Workbench and Extras disks and a hard
disk image with one empty partition, Work.

## Booting

![The boot splash with its progress bar](images/splash.png)

The bar under the logo fills while the kernel brings up memory, the timer,
the boot disk and the screen. Then the Hombre Workbench screen opens and
HombreShell runs the boot disk's `S:Startup-Sequence`, as an Amiga does.
Press **Ctrl+D** during the boot to stop the script and keep the shell
prompt.

## The Workbench

The Workbench 3.1 Startup-Sequence ends with `LoadWB` and `EndCLI`. `LoadWB`
starts Hombre's own Workbench desktop, and the boot shell closes. At a shell
prompt, type `loadwb` yourself.

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

- **Disks on the desktop.** Every floppy in DF0: to DF3:, every hard disk
  partition and the Ram Disk gets an icon, the one stored on the disk.
- **Framed icons,** as on Workbench 3.1. A selected icon turns its frame
  inside out and shows its second image, or its own image in complemented
  colours when it has none.
- **Drawers.** Double-click a disk or a drawer and it opens in its own
  window, with proportional sliders and arrow buttons. An icon opens when
  the button comes up.
- **Drag and drop.** Drag an icon to a new place in its window. Drop it on
  another drawer or disk and the file moves there, or is copied when the
  target is another volume. Dropping onto the Ram Disk copies a file off a
  floppy.
- **Snapshot** keeps an icon's place, or a drawer window's position, size
  and scroll, in the `.info` file. Unsnapshot puts an icon back on the
  grid.
- **Start programs.** A double-clicked program gets a proper Workbench
  startup message, as Amiga programs expect.
- **Move, resize, reorder.** Drag a window by its title bar, resize it live
  from the bottom-right corner, and send it back or forth with the depth
  button.

Floppies are read-only. Snapshot, Rename, Delete and whatever else changes
a disk work on hard disk partitions and the Ram Disk.

### Menus

![The Workbench menu](images/workbench-menu.png)

Hold the right mouse button and the menus appear in the screen title bar,
for every window with a menu strip, those of Amiga programs included.
Release over an item to pick it. An item that shows a key is also picked
with that key and right Amiga, which is the right Windows key on a PC
keyboard.

These items of the Workbench 3.1 menus work today:

| Menu | Items |
|---|---|
| Workbench | Backdrop, Execute Command..., Redraw All, Update All, Last Message, About..., Quit |
| Window | New Drawer, Open Parent, Close, Update, Select Contents, Clean Up, Snapshot (Window, All), Show (Only Icons, All Files) |
| Icons | Open, Copy, Rename..., Information..., Snapshot, Unsnapshot, Leave Out, Put Away, Delete..., Empty Trash |
| Tools | ResetWB |

View By and Format Disk are ghosted. The Icons menu works on one selected
icon.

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

**Window > Show > All Files** adds the files and drawers that have no icon,
with default icons, in rows across the window. They open, drag, copy,
rename and delete like any other. A drawer opens the way its icon says, or
the way the window it came from shows, and **Snapshot** keeps the setting.
**Snapshot > All** leaves these files without icons.

### Information

![The Information window of Clock](images/information.png)

Laid out as on Workbench 3.1, **Information** saves the protection bits,
the comment, and the icon's stack, default tool and tool types. For a disk
it shows the blocks, the free space and whether it can be written.

### Backdrop on, backdrop off

![The Workbench as an ordinary window](images/backdrop-off.png)

The Workbench starts as a backdrop behind every other window. **Workbench >
Backdrop** turns it into an ordinary window with a title bar, depth button,
size gadget and scroll bars, and back again.

### Requesters

![The About Workbench requester](images/about-workbench.png)

These are real Intuition requesters. Programs that call `EasyRequest` get
the same, and so do programs that build their own with `Request`, such as
the help of HDToolBox.

## Amiga programs

![Calculator from the Extras disk, showing 42](images/calculator.png)

Hombre runs programs from the original disks without changing them;
[How it works](How-It-Works) explains the translator behind this.

- **Calculator** from the Extras disk (`Tools/Calculator`). Its buttons and
  display are GadTools gadgets, drawn and handled by Hombre's native
  gadtools library.
- **Clock** from the Workbench disk (`Utilities/Clock`), showing the PC's
  real time and date.
- **The Workbench 3.1 `C:` commands**, such as `Dir`, `List`, `Type`,
  `Info`, `Copy` and `Version`.

[Programs that run](Compatibility-and-Status-Programs) has the full list.

Programs multitask preemptively, so Clock keeps ticking while you work in
the shell. On a PC with several cores, programs that compute run at the
same moment, one on each ([Multiple cores](Multiple-Cores)).

## Preferences

Palette, WBPattern, Input, Font, Pointer, ScreenMode, Overscan and Locale
from the **Prefs** drawer of the Extras disk run today.

### Palette

![Palette Preferences with two colours changed](images/palette.png)

Pick one of the eight colours, click in the colour wheel and watch the
sample windows. Click **Use** and the Workbench closes and opens again in
the new colours, drawers where they were. `IPrefs`, which the
Startup-Sequence starts, applies the palette from the background.

![The Workbench in the new colours](images/palette-applied.png)

The whole system follows, not only the programs: title bars, frames and
buttons, sliders and scroll arrows, the menus and the shaded screen title
bar.

### WBPattern

![A WBPattern preset as the Workbench backdrop](images/wbpattern.png)

Pick a preset pattern, or an IFF picture with **Select Picture...**, and
click **Test** or **Use**. The backdrop changes at once.

### Input

![Input Preferences](images/input.png)

Input opens with the built-in American keymap in its list. Its Double-Click
Delay sets the time Intuition's `DoubleClick` goes by.

### HOMBRE screen modes

![The Workbench in HOMBRE:800x600, 24-bit](images/hombre-mode.png)

Beside the Amiga's own modes, ScreenMode lists those of the HOMBRE monitor:
fifteen PC and widescreen sizes from 800x600 to 3840x2160, plus the
monitor's own size, each with its shape, as `HOMBRE:1920x1080 (16:9)`. The
Colors slider picks the depth: up to 256 colours gives 8 bits, up to 65536
gives 16, more gives 24.

- **Square pixels.** A mode of the display's own size is shown pixel for
  pixel; any other is scaled with its shape kept and black bars beside it.
  In QEMU and VirtualBox the display takes the screen's size instead
  ([Supported hardware](Supported-Hardware#display)).
- **The whole system in true colour.** Windows, menus, requesters, icons,
  shadows and antialiased text draw on 16 and 24-bit screens.
- **CyberGraphX programs.** cybergraphics.library finds the modes, locks a
  screen's bitmap for a program to write into, and moves pixel arrays in
  RGB, ARGB, RGBA, grey and palette formats. A program that asks for a
  depth gets a mode such as `HOMBRE:1920x1080 24bit`.

![A CyberGraphX test program's gradient on a 24-bit screen](images/cgxtest.png)

## HombreShell

![HombreShell running Version, Date, Info, Avail and Dir](images/shell.png)

Hombre's native shell opens at boot and runs the Startup-Sequence. It has
the Workbench 3.1 builtins, runs the commands in `C:` and AmigaDOS
scripts, and keeps a history and a scrollback. `NewShell` opens another
window with its own CLI.

![Two HombreShell windows](images/two-shells.png)

The [HombreShell](HombreShell) page lists the commands and keys.

## Floppy disks

ADF images and DMS archives go straight into DF0:, the boot disk, to DF3:;
Hombre unpacks DMS itself and reads both OFS and FFS. The
[system monitor](System-Monitor#floppy-disks) swaps disks while Hombre
runs. `RAM:` is always there and writable, with `T:` and `ENV:` in it, and
`DF0:`, `DH0:`, `SYS:`, `C:`, `LIBS:`, `S:`, volume names such as
`Workbench3.1:` and your own assigns all work.
[Getting started](Getting-Started#boot) shows how to put disks in the
drives.

## Hard disks

Every partition of a Rigid Disk Block (RDB) becomes a drive, DH0: and on,
with its own icon on the Workbench.

- **Hard disk images.** An HDF holds an RDB-partitioned disk or a single
  bare DOS volume ([Getting started](Getting-Started#hard-disks)).
- **Read and write.** OFS and FFS partitions with 512 byte blocks take
  `Copy`, `MakeDir`, `Rename`, `Delete`, Prefs saved to `ENVARC:`,
  Workbench snapshots and your own programs' files. A new file, directory,
  name or comment is on the disk when the call returns, a file's data when
  the file is closed.
- **Boot from the hard disk.** Without a floppy in DF0:, Hombre boots the
  bootable partition with the highest boot priority. A floppy in DF0:
  counts as priority 5, as on an Amiga, so it wins over a partition of
  priority 0.
- **PC disks, SATA and NVMe.** Amiga partitions are also found inside the
  MBR or GPT of a PC disk, and other systems' partitions are never touched
  ([Supported hardware](Supported-Hardware#disks)).

### HDToolBox

![HDToolBox listing the hard disk](images/hdtoolbox.png)

The disks are units of `scsi.device`, so HDToolBox from the 3.1 Install
disk finds them, reads the drive and its partitions, and shows its help.

![The help requester of HDToolBox](images/hdtoolbox-help.png)

HDToolBox may partition a disk that already has an RDB, a blank disk, and
an MBR partition of an Amiga type. Disks with any other data stay out of
its reach. New partitions mount after a restart.

## System monitor

![The system monitor](images/system-monitor.png)

Press **F12** at any time. The monitor runs in the kernel, outside the
Amiga system, so it opens even over a program that hangs the Amiga side,
and ends that program. See [System monitor](System-Monitor).

## The window look

![Close-up of the Calculator window](images/window-look.png)

Hombre keeps the Amiga window layout and gives it a modern finish:

- A shaded title bar, blue for the active window and grey for the others.
- Close and depth buttons shaped like the slider knobs, with the 3.1
  symbols, taking the title bar's colour while held.
- Rounded top corners and a soft shadow under every window.
- Scroll arrows and sliders in the same knob style, with the 3.1 size
  gadget in the corner.
- A screen title bar shaded from light to dark.
- Colours from the palette: change it with [Palette](#palette) and the
  look follows.

The images a program gets from Intuition's `sysiclass` match. On a screen
with fewer than 256 colours the windows are drawn flat.

## Mouse and keyboard

- A USB mouse moves an Amiga pointer, and programs get mouse events in the
  windows that ask for them.
- The wheel scrolls the shell. Over another window, the program gets
  NewMouse wheel events on its IDCMP port.
- **Left Amiga with M** sends the front screen to the back, **left Amiga
  with N** brings the Workbench to the front. The left Windows key is left
  Amiga. Intuition takes these keys, so no program sees them.

## Next

[Getting started](Getting-Started) builds Hombre and boots your own disks.
