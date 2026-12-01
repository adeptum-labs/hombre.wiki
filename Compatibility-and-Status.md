# Compatibility and status

Hombre is in early development, and it already does real work: it boots a
stock AmigaOS 3.1 Workbench disk through its Startup-Sequence, runs its
commands and puts its programs on a Workbench desktop.

This page lists what runs today and where the project goes next.

## What runs today

### Programs from the AmigaOS 3.1 disks

| Program | From | Notes |
|---|---|---|
| Clock | Workbench disk, `Utilities/Clock` | The analogue clock, started from its icon or from the shell. Shows the PC's time and date. |
| Calculator | Extras disk, `Tools/Calculator` | Started from its icon. Buttons and display work. |
| Palette | Extras disk, `Prefs/Palette` | Colours picked with the colour wheel. Use recolours the whole system. |
| WBPattern | Extras disk, `Prefs/WBPattern` | Preset patterns and IFF pictures. Test and Use show on the backdrop at once. |
| Input | Extras disk, `Prefs/Input` | Opens with the American keymap. Sets the double-click time; its double-click test works. |
| Font | Extras disk, `Prefs/Font` | Sets the Workbench icon font, the system default font and the screen font. |
| Pointer | Extras disk, `Prefs/Pointer` | Edits the mouse pointer. Test and Use change the real pointer. |
| ScreenMode | Extras disk, `Prefs/ScreenMode` | Lists the PAL and NTSC modes. Use reopens the Workbench in the chosen mode, size and number of colours. |
| Overscan | Extras disk, `Prefs/Overscan` | Lists the NTSC and PAL monitors with their sizes. |
| Locale | Extras disk, `Prefs/Locale` | The world map and time zones. Countries and languages need the Locale disk. |
| KeyShow | Extras disk, `Tools/KeyShow` | Shows the keymap and the keys as they are pressed. |
| HDToolBox | Install disk, `HDTools/HDToolBox` | Lists the hard disks through scsi.device, shows their partitions and its help. |
| IPrefs | Workbench disk, `C:` | Started by the Startup-Sequence. Stays in the background and applies the palette, fonts, pointer and screen mode. |
| LoadWB | Workbench disk, `C:` | Starts the Hombre Workbench desktop. |
| Version | Workbench disk, `C:` | Runs at every boot. |
| Dir, List, Type, Info, Assign, Date, Which, Avail, Status | Workbench disk, `C:` | The read-only commands. `Date` reads the PC's real-time clock. |
| Copy, MakeDir, Rename, Delete, Protect, Filenote, SetDate | Workbench disk, `C:` | On `RAM:` and on hard disk partitions. |
| Wait, Break | Workbench disk, `C:` | With `Run` and several shells. |

The entries from the Workbench disk, and WBPattern, are covered by boot
checks that run against the real 3.1 disks, so they keep working as Hombre
grows.

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

