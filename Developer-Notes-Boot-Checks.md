# Boot checks

The boot checks start the whole system in QEMU without a window and read
what it says on the serial port. The [developer notes](Developer-Notes)
cover the host tests and the other tools.

```sh
make check
```

Boots the image headless and verifies the messages on the serial port:
each boot must show every expected marker. `make check` needs `socat` for
the boots that type on the USB keyboard.

It runs the groups below, one after another, and then `check-audio`,
`check-failsafe` and other checks of one area each. Every one of them is a
target of its own, so after a failure `make check-disks`, for example, runs
that group alone. Two of them cannot run at once in the same tree, as every
boot writes `build/serial.log`.

| Target | What it boots |
|---|---|
| `check-boot` | good, damaged and missing disks, and restarts |
| `check-disks` | hard disks on each bus, and disk images picked from one |
| `check-shell` | the shell's line editor, commands and scrollback |
| `check-monitor` | the system monitor on running, waiting and crashed programs |
| `check-tasks` | tasks, timers and background programs |
| `check-input` | the mouse, windows moved by it and input.device |
| `check-chips` | chip interrupts, copper lists and direct drawing |
| `check-loadwb` | Workbench started from the shell, and what it starts |

The main boot attaches the generated [test disk](#the-test-disk), with
neither a USB nor a PS/2 controller. It verifies the volume, the root
directory and the startup sequence read from it, and that the shell runs
that `S:Startup-Sequence`. A second boot puts the test disk in DF0: and
DF1: with the other drives empty.

Further boots type at the shell and move the mouse:

- commands, an unknown command and the Swedish letters å, ä and ö;
- the builtins, command history and line editing;
- mouse events, and dragging and resizing a window;
- preemptive tasks, signals and a task that faults;
- timer.device and `Delay`;
- `Run` with a background command, and `NewShell`;
- `LoadWB`, the Workbench and a program started from its icon;
- shell scrollback with the keyboard and the mouse wheel;
- hard disks: the test disk as a partition beside the floppy, then booting
  from it alone, writing a file from the shell and reading it back on the
  host with `adftool`. The same boot runs with the disk on SATA, on IDE, on NVMe,
  on NVMe with 4096 byte sectors, and in a GPT partition of a 4096 byte
  sector NVMe disk;
- a 24-bit screen through cybergraphics.library (`cgxtest`);
- input handlers that change and swallow keys (`inputtest`);
- the system monitor: opening and closing it, inspecting, suspending and
  ending a program that loops under `Forbid`, ending programs that damaged
  their task or left a timer request pending (`crashtest`), browsing for,
  inserting and ejecting a floppy, and rebooting.

It also boots the hard cases: a drive filled with zero bytes, a test disk
with a corrupt track, a machine without a disk, a boot with the kernel
missing, a boot without a framebuffer, and kernels that trigger a page
fault, a double fault, an unexpected interrupt and a task stack overflow
onto its guard page, on purpose. After each of these failures the
[monitor](System-Monitor#limits) must still open on F12, say what failed
and reboot (`check-failsafe`).

Every boot runs `tools/boot_check.sh`. `--keys` types at the shell and
`--mouse` sends QEMU monitor commands, separated by `;`, once a marker of
your choice shows; a `screendump <file>.ppm` among them saves the screen at
that moment. `--smp <n>` sets the number of cores and `--no-ps2` leaves out
the PS/2 controller. The head of the script describes every option.

## Development link

```sh
make check-devlink-tool
make check-devlink
make check-devlink-shot
```

`check-devlink-tool` runs the PC tool's own tests against the published
protocol vectors. `check-devlink` pairs a PC over QEMU's user networking
and drives the link: programs, floppy images, archives, the log, kernels,
and a machine stopped by a failure.

`check-devlink-shot` takes `devlink.py shot` of the sad disk, the F12
monitor, a running chip set program on one and four cores, a stopped
machine and a 1440x900 Workbench, each against QEMU's own screendump of
the same moment. At the sad disk it also checks that the shot does not
start the system. Three tools make that possible:

- `boot_check.sh --qmp` opens a QMP socket, which the `--run-after`
  commands reach as `$BOOT_CHECK_QMP`. The HMP socket allows one client and
  `boot_check.sh` holds it.
- `tools/qmp_screendump.py FILE.ppm` asks QEMU through that socket for a
  screendump.
- `tools/shot_compare.py SHOT.png DUMP.ppm` compares the PNG with the dump
  pixel by pixel. `--max-differ` sets the fraction that may differ, for
  pictures that move between the two, and `--has RRGGBB` a colour that must
  occur.

## Several cores

```sh
make check CORES=1
make check-smp
make check-mp
```

`make check` and the checks that boot real disks give the machine four
cores; `CORES=<n>` gives it another number, unless a boot names a count of
its own.

- `check-onecore`, at the end of `make check`, boots one core. The shell
  runs commands, tasks wake and preempt each other, timer requests end,
  Ctrl+C breaks a wait, and the monitor holds and ends a spinning command.
- `check-smp` boots without a disk on 1, 2, 4 and 8 cores, and with 4
  enabled of 8. Every enabled core starts, its timer ticks, and it sees a
  changed page mapping. A last boot crashes the third of four cores and
  expects the others to stop, the first core to take the machine over,
  and the monitor to open on F12 and reboot.
- `check-mp` boots the test disk on four cores: `mpbusy`; `mpstress` while
  the monitor switches between one core and all; four spinners that move
  to core 0 and back, also while one holds `Forbid`; the shell running a
  command beside a spinning `System()` command; `manytest` on four cores
  and one; `mpstress` on 16 and 32; then `check-idle`.
- `check-idle` boots 4 and 16 cores with the shell waiting, and expects the
  library lock taken at most 2500 times a second.

You can run the same programs by hand: `make run` gives the machine four
cores, `make run SMP=8` or `SMP=1` another number.

- `run mpbusy a`, then `run mpbusy b` within twenty seconds: on several
  cores they print `mpbusy: A ran alongside B` and `mpbusy: B ran alongside
  A`.
- `mpstress` adds to shared counters with and without protection, and
  checks that `Forbid` never finds a change of the DOS list half done.
- `manytest` starts 48 commands at once.
- `run spintest n` loops for good. Start a few and watch them spread in
  the system monitor.
- `run spintest` loops while it holds `Forbid`; `run spintest t` holds it
  for eight seconds, then loops without it.
- `run spintest s` loops in a command started with `System()`. With `f`
  instead of `s` it does so under `Forbid`.

[Multiple cores](Multiple-Cores) and [The scheduler](Scheduler) describe
the design these checks cover.

## The test disk

The build generates a small Amiga floppy for these checks: an OFS volume
named `HombreTest`, packed as a DMS archive. Its programs are 68000
assembly from `tools/m68k/`: a `Version`, a `LoadWB`, a test library and
the test programs, among them `tasktest`, `timertest`, the
Workbench-started `wbtest`, the `copperbars` and `spritetest` demos and
those the checks above name.

`mousetest` opens a window and prints the mouse and window events it
receives: a handy first program to try with `make run`.

## Checking a real Workbench disk

```sh
make check-workbench DISK="path/to/Workbench.dms"
```

Boots a real Workbench 3.1 boot disk and verifies its volume and root
directory, and that its `S:Startup-Sequence` runs through: the assigns,
`AddDataTypes`, `IPrefs`, `LoadWB` and finally `EndCLI`, which closes the
boot shell. More boots skip the Startup-Sequence with
`tools/boot_check.sh --no-startup`, which types Ctrl+D as soon as the
keyboard is ready, and type at the shell:

- the read-only commands and the builtins;
- a session that makes, copies, renames, protects, lists and deletes files
  on `RAM:` and sets an environment variable;
- a second shell with `Status` and `Break`;
- `Utilities/Clock` started in the background;
- `LoadWB`, then Clock started by double-clicking through the Workbench3.1
  disk and its Utilities drawer.

`DISK=` is required, and the markers fit the 3.1 Workbench disk only.

## More checks

These boot a real Workbench disk given with `DISK=`:

- `check-wbpattern`, with the Extras disk as `DISK1=`, picks a preset and
  then an IFF picture in WBPattern, and expects each as the Workbench
  backdrop.
- `check-multiview` opens and saves a large ILBM with MultiView.
- `check-copy` copies a marked part of a picture to the clipboard.
- `check-datatypes` and `check-image-datatypes` list and use Hombre's PNG,
  JPEG and ILBM24 datatypes.
- `check-backdrops` sets PNG and ILBM backdrops.
- `check-nofastmem` runs NoFastMem, whose patches must reach Hombre's own
  calls: the title bar shows no other memory, and the shell's own
  [`Avail`](HombreShell#avail) prints a `fast` row of zeros.
- `check-archives` mounts an LHA and an LZX
  [archive](Archive-Volumes) from the `ARCHIVES` folder and uses them
  with the disk's own `List`, `Copy` and `Delete`: a listing, a copy out,
  a file made in an archive and one deleted in it.
- `check-archives-real`, with an archive of yours as `LZ0=`, compares the
  listing and the files read with what `lsar` and `unar` give, then
  unmounts the volume on the Disks tab. The archive must hold
  `xad/Libs/xadmaster.library`, `xad/Install` and
  `xad/xadmaster060.readme`.

These need no disk of yours:

- `check-bios` boots the [BIOS image](Boot#try-it-in-qemu) under SeaBIOS,
  and `check-warm` the monitor's Reboot.
- `check-usb-storage`, `check-usb-ehci`, `check-usb-browse` and
  `check-usb-hotplug` cover USB sticks.
- `check-archives-monitor` mounts an archive a second time from the
  browser of the [Disks tab](System-Monitor-Disks#archives) and unmounts
  it. Then a shell sits in `LH0:`, so the unmount has to wait until the
  shell leaves.
- `check-nexus7`, with an archive that holds a `Nexus7` program as
  `LH0=`, picks AGA and the 68020 and starts the demo from `LH0:`. Its
  screenshots land in `build/nexus7-shots`. The demo runs at an A1200's
  speed; `MAX_SPEED=1` ticks the
  [maximum speed](Processor-Speed#choosing-maximum-speed) box first. The
  same variable makes `check-toki` run Toki at maximum speed.
- `check-pacing` runs `pacetest` on one and four processors: delay loops
  and a frame-paced step must take the time of an A1200 (Auto's 68020), of
  an A500 (a 68000 picked on the tab) and, with the tick on, almost none.
  It also runs it from chip RAM under a 4-plane screen, as `a500 chip
  hires4`, `max chip hires4`, `a500 chip lores4` and `a1200 chip
  hires4`: the delay loops take 6.3 seconds paced, 5 seconds at maximum
  speed and 2.7 seconds under a low-resolution screen. The frame-paced
  step has to see the beam on one 64 µs line in each frame, which a busy PC
  can spoil, so a step whose counts are out of range boots again. It fails
  when all three boots are out of range, and each one is reported.
- `check-livespeed` types `copperbars`, which is paced, and flips the
  maximum speed tick on the Hardware tab while it runs, on one and four
  processors. Ticked, the monitor reports a large speed when it closes and
  the log says `m68k: speed maximum`; unticked again it reports 14 MHz (a
  68020) or 7 MHz (a 68000 picked on the tab) and the log says `m68k: speed
  of an A1200` or `of an A500`. A fourth run starts at maximum speed and
  unticks it. No run may panic.
- `check-copper`, `check-view`, `check-sprites`, `check-smc` and
  `check-audio` cover the chip model, a program's own View, Paula's audio
  interrupts and a program that writes its own code. `make check` runs
  `check-audio` too.
- `check-floppy-write` writes floppies from the shell, on a drive of their
  own, a partition, a USB stick and the boot stick, and reads the images
  back on the host. `make check` runs it too.
- `check-tracktest` runs a shell program that steps a drive to track 0
  through the CIA, waits for ready and reads the track by disk DMA, on one
  and four processors, then once more at Normal floppy speed after a
  restart. `make check` runs it too.
- `check-alerttest` runs a shell program that hides and shows a screen's
  title bar over a backdrop window, asks for the window's ViewPort and
  answers a recovery alert with the left button, on one and four
  processors. `make check` runs it too.
- `check-highmem` writes 512 MiB to `RAM:` and reads it back, on a 3 GiB
  machine, where fast memory must stay as it was, and on a 2 GiB one,
  where the file lies in fast memory. It also boots a hard disk image and
  expects its larger cache. `make check` runs it too.
- `check-private` runs a shell program that uses
  [private memory](Private-Memory), on one and four processors, then two
  of it at once at the same address, then eighty that hold private memory
  at once, and last on a 1 GiB machine, which offers none. `make check`
  runs it too.
- `check-avail` types `Avail` and `Resident` on the test disk, which has
  no `C:Avail`. On a 3 GiB machine it expects the high memory and private
  memory lines, the message for `Avail CHIP FAST` and `Avail` in the
  resident list. On a 2 GiB one it expects the plain table alone.
  `make check` runs it too.
- `check-hardware` picks each processor, chip set and floppy speed, and the
  keyboard joystick off, and ticks the maximum speed box, on the
  Hardware tab and restarts. The serial log
  shows `hardware: Auto, ECS, Turbo, On, ...` with the choice and where it
  came from, and `m68k: processor`, `m68k: chip set`, `m68k: floppy Normal`
  or `Turbo` and `m68k: joystick On` or `Off` for what runs. After each
  restart `chiptest` must find the chips picked, and a PAL machine.
- `check-cpu020` runs a shell program that checks that the processor
  behaves as a 68020, on one and four processors.
- `check-ssp` runs a shell program that moves its supervisor stack and
  points its user stack at a table: every interrupt and exception must
  land on a supervisor stack and none below the user stack pointer. It
  runs on one and four processors, and once more as a 68000.
- `check-patch-selftest` boots a kernel that patches itself through the
  x86-64 interface.
- `theme-check` and `check-theme-extra` cover the
  [themes](Theme-Engine-Build).

## Host CPU use

```sh
tools/measure_cpu.sh build 1,4,8 shell busy forbid
```

Boots the image under KVM with each number of cores, brings the machine
into each scenario and prints how much of a host thread the emulator uses.
The head of the script describes the scenarios and options.

Back to the [developer notes](Developer-Notes).
