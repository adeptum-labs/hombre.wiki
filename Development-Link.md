# Development link

With the development link, a PC drives a running Hombre over the network:
run a program you just built, put a floppy image in a drive, read the log
or try a new kernel, without carrying a stick between the machines. The PC
side is one Python script, `tools/devlink.py`. The link is off until you
switch it on, and it serves only PCs you have paired.

## Turning it on

Hombre needs a [network](Networking). Press **F12**, pick the **Network**
tab (`3`), press `d` for the Dev link page and `o` to switch it on. It
listens on TCP port 6510.

The PC needs Python 3 and its `cryptography` package.

## Pairing

1. On the Dev link page, press `p`. Pairing stays open for two minutes.

   ![The Dev link page with pairing open](images/devlink-pairing.png)

2. On the PC, give Hombre's address, which the Network tab shows:

       python3 tools/devlink.py pair <address>

3. Both sides now show a six-digit code. If they match, press `y` on
   Hombre and answer `y` on the PC.

   ![The pairing code on Hombre](images/devlink-code.png)

The paired PC is now listed on the page, with a fingerprint of its key.

![A paired PC in the list](images/devlink-paired.png)

The PC makes its key pair the first time and keeps it, with the list of
paired machines, in `~/.config/hombre` (`%APPDATA%\hombre` on Windows,
`~/Library/Application Support/hombre` on macOS). `--name` sets what
Hombre calls the PC and `--host-name` what the PC calls Hombre; `--host`,
put before the command, picks one when you have paired several. Hombre
keeps its own key, the paired PCs and the on switch on a writable boot
stick.

To remove a PC, select it with Up and Down and press `r`.

## Commands

    devlink.py ping                      # is it there, which kernel and commit
    devlink.py run hello                 # send a program and run it
    devlink.py run C:Version             # run a program already there
    devlink.py put notes.txt RAM:notes   # send a file
    devlink.py insert game.adf           # put a disk in DF0:
    devlink.py insert extras.adz DF1:
    devlink.py eject DF1:
    devlink.py insert tools.lha          # mount an archive as LH0:
    devlink.py eject LH0:                # unmount it
    devlink.py log -f                    # follow the log, Ctrl+C ends
    devlink.py shot                      # save the screen as a PNG
    devlink.py shot sad.png              # ... under this name
    devlink.py boot build/KERNEL.ELF     # try a kernel once
    devlink.py install build/KERNEL.ELF  # keep it on the boot stick
    devlink.py save                      # keep the running kernel
    devlink.py save --clear              # back to KERNEL.ELF
    devlink.py reboot                    # restart Hombre
    devlink.py reboot --reset            # reset the whole machine
    devlink.py key f12                   # press keys on Hombre's keyboard
    devlink.py type --enter 'dir sys:'   # type text
    devlink.py mouse --abs 320 200 left  # move and click the mouse
    devlink.py joy 2 up+fire             # work a joystick
    devlink.py script demo.txt           # a timed sequence of these

`devlink.py <command> --help` says more about each.

**Programs.** `run` takes a file on the PC, which it sends to `RAM:` first,
or a path on Hombre. Arguments follow the program. The output comes back
to the terminal and the tool exits with the program's return code. Ctrl+C
sends the program a break; a second Ctrl+C leaves the tool. `put` writes
to `RAM:<name>` unless you give another place.

**Floppy images.** `insert` takes ADF images and ADZ and DMS archives, for
DF0: to DF3: (`0` to `3` work too). It replaces the disk in the drive. The
image stays in memory only.

**Archives.** `insert` of an LHA or LZX file mounts it as an
[archive volume](Archive-Volumes) and says which: `Mounted tools as
LH0:.` The tool knows an archive by its first bytes, not by its name.

- The archive takes the lowest free `LH<n>:` or `LZ<n>:`. Naming a drive
  with it is an error.
- The volume is named after the file. A byte of the name outside
  printable ASCII becomes `_`, so `Café.lha` in UTF-8 mounts as `Caf__`.
- The whole file is sent and kept in memory until the archive is
  unmounted.
