# Library coverage

Hombre has no Kickstart ROM: the ROM libraries it provides are its own C++
code. This page counts, function by function, how much of each it has,
against the libraries AmigaOS 3.9 shipped and the functions its developer
kit lists. Each function's code was read to decide.

The figures are for commit `057625a` of 30 November 2026; exec.library was
counted again at `67a41a5` of 3 December 2026 and graphics.library at
`8742bde` of 2 December 2026.

## Summary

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

Two more Kickstart ROM libraries have no native version yet:

| Library | Implemented | Functions in 3.9 | Coverage |
|---|---:|---:|---:|
| mathffp.library | 0 | 12 | 0% |
| mathieeesingbas.library | 0 | 12 | 0% |

With them, Hombre implements 528 of the 737 functions of the ROM
libraries, **72%**. A call to a function it does not have stops the
program and names the call in the log
([Other programs](Compatibility-and-Status-Programs#other-programs)).

## Libraries from disk

The other AmigaOS 3.9 libraries are files in `LIBS:`, not part of the ROM.
Hombre loads the copy on your disk and runs it as 68000 code, as an Amiga
does, so they are not missing. Whether a program that uses one runs
depends on the calls the library itself makes.

| Library | Functions in 3.9 |
|---|---:|
| aml.library | 58 |
| iffparse.library | 40 |
| commodities.library | 26 |
| hdwrench.library | 26 |
| locale.library | 24 |
| amigaguide.library | 18 |
| datatypes.library | 18 |
| mathieeedoubtrans.library | 17 |
| mathieeesingtrans.library | 17 |
| mathtrans.library | 17 |
| lowlevel.library | 15 |
| mathieeedoubbas.library | 12 |
| realtime.library | 10 |
| rexxsyslib.library | 10 |
| asl.library | 8 |
| resource.library | 8 |
| diskfont.library | 7 |
| nonvolatile.library | 7 |
| bullet.library | 5 |
| translator.library | 1 |

version.library has no functions of its own. Hombre provides it natively.

## Devices and resources

Only the functions of their own that some devices and resources have,
besides their I/O commands, are counted.

| Module | Implemented | Functions in 3.9 | Notes |
|---|---:|---:|---|
| timer.device | 5 | 5 | Native. |
| input.device | 1 | 1 | Native. |
| console.device | 1 | 2 | Native. `CDInputHandler` passes events on unchanged. Window units draw the CSI set into their window and keep a `ConUnit`. They serve the [CON: and RAW: windows](HombreShell#console-windows-con-and-raw). `CMD_READ` is not served for a program's own window. |
| ramdrive.device | – | 2 | From disk, in `DEVS:`. |
| battclock.resource | 3 | 3 | Native. A clock that runs with the host's time, set from the PC's clock at boot. |
| battmem, card, cia, disk, misc and potgo resources | 0 | 36 | They drive Amiga hardware. Not provided. |

## Classes

AmigaOS 3.9 also ships BOOPSI classes, most of them ReAction gadgets and
images. Hombre runs the copies on disk as 68000 code and does not count
them. Two classes are native instead. picture.datatype has its one function,
`ObtainEngine`. clicktab.gadget, the tab gadget, has its five functions and
draws its tabs in the current [theme](System-Monitor#themes); a newer copy
on disk replaces it.

## What is missing

The functions of each native library Hombre does not implement, in vector
order. They are the to-do list for the next programs.

**utility.library:** FilterTagChanges, CheckDate, ApplyTagChanges,
PackStructureTags, UnpackStructureTags.

**dos.library:** ReplyPkt, AbortPkt, LockRecord, LockRecords, UnLockRecord,
UnLockRecords, ReadLink, MakeLink, GetConsoleTask,
SetConsoleTask, Format, Relabel, Inhibit, InternalLoadSeg,
InternalUnLoadSeg, AddSegment, RemSegment, CliInitNewcli, CliInitRun. Present but not counted: SetVBuf and FindSegment.

**intuition.library:** OpenIntuition, Intuition, ClearDMRequest,
DisplayAlert, MoveScreen, SetDMRequest, ShowTitle, ViewAddress, ViewPortAddress, WBenchToBack,
WBenchToFront, BuildSysRequest, MoveWindowInFrontOf, SetEditHook,
SetMouseQueue, NextPubScreen, SetPubScreenModes, PointInImage,
AllocScreenBuffer, FreeScreenBuffer, ChangeScreenBuffer, ScreenDepth,
ScreenPosition, LendMenus, TimedDisplayAlert, HelpControl. Present but not
counted: DisplayBeep, SetWindowPointerA and SetPrefs.

**exec.library:** InitCode, FindResident, SetIntVector, SetExcept,
Procure, Vacate, ColdReboot, AddMemHandler, RemMemHandler,
ObtainQuickVector and the ten AVL tree functions of version 45
(AVL_AddNode to AVL_FindLastNode).

**graphics.library:** ClearEOL, AddBob, AddVSprite, DoCollision,
DrawGList, InitGels, InitMasks, RemIBob, RemVSprite, SetCollision,
SortGList, AddAnimOb, Animate, GetGBuffers, InitGMasks, InitVPort, MrgCop,
MakeVPort, QBlit, QBSBlit, BltPattern, InitView, CBump, CMove, CWait,
WaitBOVP, GetSprite, FreeSprite, ChangeSprite, MoveSprite,
FreeVPortCopLists, FreeCopList, FreeCprList, ScrollVPort,
UCopperListInit, FreeGBuffers, XorRegionRegion, SetRGB4CM, GfxNew,
GfxFree, GfxAssociate, BitMapScale, ScalerDiv, GfxLookUp, FontExtent,
CalcIVG, AttachPalExtra, GetExtSpriteA, CoerceMode, ChangeVPBitMap,
AllocDBufInfo, FreeDBufInfo, AllocSpriteDataA, ChangeExtSpriteA,
FreeSpriteData. Most of them are the GELs, sprites, the copper, views and
the blitter queue.

**icon.library:** DupDiskObjectA, IconControlA, DrawIconStateA,
GetIconRectangleA, NewDiskObject, GetIconTagList, PutIconTagList,
LayoutIconA, ChangeToSelectedIconColor, the version 44 functions. Present
but not counted: AddFreeList, FreeFreeList and PutDefDiskObject.

**workbench.library:** OpenWorkbenchObjectA, CloseWorkbenchObjectA,
WorkbenchControlA, AddAppWindowDropZoneA, RemoveAppWindowDropZone,
ChangeWorkbenchSelectionA, MakeWorkbenchObjectVisibleA, the version 44
functions. Present but not counted: WBInfo.

**layers.library:** InitLayers, CreateBehindLayer, UpfrontLayer,
BehindLayer, MoveLayer, SizeLayer, ScrollLayer, BeginUpdate, EndUpdate,
SwapBitsRastPortClipRect, FattenLayerInfo, ThinLayerInfo,
MoveLayerInFrontOf, MoveSizeLayer, CreateUpfrontHookLayer,
CreateBehindHookLayer, SortLayerCR, DoHookClipRects. Present but not
counted: InstallLayerInfoHook.

**expansion.library:** AddBootNode, AllocBoardMem, AllocExpansionMem,
ConfigBoard, ConfigChain, FreeBoardMem, FreeExpansionMem,
ReadExpansionByte, ReadExpansionRom, WriteExpansionByte, MakeDosNode,
AddDosNode. Present but not counted: AddConfigDev, RemConfigDev,
ObtainConfigBinding and ReleaseConfigBinding.

## How the figures were measured

**The functions of 3.9.** The lists come from the SFD files of the Native
Developer Kit for AmigaOS 3.9, which agree with its FD files.
hdwrench.library has an FD file only. A function counts once, under its
own name: varargs and alias forms share its vector.

**Private functions.** The kit marks some vectors private and gives them
no name. They are left out of both columns. Hombre implements some vectors
the 3.9 kit marks private, such as `WeighTAMatch` in graphics, `SetIPrefs`
in intuition, `PutIcon` in icon and `StartWorkbench` in workbench. They
are not counted either. `WeighTAMatch` is described in the 3.9 graphics
documentation all the same.

**Functions Hombre adds.** Functions from later AmigaOS versions, from
MorphOS or of Hombre's own are not counted. cybergraphics.library is not
part of AmigaOS 3.9 and is not on this page.

**What counts as implemented.** A function counts when it does the work
AmigaOS does. One that only returns a fixed value, or does nothing where
AmigaOS does something, is listed as "present but not counted". One that
has nothing to do on Hombre, for a reason the code states, counts:
`WaitBlit`, because the processor's
[blits](Amiga-Hardware-Blitter#start-and-finish) are done at once;
`OwnBlitter` and `DisownBlitter`, because Hombre's drawing does not use the
blitter; `SetChipRev`; `SetMaxPen`; `FindConfigDev`, which finds no boards
on a PC; and `ExAllEnd`, because `ExAll` keeps no state to free. Hombre's
intuition gives a GadTools gadget's message its final form before the
program gets it, so `GT_FilterIMsg` and `GT_PostFilterIMsg` return the
message as it is, and count.

**Partial functions.** A function that does the common case and leaves
out a rarer one counts. There are four:

- `SetOwner` keeps the owner on `RAM:` only.
- `ExAll` does not call `eac_MatchFunc`.
- `ScrollRasterBF` clears with pen 0 and does not call the layer's
  backfill hook.
- `SetDefaultPubScreen` keeps the Workbench as the default public screen,
  the only public screen Hombre has.

Without them, the eleven native libraries come to 524 of 713, 73%.

**Limits.** A function counted as implemented may still differ from
AmigaOS in details, tags or error cases no program has needed yet. The
figures say how much of each interface is there, not how well a function
works. Each total includes the functions the 3.9 version of the library
added, such as the version 44 functions of icon and workbench and the
version 45 functions of exec.
