# System screen

A program has taken `Forbid` and loops forever. On an Amiga that is the
end of the session. On Hombre, press **F12**: the System screen opens
over it. Its **System Monitor** tab shows which task it is, and ends it.
The other tabs are [Settings](System-Monitor-Settings),
[Network](Networking), [Hardware](#hardware) and
[Disks](System-Monitor-Disks#archives).

![The system monitor with Workbench selected](images/system-monitor.png)

The monitor runs in the kernel and makes no Amiga library calls, so it
opens over a program that loops or holds `Forbid` or `Disable`, while the
machine runs on behind it. It also swaps floppy disks, picks the theme and
sets the sound volume; see
[the pages for those](#disks-themes-volume-and-figures).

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
  On a PC with [memory above 2 GB](High-Memory), the pool counts as taken
  there, however little of it is in use.
- **Tasks** lists every task with its flags, state, priority, core and
  share of processor time. The share is of one core, so two busy tasks
  on two cores both read 100.
- **The bottom lines** show DF0: to DF3: with the volume in each drive,
  the last disk change, the sound volume and the time since Hombre
  started.

A task is `run` (has a core), `ready` (waits for its turn), `wait` (waits
for a signal, a message or a timer) or `susp` (suspended from the
monitor). The **flags** column stands before the state and holds the
marks, left-aligned and blank for a task that has none. **F** marks a task
that holds `Forbid`, **D** one that holds `Disable`, and the row is drawn
in the warning colour. While such a task
runs, the tasks it holds still read `run` at 0.0. **H** marks a program
that has taken the machine over, with its own interrupts and display. It
holds `Forbid` as such programs do, so its flags read `FH`, and its row is
not drawn in the warning colour.

## Tasks

Click a task, or move to it with Up and Down. The buttons act on the
selected task.

### A program that hangs

This program has taken `Forbid` and loops, on a machine with one core. No
other task gets a core, yet the monitor opens and names the culprit.

![A looping program that holds Forbid](images/system-monitor-hung.png)

On four cores, the task marked **F** keeps core 0 and the others stand
still on theirs.

![A task holding Forbid while the others are paused](images/system-monitor-forbid-cores.png)

- **Suspend** (`S`) holds a task where it is; **Resume**, the same key,
  lets it go on.
- **End** (`K`) stops the selected program, whatever its state, even one a
  crash has damaged. Its windows close and its memory is given back
  ([Resource tracking](Resource-Tracking)).
- **End** on a shell stops only the command it runs, a whole script
  included, and the shell stays. At the prompt it closes the shell, as
  `EndCLI` does. So does a shell window's close gadget, once the running
  command is done.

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
  task. For a task on another core they come from that core's last timer
  tick, at most a millisecond old.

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
the box reads `tasks on core 0 only`:

![The same tasks sharing core 0](images/system-monitor-one-core.png)

**All cores**, or `C` again, spreads them. A task that holds `Forbid` or
`Disable` moves only once it lets go. Hombre starts on all cores at every
boot, and a machine with one core has no such button.

Use it to find out whether a program fails only because tasks run side by
side ([Multiple cores](Multiple-Cores)).

## Disks, themes, volume and figures

The rest of what the monitor does is on pages of its own:

- [Floppy disks and USB sticks](System-Monitor-Disks): put an `.adf`,
  `.adz` or `.dms` image into DF0: to DF3: from the boot medium, a USB
  stick or a hard disk partition, eject it, and start a disk that has no
  file system. The **Disks** tab lists the drives and mounts `.lha` and
  `.lzx` files as [archive volumes](Archive-Volumes).
- [Themes and sound volume](System-Monitor-Settings): the **Settings** tab
  with the four themes, and the volume slider on the bottom line.
- [Chip set figures](System-Monitor-Chip-Set-Figures): what **F11** shows
  while a program draws on the emulated chips.

## Hardware

The **Hardware** tab picks the processor and chip set programs find,
whether programs run at maximum speed, the speed of the floppy
drives, and whether keys work as a joystick.

![The Hardware tab](images/system-hardware-tab.png)

- **Processor:** 68000, 68020 or Auto. Auto gives a boot block disk a
  68000 and AmigaDOS a 68020.
- **Maximum speed:** a tick beside the processor buttons, off by default,
  with the caption under them
  `Off: A500 (68000) or A1200 (68020) speed for programs that take
  over the machine. On: no limit. Takes effect at once.` Off, a program that has
  [taken the machine over](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over)
  (a boot block disk, or a program started from AmigaDOS that runs its own
  copper list or has taken the interrupts) runs at the
  [speed of the real processor](Processor-Speed): a 68000 at 7.09 MHz as
  in a PAL A500 (7.16 MHz NTSC), a 68020 at 14.19 MHz as in a PAL A1200
  (14.32 MHz NTSC). Demos and games that time their pictures by the work
  they do show them for as long as on the real machine. Ticked, the
  processor's clock no longer limits it; code in chip RAM still waits
  for the chip bus. The Workbench, the shell and programs that leave
  the machine to the system always run at full speed.
  The one tick holds for whichever processor runs, Auto's pick too. It
  applies at once, in both directions, while a program runs: ticking it
  releases the program from the processor's clock on the spot, and
  unticking it paces the program again from then on, with no restart. The
  processor, chip set and floppy speed still apply at the next start.
- **Chip set:** OCS, ECS, AGA or Hombre. ECS is the default. Each one has
  all that the one before it has. A program that writes the chip
  registers finds the chips picked here: with AGA the palette of 256
  colours in 24 bits, seven and eight planes, HAM8, the wide sprites and
  the rest of [what is modelled](Compatibility-and-Status-Amiga-Hardware).
  Screens in Amiga display modes keep to what the chip set can show; the
  Workbench screen and the HOMBRE modes do not. Hombre reports itself to
  programs as AGA, and for now it is AGA.
- **Floppy speed:** Normal or Turbo, Turbo by default. Turbo turns a disk
  6 times faster than a real drive, so a loader finishes sooner. Normal is
  the real drive speed, for the loaders and copy protections that rely on
  real timing. See [floppy speed](Amiga-Hardware-Custom-Chips#floppy-speed).
- **Running now:** under the floppy group, once a session runs: the
  processor, chip set and floppy speed it started with, and a line
  `Processor speed: about 7.1 MHz as a 68000`, the speed the 68k code really
  ran at over the last seconds. A paced program shows about 7.1 (68000) or
  14.2 MHz (68020); one that runs unpaced shows what the PC gives it, some
  hundreds of MHz. It reads `idle` while nothing runs. Both lines follow the
  Maximum speed tick as soon as it changes: the first line ends in
  `, maximum speed`, `, A500 speed` or `, A1200 speed` as the tick
  stands, and the figure starts afresh and shows again after about a
  second. See
  [the speed shown](Processor-Speed#the-speed-shown).
- **Keyboard joystick:** On or Off, On by default. When on, the cursor
  keys, Space and Right Ctrl are the joystick in port 2 for a
  [program that has taken the machine](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over).
  Once it reads the joystick, they are the joystick alone and are no longer
  sent to it as keys. When off, they are only keys of the keyboard and port
  2 is idle.

Each group is tagged with when its choice applies. Chip set and floppy
speed say **At the next start**: reboot, or start a boot block disk. The
Processor group says **CPU: next start. Max speed: at once** while a
session runs: the processor buttons apply at the next start, only the
Maximum speed tick applies at once; before a session starts it says **At
the next start**. The keyboard joystick says **At once**. Under the groups,
a line says `Maximum speed: at once. Rest after a reboot: R on the System
Monitor tab.`

Changing the tick while a session runs writes the same line the start
writes, `m68k: speed maximum`, `m68k: speed of an A500` or `m68k: speed of an
A1200`, to the serial log, after `monitor: hardware ... maxspeed=on` or
`off`.

The choices are kept over a restart. They are saved in `HOMBRE.CFG` on the
boot volume as the entry `monitor.hardware`, such as
`cpu=auto chipset=ecs floppy=turbo joystick=on maxspeed=off`
([where the choices are kept](System-Monitor-Settings#where-the-choices-are-kept)).
A value without `floppy=` means Turbo, one without `joystick=` means On,
one without `maxspeed=` means off, and the old words `max68000=` and
`max68020=` of older files are still read: either one `on` means on.

## Keys

A click selects a task, an entry or a drive, or presses a button; a
double-click does what `Enter` does. The wheel scrolls the list.

- `F12` opens and closes the monitor. `F11` shows the chip set figures.
- Up and Down select; `Tab` moves between the tasks and the drives.
- `Enter` inspects a task, lists files for a drive, opens or inserts.
- `S` suspends or resumes, `K` ends, `R` reboots, `E` ejects.
- `C` puts the tasks on one core, or on all.
- `+`, `-` and `M` set and mute the sound volume.
- `1` to `5` pick the tab; `T` and `Shift`+`T` pick the theme.
- On the Disks tab, Up, Down, `PgUp`, `PgDn`, `Home` and `End` select a
  drive or an archive, `Enter` or `Insert` opens the browser for it, and
  `E` ejects the disk or unmounts the archive.
- On the Hardware tab, `p` and `Shift`+`p` or Right and Left step the
  processor, `s` ticks and unticks Maximum speed, `c` and `Shift`+`c` or
  Down and Up the chip set, `f` or `F` flips the floppy speed, and `j` or
  `J` the keyboard joystick.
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
- When the kernel itself fails, every task stops for good. F12 still opens
  the monitor, which says **STOPPED** and why in place of the tasks
  ([After a crash](Development-Link#after-a-crash)). **Reboot** starts
  Hombre again and `Escape` shows the boot log; nothing can be inserted.
  `Ctrl+Alt+Del` resets the machine without the monitor.
