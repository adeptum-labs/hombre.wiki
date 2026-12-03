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
checks that run against the real 3.1 disks.

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

Other programs may well run. If a program needs a library call that Hombre
does not have yet, Hombre stops that program, names the call in its log and
returns to the shell. The [probe script](Developer-Notes#the-probe-script)
shows this at a glance. [Library coverage](Library-Coverage) lists, library
by library, the AmigaOS 3.9 functions Hombre has and those it lacks.

### The Workbench and the shell

The [Feature tour](Feature-Tour#the-workbench) shows the Workbench desktop:
disk and drawer windows, drag and drop, Snapshot, the menus, Information
and the backdrop. Programs can also register application windows, icons and
menu items with it.

[HombreShell](HombreShell) has all sixteen Workbench 3.1 shell builtins,
variables, scripts, history, scrollback and several windows.

### The system

| Area | Today |
|---|---|
| Processor | x86-64, 64-bit kernel, UEFI or legacy BIOS boot, up to 32 cores. |
| Boot | A splash with a progress bar, then the boot disk's `S:Startup-Sequence`. |
| 68k translator | The 68000 instruction set, translated block by block to x86-64. |
| Memory for Amiga programs | 64 MB chip memory and up to 512 MB fast memory, with 32-bit addresses. |
| Amiga hardware | A first part of an ECS machine, PAL or NTSC after the screen in front: the beam position, the chip identities and the time of day counters of both CIAs, vertical blank servers called once a frame, CIA timers, CIA-B's level 6 and the vertical blank's level 3 interrupt for the program that enables them, the blitter's area mode, Paula's four channels driven through the registers, and a copper that can take the display over, showing the background colour and low and high resolution bitplanes, scrolled and in overscan. No sprites, other interrupts or other DMA yet. SysInfo 4.4 runs on it, its speed test included, and so do cracktros such as Fairlight's, from the shell or the Workbench, which want a PAL machine: pick a `PAL:` mode in ScreenMode first. See [The Amiga hardware](Amiga-Hardware). |
| Processor exceptions | A program's own trap handler, `tc_TrapCode`, gets them and returns with `RTE`. See [The Amiga hardware](Amiga-Hardware-Exceptions). |
| Native libraries | exec, dos, intuition, graphics, layers, gadtools, icon, workbench, utility, keymap, version and cybergraphics (version 41), plus timer.device, input.device, console.device, audio.device and scsi.device. |
| Input handlers | Programs and commodities see, change and swallow key and mouse events through input.device, so commodity hotkeys work. Key repeat is not made yet. |
| Sound | audio.device with four Paula-style channels, and Paula's registers driven by a program, played through Intel HD Audio. |
| Libraries on disk | A 68000 library in `LIBS:` is loaded and run like a program. |
| Multitasking | Preemptive, with 4 ms time slices. As many tasks and DOS processes as memory allows. Signals, message ports, semaphores and devices work across tasks. A process that detaches from its command, as IPrefs does, keeps running. |
| Multiple cores | Tasks run side by side, one on each core. `Forbid`, `Disable` and the AmigaOS locks still exclude other tasks, and cores with nothing to run sleep. See [Multiple cores](Multiple-Cores). |
| Disk images | ADF and DMS floppies (uncompressed, SIMPLE and HEAVY2 tracks). Hard disk images (HDF) with an RDB or a bare DOS volume. |
| Hard disks | Up to eight disks on virtio, SATA (AHCI) or NVMe, with Amiga partitions on the whole disk or inside an MBR or a GPT. See [Supported hardware](Supported-Hardware#disks). |
| File systems | OFS and FFS. Read-only on floppies; read and written on hard disk partitions with 512 byte blocks. DIRCACHE volumes mount read-only; long-name volumes (`DOS\6` and `DOS\7`) are not read yet. A writable Ram Disk. File notification with `StartNotify`. |
| Drives | DF0: to DF3:, up to eight hard disk partitions as DH0: and on, and RAM:. The boot volume is the one with the highest boot priority. |
| Requesters | `EasyRequest`, `AutoRequest` and `Request` with its boolean gadgets. |
| Screens | Every standard PAL and NTSC mode: Low, High and Super-High Res, plain and laced, in up to 256 colours, each scaled to fill the display. The HOMBRE modes: fifteen PC and widescreen sizes from 800x600 to 3840x2160 and the monitor's own, each in 8, 16 and 24-bit with square pixels. The Workbench opens in NTSC High Res Laced, 640x400 in 256 colours, and ScreenMode switches it to any of them. HAM and Extra-Half-Brite modes are known but not drawn as such yet. |
| Fonts | topaz and Hasklig are built in. Hasklig is antialiased on 256-colour screens. Fonts on disk open as well. |
| Windows | Drag, live resize, depth, close, menus, requesters, GimmeZeroZero and super bitmap windows, shaded chrome in the colours of the palette. |
| Deep bitmaps | Chunky bitmaps in 256 colours, R5G6B5 and ARGB in fast memory, through AllocBitMap and graphics.library's drawing calls, WriteChunkyPixels and the pixel array calls, and cybergraphics.library's locks and pixel arrays. |
| Gadgets | Intuition boolean, string and proportional gadgets. GadTools buttons, checkboxes, radio buttons, cycle, palette, slider, scroller, list view, string and integer gadgets, and text and number displays. |
| BOOPSI | rootclass, gadgetclass, imageclass and sysiclass are native. Classes on disk run as 68000 code. Gadget notifications arrive as `IDCMP_IDCMPUPDATE`. |
| Preferences | `GetPrefs`, `SetPrefs` and `SetIPrefs`. The palette, pens, fonts, mouse pointer and screen mode IPrefs passes on reach the screen, the window chrome, the menus and the Workbench. |
| Input | USB keyboard and USB mouse with wheel. Swedish keyboard layout. |
| Keymaps | keymap.library and console.device offer programs the built-in American keymap, with its Alt characters and dead keys. Programs get raw and vanilla key events. |
| Clock | Time and date from the PC's real-time clock. |
| System monitor | F12 opens a monitor outside the Amiga system: processor and memory use, the tasks, suspend, end and reboot, and floppy swaps. See [System monitor](System-Monitor). |
| Resource tracking | A program's files, locks and windows are closed when it ends. Ending it from the system monitor frees its memory too. See [Resource tracking](Resource-Tracking). |
| Where it runs | QEMU with KVM. See [Supported hardware](Supported-Hardware). |

### Cracktros on the Amiga hardware

Two cracktros, from Fairlight and Quartex, started from the shell on a PAL
machine. Both drive the display themselves through the
[Amiga hardware](Amiga-Hardware).

| | |
|---|---|
| ![The Fairlight cracktro's picture](images/cracktro-fairlight.png) | ![The Fairlight cracktro's text](images/cracktro-fairlight-text.png) |
| Fairlight: the opening picture | Fairlight: the text that follows |
| ![The Quartex cracktro's release notes](images/cracktro-quartex.png) | ![The Quartex cracktro's member list](images/cracktro-quartex-members.png) |
| Quartex: the release notes | Quartex: the member list |

## What comes next

- **More programs.** Every library call that is added lets more Amiga
  software run.
- **More of the Workbench.** View By and Format Disk are still ghosted,
  and the Icons menu works on one icon at a time.
- **More of the 680x0 family.** The translator covers the 68000 today. The
  goal is classic Amiga 680x0 applications in general.
- **PowerPC programs.** Planned: a PowerPC translator beside the 68k one,
  so PPC Amiga and MorphOS programs run the way 68k programs do today.
  Hombre itself stays an x86-64 operating system.
- **MorphOS interfaces.** Compatibility with the MorphOS programming
  interfaces is a goal next to AmigaOS compatibility.
- **More of the Amiga hardware.** Planned: the rest of the custom chips
  and expansion boards emulated, so more programs that use
  the hardware directly run too. [The Amiga hardware](Amiga-Hardware#what-is-not-modelled-yet)
  lists what is missing today.
- **Real machines.** Booting on real x86-64 PCs is a goal. The drivers
  have been tested in QEMU only.
- **Writable floppies.** Floppies stay read-only for now. The writer the
  hard disks use can write them back too.
- **Native software.** Amiga programs and native x86-64 programs side by
  side, on the same libraries.

## Found something?

Try your favourite program and see how far it gets. The
[Developer notes](Developer-Notes) explain how to probe a command and how
to log every library call it makes. The source is in the
[project repository](https://github.com/adeptum-labs/hombre).
