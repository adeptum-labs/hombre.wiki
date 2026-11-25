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
`EndCLI`. The `LoadWB` command on your Workbench disk starts Hombre's own
Workbench desktop, and the boot shell closes. At a shell prompt, type
`loadwb` yourself.

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

- **Disks on the desktop.** Every floppy in DF0: to DF3: gets its icon, and
  so does every hard disk partition and the Ram Disk. A disk shows the icon
  stored on it.
- **Framed icons.** Every icon sits in a raised frame, as on Workbench 3.1.
  A selected icon turns the frame inside out and shows its second image,
  or its own image in complemented colours when it has none.
- **Drawers.** Double-click a disk or a drawer and it opens in its own
  window, with the icons of its `.info` files.
- **Sliders and arrows.** A drawer window scrolls over its icons with
  proportional sliders and arrow buttons in the right and bottom borders.
- **Drag and drop.** Drag an icon to a new place in its window. Drop it on
  another drawer or disk and the file moves there, or is copied when the
  target is another volume. Dropping onto the Ram Disk is a quick way to
  copy a file off a floppy.
- **Snapshot.** Snapshot keeps the place of an icon, or the position, size
  and scroll of a drawer window, in the `.info` file. Unsnapshot puts an
  icon back on the grid. Floppies are read-only, so a snapshot sticks for
  icons and drawers on hard disk partitions and the Ram Disk.
- **Start programs.** Double-click a program icon and it starts with a
  proper Workbench startup message, as Amiga programs expect.
- **Move, resize, reorder.** Drag a window by its title bar, resize it live
  with the size gadget in the bottom-right corner, and bring it to the
  front or send it back with the depth button.

### Menus

Hold the right mouse button and the menus appear in the screen title bar.
Release over an item to pick it. This works for every window that has a
menu strip, the windows of Amiga programs included.

![The Workbench menu](images/workbench-menu.png)

The Workbench, Window, Icons and Tools menus follow Workbench 3.1. These
items work today:

| Menu | Items |
|---|---|
| Workbench | Backdrop, Execute Command..., Redraw All, Update All, Last Message, About..., Quit |
| Window | New Drawer, Open Parent, Close, Update, Select Contents, Clean Up, Snapshot (Window, All) |
| Icons | Open, Copy, Rename..., Information..., Snapshot, Unsnapshot, Leave Out, Put Away, Delete..., Empty Trash |
| Tools | ResetWB |

Show, View By and Format Disk are in the menus too and are shown ghosted
until they are filled in. An item of the Icons menu works on the one
selected icon.

### Files and drawers

- **New Drawer** makes a drawer with its icon in the active window.
- **Copy** duplicates a file or drawer under a `copy_of_` name.
- **Rename** and **Delete** take the `.info` file along. Delete asks first,
  and a drawer goes with everything in it.
- **Leave Out** keeps an icon on the backdrop, listed in the disk's
  `.backdrop` file. **Put Away** takes it back.
- **Empty Trash** deletes what the selected Trashcan holds.
- **Execute Command** runs a command line in a shell of its own.
- **Quit** closes the desktop once the programs it started have ended.

Floppies are read-only, so try these on a hard disk or the Ram Disk.

### Information

![The Information window of MultiView](images/information.png)

**Information** shows a file's size, blocks and date, and saves its
protection bits and comment. For the icon it saves the stack, the default
tool of a project and the tool types.

### Backdrop on, backdrop off

The Workbench starts as a backdrop behind every other window. Pick
**Workbench > Backdrop** and it becomes an ordinary window with a title bar,
a depth button, a size gadget and scroll bars. Pick it again to go back.

![The Workbench as an ordinary window](images/backdrop-off.png)

### About

![The About Workbench requester](images/about-workbench.png)

Requesters are real Intuition requesters. Programs that call
`EasyRequest` get the same, and so do programs that build their own with
`Request`, such as the help of HDToolBox.

## Amiga programs

Hombre runs programs from the original disks without changing them. The
[translator](How-It-Works) turns their 68000 code into x86-64 code as they
run, and their calls into the operating system land in native code.

![Calculator from the Extras disk, showing 42](images/calculator.png)

- **Calculator** from the Extras disk (`Tools/Calculator`). Its buttons and
  display are GadTools gadgets, drawn and handled by Hombre's native
  gadtools library.
- **Clock** from the Workbench disk (`Utilities/Clock`). It opens its
  analogue clock window on the Workbench screen and shows the PC's real
  time and date. The clock face is drawn by the native gadtools, layers,
  icon and graphics libraries, area fills included.
- **The Workbench 3.1 `C:` commands**, such as `Dir`, `List`, `Type`,
  `Info`, `Copy` and `Version`. See [HombreShell](HombreShell).

