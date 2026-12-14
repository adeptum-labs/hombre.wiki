# Themes and sound volume

The [system monitor](System-Monitor)'s **Settings** tab picks the look of
the whole system, and its bottom line sets the sound volume.

## Themes

The System screen has three tabs at the right of its title bar, **System
Monitor**, **Settings** and [**Network**](Networking); keys `1`, `2` and
`3` pick them. Settings shows the themes,
each with a small preview, four to a page; with more than four, `<` and `>`
buttons turn the pages. Click a preview, or step through the themes with
`T` and `Shift`+`T`, which work on both tabs.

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

### Where the choice is kept

The theme is written to `ENV:Sys/monitor.prefs` and
`ENVARC:Sys/monitor.prefs`. At the next start it is read from the disk
before anything boots, so the sad disk shows it too. When `ENVARC:` cannot
be written, as on a write-protected floppy or at the sad disk, the monitor says
`Theme cannot be saved: ENVARC: is not available` and the theme lasts
until the machine restarts. A hard disk needs the `Prefs/Env-Archive`
drawer.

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
boot block game too.

To last over a power-off or a reset of the machine, the setting is saved
to `ENV:Sys/volume.prefs` and `ENVARC:Sys/volume.prefs` about a second
after the last change. The file is one line, `volume=60`, or
`volume=60 muted`. As with the theme, a hard disk needs the
`Prefs/Env-Archive` drawer. On a floppy that cannot be written, nothing
is saved and the serial log says so once. A boot block game saves nothing.

At start Hombre takes the first of these:

1. the setting a **Reboot** handed on,
2. the saved `volume.prefs`,
3. 40%, not muted.

The file is read from the disk the system starts from. When a boot block
starts or nothing can boot, the first hard disk partition that has it is
used, then the first floppy. A file whose first line is not of that form
counts as missing.
