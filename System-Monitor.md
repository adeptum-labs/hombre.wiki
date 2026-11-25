# System monitor

Press **F12** at any time to open the system monitor. It shows what the
machine is doing, stops programs that hang and swaps floppy disks while
Hombre runs.

![The system monitor with Clock selected](images/system-monitor.png)

The monitor runs in the kernel, outside the Amiga system. It makes no Amiga
library calls for what it shows: it reads the kernel's own structures and
draws straight onto the display with the kernel's font. That is why it opens
even over a program that loops or holds `Forbid` or `Disable`. The machine
keeps running behind it and the numbers update.

## Opening and closing

- **F12** opens the monitor and closes it again. A click on the close gadget
  closes it too, and so does `Escape` from the task list.
- While it is open, keys and the mouse belong to the monitor. Nothing you
  type reaches the Amiga programs, and nothing stays held down in them.
- The monitor does not open while the display is changing mode.

## What it shows

**CPU** lists every processor core the machine reports, by number. Hombre
runs on the first one, so that one shows its load and the others are `off`.
With more cores than fit, the last place says how many more there are.

**MEM** shows, left to right and top to bottom:

| Value | Meaning |
|---|---|
| `chip` | Free and total chip memory of the Amiga programs. |
| `fast` | Free and total fast memory of the Amiga programs. |
| `kernel` | Used and total memory of the kernel heap. |
| `free` | Physical memory no one has taken. |
| `code` | Used and total room for translated 68000 code. |

**Tasks** lists every task with its state, priority and share of processor
time.

| State | Meaning |
|---|---|
| `run` | Has the processor. |
| `ready` | Waits for its turn. |
| `wait` | Waits for a signal, a message or a timer. |
| `susp` | Suspended from the monitor. |

**F** marks a task that holds `Forbid` and **D** one that holds `Disable`.
Such a row is drawn in the warning colour.

The row of gadgets at the bottom shows DF0: to DF3: with the volume in each
drive. The line under them reports what the last disk change did, and the
time since Hombre started.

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

### A program that hangs

This program has taken `Forbid` and loops. The Amiga side is stuck: no other
task gets the processor. The monitor still opens, and shows which task it is.

![A looping program that holds Forbid](images/system-monitor-hung.png)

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

To get images onto a partition, add them when you make the disk with
`mkhdf --add <partition>:<path>=<file>`, or copy them inside Hombre. See
[Getting started](Getting-Started#hard-disks).

## Mouse and keys

The monitor uses the system's mouse pointer, the one Pointer Preferences set.

| Mouse | What it does |
|---|---|
| Click | Selects a task, an entry or a drive, or presses a button. |
| Double-click | Inspects a task, lists the files for a drive, opens a drawer or inserts a file. |
| Wheel | Scrolls the list. |
| Scroll bar | Drag the knob, or click beside it to move a page. |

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
| `Y` | Answers a question with yes; any other key is no. |
| `Backspace` | Goes to the parent drawer. |
| `Escape` | Goes back, and from the task list closes the monitor. |

## Limits

- Ending a task leaves the semaphores it owns locked. Some of what a
  program takes is [not tracked](Resource-Tracking#what-is-not-tracked).
- The Workbench cannot be ended while it runs no program code.
- A program that loops inside the native libraries can be seen, but only
  **Reboot** helps.
- While a task holds `Forbid`, listing files and swapping disks wait until it
  ends or is suspended.
- An inserted image is read-only.
- A crash of the kernel itself that stops interrupts takes the monitor with
  it.