Programs run side by side. Hombre multitasks preemptively, so Clock keeps
ticking while you work in the shell or open drawers.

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
monitor: 800x600, 1024x768, 1280x1024, 1600x1200, 1280x720, 1366x768,
1600x900, 1920x1080, 2560x1440, 3840x2160, 1280x800, 1440x900, 1680x1050,
1920x1200 and 2560x1600, plus the monitor's own size when it is not one
of them, each listed once with its shape, as `HOMBRE:1920x1080 (16:9)`. The Colors slider
picks the depth: up to 256 colours gives an 8-bit screen, up to 65536 a
16-bit one, and more a 24-bit one. CyberGraphX programs ask for a depth
and get a mode of that format, such as `HOMBRE:1920x1080 24bit`.

![The Workbench in HOMBRE:800x600, 24-bit](images/hombre-mode.png)

- **Square pixels.** Hombre keeps the resolution the firmware set up,
  1280x800 in QEMU and usually the monitor's own on a PC. A HOMBRE mode of
  that size is shown pixel for pixel; any other is scaled to fit with its
  shape kept and black bars beside it. In QEMU and VirtualBox the display
  instead takes each HOMBRE screen's own size.
- **The whole system in true colour.** Windows, menus, requesters, icons,
  shadows and text draw on 16 and 24-bit screens; antialiased text blends
  real colours there.
- **CyberGraphX programs.** cybergraphics.library finds the modes, locks
  a screen's bitmap for a program to write into, and moves pixel arrays
  in RGB, ARGB, RGBA, grey and palette formats.

