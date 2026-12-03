# The system

What [Compatibility and status](Compatibility-and-Status) says about the
system under the programs: the machine, the libraries, sound, the disks
and the tools around them.

## Processor, memory and tasks

| Area | Today |
|---|---|
| Where it runs | QEMU with KVM. See [Supported hardware](Supported-Hardware). |
| Processor | x86-64, 64-bit kernel, UEFI or legacy BIOS boot, up to 32 cores. |
| Boot | A splash with a progress bar, then the boot disk's `S:Startup-Sequence`, or the [boot block](Compatibility-and-Status-Programs#disks-with-their-own-boot-block) of a disk without a file system. |
| 68k translator | The 68000 instruction set, translated block by block to x86-64. |
| Memory for Amiga programs | 64 MB chip memory and up to 512 MB fast memory, with 32-bit addresses. |
| Multitasking | Preemptive, with 4 ms time slices. As many tasks and DOS processes as memory allows. Signals, message ports, semaphores and devices work across tasks. A process that detaches from its command, as IPrefs does, keeps running. `Cause` and `PA_SOFTINT` ports run [software interrupts](Amiga-Hardware-Exceptions#software-interrupts). |
| Multiple cores | Tasks run side by side, one on each core. `Forbid`, `Disable` and the AmigaOS locks still exclude other tasks, and cores with nothing to run sleep. See [Multiple cores](Multiple-Cores). |

## Libraries, sound and clock

| Area | Today |
|---|---|
| Native libraries | exec, dos, intuition, graphics, layers, gadtools, icon, workbench, utility, keymap, expansion, version and cybergraphics (version 41), plus timer.device, input.device, console.device, audio.device, scsi.device, trackdisk.device, battclock.resource and picture.datatype. See [Library coverage](Library-Coverage). |
| Libraries on disk | A 68000 library in `LIBS:` is loaded and run like a program. |
| Sound | audio.device with four Paula-style channels, and Paula's registers driven by a program, played through Intel HD Audio. |
| Clock | Time and date from the PC's real-time clock. |

## Disks and files

| Area | Today |
|---|---|
| Disk images | ADF and DMS floppies (uncompressed, SIMPLE and HEAVY2 tracks). Hard disk images (HDF) with an RDB or a bare DOS volume. |
| Hard disks | Up to eight disks on virtio, SATA (AHCI) or NVMe, with Amiga partitions on the whole disk or inside an MBR or a GPT. See [Supported hardware](Supported-Hardware#disks). |
| File systems | OFS and FFS. Read-only on floppies; read and written on hard disk partitions with 512 byte blocks. DIRCACHE volumes mount read-only; long-name volumes (`DOS\6` and `DOS\7`) are not read yet. A writable Ram Disk. File notification with `StartNotify`. |
| Drives | DF0: to DF3:, up to eight hard disk partitions as DH0: and on, and RAM:. The boot volume is the one with the highest boot priority. |

## Tools around the system

| Area | Today |
|---|---|
| System monitor | F12 opens a monitor outside the Amiga system: processor and memory use, the tasks, suspend, end and reboot, floppy swaps and the sound volume. See [System monitor](System-Monitor). |
| Resource tracking | A program's files, locks and windows are closed when it ends. Ending it from the system monitor frees its memory too. See [Resource tracking](Resource-Tracking). |

## See also

- [Display and input](Compatibility-and-Status-Display-and-Input) for
  screens, windows, the keyboard and the mouse.
- [Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware)
  for the chips programs can drive themselves.
