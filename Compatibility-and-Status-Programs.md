# Programs that run

What [Compatibility and status](Compatibility-and-Status) says about
programs: those from the AmigaOS 3.1 disks that run today, the
Startup-Sequence, what happens to other programs, and the Workbench and
the shell.

## Programs from the AmigaOS 3.1 disks

| Program | From | Notes |
|---|---|---|
| Clock | Workbench disk, `Utilities/Clock` | The analogue clock, started from its icon or from the shell. Shows the PC's time and date. |
| MultiView | Workbench disk, `Utilities/MultiView` | Opens ILBM pictures through the disk's datatypes and PNG and JPEG pictures through Hombre's own. Saves them as ILBM. |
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
checks that run against the real 3.1 disks.

Programs that drive the Amiga's chips themselves, such as SysInfo and
cracktros, are on
[Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware).

## The Startup-Sequence

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

## Other programs

Other programs may well run. If a program needs a library call that Hombre
does not have yet, Hombre stops that program, names the call in its log and
returns to the shell. A program file whose hunk has no `HUNK_END` before
the next one loads, as with `LoadSeg`. The [probe script](Developer-Notes#the-probe-script)
shows this at a glance. [Library coverage](Library-Coverage) lists, library
by library, the AmigaOS 3.9 functions Hombre has and those it lacks.

## Disks with their own boot block

Many games come on a disk with no file system, only a boot block. Hombre
runs it, as a real Amiga does:

- DF0: counts as boot priority 5. A bootable hard disk partition with a
  higher priority boots instead. A disk in DF0: that cannot boot is passed
  over for a hard disk.
- The program starts on a PAL machine and owns the first megabyte. There is
  no DOS and no Workbench.
- The boot block gets an open trackdisk.device request in A1 and SysBase in
  A6.
- A loader of the program's own can read the floppy images through
  [disk DMA](Amiga-Hardware-Custom-Chips#disk-dma).
- When it ends, or stops on something Hombre does not do yet, the
  [sad disk](Getting-Started#when-nothing-can-start) stays and the serial
  log says why.
- `TRAP`, `ILLEGAL` and the other processor exceptions go to the program's
  own vectors. A7 is not switched between user and supervisor mode.
- A program may load or unpack new code over old without flushing a cache.

Input comes from the PC:

| The program reads | From |
|---|---|
| Joystick in port 2 | Cursor keys; fire is Right Ctrl or Space. |
| Mouse in port 1 | The mouse. |
| Keyboard | The keyboard. |

This is early. Toki can be played. Other such disks are untested, there are
no sprites, and USB gamepads are not read.

## The Workbench and the shell

The [Feature tour](Feature-Tour#the-workbench) shows the Workbench desktop:
disk and drawer windows, drag and drop, Snapshot, the menus, Information
and the backdrop. Programs can also register application windows, icons and
menu items with it.

`CloseWorkBench` works even while a shell window is open, which stays. When
a program that closed the Workbench ends without opening it again, the
Workbench opens its windows by itself.

[HombreShell](HombreShell) has all sixteen Workbench 3.1 shell builtins,
variables, scripts, history, scrollback and several windows.

## See also

- [The system](Compatibility-and-Status-System) for what is under the
  programs.
- [Display and input](Compatibility-and-Status-Display-and-Input) for what
  they can show and read.
