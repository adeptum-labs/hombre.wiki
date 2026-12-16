# Theme engine

One theme decides how the whole system looks: window frames, title bars,
the screen bar, menus, requesters, gadgets and the system monitor. A theme
is pure data. It is a folder with a `theme.json` and, if you want, a few
small PNG pictures. Drop the folder into `themes/`, run `make`, and the
theme is in the system. No C++, no Python and no test changes.

![The top of the system monitor in the OS4 theme above and in the Elementary theme below](images/theme-monitor-themes.png)

*The same system monitor in OS4 and in Elementary: the title bar, the
tabs, the frames, the buttons and the scroller all follow the theme.*

The details are on pages of their own:

- [theme.json reference](Theme-Engine-Reference): every key, the follow
  modes, bases and limits.
- [Skins](Theme-Engine-Skins): the four skins, their pictures, and what a
  theme can and cannot change.
- [Colours and pictures](Theme-Engine-Pictures): the theme pens, and how
  to replace a picture.
- [Build and checks](Theme-Engine-Build): the generator and the make
  targets.
- [How it works](Theme-Engine-Internals): the engine inside, drawing in
  the theme, and adding a skin.

## Using the themes

Open the [system monitor](System-Monitor-Settings#themes) with `F12`, go to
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

`T` and `Shift`+`T` step to the next and the previous theme, and the
arrow keys do the same on the Settings tab. They wrap around from the last
theme to the first, and the page follows the theme, so the selected
preview is always on show.

The choice is saved as the entry `monitor.theme` in `HOMBRE.CFG` on the
boot volume
([where the choices are kept](System-Monitor-Settings#where-the-choices-are-kept)).
Its value is the theme's prefs name, such as `os4`. A theme can also be
known by older names, its **aliases**, so a choice saved before a theme was
renamed still works. The monitor itself always saves the prefs name. An
unknown name means the default theme, and that is no error.

`HOMBRE.CFG` is a checksummed file, not one to edit by hand. An older
`ENVARC:Sys/monitor.prefs`, one line `theme=os4`, is still read while
`HOMBRE.CFG` has no theme entry. Case does not matter there, spaces, tabs
and a final CR are ignored, and only the first line is read.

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
     what `monitor.theme` may say. `midnite` is read too, but the monitor
     saves `midnight`.
   - `order` places Midnight after Elementary (order 40) and before Dusk
     (order 60).
   - `base` makes Midnight inherit from Elementary: its skin, the colours
     it does not set (menu, close button, knob, track) and Elementary's
     monitor colours. So the file has no `skin` and no `monitor`.
   - `follow` says how the colours follow the Palette preferences. `shift`
     is also what the Elementary skin uses when `follow` is left out.
     `follow` is not inherited from the base.
   - `colors` sets the colours Midnight changes. The names are the 32
     theme pens, listed under [Colours](Theme-Engine-Pictures#colours).
   - `elements` replaces one of the skin's pictures. `bar_active.png` is
     1 pixel wide and 3 pixels high, like Elementary's own. Its three
     pixels have the roles 6, 7 and 8, which are `kActiveBar5` to
     `kActiveBar7`, so the title bar's face uses the three darkest steps
     of the bar. Elementary's own picture uses 1, 2 and 3, the lightest.

   ![Midnight's theme.json beside the shown name, the prefs line, the place in the list, what it takes from Elementary, and a Midnight window](images/theme-midnight-json.svg)

3. Check it:

   ```
   make theme-check
   ```

   This validates every theme and runs the generator's own test. A theme
   with `follow` `fixed` whose title ink is close to its bar in brightness
   prints a `warning:` line as well, which does not stop the run. A
   mistake stops with one line, for example
   `mktheme: themes/midnight/theme.json: needs a skin or a base` when the
   `base` line is gone. See
   [limits and errors](Theme-Engine-Reference#limits-and-errors).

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
Do not do both, as the same theme name twice is an error.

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
