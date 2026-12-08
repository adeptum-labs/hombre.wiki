# Library coverage

Hombre has no Kickstart ROM: the ROM libraries it provides are its own C++
code. This page counts how much of each it has, against the functions the
developer kit for AmigaOS 3.9 lists. Each function's code was read to
decide.

The figures are for commit `057625a` of 30 November 2026; exec.library was
counted again at `67a41a5` and graphics.library at `8742bde`.

| Library | Implemented | Functions in 3.9 | Coverage |
|---|---:|---:|---:|
| gadtools.library | 19 | 19 | 100% |
| keymap.library | 4 | 4 | 100% |
| utility.library | 33 | 38 | 87% |
| dos.library | 133 | 154 | 86% |
| exec.library | 105 | 125 | 84% |
| intuition.library | 94 | 123 | 76% |
| graphics.library | 107 | 162 | 66% |
| icon.library | 9 | 21 | 43% |
| workbench.library | 6 | 14 | 43% |
| layers.library | 13 | 32 | 41% |
| expansion.library | 5 | 21 | 24% |
| **All eleven** | **528** | **713** | **74%** |

Two more ROM libraries, mathffp.library and mathieeesingbas.library with
12 functions each, have no native version yet. With them Hombre has 528 of
the 737 functions of the ROM libraries, **72%**.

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
  input.device its 1 and battclock.resource its 3. console.device has 1
  of 2: `CDInputHandler` passes events on unchanged, and `CMD_READ` is
  served only for [CON: and RAW: windows](Console-Windows).
  audio.device, scsi.device and trackdisk.device are native too.
  ramdrive.device comes from disk, in `DEVS:`. The resources that drive
  Amiga hardware (battmem, card, cia, disk, misc and potgo, 36 functions)
  are not provided.
- **Classes.** BOOPSI classes on disk, most of them ReAction gadgets and
  images, run as 68000 code. Two are native: picture.datatype with its
  one function, `ObtainEngine`, and clicktab.gadget with its five.
  clicktab draws its tabs in the current
  [theme](System-Monitor-Settings#themes), and a newer copy on disk
  replaces it.
- **Additions.** version.library, cybergraphics.library and functions from
  later AmigaOS versions, from MorphOS or of Hombre's own.

## What is missing

By area, the functions the native libraries lack:

- **graphics:** the GELs (bobs, virtual sprites, animation), sprites,
  views and user copper lists, the blitter queue, bitmap scaling and
  double buffering.
- **intuition:** screen buffers, moving and ordering screens, alerts,
  double-menu requesters, the public screen list and help control.
- **layers:** moving, sizing, scrolling and reordering layers, hook layers
  and `BeginUpdate`.
- **dos:** record locking, links, `Format`, `Relabel`, `Inhibit`, packet
  replies and the segment list.
- **exec:** `SetIntVector`, `SetExcept`, `Procure`, `Vacate`,
  `ColdReboot`, memory handlers and the AVL tree functions of version 45.
- **icon** and **workbench:** the version 44 functions.
- **expansion:** boards and their memory, `MakeDosNode` and `AddDosNode`.
- **utility:** tag list changes, `CheckDate` and structure packing.

[Missing library functions](Library-Coverage-Missing) names every one of
them. Build with [call tracing](Developer-Notes#tracing) to see what a
program asks for.

## How the figures were measured

- **The functions of 3.9** come from the SFD files of the Native Developer
  Kit. A function counts once, under its own name. Vectors the kit marks
  private are left out, also where Hombre implements them.
- **Implemented** means the function does the work AmigaOS does. One that
  only returns a fixed value, or does nothing where AmigaOS does
  something, does not count.
- **Nothing to do** counts where the code states why, as for `WaitBlit`,
  `OwnBlitter` and `DisownBlitter`: Hombre's drawing does not use the
  [blitter](Amiga-Hardware-Blitter).
- **Partial functions** count when they do the common case. There are
  four: `SetOwner` (on `RAM:` only), `ExAll` (no `eac_MatchFunc`),
  `ScrollRasterBF` (no backfill hook) and `SetDefaultPubScreen` (the
  Workbench is the only public screen).

A function counted as implemented may still differ from AmigaOS in
details, tags or error cases no program has needed yet. The figures say
how much of each interface is there, not how well a function works.