![A CyberGraphX test program's gradient on a 24-bit screen](images/cgxtest.png)

## HombreShell

HombreShell is Hombre's native shell. It opens at boot and runs the
Startup-Sequence. Its prompt shows the CLI number and the current
directory, as the AmigaDOS Shell does.

![HombreShell running Version, Date, Info, Avail and Dir](images/shell.png)

- The Workbench 3.1 builtins: `Cd`, `Echo`, `Path`, `Why`, `Prompt`, `Ask`,
  `Failat`, `Set`, `Get`, `UnSet`, `SetEnv`, `GetEnv`, `UnSetEnv`, `Run`,
  `NewShell` and `EndCLI`.
- Commands from `C:` and from the directories on your `Path`.
- AmigaDOS scripts with `Execute`, and redirection with `>`, `>>` and `<`.
- A history of the last 16 lines, with full line editing.
- 1024 lines of scrollback, with a proportional scroll bar, the mouse wheel
  and the keyboard.
- `Run` for background commands, and `Ctrl+C` to break a command.

`NewShell` opens another shell window with its own CLI. Each one runs its
commands on its own.

![Two HombreShell windows](images/two-shells.png)

The full list of commands and keys is on the [HombreShell](HombreShell)
page.

## Floppy disks

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- **ADF and DMS.** Give Hombre a raw ADF image or a DMS archive. It unpacks
  DMS by itself. No conversion step is needed.
- **Four drives.** `DISK=` is DF0:, the boot disk. `DISK1=`, `DISK2=` and
  `DISK3=` are DF1: to DF3:. The [system monitor](#system-monitor) swaps
  disks while Hombre runs.
- **OFS and FFS.** Both classic Amiga file systems are read.
- **Ram Disk.** `RAM:` is always there and can be written. `Copy`,
  `MakeDir`, `Rename`, `Delete`, `Protect`, `Filenote` and `SetDate` work on
  it. `T:` and `ENV:` live there, as on a real Workbench.
- **AmigaDOS paths.** `DF0:`, `DH0:`, `RAM:`, `SYS:`, `C:`, `LIBS:`, `S:`,
  volume names such as `Workbench3.1:` and your own assigns all work.

## Hard disks

Hombre mounts hard disks as an Amiga does: every partition of a Rigid Disk
Block (RDB) becomes a drive, DH0: and on, with its own icon on the
Workbench.

- **Hard disk images.** `make run HDF=dh0.hdf` attaches an HDF: an
  RDB-partitioned disk, or a single bare DOS volume, the formats WinUAE
  uses as well. `HDF1=` to `HDF3=` add more. `mkhdf` makes a new one, with
  partitions filled from floppies or empty. See
  [Getting started](Getting-Started#hard-disks).
- **PC disks.** On a disk with an MBR, partitions of type 0x30 or 0x76 are
  searched for an RDB; on a GPT disk, every partition is. Partitions of
  other systems are never touched.
- **Read and write.** OFS and FFS partitions with 512 byte blocks can be
  written: `Copy`, `MakeDir`, `Rename`, `Delete`, Prefs that save to
  `ENVARC:`, Workbench snapshots and your own programs. Blocks are read as
  they are needed, through a cache. A new file, directory, name or comment
  is on the disk when the call that made it returns, and the data of a
  file when the file is closed.
- **Boot from the hard disk.** Without a floppy in DF0:, Hombre boots from
  the bootable partition with the highest boot priority. A floppy in DF0:
  counts as priority 5, as on an Amiga, so it still wins over a partition
  of priority 0.
- **SATA and NVMe.** Besides virtio disks, Hombre drives SATA disks through
  AHCI and NVMe drives, with 512 or 4096 byte sectors.

### HDToolBox

The disks are units of `scsi.device`, so HDToolBox from the 3.1 Install
disk finds them. It reads the drive and its partitions and shows its help.

![HDToolBox listing the hard disk](images/hdtoolbox.png)

![The help requester of HDToolBox](images/hdtoolbox-help.png)

HDToolBox may partition a disk that already has an RDB, a disk that is
still blank, and an MBR partition of an Amiga type. Disks with any other
data stay out of its reach. New partitions mount after a restart.

## System monitor

Press **F12** at any time to open the system monitor. Press it again, or
click the close gadget, to leave. The monitor runs in the kernel, outside
the Amiga system, so it opens even over a program that loops or holds
`Forbid` or `Disable`. The machine keeps running behind it and the numbers
update.

![The system monitor](images/system-monitor.png)

- **CPU.** Every processor core of the machine. Hombre runs on the first
  one, so only it shows a load; the others are off.
- **MEM.** Free chip and fast memory of the Amiga programs, the kernel heap,
  free physical memory and the translated code.
- **Tasks.** State, priority and share of processor time. **F** and **D**
  mark a task that holds `Forbid` or `Disable`.
- **Inspect** shows a task's 68000 and x86-64 registers. **Suspend**,
  **Resume** and **End** stop a program that hangs, and **Reboot** restarts
  the machine.
- **Floppies.** **Insert** puts an `.adf` or `.dms` file from a hard disk
  partition into DF0: to DF3:, and **Eject** takes a disk out.

The mouse works with the system's own pointer. A click selects a row, and a
double-click inspects a task, lists the files for a drive, opens a drawer or
inserts a file. The wheel and the scroll bar scroll the list. Suspend, End,
Reboot and ejecting DF0: ask before they act.

| Key | What it does |
|---|---|
| `F12` | Opens and closes the monitor. |
| Up, Down | Selects a task, an entry or a drive. |
| `Tab` | Moves between the tasks and the drives. |
| `Enter` | Inspects a task, lists files for a drive, opens or inserts. |
| `S` | Suspends or resumes the task. |
| `K` | Ends the task. |
| `E` | Ejects the disk in the selected drive. |
| `R` | Reboots. |
| `Y` | Answers a question with yes; any other key is no. |
| `Backspace` | Goes to the parent drawer. |
| `Escape` | Goes back, and from the task list closes the monitor. |

What the monitor cannot do:

- **End** stops the running program, and a shell survives its stuck command.
  Semaphores the task owns stay locked and its windows stay open.
- A program that loops inside the native libraries can be seen, but only
  **Reboot** helps.
- While a task holds `Forbid`, listing files and swapping disks wait until
  it ends or is suspended.
- An inserted image is read-only.

## The window look

Hombre keeps the Amiga window layout and gives it a modern finish.

![Close-up of the Calculator window](images/window-look.png)

- A shaded title bar: blue for the active window, grey for the others.
- Close and depth buttons shaped like the slider knobs, with the Workbench
  3.1 symbols on them. They take the title bar's colour while you hold
  them.
- Rounded top corners and a soft shadow under every window.
- Scroll arrows and sliders in the same knob style, in borders 14 pixels
  wide, with the 3.1 size gadget in the corner.
- A screen title bar shaded from light to dark.
- Colours taken from the palette. Change it with
  [Palette](#palette) and the window look changes with it.

The system images a program gets from Intuition's `sysiclass` match this
look: the arrows, the depth, zoom, close and size symbols, and the 3.1
checkmark and radio button.

On a screen with fewer than 256 colours the windows are drawn flat instead.

## Mouse and keyboard

- A USB mouse moves an Amiga pointer. Amiga programs receive mouse events
  in the windows that ask for them.
- The mouse wheel scrolls the shell. Over another window, the program
  receives NewMouse wheel events on the window's IDCMP port.
- A USB keyboard types at the active shell window.

## Next

- [Getting started](Getting-Started): build Hombre and boot your own disks.
- [How it works](How-It-Works): the design behind all of this.
