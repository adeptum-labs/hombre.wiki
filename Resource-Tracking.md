# Resource tracking

An Amiga does not keep track of what a program takes. Memory a program does
not free stays taken until the next reset, and a program that has to be
killed takes its windows and files with it. Hombre keeps track, and gives
the resources back.

| | A program ends by itself | The system monitor ends it |
|---|---|---|
| Files, locks and directory scans | Closed | Closed |
| Windows and screens | Closed | Closed |
| Timer and sound requests | Dropped with its task; those of a shell command stay | Dropped |
| Memory and library objects | Left as the program left them | Freed |
| The program's own semaphores | Left as the program left them | Left locked |
| The [system's locks](Multiple-Cores#the-amigaos-locks), such as `LockLayer`, `LockIBase` and `LockDosList` | Given back | Given back |

A program that ends by itself keeps its memory on purpose: Amiga programs
leave blocks behind that others go on using. Only **End** in the
[system monitor](System-Monitor) frees them, because a program killed in the
middle of its work cannot clean up.

Either way, the [copper](Amiga-Hardware-Copper), the
[interrupts](Amiga-Hardware-Exceptions#hardware-interrupts) and
[Paula's channels](Amiga-Hardware-Paula#the-registers) a program took over
are given back, and a Workbench it closed and left closed opens again.

## What it looks like

Free memory in the Workbench screen bar, before Clock starts:

![The Workbench before Clock starts](images/resources-before.png)

With Clock running:

![Clock running, with less memory free](images/resources-running.png)

After **End** in the system monitor, the same numbers as before, to the
byte:

![Memory back after Clock was ended](images/resources-after.png)

## What counts as a program

- A command run from a shell.
- A tool started from the Workbench.
- A process started with code of its own.

The tasks a program starts belong to it. Its memory goes only when the last
of them is gone.

## What is recorded

Hombre notes what a program's own code asks for:

- Memory from `AllocMem`, `AllocVec`, `CreateMsgPort` and
  `CreateIORequest`.
- Icons from `GetDiskObject`, `GetDiskObjectNew` and `GetDefDiskObject`.
- `VisualInfo` and menus from gadtools.
- The arguments `ReadArgs` read, which dos frees itself.

What a library allocates for its own use is never recorded, so ending a
program cannot take memory from the system. Freeing a block in the usual way
drops its record.

## What is kept

Even after **End**, a block stays when something else may still use it:

- Another task that is still alive, and its stack.
- A node on a system list, such as a library, device, resource, semaphore,
  interrupt or public port, and the messages waiting on a public port.
- A font or a name in the DOS list that the program added.
- A function the program put on a library with `SetFunction`.
- A file notification still being watched.
- The icon of an AppIcon the Workbench still shows.
- The message ports of a commodity, which commodities.library still knows.
  They signal no task any more.

The input handlers of an ended program are taken out of input.device.

Memory a program handed to another program privately, such as a message on
a port that is not public, is not kept: it is freed with the rest.

## What is not tracked

These stay taken after **End**:

- Objects of dos from `AllocDosObject` and the like.
- Bitmaps, rasters and regions of graphics.
- `AllocRemember`, BOOPSI objects and classes of intuition.
- Tag lists of utility.library.
- gadtools gadgets.
- Memory allocated by code that is not the program's own, such as a shared
  library loaded from disk.

Ending a task a program started, rather than the program itself, frees
nothing. With no memory for a record, a block is not recorded.
