# Console windows: CON: and RAW:

![More in its own CON: window](images/more-con-window.png)

A program that opens a name such as `CON:0/0/640/200/Title/CLOSE` gets a
console.device window of its own on the Workbench screen, as on an Amiga.
It is not a HombreShell. `RAW:` opens the same window without line
editing.

```
1.Workbench3.1:> echo >CON:20/30/300/100/Test/WAIT hello
1.Workbench3.1:> Sort CON:300/250/340/100/Sort/CLOSE RAM:sorted
1.Workbench3.1:> run SYS:Utilities/More S:Startup-Sequence
```

- The name is `CON:left/top/width/height/title/options`. Parts may be left
  out from the right; a missing size reaches the edge of the screen.
- The options are `CLOSE`, `NOCLOSE`, `WAIT`, `AUTO`, `BACKDROP`,
  `NOBORDER`, `NOSIZE`, `NODRAG`, `NODEPTH` and `INACTIVE`. `SCREEN`,
  `ALT`, `SIMPLE` and `SMART` are read but change nothing: the window
  always opens on the default screen.
- `WAIT` keeps the window open at the last Close until you click its close
  gadget or press `Ctrl+\`.
- `AUTO` opens the window at the first read or write. Its close gadget
  closes it, and the next read or write opens it again.
- A name that does not parse fails with "bad template". `Lock` of a `CON:`
  or `RAW:` name fails, so commands that lock their file first, such as
  `Type`, cannot read from one.

## Typing into a CON: window

The line edits as in the shell, with Left, Right, Backspace and the last
16 lines on Up and Down, plus:

- **Del** deletes under the cursor, and **Ctrl+X** clears the line.
- **Enter** hands the line to the program.
- **`Ctrl+\`** is end of file. The close gadget ends the input too.
- **Ctrl+C to Ctrl+F** send the break signal to the program that reads the
  window.

A `RAW:` window, or a `CON:` window the program switches with `SetMode`,
hands every key to the program at once, cursor and function keys as CSI
sequences.

## What programs get

- The handle's `fh_Type` is the window's handler port. `Read`, `Write`,
  `WaitForChar` and `SetMode` work on it, and so do packets sent to the
  port with `DoPkt`, `SendPkt` or `PutMsg`: `ACTION_READ`, `ACTION_WRITE`,
  `ACTION_WAIT_CHAR`, `ACTION_SCREEN_MODE`, `ACTION_DISK_INFO`,
  `ACTION_INFO`, `ACTION_CHANGE_SIGNAL` and `ACTION_IS_FILESYSTEM`.
- `ACTION_DISK_INFO` gives the window in `id_VolumeNode` and the console's
  `IOStdReq` in `id_InUse`, whose `ConUnit` holds the cursor, size and
  modes. More sizes its pages from this.
- A program that puts the port in `pr_ConsoleTask` can open `*` for
  another handle on the window.
- The window understands console.device's CSI sequences: cursor movement,
  erasing, inserting and deleting, scrolling, colours and styles, modes,
  cursor position and window bounds reports, and raw event reports for
  keys, the close gadget and new sizes.

## Not supported yet

- `More file` typed in a HombreShell window. HombreShell is not a CSI
  console, so More does not page there. `Run More file` and More started
  from the Workbench open their own CON: window and work.
- `NewShell CON:...`. NewShell always opens a HombreShell.
- A program's own console.device window: `CMD_READ` is not served; only
  CON: and RAW: windows read keys.
- Faint text, the bell, and the left and top offsets (`aSLO`, `aSTO`) of
  the CSI set.
- A program that is not in a shell sees `Ctrl+C` in a CON: window only at
  its next read, write or `WaitForChar` on the window.
- Keys follow the built-in keymap, whatever keymap the program sets.

[HombreShell](HombreShell) covers the shell itself.
