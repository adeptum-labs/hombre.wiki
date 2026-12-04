# Performance

On Hombre, SysInfo reports a machine that runs its Dhrystone test hundreds
of times faster than an A600, and about twelve times faster than an A4000.

Hombre does not interpret 68k code. The translator turns each block of 68k
instructions into x86-64 code the first time it runs, and runs the
translated block from then on. A program that spends its time in its own
code therefore runs at the speed of the host, not of a 68000.

## SysInfo's speed screen

SysInfo 4.4 on a PAL machine, after pressing SPEED. Its test runs a
Dhrystone loop and a memory loop and compares the result with the figures
of real Amigas.

![SysInfo's speed comparison on a PAL machine](images/sysinfo-speed-pal.png)

| Figure | Result | What it means |
|---|---|---|
| Dhrystones | about 200 000 to 240 000 | Dhrystone loops per second. Runs differ with the load on the host. |
| Mips | about 210 to 250 | SysInfo's processor speed figure, taken from the Dhrystone result. |
| "You" beside each machine | A600 about 380 to 460, A4000 about 12 | How many times faster this machine runs the test than that Amiga, by SysInfo's own reference figures. |
| Chip Speed vs A600 | about 590 | The memory loop, as a ratio against an A600. |

Every machine in the list, the 68040 A4000 included, comes out slower than
the translated code on a modern host.

## How to read the figures

- **The machine is not a 68000.** The CPU line says 68000 at 7.09 MHz
  because that is what Hombre reports to programs. The translated code
  does not run at 7 MHz.
- **SysInfo times itself with the vertical blank.** It counts frames with a
  vertical blank server and repeats the loop with more work when it ended
  too soon to measure. The frames come from the machine's own clock, and
  the result is a rate.
- **Libraries are native.** exec, graphics and the other Kickstart
  libraries are x86-64 code, so a program that spends its time inside them
  runs faster still. Programs and libraries loaded from disk run as
  translated 68k code.
- **Numbers vary** with the host, the number of cores in use and what else
  the host runs. Treat them as an order of magnitude, not a score to
  compare between machines.
- **Chip speed is a ratio against a real A600**, whose chip memory is
  shared with the custom chips. Hombre's chip memory is ordinary memory.

## What is not measured

SysInfo measures the processor and memory, not the blitter, the copper or
Paula. The [blitter](Amiga-Hardware-Blitter) runs the processor's blits at
once in native code, the [copper](Amiga-Hardware-Copper) runs a program's
list with the beam, and [Paula's channels](Amiga-Hardware-Paula) play.
[The Amiga hardware](Amiga-Hardware) describes them all.
