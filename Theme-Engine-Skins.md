# Skins

A **theme** is what the user picks. A **skin** is the set of shapes a
painter draws, and it is code. A theme names its skin and brings colours,
a follow mode and picture overrides. There are four skins, and each is a
folder under `skins/` with a `skin.json` that tells what a theme of it may
and must give:

- **Classic** draws the AmigaOS 3.1 look: flat bevels in the screen's
  DrawInfo pens. No pictures. Follow mode `pens`. Monitor colour
  `warning`.
- **Hombre** draws gradient title bars and rounded window corners. Follow
  modes `pens`, `shift`, `fixed`. No monitor colours.
- **OS4** draws striped title bars, raised faces with a bevel, rounded
  tabs, smoothed text in the monitor, and a backdrop. Follow modes
  `shift`, `fixed`. Monitor colours `backdrop`, `shadow`.
- **Elementary** draws rounded cards, round gadgets and a blue accent,
  with smoothed text and a backdrop in the monitor. Follow modes `shift`,
  `fixed`. Monitor colours `backdrop`, `track`, `selection`, `knob`,
  `frame`, `pale`, `light`.

The first follow mode of a skin is its default.

A theme of a skin must give every monitor colour of the skin, directly or
through its base, and may give no other. `warning` is the ink of warnings,
`backdrop` the colour around the monitor's window and `shadow` the colour
of its shadows. `track`, `selection`, `knob`, `frame`, `pale` and `light`
tint the Elementary monitor's scroll tracks, selection, knobs, frames and
two pale surfaces. The Classic and Hombre monitors paint no backdrop; their
windows stand on the colour of the background pen.

A screen of fewer than five bitplanes uses the Classic skin in every theme.
The Workbench screen starts with eight on every chip set, and the chip set
does not limit it. A program's own screen in
an Amiga display mode goes no deeper than the
[chip set](System-Monitor#hardware) allows. On OCS and ECS that is four
bitplanes in high resolution and five in low resolution, so a high
resolution screen there is Classic. AGA and Hombre allow eight.

## Pictures of each skin

A picture is a small indexed PNG, drawn as a nine-slice picture. The sizes
below are in pixels, width by height. A theme can replace any of them with
a picture of the same size.

![An active Hombre window enlarged, each part labelled with the picture that draws it: bar_active, button_body, close_glyph, zoom_normal, depth_normal, grip_horizontal and size_gadget, and the parts drawn by program](images/theme-hombre-window.svg)

**Hombre** (14 pictures, in `skins/hombre`)

Title bars `bar_active` (1x8) and `bar_inactive` (1x6), one pixel per step
of the bar. Button faces `button_body` (1x3) and `button_body_pressed`
(1x4). `close_glyph` (7x5). `depth_normal`, `depth_pressed`, `zoom_normal`,
`zoom_pressed` and `size_gadget` (7x7 each). Knob grips `grip_horizontal`
(1x5) and `grip_vertical` (5x1). Tabs `tab_active` (1x4) and `tab_inactive`
(1x3).

**Elementary** (8 pictures)

Title bars `bar_active` (1x3) and `bar_inactive` (1x1). `field` (3x3), the
frame of a field. `circle11` (11x11), the round gadget. `xmark` (5x5), the
cross on the close button. `depth_button`, `zoom_button` and `size_gadget`
(7x7 each).

**OS4** (31 pictures)

Title bars `bar_active` (1x9) and `bar_inactive` (1x7), with
`bar_active_short` and `bar_inactive_short` (1x1) for bars below their
smallest size. The raised face of a gadget in three states, `face_normal`,
`face_pressed` and `face_selected` (5x7), and the same with `_plain` (5x5)
without a paper pen. `field` and `field_plain` (5x5), `sunken` and
`sunken_plain` (3x3). Knobs: `knob_x` and `knob_x_held` (3x5), `knob_y` and
`knob_y_held` (5x3), `knob_bevel` (5x5), `knob_grip_x` (5x3) and
`knob_grip_y` (3x5). The sheet of the close button, `sheet_normal` and
`sheet_pressed`, and their `_small` forms (4x4).
`depth_normal`, `depth_pressed`, `zoom_normal`, `zoom_pressed` and
`size_gadget` (7x7 each). `tab_strip` (1x3), the strip under a row of
tabs.

![An enlarged OS4 window with buttons in three states, a field, a check box and a slider, each part labelled with its picture; the slider knob is knob_x with knob_bevel and knob_grip_x drawn over it](images/theme-os4-parts.svg)

The picture files are in `skins/<skin>/`, and their sizes, slices and
smallest sizes are in that skin's `skin.json`.

## Toolbar icons

Each skin draws the six buttons of a drawer's toolbar with its own icons:
parent, view as icons, view as list, new drawer, Information and Delete.

![The six toolbar icons of each skin, enlarged, one row each for Classic, Hombre, OS4 and Elementary](images/toolbar-icons.png)

They are the PNGs in `skins/<skin>/toolbar/`, built into the kernel. Their
colours are drawn in the nearest the screen's palette holds.

## What a theme can and cannot change

A theme can:

- choose one of the four skins;
- set every colour of the theme pens and how they follow the Palette
  preferences;
- replace any picture of its skin with a PNG of the same size: another
  bevel, glyph, gradient or corner pixels;
- set the monitor colours its skin uses;
- inherit all it leaves out from a base theme;
- set its shown name, prefs name, aliases and place in the list.

A theme cannot change what is code:

- the shapes that are drawn by program, such as the rounded window corners
  (3 rows for Hombre, 5 for Elementary), tab outlines and pill knobs;
- the size of a picture, or add a picture the painters do not draw;
- the toolbar icons, which belong to the skin;
- gadget sizes, borders, fonts and other metrics, as programs rely on them
  being equal in every theme;
- the rule by which colours follow the preferences;
- the layout of the monitor, or a backdrop in a Classic or Hombre theme.

Those need a new skin, which is code. See
[Adding a skin](Theme-Engine-Internals#adding-a-skin).

Next: [colours and pictures](Theme-Engine-Pictures).
