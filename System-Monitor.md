# System monitor

A program has taken `Forbid` and loops forever. On an Amiga that is the end
of the session. On Hombre, press **F12**: the system monitor opens over it,
shows which task it is, and ends it. It also picks the system's
[theme](#themes).

![The system monitor with Workbench selected](images/system-monitor.png)

The monitor runs in the kernel and makes no Amiga library calls, so it
opens over a program that loops or holds `Forbid` or `Disable`, while the
machine runs on behind it. It also swaps floppy disks and sets the sound
volume.

## Opening and closing

**F12** opens and closes the monitor, as do the close gadget and `Escape`
from the task list. While it is open, the keys and the mouse are the
monitor's: nothing you type reaches the Amiga programs, and nothing stays
held down in them. It does not open while the display is changing mode.

## At the sad disk

F12 also works while nothing can boot, before any Amiga system runs. The
task list is empty and the memory counts are zero. Insert a disk into DF0:
from a hard disk partition and close the monitor: a disk with a volume or
a boot block of its own then starts as if it had been in the drive at
power-on.

## What it shows

**CPU** lists every processor core the machine reports. Those that run
tasks show their load, the others read `off`. A core that waits to enter
the system, that a `Forbid` or `Disable` holds still, that sleeps with
nothing to run, or that halts in a program's
[wait loop](Multiple-Cores#a-program-that-waits-in-a-loop) does not count as
busy. Beyond 32 cores, the last place
says how many more there are. With several cores the box also holds the
[switch between one core and all](#cores).

**MEM** shows, left to right and top to bottom:

| Value | Meaning |
|---|---|
| `chip` | Free and total chip memory of the Amiga programs. |
| `fast` | Free and total fast memory of the Amiga programs. |
| `kernel` | Used and total memory of the kernel heap. |
| `free` | Physical memory no one has taken. |
| `code` | Used and total room for translated 68000 code. |

**Tasks** lists every task with its state, priority, core and share of
processor time. The `core` column holds the core a task runs on, in
brackets the one it ran on last, or `-` for a task that has not run yet.
The share is of one core, so two busy tasks on two cores both read 100.

| State | Meaning |
|---|---|
| `run` | Has a core. While another task holds `Forbid` or `Disable`, a paused task reads `run` too, at 0.0. |
| `ready` | Waits for its turn. |
| `wait` | Waits for a signal, a message or a timer. |
| `susp` | Suspended from the monitor. |

**F** marks a task that holds `Forbid`, **D** one that holds `Disable`,
and the row is drawn in the warning colour.

Along the bottom are DF0: to DF3: with the volume in each drive, and a
line with the last disk change, the [sound volume](#sound-volume) and the
time since Hombre started.

## Themes

The monitor has two tabs at the right of its title bar, **System Monitor**
and **Settings**; keys `1` and `2` pick them. Settings shows the themes, each
with a small preview, four to a page; with more than four, `<` and `>`
buttons turn the pages. Click a preview, or step through the themes with
`T` and `Shift`+`T`, which work on both tabs.

![The Settings tab](images/system-monitor-settings.png)

A theme is the look of the whole system: window frames, title bars, the
screen bar, menus, requesters, gadgets and the monitor itself. Open
screens and windows repaint at once.

| Theme | Look |
|---|---|
| Hombre | The default, shown in the other pictures on this page. |
| Workbench 3.1 | The flat bevels and four colours of AmigaOS 3.1. |
| OS4 | Blue striped title bars, rounded tabs and smoothed text in the monitor. |
| Elementary | Rounded cards and a blue accent, after elementary OS. |

![The monitor in the Workbench 3.1 theme](images/system-monitor-theme-workbench31.png)

![The monitor in the OS4 theme](images/system-monitor-theme-os4.png)

![The monitor in the Elementary theme](images/system-monitor-theme-elementary.png)

The colours of every theme follow the Palette preferences. Where a chosen
colour would make text unreadable, the theme picks a contrasting one.

A screen of fewer than five bitplanes keeps the classic look in every
theme. Window sizes and gadget positions are the same in every theme, so
programs see no difference.

[Theme engine](Theme-Engine) tells how themes are built and how to add
one of your own: a folder with a `theme.json`, and no code.

### Where the choice is kept

The theme is written to `ENV:Sys/monitor.prefs` and
`ENVARC:Sys/monitor.prefs`. At the next start it is read from the disk
before anything boots, so the sad disk shows it too. When `ENVARC:` cannot
be written, as on a floppy or at the sad disk, the monitor says
`Theme cannot be saved: ENVARC: is not available` and the theme lasts
until the machine restarts. A hard disk needs the `Prefs/Env-Archive`
drawer.

## Sound volume

The slider on the bottom line is the master volume for everything Hombre
plays, `audio.device` and the sound hardware alike. It starts at 40% and
stays where you leave it, also across restarts.

- Drag the knob, or click the track to step towards the pointer. The wheel
  over the slider or the level steps once per notch.
- `+` and `-` go up and down to the next ten, in every view of the
  monitor.
- **Mute**, a click on the speaker or `M` silences the sound and keeps the
  level; the same again brings it back, and so does changing the level.

The waves beside the speaker show the level: none at 0, one up to 50, two
above, a cross when muted. The level follows an even slope to the ear, so
50% plays at a quarter of full amplitude. Without a sound card the line
reads `no sound card` and the keys do nothing.

### What is kept

**Reboot** hands the level and the mute to the restarted Hombre, from a
boot block game too.

To last over a power-off or a reset of the machine, the setting is saved
to `ENV:Sys/volume.prefs` and `ENVARC:Sys/volume.prefs` about a second
after the last change. The file is one line, `volume=60`, or
`volume=60 muted`. As with the theme, a hard disk needs the
`Prefs/Env-Archive` drawer. On a floppy that cannot be written, nothing
is saved and the serial log says so once. A boot block game saves nothing.

At start Hombre takes the first of these:

1. the setting a **Reboot** handed on,
2. the saved `volume.prefs`,
3. 40%, not muted.

The file is read from the disk the system starts from. When a boot block
starts or nothing can boot, the first hard disk partition that has it is
used, then the first floppy. A file whose first line is not of that form
counts as missing.

## Cores

![Three busy tasks on three of four cores](images/system-monitor-cores.png)

Tasks run on all cores. **One core**, or `C`, puts them all on core 0, and
the box reads `tasks on core 0 only`:

![The same tasks sharing core 0](images/system-monitor-one-core.png)

**All cores**, or `C` again, spreads them. A task that holds `Forbid` or
`Disable` moves only once it lets go. Hombre starts on all cores at every
boot, and a machine with one core has no such button.

Use it to find out whether a program fails only because tasks run side
by side ([Multiple cores](Multiple-Cores)).

## Tasks

Click a task, or move to it with Up and Down. The buttons act on the
selected task.

### Inspect

**Inspect**, `Enter` or a double-click shows the registers of a task.

![The registers of Clock](images/system-monitor-inspect.png)

- **D0 to D7, A0 to A7, PC and SR** are the 68000 registers. A `~` before
  the program counter means it is the last one the translator stored, not
  the exact instruction.
- **Native** names the native library call the task is in, here `Wait`.
- **x86 RIP, RSP and RFLAGS** are the processor's own registers for the
  task. For a task on another core they come from that core's last timer
  tick, at most a millisecond old.

### A program that hangs

This program has taken `Forbid` and loops, on a machine with one core. No
other task gets a core, yet the monitor opens and names the culprit.

![A looping program that holds Forbid](images/system-monitor-hung.png)

On four cores, the task marked **F** keeps core 2 and the others stand
still on theirs.

![A task holding Forbid while the others are paused](images/system-monitor-forbid-cores.png)

### Suspend, resume and end

- **Suspend** (`S`) holds a task where it is; **Resume**, the same key,
  lets it go on.
- **End** (`K`) stops the selected program, whatever its state, even one a
  crash has damaged. Its windows close and its memory is given back
  ([Resource tracking](Resource-Tracking)).
- **End** on a shell stops only the command it runs, a whole script
  included, and the shell stays. At the prompt it closes the shell, as
  `EndCLI` does. So does a shell window's close gadget, once the running
  command is done.
- **Reboot** (`R`) restarts Hombre without resetting the machine. The kernel
  stops the hardware it uses and starts again from the copy of itself the
  loader kept in memory, so it takes a second or two and does not go
  through the firmware. The disks in DF0: to DF3: come back in their
  drives, and a disk in DF0: is what boots, even when a hard disk
  partition would otherwise win. The [sound volume](#sound-volume) stays
  too. **Shift+`Y`** at the question resets the
  whole machine instead, as a power-on would.

Suspend, End and Reboot ask first. **OK** or `Y` goes ahead; `Cancel` or
any other key leaves things as they are.

![The question before a task is ended](images/system-monitor-end.png)

## Floppy disks

The monitor changes the disks in DF0: to DF3: while Hombre runs, taking
the images from the [boot medium](Installation#amiga-disks-on-the-medium)
(`BOOT:`), from a [USB stick](#usb-sticks) (`USB0:`) or from the hard disk
partitions.

1. Select a drive: click it, or press `Tab` and move with the arrow keys.
2. Press **Insert**, `Enter` or double-click the drive.
3. Pick `BOOT:`, a `USB` volume or a partition, then open drawers down to the image. **Up** or
   `Backspace` goes back one level.
4. Open the `.adf` or `.dms` file.

![Floppy images on a hard disk partition](images/system-monitor-browse.png)

The browser lists drawers, then `.adf` and `.dms` files, up to 256
entries. Hombre reads the image a piece at a time while the machine runs
on, and the status line names the volume once it is in.

![HombreTest in DF1: and Pics in DF2:](images/system-monitor-inserted.png)

### Disks without a file system

Many games load their data themselves and keep no AmigaDOS file system on
the disk, or only a `DOS` boot block with no usable root block behind it.
Such a disk goes into the drive like any other. As on an Amiga:

- The Workbench shows an icon named after the drive, such as `DF1:NDOS`.
  It does not open.
- The monitor shows `NDOS` for the drive.
- `Info` lists the drive as `Not a DOS disk`. A packet that asks the drive
  about its disk gets `ID_NOT_REALLY_DOS`.
- Opening, listing or writing a file on it fails with
  `ERROR_NOT_A_DOS_DISK`.
- `trackdisk.device` and the floppy drive model read the disk, and
  [restarting with it in DF0:](#restarting-with-a-disk-in-df0) runs its
  boot block.

The disk cannot be formatted: floppies are read-only.

### USB sticks

A stick with a FAT16 or FAT32 file system (MBR, GPT or no partition table)
shows up in the same list as `USB0:`, `USB1:` and so on, one name for each
FAT volume, lowest free number first. Plug it in at any time: it appears
within a second or two and goes when you pull it. Drawers work as on a hard
disk, and only `.adf` and `.dms` files of 1 byte to 4 MiB are listed.
Hombre copies the image into memory, so the stick can come out once the disk
is in the drive. An insert that is still reading when the stick is pulled
stops with an error, and an image already in the drive stays.

Up to 4 sticks and 8 volumes are kept. exFAT sticks (most of 64 GB and up)
are not read: format them FAT32. A stick that holds an Amiga RDB present at
boot is also a hard disk like any other. See
[Supported hardware](Supported-Hardware#usb-storage).

### Restarting with a disk in DF0:

Put the disk into DF0: from `BOOT:` or a stick, then press **Reboot** and
`Y`. Hombre restarts and boots from that disk. Several drives are kept
too. A disk that came from `BOOT:` or a stick, or from a hard disk
partition, is carried across; an image read from the drive's own device is
read again by the new start.

Close the monitor and the new disks are on the Workbench.

![The inserted disks on the Workbench](images/system-monitor-workbench.png)

**Eject** (`E`) takes the disk out of the selected drive. Ejecting DF0:
asks first.

An image goes in read-only. It must be an ADF, or a DMS archive of 4 MiB or
less that unpacks to a whole disk. It need not hold an AmigaDOS file system:
see [Disks without a file system](#disks-without-a-file-system). The status
line says what went wrong:

| Status line | Cause |
|---|---|
| `insert: file larger than 4 MiB` | Too large to be a floppy. |
| `insert: empty file` | The file holds nothing. |
| `insert: unknown format` | Neither an ADF nor a DMS archive. |
| `insert: DMS unpack failed` | The archive is damaged. |
| `insert: mount not a floppy image size` | The archive does not unpack to the size of a floppy. |
| `insert: no memory` | No room to hold the image. |
| `disk request waiting: Forbid held` | A task holds `Forbid`. Suspend or end it. |
| `disk request waiting: DOS list locked` | A task holds the DOS list. The change happens once it lets go. |

To get images onto a partition, add them when you make the disk with
`mkhdf --add <partition>:<path>=<file>`, or copy them inside Hombre
([Getting started](Getting-Started#hard-disks)).

## Chip set figures

A program that takes the machine over draws on the emulated chip set.
While its picture is shown, Hombre measures what that costs, once a
second.

**F11** draws the figures in the black border right of the picture, or
under it where the sides are too narrow, and hides them again. They are
off at start. A picture that fills the screen leaves no border: open the
monitor with **F12** instead. Its **CPU** title line gives the frames a
second and the drawing time, and with up to six cores the rest stands
below the cores. The monitor keeps the last whole second before it
opened. The serial log gets a `chipset:` line every second.

| Column | Serial log | Meaning, per second |
|---|---|---|
| `new` | `new` | Frames with a row that changed: the program's frame rate. |
| `emu` | `frames` | Frames the copper emulated. |
| `full` | `full` | Frames drawn to their last row. |
| `repl` | `replaced` | Frames replaced by the next one before that. |
| `rows` | `rows` | Rows stored. |
| `px` | `px` | Screen pixels stored. |
| `draw` | `draw` | Microseconds spent drawing. |
| `cop` | `copper` | Microseconds in the copper and the bitplane fetches. |
| `tick` | `tick` | Longest single run of the display's timer work, in us. |
| `irq%` | `irq` | Share of core 0 spent in its timer interrupt. |
| `blt` | `blit`, `w` | Words blitted. |
| `bltt` | `blit`, `us` | Microseconds blitting. |
| `vpos` | `vpos` | Reads of `VPOSR` and `VHPOSR`. |
| not shown | `late`, `us` | [Wait loop](Multiple-Cores#a-program-that-waits-in-a-loop) halts that ended after the moment they waited for, and the longest delay in us. |
| `core` | `core` | Core the program's task last ran on. |
| `wide`, `high` | `320x256` | Window shown, in low resolution pixels and lines. |
| `hres` | `hires`, `lores` | 1 for a high resolution picture. |

A border too narrow for a name and its value on one line puts the value
under the name, and shortens large ones with `k` or `M`.

The frames that changed are told from the rows the drawing looked at, so
a high `repl` can make `new` low. `draw` and `tick` are time on core 0.
`copper` and `blit` include work on the program's own core.

`make bench-chipset` times the stages of the drawing on the build
machine, into ordinary memory rather than video memory.

## Mouse and keys

A click selects a task, an entry or a drive, or presses a button; a
double-click does what `Enter` does. The wheel scrolls the list, or turns
the volume over the [volume slider](#sound-volume). Drag the scroll bar's
knob, or click beside it to move a page.

| Key | What it does |
|---|---|
| `F11` | Shows or hides the [chip set figures](#chip-set-figures) beside a program's picture. |
| `F12` | Opens and closes the monitor. |
| Up, Down | Selects a task, an entry or a drive. |
| `Tab` | Moves between the tasks and the drives. |
| `Enter` | Inspects a task, lists files for a drive, opens or inserts. |
| `S` | Suspends or resumes the task. |
| `K` | Ends the task. |
| `E` | Ejects the disk in the selected drive. |
| `R` | Reboots. |
| `C` | Puts the tasks on one core, or on all. |
| `+`, `-` | Turns the sound volume up or down. |
| `M` | Mutes the sound, or brings it back. |
| `1`, `2` | Shows the System Monitor or the Settings tab. |
| `T`, `Shift`+`T` | Picks the next theme, or the one before. |
| `Y` | Answers a question with yes; any other key is no. |
| `Backspace` | Goes to the parent drawer. |
| `Escape` | Goes back, and from the task list closes the monitor. |

## Limits

- The task list holds 512 tasks. Further ones are counted but not listed.
- Ending a task leaves the semaphores it owns locked, except the
  [system's locks](Multiple-Cores#the-amigaos-locks), which are given back.
  Some of what a program takes is
  [not tracked](Resource-Tracking#what-is-not-tracked).
- The Workbench cannot be ended while it runs no program code.
- A program that loops inside the native libraries can be seen, but only
  **Reboot** helps.
- With several cores the monitor reads while no other core is inside the
  system. If a core other than core 0 stays there for half a second, the
  monitor still updates the processor load, the tasks and their cores, and
  **End** reaches the task that stays. The memory and drive figures stand
  still until it comes out, and **Inspect** does not update.
- While a task holds `Forbid`, listing files and swapping disks wait until
  it ends or is suspended.
- A kernel crash that stops interrupts takes the monitor with it.

## Next

[Resource tracking](Resource-Tracking) shows what **End** gives back, to
the byte.
