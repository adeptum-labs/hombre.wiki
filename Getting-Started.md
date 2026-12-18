# Getting started

One command builds Hombre from source and boots it in QEMU with your own
Workbench disks:

```sh
git clone --recurse-submodules https://github.com/adeptum-labs/hombre.git
cd hombre
make run DISK="path/to/Workbench.dms" DISK1="path/to/Extras.dms"
```

To run Hombre on a real PC instead, see [Installation](Installation).

## What you need

A Linux PC with KVM, and:

- **clang 14 or newer** builds the UEFI loader, and **GNU binutils with
  the i386pep target** links it.
- **g++ 12 or newer** builds the kernel, the BIOS loader and the host
  tests. **GNU make** runs the build.
- **`binutils-m68k-linux-gnu`** assembles the 68000 programs of the test
  disk, for `make run`, `make check` and `make test`.
- **mtools and sgdisk** build the boot disk image, and **Python 3** packs
  the themes.
- **QEMU with KVM, and OVMF at `/usr/share/OVMF`,** run Hombre.
- **Two submodules:** Wuffs decodes PNG and JPEG pictures, and lwIP is
  the network stack. `git submodule update --init` fetches them into an
  existing clone.

On Debian or Ubuntu:

```sh
sudo apt install clang g++ binutils binutils-m68k-linux-gnu make \
    mtools gdisk qemu-system-x86 ovmf socat
```

`socat` is only for the boot checks and the probe script, which type on
the USB keyboard. `xdms` and `unadf` are only for `make test-dms`. The
[developer notes](Developer-Notes) describe the tests, and
[Supported hardware](Supported-Hardware) lists what Hombre itself needs
from the machine.

## Your Workbench disks

Hombre ships no AmigaOS files and needs no Kickstart ROM. Bring your own,
legally owned AmigaOS disks as **ADF** images, raw copies of a floppy, or
as **DMS** or **ADZ** archives, which Hombre unpacks itself. An ADZ is a
gzip-compressed ADF.

Start with the AmigaOS 3.1 **Workbench** disk, and add **Extras** for
Calculator and the Preferences editors. Image the floppies you own, or buy
a licensed package with the disks as ADF files, such as Cloanto's Amiga
Forever Plus Edition.

No disks at hand? `make run` without `DISK=` boots a small test disk that
the build generates.

## Boot

```sh
make run DISK="Workbench.dms" DISK1="Extras.dms"
```

![Floppy images in DF0: to DF3:](images/floppy-drives.svg)

- `DISK=` is the floppy in **DF0:**, the boot disk. `DISK1=` to `DISK3=`
  are **DF1:** to **DF3:**. A path may contain spaces.
