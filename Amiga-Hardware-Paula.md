# The Paula mixer

How [the Amiga hardware](Amiga-Hardware) plays audio.device's sound and
the sound of programs that drive Paula's registers.

![The Paula mixer](images/hardware-paula.svg)

audio.device (`common/libs/audio_device.cpp`) plays through a four-voice
mixer, `PaulaMixer` in `common/hardware/paula_mixer.hpp`, one voice for each
of its channels. A program that writes Paula's registers itself plays
through a mixer of its own; see [the registers](#the-registers).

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
  buffer for each output frame, kept as a 16.16 fixed-point step. The
  colour clock is that of the standard the machine runs at when the voice
  takes its period. Each frame takes the byte the voice is on; there is no
  interpolation. What is left over at the end of a buffer carries into the
  next one, so repeats and queued buffers join without a click.
- **Mixing.** Each sample is multiplied by its volume. Voices 0 and 3 add up
  on the left, 1 and 2 on the right. Each sum is doubled and clamped to 16
  bits.
- **Events.** A buffer that starts, ends a cycle or finishes gives an
  event, and audio.device turns the events into replies to the waiting
  requests. `CMD_STOP` pauses voices, `CMD_START` resumes them, and
  `ADCMD_FINISH` ends a buffer at once or at the end of its cycle.
- **Output.** 48 000 stereo frames a second, rendered 32 frames at a time
  as the HD Audio controller asks for them. Without a sound card
  audio.device still renders in real time and drops the frames, so
  programs that wait for a sound to end go on.
- **Volume.** The [system monitor's volume](System-Monitor#sound-volume)
  scales everything the card plays.
- **Samples.** The sample bytes are read from guest memory as they play.

## The registers

`common/hardware/paula.cpp` keeps AUD0 to AUD3's LC, LEN, PER and VOL and
the audio bits of DMACON, as a tracker replayer drives them:

- **DMA on.** A channel whose bit and DMAEN go on copies LC and LEN and
  plays that block once. At the end of every block it takes LC and LEN
  again, so the loop a replayer writes once the block plays follows it.
  A length of 0 is 65 536 words.
- **DMA off.** Clearing the channel's bit, or DMAEN, silences it.
- **Period and volume** take effect at once; a volume above 64 plays as
  64.
- **Output.** The sound card's pump hands what changed to the registers'
  mixer, which plays ahead of the beam by the card's buffer and is added
  to audio.device's sound, clamped to 16 bits. Its samples are read from
  chip memory.
- **Under Forbid.** The sound plays on while a program holds `Forbid()`:
  the card is filled at the end of each of the program's time slices, as
  Paula's DMA and audio.device's interrupts go on under Forbid on an
  Amiga.
- **At the end.** A program that ends, or is ended from the system
  monitor, with channels on has their DMA turned off.

The audio interrupts, ADKCON's modulation and AUDxDAT written by the
processor are not modelled.

## See also

- [Video standard and beam](Amiga-Hardware-Video) for the colour clock the
  periods count.
