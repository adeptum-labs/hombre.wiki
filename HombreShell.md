# HombreShell

HombreShell is Hombre's native shell. It opens at boot on the Hombre
Workbench screen, shows what the boot disk's `C:Version` prints and gives
you a prompt:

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
- A command whose return code reaches the fail level prints
  `<word> failed returncode <n>`. `Failat` sets the fail level.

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

**Looking around**

`Dir`, `List`, `Type`, `Info`, `Assign`, `Date`, `Which`, `Avail`, `Status`
and `Version`. `Date` shows the time of the PC's real-time clock.

**Working with files on `RAM:`**

`Copy`, `MakeDir`, `Rename`, `Delete`, `Protect`, `Filenote` and `SetDate`.

**Processes**

`Run`, `Status`, `Break` and `Wait`. They work across shells: `Status`
lists the processes of every shell, and `Break` reaches a command in
another one.

**Programs**

`LoadWB` starts the Workbench. `Utilities/Clock` opens its analogue clock
window on the Workbench screen. Start it in the background to keep your
prompt:

```
run utilities/clock
```

## Disks and the Ram Disk

- The floppies in DF0: to DF3: are read-only.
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
- `Run`, `Status` and `Break` work across shells.
- `EndCLI` closes a `NewShell` window. The boot shell refuses it and stays.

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

The keyboard is a USB keyboard with the Swedish layout. Hombre needs the
USB controller and the keyboard to take input. Without them the shell
window says why and the boot ends. The
[Getting started](Getting-Started#good-to-know) page has a table for typing
`:` and `/` on a US keyboard.

## For developers

The serial port logs `usb:` and `shell:` lines, with each submitted line as
`shell: line: <text>`. See the [Developer notes](Developer-Notes).
