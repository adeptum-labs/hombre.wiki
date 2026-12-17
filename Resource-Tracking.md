# Resource tracking

An Amiga does not keep track of what a program takes. Memory a program
does not free stays taken until the next reset, and killing a program
leaves its windows and files open. Hombre keeps track, and gives them
back.

Free memory in the Workbench screen bar, before Clock starts:

![The Workbench before Clock starts](images/resources-before.png)

With Clock running:

![Clock running, with less memory free](images/resources-running.png)

After **End** in the [system monitor](System-Monitor), the same figures as
before, down to the last of their three decimals:

![Memory back after Clock was ended](images/resources-after.png)

## What comes back

| | A program ends by itself | The system monitor ends it |
|---|---|---|
| Files, locks and directory scans | Closed | Closed |
| Windows and screens | Closed | Closed |
| Timer and sound requests | Dropped with its task; those of a shell command stay | Dropped |
| Memory and library objects | Left as the program left them | Freed |
| The program's own semaphores | Left as the program left them | Left locked |
| The [system's locks](Multiple-Cores#the-amigaos-locks) | Given back | Given back |

A program that ends by itself keeps its memory on purpose: Amiga programs
leave blocks behind that others go on using. Only **End** frees them,
because a program killed in the middle of its work cannot clean up.

[Private memory](Private-Memory) always comes back, however the program
ends.

Either way, the copper, the interrupts and Paula's channels a program took
over are given back, and a Workbench it closed and left closed opens
again.

A **program** here is a command run from a shell, a tool started from the
Workbench, or a process started with code of its own. The tasks a program
starts belong to it, and its memory goes only when the last of them is
gone.

## What is recorded

Hombre notes what a program's own code asks for:

- memory from `AllocMem`, `AllocVec`, `AllocAbs`, `CreateMsgPort` and
  `CreateIORequest`, and from pools (`CreatePool`, `AllocPooled`);
- icons from `GetDiskObject` and its kin;
- `VisualInfo` and menus from gadtools;
- the arguments `ReadArgs` read.

What a library allocates for its own use is never recorded, so ending a
program cannot take memory from the system.

## What is kept

Even after **End**, a block stays when something else may still use it:

- another task that is still alive, and its stack;
- a node on a system list, such as a library, device, semaphore, interrupt
  or public port, and the messages waiting on a public port;
- a font or a name in the DOS list that the program added;
- a function the program put on a library with `SetFunction`;
- a file notification still being watched;
- the icon of an AppIcon the Workbench still shows;
- the message ports of a commodity.

The input handlers of an ended program are taken out of input.device.

## What is not tracked

These stay taken after **End**:

- objects of dos from `AllocDosObject` and the like;
- bitmaps, rasters and regions of graphics;
- `AllocRemember`, BOOPSI objects and classes of intuition;
- tag lists of utility.library, and gadtools gadgets;
- memory allocated by code that is not the program's own, such as a
  shared library loaded from disk.

Ending a task a program started, rather than the program itself, frees
nothing.
