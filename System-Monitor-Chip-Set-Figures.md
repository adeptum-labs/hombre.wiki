# Chip set figures

A program that takes the machine over draws on the emulated
[chip set](Amiga-Hardware-Display).
While its picture is shown, Hombre measures what that costs, once a
second.

**F11** draws the figures in the black border right of the picture, or
under it where the sides are too narrow, and hides them again. They are
off at start. A picture that fills the screen leaves no border: open the
monitor with **F12** instead. Its **CPU** title line gives the frames a
second and the drawing time, and with up to six cores the rest stands
below the cores. The monitor keeps the last whole second before it
opened. The serial log gets a `chipset:` line every second.

| On screen | Serial log | Meaning, per second |
|---|---|---|
| `new` | `new` | Frames with a row that changed: the program's frame rate. |
| `emu` | `frames` | Frames the copper emulated. |
| `full` | `full` | Frames drawn to their last row. |
| `repl` | `replaced` | Frames replaced by the next one before that. |
| `rows` | `rows` | Rows stored. |
| `px` | `px` | Screen pixels stored. |
| `draw` | `draw` | Microseconds spent drawing, the present included. |
| `pres` | `pres` | Microseconds copying the finished frame to the framebuffer. |
| `presmax` (`pmax` in a narrow border) | `presmax` | Longest single copy, in microseconds. |
| `cop` | `copper` | Microseconds in the copper and the bitplane fetches. |
| `tick` | `tick` | Longest single run of the display's timer work, in microseconds. |
| `irq%` | `irq` | Share of core 0 spent in its timer interrupt. |
| `halt%` (`hlt%`) | `halt` | Share of the program's core spent halted in its wait loops, up to the interrupt that ended each halt and including that interrupt's work. |
| `blt` | `blit`, `w` | Words blitted. |
| `bltt` | `blit`, `us` | Microseconds blitting. |
| `vpos` | `vpos` | Reads of `VPOSR` and `VHPOSR`. |
| `core` | `core` | Core the program's task last ran on. |
| `wide`, `high` | `320x256` | Window shown, in low resolution pixels and lines. |
| `hres` | `hires`, `lores` | 1 for a high or super high resolution picture. |

The serial log alone has `late` and its `us`: the
[wait loop](Multiple-Cores-Wait-Loops#a-program-that-waits-in-a-loop)
halts that ended after the moment they waited for, and the longest delay
in microseconds.

A border too narrow for a name and its value on one line puts the value
under the name, and shortens large ones with `k` or `M`.

## Sound figures

F11 also draws the counts of the sound card's feed, in the column below
the chip set's or, under the picture, as a line of their own
(`snd gap 31ms >16:2 ...`). They count a second as well, and the serial
log gets an `audio:` line for each second in which any of them counted.
[Paula](Amiga-Hardware-Paula) tells what a late refill does.

| On screen | Serial log | Meaning, per second |
|---|---|---|
| `gap` | `gap` | Longest time between two refills of the card, in milliseconds on screen. |
| `>16`, `>21`, `>42` | `late16`, `late21`, `late42` | Refills later than 16, 21.3 and 42.7 ms. |
| `reset` | `reset` | Refills that started over past the play position. |
| `stop`, `go` | `stop`, `go` | Times the stall watch stopped the stream, and started it again. |
| `stall` | `stall` | Times the stream's position stood still for over 10 ms. |
| `fifoe` | `fifoe` | FIFO errors the stream reported. |
| `fwd` | `restart` | Voices restarted because a new block began more than half a block away from where the voice was. |
| `hold` | `hold` | Voices whose held level ended after a tenth of a second and ramped to zero over 4 ms. |
| `sync` | `resync` | Times Paula's clock jumped to meet the real one: more than 50 ms off, or the card's refill started over. |
| `drop` | `drop` | Changes lost from the queue of 512. |

A crackle while all of these stay at 0 is the host's sound backend.

The frames that changed are told from the rows the drawing looked at, so
a high `repl` can make `new` low. `draw` and `tick` are time on core 0.
`copper` and `blit` include work on the program's own core.

`make bench-chipset` times the stages of the drawing on the build
machine, into ordinary memory rather than video memory.

Back to the [system monitor](System-Monitor).
