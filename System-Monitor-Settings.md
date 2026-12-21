# Themes and sound volume

The [system monitor](System-Monitor)'s **Settings** tab picks the look of
the whole system, and its bottom line sets the sound volume.

## Themes

The System screen has four tabs at the right of its title bar, **System
Monitor**, **Settings**, [**Network**](Networking) and
[**Hardware**](System-Monitor#hardware); keys `1` to `4` pick them.
Settings shows the themes,
each with a small preview, four to a page; with more than four, `<` and `>`
buttons turn the pages. Click a preview, or step through the themes with
`T` and `Shift`+`T`, which work on every tab, or with the arrow keys on
this one.

![The Settings tab](images/system-monitor-settings.png)

A theme is the look of the whole system: window frames, title bars, the
screen bar, menus, requesters, gadgets and the monitor itself. Open
screens and windows repaint at once.

- **Hombre:** the default, shown in the other pictures of the monitor.
- **Workbench 3.1:** the flat bevels and four colours of AmigaOS 3.1.
- **OS4:** blue striped title bars, rounded tabs and smoothed text in the
  monitor.
- **Elementary:** rounded cards and a blue accent, after elementary OS.

<p align="center">
  <img src="images/system-monitor-theme-workbench31.png" alt="The monitor in the Workbench 3.1 theme" width="32%">
  <img src="images/system-monitor-theme-os4.png" alt="The monitor in the OS4 theme" width="32%">
  <img src="images/system-monitor-theme-elementary.png" alt="The monitor in the Elementary theme" width="32%">
</p>

The colours of every theme follow the Palette preferences. Where a chosen
colour would make text unreadable, the theme picks a contrasting one.

A screen of fewer than five bitplanes keeps the classic look in every
theme. Window sizes and gadget positions are the same in every theme, so
programs see no difference.

[Theme engine](Theme-Engine) tells how themes are built and how to add
one of your own: a folder with a `theme.json`, and no code.

### Where the choices are kept

The theme, the volume and the [hardware choices](System-Monitor#hardware)
are saved in `HOMBRE.CFG` on the boot volume, the file that also holds the
[network settings](Networking). They are its entries `monitor.theme`,
`monitor.volume` and `monitor.hardware`. The hardware entry reads like
`cpu=auto chipset=ecs floppy=turbo joystick=on max68000=off max68020=off`.
So they stay whichever disk starts, and a pick made at the sad disk or
during a boot block game is saved too. The theme and hardware choices are
saved at once, the volume about a second after its last change.

The Settings and Hardware tabs say how this stands:

- `Settings are kept on the boot medium.`
- `Settings last until the machine is switched off.` when the boot volume
  is missing or cannot be written. The choices then hold for the session
  only. **Reboot** hands on the volume and the hardware choices, but not
  the theme.
- `Saving the settings on the boot medium failed.`

`make run` opens the boot image as a snapshot, so nothing saved there is
kept from one QEMU run to the next.

Older versions kept each choice in a file of its own, `monitor.prefs`,
`volume.prefs` and `hardware.prefs` in `ENVARC:Sys`. Hombre reads such a
file only while `HOMBRE.CFG` has no entry for that choice, then saves what
it read there. It no longer writes these files.

## Sound volume

The slider on the bottom line is the master volume for everything Hombre
plays, `audio.device` and the sound hardware alike. It starts at 40% and
stays where you leave it, also across restarts.

- Drag the knob, or click the track to step towards the pointer. The wheel
  over the slider or the level steps once per notch.
- `+` and `-` go up and down to the next ten, in every view of the
  monitor.
- **Mute**, a click on the speaker or `M` silences the sound and keeps the
  level; the same again brings it back, and so does changing the level.

The waves beside the speaker show the level: none at 0, one up to 50, two
above, a cross when muted. The level follows an even slope to the ear, so
50% plays at a quarter of full amplitude. Without a sound card the line
reads `no sound card` and the keys do nothing.

### What is kept

**Reboot** hands the level and the mute to the restarted Hombre, from a
boot block game too. To last over a power-off or a reset of the machine,
they are [saved in `HOMBRE.CFG`](#where-the-choices-are-kept).

At start Hombre takes the first of these:

1. the setting a **Reboot** handed on,
2. the `monitor.volume` entry,
3. an older `volume.prefs`,
4. 40%, not muted.

An older file is read from the disk the system starts from. When a boot
block starts or nothing can boot, the first hard disk partition that has it
is used, then the first floppy. A file whose first line is not
`volume=60` or `volume=60 muted`, with a level of your own, counts as
missing.
