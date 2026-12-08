# Sound: Paula and audio.device

A tracker replayer that pokes Paula's registers and a program that asks
audio.device for a sound are played the same way on Hombre: by a mixer
modelled on Paula's four channels, through the PC's HD Audio card.

![The Paula mixer](images/hardware-paula.svg)

## The mixer

- **Four voices,** each with a period and a volume, as on Paula. Voices 0
  and 3 play on the left, 1 and 2 on the right.
- **Rate.** A voice steps through its samples at the colour clock divided
  by its period, with no interpolation. The colour clock is that of the
  [video standard](Amiga-Hardware#pal-and-ntsc) the machine runs at.
- **Output.** 48 000 stereo frames a second in 16 bits. Without a sound
  card the mixer still runs in real time and drops the frames, so programs
  that wait for a sound to end go on.
- **Silence.** After a second without sound the card's stream stops. The
  next sound starts it again.
- **Volume.** The [system monitor's volume](System-Monitor#sound-volume)
  scales everything the card plays.

## audio.device

- A `CMD_WRITE` becomes a buffer with its data, length, period, volume and
  cycles; 0 cycles plays it forever. A voice holds the buffer it plays and
  one queued buffer, which follows without a gap or a click.
- `ADCMD_PERVOL` changes period and volume at once, or at the end of the
  cycle with `ADIOF_SYNCCYCLE`. The period is at least 124 and the volume
  at most 64.
- `CMD_STOP` pauses voices, `CMD_START` resumes them, and `ADCMD_FINISH`
  ends a buffer at once or at the end of its cycle.
- A buffer that starts, ends a cycle or finishes replies to the requests
  that wait for it.

## Paula's registers

A program that writes AUD0 to AUD3's LC, LEN, PER and VOL and the audio
bits of DMACON plays through a mixer of its own, added to audio.device's
sound.

- **DMA on.** A channel whose bit and DMAEN go on copies LC and LEN and
  plays that block once. At the end of every block it takes LC and LEN
  again, so the loop a replayer writes once the block plays follows it. A
  length of 0 is 65 536 words.
- **DMA off.** The channel holds the level of the last sample it played
  for up to a tenth of a second, then stops. So a program that turns DMA
  off and on again to start a note makes no click.
- **Period and volume** take effect at once; a volume above 64 plays as
  64.
- **Under Forbid** the sound plays on, as Paula's DMA does on an Amiga.
- **At the end.** A program that ends, or is ended from the system
  monitor, with channels on has their DMA turned off.

The audio interrupts, ADKCON's modulation and AUDxDAT written by the
processor are not modelled.

Next: [exceptions and interrupts](Amiga-Hardware-Exceptions).
