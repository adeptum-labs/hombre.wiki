# Typing and pointing over the link

With the [development link](Development-Link), the paired PC can also
press keys, move and click the mouse and work the joysticks of a running
Hombre. This is for a machine you cannot sit at, or one with no serial
port to see it through: a laptop on a shelf, a stick-booted PC across the
room. What the PC sends goes in where a real keyboard, mouse or joystick
delivers its input, so everything sees it as a real device: the
[System screen](System-Monitor) (F12), the [shell](HombreShell),
Intuition and the programs that read the keyboard and the game ports
themselves.

The commands need a kernel with link version 2, the first that takes
input. The tool refuses an older one with a message before it sends
anything.

    devlink.py key f12                       # open the System screen
    devlink.py script -e 'key f12; key 4 right right down 1 r y'
                                             # pick AGA on the Hardware tab
                                             # and restart
    devlink.py type --enter 'dir sys:'       # type into the shell
    devlink.py key ctrl+alt+2                # three keys at once
    devlink.py key +shift a b -shift         # AB
    devlink.py mouse 40 -10                  # nudge the pointer
    devlink.py mouse --abs 320 200 left     # click there
    devlink.py mouse wheel:-3                # scroll
    devlink.py joy 2 up+fire                 # jump and fire

The keys of the real keyboard still work at the same time. The two are
merged: with Shift held on the real keyboard, a typed `a` arrives as `A`.

## Sad disk and failure

