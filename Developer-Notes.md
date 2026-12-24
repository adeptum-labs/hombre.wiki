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
- `common/archive/`: the [archive volumes](Archive-Volumes): the LHA and
  LZX header readers, the LZX unpacker and the cache of unpacked data.
- `sdk/`: headers and the FD file for programs that call Hombre's own
  functions, such as [private memory](Private-Memory). They are under the
  MIT licence.
- `themes/`, `skins/`: the [themes and skins](Theme-Engine).
- `third_party/`: code from others, under their own licences: lwIP and
  the OpenBSD wireless code for the [network](Networking), Monocypher,
  Wuffs and the LHA decoders of lhasa.
- `firmware/`: the firmware files the Intel WiFi cards load.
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

The serial port logs `usb:` and `shell:` lines, each submitted line as
`shell: line: <text>`, what programs print to a shell, and how each
command ended, as in `m68k: C:version returned 0`.

## Host unit tests

```sh
make test
```

Builds and runs over a hundred test programs under the address and
undefined behaviour sanitizers. They cover the translator, the libraries,
the file systems, the DMS unpacker, the shell and the pure logic of the
kernel drivers. First, `check-patching` checks that no code can call
around a patchable library function unnoticed, and that the register lists
of those functions match the developer kit's where it is at hand. Then
`check-layers` checks that no source folders include each other in a ring,
and lists the includes that close one. `make test` builds the test disk
too, so it needs `binutils-m68k-linux-gnu`.

## Boot checks

```sh
make check
```

Boots the image headless on four cores and verifies the messages on the
serial port: each boot must show every expected marker. Further boots type
at the shell and move the mouse, and others boot the hard cases, such as
no disk, a missing kernel and kernels that fault on purpose.

[Boot checks](Developer-Notes-Boot-Checks) lists what each check covers:
the main boots, [several cores](Developer-Notes-Boot-Checks#several-cores),
the [test disk](Developer-Notes-Boot-Checks#the-test-disk), real Workbench
disks, the single-purpose targets and the
[host CPU measurement](Developer-Notes-Boot-Checks#host-cpu-use).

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

The 68020's own instructions, bit fields among them, are checked in
`make test` against results taken from an emulated A1200 and kept in
`tests/fixtures/m68k020/`. `tools/m68k020_vectors.py` made them; it needs
FS-UAE, and the tests do not.

`test-dms` unpacks every DMS archive below the directory with both `xdms`
and Hombre's own unpacker, and compares the results. It needs `xdms` and
`unadf`.

```sh
make test-archives ARCHIVE_DIR=<directory>
```

`test-archives` reads every LHA archive below the directory as an
[archive volume](Archive-Volumes) does and compares the result with
`lsar` and `unar`, which it needs. `ARCHIVE_MATCH='*.lzx'` picks other
files than `*.lha`, `ARCHIVE_SAMPLE=<n>` takes a sample of n archives and
`ARCHIVE_BYTES=1` compares the unpacked bytes too. It is no part of
`make test`.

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
translated 68000 block, with its address and first opcode words.

A library call that Hombre does not have yet logs a line such as
`gadtools: unimplemented LVO -<n>` and ends the program. That line is the
to-do list for making a new program run.

## Host tools

- `adftool` (`build/tools/adftool`) is a host front end for the kernel's
  disk image code. It unpacks a DMS archive to an ADF, shows the volume
  name and file system, lists a directory and prints a file. Given a hard
  disk image, it reads the first Amiga partition. `format` makes an empty
  880 KB floppy image.
- `mkhdf` (`build/tools/mkhdf`) makes RDB hard disk images. Each floppy it
  is given becomes a partition holding the floppy's files, the first one
  bootable. `--empty OFS|FFS <name>` adds an empty partition,
  `--size <MiB>` grows the last partition to that disk size, and `--gpt4k`
  puts the disk in a GPT on a disk with 4096 byte sectors.
  `--add <drive>:<path>=<file>` copies a host file into a partition,
  creating the drawers of the path.
- `elf2hunk` turns a 68000 ELF file into an Amiga hunk file. The build
  uses it for the programs of the test disk, which `mkdisk` builds.
- `tools/mksplash.py` packs the splash artwork, `assets/splash.jpg`, into
  `assets/splash.rle`. The build does not call it: run it by hand after
  changing the artwork. It needs Python with Pillow.
