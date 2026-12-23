# The system, display and input

What lies under the programs: the machine, the libraries, sound, disks,
screens, windows, the keyboard and the mouse.

## The system

- **Memory:** 64 MB chip memory and up to 1914 MB fast memory, all the PC
  can spare, with 32-bit addresses below 2 GB. On a PC with more, the rest
  holds the Ram Disk and disk caches, and programs written for it can have
  [private memory](Private-Memory) there ([more](High-Memory)).
- **Multitasking:** preemptive, in 4 ms time slices, with as many tasks
  and DOS processes as memory allows. Signals, message ports, semaphores,
  devices and software interrupts work across tasks.
- **Several cores:** tasks run side by side, one on each core. `Forbid`,
  `Disable` and the AmigaOS locks still exclude other tasks. See
  [Multiple cores](Multiple-Cores).
- **Native libraries:** exec, dos, intuition, graphics, layers, gadtools,
  icon, workbench, utility, keymap, expansion, mathieeesingbas, version,
  cybergraphics and bsdsocket, with the timer, input, console, audio, scsi
  and trackdisk devices.
  Behind exec.library, ExecBase's library list starts with expansion,
  graphics, layers and intuition, as on Kickstart 1.3, for old programs
  that take the second library after exec for graphics.library.
- **Sound:** audio.device with four Paula-style channels, and Paula's
  registers driven by a program, with their audio interrupts, played
  through Intel HD Audio.
- **Clock:** time and date from the PC's real-time clock.
- **Disk images:** ADF and DMS floppies (uncompressed, SIMPLE and HEAVY2
  tracks), and hard disk images with an RDB or a bare DOS volume.
- **Archives:** LHA and LZX files mount as the volumes `LH0:` and `LZ0:`
  and on, read in place and written to in memory. The LHA methods `-lh2-`,
  `-lh3-` and `-lhx-` are not unpacked. See
  [Archive volumes](Archive-Volumes).
- **File systems:** OFS and FFS, read and written on hard disk partitions
  with 512 byte blocks and on
  [floppy images that can be saved](System-Monitor-Disks#writing-to-floppies),
  which dos `Format` can also format. DIRCACHE volumes mount read-only.
  Long-name
  volumes (`DOS\6` and `DOS\7`) are not read yet. A writable Ram Disk, and
  file notification with `StartNotify`.
- **trackdisk.device:** `TD_CHANGENUM` counts each disk put into or taken
  out of a drive. The extended `ETD_` commands fail with
  `TDERR_DiskChanged` when the count has passed the one in the request, and
  `ETD_READ` returns empty sector labels.
- **Drives:** DF0: to DF3:, up to eight hard disk partitions as DH0: and
  on, and RAM:.
- **Safety:** a program's files, locks and windows are closed when it
  ends, and the system monitor can end a hung one and free its memory
  ([Resource tracking](Resource-Tracking)).

## Display and input

- **Amiga modes:** Low, High and Super-High Res, plain and laced, PAL and
  NTSC, in up to 256 colours, each scaled to fill the display. The machine
  starts as a PAL one, so the default monitor's modes are PAL modes, and
  the Workbench opens in PAL High Res Laced, 640x512 in 256 colours. HAM
  and Extra-Half-Brite modes are known but not drawn as such yet.
- **Chip set limits:** a program's screen in an Amiga mode is as deep as
  the chip set picked on the [Hardware tab](System-Monitor#hardware) could
  show it. OCS and ECS, the default, give 32 colours in Low Res and 16 in
  High Res, and ECS 4 in Super-High Res, which OCS lacks; AGA and Hombre's
  own chip set give 256 in every mode. The Workbench screen has its 256
  colours on every chip set.
- **HOMBRE modes:** PC and widescreen sizes in 8, 16 and 24-bit with
  square pixels ([Preferences](Preferences#screen-modes)).
- **Screens:** the depth gadget sends the front screen to the back. A
  quiet screen has no title bar. A program can open a screen over a bitmap
  of its own. What a program writes straight into the front screen's
  bitplanes shows too. A screen's title bar shows in front of its backdrop
  windows until the program hides it with `ShowTitle`.
  `DisplayAlert` shows an alert alone on a black display, amber when the
  system can recover and red for a dead end. The first press of the left
  or right button ends it and the alert takes all other input meanwhile.
  A recovery alert holds its caller until then: the left button makes
  `DisplayAlert` return TRUE, the right button FALSE. A dead end returns
  FALSE at once. A second alert while one is up returns FALSE.
- **Drawing into a backdrop window:** as on an Amiga, a borderless backdrop
  window on a planar screen of its own draws into the screen's bitmap, so
  what a program writes into the planes of the window's bitmap shows. This
  does not apply on the Workbench screen or a deep screen, to
  GimmeZeroZero and super bitmap windows, or once the screen has screen
  buffers. One limit: where another window, the title bar or a menu covers
  the window, reading through it gives what is on screen there.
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
- **BOOPSI:** rootclass, gadgetclass, buttongclass, propgclass, strgclass,
  imageclass, frameiclass, sysiclass, icclass, modelclass and pointerclass
  are native. Classes on disk run as 68000 code.
- **The Workbench:** programs can register application windows, icons and
  menu items.
- **Input:** USB or PS/2 keyboard and mouse with wheel. Programs get raw
  and vanilla key events and the built-in American keymap. Typed
  characters follow the Swedish layout. A key held down
  repeats, after the delay and at the rate the Input preferences set.
- **Input handlers:** programs and commodities see, change and swallow
  key and mouse events through input.device, so commodity hotkeys work.
