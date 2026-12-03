# Getting started

You build Hombre from source and boot it in QEMU. One command builds
everything and starts the machine.

```sh
git clone --recurse-submodules https://github.com/adeptum-labs/hombre.git
cd hombre
make run DISK="path/to/Workbench.dms" DISK1="path/to/Extras.dms"
```

## What you need

A Linux PC with KVM, and these tools. [Supported hardware](Supported-Hardware)
lists what Hombre itself needs from the machine.

| Tool | Used for |
|---|---|
| clang 14 or newer | Builds the UEFI loader. |
| g++ 12 or newer | Builds the kernel and the host tests. |
| GNU binutils with the i386pep target | Links the loader. |
| `binutils-m68k-linux-gnu` | Assembles the 68000 programs of the test disk, for `make run`, `make check` and `make test`. |
| GNU make | Runs the build. |
| mtools and sgdisk | Build the boot disk image. |
| QEMU with KVM, and OVMF at `/usr/share/OVMF` | Run Hombre. |
| The Wuffs submodule | Decodes PNG and JPEG pictures. `git submodule update --init` fetches it into an existing clone. |
| `socat` | Only for `make check` and the probe script, which type on the USB keyboard. |
| Python 3 | Only for `make test`. |
| `xdms` and `unadf` | Only for `make test-dms`. |

On Debian or Ubuntu the packages are:

```sh
sudo apt install clang g++ binutils binutils-m68k-linux-gnu make \
    mtools gdisk qemu-system-x86 ovmf socat
```

## Your Workbench disks

Hombre ships no AmigaOS files. You bring your own, legally owned AmigaOS
disks as floppy images:

- **ADF**, a raw image of a floppy, or
- **DMS**, a DiskMasher archive. Hombre unpacks it by itself.

The AmigaOS 3.1 **Workbench** disk is the one to start with. Add **Extras**
for Calculator and the other tools. Ways to get the images:

- Image the original floppies you own.
- Buy a licensed AmigaOS 3.1 package that includes the Workbench disks as
  ADF files, such as Cloanto's Amiga Forever Plus Edition.

No Kickstart ROM is needed.

No disks at hand? Run `make run` without `DISK=`. Hombre then boots a small
test disk that the build generates, with a few test programs on it.

## Boot

```sh
make run DISK="Workbench.dms" DISK1="Extras.dms"
```

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- `DISK=` is the floppy in **DF0:**, the boot disk, and `DISK1=`, `DISK2=`
  and `DISK3=` are **DF1:** to **DF3:**. A path may contain spaces.
