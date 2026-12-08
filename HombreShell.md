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
- `Resident`: the list of resident commands.

### Commands from the Workbench 3.1 disk

With a Workbench 3.1 disk as the boot disk, these `C:` commands work:

- **Looking around:** `Dir`, `List`, `Type`, `Info`, `Assign`, `Date`,
  `Which`, `Avail`, `Version`. `Date` shows the PC's real-time clock.
- **Files,** on `RAM:` and hard disk partitions: `Copy`, `MakeDir`,
  `Rename`, `Delete`, `Protect`, `Filenote`, `SetDate`.
- **Processes:** `Status`, `Break`, `Wait`. `Status` lists the processes
  of every shell, and `Break` reaches a command in another one.
- **The Workbench:** `LoadWB`.

Other programs may well run too; see
[Compatibility and status](Compatibility-and-Status#other-programs).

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

- Floppies are read-only; hard disk partitions can be written.
- `RAM:`, the volume **Ram Disk**, is writable and lives in memory, so it
  is empty after a restart.
- At start, `T:` and `ENV:` are assigned to `RAM:T` and `RAM:Env`, and
  `ENVARC:` is copied into `ENV:`, as the Workbench Startup-Sequence does.

## Keys

**Editing.** Left and Right move the cursor, typing and Backspace insert
and delete, Enter runs the line. Up and Down bring back the last 16 lines
entered. **Ctrl+C** breaks the running command, also a program that waits
for events.

**Scrollback.** The window keeps up to 1024 lines, with a scroll bar in
its right border. Drag the knob, turn the mouse wheel, or use Shift+Up and
Shift+Down for a line, Page Up and Page Down for a page, and Shift+Home
and Shift+End for the oldest and newest line. Typing returns to the
bottom.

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

## Console windows: CON: and RAW:

![More in its own CON: window](images/more-con-window.png)

A program that opens a name such as `CON:0/0/640/200/Title/CLOSE` gets a
console.device window of its own on the Workbench screen, as on an Amiga.
It is not a HombreShell. `RAW:` opens the same window without line
editing.

```
1.Workbench3.1:> echo >CON:20/30/300/100/Test/WAIT hello
1.Workbench3.1:> run SYS:Utilities/More S:Startup-Sequence
```

- The name is `CON:left/top/width/height/title/options`. Parts may be left
  out from the right; a missing size reaches the edge of the screen.
- The options are `CLOSE`, `WAIT`, `AUTO`, `BACKDROP`, `NOBORDER`,
  `NOSIZE`, `NODRAG`, `NODEPTH` and `INACTIVE`. `SCREEN`, `ALT`, `SIMPLE`
  and `SMART` are read but change nothing: the window always opens on the
  default screen.
- `WAIT` keeps the window open at the last Close until you click its close
  gadget or press `Ctrl+\`. `AUTO` opens the window at the first read or
  write.
- A name that does not parse fails with "bad template". `Lock` of a `CON:`
  or `RAW:` name fails, so commands that lock their file first, such as
  `Type`, cannot read from one.

**Typing.** The line edits as in the shell, plus Del, and Ctrl+X to clear
the line. `Ctrl+\` is end of file, and Ctrl+C to Ctrl+F send the break
signals to the program that reads the window. A `RAW:` window, or a `CON:`
window the program switches with `SetMode`, hands every key to the program
at once, cursor and function keys as CSI sequences.

**For programs.** `Read`, `Write`, `WaitForChar` and `SetMode` work on the
file handle, and so do DOS packets sent to its handler port.
`ACTION_DISK_INFO` gives the window and the console's `ConUnit`; More
sizes its pages from this. A program that puts the port in
`pr_ConsoleTask` can open `*` for another handle on the window. The window
understands console.device's CSI sequences: cursor movement, erasing,
scrolling, colours and styles, and reports of the cursor, the window
bounds, keys, the close gadget and new sizes.

### Not supported yet

- `More file` typed in a HombreShell window: HombreShell is not a CSI
  console, so More does not page there. `Run More file` and More started
  from the Workbench open their own CON: window and work.
- `NewShell CON:...`. NewShell always opens a HombreShell.
- Reading keys from a console.device window a program opens itself. Only
  CON: and RAW: windows read keys.
- Faint text, the bell and the left and top offsets of the CSI set.
- Keymaps a program sets: keys follow the built-in keymap.
- A program that is not in a shell sees `Ctrl+C` in a CON: window only at
  its next read, write or `WaitForChar` on the window.