Other programs may well run. If a program needs a library call that Hombre
does not have yet, Hombre stops that program, names the call in its log and
returns to the shell. The [probe script](Developer-Notes#the-probe-script)
shows this at a glance. [Library coverage](Library-Coverage) lists, library
by library, the AmigaOS 3.9 functions Hombre has and those it lacks.

### The Workbench desktop

- Disk icons for DF0: to DF3:, the hard disk partitions and the Ram Disk.
- Icons in raised frames, as on Workbench 3.1.
- Drawer windows with icons, sliders and scroll arrows.
- Icon drag and drop, within a window and between drawers and disks.
- Snapshot and Unsnapshot for icons, Snapshot for windows.
- Clean Up, Select Contents, Open Parent, Close, Update, Redraw All,
  Update All.
- New Drawer, Copy, Rename, Delete, Information and Empty Trash.
- Leave Out and Put Away, kept in each disk's `.backdrop` file.
- Execute Command, Last Message, ResetWB and Quit.
- Backdrop on and off.
- Backdrop patterns and pictures from the WBPattern preferences.
- Closing and reopening with its drawer windows when the palette changes.
- The About requester.
- Programs started from their icons.
- Application windows, icons and menu items registered by programs.

### HombreShell

- All sixteen Workbench 3.1 shell builtins.
- Commands from `C:` and the `Path`.
- Local and global variables, with `ENV:` and `ENVARC:`.
- History, line editing and 1024 lines of scrollback.
- Several shell windows, background commands and `Ctrl+C`.

See [HombreShell](HombreShell).

### The system

| Area | Today |
|---|---|
| Processor | x86-64, 64-bit kernel, UEFI boot, up to 32 cores. |
| Boot | A splash with a progress bar, then the boot disk's `S:Startup-Sequence`. |
| 68k translator | The 68000 instruction set, translated block by block to x86-64. |
| Memory for Amiga programs | 64 MB chip memory and up to 512 MB fast memory, with 32-bit addresses. |
| Native libraries | exec, dos, intuition, graphics, layers, gadtools, icon, workbench, utility, keymap, version and cybergraphics (version 41), plus timer.device, input.device, console.device, audio.device and scsi.device. |
| Input handlers | Programs and commodities see, change and swallow key and mouse events through input.device, so commodity hotkeys work. Key repeat is not made yet. |
| Sound | audio.device with four Paula-style channels, played through Intel HD Audio. |
| Libraries on disk | A 68000 library in `LIBS:` is loaded and run like a program. |
| Multitasking | Preemptive, with 4 ms time slices. As many tasks and DOS processes as memory allows. Signals, message ports, semaphores and devices work across tasks. A process that detaches from its command, as IPrefs does, keeps running. |
| Multiple cores | Tasks of the highest ready priority run side by side, one on each core, commands started by `System()` included. The system's own code runs on one core at a time. `Forbid`, `Disable` and the layer, IntuitionBase, public screen, DOS list and bitmap locks exclude other tasks. Cores with nothing to run sleep. See [Multiple cores](Multiple-Cores). |
| Disk images | ADF and DMS floppies (uncompressed, SIMPLE and HEAVY2 tracks). Hard disk images (HDF) with an RDB or a bare DOS volume. |
| Hard disks | Up to eight disks on virtio, SATA (AHCI) or NVMe, with 512 or 4096 byte sectors. Partitions from an RDB on the whole disk, in MBR partitions of type 0x30 or 0x76, or in GPT partitions. |
| File systems | OFS and FFS. Read-only on floppies; read and written on hard disk partitions with 512 byte blocks. DIRCACHE volumes mount read-only; long-name volumes (`DOS\6` and `DOS\7`) are not read yet. A writable Ram Disk. File notification with `StartNotify`. |
| Drives | DF0: to DF3:, up to eight hard disk partitions as DH0: and on, and RAM:. The boot volume is the one with the highest boot priority. |
| Requesters | `EasyRequest`, `AutoRequest` and `Request` with its boolean gadgets. |
| Screens | Every standard PAL and NTSC mode: Low, High and Super-High Res, plain and laced, in up to 256 colours, each scaled to fill the display. The HOMBRE modes: fifteen PC and widescreen sizes from 800x600 to 3840x2160 and the monitor's own, each in 8, 16 and 24-bit with square pixels, the depth picked by ScreenMode's Colors slider. The Workbench opens in NTSC High Res Laced, 640x400 in 256 colours, and ScreenMode prefs switches it to any of them. HAM and Extra-Half-Brite modes are known but not drawn as such yet. |
| Fonts | topaz and Hasklig are built in. Hasklig is antialiased on 256-colour screens. Fonts on disk open as well. |
| Windows | Drag, live resize, depth, close, menus, requesters, GimmeZeroZero and super bitmap windows, shaded chrome in the colours of the palette. |
| Deep bitmaps | Chunky bitmaps in 256 colours, R5G6B5 and ARGB in fast memory, through AllocBitMap and graphics.library's drawing calls, WriteChunkyPixels and the pixel array calls, and cybergraphics.library's locks and pixel arrays. |
| Gadgets | Intuition boolean, string and proportional gadgets. GadTools buttons, checkboxes, cycle, palette, slider, scroller, list view, string and integer gadgets, and text and number displays. |
| BOOPSI | rootclass, gadgetclass, imageclass and sysiclass are native. Classes on disk run as 68000 code. Gadget notifications arrive as `IDCMP_IDCMPUPDATE`. |
| Preferences | `GetPrefs`, `SetPrefs` and `SetIPrefs`. The palette, pens, fonts, mouse pointer and screen mode IPrefs passes on reach the screen, the window chrome, the menus and the Workbench. |
| Input | USB keyboard and USB mouse with wheel, on an xHCI controller. Swedish keyboard layout. |
| Keymaps | keymap.library and console.device offer programs the built-in American keymap, with its Alt characters and dead keys. Programs get raw and vanilla key events. |
| Clock | Time and date from the PC's real-time clock. |
| System monitor | F12 opens a monitor outside the Amiga system: the load of each core and memory use, tasks with their core and registers, suspend, end and reboot, a switch to run tasks on one core, and floppy swaps in DF0: to DF3:, with mouse or keyboard. |
| Resource tracking | A program's files, locks and windows are closed when it ends. Ending it from the system monitor frees its memory too. See [Resource tracking](Resource-Tracking). |
| Where it runs | QEMU with KVM. See [Supported hardware](Supported-Hardware). |

## What comes next

Hombre's goals set the direction. These are the areas it grows into from
here:

- **More programs.** Every library call that is added lets more Amiga
  software run.
- **More of the Workbench.** View By and Format Disk are still ghosted,
  and the Icons menu works on one icon at a time.
- **More GadTools.** Most gadget kinds work. The radio button kind shows
  its frame and is the natural next step.
- **More of the 680x0 family.** The translator covers the 68000 today. The
  goal is classic Amiga 680x0 applications in general.
- **PowerPC programs.** Planned: a PowerPC translator beside the 68k one,
  so PPC Amiga and MorphOS programs run the way 68k programs do today.
  Hombre itself stays an x86-64 operating system.
- **MorphOS interfaces.** Compatibility with the MorphOS programming
  interfaces is a goal next to AmigaOS compatibility.
- **Real machines.** Booting on real x86-64 PCs is a goal. Hombre has
  drivers for SATA and NVMe disks, tested in QEMU so far.
- **Writable floppies.** Floppies stay read-only for now. The writer the
  hard disks use can write them back too.
- **Native software.** Amiga programs and native x86-64 programs side by
  side, on the same libraries.

## Found something?

Try your favourite program and see how far it gets. The
[Developer notes](Developer-Notes) explain how to probe a command and how
to log every library call it makes. The source is in the
[project repository](https://github.com/adeptum-labs/hombre).