- `make run` gives these disks to the machine read-only, so they are
  write-protected and your images are never changed. An ADF inserted from a
  hard disk partition, a USB stick or `BOOT:`
  [can be written](System-Monitor-Disks#writing-to-floppies).
- The machine has four cores. `SMP=` sets another number.
- `make` alone builds the boot image, `build/hombre.img`, without starting
  it.

A QEMU window opens with the splash. Then HombreShell runs the disk's
`S:Startup-Sequence`. On the Workbench 3.1 disk that ends on the Workbench.
Press **Ctrl+D** during the boot to stop the script and keep a prompt such
as `1.Workbench3.1:>`.

Click inside the QEMU window to give it the mouse; its title bar shows the
keys that release it. Close the window to stop the machine. The terminal
you ran `make run` from is the machine's serial port and shows the
kernel's messages.

### When nothing can start

![The sad disk](images/sad-disk.png)

With DF0: empty and no bootable hard disk partition, or with a disk that
cannot be read or started, Hombre shows a floppy that blinks and sheds a
tear. The terminal says why. Hombre waits there for a disk in DF0:. Press
**F12** and insert one with the
[system monitor](System-Monitor-Disks).

## Hard disk images

A hard disk image keeps what you write. Make one with `mkhdf`:

```sh
make build/tools/mkhdf
build/tools/mkhdf --size 128 dh0.hdf "path/to/Workbench.dms"
make run HDF=dh0.hdf
```

That disk has one bootable partition, DH0:, holding a copy of the
Workbench disk. With `HDF=` and no `DISK=`, DF0: stays empty and Hombre
boots from the hard disk. More floppies on the command line give more
partitions.

```sh
build/tools/mkhdf --size 128 --empty FFS Work \
    --add "DH0:Disks/Extras.dms=path/to/Extras.dms" work.hdf
make run DISK="Workbench.dms" HDF=work.hdf
```

That one is an empty FFS partition named Work, beside the Workbench
floppy. `--add` copies a host file into it, here a floppy image the system
monitor can insert later.

- `HDF=` is the first hard disk, `HDF1=` to `HDF3=` the others. Each is an
  RDB-partitioned disk or a bare DOS volume, formats WinUAE uses as well.
- **Hombre writes to the image file.** `HDF_SNAPSHOT=1` keeps every write
  in QEMU and leaves the file as it was.
- `HDF_BUS=ahci` puts the disks on a SATA controller, `HDF_BUS=ide` on an
  IDE one, `HDF_BUS=nvme` on NVMe. `HDF_SECTOR=4096` gives the NVMe disks 4096 byte sectors.
- With a floppy in DF0: and a bootable partition, the higher boot priority
  wins. The floppy counts as 5.
- `build/tools/adftool ls dh0.hdf` and `adftool cat dh0.hdf <file>` read
  the first partition from the host.

## Archives

An `.lha` or `.lzx` file starts as a volume of its own, with nothing
unpacked:

```sh
make run DISK="Workbench.dms" LH0="Nexus 7 (The Party 1994).lha" LZ0=tools.lzx
```

- `LH0=`, `LH1=` and on are LHA archives and mount as **LH0:**, **LH1:**
  and on. `LZ0=` and on are LZX archives and mount as **LZ0:** and on.
  Any number works; there is no highest one.
- A path may contain spaces. The file name itself may not hold any of
  `" * : < > ? \ |`. With an accented letter in it, or more than 63
  characters, the archive is skipped at boot and the terminal says so.
- The volume is named after the file: `tools.lzx` is `tools:`.
- `make run` copies the files into a boot image of its own,
  `build/hombre-archives.img`, under `ARCHIVES/LH0/` and so on. Your files
  are never changed, and what you write to the volume stays in memory.

[Archive volumes](Archive-Volumes) has the formats that are read and what
the volumes can do.

## First steps

In the shell, type a command and press Enter:

```
dir
list c:
type s:startup-sequence
makedir ram:work
copy s:startup-sequence ram:work
```

On the Workbench (type `loadwb` if you stopped the Startup-Sequence):

1. Double-click the **Workbench3.1** disk, then **Utilities**, then
   **Clock**.
2. Double-click the **Extras3.1** disk, then **Tools**, then
   **Calculator**.
3. Hold the right mouse button for the menus. Try **Workbench > About...**.
4. Open **Prefs** on Extras3.1 and double-click **Palette**. Pick a colour,
   click in the colour wheel and click **Use**.
5. Press **F12** for the [system monitor](System-Monitor).

## Good to know

- **The keyboard layout is Swedish.** Letters and digits are where you
  expect them. On a US keyboard, `:` is Shift+`.`, `/` is Shift+`7`, `-` is
  the `/` key, `*` is Shift+`\`, `?` is Shift+`-`, and `(` and `)` are
  Shift+`8` and Shift+`9`.
- **Keep your files on a hard disk image.** `RAM:` is empty again after a
  restart.
- **The shell opens full screen.** Shrink it with the size gadget to move
  it. When the Workbench starts, the shell moves to the lower part of the
  screen by itself.
- **An idle Hombre is light on your PC.** Cores with nothing to run sleep.

Next: the [Feature tour](Feature-Tour) shows what to try, and
[HombreShell](HombreShell) lists the commands and keys.
