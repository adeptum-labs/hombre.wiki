# Getting started

One command builds Hombre from source and boots it in QEMU with your own
Workbench disks:

```sh
git clone --recurse-submodules https://github.com/adeptum-labs/hombre.git
cd hombre
make run DISK="path/to/Workbench.dms" DISK1="path/to/Extras.dms"
```

This page covers what you need for that, how to add a hard disk that keeps
your files, and what to try first.

## What you need

A Linux PC with KVM, and these tools.
[Supported hardware](Supported-Hardware) lists what Hombre itself needs
from the machine.

| Tool | Used for |
|---|---|
| clang 14 or newer | Builds the UEFI loader. |
| g++ 12 or newer | Builds the kernel, the BIOS loader and the host tests. |
| GNU binutils with the i386pep target | Links the UEFI loader. |
| `binutils-m68k-linux-gnu` | Assembles the 68000 programs of the test disk, for `make run`, `make check` and `make test`. |
| GNU make | Runs the build. |
| mtools and sgdisk | Build the boot disk image. |
| QEMU with KVM, and OVMF at `/usr/share/OVMF` | Run Hombre. |
| The Wuffs submodule | Decodes PNG and JPEG pictures. `git submodule update --init` fetches it into an existing clone. |
| `socat` | Only for `make check` and the probe script, which type on the USB keyboard. |
| Python 3 | Only for `make test`. |
| `xdms` and `unadf` | Only for `make test-dms`. |

On Debian or Ubuntu:

```sh
sudo apt install clang g++ binutils binutils-m68k-linux-gnu make \
    mtools gdisk qemu-system-x86 ovmf socat
```

## Your Workbench disks

Hombre ships no AmigaOS files and needs no Kickstart ROM. Bring your own,
legally owned AmigaOS disks as **ADF** images, raw copies of a floppy, or
**DMS** archives, which Hombre unpacks itself.

Start with the AmigaOS 3.1 **Workbench** disk, and add **Extras** for
Calculator and the other tools. Image the floppies you own, or buy a
licensed package with the disks as ADF files, such as Cloanto's Amiga
Forever Plus Edition.

No disks at hand? `make run` without `DISK=` boots a small test disk that
the build generates.

## Boot

```sh
make run DISK="Workbench.dms" DISK1="Extras.dms"
```

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- `DISK=` is the floppy in **DF0:**, the boot disk; `DISK1=` to `DISK3=`
  are **DF1:** to **DF3:**. A path may contain spaces.
