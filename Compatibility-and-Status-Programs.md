# Programs that run

These programs come straight off the AmigaOS 3.1 disks, unmodified, and
run on Hombre today. The entries from the Workbench disk, and WBPattern,
are covered by boot checks that run against the real 3.1 disks.

## Programs from the AmigaOS 3.1 disks

| Program | From | Notes |
|---|---|---|
| Clock | Workbench disk, `Utilities/Clock` | The analogue clock, from its icon or the shell. Shows the PC's time and date. |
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
| IPrefs | Workbench disk, `C:` | Started by the Startup-Sequence. Applies the palette, fonts, pointer and screen mode from the background. |
| LoadWB | Workbench disk, `C:` | Starts the Hombre Workbench desktop. |
| Version | Workbench disk, `C:` | Runs at every boot. |
| Dir, List, Type, Info, Assign, Date, Which, Avail, Status | Workbench disk, `C:` | The read-only commands. `Date` reads the PC's real-time clock. |
| Copy, MakeDir, Rename, Delete, Protect, Filenote, SetDate | Workbench disk, `C:` | On `RAM:` and on hard disk partitions. |
| Wait, Break | Workbench disk, `C:` | With `Run` and several shells. |

Programs that drive the Amiga's chips themselves, such as SysInfo and
cracktros, are on
[Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware).

## The Startup-Sequence

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

## Other programs

Other programs may well run. One that needs a library call Hombre does not
have yet is stopped, the call is named in the log, and you are back at the
shell. The [probe script](Developer-Notes#the-probe-script) shows this at a
glance, and [Library coverage](Library-Coverage) lists the AmigaOS 3.9
functions Hombre has and lacks, library by library. A program file whose
hunk has no `HUNK_END` before the next one loads, as with `LoadSeg`.

## Disks with their own boot block

Many games come on a disk with no file system, only a boot block. Hombre
runs it, as a real Amiga does:

- DF0: counts as boot priority 5, so only a bootable hard disk partition
  with a higher priority boots instead. A disk in DF0: that cannot boot is
  passed over for a hard disk.
- The program starts on a PAL machine and owns the first megabyte. There is
  no DOS and no Workbench.
- In exec's `MemList` it sees only the free end of fast memory. The
  system's own data lies below it
  ([address map](Amiga-Hardware-Address-Map)).
- The boot block gets an open trackdisk.device request in A1 and SysBase in
  A6. Returning 0 with an address in A0 goes on there.
- DF0: to DF3: hold the disks given at boot. Swap them while the program
  runs with the [system monitor](System-Monitor#floppy-disks) (F12), from
  images on a hard disk. A drive shows the change to the program, as a real
  one does.
- A loader of the program's own can read the floppy images through
  [disk DMA](Amiga-Hardware-Custom-Chips#disk-dma).
- `TRAP`, `ILLEGAL` and the other processor exceptions go to the program's
  own vectors. A7 is not switched between user and supervisor mode.
- A program may load or unpack new code over old without flushing a cache,
  whether its own instructions, `CopyMem`, trackdisk.device, the disk DMA
  or the blitter write it.
- The [blitter's pointers](Amiga-Hardware-Blitter#the-data-path) wrap at
  2 MiB, as on the chips.
- When it ends, or stops on something Hombre does not do yet, the
  [sad disk](Getting-Started#when-nothing-can-start) stays and the serial
  log says why.

Input comes from the PC, as for every
[program that takes the machine over](#programs-that-take-the-machine-over).

This is early. Toki can be played. Sanity's Arte demo runs through, though
there are some small glitches, and moving objects may show a step where a
new frame meets the old one. Other such disks are untested, there are
no sprite collisions, and USB gamepads are not read.

## Programs that take the machine over

A game started from AmigaDOS can drive the chips itself. It gets its
interrupts, and while it runs its own copper list or has the level 2
vector, the PC's input goes to the chips instead of to intuition:

| The program reads | From |
|---|---|
| Joystick in port 2 | Cursor keys; fire is Right Ctrl or Space. |
| Mouse in port 1 | The mouse. |
| Keyboard, through CIA-A | The keyboard, with a level 2 interrupt for the program that enables it. |

F12 still opens the system monitor.

**Lotus Esprit Turbo Challenge** starts from its disk: the cracktro (left
click leaves it), the attract sequence, the options menu and a race with
its striped road. The dashboard, made of sprites, shows at the right of the
road: gear, speed, revs, fuel and position. A full race and the sound are
not verified. It is a PAL game on what is here an NTSC machine, so expect
it to run about a fifth fast. Its disk also runs a command from AmigaDOS
1.3 written in BCPL, which Hombre does not run: it says so and returns 5,
and the script goes on.

**Lotus Turbo Challenge 2** reaches its options menu and a race. A full
race and the sound are not verified.

## The Workbench and the shell

The [Feature tour](Feature-Tour#the-workbench) shows the Workbench desktop:
disk and drawer windows, drag and drop, Snapshot, the menus, Information
and the backdrop. Programs can also register application windows, icons
and menu items with it.

`CloseWorkBench` works even while a shell window is open, which stays.
When a program that closed the Workbench ends without opening it again,
the Workbench opens its windows by itself.

[HombreShell](HombreShell) has all sixteen Workbench 3.1 shell builtins,
variables, scripts, history, scrollback and several windows.

## Next

[The system](Compatibility-and-Status-System) covers what lies under these
programs.
