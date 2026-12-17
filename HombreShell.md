# HombreShell

HombreShell is Hombre's native shell, and the first thing that runs on the
Workbench screen: it opens at boot and runs the boot disk's
`S:Startup-Sequence`. When that ends without `EndCLI`, or Ctrl+D stops it,
you get a prompt with the CLI number and the current directory:

```
1.Workbench3.1:>
```

![HombreShell running commands](images/shell.png)

## Running commands

The first word of a line is the command, the rest its arguments.

- A **builtin** runs inside the shell.
- Any other word is looked up in `C:` and the directories on your `Path`,
  and runs as an Amiga program: `version` runs `C:Version`. An unknown
  word prints `Unknown command <word>`.
- `$name` is replaced by the variable's value, and a command in backquotes
  by what it prints.
- `>file`, `>>file` and `<file` write a command's output to a file, append
  it, or read input from one. `>NIL:` throws the output away.
- `run utilities/clock` starts a program in the background and keeps your
  prompt.

### Builtins

- `Cd`, `Path`, `Prompt`: the current directory, the search path and the
  prompt.
- `Echo`, `Ask`: print text, ask a yes or no question.
- `Set`, `Get`, `UnSet`: local variables, which belong to their shell.
- `SetEnv`, `GetEnv`, `UnSetEnv`: global variables, which are files in
  `ENV:`.
- `Failat`, `Why`: set the return code at which a command counts as
  failed, and explain why the last one failed.
- `Run`, `NewShell`, `EndCLI`: start a command in the background, open
  another shell window, close one.
- `Resident`: alone it lists the resident commands, the shell's own
  marked `INTERNAL`. `Resident <name> <file>` makes a file a command of
  that name, and `Resident REMOVE <name>` takes it away again.
