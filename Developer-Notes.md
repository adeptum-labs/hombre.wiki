# Developer notes

Hombre is built to be tested. Most of its code runs on the host under
sanitizers, the 68k translator is checked against an independent test
suite, and headless boot checks drive the whole system through its
keyboard and mouse, real Workbench disks included.

The fastest way in is the [probe script](#the-probe-script): give it a
disk and a command line, and it tells you which library calls the program
was missing.

## Source layout

- `loader/`: the UEFI loader, `BOOTX64.EFI`.
- `bios/`: the legacy BIOS loader, stage 1 for the MBR and stage 2.
- `kernel/`: the kernel, `KERNEL.ELF`: memory, interrupts, the cores, task
  switching, the drivers and the display.
- `common/`: code shared by the kernel and the host tests: the 68k
  translator, the hunk loader, the DMS unpacker, the file systems, the
  SCSI emulation and the shell.
- `common/libs/`: the native AmigaOS libraries and devices, and the window
  chrome.
- `common/hardware/`: the model of the [Amiga hardware](Amiga-Hardware).
- `common/image/`: picture decoding for the datatypes, through Wuffs.
- `themes/`, `skins/`: the [themes and skins](Theme-Engine).
- `tests/`: the host unit tests, one program per `test_*.cpp`.
- `tools/`: build and check scripts, the test disk's 68000 programs, and
  the [host tools](#host-tools).

The shared sources are built twice: for the kernel and for the host, where
every test program links them. That is what lets the libraries and the
translator run under the address sanitizer.

## Make targets

- `make` builds the loader, the kernel and the bootable image
  `build/hombre.img`. `make image-bios` and `make iso` build the
  [other images](Installation#which-image).
- `make run` boots the image in QEMU with KVM
  ([Getting started](Getting-Started)).
- `make test` builds and runs the host unit tests.
- `make check` boots the image headless and verifies the serial output.
- `make clean` removes `build/`.

`make BUILD=<dir>` builds into another directory. The boot checks and the
probe script always read `build/`. `make run` and the boot checks open the
boot image as a snapshot, so `make check` can run while a `make run`
window is open.

## Host unit tests

```sh
make test
```

Builds and runs over a hundred test programs under the address and
undefined behaviour sanitizers. They cover the translator, the libraries,
the file systems, the DMS unpacker, the shell and the pure logic of the
kernel drivers. It first checks that no code can call around a patchable
library function unnoticed. `make test` builds the test disk too, so it
needs `binutils-m68k-linux-gnu`.

## Boot checks

```sh
make check
```

Boots the image headless on four cores and verifies the messages on the
serial port: each boot must show every expected marker. It needs `socat`
for the boots that type on the USB keyboard.

The main boot attaches the generated [test disk](#the-test-disk) and
verifies that the shell runs its `S:Startup-Sequence`. Further boots type
at the shell and move the mouse. They cover the shell, windows and the
mouse, tasks and timers, the Workbench, hard disks on virtio, SATA and
NVMe, a 24-bit screen, input handlers and the system monitor. Others boot
the hard cases: a blank drive, a corrupt track, no disk, a missing kernel,
no framebuffer, and kernels that fault on purpose.

Every boot runs `tools/boot_check.sh`, which can type at the shell, send
mouse events and save the screen. The head of the script describes every
option.

More targets check one thing each:

- **Cores:** `check-onecore`, `check-smp`, `check-mp` and `check-idle`
  ([below](#several-cores)).
- **Boot:** `check-bios` boots the BIOS image under SeaBIOS, and
  `check-warm` the monitor's Reboot.
- **USB:** `check-usb-storage`, `check-usb-ehci`, `check-usb-browse` and
  `check-usb-hotplug`.
- **The chips:** `check-copper`, `check-sprites` and `check-smc`, a
  program that writes its own code.
- **Themes:** `theme-check` and `check-theme-extra`.

### Checking real Workbench disks

```sh
make check-workbench DISK="path/to/Workbench.dms"
make check-wbpattern DISK="path/to/Workbench.dms" DISK1="path/to/Extras.dms"
```

`check-workbench` boots a real Workbench 3.1 disk and verifies that its
`S:Startup-Sequence` runs through to `EndCLI`. More boots type at the
shell: the commands, a session of file work on `RAM:`, a second shell, and
Clock started from the shell and from its icon. `check-wbpattern` picks a
pattern and a picture in WBPattern and expects them as the Workbench
backdrop.

More checks take the same `DISK=`: `check-multiview`, `check-copy`,
`check-datatypes`, `check-image-datatypes`, `check-backdrops` and
`check-nofastmem`. The markers fit the 3.1 disks only.

### Several cores

```sh
make check CORES=1
make check-smp
make check-mp
```

- `check-onecore` runs the shell, tasks, timers and the monitor on one
  core.
- `check-smp` boots 1, 2, 4 and 8 cores and expects every enabled core to
  start. A last boot crashes one core and expects the others to stop.
- `check-mp` runs the test programs below on four cores and more, while
  the monitor switches between one core and all.
- `check-idle` verifies that an idle machine seldom takes the library
  lock.

You can run the same programs by hand from the test disk:

- `run mpbusy a`, then `run mpbusy b` within twenty seconds: on several
  cores each prints that it ran alongside the other.
- `mpstress` adds to shared counters with and without protection, and
  checks that `Forbid` never finds a change of the DOS list half done.
- `manytest` starts 48 commands at once.
- `run spintest n` loops for good. Start a few and watch them spread in
  the system monitor. `run spintest` loops while it holds `Forbid`.

### Host CPU use

```sh
tools/measure_cpu.sh build 1,4,8 shell busy forbid
```

Boots the image under KVM with each number of cores, brings the machine
into each scenario and prints how much of a host thread the emulator uses.
The head of the script describes the scenarios and options.

### The test disk

The build generates a small Amiga floppy for these checks: an OFS volume
named `HombreTest`, packed as a DMS archive. Its programs are 68000
assembly from `tools/m68k/`. `mousetest` opens a window and prints the
mouse and window events it receives: a handy first program to try with
`make run`.

## Translator and DMS tests

```sh
make test-m68k M68K_TESTS_DIR=<directory>
make test-dms DMS_DIR=<directory>
```

`test-m68k` runs the 68000 cases of the
[SingleStepTests/680x0](https://github.com/SingleStepTests/680x0) suite
through the translator and compares the registers and memory each case
leaves. The suite is not part of the repository. `M68K_FILES=<glob>` picks
some of its files.

`test-dms` unpacks every DMS archive below the directory with both `xdms`
and Hombre's own unpacker, and compares the results. It needs `xdms` and
`unadf`.

## The probe script

`tools/probe_commands.sh` answers one question fast: what happens when I
run this command?

```sh
tools/probe_commands.sh Workbench.dms "dir" "list c:" "utilities/clock"
```

It boots `build/hombre.img` headless once per command line, types the line
at the shell prompt and prints what became of it: the library calls the
program was missing, its console output and how the run ended.

- The first argument is DF0:, the boot disk. `--disk1 <disk>` puts a
  second disk in DF1:.
- `PROBE_SCREENSHOT=<file.ppm>` saves the screen after each line.
- `PROBE_MOUSE="<commands>"` sends QEMU monitor commands to the mouse once
  the command has started, such as
  `"mouse_move 10 10;mouse_button 1;mouse_button 0"`.
- A boot ends when the command's end shows on the serial port, or after 30
  seconds.

The script needs `socat`.

## Tracing

Two build flags make the kernel talk. Change them only after `make clean`.

```sh
make clean && make KCXXEXTRA=-DHOMBRE_TRACE_NATIVES
make clean && make KCXXEXTRA=-DHOMBRE_M68K_TRACE
```

The first logs every library call on the serial port, the second every
translated 68000 block.

A library call that Hombre does not have yet logs a line such as
`gadtools: unimplemented LVO -<n>` and ends the program. That line is the
to-do list for making a new program run.

## Host tools

- `adftool` unpacks a DMS archive to an ADF, shows the volume name and
  file system, lists a directory and prints a file. Given a hard disk
  image, it reads the first Amiga partition.
- `mkhdf` makes RDB hard disk images. Each floppy it is given becomes a
  partition, the first one bootable. `--empty OFS|FFS <name>` adds an
  empty partition, `--size <MiB>` sets the disk size, and
  `--add <drive>:<path>=<file>` copies a host file into a partition.
- `elf2hunk` turns a 68000 ELF file into an Amiga hunk file, and `mkdisk`
  builds the test disk.
- `tools/mksplash.py` packs the splash artwork, `assets/splash.jpg`, into
  `assets/splash.rle`. Run it by hand after changing the artwork. It needs
  Python with Pillow.
