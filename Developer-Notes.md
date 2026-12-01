# Developer notes

Hombre is built to be tested. Most of its code runs on the host under
sanitizers, the 68k translator is checked against an independent test
suite, and headless boot checks drive the whole system through its
keyboard and mouse.

## Source layout

| Directory | Contents |
|---|---|
| `loader/` | The UEFI loader, `BOOTX64.EFI`. |
| `kernel/` | The kernel, `KERNEL.ELF`: memory, interrupts, the APIC timer, the other cores, task switching, PCI, virtio-blk, AHCI, NVMe, xHCI, HD Audio, the real-time clock, the boot splash and the display. |
| `common/` | Code shared by the kernel and the host tests: the 68k decoder and translator, the hunk loader, the DMS unpacker, the RDB and PC partition readers, the block cache, the Amiga file system reader and writer, the RAM file system, the SCSI emulation and the shell. |
| `common/libs/` | The native AmigaOS libraries: exec, dos, intuition with BOOPSI and the system images, graphics, layers, gadtools, icon, workbench, utility, keymap, version and timer.device, and the window chrome. |
| `assets/` | The splash artwork, `splash.jpg`, and the packed image the kernel carries, `splash.rle`. |
| `tests/` | The host unit tests, one program per `test_*.cpp`. |
| `tools/` | Build and check scripts, the test disk builder and its 68000 programs, `adftool`, `elf2hunk` and `mksplash.py`. |

The shared sources are built twice: once for the kernel and once for the
host, where every test program and host tool links them. That is what lets
the libraries and the translator run under the address sanitizer.

## Make targets

| Target | What it does |
|---|---|
| `make` | Builds the loader, the kernel and the bootable disk image `build/hombre.img`. |
| `make run` | Boots the image in QEMU with KVM. See [Getting started](Getting-Started). |
| `make test` | Builds and runs the host unit tests. |
| `make check` | Boots the image headless on four cores and verifies the serial output. |
| `make check-onecore` | The few boots on one core that `make check` ends with. |
| `make check-smp` | Boots machines with several cores and verifies that they start. |
| `make check-mp` | Verifies that tasks run side by side on several cores. |
| `make check-idle` | Verifies that an idle machine seldom takes the system's lock. |
| `make check-workbench DISK=...` | Boots a real Workbench 3.1 disk and verifies it. |
| `make check-wbpattern DISK=... DISK1=...` | Runs WBPattern from the Extras disk and checks the Workbench backdrop. |
| `make test-m68k M68K_TESTS_DIR=...` | Runs the SingleStepTests/680x0 suite through the translator. |
| `make test-dms DMS_DIR=...` | Compares Hombre's DMS unpacker with `xdms`. |
| `make clean` | Removes `build/`. |

`make BUILD=<dir>` builds into another directory than `build/`. The boot
checks and the probe script always read `build/`.

### make run

`make run` boots the image in QEMU with KVM.

- Kernel messages appear on the terminal, which is wired to the serial
  port COM1. The QEMU window shows the splash and then the Workbench
  screen. The kernel's own messages stay on the serial port.
- The boot image opens as a snapshot and `make run` keeps firmware
  variables of its own. The boot checks do the same, so `make check` can
  run while a `make run` window is open.
- The kernel gets a virtio-blk disk: the generated test disk by default,
  or the file given as `DISK=`. The file may be a DMS archive or a raw ADF
  image, and its path may contain spaces.
- That disk is DF0:, the boot disk. `DISK1=`, `DISK2=` and `DISK3=` put
  disks in DF1: to DF3:. A drive without one is empty. The system monitor,
  on F12, swaps disks while the machine runs.
- The machine has four processor cores, and tasks run on all of them; `SMP=`
  sets another number. A reset from inside, the monitor's Reboot included,
  boots the machine again.
- `HDF=` and `HDF1=` to `HDF3=` attach hard disk images, written in
  place; `HDF_SNAPSHOT=1` keeps the writes in QEMU instead. With `HDF=`
  and no `DISK=`, DF0: stays empty and Hombre boots from the hard disk.
  `HDF_BUS=ahci` or `HDF_BUS=nvme` moves the disks from virtio to SATA or
  NVMe, and `HDF_SECTOR=4096` gives the NVMe disks 4096 byte sectors.
- The QEMU window's keyboard is a USB keyboard on an xHCI controller, with
  the Swedish layout. A USB mouse sits on the same controller.
- The serial port logs `usb:` and `shell:` lines, with each submitted line
  as `shell: line: <text>`.

## Host unit tests

```sh
make test
```

Builds and runs the host unit tests under the address and undefined
behaviour sanitizers. There are more than a hundred test programs. They cover
the translator, the libraries, the file systems, the DMS unpacker, the
shell, and the pure logic of the kernel drivers.

`make test` builds the test disk as well, so it needs
`binutils-m68k-linux-gnu` too.

## Boot checks

```sh
make check
```

Boots the image headless and verifies the messages on the serial port.
Each boot must show every expected marker.