- To swap disks while Hombre runs, put the images on a hard disk and use
  the [system monitor](System-Monitor#floppy-disks).
- The machine has four processor cores, and Amiga tasks run on all of them
  ([Multiple cores](Multiple-Cores)). `SMP=` sets another number.
- `make` alone builds the boot image, `build/hombre.img`, without starting
  it.

A QEMU window opens with the splash, whose bar fills while Hombre starts.
Then the **Hombre Workbench** screen appears, and the HombreShell window
runs the disk's `S:Startup-Sequence`, as an Amiga does. The Workbench 3.1
disk's ends with `LoadWB` and `EndCLI`, so you land on the Workbench and
the shell closes.

To get the shell instead, press **Ctrl+D** while Hombre boots. That stops
the Startup-Sequence and leaves a prompt such as `1.Workbench3.1:>`.

The terminal you started `make run` from shows the kernel's own messages.
It is wired to the machine's serial port.

### When nothing can start

![The sad disk](images/sad-disk.png)

With no disk to boot from, Hombre shows a floppy that blinks and sheds a
tear. That happens with DF0: empty and no bootable hard disk partition,
and with a disk that cannot be read or started. The terminal says why.

A disk with no file system but a boot block of its own, as many games
have, is [started from that block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block).

## Hard disks

A hard disk image gives you a disk that keeps what you write. Make one with
`mkhdf`, the build's hard disk tool:

```sh
make build/tools/mkhdf
build/tools/mkhdf --size 128 dh0.hdf "path/to/Workbench.dms"
make run HDF=dh0.hdf
```

That disk has one bootable partition, DH0:, with a copy of the Workbench
disk on it. With `HDF=` and no `DISK=`, DF0: stays empty and Hombre boots
from the hard disk. Give `mkhdf` more floppies for more partitions, DH1:
and on.

```sh
build/tools/mkhdf --size 128 --empty FFS Work work.hdf
make run DISK="Workbench.dms" HDF=work.hdf
```

That one is an empty FFS partition named Work, next to the Workbench
floppy in DF0:.

- `HDF=` is the first hard disk, `HDF1=` to `HDF3=` the others. Each is an
  RDB-partitioned disk or a bare DOS volume, the formats WinUAE uses as
  well.
- Hombre writes to the image file. Add `HDF_SNAPSHOT=1` to keep every write
  in QEMU and leave the file as it was.
- `HDF_BUS=ahci` puts the disks on the SATA controller and `HDF_BUS=nvme`
  on NVMe controllers. `HDF_SECTOR=4096` gives the NVMe disks 4096 byte
  sectors.
- With a floppy in DF0: and a bootable partition, the higher boot priority
  wins. The floppy counts as 5.
- `build/tools/adftool ls dh0.hdf` and `adftool cat dh0.hdf <file>` read
  the first partition from the host.

`--add <drive>:<path>=<file>` copies a file from the host into the
partition of that drive, so a floppy image can be inserted from the system
monitor:

```sh
build/tools/mkhdf --size 128 --empty FFS Work \
    --add "DH0:Disks/Extras.dms=path/to/Extras.dms" work.hdf
```

HDToolBox from the Install disk works on these disks. Start it from the
`HDTools` drawer.

## First steps

### In the shell

Type at the prompt and press Enter:

```
version
dir
info
list c:
type s:startup-sequence
```

![HombreShell running commands](images/shell.png)

Write something to the Ram Disk:

```
makedir ram:work
copy s:startup-sequence ram:work
list ram:work
```

The [HombreShell](HombreShell) page lists every builtin, command and key.

### On the Workbench

The Startup-Sequence brings up the Workbench by itself. If you stopped it
with Ctrl+D, type `loadwb`. The disk icons appear on the right. Then:

1. Double-click the **Workbench3.1** disk icon, then the **Utilities**
   drawer, then **Clock**.
2. Double-click the **Extras3.1** disk icon, then **Tools**, then
   **Calculator**.
3. Hold the right mouse button to see the menus. Try
   **Workbench > Backdrop** and **Workbench > About...**.
4. Drag a window by its title bar. Resize it with the gadget in its
   bottom-right corner.
5. Open **Prefs** on the Extras3.1 disk and double-click **Palette**. Pick
   a colour, click in the colour wheel and click **Use**. The Workbench
   comes back in your colours.

Click inside the QEMU window to give it the mouse. QEMU shows the key
combination that releases the mouse in its title bar. To stop the machine,
close the QEMU window.

## Good to know

- **The keyboard layout is Swedish.** Letters and digits are where you
  expect them. On a keyboard with another layout, some characters sit on
  other keys. For a US keyboard:

  | To type | Press the key labelled |
  |---|---|
  | `:` | Shift + `.` |
  | `/` | Shift + `7` |
  | `-` | `/` |
  | `*` | Shift + `\` |
  | `?` | Shift + `-` |
  | `(` and `)` | Shift + `8` and Shift + `9` |

- **Floppies are read-only.** Your floppy images are never changed. Write
  to a [hard disk](#hard-disks) to keep your files, or to `RAM:`, which
  lives in memory and is empty again after a restart.
- **F12 opens the [system monitor](System-Monitor).** It shows what the
  machine is doing and stops a program that hangs.
- **An idle Hombre is light on your PC.** Cores with nothing to run sleep.
  See [The scheduler](Scheduler#what-an-idle-machine-costs).
- **The shell opens full screen.** Shrink it with the size gadget if you
  want to move it. When the Workbench starts, the shell moves to the lower
  part of the screen by itself, so the disk icons and drawers are in view.

## Next

- [Feature tour](Feature-Tour): what to try.
- [Compatibility and status](Compatibility-and-Status): what runs today.
- [Developer notes](Developer-Notes): tests, boot checks and tracing.
