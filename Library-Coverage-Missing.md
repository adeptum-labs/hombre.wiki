# Missing library functions

The functions of each native library Hombre does not implement, in vector
order. They are the to-do list for the next programs.

**utility.library:** FilterTagChanges, CheckDate, ApplyTagChanges,
PackStructureTags, UnpackStructureTags.

**dos.library:** ReplyPkt, AbortPkt, LockRecord, LockRecords, UnLockRecord,
UnLockRecords, ReadLink, MakeLink, GetConsoleTask, SetConsoleTask, Format,
Relabel, Inhibit, InternalLoadSeg, InternalUnLoadSeg, AddSegment,
RemSegment, CliInitNewcli, CliInitRun. Present but not counted: SetVBuf
and FindSegment.

**intuition.library:** OpenIntuition, Intuition, ClearDMRequest,
DisplayAlert, MoveScreen, SetDMRequest, ShowTitle, ViewAddress,
ViewPortAddress, WBenchToBack, WBenchToFront, BuildSysRequest, MoveWindowInFrontOf, SetEditHook,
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

"Present but not counted" names functions that exist but only return a
fixed value, or do nothing where AmigaOS does something.
[Library coverage](Library-Coverage#how-the-figures-were-measured) says how
the functions were counted.
