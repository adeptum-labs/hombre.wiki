# The Paula mixer

A tracker replayer that pokes Paula's registers and a program that asks
audio.device for a sound are played the same way on Hombre: by a mixer
modelled on Paula's four channels, through the PC's HD Audio card.

![The Paula mixer](images/hardware-paula.svg)

audio.device (`common/libs/audio_device/audio_device.cpp`) plays through a four-voice
mixer, `PaulaMixer` in `common/hardware/paula_mixer.hpp`, one voice for
each of its channels. A program that writes Paula's registers itself plays
through a mixer of its own; see [the registers](#the-registers).

## audio.device

- **Buffers.** A `CMD_WRITE` becomes a buffer: `ioa_Data`, `ioa_Length`,
  `ioa_Period`, `ioa_Volume` and `ioa_Cycles`, where 0 cycles plays it
  forever. A voice holds the buffer it plays and one queued buffer, which
  follows without a gap. A buffer shorter than 2 bytes is refused, and an
  odd length loses its last byte.
- **Period and volume.** A write with `ADIOF_PERVOL` loads its period and
  volume when it starts; one without keeps the voice's. `ADCMD_PERVOL`
  changes them at once, or at the end of the cycle with `ADIOF_SYNCCYCLE`.
  The period is at least 124 and the volume at most 64.
- **Rate.** A voice moves colour clock / (period × 48 000) bytes of its
  buffer for each output frame, kept as a 16.16 fixed-point step, at the
  colour clock of the standard the machine runs at when the voice takes
  its period. A frame takes the byte the voice is on; one in which a new
  byte begins weighs the old and the new by the time each covers. What is left over at the end of a buffer carries into the
  next, so repeats and queued buffers join without a click.
- **Mixing.** Each sample is multiplied by its volume. Voices 0 and 3 add
  up on the left, 1 and 2 on the right. Each sum is doubled and clamped to
  16 bits.
- **Events.** A buffer that starts, ends a cycle or finishes gives an
  event, which audio.device turns into replies to the waiting requests.
  The replies are queued in order and sent with the system's lock held: at
  once when a task's own poll rendered the sound, and at the next poll, or
  the next BeginIO or AbortIO, when a timer tick did.
  `CMD_STOP` pauses voices, `CMD_START` resumes them, and `ADCMD_FINISH`
  ends a buffer at once or at the end of its cycle.
- **Output.** 48 000 stereo frames a second, rendered 32 frames at a time
  as the HD Audio controller asks for them. Without a sound card
  audio.device still renders in real time and drops the frames, so
  programs that wait for a sound to end go on.
- **Silence.** After a second in which audio.device is idle and no Paula
  channel plays, the card's stream stops. The next sound starts it again.
- **Volume.** The [system monitor's volume](System-Monitor-Settings#sound-volume)
  scales everything the card plays.
- **Samples** are read from guest memory as they play.

## The registers

![How a program's Paula channels reach the card](images/hardware-paula-registers.svg)

`common/hardware/paula.cpp` keeps AUD0 to AUD3's LC, LEN, PER, VOL and DAT
and the audio bits of DMACON, as a tracker replayer drives them:

- **DMA on.** A channel whose bit and DMAEN go on copies LC and LEN and
  plays that block once. At the end of every block it takes LC and LEN
  again, so the loop a replayer writes once the block plays follows it. A
  length of 0 is 65 536 words.
- **DMA off.** Clearing the channel's bit, or DMAEN, stops its fetching.
  It holds the level of the last sample it played, as Paula's output does,
  for up to a tenth of a second, and then ramps that level to zero over
  192 frames (4 ms) instead of stepping to it. So a program that turns
  DMA off and on again to start a note makes no click, and one that leaves
  DMA off does not click when the hold ends. A voice that starts again
  during the ramp ends it.
- **Period and volume** need no new block; a volume above 64 plays as 64.
- **Timing.** Each change is kept with the time the program made it, and
  played at that time, so the short DMA off that restarts a note stays
  short. The mixer runs about 2 ms behind the clock, before the card's own
  buffer. It keeps up to 512 changes; past that the oldest are lost.
- **Following the clock.** The frames follow the clock slowly, at most four
  frames (83 us) a call, so a late refill does not bend the pitch. When the
  card's refill starts over past the play position, or its stream starts
  again, the driver tells Paula and the frames jump to the clock at once;
  so they do when more than 50 ms off. The output filter keeps its state
  across the jump, so there is no second step.
- **Looping blocks.** A block that plays over and over is told to the
  mixer again every 20 ms, marked as the same block. A voice that already
  plays it is left alone, wherever it is in the cycle, so a late refill
  does not restart a looping instrument at byte 0 and click. A new block
  found when the voice is not at the edge of its cycle is followed: a
  voice behind the clock goes on in the new block from the same place, one
  ahead plays out its cycle first; only a voice more than half the new
  block off starts it at once, and that is counted as a restart.
- **Output.** The registers' sound is [filtered](#filters), then added to
  audio.device's, clamped to 16 bits. Its samples come from chip memory.
- **Under Forbid** the sound plays on: the card is filled at the end of
  each of the program's time slices, as Paula's DMA and audio.device's
  interrupts go on under Forbid on an Amiga.
- **How the card is fed.** The card plays from a ring that holds 43 ms, so
  it has to be refilled every few milliseconds. Sound goes first: the first
  core refills it before anything else it does when it polls the devices,
  at the latest at the end of each 4 ms time slice, and a task under Forbid
  does it at the end of its slices. Both need the system's lock, which a
  Forbid on another core can keep from the first core, and a task that
  waits in the idle loop reaches the end of no slice. So the 1 ms timer tick
  of every core looks at the time of the last refill; when it is more than
  6 ms ago, the tick refills the ring itself, with everything: Paula's
  channels and audio.device's sound. Neither needs the system's lock: each
  has a short lock of its own, held with interrupts off. This holds on a
  machine with one processor too. One refill runs at a time: a call that
  finds another under way does nothing. Every core's tick also watches the
  stream: a ring that nobody refills for 43 ms is stopped, so that its last
  sound does not repeat, and starts again from silence. The 43 ms count from
  when a refill read the play position, so that a refill the card kept
  waiting does not stop the stream the moment it ends. A refill under way is
  left to finish, unless the watch has seen it going for 43 ms.
- **A late refill.** The frames just past the play position may already be
  in the controller, so the refill never writes them: a guard of twice the
  stream's FIFO, 64 to 128 frames (1.3 to 2.7 ms). A refill up to about
  40 ms late goes on writing from where the last one ended. A later one,
  or one that finds the play position past what was written, starts the
  guard past the play position and fades in over 2 ms. Everything behind
  the play position is cleared at each refill, so frames that are not
  rewritten play as silence and never as sound from a lap before. After
  each refill the 2 ms after the last frame fade to silence; the next
  refill overwrites that tail, so it plays only when the next one is late.
- **Sound figures.** Once a second the driver and Paula's mixer report
  what went wrong in it: the longest gap between two refills and how many
  were later than 16, 21.3 and 42.7 ms; refills that had to start over past
  the play position; stops and restarts by the stall watch; stalls of the
  controller's position (the clock moved over 10 ms and the position did
  not, the host's sound thread stopped); FIFO errors of the stream, which
  the driver reads and clears; voices the mixer had to restart because a
  new block began more than half a block away from where the voice was; voices whose held level
  ended; times Paula's clock moved by over 50 ms to meet the real one; and
  changes lost because more than 512 were waiting. A second in which any of
  them counted gives an `audio:` line on the serial log, and the figures
  show under those of the
  [chip set](System-Monitor-Chip-Set-Figures#sound-figures) on F11. A
  crackle heard while all of them stay 0 comes from the host's sound
  backend, not from the guest.
- **At the end.** A program that ends, or is ended from the system
  monitor, with channels on has their DMA turned off.

## Audio interrupts

Each channel asks for its interrupt, AUD0 to AUD3 in INTREQ at level 4, as
Paula does:

- **When.** With DMA on, as the first word of a block is fetched, within a
  line of the write to DMACON, and then each time the channel takes LC and
  LEN again at the end of a block. A block lasts its length in bytes times
  its period, in colour clocks of the
  [video standard](Amiga-Hardware-Video). A new period moves the end of the
  block that plays.
- **Chaining.** A handler that writes LC and LEN when its request comes
  sets the block after the one that just started, as on an Amiga, so
  replayers and games that chain samples from the interrupt work.
- **Raised.** A request that has come counts at once, and is set in INTREQ
  when a register is read or the interrupt is delivered, as the blitter's
  is. A write to INTREQ that clears the bit before then leaves the request,
  so a handler that the host made late still gets its call.
- **Delivered** to a program's own level 4 handler, as
  [interrupts](Amiga-Hardware-Interrupts#hardware-interrupts) tells, or to
  the handlers [`SetIntVector`](Amiga-Hardware-Interrupts#setintvector)
  put in place. For a
  program with its own handler the processor's timer is set to the next
  request, so the handler is entered as the block starts and not at the
  next tick.
- **AUDxDAT.** With the channel's DMA off, a word written to AUDxDAT of an
  idle channel whose request is clear plays, and asks for the next one at
  once. At the end of each word the channel plays the newest word written
  if the last request was acknowledged, and stops if it was not.

## Filters

The registers' sound passes the low-pass filters of an Amiga 500;
audio.device's does not.

- **Always on:** 6 dB an octave from about 4.9 kHz.
- **The LED filter:** 12 dB an octave from about 3.3 kHz. It is in while
  bit 1 of CIA-A's port A, `$BFE001`, is low, which on an Amiga lights the
  power light brightly. It is in from boot until a program sets the bit.
- **The coupling:** a high-pass at about 5 Hz, as the capacitor that
  couples an A500's audio output has, also always on. A level that holds,
  such as a voice left on a non-zero sample, decays with a time constant of
  31.8 ms instead of staying as a step: after 100 ms 4 percent of it is
  left, after a third of a second 3 in 100 000. It lowers 20 Hz by 3
  percent and 100 Hz by 0.1 percent. Samples that are not centred on zero
  lose their offset: Toki's cracktro had a mean of -140 to -420 before and
  has 0 now, and its music keeps its level within a few percent. The
  filter works in 64-bit integers: the low-pass keeps 16 bits below a
  sample's, the high-pass 24, because it loses only 6.5 in 10 000 of its
  level a frame, which 16 bits would round away. The sum of four voices at
  full volume and amplitude, 32 512 on a side, may swing past full scale in the
  high-pass and is then clamped, never wrapped.
- **The tail.** When no channel plays, the sound path goes on rendering
  until no voice is held or ramping and the filters' state is below half a
  sample, about a third of a second after a full-scale level, and only then
  stops, so the decay is never cut. The card's stream is kept going meanwhile.

ADKCON's modulation is not modelled. The periods count the colour clock of
the [video standard](Amiga-Hardware-Video).

Next: [processor exceptions](Amiga-Hardware-Exceptions).
