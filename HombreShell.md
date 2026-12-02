# HombreShell

HombreShell is Hombre's native shell. It opens at boot on the Hombre
Workbench screen and runs the boot disk's `S:Startup-Sequence`. When that
ends without `EndCLI`, or Ctrl+D stops it, you get a prompt:

```
1.Workbench3.1:>
```

The prompt shows the CLI number and the current directory.

![HombreShell running commands](images/shell.png)

## Running commands

Type a line and press Enter. The first word is the command, the rest of the
line is its arguments.

- A **builtin** runs inside the shell.
- Any other word is looked up in `C:` and in the directories on your
  `Path`, and runs as an Amiga program. `version` runs `C:Version`.
- An unknown word prints `Unknown command <word>`.
- `$name` is replaced by the variable's value, and a command in backquotes
  by what it prints.
- `>file`, `>>file` and `<file` send a command's output to a file, add it
  to one, or read its input from one. `>NIL:` throws the output away.

## Scripts

`Execute <script>` runs a script one line at a time, as the
`S:Startup-Sequence` runs at boot. Scripts can use:

- `;` comments;
- `IF`, `ELSE` and `ENDIF`, with `EXISTS`, `NOT`, `WARN`, `ERROR`, `FAIL`,
  and `EQ`, `GT` or `GE`, which compare numbers with `VAL`;
- `SKIP` and `LAB`, and `QUIT`.

A script stops when you press Ctrl+D, or when a command's return code
reaches the fail level. That command prints `<word> failed returncode <n>`.
`Failat` sets the fail level.

## Builtins

HombreShell has the internal commands of the Workbench 3.1 Shell:

| Builtin | What it does |
|---|---|
| `Cd` | Shows or changes the current directory. |
| `Echo` | Prints its arguments. |
| `Path` | Shows or changes the command search path. |
| `Why` | Explains why the last command failed. |
| `Prompt` | Changes the prompt. |
| `Ask` | Asks a yes or no question. |
| `Failat` | Sets the return code at which a command counts as failed. |
| `Set`, `Get`, `UnSet` | Local variables. |
| `SetEnv`, `GetEnv`, `UnSetEnv` | Global variables. |
| `Run` | Starts a command in the background. |
| `NewShell` | Opens another shell window. |
| `EndCLI` | Closes a shell window opened by `NewShell`. |

## Commands from the Workbench 3.1 disk

With a Workbench 3.1 disk in DF0:, these `C:` commands work.

| Commands | For |
|---|---|
| `Dir`, `List`, `Type`, `Info`, `Assign`, `Date`, `Which`, `Avail`, `Version` | Looking around. `Date` shows the time of the PC's real-time clock. |
| `Copy`, `MakeDir`, `Rename`, `Delete`, `Protect`, `Filenote`, `SetDate` | Working with files on `RAM:` and on hard disk partitions. |
| `Status`, `Break`, `Wait` | Processes. `Status` lists the processes of every shell, and `Break` reaches a command in another one. |
| `LoadWB` | Starting the Workbench. |

Start a program in the background to keep your prompt:

```
run utilities/clock
```

## Disks and the Ram Disk

- The floppies in DF0: to DF3: are read-only. Hard disk partitions can be
  written.
- `RAM:`, the volume **Ram Disk**, can be written. Its contents live in
  memory and are lost when the machine restarts.
- At start, `T:` and `ENV:` are assigned to `RAM:T` and `RAM:Env`, and
  `ENVARC:` is copied into `ENV:`, as the Workbench Startup-Sequence does.
- Global variables are files in `ENV:`. Local variables belong to their
  shell.

```
1.Workbench3.1:> setenv editor memacs
1.Workbench3.1:> getenv editor
memacs
1.Workbench3.1:> type env:editor
memacs
```

## Several shells

`NewShell` opens another HombreShell window with its own CLI and prompt.

![Two HombreShell windows](images/two-shells.png)

- The keyboard goes to the active shell window. Click a window to make it
  active.
- `Ctrl+C` breaks only the command of the active window.
- `EndCLI` closes the shell's window. In the boot shell it leaves the
  Workbench and the other windows running.
- Up to four shell windows are open at once. Commands started with `Run`
  have no such limit: memory decides.

## Console windows: CON: and RAW:

A program that opens a name such as `CON:0/0/640/200/Title/CLOSE` gets a
console window of its own on the Workbench screen. The window is not a
HombreShell: it is a console.device window, as on an Amiga. `RAW:` opens
the same window, without the line editing.

![More in its own CON: window](images/more-con-window.png)

