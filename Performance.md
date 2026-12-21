# Performance

On Hombre with Maximum speed ticked, SysInfo reports a machine that runs
its Dhrystone test hundreds of times faster than an A600, and about twelve
times faster than an A4000. Unticked, SysInfo runs at the speed of the
processor it finds ([below](#sysinfo-and-the-processor-speed)).

Hombre does not interpret 68k code. The translator turns each block of 68k
instructions into x86-64 code the first time it runs, and runs the
translated block from then on. A program that spends its time in its own
code therefore runs at the speed of the host, not of a 68000, unless it
has [taken the machine over](Compatibility-and-Status-Amiga-Hardware#programs-that-take-the-machine-over)
and Maximum speed is not ticked; then it runs at the
speed of the real processor ([processor speed](Processor-Speed)). Code
that runs from chip RAM waits for
[the chip bus](Processor-Speed#the-chip-bus).

## SysInfo's speed screen

SysInfo 4.4 on a PAL machine with Maximum speed ticked, after pressing
SPEED. Its test runs a
Dhrystone loop and a memory loop and compares the result with the figures
of real Amigas.

![SysInfo's speed comparison on a PAL machine](images/sysinfo-speed-pal.png)

- **Dhrystones:** about 200 000 to 240 000 loops per second. Runs differ
  with the load on the host.
- **Mips:** about 210 to 250, SysInfo's processor speed figure, taken from
  the Dhrystone result.
- **"You" beside each machine:** how many times faster this machine runs
  the test than that Amiga, by SysInfo's own reference figures: about 380
  to 460 for an A600, about 12 for an A4000.
- **Chip Speed vs A600:** about 590, the memory loop as a ratio against an
  A600.

Every machine in the list, the 68040 A4000 included, comes out slower than
the translated code on a modern host.

## How to read the figures

- **The machine is not a 68k.** The CPU line names the processor Hombre
  reports to programs, picked on the
  [Hardware tab](System-Monitor#hardware). The translated code of a
  program that uses the system runs at the speed of the host, not at that
  processor's speed; code that runs from chip RAM waits for
  [the chip bus](Processor-Speed#the-chip-bus). SysInfo's test writes
  DMACON, so Hombre takes it for a program that has taken the machine over:
  with Maximum speed unticked it runs at the speed of the real processor
  ([processor speed](Processor-Speed)) while it runs, and the Dhrystone
  figure is about that of an A500 or A1200 (an A600 ratio near 1.4 on a
  68000, near 6 on a 68020). The figures on this page are with the tick on.
- **SysInfo times itself with the vertical blank.** It counts frames with a
  vertical blank server and repeats the loop with more work when it ended
  too soon to measure. The frames come from the machine's own clock, and
  the result is a rate.
- **SysInfo's MHz figure cannot measure a machine this fast.** It times a
  fixed loop in vertical blank frames, and when the loop ends within one
  frame it prints 7.09 MHz (7.16 on NTSC) on purpose, the PAL and NTSC
  figures of a 68000. So SPEED shows 7.09 MHz with the tick on whatever the
  real speed is. Its Dhrystone ratio is the honest figure. Hombre measures
  the speed itself: the [System Monitor](System-Monitor#hardware) shows how
  fast the 68k code really ran, about 7.1 or 14.2 MHz while paced and
  hundreds of MHz as a 68000 or 68020 unpaced.
- **Libraries are native.** exec, graphics and the other Kickstart
  libraries are x86-64 code, so a program that spends its time inside them
  runs faster still. Programs and libraries loaded from disk run as
  translated 68k code.
- **Numbers vary** with the host, the number of cores in use and what else
  the host runs. Treat them as an order of magnitude, not a score to
  compare between machines.
- **Chip speed is a ratio against a real A600**, whose chip memory is
  shared with the custom chips. Hombre's chip memory is ordinary memory.

## SysInfo and the processor speed

Unticked, SysInfo runs paced while its speed test runs, and is given the
machine back when it ends: a program that quits to the shell leaves the
shell at full speed. Ticked, it runs unpaced, and its MHz line reads 7.09
as above.

## What is not measured

SysInfo measures the processor and memory, not the blitter, the copper or
Paula. The [blitter](Amiga-Hardware-Blitter) runs the processor's blits at
once in native code, the [copper](Amiga-Hardware-Copper) runs a program's
list with the beam, and [Paula's channels](Amiga-Hardware-Paula) play.
[The Amiga hardware](Amiga-Hardware) describes them all.
