# Compatibility and status

Hombre is in early development, and it already does real work. It boots a
stock AmigaOS 3.1 Workbench disk through its Startup-Sequence, runs its
commands, puts its programs on a Workbench desktop, and plays at least one
game from its own boot block.

## At a glance

- **Programs:** those of the AmigaOS 3.1 Workbench, Extras and Install
  disks listed below, and the `C:` commands. Others may well run.
- **Processor:** 68000 programs, translated to x86-64, on up to 32 cores.
- **Libraries:** most Kickstart ROM libraries are native. A 68000 library
  in `LIBS:` runs like a program. See [Library coverage](Library-Coverage).
- **Disks:** ADF, DMS and HDF images, and real SATA, NVMe and USB disks.
  OFS and FFS, read and written on hard disk partitions, read-only on
  floppies.
- **Screens:** every standard PAL and NTSC mode up to 256 colours, and PC
  and widescreen modes up to 3840x2160 in 24-bit.
- **Amiga hardware:** a first part of an ECS machine, for programs that
  drive the chips themselves.
- **Where it runs:** QEMU with KVM. See
  [Supported hardware](Supported-Hardware).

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
  `Which`, `Avail`, `Status`, `Version`, `Copy`, `MakeDir`, `Rename`,
  `Delete`, `Protect`, `Filenote`, `SetDate`, `Wait`, `Break`, `LoadWB`
  and `IPrefs`. `IPrefs` applies the palette, fonts, pointer and screen
  mode from the background.

**Extras disk**