The main boot attaches the generated test disk. It verifies the volume, the
root directory and the startup sequence read from it, and that the shell
runs that `S:Startup-Sequence`, whose `C:Version` prints its version. A second boot puts the test
disk in DF0: and DF1: with the other drives empty.

Further boots type at the shell and move the mouse:

- commands, an unknown command and the Swedish letters å, ä and ö;
- the builtins, command history and line editing;
- mouse events, and dragging and resizing a window;
- preemptive tasks, signals and a task that faults;
- timer.device and `Delay`;
- `Run` with a background command, and `NewShell`;
- `LoadWB`, the Workbench and a program started from its icon;
- shell scrollback with the keyboard and the mouse wheel;
- hard disks: the test disk as a partition of a generated hard disk image
  beside the floppy, then booting from it alone, writing a file from the
  shell and reading it back on the host with `adftool`. The same boot runs
  with the disk on SATA, on NVMe, on NVMe with 4096 byte sectors, and in a
  GPT partition of a 4096 byte sector NVMe disk;
- a 24-bit screen through cybergraphics.library (`cgxtest`);
- input handlers that change and swallow keys (`inputtest`);
- the system monitor: opening it on a machine with four processors, closing
  it with the mouse, inspecting, suspending and ending a program that loops
  under `Forbid`, ending programs that damaged their task or left a timer
  request pending (`crashtest`), browsing for, inserting and ejecting a
  floppy, and rebooting.

The check also boots the hard cases:

- a drive filled with zero bytes;
- a test disk with a corrupt track;
- a machine without a disk;
- a boot with the kernel missing;
- a boot without a framebuffer;
- kernels that trigger a page fault, a double fault, an unexpected
  interrupt and a task stack overflow onto its guard page, on purpose.

`make check` needs `socat` for the boots that type on the USB keyboard.

Every boot runs `tools/boot_check.sh`. Its `--keys` option types at the
shell and its `--mouse` option sends QEMU monitor commands, separated by
`;`, once a marker of your choice shows. A `screendump <file>.ppm` among
them saves the screen at that moment, and `--smp <n>` gives the machine
more processors. The head of the script describes every option.

### Several cores

`make check` and the checks below that boot real disks give the machine four
cores, as a PC has several. `CORES=<n>` gives it another number; a boot that
names a count of its own keeps it. `make check` ends with `check-onecore`,
which boots one core: the shell runs commands, tasks wake and preempt each
other, timer requests end, Ctrl+C breaks a wait and the monitor holds and
ends a spinning command.

```sh
make check CORES=1
make check-smp
make check-mp
```

`make check-smp` boots without a disk with 1, 2, 4 and 8 cores, and with 8
places of which 4 cores are enabled. Each boot has to start the enabled
cores, see their timers tick and see a changed page mapping on all of them.
A last boot crashes the third of four cores and expects the others to be
stopped.