- To swap disks while Hombre runs, put the images on a hard disk and use
  the [system monitor](System-Monitor#floppy-disks).
- The machine has four cores, and Amiga tasks run on all of them
  ([Multiple cores](Multiple-Cores)). `SMP=` sets another number.
- `make` alone builds the boot image, `build/hombre.img`, without starting
  it.

A QEMU window opens with the splash. Then the **Hombre Workbench** screen
appears and HombreShell runs the disk's `S:Startup-Sequence`. On the
Workbench 3.1 disk it ends with `LoadWB` and `EndCLI`, so you land on the
Workbench and the shell closes. Press **Ctrl+D** during the boot to stop
the script and keep a prompt such as `1.Workbench3.1:>`.

The terminal you ran `make run` from is the machine's serial port and
shows the kernel's messages.

### When nothing can start

![The sad disk](images/sad-disk.png)

With DF0: empty and no bootable hard disk partition, or with a disk that
cannot be read or started, Hombre shows a floppy that blinks and sheds a
tear. The terminal says why. Hombre waits there for a disk in DF0:. Swap
one in, or press **F12** and insert an image from a hard disk partition
with the [system monitor](System-Monitor#at-the-sad-disk).

A disk with no file system but a boot block of its own, as many games
have, is [started from that block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block).
In a running system it is
[a disk that is not a DOS disk](System-Monitor#disks-without-a-file-system).

## Hard disks

A hard disk image keeps what you write. Make one with `mkhdf`, the build's
hard disk tool:

```sh
make build/tools/mkhdf
build/tools/mkhdf --size 128 dh0.hdf "path/to/Workbench.dms"
make run HDF=dh0.hdf
```

That disk has one bootable partition, DH0:, holding a copy of the
Workbench disk. With `HDF=` and no `DISK=`, DF0: stays empty and Hombre
boots from the hard disk. More floppies on the command line give more
partitions, DH1: and on.

```sh
build/tools/mkhdf --size 128 --empty FFS Work work.hdf
make run DISK="Workbench.dms" HDF=work.hdf
```

That one is an empty FFS partition named Work, beside the Workbench floppy.

- `HDF=` is the first hard disk, `HDF1=` to `HDF3=` the others. Each is an
  RDB-partitioned disk or a bare DOS volume, formats WinUAE uses as well.
- Hombre writes to the image file. `HDF_SNAPSHOT=1` keeps every write in
  QEMU and leaves the file as it was.
- `HDF_BUS=ahci` puts the disks on the SATA controller, `HDF_BUS=nvme` on
  NVMe controllers. `HDF_SECTOR=4096` gives the NVMe disks 4096 byte
  sectors.
- With a floppy in DF0: and a bootable partition, the higher boot priority
  wins. The floppy counts as 5.
- `build/tools/adftool ls dh0.hdf` and `adftool cat dh0.hdf <file>` read
  the first partition from the host.

`--add <drive>:<path>=<file>` copies a host file into a partition, so the
system monitor can insert a floppy image from there:

```sh
build/tools/mkhdf --size 128 --empty FFS Work \
    --add "DH0:Disks/Extras.dms=path/to/Extras.dms" work.hdf
```

HDToolBox, in the `HDTools` drawer of the Install disk, works on these
disks.

## First steps

### In the shell

![HombreShell running commands](images/shell.png)

Type at the prompt and press Enter:

```
version
dir
info
list c:
type s:startup-sequence
```

Then write something to the Ram Disk:

```
makedir ram:work
copy s:startup-sequence ram:work
list ram:work
```

The [HombreShell](HombreShell) page lists every builtin, command and key.

### On the Workbench

If you stopped the Startup-Sequence with Ctrl+D, type `loadwb`. The disk
icons appear on the right. Then:

1. Double-click the **Workbench3.1** disk, then **Utilities**, then
   **Clock**.
2. Double-click the **Extras3.1** disk, then **Tools**, then
   **Calculator**.
3. Hold the right mouse button for the menus. Try **Workbench > Backdrop**
   and **Workbench > About...**.
4. Drag a window by its title bar; resize it from its bottom-right corner.
5. Open **Prefs** on Extras3.1 and double-click **Palette**. Pick a colour,
   click in the colour wheel and click **Use**. The Workbench comes back
   in your colours.

Click inside the QEMU window to give it the mouse; its title bar shows the
keys that release it. Close the window to stop the machine.

## Good to know

- **The keyboard layout is Swedish.** Letters and digits are where you
  expect them, but on another layout some characters move. On a US
  keyboard:

  | To type | Press the key labelled |
  |---|---|
  | `:` | Shift + `.` |
  | `/` | Shift + `7` |
  | `-` | `/` |
  | `*` | Shift + `\` |
  | `?` | Shift + `-` |
  | `(` and `)` | Shift + `8` and Shift + `9` |

- **Floppies are read-only.** Your images are never changed. Keep your
  files on a [hard disk](#hard-disks), or in `RAM:`, which is empty again
  after a restart.
- **F12 opens the [system monitor](System-Monitor),** which shows what the
  machine is doing and stops a program that hangs.
- **An idle Hombre is light on your PC.** Cores with nothing to run sleep
  ([The scheduler](Scheduler#what-an-idle-machine-costs)).
- **The shell opens full screen.** Shrink it with the size gadget to move
  it. When the Workbench starts, the shell moves to the lower part of the
  screen by itself.

## Next

The [Feature tour](Feature-Tour) shows what to try, and
[Compatibility and status](Compatibility-and-Status) what runs today.
