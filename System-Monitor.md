# System monitor

Press **F12** at any time to open the system monitor. It shows what the
machine is doing, stops programs that hang, swaps floppy disks while
Hombre runs and sets the sound volume.

![The system monitor with Workbench selected](images/system-monitor.png)

The monitor runs in the kernel, outside the Amiga system, and makes no Amiga
library calls. That is why it opens even over a program that loops or holds
`Forbid` or `Disable`. The machine keeps running behind it and the numbers
update.

## Opening and closing

- **F12** opens the monitor and closes it again. A click on the close gadget
  closes it too, and so does `Escape` from the task list.
- While it is open, keys and the mouse belong to the monitor. Nothing you
  type reaches the Amiga programs, and nothing stays held down in them.
- The monitor does not open while the display is changing mode.

## What it shows

**CPU** lists every processor core the machine reports, by number. The ones
that run tasks show their load, the others are `off`. A core that waits to
enter the system, that a `Forbid` or `Disable` holds still, or that sleeps
with nothing to run does not count as busy. With more than 32 cores, the
last place says how many more there are. On a machine with several cores
the box also has the [switch between one core and all](#cores).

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
brackets the one it ran on last, and `-` for a task that has not run yet.
The share is of one core, so two busy tasks on two cores both read 100.

| State | Meaning |
|---|---|
| `run` | Has a core. While another task holds `Forbid` or `Disable`, a paused task reads `run` too, at 0.0. |
| `ready` | Waits for its turn. |
| `wait` | Waits for a signal, a message or a timer. |
| `susp` | Suspended from the monitor. |

**F** marks a task that holds `Forbid` and **D** one that holds `Disable`.
Such a row is drawn in the warning colour.

The row of gadgets at the bottom shows DF0: to DF3: with the volume in each
drive. The line under them reports what the last disk change did, holds the
[sound volume](#sound-volume) and shows the time since Hombre started.

## Sound volume

The slider on the bottom line is the master volume for everything Hombre
plays, `audio.device` and the sound hardware alike. It starts at 100% at
every boot and stays as you left it when the monitor closes.

- Drag the knob, or click the track beside it to take a step towards the
  pointer. The wheel over the slider or the level takes a step per notch.
- `+` and `-` go up and down to the next ten. They work in every view of
  the monitor.
- **Mute**, a click on the speaker or `M` silences the sound and keeps the
  level, and the same again brings it back. Changing the level ends a mute
  too.

The waves beside the speaker show the level: none at 0, one up to 50 and two
above that. A cross means muted. The level follows an even slope to the ear,
so 50% plays at a quarter of the full amplitude.

On a machine without a sound card the line reads `no sound card`, and the
keys do nothing.

## Cores

![Three busy tasks on three of four cores](images/system-monitor-cores.png)

Tasks run on all cores. **One core**, or the `C` key, puts them all on core
0, and the box then reads `tasks on core 0 only`:

![The same tasks sharing core 0](images/system-monitor-one-core.png)

**All cores**, or `C` again, spreads them. A task that holds `Forbid` or
`Disable` moves only once it lets go. Hombre starts on all cores at every
boot, and a machine with one core has no such button.

Use the switch to find out whether a program fails only because tasks run
side by side. [Multiple cores](Multiple-Cores) says what programs can
notice there.

## Tasks

Click a task, or move to it with the Up and Down keys. The buttons act on the
selected task.

### Inspect

**Inspect**, `Enter` or a double-click shows the registers of a task.

![The registers of Clock](images/system-monitor-inspect.png)

- **D0 to D7, A0 to A7, PC and SR** are the 68000 registers. A `~` before the
  program counter means it is the last one the translator stored, not the
  exact instruction.
- **Native** names the native library call the task is in, here `Wait`.
- **x86 RIP, RSP and RFLAGS** are the processor's own registers for the task.
  For a task that runs on another core they are from that core's last timer
  tick, at most a millisecond old.

### A program that hangs

This program has taken `Forbid` and loops. The Amiga side is stuck: no other
task gets a core, on any core. The monitor still opens, and shows which task
it is, here on a machine with one core.

![A looping program that holds Forbid](images/system-monitor-hung.png)

On four cores the same looks like this. The task marked **F** keeps core 2,
and the others stand still on theirs.

![A task holding Forbid while the others are paused](images/system-monitor-forbid-cores.png)

### Suspend, resume and end

- **Suspend** (`S`) holds a task where it is. **Resume**, the same key, lets
  it go on.
- **End** (`K`) stops the selected program, whatever state it is in, also
  one a crash has damaged. Its windows close and the memory it took is given
  back. See [Resource tracking](Resource-Tracking).
- **End** on a shell stops only the command it runs, a whole script
  included, and the shell stays. At the prompt it closes the shell, as
  `EndCLI` does. The close gadget of a shell window does the same, once the
  running command is done.
- **Reboot** (`R`) restarts the machine.

Suspend, End and Reboot ask first. Click **OK** or press `Y` to go ahead;
`Cancel` or any other key leaves things as they are.

![The question before a task is ended](images/system-monitor-end.png)

## Floppy disks

The monitor changes the disks in DF0: to DF3: while Hombre runs. The images
come from the hard disk partitions.

1. Select a drive: click it, or press `Tab` and move with the arrow keys.
2. Press **Insert**, `Enter` or double-click the drive.
3. Pick a partition, then open drawers down to the image. **Up** or
   `Backspace` goes back one level.
4. Open the `.adf` or `.dms` file.

![Floppy images on a hard disk partition](images/system-monitor-browse.png)

The browser lists drawers first and then the files ending in `.adf` or
`.dms`, up to 256 entries. Hombre reads the image a piece at a time, so the
machine keeps running, and the status line names the volume when it is in.

![HombreTest in DF1: and Pics in DF2:](images/system-monitor-inserted.png)

Close the monitor and the new disks are on the Workbench.

![The inserted disks on the Workbench](images/system-monitor-workbench.png)

**Eject** (`E`) takes the disk out of the selected drive. Ejecting DF0: asks
first.

An image goes in read-only. It has to be 4 MiB or smaller, an ADF or a DMS
archive, and hold an AmigaDOS volume. The status line says what went wrong:

| Status line | Cause |
|---|---|
| `insert: file larger than 4 MiB` | The file is too large to be a floppy. |
| `insert: empty file` | The file holds nothing. |
| `insert: unknown format` | Neither an ADF nor a DMS archive. |
| `insert: DMS unpack failed` | The archive is damaged. |
| `insert: mount ...` | No AmigaDOS volume on the disk. |
| `insert: no memory` | No room to hold the image. |
| `disk request waiting: Forbid held` | A task holds `Forbid`. Suspend or end it. |
| `disk request waiting: DOS list locked` | A task holds the DOS list. The change happens once it lets go. |

To get images onto a partition, add them when you make the disk with
`mkhdf --add <partition>:<path>=<file>`, or copy them inside Hombre. See
[Getting started](Getting-Started#hard-disks).

## Mouse and keys

A click selects a task, an entry or a drive, or presses a button. A
double-click does what `Enter` does. The wheel scrolls the list; drag the
knob of the scroll bar, or click beside it to move a page. Over the
[volume slider](#sound-volume) the wheel turns the volume instead.

| Key | What it does |
|---|---|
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
| `Y` | Answers a question with yes; any other key is no. |
| `Backspace` | Goes to the parent drawer. |
| `Escape` | Goes back, and from the task list closes the monitor. |

## Limits

- The task list holds 512 tasks. Any further ones are counted but not
  listed.
- Ending a task leaves the semaphores it owns locked, except the
  [system's locks](Multiple-Cores#the-amigaos-locks), which are given back.
  Some of what a program takes is
  [not tracked](Resource-Tracking#what-is-not-tracked).
- The Workbench cannot be ended while it runs no program code.
- A program that loops inside the native libraries can be seen, but only
  **Reboot** helps.
- With several cores the monitor reads while no other core is inside the
  system. If a core other than core 0 stays there for half a second, the
  monitor goes on to update the processor load, the tasks and their cores,
  and **End** reaches the task that stays. The memory and drive figures stand
  still until it comes out, and **Inspect** does not update.
- While a task holds `Forbid`, listing files and swapping disks wait until it
  ends or is suspended.
- A crash of the kernel itself that stops interrupts takes the monitor with
  it.