- `eject LH0:` or `eject LH0` unmounts it: `Ejected LH0:.` While files or
  locks are open on the volume, the tool waits 30 seconds, or as long as
  `--timeout` says if that is more. Then it gives up with `LH0: eject
  waiting, files or locks open.` and exit code 5. In Hombre the unmount
  still waits: it goes through once the volume is free, or press `E` on
  its row of the [Disks tab](System-Monitor-Disks#unmount) to give it up.
- A file that is neither a floppy image nor an archive ends with exit
  code 4.

**Kernels.** Hombre checks a kernel as the boot loader would and refuses
one that fails. `boot` restarts into it and writes nothing, so the next
reset brings back the kernel on the stick. `install` writes it to
`HOMBRE.KRN`, which starts instead of `KERNEL.ELF` from the next boot on.
`KERNEL.ELF` is never touched: hold Shift, or press a key when the loader
offers it, to start it.

**Input.** `key`, `type`, `mouse`, `joy` and `script` press keys, move the
mouse and work the joysticks as if the machine's own devices did, which
helps with a machine you cannot sit at. See
[Typing and pointing over the link](Development-Link-Input).

At the [sad disk](Getting-Started#when-nothing-can-start), `insert` of a
bootable disk in DF0: boots it, and `run` starts the system without a
disk. Close the System screen first if it is open.

What starts the system at the sad disk, and what never does:

- Starts it: `run`, `put`, and `insert` or `eject` of an archive, because
  they need dos. The tool asks again every second while Hombre answers
  `not ready`, and the sad disk starts the system for as long as the PC
  keeps asking. The log says `asked for dos: the sad disk starts the
  system`.
- Does not start it: a request the PC gave up on, or one that came while
  the System screen was open. The screen holds the request back and keeps
  nothing, so closing it minutes later leaves the sad disk as it was. The
  PC says `not ready: close the monitor`.
- Never starts it: `ping`, `log`, `shot`, `input` and the other input
  commands, `insert` of a disk image, `eject DF0:` to `DF3:`, `save`, `boot`,
  `install` and `reboot`. Any number of them leaves the sad disk alone.

## Screenshots

    devlink.py shot
    devlink.py shot desk.png

`shot` saves what Hombre's display shows at that moment as a PNG on the
PC. Without a name the file is `hombre-shot-YYYYMMDD-HHMMSS.png` in the
current directory, and `-2`, `-3` and so on when that name is taken. With a
name it overwrites that file. It is meant for a PC you cannot take a
screenshot of, such as a laptop with no serial port, and it works in every
state:

- the [sad disk](Getting-Started#when-nothing-can-start), the boot log and
  the F12 System screen, **STOPPED** screen included;
- a running program or demo, with the chip set's picture and its border;
- a Workbench or RTG screen.

**What is saved.** The whole display as it is shown, after everything is
drawn into it: the screen's full size (1280x800 in QEMU by default,
1440x900 on the Zepto Znote), the mouse pointer where it is drawn and the
System screen if it is open. The file is a 24-bit RGB PNG. The same holds for the GeForce's
display, the VESA framebuffer and QEMU's Bochs display, on one core or
several.

**Nothing changes on Hombre.** A shot at the sad disk does not start the
system, and it starts no program. Hombre sets memory aside for one screen
once the link is on, about 5 MB at 1440x900.

**How long it takes.** Hombre reads the picture from the display's own
memory, which is slow on some graphics cards, and the first core works on
it a little at a time while the machine goes on. The tool prints both
times:

    Saved 1280x800 to hombre-shot-20261222-143012.png: read in 52 ms, 2246 bytes in 0.0 s.

*read* is how long Hombre took to read its display, *bytes* the packed
size sent to the PC and the time that took. In QEMU the whole shot takes
well under a second: reading 1280x800 takes under 0.1 s. A graphics card
whose memory is slow to read, as a laptop's can be, takes longer, up to
about a second at 1440x900, and the first core runs slower meanwhile. How
well the picture packs decides the transfer: a flat screen is a few
kilobytes, a busy demo frame some tens of kilobytes.

**A moving picture.** Hombre does not stop what draws on the screen while
it reads, so a picture that moves, such as a demo, can show a band from one
frame above a band from the next. A picture that stands still, the sad
disk, the System screen, a Workbench screen, comes out exactly.

**Exit codes.** 0 saved; 1 Hombre refused (no display to read, out of
memory, busy) or the file cannot be written; 2 cannot connect; 3 Hombre's
kernel is too old or sent a broken picture.

**An older kernel.** A kernel from before `shot` answers the link with
an older version number (below 3), and the tool says so without sending anything: `This Hombre's
kernel does not know shot: start a newer one (boot or install).` Send it a
newer kernel with `boot` or `install`.

![The sad disk, saved with devlink.py shot](images/devlink-shot.png)

## After a crash

When the kernel fails, every task stops, but the link stays up if it was on.
F12 still opens the System screen, which says **STOPPED** and why.

![The System screen after a failure](images/devlink-stopped.png)

`log`, `shot`, `boot`, `reboot` and `ping` still work, so you can read what
happened, save the screen with its report, start a fixed kernel and carry on
without touching the machine. The other commands are refused, and nothing
is written to a disk.

## With QEMU

Give the machine a network card and forward the port:

    -nic none -netdev user,id=net0,hostfwd=tcp::16510-:6510
    -device virtio-net-pci,disable-legacy=on,netdev=net0

Then pair with `127.0.0.1:16510`. Add a writable boot stick to keep the
pairing from one boot to the next.

## Limits

- One connection at a time, and up to four paired PCs. A `shot` cannot
  connect while another `devlink.py` is connected, for example a `run`
  waiting for its program: a second Ctrl+C leaves `run`, and the program
  keeps running.
- `put`, `run` and kernels take files up to 12 MiB, floppy images up to
  4 MiB. An archive may be as large as the free memory holds.
- Input is played one list of events at a time, at most 2047 events in a
  list, and never more than six keys are down at once.
- Paths are at most 255 printable ASCII characters, arguments 511.
- The traffic is encrypted, but anyone who holds a paired PC's key file can
  run programs and kernels on the machine and see its screen, the System
  screen's network page included. The boot stick holds Hombre's own key.
