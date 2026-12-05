# Developer notes

Hombre is built to be tested. Most of its code runs on the host under
sanitizers, the 68k translator is checked against an independent test
suite, and headless boot checks drive the whole system through its
keyboard and mouse, real Workbench disks included.

The fastest way in is the [probe script](#the-probe-script): give it a
disk and a command line, and it tells you which library calls the program
was missing.

## Source layout

| Directory | Contents |
|---|---|
| `loader/` | The UEFI loader, `BOOTX64.EFI`. |
| `bios/` | The legacy BIOS loader: stage 1 for the MBR and stage 2. |
| `kernel/` | The kernel, `KERNEL.ELF`: memory, interrupts, the timer, the other cores, task switching, the drivers, the splash and the display. |
| `common/` | Code shared by the kernel and the host tests: the 68k decoder and translator, the hunk loader, the DMS unpacker, the partition readers, the block cache, the Amiga file system, the RAM file system, the SCSI emulation and the shell. |
| `common/libs/` | The native AmigaOS libraries and devices, and the window chrome. |
| `common/hardware/` | The model of the [Amiga hardware](Amiga-Hardware). |
| `common/image/` | Picture decoding for the datatypes, through Wuffs. |
| `themes/` | The [theme pictures and colours](#editing-themes). |
| `assets/` | The splash artwork, `splash.jpg`, and the packed image the kernel carries, `splash.rle`. |
| `tests/` | The host unit tests, one program per `test_*.cpp`. |
| `tools/` | Build and check scripts, the test disk builder and its 68000 programs, and the [host tools](#host-tools). |

The shared sources are built twice: for the kernel and for the host, where
every test program and host tool links them. That is what lets the
libraries and the translator run under the address sanitizer.

## Editing themes

Each [system theme](System-Monitor#themes) keeps its art in
`themes/<name>/`. `tools/mktheme.py` turns it into tables at build time, so
Hombre reads no files at run time: edit, run `make`, boot.

- `theme.json`, `colors`: one `"#RRGGBB"` per pen.
- `theme.json`, `elements`: the pictures. `slice` gives the left, top,
  right and bottom borders that keep their size; the middle stretches to
  fit. `min` is the smallest box the picture suits, and `small` says what a
  smaller box gets.
- The PNGs are indexed, 8 bits, not interlaced. The palette index is the
  meaning, not the colour: 0 leaves the pixel alone, 1 to 24 are the chrome
  pens, and 25 to 28 are pens the code chooses. Keep the palette and its
  order when saving, or the picture changes meaning.

Because a pixel names a pen, every theme still follows the Palette
preferences. Rounded outlines, arrows, the palette-following rules and the
classic look of screens with fewer than five bitplanes are code, in
`common/libs/`. The pixel tests hold CRCs of the current look, so a change
to the art changes them.

## Make targets

| Target | What it does |
|---|---|
| `make` | Builds the loader, the kernel and the bootable disk image `build/hombre.img`. |
| `make run` | Boots the image in QEMU with KVM. [Getting started](Getting-Started) lists its options. |
| `make test` | Builds and runs the [host unit tests](#host-unit-tests). |
| `make check` | Boots the image headless on four cores and verifies the serial output. See [Boot checks](#boot-checks). |
| `make check-onecore` | The few boots on one core that `make check` ends with. |
| `make check-smp` | Boots machines with several cores and verifies that they start. |
| `make check-mp` | Verifies that tasks run side by side on several cores. |
| `make check-idle` | Verifies that an idle machine seldom takes the library lock. |
| `make check-copper` | Runs the [copper](Amiga-Hardware-Copper) demo on one and four cores. |
| `make check-bios` | Boots the [BIOS image](Boot#try-it-in-qemu). |
| `make check-workbench DISK=...` | Boots a real Workbench 3.1 disk and verifies it. |
| `make check-wbpattern DISK=... DISK1=...` | Runs WBPattern from the Extras disk and checks the Workbench backdrop. |
| `make test-m68k M68K_TESTS_DIR=...` | Runs the SingleStepTests/680x0 suite through the translator. |
| `make test-dms DMS_DIR=...` | Compares Hombre's DMS unpacker with `xdms`. |
| `make clean` | Removes `build/`. |

More checks boot a real Workbench disk given with `DISK=`:
`check-multiview` opens and saves a large ILBM with MultiView,
`check-copy` copies a marked part of a picture to the clipboard,
`check-datatypes` and
`check-image-datatypes` list and use Hombre's PNG, JPEG and ILBM24
datatypes, `check-backdrops` sets PNG and ILBM backdrops, and
`check-nofastmem` runs NoFastMem, whose patches must reach Hombre's own
calls. `check-patch-selftest` boots a kernel that patches itself through
the x86-64 interface.

`make BUILD=<dir>` builds into another directory than `build/`. The boot
checks and the probe script always read `build/`.

`make run` opens the boot image as a snapshot with firmware variables of
its own, and so do the boot checks, so `make check` can run while a
`make run` window is open. A reset from inside, the monitor's Reboot
included, boots the machine again. The serial port logs `usb:` and
`shell:` lines, each submitted line as `shell: line: <text>`, what
programs print to a shell, and how each command ended, as in
`m68k: C:version returned 0`.

## Host unit tests

```sh
make test
```

Builds and runs over a hundred test programs under the address and
undefined behaviour sanitizers. They cover the translator, the libraries,
the file systems, the DMS unpacker, the shell and the pure logic of the
kernel drivers. First, `check-patching` checks that no code can call
around a patchable library function unnoticed, and that the register lists
of those functions match the developer kit's where it is at hand.
`make test` builds the test disk too, so it needs
`binutils-m68k-linux-gnu`.

## Boot checks

```sh
make check
```

Boots the image headless and verifies the messages on the serial port:
each boot must show every expected marker. `make check` needs `socat` for
the boots that type on the USB keyboard.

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
  host with `adftool`. The same boot runs with the disk on SATA, on NVMe,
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
onto its guard page, on purpose.

Every boot runs `tools/boot_check.sh`. `--keys` types at the shell and
`--mouse` sends QEMU monitor commands, separated by `;`, once a marker of
your choice shows; a `screendump <file>.ppm` among them saves the screen at
that moment. `--smp <n>` sets the number of cores and `--no-ps2` leaves out
the PS/2 controller. The head of the script describes every option.

### Several cores

```sh
make check CORES=1
make check-smp
make check-mp
```

`make check` and the checks that boot real disks give the machine four
cores; `CORES=<n>` gives it another number, unless a boot names a count of
its own.

| Check | Boots | Must see |
|---|---|---|
| `check-onecore`, at the end of `make check` | One core | The shell runs commands, tasks wake and preempt each other, timer requests end, Ctrl+C breaks a wait, the monitor holds and ends a spinning command. |
| `check-smp` | No disk; 1, 2, 4 and 8 cores, and 4 enabled of 8 | Every enabled core starts, its timer ticks, and it sees a changed page mapping. A last boot crashes the third of four cores and expects the others to stop. |
| `check-mp` | The test disk on four cores | `mpbusy`; `mpstress` while the monitor switches between one core and all; four spinners that move to core 0 and back, also while one holds `Forbid`; the shell running a command beside a spinning `System()` command, and the monitor ending one that spins under `Forbid`; `manytest` on four cores and one; `mpstress` on 16 and 32; then `check-idle`. |
| `check-idle` | 4 and 16 cores, shell waiting | The library lock taken at most 2500 times a second. |

You can run the same programs by hand: `make run` gives the machine four
cores, `make run SMP=8` or `SMP=1` another number.

| Command | What it shows |
|---|---|
| `run mpbusy a`, then `run mpbusy b` within twenty seconds | On several cores they print `mpbusy: A ran alongside B` and `mpbusy: B ran alongside A`. |
| `mpstress` | Adds to shared counters with and without protection. With several cores the unprotected one reads `unguarded total lost updates`. |
| `manytest` | Starts 48 commands at once and prints `manytest: 48 commands run at once`. |
| `run spintest n` | Loops for good. Start a few and watch them spread in the system monitor. |
| `run spintest` | Loops while it holds `Forbid`. |
| `run spintest t` | Holds `Forbid` for eight seconds, then loops without it. |
| `run spintest s` | Loops in a command started with `System()`. With `f` instead of `s` it does so under `Forbid`; `d` is like `f` after a second's wait. |

[Multiple cores](Multiple-Cores) and [The scheduler](Scheduler) describe
the design these checks cover.

### Host CPU use

```sh
tools/measure_cpu.sh build 1,4,8 shell busy forbid
```

Boots the image under KVM with each number of cores, brings the machine
into each scenario and prints how much of a host thread the emulator uses.
The scenarios are `shell`, `shells`, `workbench`, `busy`, `forbid`,
`system` and `contend`; `workbench` needs a Workbench disk given with
`--workbench`. The machine gets the devices of `make run`, and disks are
copied, never written. It needs `socat`. The head of the script describes
each scenario, option and column, and
[The scheduler](Scheduler#what-an-idle-machine-costs) shows figures from
one PC.

### The test disk

The build generates a small Amiga floppy for these checks: an OFS volume
named `HombreTest`, packed as a DMS archive. Its programs are 68000
assembly from `tools/m68k/`: a `Version`, a `LoadWB`, a test library and
the test programs, among them `tasktest`, `timertest`, the
Workbench-started `wbtest`, the `copperbars` demo and those the checks
above name.

`mousetest` opens a window and prints the mouse and window events it
receives: a handy first program to try with `make run`.

### Checking a real Workbench disk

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

### Checking WBPattern

```sh
make check-wbpattern DISK="path/to/Workbench.dms" DISK1="path/to/Extras.dms"
```

Boots the Workbench disk with Extras in DF1:, starts
`Extras3.1:Prefs/WBPattern`, picks a preset, clicks Use and runs `LoadWB`.
It checks that WBPattern ends cleanly and that the Workbench reads the
backdrop prefs it wrote. A second boot adds a generated disk of IFF
pictures in DF2:, picks one through the file requester, and expects it as
the Workbench backdrop.

## Translator tests

```sh
make test-m68k M68K_TESTS_DIR=<directory>
```

Runs the 68000 cases of the
[SingleStepTests/680x0](https://github.com/SingleStepTests/680x0) suite
through the translator and compares the registers and memory each case
leaves. The suite is not part of the repository: check it out elsewhere
and give its directory. `M68K_FILES=<glob>` picks some of its files, for
example `M68K_FILES=ADD*`.

## DMS tests

```sh
make test-dms DMS_DIR=<directory>
```

Unpacks every DMS archive below the directory with both `xdms` and
Hombre's own unpacker, and compares the disk images and what `unadf` reads
from them. It needs `xdms` and `unadf`.

## The probe script

`tools/probe_commands.sh` answers one question fast: what happens when I
run this command?

```sh
tools/probe_commands.sh [--disk1 <disk>] <disk> "<command line>"...
```

It boots `build/hombre.img` headless once per command line, types the line
at the shell prompt and prints what became of it: the library calls the
program was missing, its console output and how the run ended.

```sh
tools/probe_commands.sh Workbench.dms "dir" "list c:" "utilities/clock"
```

- `<disk>` is DF0:, the boot disk. `--disk1` puts a second disk in DF1:.
- `PROBE_SCREENSHOT=<file.ppm>` saves the screen after each line.
- `PROBE_MOUSE="<commands>"` sends QEMU monitor commands, separated by
  `;`, to the USB mouse once the command has started, for example
  `"mouse_move 10 10;mouse_button 1;mouse_button 0"`.
- Each boot runs on a private copy of the image, so a running `make run`
  does not get in the way.
- A boot ends when the command's end shows on the serial console, or after
  30 seconds.

The script needs `socat`.

## Tracing

Two build flags make the kernel talk. Change them only after `make clean`.

```sh
make clean && make KCXXEXTRA=-DHOMBRE_TRACE_NATIVES
```

logs every library call on the serial console.

```sh
make clean && make KCXXEXTRA=-DHOMBRE_M68K_TRACE
```

logs every translated 68000 block, with its address and first opcode
words.

A library call that Hombre does not have yet logs a line such as
`gadtools: unimplemented LVO -<n>` and ends the program. That line is the
to-do list for making a new program run.

## Host tools

- `adftool` (`build/tools/adftool`) is a host front end for the kernel's
  disk image code. It unpacks a DMS archive to an ADF, shows the volume
  name and file system, lists a directory and prints a file. Given a hard
  disk image, it reads the first Amiga partition.
- `mkhdf` (`build/tools/mkhdf`) makes RDB hard disk images. Each floppy it
  is given becomes a partition holding the floppy's files, the first one
  bootable. `--empty OFS|FFS <name>` adds an empty partition,
  `--size <MiB>` grows the last partition to that disk size, and `--gpt4k`
  puts the disk in a GPT on a disk with 4096 byte sectors.
  `--add <drive>:<path>=<file>` copies a host file into a partition,
  creating the drawers of the path.
- `elf2hunk` turns a 68000 ELF file into an Amiga hunk file. The build
  uses it for the programs of the test disk.
- `mkdisk` builds the test disk.
- `tools/mksplash.py` packs the splash artwork, `assets/splash.jpg`, into
  `assets/splash.rle`. The build does not call it: run it by hand after
  changing the artwork. It needs Python with Pillow.