Input works at the [sad disk](Getting-Started#when-nothing-can-start)
and never starts the system: `devlink.py key f12` opens the System screen
there, and keys reach the boot prompts the way typed ones do. It also works
after a failure, when F12 still opens the System screen.

## Keys

    devlink.py key [--hold MS] [--gap MS] KEY...
    devlink.py key --list

Each KEY is one of these:

| KEY | What it does |
|-----|--------------|
| `a`, `f12`, `ret` | Press the key, hold it, let go. |
| `ctrl+alt+2` | Press the keys in the order written, hold, let go in reverse. |
| `+shift` | Press and keep down. |
| `-shift` | Let go. |
| `+ctrl+alt`, `-ctrl+alt` | Several down, or several up, at once. |
| `f12:500` | Hold for 500 ms. |
| `amiga:5f` | The key with Amiga raw code 5F (Help). |

Names are not case-sensitive. A hold is 50 ms and the wait between keys
30 ms unless `--hold` and `--gap` say otherwise. A name the tool does not
know ends the command before it connects.

A key kept down with `+NAME` is let go when the command ends, because the
connection closes. To hold keys across commands, use a [script](#scripts).
At most six keys other than Shift, Ctrl, Alt and the Amiga keys can be
down at once, as on any keyboard; a seventh is refused.

### Key names

The names are those of QEMU's `sendkey`. Where the table gives several
names, any of them works. The second column is the USB key code Hombre
receives, the third the Amiga raw code a program sees, `-` where the Amiga
keyboard has no such key (Hombre still sees it: F11, F12 and the keys of
the System screen).

| Names | USB | Amiga |
|-------|-----|-------|
| a | 0x04 | 20 |
| b | 0x05 | 35 |
| c | 0x06 | 33 |
| d | 0x07 | 22 |
| e | 0x08 | 12 |
| f | 0x09 | 23 |
| g | 0x0A | 24 |
| h | 0x0B | 25 |
| i | 0x0C | 17 |
| j | 0x0D | 26 |
| k | 0x0E | 27 |
| l | 0x0F | 28 |
| m | 0x10 | 37 |
| n | 0x11 | 36 |
| o | 0x12 | 18 |
| p | 0x13 | 19 |
| q | 0x14 | 10 |
| r | 0x15 | 13 |
| s | 0x16 | 21 |
| t | 0x17 | 14 |
| u | 0x18 | 16 |
| v | 0x19 | 34 |
| w | 0x1A | 11 |
| x | 0x1B | 32 |
| y | 0x1C | 15 |
| z | 0x1D | 31 |
| 1 | 0x1E | 01 |
| 2 | 0x1F | 02 |
| 3 | 0x20 | 03 |
| 4 | 0x21 | 04 |
| 5 | 0x22 | 05 |
| 6 | 0x23 | 06 |
| 7 | 0x24 | 07 |
| 8 | 0x25 | 08 |
| 9 | 0x26 | 09 |
| 0 | 0x27 | 0A |
| ret, enter, return | 0x28 | 44 |
| esc, escape | 0x29 | 45 |
| backspace, bs | 0x2A | 41 |
| tab | 0x2B | 42 |
| spc, space | 0x2C | 40 |
| minus | 0x2D | 0B |
| equal | 0x2E | 0C |
| bracket_left | 0x2F | 1A |
| bracket_right | 0x30 | 1B |
| backslash | 0x31 | 0D |
| numbersign | 0x32 | 2B |
| semicolon | 0x33 | 29 |
| apostrophe | 0x34 | 2A |
| grave_accent | 0x35 | 00 |
| comma | 0x36 | 38 |
| dot | 0x37 | 39 |
| slash | 0x38 | 3A |
| caps_lock | 0x39 | 62 |
| f1 | 0x3A | 50 |
| f2 | 0x3B | 51 |
| f3 | 0x3C | 52 |
| f4 | 0x3D | 53 |
| f5 | 0x3E | 54 |
| f6 | 0x3F | 55 |
| f7 | 0x40 | 56 |
| f8 | 0x41 | 57 |
| f9 | 0x42 | 58 |
| f10 | 0x43 | 59 |
| f11 | 0x44 | - |
| f12 | 0x45 | - |
| print, sysrq | 0x46 | - |
| scroll_lock | 0x47 | - |
| pause | 0x48 | - |
| insert, help | 0x49 | 5F |
| home | 0x4A | - |
| pgup, pageup | 0x4B | - |
| delete, del | 0x4C | 46 |
| end | 0x4D | - |
| pgdn, pagedown | 0x4E | - |
| right | 0x4F | 4E |
| left | 0x50 | 4F |
| down | 0x51 | 4D |
| up | 0x52 | 4C |
| num_lock | 0x53 | - |
| kp_divide | 0x54 | 5C |
| kp_multiply | 0x55 | 5D |
| kp_subtract | 0x56 | 4A |
| kp_add | 0x57 | 5E |
| kp_enter | 0x58 | 43 |
| kp_1 | 0x59 | 1D |
| kp_2 | 0x5A | 1E |
| kp_3 | 0x5B | 1F |
| kp_4 | 0x5C | 2D |
| kp_5 | 0x5D | 2E |
| kp_6 | 0x5E | 2F |
| kp_7 | 0x5F | 3D |
| kp_8 | 0x60 | 3E |
| kp_9 | 0x61 | 3F |
| kp_0 | 0x62 | 0F |
| kp_decimal | 0x63 | 3C |
| less | 0x64 | 30 |
| menu | 0x65 | - |
| ctrl, ctrl_l, lctrl | 0xE0 | 63 |
| shift, shift_l, lshift | 0xE1 | 60 |
| alt, alt_l, lalt | 0xE2 | 64 |
| meta_l, lgui, lamiga | 0xE3 | 66 |
| ctrl_r, rctrl | 0xE4 | 63 |
| shift_r, rshift | 0xE5 | 61 |
| alt_r, ralt, altgr | 0xE6 | 65 |
| meta_r, rgui, ramiga | 0xE7 | 67 |

`key --list` prints the same table.

## Typing

    devlink.py type [--keymap se|us] [--enter] [--hold MS] [--gap MS] TEXT...

`type` presses the keys that make the text, with Shift or AltGr where the
character needs it. The words are joined with spaces. `\n` is Return, `\t`
is Tab and `\\` a backslash. `--enter` presses Return after the text. A
character the keymap cannot type ends the command before it connects.

Hombre's shell and console read keys with the Swedish layout, so `se`,
the default, types Latin-1 text the way the Swedish keyboard does: `:` is
Shift and the key that gives `.`, and `~` is AltGr and the key to the
right of `å`. The dead keys
(`´ ` ^ ¨`) cannot be typed. `us` types the US layout by key position,
which suits programs that map keys with `keymap.library`, whose built-in
map is the US one.

Typing holds each key 30 ms and waits 30 ms between characters.

## The mouse

    devlink.py mouse [--abs] [--hold MS] [--gap MS] [X Y] [ACTION...]

`mouse X Y` moves the pointer by X and Y counts, as a USB mouse reports
them: one count is one pixel on a 640 pixel wide screen. With `--abs` the
numbers are a position in pixels of the screen the pointer is on: the
System screen's 640 by 400 while it is open, otherwise the front screen.
The pointer is first sent to the top left corner and then moved from
there, so a program that reads the mouse counters itself sees that move.

The ACTIONs follow the move, each after the gap:

| ACTION | What it does |
|--------|--------------|
| `left`, `right`, `middle` | Click: press, hold 60 ms, let go. |
| `left:500` | Click holding 500 ms. |
| `double` | Two left clicks, 80 ms apart. |
| `+left`, `-left` | Press and keep down, or let go. |
| `wheel:3`, `wheel:-3` | Turn the wheel three notches; positive is away from you. |
| `move:200,0` | Move by counts, after an earlier action. |
| `to:100,50` | Move to a pixel position, after an earlier action. |

So `mouse --abs 100 50 +left move:200,0 -left` drags. A button kept down
with `+left` is let go when the command ends, so a drag needs one command
or a script.

## Joysticks

    devlink.py joy [--hold MS] [--gap MS] PORT ACTION...

PORT is 1 or 2. An ACTION is `up`, `down`, `left`, `right`, `fire` or
`fire2`: press, hold 100 ms (five frames, enough for a game that reads the
stick once a frame), let go. `up+fire` presses both together. `+left` and
`-left` press and let go on their own; `release` lets go of everything in
the port; `fire:300` holds 300 ms.

There is no joystick hardware in Hombre, so the link's sticks are
plugged into the game ports of the chip set model:

- **Port 2**, where a joystick goes. The directions are in JOY1DAT, fire is
  bit 7 of CIA-A's port A and `fire2` is bit 14 of POTGOR. This works
  whether or not the keyboard joystick of the Hardware tab is on, and
  the two are merged.
- **Port 1**, where the mouse is. The first press plugs a stick in: JOY0DAT
  then shows the stick in place of the mouse counters, which go on counting
  underneath. Fire is bit 6 of CIA-A's port A, as the left mouse button is,
  and `fire2` is bit 10 of POTGOR, as the right button is. `joy 1 unplug`
  gives the port back to the mouse, and so does the end of the connection.

As with the keyboard joystick, a program sees the registers only while it
has the chips: a game that took the machine over, not the desktop.

## Scripts

    devlink.py script [-e TEXT] [FILE|-]

A script runs timed input commands over one connection. Each line holds
`key`, `type`, `mouse` or `joy` with the arguments the command takes,
`wait SECONDS`, or `release`, which lets go of every key, button and
switch the link holds. `;` separates commands on a line, `#` starts a
comment and quotes work as in a shell. `-e` takes the script as text and
`-` reads it from standard input. A `#` starts a comment even inside a
word, and the shell-style quoting eats backslashes: put a text with `#` or
with `\n` in single quotes, `type 'echo a#b\n'`.

    # Open the System screen, choose AGA and restart
    key f12
    wait 1
    key 4 right right down 1 r y
    wait 20                  # let it boot
    type --enter 'dir sys:'
    mouse --abs 320 200 double
    joy 2 +fire              # hold fire ...
    wait 2
    joy 2 -fire              # ... and let go

The whole script is read and checked before the tool connects, and an
error names the line: `line 7: unknown key 'ctlr'`. Nothing is sent then.
A key held with `+NAME` stays down across lines until `-NAME`, `release` or
the end of the script. `wait` sleeps on the PC and keeps the link alive, so
there is no limit to it.

## Limits

- The kernel plays one list of events at a time and answers when it is
  done: the tool sends the next list only then. A list holds at most 2047
  events; the tool splits a longer one by itself.
- The kernel keeps the time between two events at least as long as the
  tool says, whatever the network does.
- When the connection ends, for any reason, whatever the link held goes
  up: keys, buttons and switches. The log says `devlink: let go of the held
  input` when there was something.
- A real keyboard and the link's keys together still hold at most six
  keys at once.
