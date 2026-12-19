# Library coverage

Hombre has no Kickstart ROM: the ROM libraries it provides are its own C++
code. This page counts how much of each it has, against the functions the
developer kit for AmigaOS 3.9 lists. Each function's code was read to
decide.

| Library | Implemented | Functions in 3.9 | Coverage |
|---|---:|---:|---:|
| gadtools.library | 19 | 19 | 100% |
| keymap.library | 4 | 4 | 100% |
| dos.library | 140 | 154 | 91% |
| utility.library | 34 | 38 | 89% |
| exec.library | 111 | 125 | 89% |
| intuition.library | 105 | 123 | 85% |
| icon.library | 17 | 21 | 81% |
| graphics.library | 113 | 162 | 70% |
| workbench.library | 6 | 14 | 43% |
| layers.library | 13 | 32 | 41% |
| expansion.library | 5 | 21 | 24% |
| **All eleven** | **567** | **713** | **80%** |

Two more ROM libraries have 12 functions each: mathieeesingbas.library,
which Hombre has in full, and mathffp.library, which has no native version
yet. With them Hombre has 579 of the 737 functions of the ROM libraries,
**79%**.

## MorphOS functions

MorphOS has functions of its own on top of those of 3.9. They are counted
apart, so the figures above stay as they are.

| Library | Implemented | MorphOS functions beyond 3.9 | Coverage |
|---|---:|---:|---:|
| exec.library | 0 | 54 | 0% |
| dos.library | 0 | 24 | 0% |
| intuition.library | 0 | 11 | 0% |
| layers.library | 0 | 9 | 0% |
| keymap.library | 0 | 5 | 0% |
| workbench.library | 0 | 5 | 0% |
| graphics.library | 0 | 1 | 0% |
| gadtools.library | 0 | 0 | |
| icon.library | 0 | 0 | |
| utility.library | 0 | 0 | |
| expansion.library | 0 | 0 | |
| **All eleven** | **0** | **109** | **0%** |

The eleven libraries with the MorphOS functions added have 567 of 822
functions, **69%**. With the two math libraries it is 579 of 846, **68%**.
Hombre has none of the MorphOS functions yet. Most of them are 64-bit file
calls, task and pool calls, and the monitor and Unicode calls.
[Missing library functions](Library-Coverage-Missing#morphos-functions)
names them.

A call to a function Hombre does not have stops the program and names the
call in the log
([Other programs](Compatibility-and-Status-Programs#other-programs)).

## What is not in the count

- **Libraries from disk.** The other AmigaOS 3.9 libraries are files in
  `LIBS:`, not part of the ROM. Hombre loads the copy on your disk and
  runs it as 68000 code, as an Amiga does, so they are not missing.
  Whether a program that uses one runs depends on the calls the library
  itself makes. With their functions in 3.9, they are aml (58), iffparse
  (40), commodities and hdwrench (26 each), locale (24), amigaguide and
  datatypes (18 each), mathieeedoubtrans, mathieeesingtrans and mathtrans
  (17 each), lowlevel (15), mathieeedoubbas (12), realtime and rexxsyslib
  (10 each), asl and resource (8 each), diskfont and nonvolatile (7
  each), bullet (5) and translator (1).
- **Devices and resources.** Only the functions some of them have besides
  their I/O commands could be counted. timer.device has its 5,
  input.device its 1, battclock.resource its 3, and ciaa.resource and
  ciab.resource their 4. console.device has 1 of 2: `CDInputHandler`
  passes events on unchanged, and `CMD_READ` is served only for
  [CON: and RAW: windows](Console-Windows). audio.device, scsi.device and
  trackdisk.device are native too. ramdrive.device comes from disk, in
  `DEVS:`. The other resources that drive Amiga hardware (battmem, card,
  disk, misc and potgo, 32 functions) are not provided.
- **Classes.** BOOPSI classes on disk, most of them ReAction gadgets and
  images, run as 68000 code. Two are native: picture.datatype with its
  one function, `ObtainEngine`, and clicktab.gadget with its five.
  clicktab draws its tabs in the current
  [theme](System-Monitor-Settings#themes), and a newer copy on disk
  replaces it.
- **Additions.** version.library, cybergraphics.library,
  [bsdsocket.library](Networking#amiga-programs) and functions from
  later AmigaOS versions or of Hombre's own. Among Hombre's own are the
  seven [private memory](Private-Memory) functions of exec 60.1. The
  functions MorphOS adds to the eleven libraries are counted in their own
  [table](#morphos-functions). Those of other MorphOS libraries and
  devices, and of cybergraphics.library, are not counted.

## What is missing

By area, the functions the native libraries lack:

- **graphics:** the GELs (bobs, virtual sprites, animation), sprites,
  views and user copper lists, the blitter queue and bitmap scaling.
- **intuition:** timed alerts, double-menu requesters, the public screen
  list and help control.
- **layers:** moving, sizing, scrolling and reordering layers, hook layers
  and `BeginUpdate`.
- **dos:** record locking, links and the segment list.
- **exec:** `SetExcept`, `ColdReboot` and the AVL tree
  functions of version 45.
- **workbench:** the version 44 functions.
- **expansion:** boards and their memory, `MakeDosNode` and `AddDosNode`.
- **utility:** tag list changes and structure packing.

[Missing library functions](Library-Coverage-Missing) names every one of
them. Build with [call tracing](Developer-Notes#tracing) to see what a
program asks for.

## How the figures were measured

- **The functions of 3.9** come from the SFD files of the Native Developer
  Kit. A function counts once, under its own name. Vectors the kit marks
  private are left out, also where Hombre implements them.
- **The MorphOS functions** come from the function lists of the MorphOS
  SDK. A function counts once, under its own name, and only if it is not
  one of the 3.9 functions. Private vectors are left out. The SDK was
  only looked at to read names, nothing was taken from it.
- **Implemented** means the function does the work AmigaOS does, or
  MorphOS for its own functions. One that
  only returns a fixed value, or does nothing where AmigaOS does
  something, does not count.
- **Nothing to do** counts where the code states why, as for `WaitBlit`,
  `OwnBlitter` and `DisownBlitter`: Hombre's drawing does not use the
  [blitter](Amiga-Hardware-Blitter).
- **Partial functions** count when they do the common case. There are
  five: `SetOwner` (on `RAM:` only), `Format` (floppy drives only), `ExAll`
  (no `eac_MatchFunc`), `ScrollRasterBF` (no backfill hook) and `SetDefaultPubScreen` (the
  Workbench is the only public screen).

A function counted as implemented may still differ from AmigaOS in
details, tags or error cases no program has needed yet. The figures say
how much of each interface is there, not how well a function works.