- `Stack`: show or set the stack size commands run on.
- [`Avail`](#avail): how much memory is free. It needs no disk.

### Commands from the Workbench 3.1 disk

With a Workbench 3.1 disk as the boot disk, these `C:` commands work:

- **Looking around:** `Dir`, `List`, `Type`, `Info`, `Assign`, `Date`,
  `Which`, `Version`. `Date` shows the PC's real-time clock. `Which`
  does not find the shell's builtins.
- **Files,** on `RAM:` and hard disk partitions: `Copy`, `MakeDir`,
  `Rename`, `Delete`, `Protect`, `Filenote`, `SetDate`.
- **Processes:** `Status`, `Break`, `Wait`. `Status` lists the processes
  of every shell, and `Break` reaches a command in another one.
- **The Workbench:** `LoadWB`.

Other programs may well run too; see
[Compatibility and status](Compatibility-and-Status-Programs#other-programs).

## Avail

`Avail` is Hombre's own, built into the shell, so it works with any boot
disk. It takes the arguments of the Workbench 3.1 command,
`CHIP/S,FAST/S,TOTAL/S,FLUSH/S`, and prints the same table. All figures
are bytes. On a PC with [memory above 2 GB](High-Memory) the table goes
on. This is a PC with 8 GB:

```
Type  Available    In-Use   Maximum   Largest
chip   66012200   1031096  67043296  66012200
fast 1985740800  21233664 2006974464 1985740800
total 2051753000  22264760 2074017760 1985740800
high 5263843328 910172160 6174015488 1879048192
all  7315596328 932436920 8248033248 1985740800

High memory in use:
  Ram Disk           104865792
  disk caches        536870912
  private memory     268435456

Private memory, for AllocPrivate and CreatePrivateStore:
  available         5261754368
  largest block     1879048192
  largest store     4294967296
  window free       1879048192
  this program               0
```

- **`chip`, `fast`, `total`:** what exec's `AvailMem` answers, as on an
  Amiga.
- **`high`:** the memory past the 2 GB that Amiga programs see. Its
  `Largest` is the largest block `AllocPrivate` could give now.
- **`all`:** `total` and `high` together.
- **`High memory in use`:** what the Ram Disk, the disk caches and the
  [private memory](Private-Memory) of all programs hold.
- **`Private memory`:** what a program could get now. `available` is the
  free part of the pool, `largest block` and `largest store` the most that
  one `AllocPrivate` or `CreatePrivateStore` could give, `window free` the
  free addresses of the window, and `this program` what the program that
  runs `Avail` holds.

Without memory above 2 GB only the first four lines show.

- `Avail CHIP`, `Avail FAST` and `Avail TOTAL` print one number: the free
  chip memory, fast memory, or their sum. High memory is never part of it,
  so a script that asks what `AllocMem` can give gets a true answer.
- `Avail FLUSH` first has exec throw out the libraries, devices and fonts
  that nothing uses.
- The return code is 0. Two of `CHIP`, `FAST` and `TOTAL` print
  `only one of CHIP, FAST, or TOTAL allowed` and return 5. An argument
  that is none of the four prints `wrong number of arguments` and
  returns 20.
- `Run avail` runs it at once, without a background process.
- A program that runs `Avail` through `Execute` or `System` gets the
  builtin too.

To run the disk's command instead, name its file, as in `SYS:C/Avail`, or
make it resident with `Resident Avail SYS:C/Avail`.
`Resident REMOVE Avail` brings the builtin back.

## Scripts

`Execute <script>` runs a script line by line, as `S:Startup-Sequence`
runs at boot. Scripts can use:

- `;` comments;
- `IF`, `ELSE` and `ENDIF`, with `EXISTS`, `NOT`, `WARN`, `ERROR`, `FAIL`,
  and `EQ`, `GT` or `GE`, which compare numbers with `VAL`;
- `SKIP` and `LAB`, and `QUIT`.

A script stops at Ctrl+D, or when a command's return code reaches the fail
level that `Failat` sets. That command prints
`<word> failed returncode <n>`.

## Disks and variables

- Hard disk partitions can be written, and so can floppies that are
  [not write-protected](System-Monitor-Disks#writing-to-floppies).
- `RAM:`, the volume **Ram Disk**, is writable and lives in memory, so it
  is empty after a restart. On a PC with
  [memory above 2 GB](High-Memory#the-ram-disk) its files do not take fast
  memory.
- At start, `T:` and `ENV:` are assigned to `RAM:T` and `RAM:Env`, and
  `ENVARC:` is copied into `ENV:`, as the Workbench Startup-Sequence does.

## Keys

Editing and history:

- **Left, Right** move the cursor within the line.
- **Typing, Backspace** insert and delete at the cursor.
- **Up, Down** bring back the last 16 lines entered. Down past the newest
  returns to the line you were typing.
- **Enter** runs the line.
- **Ctrl+C** breaks the running command. It also stops a program that
  waits for events.

The window keeps up to 1024 lines of scrollback, with a proportional
scroll bar in its right border:

- **Drag the scroll knob** to scroll through the history.
- **The mouse wheel** over the window scrolls three lines per notch.
- **Shift+Up, Shift+Down** scroll one line.
- **Page Up, Page Down** scroll one page.
- **Shift+Home, Shift+End** jump to the oldest line or back to the newest.
- **Typing** returns to the bottom.

The keyboard has the Swedish layout;
[Getting started](Getting-Started#good-to-know) shows where `:` and `/`
are on a US keyboard.

## Several shells

![Two HombreShell windows](images/two-shells.png)

`NewShell` opens another HombreShell window with its own CLI and prompt.

- The keyboard goes to the active window; click one to make it active.
  `Ctrl+C` breaks only the command of the active window.
- `EndCLI` closes the shell's window. In the boot shell it leaves the
  Workbench and the other windows running.
- Up to four shell windows are open at once. Commands started with `Run`
  have no such limit: memory decides.
- Drag a shell by its title bar and resize it from the bottom-right
  corner; the text rewraps. The boot shell opens full screen, so shrink it
  before you move it.

## Console windows

![More in its own CON: window](images/more-con-window.png)

A program that opens a `CON:` or `RAW:` name gets a console.device window
of its own, as on an Amiga. It is not a HombreShell.
[Console windows](Console-Windows) covers the names, the options, the keys
and what is not supported yet.
