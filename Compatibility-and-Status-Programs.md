# Programs that run

What runs today under AmigaOS, from the 3.1 disks and beyond. It is part of
[Compatibility and status](Compatibility-and-Status).

## Programs from the AmigaOS 3.1 disks

These run unmodified, straight off the disks. Those from the Workbench
disk, and WBPattern, are covered by boot checks against the real disks.

**Workbench disk**

- **Clock** (`Utilities/Clock`), from its icon or the shell, showing the
  PC's time and date.
- **MultiView** (`Utilities/MultiView`) opens ILBM pictures through the
  disk's datatypes and PNG and JPEG pictures through Hombre's own, and
  saves them as ILBM.
- **The `C:` commands:** `Dir`, `List`, `Type`, `Info`, `Assign`, `Date`,
  `Which`, `Status`, `Version`, `Copy`, `MakeDir`, `Rename`,
  `Delete`, `Protect`, `Filenote`, `SetDate`, `Wait`, `Break`, `LoadWB`
  and `IPrefs`. `IPrefs` applies the palette, fonts, pointer and screen
  mode from the background. `Avail` is not on the list: the shell runs
  [its own](HombreShell#avail), and the disk's one runs as `SYS:C/Avail`.

**Extras disk**

- **Calculator** (`Tools/Calculator`) and **KeyShow** (`Tools/KeyShow`).

![Calculator from the Extras disk, showing 42](images/calculator.png)

- **The Preferences editors** in `Prefs`: Palette, WBPattern, Input, Font,
  Pointer, ScreenMode, Overscan and Locale. The
  [Preferences](Preferences) page shows them. Locale's countries
  and languages need the Locale disk.

![Palette Preferences with two colours changed](images/palette.png)


**Install disk**

- **HDToolBox** (`HDTools/HDToolBox`) lists the hard disks through
  scsi.device, shows their partitions and its help.

![HDToolBox listing the SCSI drive](images/hdtoolbox.png)

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

## Other programs

Other programs may well run. One that needs a library call Hombre does not
have yet is stopped, the call is named in the log, and you are back at the
shell. The [probe script](Developer-Notes#the-probe-script) shows this at
a glance.

Programs written in BCPL, as many AmigaDOS 1.x commands are, run through
the same environment Kickstart provides for them. `Ed`, `Run`, `NewCLI` and
`NewShell` from 1.x do not yet, nor do BCPL handlers: such a command says
which BCPL global it asked for and returns 5.

## The Workbench and the shell

`LoadWB` from Kickstart 1.x disks looks for the `workbench.task` resident
in ROM rather than calling workbench.library. Hombre has that resident, so
the 1.2 and 1.3 forms of the command start Hombre's Workbench.

The [Feature tour](Feature-Tour#the-workbench) shows the Workbench desktop:
disk and drawer windows, drag and drop, Snapshot, the menus, Information
and the backdrop. Programs can also register application windows, icons
and menu items with it.

`CloseWorkBench` works even while a shell window is open, which stays.
When a program that closed the Workbench ends without opening it again,
the Workbench opens its windows by itself.

[HombreShell](HombreShell) has the Workbench 3.1 shell builtins,
variables, scripts, history, scrollback and several windows.

![Workbench with the Tools drawer of the Extras disk open](images/workbench-drawers.png)

![Two HombreShell windows, one over the other](images/two-shells.png)

Games, demos and other programs that drive the Amiga's chips themselves,
such as SysInfo and cracktros, and disks with their own boot block, are on
[Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware).

The Nexus 7 demo halts its core in its waits, also on core 0 where it runs
because it calls `Forbid` before it takes the display; see
[wait loops](Multiple-Cores-Wait-Loops#a-program-that-holds-the-display).
Its scroller shows no torn frames, as the finished frame is
[shown whole](Amiga-Hardware-Display#drawing).
