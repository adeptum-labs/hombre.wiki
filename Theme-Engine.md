# Theme engine

One theme decides how the whole system looks: window frames, title bars,
the screen bar, menus, requesters, gadgets and the system monitor. A theme
is pure data. It is a folder with a `theme.json` and, if you want, a few
small PNG pictures. Drop the folder into `themes/`, run `make`, and the
theme is in the system. No C++, no Python and no test changes.

This page tells how to use the themes, how to add one, what a theme can
say, and how the engine works.

- [Using the themes](#using-the-themes)
- [Adding a theme](#adding-a-theme)
- [theme.json reference](#themejson-reference)
- [Skins](#skins)
- [Colours](#colours)
- [Pictures](#pictures)
- [Build and checks](#build-and-checks)
- [How it works](#how-it-works)
- [Drawing in the theme](#drawing-in-the-theme)
- [Adding a skin](#adding-a-skin)

## Using the themes

Open the [system monitor](System-Monitor#themes) with `F12`, go to
**Settings** and click a preview, or press `T` and `Shift`+`T`. Open
screens and windows repaint at once.

The shipped set has four themes:

| Shown name | Prefs name | Skin |
|---|---|---|
| Hombre (the default) | `hombre` | Hombre |
| Workbench 3.1 | `workbench31` | Classic |
| OS4 | `os4` | OS4 |
| Elementary | `elementary` | Elementary |

The Settings tab shows four previews at a time. With more than four themes
the previews are in **pages** of four, and a `<` button, the page number
(`1/2`) and a `>` button appear at the right end of the hint lines. The
page buttons, and the mouse wheel over the THEME group, change only the
page, not the theme. With four themes or fewer there are no page controls.

![The Settings tab with the first page of previews](images/theme-settings-page1.png)

*Page 1 of a build with seven themes: the four shipped themes and the pager.*

![The Settings tab, second page](images/theme-settings-page2.png)

*Page 2 of the same build: Midnight, Dusk and Slate, the three example
themes of `tests/fixtures/themes`.*

`T` and `Shift`+`T` step to the next and the previous theme, and the
arrow keys do the same on the Settings tab. They wrap around from the last
theme to the first, and the page follows the theme, so the selected
preview is always on show.

The choice is one line in `ENVARC:Sys/monitor.prefs`:

```
theme=os4
```

The name after `theme=` is the theme's prefs name. Case does not matter,
spaces, tabs and a final CR are ignored, and only the first line is read.
A theme can also be known by older names, its **aliases**, so a prefs file
written before a theme was renamed still works. The monitor itself always
writes the prefs name. A line you write yourself takes effect at the next
boot. An unknown name means the default theme, and that is no error.

Themes have no stable number. A theme's id is its place in the list, and
adding a theme can move the others. Only the prefs name is ever stored;
never store an id.

Programs need nothing to be themed. Windows, gadtools and BOOPSI gadgets,
menus, requesters and `sysiclass` images follow the theme, and their sizes
and positions are the same in every theme. There is no call for a program
to read or set the theme.

## Adding a theme

The engine ships with four themes. The worked example here uses a fifth,
**Midnight**, which lives in `tests/fixtures/themes/midnight` and is one
of three example themes that the test build adds to the shipped four.
Midnight is Elementary with dark bars and a picture of its own.

1. Copy the folder into the theme root:

   ```
   cp -r tests/fixtures/themes/midnight themes/midnight
   ```

   The folder name is the theme's name inside the build. It must be lower
   case letters, digits and `_`, and start with a letter. It may not be a
   C++ keyword (`new`, `class`, `default` and the like), as the name goes
   into the generated headers, nor `skins`, `overrides`, `u8`, `u16` or
   `u32`, which those headers use. The folder holds `theme.json` and
   `bar_active.png`.

2. Open `themes/midnight/theme.json`. Its keys:

   ```json
   {
     "name": "Midnight",
     "prefs": "midnight",
     "aliases": ["midnite"],
     "order": 50,
     "base": "elementary",
     "follow": "shift",
     "colors": {
       "kScreenBar0": "#1C2030",
       "kActiveBar0": "#33406B",
       "kFrameDark": "#D5DBE8",
       "kTitleActive": "#F0F4FF"
     },
     "elements": {
       "bar_active": {"image": "bar_active.png"}
     }
   }
   ```

   The real file has all 4 screen bar, 8 active bar and 6 inactive bar
   colours, both frame edges and both title inks; the four lines above are
   a sample of it.

   - `name` is the text under the preview, and `prefs` and `aliases` are
     what `monitor.prefs` may say. `midnite` is read too, but the monitor
     writes `midnight`.
   - `order` places Midnight after Elementary (order 40) and before Dusk
     (order 60).
   - `base` makes Midnight inherit from Elementary: its skin, the colours
     it does not set (menu, close button, knob, track) and Elementary's
     monitor colours. So the file has no `skin` and no `monitor`.
   - `follow` says how the colours follow the Palette preferences. `shift`
     is also what the Elementary skin uses when `follow` is left out.
     `follow` is not inherited from the base.
   - `colors` sets the colours Midnight changes. The names are the 32
     theme pens, listed under [Colours](#colours).
   - `elements` replaces one of the skin's pictures. `bar_active.png` is
     1 pixel wide and 3 pixels high, like Elementary's own. Its three
     pixels have the roles 6, 7 and 8, which are `kActiveBar5` to
     `kActiveBar7`, so the title bar's face uses the three darkest steps
     of the bar. Elementary's own picture uses 1, 2 and 3, the lightest.

3. Check it:

   ```
   make theme-check
   ```

   This validates every theme and runs the generator's own test. Make
   echoes the two commands and the test prints its summary
   (`Ran N tests ... OK`), so a run that is well still shows a few lines.
   A theme with `follow` `fixed` whose title ink is close to its bar in
   brightness prints a `warning:` line as well, which does not stop the
   run. A mistake stops with one line, for example `mktheme: themes/midnight/theme.json: needs a skin or a base` when
   the `base` line is gone.
   The [error list](#limits-and-errors) is below.

4. Build and run:

   ```
   make
   make run
   ```

   Press `F12`, open **Settings**, and pick **Midnight**. With five themes
   the previews have two pages, and Midnight is the first on page 2.

![The Settings tab with the Midnight theme picked](images/theme-midnight-settings.png)

*Midnight picked on page 2 of the Settings tab. The previews of the other
themes keep their own colours.*

![The system monitor in the Midnight theme](images/theme-midnight-monitor.png)

*The system monitor in the Midnight theme: Elementary shapes, dark bars.*

To build a theme with the example themes of the test tree without copying
them, give their folder to make: `make EXTRA_THEMES=tests/fixtures/themes`.
Do not do both, as the same theme name twice is an error. The folders are
part of what the build depends on: make keeps them in `theme_roots.txt` in
the build folder, so a build that names other folders than the last one in
the same folder makes the headers again, and a plain `make` after
`make EXTRA_THEMES=...` returns to the shipped four themes.

The shortest theme is a few lines. This one is the shipped Workbench 3.1:

```json
{
  "name": "Workbench 3.1",
  "prefs": "workbench31",
  "order": 20,
  "skin": "classic",
  "base": "hombre",
  "follow": "pens",
  "monitor": {"warning": "#9A3330"}
}
```

## theme.json reference

Every key of a `theme.json`:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | required | The name shown under the preview. 1 to 16 characters, printable ASCII or Latin-1. |
| `prefs` | string | the folder name | The name after `theme=` in `monitor.prefs`. 1 to 24 characters from `a-z`, `0-9`, `_` and `-`, starting with a letter or digit. |
| `aliases` | list of strings | `[]` | More names read from `monitor.prefs`, under the same rules as `prefs`. |
| `enum` | string | the folder name with a capital first letter | The C++ name `chrome::Theme::<enum>`. A C++ identifier that is not a keyword, unique without regard to case. |
| `order` | integer | 1000 | Place in the list, 0 to 9999. |
| `default` | boolean | `false` | Marks the default theme. Exactly one theme has it. |
| `skin` | string | the base's skin | One of the folders of `skins/`. Needed when there is no `base`. |
| `base` | string | none | The folder name of another theme to inherit from. |
| `follow` | string | the skin's first mode | `pens`, `shift` or `fixed`, as the skin allows. |
| `colors` | object | `{}` | Pen name to `"#rrggbb"`. |
| `monitor` | object | `{}` | Monitor colour name to `"#rrggbb"`. |
| `elements` | object | `{}` | Pictures to replace. Each entry takes `image` (required), `slice`, `min` and `small`. |

Any other key is an error. So is a repeated key, a file that is not UTF-8
or an object, and a folder in a theme root that has no `theme.json`.

### Follow modes

A screen can carry its own DrawInfo pen colours from the Palette
preferences. `follow` says what the theme does about them.

| Mode | Behaviour |
|---|---|
| `pens` | The theme's colours are computed from the screen's pens. The theme gives the 24 window pens only; its close button colours are used and the rest is derived. Without pens to follow, the screen bar and menu use the 3.1 defaults and the rest is the theme's. |
| `shift` | The theme gives all 32 colours. On a screen that follows the preferences they are shifted and tinted by how far the pens are from the 3.1 defaults, and corrected where text would become unreadable. Otherwise the colours are used as they are. |
| `fixed` | The theme gives all 32 colours and they are always used as they are. The preferences are ignored, on screens and in the monitor, and the legibility corrections are skipped. |

A skin lists the modes it allows; the first is the default. Asking for
another is an error. The generator prints a warning, not an error, when a
`fixed` theme has a title ink whose brightness is within 96 (of 255) of
the average of its bar, because `fixed` has no safeguard for it.

### Base

`base` names a theme folder. The theme inherits:

- the **colours** of the base, then its own `colors` replace them. With
  `follow` `pens`, the inherited screen bar and menu colours are dropped,
  since that mode computes them.
- the **monitor colours** of the base that the theme's skin uses.
- the **picture overrides** of the base, when both themes have the same
  skin.
- the **skin**, if the theme names none.

Not inherited: `name`, `prefs`, `aliases`, `enum`, `order`, `default` and
`follow`. A base may have a base. A chain that returns to its start is an
error (`base cycle a -> b -> a`). In the shipped set Workbench 3.1 takes
the colours of Hombre but uses the Classic skin.

### Order and the default theme

Exactly one theme has `"default": true`. It always has id 0, whatever its
`order`, so a zero-initialised theme is the default. The others follow in
order of `order`, then folder name. The shipped orders are Hombre 10,
Workbench 3.1 20, OS4 30 and Elementary 40. A theme with no `order` has
1000. The default theme is the one used when `monitor.prefs` is missing or
names nothing known.

### Limits and errors

- At most 200 themes. An id is 8 bits, and 255 means "the theme in force".
- The shown name has room for 16 characters. The prefs name is 24 at most
  in `theme.json`; the line `theme=<name>` is read up to 31 characters,
  which leaves room for 25.
- A prefs name or alias belongs to one theme only, compared without regard
  to case. An `enum` name too: `Dusk` and `DUSK` clash, as the generator
  checks the names without regard to case.
- A theme or skin folder, an `enum` and a picture name may not be a C++
  keyword. A theme or skin folder may not be `skins`, `overrides`, `u8`,
  `u16` or `u32`, a skin folder not `theme` either, and a picture name not
  `skins`, `overrides`, `u8`, `u16`, `u32` or `NineSlice`: the generated
  headers use those names. A picture name may not be the name of another
  picture's pixel array (`kDotPixels` for `dot`).

The generator stops at the first mistake, prints
`mktheme: <file>: <what is wrong>`, exits with status 1 and writes no
header. Some messages:

| Message | Cause |
|---|---|
| `unknown keys [...]` | A key the format does not have. |
| `name needs a string of 1 to 16 characters` | Empty or too long. |
| `theme folder name must match ^[a-z][a-z0-9_]*$` | The folder's name. |
| `theme folder name 'X' is a C++ keyword` | Also for `enum` and picture names. |
| `theme folder name 'X' is a name the generated headers use` | `skins` and the like. |
| `enum X is used by theme Y too, as Z; names that differ only by case clash` | Two enum names alike but for case. |
| `prefs 'X' does not match ^[a-z0-9][a-z0-9_-]{0,23}$` | Also for `alias`. |
| `prefs name 'X' is used by theme Y too` | A clash between themes. |
| `exactly one theme needs default true, found N (...)` | None or several. |
| `needs a skin or a base` | No `skin` and no `base`. |
| `skin 'X' is not one of [...]` | No such skin folder. |
| `follow 'X' is not one of [...] of skin Y` | The skin does not allow it. |
| `base 'X' is not a theme` | The base folder is not there. |
| `colors: unknown colour X` | Not one of the 32 pen names. |
| `colors.X needs #rrggbb` | Not a colour. |
| `colors.X has no effect with follow pens` | A screen bar or menu colour in a `pens` theme. |
| `colors lacks [...]` | Colours missing after the base is merged. |
| `monitor.X is not a monitor colour of skin Y (...)` | A key the skin does not use. |
| `monitor lacks [...]` | A monitor colour of the skin is missing. |
| `element X is not one of skin Y` | A picture the skin does not have. |
| `X is WxH, skin Y has WxH` | A picture of the wrong size. |
| `needs colour type 3, bit depth 8, not interlaced` | The PNG's format. |
| `X uses palette index N, above 28` | A pixel role that does not exist. |
| `X uses palette index N, outside 1 to 24, the chrome pens a strip may use` | A title bar or tab picture with a pixel that is not a theme pen. |
| `N themes, at most 200 fit an id` | Too many themes. |

## Skins

A **theme** is what the user picks. A **skin** is the set of shapes a
painter draws, and it is code. A theme names its skin and brings colours,
a follow mode and picture overrides. There are four skins, and each is a
folder under `skins/` with a `skin.json` that tells what a theme of it may
and must give:

| Skin | Draws | Follow modes (first is default) | Monitor colours |
|---|---|---|---|
| Classic | The AmigaOS 3.1 look: flat bevels in the screen's DrawInfo pens. No pictures. | `pens` | `warning` |
| Hombre | Gradient title bars and rounded window corners. | `pens`, `shift`, `fixed` | none |
| OS4 | Striped title bars, raised faces with a bevel, rounded tabs, smoothed text in the monitor, and a backdrop. | `shift`, `fixed` | `backdrop`, `shadow` |
| Elementary | Rounded cards, round gadgets and a blue accent, smoothed text and a backdrop in the monitor. | `shift`, `fixed` | `backdrop`, `track`, `selection`, `knob`, `frame`, `pale`, `light` |

A theme of a skin must give every monitor colour of the skin, directly or
through its base, and may give no other. `warning` is the ink of warnings,
`backdrop` the colour around the monitor's window and `shadow` the colour
of its shadows. `track`, `selection`, `knob`, `frame`, `pale` and `light`
tint the Elementary monitor's scroll tracks, selection, knobs, frames and
two pale surfaces. The Classic and Hombre monitors paint no backdrop; their
windows stand on the colour of the background pen.

A screen of fewer than five bitplanes uses the Classic skin in every theme.

### Pictures of each skin

A picture is a small indexed PNG, drawn as a nine-slice picture. The sizes
below are in pixels, width by height. A theme can replace any of them with
a picture of the same size.

**Hombre** (14 pictures, in `skins/hombre`)

| Picture | Size | What it is |
|---|---|---|
| `bar_active` | 1x8 | Title bar, active: one pixel per step of the active bar |
| `bar_inactive` | 1x6 | Title bar, inactive |
| `button_body` | 1x3 | Button face |
| `button_body_pressed` | 1x4 | Button face, pressed |
| `close_glyph` | 7x5 | Glyph on the close button |
| `depth_normal`, `depth_pressed` | 7x7 | Depth button |
| `zoom_normal`, `zoom_pressed` | 7x7 | Zoom button |
| `size_gadget` | 7x7 | Size gadget |
| `grip_horizontal` | 1x5 | Grip on a horizontal knob |
| `grip_vertical` | 5x1 | Grip on a vertical knob |
| `tab_active` | 1x4 | Current tab |
| `tab_inactive` | 1x3 | Other tab |

**Elementary** (8 pictures)

| Picture | Size | What it is |
|---|---|---|
| `bar_active` | 1x3 | Title bar, active |
| `bar_inactive` | 1x1 | Title bar, inactive |
| `field` | 3x3 | Frame of a field |
| `circle11` | 11x11 | Round gadget |
| `xmark` | 5x5 | Cross on the close button |
| `depth_button`, `zoom_button` | 7x7 | Depth and zoom buttons |
| `size_gadget` | 7x7 | Size gadget |

**OS4** (31 pictures)

| Picture | Size | What it is |
|---|---|---|
| `bar_active` | 1x9 | Title bar, active |
| `bar_inactive` | 1x7 | Title bar, inactive |
| `bar_active_short`, `bar_inactive_short` | 1x1 | The bars below their smallest size |
| `face_normal`, `face_pressed`, `face_selected` | 5x7 | Raised face of a gadget, three states |
| `face_normal_plain`, `face_pressed_plain`, `face_selected_plain` | 5x5 | The same without a paper pen |
| `field`, `field_plain` | 5x5 | Field frame, with and without paper |
| `sunken`, `sunken_plain` | 3x3 | Sunken box |
| `knob_x`, `knob_x_held` | 3x5 | Knob of a horizontal prop gadget, normal and held |
| `knob_y`, `knob_y_held` | 5x3 | Knob of a vertical prop gadget |
| `knob_bevel` | 5x5 | Bevel of a knob |
| `knob_grip_x` | 5x3 | Grip of a horizontal knob |
| `knob_grip_y` | 3x5 | Grip of a vertical knob |
| `sheet_normal`, `sheet_pressed` | 4x4 | Sheets of the depth and zoom buttons |
| `sheet_normal_small`, `sheet_pressed_small` | 4x4 | The sheets below their smallest size |
| `depth_normal`, `depth_pressed` | 7x7 | Depth button |
| `zoom_normal`, `zoom_pressed` | 7x7 | Zoom button |
| `size_gadget` | 7x7 | Size gadget |
| `tab_strip` | 1x3 | Strip under a row of tabs |

The picture files are in `skins/<skin>/`, and their sizes, slices and
smallest sizes are in that skin's `skin.json`.

### What a theme can and cannot change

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
- gadget sizes, borders, fonts and other metrics, as programs rely on them
  being equal in every theme;
- the rule by which colours follow the preferences;
- the layout of the monitor, or a backdrop in a Classic or Hombre theme.

Those need a new skin, which is code. See [Adding a skin](#adding-a-skin).

## Colours

Skins draw in pen numbers, never in colours. On a screen of 8 bitplanes
the theme's 32 pens are the pens 220 to 251, and `colors` in `theme.json`
names them:

| Pens | Names | Use |
|---|---|---|
| 220 to 223 | `kScreenBar0` to `kScreenBar3` | Screen title bar, light to dark |
| 224 to 227 | `kMenuPaperPen`, `kMenuLabelPen`, `kMenuLitPen`, `kMenuGhostPen` | Menu paper, label, selected label, ghosted label |
| 228 to 235 | `kActiveBar0` to `kActiveBar7` | Active title bar |
| 236 to 241 | `kInactiveBar0` to `kInactiveBar5` | Inactive title bar |
| 242 to 251 | `kFrameDark`, `kFrameLight`, `kCloseFill`, `kCloseRing`, `kKnob0`, `kKnob1`, `kKnob2`, `kTrack`, `kTitleActive`, `kTitleInactive` | Frame edges, close button, knob, track, titles |

The names are read from `common/libs/chrome_palette.hpp`, so a pen added
there is a colour a theme can set. Screens of 5 to 7 bitplanes have no room
for these numbers. `physical_pen` places each one on such a screen; five
planes have 12 pens that the others share.

`common/libs/chrome_palette.cpp` turns a theme's colours into the colours of
a screen by its follow mode, as the [reference](#follow-modes) tells:

| Theme | On a screen that follows the preferences |
|---|---|
| Hombre, Workbench 3.1 (`pens`) | The title bar, knob and menu colours are computed from the DrawInfo pens. |
| OS4, Elementary (`shift`) | The theme's colours are shifted and tinted by how far the preferences differ from the defaults. |

So changing a title bar colour in `themes/hombre/theme.json` does not
change the Workbench screen: there it comes from the pens. A screen with
its own colours keeps them.

Where a chosen colour would make text unreadable, the engine picks a
contrasting one. This applies to `pens` and `shift` themes, by the rules of
the theme's skin, and not to `fixed` themes.

`themes/defaults.json` holds the AmigaOS 3.1 defaults: the 12 DrawInfo pen
colours (`DetailPen` to `BarTrimPen`) and the 4 menu colours. It is not a
theme. Every colour rule measures the preferences against these colours, and the
screen bar and menu of a screen with nothing to follow take them.

## Pictures

Shapes that are easier to draw than to program are small indexed PNGs,
drawn as nine-slice pictures: the corners keep their size and the middle
stretches (`common/libs/nine_slice.hpp`). A picture has a `slice` (the
left, top, right and bottom borders that do not stretch), a `min` (the
smallest width and height it suits) and a `small` (what to draw below
that size: another picture's name, or `outline:<pen name>`).

A pixel's palette index is a **role**, not a colour:

| Index | Meaning |
|---|---|
| 0 | Leave the pixel as it is |
| 1 to 24 | Theme pen 228 to 251 (`kActiveBar0` to `kTitleInactive`) |
| 25 to 28 | A pen the code passes in, such as a field's paper |

The PNG's own palette only makes the file viewable. This is why one
picture works with any colours.

### Replacing a picture

Name the picture under `elements` in `theme.json`. The name must be one of
the skin's pictures. Each entry takes:

| Key | Default | Meaning |
|---|---|---|
| `image` | required | A PNG in the theme's folder, a plain file name ending in `.png`. |
| `slice` | the skin's | Four whole numbers from 0 to 255. They must leave a middle. |
| `min` | the skin's | Width and height, 1 to 65535. |
| `small` | the skin's | Another picture of the skin, or `outline:` and the name of a theme pen from `kActiveBar0` to `kTitleInactive`. |

The rules for the file:

- It is the **same size** as the skin's picture, width and height. A
  different size is an error.
- It is **indexed**, 8 bits per pixel, **not interlaced**. Some editors
  save in another format, or drop unused palette entries on export, which
  renumbers every pixel. To check, compare `build/chrome_themes.hpp`
  before and after: it lists each picture as role numbers.
- No pixel has a role above 28.
- A picture that painters read as a strip of pens has no pixel with role 0
  or above 24. The skin marks such a picture with `"strip": true` in its
  `skin.json`, and a theme cannot set it. In the shipped skins these are
  the title bars of every skin, the Hombre tabs and the OS4 short bars.

A picture of the skin whose `small` chain reaches a replaced picture gets a
table of its own in the theme, which shares the skin's pixels. All other
pictures are the skin's own. A picture that two themes have alike, as when a
theme inherits the overrides of its base, is written once and both point at
it.

## Build and checks

`tools/mktheme.py` compiles the skin folders, `themes/defaults.json`, and
the theme folders of every theme root into four headers in `build/`. They
are part of the kernel, so no theme file is read at run time and the theme
works before any disk is mounted.

| Header | Holds |
|---|---|
| `theme_list.hpp` | The `Theme` enum, `kThemeCount`, `kDefaultTheme`, and the skin, the follow mode and the picture set number of each theme. |
| `theme_names.hpp` | The shown names, prefs names, the prefs lines and the aliases. It checks the 16 and 25 character limits at compile time. |
| `theme_colours.hpp` | The 3.1 defaults, one table of 32 colours and one set of monitor colours per theme. A colour that `pens` computes is 0. |
| `chrome_themes.hpp` | The nine-slice tables of the skins, the overrides of each theme and the pictures of every theme. |

The tables are `inline constexpr`, so every unit that includes a header sees
one copy and a pointer to a picture is the same everywhere.

The headers are rewritten only when their text changes. `make` runs the
generator when a theme or skin file or folder, `tools/mktheme.py`, or
`chrome_palette.hpp` changes, or when the list of theme roots changes, which
is how an added or removed theme shows.
Adding a theme changes `theme_list.hpp`, so the code that includes
`chrome_theme.hpp` is built again once. A colour edit changes only
`theme_colours.hpp`.

`mktheme.py` takes these options:

| Option | Meaning |
|---|---|
| `--themes <folder>` | A folder of theme folders. Repeat it for more; the default is `themes`. |
| `--skins <folder>` | The skins, default `skins`. |
| `--defaults <file>` | The 3.1 defaults, default `themes/defaults.json`. |
| `--pens <header>` | The header that names the pens, default `common/libs/chrome_palette.hpp`. |
| `--out`, `--colours`, `--list`, `--names` | Where each header is written. |
| `--check` | Validate everything and write nothing. |

### make theme-check

`make theme-check` runs `mktheme.py --check` over the theme roots and then
`tests/mktheme_test.py`, which tests the generator on shipped and invalid
themes. `make test` runs it first.

### make check-theme-extra

`make check-theme-extra` is the proof that a theme is only a folder. It
builds into `build/theme-extra` with the three example themes of
`tests/fixtures/themes` next to the shipped four (seven themes, two
pages): Midnight, which is Elementary with its own picture and an alias;
Dusk, a Hombre skin theme that shifts; and Slate, an OS4 theme that stays
fixed. It runs `theme-check`, builds the host tests that hold theme facts (the
theme, picture, preview and Intuition tests), the fixture test that names
the three themes and the kernel image, and runs the tests. Nothing outside
`tests/fixtures` and the make target is made for the three themes.

The tests may name the shipped four, because they hold shipped values.
Taking a shipped theme away therefore needs test edits. Adding one never
does.

## How it works

### Theme and skin

`common/libs/chrome_theme.hpp` maps a theme to its skin and follow mode
through the generated `kThemeInfo`:

```cpp
constexpr Skin skin_of(Theme t, u32 depth) {
    return depth < 5 ? Skin::Classic : theme_skin(t);
}
```

The core code names no theme but `kDefaultTheme`. The Classic skin is the
AmigaOS 3.1 look, drawn in the screen's DrawInfo pens, and is what every
screen below 5 bitplanes draws.

### Pictures through Look

A painter reads its pictures through a `Look`, which holds the screen's
depth and the theme whose pictures to draw:

```cpp
struct Look {
    u32 depth;
    u8 theme = kCurrentTheme;
    constexpr u8 operator()(u8 chrome_pen) const { return physical_pen(chrome_pen, depth); }
};
const ThemePictures& pictures(const Look&);
```

`kCurrentTheme` stands for the theme in force at the moment of drawing,
and `pictures` picks the set of that theme from `kThemePictures`, which is
indexed by theme id. Every theme has the pictures of all skins: those of
its own skin with its overrides in place, and the skins' own for the rest,
so a painter always finds a valid one. `WindowChrome` and `PropChrome` carry
a `theme` too. The monitor passes the theme of a preview, which is how a
preview draws its own theme while another is in force.

### Changing theme at run time

1. The monitor hands the pick to the kernel.
2. `Intuition::set_theme` queues the change, as the caller may have
   interrupted a program in the middle of drawing.
3. At a safe point Intuition writes the new colours to its screens. On
   screens whose skin changes, or whose pictures change, it redraws the
   screen bar, window frames and gadgets. Every theme has a **picture set
   number** in `kThemeInfo`: themes of one skin that draw the same pictures
   have the same number, and `chrome_differs(from, to, depth)` compares the
   skin and the number. Elementary to Midnight redraws; Hombre to a Hombre
   theme with no pictures of its own only recolours.
4. The theme is written to `ENV:` and `ENVARC:` as its prefs line.

At boot the kernel reads the file from the boot volume itself, before any
68k code runs.

### The monitor

The monitor draws itself in the theme with the painter of its skin
(`common/monitor_paint.hpp`, `common/monitor_theme.hpp`). The previews on
the Settings tab are drawn by the same painters at small size, each with
the colours and pictures of its own theme.

Each page holds four previews. A preview has 16 pens of its own from pen
156 up, `156 + 16 * slot` for the slot on the page, which ends at pen 219,
just below the screen bar's pen 220. They take their colours from the
theme's table, so a preview does not show in the colours of the theme in
force. The pens change when the page does, and that does not depend on how
many themes there are. The pens of the monitor itself (the backdrop and the
ramps of smoothed text) stop below pen 156: a ramp that does not fit is
left out, and the text that wanted it takes the nearest colour of the
palette.

The monitor of a skin with a backdrop (OS4, Elementary) paints it from
the theme's `monitor.backdrop`, tinted by the preferences unless the theme
is `fixed`. Other skins use the screen's background.

## Drawing in the theme

For developers. Ask for the skin of the screen's depth, and handle
Classic:

```cpp
const chrome::Skin skin = chrome::skin_for_depth(depth);
const chrome::Look look{depth};

if (skin == chrome::Skin::Classic) {
    // Bevels in the screen's DrawInfo pens.
} else if (skin == chrome::Skin::OS4) {
    chrome::os4_face(surface, look, box, chrome::Os4State::Normal);
} else if (skin == chrome::Skin::Elementary) {
    chrome::el_face(surface, look, box, chrome::ElState::Normal, {});
} else {
    surface.fill(surface.ctx, box, look(chrome::kKnob1));
}
```

To draw a picture of the skin, take it from `pictures(look)`:

```cpp
const chrome::NineSlice& face = chrome::pictures(look).os4.face_normal;
chrome::paint_nine_slice(surface, face, box, look, paper_pen);
```

- Pass every theme pen through `look(...)`, so the shape survives screens
  of fewer than 8 bitplanes.
- Build a `Look{depth, theme}` when you draw a theme other than the one in
  force, as the monitor's previews do. Never read a picture by a fixed name:
  a theme can override it.
- The pictures are generated from `skin.json`, so naming one the skin does
  not have fails to compile.
- Shared shapes are in `common/libs/chrome_skins.hpp` and
  `common/libs/chrome_paint.hpp`.
- Keep the size of a gadget the same in all skins.

## Adding a skin

A new theme is data. A new **look**, with shapes the existing skins cannot
draw, is a new skin and needs code.

1. Add `skins/<name>/skin.json` with the skin's `enum`, the `follow` modes
   it allows, the `monitor` colours it uses and its `elements`, each with
   `image`, `slice`, `min` and `small` (and `strip` for a picture that the
   painters read as a strip of chrome pens), and the PNGs next to it. A skin with
   no pictures, as Classic, has `"elements": {}`. The folder name follows
   the rule for theme folders. A skin gets a member in `ThemePictures` of
   its folder name, and a `<Name>Pictures` struct from its elements.
2. Add the value to `enum class Skin` in `common/libs/chrome_theme.hpp`,
   with its answers in `has_rounded_corners`, `has_shadow`, `has_backdrop`,
   `smooths_text` and the corner insets.
3. Write the painters. These files tell the skins apart, and are the ones
   to search for `Skin::Elementary` to find every place:

| File | What it holds |
|---|---|
| `common/libs/chrome_theme.hpp` | The `Skin` enum and what each skin has. |
| `common/libs/chrome_palette.cpp` | The colour rule of the skin, in `rules_of_skin` and the monitor palette. A skin with no rule of its own gets Hombre's. |
| `common/libs/chrome.cpp`, `chrome.hpp` | Gadget and frame painting. |
| `common/libs/chrome_paint.cpp` | The window frame, title bar and knobs. |
| `common/libs/chrome_skins.cpp` | The shared shapes of OS4 and Elementary. |
| `common/libs/gadtools.cpp`, `clicktab.cpp`, `sysimage.cpp` | Gadtools gadgets, tabs and system images. |
| `common/libs/intuition.cpp` | Windows and their gadgets. |
| `common/libs/workbench.hpp` | The Workbench drawing. |
| `common/bitmap_surface.hpp` | The monitor's pens: the extended pens and the ramps of smoothed text. |
| `common/monitor_paint.hpp` | The painter of the monitor and its previews, and the tab inks. |

Then give one or more themes the new skin in their `theme.json`.