- **Calculator** (`Tools/Calculator`) and **KeyShow** (`Tools/KeyShow`).
- **The Preferences editors** in `Prefs`: Palette, WBPattern, Input, Font,
  Pointer, ScreenMode, Overscan and Locale. The
  [Feature tour](Feature-Tour#preferences) shows them. Locale's countries
  and languages need the Locale disk.

**Install disk**

- **HDToolBox** (`HDTools/HDToolBox`) lists the hard disks through
  scsi.device, shows their partitions and its help.

The Workbench disk's `S:Startup-Sequence` runs at every boot, through to
`LoadWB` and `EndCLI`. A command in it that needs a library call Hombre
does not have yet, such as `SetPatch`, is stopped, and the script carries
on.

### Other programs

Other programs may well run. One that needs a library call Hombre does not
have yet is stopped, the call is named in the log, and you are back at the
shell. The [probe script](Developer-Notes#the-probe-script) shows this at
a glance. Programs written in BCPL, as some AmigaDOS 1.3 commands are, do
not run: Hombre says so and returns 5.

## Disks with their own boot block

Many games come on a disk with no file system, only a boot block. Hombre
runs it, as a real Amiga does.

- DF0: counts as boot priority 5, so only a bootable hard disk partition
  with a higher priority boots instead. A disk in DF0: that cannot boot is
  passed over for a hard disk.
- The program starts on a PAL machine and owns it. There is no DOS and no
  Workbench.
- The boot block gets an open trackdisk.device request in A1 and SysBase
  in A6. A loader of the program's own can read the floppy images through
  [disk DMA](Amiga-Hardware-CIA#the-floppy-drives).
- Swap disks while the program runs with the
  [system monitor](System-Monitor#floppy-disks) (F12). The drive shows the
  change to the program, as a real one does.
- The processor exceptions go to the program's own vectors, and it may
  load or unpack new code over old without flushing a cache.
- When it ends, or stops on something Hombre does not do yet, the
  [sad disk](Getting-Started#when-nothing-can-start) shows and the serial
  log says why.

This is early. **Toki** can be played. Sanity's **Arte** demo runs
through, with some small glitches: moving objects may show a step where a
new frame meets the old one. Other such disks are untested, there are no
sprite collisions, and USB gamepads are not read.

Arte on Hombre:

![Arte's corridor, textured floor and ceiling](images/arte-corridor.png)

![Arte's portrait picture](images/arte-portrait.png)

![Arte's textured planet](images/arte-planet.png)

![Arte's star tunnel](images/arte-star-tunnel.png)

![Arte's sine plasma](images/arte-plasma.png)

![One of Arte's vector scenes](images/arte-vector.png)

## Programs that drive the chips

A game or demo started from AmigaDOS can drive the chips itself. Hombre's
[model of the Amiga hardware](Amiga-Hardware) answers it.

<p align="center">
  <img src="images/cracktro-fairlight.png" alt="The Fairlight cracktro's picture" width="45%">
  <img src="images/cracktro-quartex.png" alt="The Quartex cracktro's release notes" width="45%">
</p>

While a program runs its own copper list or has the level 2 interrupt
vector, the PC's input goes to the chips instead of to Intuition:

- the **joystick in port 2** is the cursor keys, with Right Ctrl or Space
  as fire;
- the **mouse in port 1** is the mouse;
- the **keyboard** reaches the program through CIA-A.

F12 still opens the system monitor. What runs:

- **SysInfo 4.4**, its speed test included
  ([How fast it is](How-It-Works#how-fast-it-is)).
- **Cracktros**, such as those of Fairlight and Quartex above, from the
  shell or the Workbench. They want a PAL machine: pick a `PAL:` mode in
  ScreenMode first.
- **Lotus Esprit Turbo Challenge** starts from its disk: the cracktro, the
  attract sequence, the options menu and a race, with its sprite
  dashboard. A full race and the sound are not verified. It is a PAL game
  on what is here an NTSC machine, so expect it to run about a fifth fast.
- **Lotus Turbo Challenge 2** reaches its options menu and a race. A full
  race and the sound are not verified.

## The system

- **Memory:** 64 MB chip memory and up to 512 MB fast memory, with 32-bit
  addresses.
- **Multitasking:** preemptive, in 4 ms time slices, with as many tasks
  and DOS processes as memory allows. Signals, message ports, semaphores,
  devices and software interrupts work across tasks.
- **Several cores:** tasks run side by side, one on each core. `Forbid`,
  `Disable` and the AmigaOS locks still exclude other tasks. See
  [Multiple cores](Multiple-Cores).
- **Native libraries:** exec, dos, intuition, graphics, layers, gadtools,
  icon, workbench, utility, keymap, expansion, version and cybergraphics,
  with the timer, input, console, audio, scsi and trackdisk devices.
- **Sound:** audio.device with four Paula-style channels, and Paula's
  registers driven by a program, played through Intel HD Audio.
- **Clock:** time and date from the PC's real-time clock.
- **Disk images:** ADF and DMS floppies (uncompressed, SIMPLE and HEAVY2
  tracks), and hard disk images with an RDB or a bare DOS volume.
- **File systems:** OFS and FFS, read and written on hard disk partitions
  with 512 byte blocks. DIRCACHE volumes mount read-only. Long-name
  volumes (`DOS\6` and `DOS\7`) are not read yet. A writable Ram Disk, and
  file notification with `StartNotify`.
- **Drives:** DF0: to DF3:, up to eight hard disk partitions as DH0: and
  on, and RAM:.
- **Safety:** a program's files, locks and windows are closed when it
  ends, and the system monitor can end a hung one and free its memory
  ([Resource tracking](Resource-Tracking)).

## Display and input

- **Amiga modes:** Low, High and Super-High Res, plain and laced, PAL and
  NTSC, in up to 256 colours, each scaled to fill the display. The
  Workbench opens in NTSC High Res Laced, 640x400 in 256 colours. HAM and
  Extra-Half-Brite modes are known but not drawn as such yet.
- **HOMBRE modes:** PC and widescreen sizes in 8, 16 and 24-bit with
  square pixels ([Feature tour](Feature-Tour#screen-modes)).
- **Screens:** the depth gadget sends the front screen to the back. A
  quiet screen has no title bar. What a program writes straight into the
  front screen's bitplanes shows too.
- **Fonts:** topaz and Hasklig are built in; Hasklig is antialiased on
  256-colour screens. Fonts on disk open as well.
- **Deep bitmaps:** chunky bitmaps in 256 colours, R5G6B5 and ARGB,
  through graphics.library and cybergraphics.library.
- **Pictures:** picture.datatype is native, with PNG, JPEG and 24-bit ILBM
  datatypes beside it. The Workbench backdrop can be such a picture.
- **Windows:** drag, live resize, depth, close, menus, requesters,
  GimmeZeroZero and super bitmap windows.
- **Gadgets:** Intuition's boolean, string and proportional gadgets, the
  whole GadTools set, and tabs through a native clicktab.gadget.
- **BOOPSI:** rootclass, gadgetclass, buttongclass, propgclass,
  imageclass, frameiclass, sysiclass, icclass, modelclass and pointerclass
  are native. Classes on disk run as 68000 code.
- **The Workbench:** programs can register application windows, icons and
  menu items.
- **Input:** USB or PS/2 keyboard and mouse with wheel. Programs get raw
  and vanilla key events and the built-in American keymap. Typed
  characters follow the Swedish layout. Key repeat is not made yet.
- **Input handlers:** programs and commodities see, change and swallow
  key and mouse events through input.device, so commodity hotkeys work.

## What comes next

- **More programs.** Every library call added lets more software run.
- **More of the Workbench.** View By and Format Disk are still ghosted,
  and the Icons menu works on one icon at a time.
- **More of the 680x0 family.** The translator covers the 68000 today.
- **PowerPC programs and MorphOS interfaces.** A PowerPC translator beside
  the 68k one is planned. Hombre itself stays an x86-64 operating system.
- **More of the Amiga hardware:** the rest of the custom chips and
  expansion boards.
  [What is not modelled yet](Amiga-Hardware#what-is-not-modelled-yet)
  lists what is missing.
- **Real machines.** Most drivers have been tested in QEMU only.
- **Writable floppies.** Floppies stay read-only for now.
- **Native software,** side by side with Amiga programs on the same
  libraries.

## Found something?

Try your favourite program and see how far it gets. The
[Developer notes](Developer-Notes) show how to probe a command and log
every library call it makes. The source is in the
[project repository](https://github.com/adeptum-labs/hombre).