`make check-mp` boots the test disk with four cores. Two `mpbusy` commands
have to see each other count at the same moment, `mpstress` has to keep its
shared counters exact while the system monitor switches between one core and
all, and four spinning programs have to move to core 0 and back, also when
the switch comes while one of them holds `Forbid`. While a program started
with `System()` spins, the shell has to run another command, and the monitor
has to end one that spins so under `Forbid`. `manytest` starts 48 commands
at once, on four cores and on one, and the shell has to run another command
after them. `mpstress` runs again on 16 and 32 cores, and `check-idle`
follows. See [Multiple cores](Multiple-Cores#how-it-is-built) for the
design.

`make check-idle` boots 4 and 16 cores, leaves the shell waiting and fails
if the system's lock is taken more than 2500 times a second.

### Host CPU use

```sh
tools/measure_cpu.sh build 1,4,8 shell busy forbid
```

Boots the image under KVM with each number of cores, brings the machine into
each scenario and prints how much of a host thread the emulator uses. The
scenarios are `shell`, `shells`, `workbench`, `busy`, `forbid`, `system`
and `contend`; `workbench` needs a Workbench disk given with `--workbench`.
The machine gets the devices of `make run`, and disks are copied, never
written. It needs `socat`. The head of the script describes each scenario,
option and column.
[Multiple cores](Multiple-Cores#what-an-idle-machine-costs) shows figures
from one PC.

### The test disk

The build generates a small Amiga floppy for these checks: an OFS volume
named `HombreTest`, packed as a DMS archive. Its programs are 68000
assembly from `tools/m68k/`: a `Version`, a test library, `mousetest`,
`tasktest`, `timertest`, `cgxtest`, `inputtest`, `crashtest`, `spintest`,
which loops while holding `Forbid` (with the argument `n` without it, with
`t` for eight seconds only, with `s` in a program started by `System()`,
and with `f` or `d` so under `Forbid`, `d` after a second's wait), `mpbusy`,
`mpstress` and `manytest` for [several cores](Multiple-Cores#try-it), a
`LoadWB` and a Workbench-started `wbtest`.

On the test disk, `mousetest` opens a window and prints the mouse and
window events it receives. It is a handy first program to try with
`make run`.

### Checking a real Workbench disk

```sh
make check-workbench DISK="path/to/Workbench.dms"
```

Boots a real Workbench 3.1 boot disk and verifies its volume and root
directory, and that its `S:Startup-Sequence` runs through: the assigns,
`AddDataTypes`, `IPrefs`, `LoadWB` and finally `EndCLI`, which closes the
boot shell. More boots skip the Startup-Sequence with
`tools/boot_check.sh --no-startup`, which types Ctrl+D as soon as the
keyboard is ready, and type commands at the shell:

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

Boots the Workbench disk with the Extras disk in DF1:, starts
`Extras3.1:Prefs/WBPattern`, picks a preset and clicks Use, then runs
`LoadWB`. It checks that WBPattern ends cleanly and that the Workbench
reads the backdrop prefs it wrote.

A second boot adds a generated disk of IFF pictures in DF2: and picks one
through the file requester: it types the drawer, double-clicks into it,
drags the scroller to the end of the list, clicks the last picture, OK and
Use. The Workbench then has to show that picture as its backdrop.

## Translator tests

```sh
make test-m68k M68K_TESTS_DIR=<directory>
```

Runs the 68000 cases of the
[SingleStepTests/680x0](https://github.com/SingleStepTests/680x0) suite
through the 68000 translator and compares the registers and memory each
case leaves. The suite is not part of the repository: check it out
elsewhere and give its directory. `M68K_FILES=<glob>` picks some of its
files, for example `M68K_FILES=ADD*`.

## DMS tests

```sh
make test-dms DMS_DIR=<directory>
```

Unpacks every DMS archive below the directory with both `xdms` and the
project's own unpacker and compares the disk images and what `unadf` reads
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
  `;`, to the USB mouse once the command has started. For example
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
  bootable. `--empty OFS|FFS <name>` adds an empty partition, `--size <MiB>`
  grows the last partition to that disk size, and `--gpt4k` puts the disk
  in a GPT on a disk with 4096 byte sectors. `--add <drive>:<path>=<file>`
  copies a host file into a partition, creating the drawers of the path.
- `elf2hunk` turns a 68000 ELF file into an Amiga hunk file. The build
  uses it for the programs of the test disk.
- `mkdisk` builds the test disk.
- `tools/mksplash.py` packs the splash artwork, `assets/splash.jpg`, into
  `assets/splash.rle`: scaled to 1280 pixels across, cut to at most 128
  colours and stored as a palette and runs of palette indices. The kernel
  carries that file and draws the blocks of the progress bar itself. The
  build does not call the script. Run it by hand after changing the
  artwork. It needs Python with Pillow.

## The boot sequence in detail

The [How it works](How-It-Works) page has the short version. This is what
happens step by step:

1. The UEFI loader, `BOOTX64.EFI`, loads `KERNEL.ELF` from the boot disk.
2. It builds page tables, with all memory mapped in the higher half, and
   passes the kernel a `BootInfo` structure holding the memory map, the
   framebuffer and the ACPI RSDP.
3. The kernel draws the splash on the framebuffer, reports on serial port
   COM1 and installs its own GDT, TSS and IDT. A CPU exception prints a
   register dump on the serial port. The kernel then drops the loader's
   identity mapping and sets up per-CPU data for the boot processor. From
   here on the splash's progress bar fills, step by step, until the Amiga
   screen takes the framebuffer.
4. It masks the legacy PICs and starts a 1000 Hz local APIC timer,
   calibrated against the TSC. Waits halt the processor until the next
   interrupt instead of spinning. It then starts the other cores the ACPI
   tables mark enabled, each with a timer of its own, and leaves them
   halted.
5. The kernel scans the PCI bus and drives the virtio-blk floppies by
   polling. It unpacks a DMS archive natively (no compression, SIMPLE and
   HEAVY2), mounts the OFS or FFS volume read-only and prints the volume
   name, the root directory and `S:Startup-Sequence` on the serial port.
   Without a disk, or with a disk it cannot read, it logs why and carries
   on. Then it opens the hard disks on virtio, AHCI and NVMe, reads their
   MBR, GPT and RDB, mounts each Amiga partition through a block cache and
   logs every disk, unit and partition as `hd<n>:` lines.
6. The boot shell runs the disk's `S:Startup-Sequence`, or `C:Version`
   when there is none. Its commands run as translated 68000
   code. A hunk loader loads it, a 68000 JIT translates it block by block
   into x86-64 code in a write-xor-execute code region, and the native
   libraries, written in C++ under `common/libs/`, answer its library
   calls. A library the program opens from the disk's `LIBS:`
   loads and runs as 68000 code too. The program's output and its return
   code appear on the serial port.
7. The HombreShell takes over. exec runs tasks preemptively, on all cores:
   each gets its own kernel stack with a guard page, and tasks are switched
   at the end of each 4 ms time slice, between translated blocks, outside
   Forbid and Disable, and while a task waits. Signals, message ports, semaphores,
   devices and timer.device work across tasks, `Delay` sleeps, and dos
   keeps a context per process, so `Run` and each `NewShell` window run
   their commands side by side.
