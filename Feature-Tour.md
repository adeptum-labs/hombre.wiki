# Feature tour

Everything on this page runs today. The screenshots come from Hombre itself,
booted with the AmigaOS 3.1 Workbench and Extras disks.

## The Workbench

Type `loadwb` at the shell, as on an Amiga. The `LoadWB` command on your
Workbench disk starts Hombre's own Workbench desktop.

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

- **Disks on the desktop.** Every floppy in DF0: to DF3: gets its icon, and
  so does the Ram Disk. A floppy shows the icon stored on it.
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
  icons and drawers on the Ram Disk.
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
| Workbench | Backdrop, Redraw All, Update All, About... |
| Window | Open Parent, Close, Select Contents, Clean Up, Snapshot (Window, All) |
| Icons | Open, Snapshot, Unsnapshot |

The remaining 3.1 items are in the menus and are shown ghosted until they
are filled in.

### Backdrop on, backdrop off

The Workbench starts as a backdrop behind every other window. Pick
**Workbench > Backdrop** and it becomes an ordinary window with a title bar,
a depth button, a size gadget and scroll bars. Pick it again to go back.

![The Workbench as an ordinary window](images/backdrop-off.png)

### About

![The About Workbench requester](images/about-workbench.png)

Requesters are real Intuition requesters. Programs that call
`EasyRequest` get the same.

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

## HombreShell

HombreShell is Hombre's native shell. It opens at boot with a prompt that
shows the CLI number and the current directory, as the AmigaDOS Shell does.

![HombreShell running Version, Date, Info, Avail and Dir](images/shell.png)

- The Workbench 3.1 builtins: `Cd`, `Echo`, `Path`, `Why`, `Prompt`, `Ask`,
  `Failat`, `Set`, `Get`, `UnSet`, `SetEnv`, `GetEnv`, `UnSetEnv`, `Run`,
  `NewShell` and `EndCLI`.
- Commands from `C:` and from the directories on your `Path`.
- A history of the last 16 lines, with full line editing.
- 1024 lines of scrollback, with a proportional scroll bar, the mouse wheel
  and the keyboard.
- `Run` for background commands, and `Ctrl+C` to break a command.

`NewShell` opens another shell window with its own CLI. Each one runs its
commands on its own.

![Two HombreShell windows](images/two-shells.png)

The full list of commands and keys is on the [HombreShell](HombreShell)
page.

## Disks

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- **ADF and DMS.** Give Hombre a raw ADF image or a DMS archive. It unpacks
  DMS by itself. No conversion step is needed.
- **Four drives.** `DISK=` is DF0:, the boot disk. `DISK1=`, `DISK2=` and
  `DISK3=` are DF1: to DF3:.
- **OFS and FFS.** Both classic Amiga file systems are read.
- **Ram Disk.** `RAM:` is always there and can be written. `Copy`,
  `MakeDir`, `Rename`, `Delete`, `Protect`, `Filenote` and `SetDate` work on
  it. `T:` and `ENV:` live there, as on a real Workbench.
- **AmigaDOS paths.** `DF0:`, `RAM:`, `SYS:`, `C:`, `LIBS:`, `S:`, volume
  names such as `Workbench3.1:` and your own assigns all work.

## The window look

Hombre keeps the Amiga window layout and gives it a modern finish.

![Close-up of the Calculator window](images/window-look.png)

- A shaded title bar: blue for the active window, grey for the others.
- Close and depth buttons shaped like the slider knobs. They turn blue
  while you hold them.
- Rounded top corners and a soft shadow under every window.
- Scroll arrows and sliders in the same knob style.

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