```
1.Workbench3.1:> echo >CON:20/30/300/100/Test/WAIT hello
1.Workbench3.1:> Sort CON:300/250/340/100/Sort/CLOSE RAM:sorted
1.Workbench3.1:> run SYS:Utilities/More S:Startup-Sequence
```

- The name is `CON:left/top/width/height/title/options`. Every part may be
  left out from the right. A size that is left out reaches the edge of the
  screen.
- The options are `CLOSE`, `WAIT`, `AUTO`, `BACKDROP`, `NOBORDER`,
  `NOSIZE`, `NODRAG`, `NODEPTH` and `INACTIVE`. `SCREEN`, `ALT`, `SIMPLE`
  and `SMART` are read but change nothing. The window always opens on the
  default screen.
- `WAIT` keeps the window open at the last Close until you click its close
  gadget or press `Ctrl+\`.
- `AUTO` opens the window at the first read or write. Its close gadget
  closes it, and the next read or write opens it again.
- A name that does not parse fails with "bad template". `Lock` of a `CON:`
  or `RAW:` name fails, so commands that lock their file first, such as
  `Type`, cannot read from one.

### Typing into a CON: window

| Key | Action |
|---|---|
| Typing, Backspace, Del | Insert and delete at the cursor. |
| Left, Right | Move the cursor within the line. |
| Up, Down | Bring back the last 16 lines entered. |
| Ctrl+X | Clear the line. |
| Enter | Hand the line to the program. |
| `Ctrl+\` | End of file. The close gadget ends the input too. |
| Ctrl+C to Ctrl+F | Send the break signal to the program that reads the window. |

A `RAW:` window, or a `CON:` window that the program switches with
`SetMode`, hands every key to the program at once. Cursor and function
keys arrive as CSI sequences.

### What programs get

- The handle's `fh_Type` is the window's handler port. `Read`, `Write`,
  `WaitForChar` and `SetMode` work on it. So do packets sent to the port
  with `DoPkt`, `SendPkt` or `PutMsg`: `ACTION_READ`, `ACTION_WRITE`,
  `ACTION_WAIT_CHAR`, `ACTION_SCREEN_MODE`, `ACTION_DISK_INFO`,
  `ACTION_INFO`, `ACTION_CHANGE_SIGNAL` and `ACTION_IS_FILESYSTEM`.
- `ACTION_DISK_INFO` gives the window in `id_VolumeNode`. It gives the
  console's `IOStdReq` in `id_InUse`, and its `ConUnit` holds the current
  cursor, size and modes. More relies on this to size its pages.
- A program that puts the port in `pr_ConsoleTask` can open `*` to get
  another handle on the window.
- The window understands console.device's CSI sequences: cursor movement,
  erasing, inserting and deleting, scrolling, colours and styles, modes,
  cursor position and window bounds reports, and raw event reports for
  keys, the close gadget and new sizes.

### Not supported yet

- `More file` typed in a HombreShell window. The HombreShell is not a CSI
  console, so More does not page there. `Run More file` and More started
  from the Workbench open their own CON: window and work.
- `NewShell CON:...`. NewShell always opens a HombreShell.
- A program's own console.device window: `CMD_READ` is not served, only
  the CON: and RAW: windows read keys.
- Faint text, the bell, and the left and top offsets
  (`aSLO`, `aSTO`) of the CSI set.
- A program that is not in a shell sees `Ctrl+C` in a CON: window only at
  its next read, write or `WaitForChar` on the window.
- The keys follow the built-in keymap, whatever keymap the program sets.

## Keys

### Editing and history

| Key | Action |
|---|---|
| Left, Right | Move the cursor within the line. |
| Typing, Backspace | Insert and delete at the cursor. |
| Up, Down | Bring back the last 16 lines entered. Going down past the newest returns to the line you were typing. |
| Enter | Run the line. |
| Ctrl+C | Break the running command. It also stops a program that waits for events. |

### Scrollback

The window keeps up to 1024 lines of scrollback and has a proportional
scroll bar in its right border.

| Input | Action |
|---|---|
| Drag the scroll knob | Scroll through the history. |
| Mouse wheel over the window | Scroll three lines per notch. |
| Shift+Up, Shift+Down | Scroll one line. |
| Page Up, Page Down | Scroll one page. |
| Shift+Home, Shift+End | Jump to the oldest line or back to the newest. |
| Typing | Returns to the bottom. |

## The window

- Drag the shell by its title bar and resize it live with the size gadget
  in the bottom-right corner. The text rewraps to the new width.
- The boot shell opens full screen, so shrink it first if you want to move
  it. When the Workbench starts, the shell moves to the lower part of the
  screen by itself.

## The keyboard

The keyboard has the Swedish layout.
[Getting started](Getting-Started#good-to-know) has a table for typing `:`
and `/` on a US keyboard.
