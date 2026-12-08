# System monitor

A program has taken `Forbid` and loops forever. On an Amiga that is the
end of the session. On Hombre, press **F12**: the system monitor opens
over it, shows which task it is, and ends it.

![The system monitor with Workbench selected](images/system-monitor.png)

The monitor runs in the kernel and makes no Amiga library calls, so it
opens over a program that loops or holds `Forbid` or `Disable`, while the
machine runs on behind it. It also swaps floppy disks, picks the theme and
sets the sound volume.

**F12** opens and closes it, as do the close gadget and `Escape` from the
task list. While it is open, the keys and the mouse are the monitor's:
nothing you type reaches the Amiga programs. It works at the
[sad disk](Getting-Started#when-nothing-can-start) too, before any Amiga
system runs: insert a disk into DF0: there and close the monitor, and the
disk starts as if it had been in the drive at power-on.

## What it shows

- **CPU** lists every core, with the load of those that run tasks; the
  others read `off`. A core that sleeps, waits to enter the system or is
  held still by a `Forbid` does not count as busy.
- **MEM** shows free and total `chip` and `fast` memory of the Amiga
  programs, the `kernel` heap, the `free` physical memory no one has
  taken, and the room for translated `code`.
- **Tasks** lists every task with its state, priority, core and share of
  processor time. The share is of one core, so two busy tasks on two cores
  both read 100.
- **The bottom lines** show DF0: to DF3: with the volume in each drive,
  the last disk change, the sound volume and the time since Hombre
  started.

A task is `run` (has a core), `ready` (waits for its turn), `wait` (waits
for a signal, a message or a timer) or `susp` (suspended from the
monitor). **F** marks a task that holds `Forbid`, **D** one that holds
`Disable`, and the row is drawn in the warning colour. While such a task
runs, the tasks it holds still read `run` at 0.0.

## Tasks

Click a task, or move to it with Up and Down. The buttons act on the
selected task.

### A program that hangs

This program has taken `Forbid` and loops, on a machine with one core. No
other task gets a core, yet the monitor opens and names the culprit.

![A looping program that holds Forbid](images/system-monitor-hung.png)

- **Suspend** (`S`) holds a task where it is; **Resume**, the same key,
  lets it go on.
- **End** (`K`) stops the selected program, whatever its state, even one a
  crash has damaged. Its windows close and its memory is given back
  ([Resource tracking](Resource-Tracking)).
- **End** on a shell stops only the command it runs, a whole script
  included, and the shell stays. At the prompt it closes the shell, as
  `EndCLI` does.

Suspend, End and Reboot ask first. **OK** or `Y` goes ahead; `Cancel` or
any other key leaves things as they are.

![The question before a task is ended](images/system-monitor-end.png)

### Inspect

**Inspect**, `Enter` or a double-click shows the registers of a task.

![The registers of Clock](images/system-monitor-inspect.png)

- **D0 to D7, A0 to A7, PC and SR** are the 68000 registers. A `~` before
  the program counter means it is the last one the translator stored, not
  the exact instruction.
- **Native** names the native library call the task is in, here `Wait`.
- **x86 RIP, RSP and RFLAGS** are the processor's own registers for the
  task.

### Reboot

**Reboot** (`R`) restarts Hombre without resetting the machine. It takes a
second or two and does not go through the firmware. The disks in DF0: to
DF3: come back in their drives, and a disk in DF0: is what boots, even
when a hard disk partition would otherwise win. The sound volume stays
too. **Shift+`Y`** at the question resets the whole machine instead, as a
power-on would.

## Cores

![Three busy tasks on three of four cores](images/system-monitor-cores.png)

Tasks run on all cores. **One core**, or `C`, puts them all on core 0, and
the box reads `tasks on core 0 only`. **All cores**, or `C` again, spreads
them. A task that holds `Forbid` or `Disable` moves only once it lets go.
Hombre starts on all cores at every boot.

Use it to find out whether a program fails only because tasks run side by
side ([Multiple cores](Multiple-Cores)).

## Floppy disks

The monitor changes the disks in DF0: to DF3: while Hombre runs. It takes
the images from the [boot medium](Installation#amiga-disks-on-the-medium)
(`BOOT:`), from a [USB stick](#usb-sticks) (`USB0:`) or from a hard disk
partition.

1. Select a drive: click it, or press `Tab` and move with the arrow keys.
2. Press **Insert**, `Enter` or double-click the drive.
3. Pick `BOOT:`, a `USB` volume or a partition, then open drawers down to
   the image. **Up** or `Backspace` goes back one level.
4. Open the `.adf` or `.dms` file.

![Floppy images on a hard disk partition](images/system-monitor-browse.png)

The browser lists drawers, then `.adf` and `.dms` files, up to 256
entries. The status line names the volume once it is in. Close the monitor
and the new disk is on the Workbench. **Eject** (`E`) takes the disk out
of the selected drive; ejecting DF0: asks first.

An image goes in read-only. It must be an ADF, or a DMS archive that
unpacks to a whole disk, of 4 MiB or less. Otherwise the status line says
why: `insert: unknown format`, `insert: DMS unpack failed` and the like.
`disk request waiting: Forbid held` means a task holds `Forbid`: suspend
or end it. `disk request waiting: DOS list locked` clears once the task
that holds the DOS list lets go.

To get images onto a partition, add them when you make the disk with
`mkhdf --add` ([Getting started](Getting-Started#hard-disk-images)), or
copy them inside Hombre.

### USB sticks

A stick with a FAT16 or FAT32 file system shows up in the same list as
`USB0:`, `USB1:` and so on, one name for each FAT volume. Plug it in at
any time: it appears within a second or two and goes when you pull it.
Hombre copies the image into memory, so the stick can come out once the
disk is in the drive.

Up to 4 sticks and 8 volumes are kept. exFAT sticks (most of 64 GB and up)
are not read: format them FAT32. See
[Supported hardware](Supported-Hardware#usb-storage).

### Disks without a file system

Many games keep no AmigaDOS file system on the disk. Such a disk goes into
the drive like any other. As on an Amiga, the Workbench shows an icon such
as `DF1:NDOS` that does not open, `Info` lists the drive as
`Not a DOS disk`, and file calls fail with `ERROR_NOT_A_DOS_DISK`.
`trackdisk.device` still reads the disk.

To start such a disk, put it into DF0: and press **Reboot** and `Y`.
Hombre restarts and runs its
[boot block](Compatibility-and-Status#disks-with-their-own-boot-block).

## Themes

The monitor has two tabs at the right of its title bar, **System Monitor**
and **Settings**; keys `1` and `2` pick them. Settings shows the themes,
each with a small preview. Click one, or step through them with `T` and
`Shift`+`T` on either tab.

![The Settings tab](images/system-monitor-settings.png)

A theme is the look of the whole system: window frames, title bars, the
screen bar, menus, requesters, gadgets and the monitor itself. Open
screens and windows repaint at once. Four themes ship:

- **Hombre**, the default, shown in the other pictures on this page.
- **Workbench 3.1**, the flat bevels and four colours of AmigaOS 3.1.
- **OS4**, with blue striped title bars and rounded tabs.
- **Elementary**, with rounded cards and a blue accent, after elementary
  OS.

<p align="center">
  <img src="images/system-monitor-theme-workbench31.png" alt="The monitor in the Workbench 3.1 theme" width="32%">
  <img src="images/system-monitor-theme-os4.png" alt="The monitor in the OS4 theme" width="32%">
  <img src="images/system-monitor-theme-elementary.png" alt="The monitor in the Elementary theme" width="32%">
</p>

The colours of every theme follow the Palette preferences. Window sizes
and gadget positions are the same in every theme, so programs see no
difference.

The choice is saved in `ENVARC:Sys/monitor.prefs` and read before anything
boots. When `ENVARC:` cannot be written, as on a floppy or at the sad
disk, the monitor says so and the theme lasts until the machine restarts.
A hard disk needs the `Prefs/Env-Archive` drawer.

[Theme engine](Theme-Engine) tells how to add a theme of your own: a
folder with a `theme.json`, and no code.

## Sound volume

The slider on the bottom line is the master volume for everything Hombre
plays. It starts at 40%.

- Drag the knob, click the track, or turn the wheel over the slider.
- `+` and `-` go up and down to the next ten, in every view of the
  monitor.
- **Mute**, a click on the speaker or `M` silences the sound and keeps the
  level; the same again brings it back.

Without a sound card the line reads `no sound card`.

The setting is saved in `ENVARC:Sys/volume.prefs` as one line,
`volume=60` or `volume=60 muted`, under the same conditions as the theme.
**Reboot** hands it to the restarted Hombre in any case.

## Chip set figures

A program that takes the machine over draws on the emulated
[chip set](Amiga-Hardware). While its picture is shown, Hombre measures
what that costs, once a second.

**F11** shows the figures in the black border beside or under the picture,
and hides them again. A picture that fills the screen leaves no border:
open the monitor with **F12** instead, whose **CPU** box then holds them.
The serial log gets a `chipset:` line every second.

- `new` is the program's frame rate: frames with a row that changed.
  `emu` counts the frames the copper emulated, `full` those drawn to their
  last row and `repl` those replaced by the next one before that.
- `draw` and `cop` are the microseconds spent drawing and in the copper.
  `tick` is the longest single run of the display's timer work, and `irq%`
  the share of core 0 spent in its timer interrupt.
- `blt` and `bltt` are the words blitted and the microseconds that took.
- `core` is the core the program's task last ran on.

`make bench-chipset` times the stages of the drawing on the build machine.

## Keys

A click selects a task, an entry or a drive, or presses a button; a
double-click does what `Enter` does. The wheel scrolls the list.

- `F12` opens and closes the monitor. `F11` shows the chip set figures.
- Up and Down select; `Tab` moves between the tasks and the drives.
- `Enter` inspects a task, lists files for a drive, opens or inserts.
- `S` suspends or resumes, `K` ends, `R` reboots, `E` ejects.
- `C` puts the tasks on one core, or on all.
- `+`, `-` and `M` set and mute the sound volume.
- `1` and `2` pick the tab; `T` and `Shift`+`T` pick the theme.
- `Backspace` goes to the parent drawer. `Escape` goes back, and from the
  task list closes the monitor.

## Limits

- Ending a task leaves the semaphores it owns locked, except the
  [system's locks](Multiple-Cores#the-amigaos-locks). Some of what a
  program takes is [not tracked](Resource-Tracking#what-is-not-tracked).
- The Workbench cannot be ended while it runs no program code.
- A program that loops inside the native libraries can be seen, but only
  **Reboot** helps.
- While a task holds `Forbid`, listing files and swapping disks wait until
  it ends or is suspended.
- The task list holds 512 tasks. Further ones are counted but not listed.
- A kernel crash that stops interrupts takes the monitor with it.
