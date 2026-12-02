# The Paula mixer

How [the Amiga hardware](Amiga-Hardware) plays audio.device's sound.

![The Paula mixer](images/hardware-paula.svg)

Sound does not go through the Paula registers. audio.device
(`common/libs/audio_device.cpp`) plays through a four-voice mixer,
`PaulaMixer` in `common/hardware/paula_mixer.hpp`, one voice for each of its
channels.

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
  buffer for each output frame, with the colour clock of the standard the
  machine runs at when the voice takes its period, kept as a 16.16 fixed-point step. Each frame takes
  the byte the voice is on; there is no interpolation. What is left over at
  the end of a buffer carries into the next one, so repeats and queued
  buffers join without a click.
- **Mixing.** Each sample is multiplied by its volume. Voices 0 and 3 add up
  on the left, 1 and 2 on the right. Each sum is doubled and clamped to 16
  bits.
- **Events.** A buffer that starts, ends a cycle or finishes gives an
  event, and audio.device turns the events into replies to the waiting
  requests. `CMD_STOP` pauses voices, `CMD_START` resumes them, and
  `ADCMD_FINISH` ends a buffer at once or at the end of its cycle.

The output is 48 000 stereo frames a second, rendered 32 frames at a time
as the HD Audio controller asks for them. Without a sound card audio.device
still renders in real time and drops the frames, so programs that wait for
a sound to end go on. The sample bytes are read from guest memory as they
play.

## See also

- [Video standard and beam](Amiga-Hardware-Video) for the colour clock the periods
  count.
- [The Amiga hardware](Amiga-Hardware) for the parts, what is not
  modelled yet and the source files.
