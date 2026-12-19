# Missing library functions

The functions of each native library Hombre does not implement, in vector
order. They are the to-do list for the next programs.

**utility.library:** FilterTagChanges, ApplyTagChanges, PackStructureTags,
UnpackStructureTags.

**dos.library:** LockRecord, LockRecords, UnLockRecord,
UnLockRecords, ReadLink, MakeLink,
InternalLoadSeg, InternalUnLoadSeg, AddSegment,
RemSegment, CliInitNewcli, CliInitRun. Present but not counted: SetVBuf
and FindSegment.

**intuition.library:** OpenIntuition, Intuition, ClearDMRequest,
SetDMRequest, ViewAddress, BuildSysRequest, MoveWindowInFrontOf,
SetEditHook, SetMouseQueue, NextPubScreen, SetPubScreenModes,
PointInImage, LendMenus, TimedDisplayAlert, HelpControl. Present but not
counted: DisplayBeep, SetWindowPointerA and SetPrefs.

**exec.library:** InitCode, SetExcept, ColdReboot,
ObtainQuickVector and the ten AVL tree functions of version 45
(AVL_AddNode to AVL_FindLastNode).

**graphics.library:** AddBob, AddVSprite, DoCollision, DrawGList,
InitGels, InitMasks, RemIBob, RemVSprite, SetCollision, SortGList,
AddAnimOb, Animate, GetGBuffers, InitGMasks, InitVPort, MrgCop, MakeVPort,
QBlit, QBSBlit, BltPattern, InitView, CBump, CMove, CWait, GetSprite,
FreeSprite, ChangeSprite, MoveSprite, FreeVPortCopLists, FreeCopList,
FreeCprList, ScrollVPort, UCopperListInit, FreeGBuffers, XorRegionRegion,
GfxNew, GfxFree, GfxAssociate, BitMapScale, ScalerDiv, GfxLookUp, FontExtent,
CalcIVG, AttachPalExtra, GetExtSpriteA, CoerceMode,
AllocSpriteDataA, ChangeExtSpriteA,
FreeSpriteData. Most of them are the GELs, sprites, the copper, views and
the blitter queue.

**icon.library:** none. Present but not counted: AddFreeList,
FreeFreeList, PutDefDiskObject and LayoutIconA.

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

## MorphOS functions

The functions MorphOS adds to the 3.9 libraries. Hombre has none of them.

**exec.library:** RawIOInit, RawMayGetChar, RawPutChar, NewGetTaskAttrsA,
NewSetTaskAttrsA, ChildStatus, ChildWait, NewSetFunction,
NewCreateLibrary, NewPPCStackSwap, TaggedOpenLibrary, ReadGayle,
VNewRawDoFmt, CacheFlushDataArea, CacheInvalidInstArea,
CacheInvalidDataArea, CacheFlushDataInstArea, CacheTrashCacheArea,
AllocTaskPooled, FreeTaskPooled, AllocVecTaskPooled, FreeVecTaskPooled,
FlushPool, FlushTaskPool, AllocVecPooled, FreeVecPooled,
NewGetSystemAttrsA, NewSetSystemAttrsA, NewCreateTaskA, NewRawDoFmt,
AllocateAligned, AllocMemAligned, AllocVecAligned, AddExecNotify,
RemExecNotify, FindExecNode, AddExecNodeA, AllocVecDMA, FreeVecDMA,
AllocPooledAligned, AddResident, FindTaskByPID, DumpTaskState,
AddExecNotifyType, ShutdownA, AvailPool, PutMsgHead,
NewGetTaskPIDAttrsA, NewSetTaskPIDAttrsA, TLSAllocA, TLSFree,
TLSGetValue, TLSSetValue, TLSCallDestructors.

**dos.library:** AddSegmentTagList, FindSegmentTagList, Seek64,
SetFileSize64, LockRecord64, LockRecords64, UnLockRecord64,
UnLockRecords64, NewReadLink, GetFileSysAttr, GetSegListAttr,
SetDosObjectAttr, GetDosObjectAttr, Examine64, ExNext64, ExamineFH64,
ReleaseCLINumber, QueryCLIDataTagList, FreeCLIData,
GetSegListAttrTagList, SetFilePosixDateTagList, PosixDateStamp,
PosixDateStampToDateStamp, DateStampToPosixDateStamp.

**intuition.library:** GetSkinInfoAttrA, GetDrawInfoAttr, WindowAction,
TransparencyControl, ScrollWindowRasterNoFill, GetMonitorList,
FreeMonitorList, ScreenbarControlA, GetMonitorModesList,
FreeMonitorModesList, GetMonitorMode.

**layers.library:** CreateBehindLayerTagList, CreateUpfrontLayerTagList,
IsLayerHitable, IsLayerVisible, IsVisibleInLayer, LockLayerUpdates,
RenderLayerInfoTagList, UnlockLayerUpdates, WhichLayerBehindLayer.

**keymap.library:** MapRawKeyUCS4, MapUCS4, ToANSI, ToUCS4,
GetKeyMapCodepage.

**workbench.library:** AppWindowObtain, AppWindowRelease,
ManageDesktopObjectA, CreateDrawerA, CreateIconA.

**graphics.library:** OpenFontTagList.

gadtools, icon, utility and expansion have no MorphOS additions.
