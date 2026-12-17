# Build and checks

`tools/mktheme.py` compiles the skin folders, `themes/defaults.json`, and
the theme folders of every theme root into five headers in `build/`. They
are part of the kernel, so no theme file is read at run time and the theme
works before any disk is mounted.

![Skin folders, their toolbar icons, theme folders, the 3.1 defaults and the pen names going through mktheme.py into five headers that are built into the kernel](images/theme-build.svg)

- `theme_list.hpp`: the `Theme` enum, `kThemeCount`, `kDefaultTheme`, and
  the skin, the follow mode and the picture set number of each theme.
- `theme_names.hpp`: the shown names, prefs names, the prefs lines and the
  aliases. It checks the 16 and 25 character limits at compile time.
- `theme_colours.hpp`: the 3.1 defaults, one table of 32 colours and one
  set of monitor colours per theme. A colour that `pens` computes is 0.
- `chrome_themes.hpp`: the nine-slice tables of the skins, the overrides
  of each theme and the pictures of every theme.
- `toolbar_icons.hpp`: the six [toolbar icons](Theme-Engine-Skins#toolbar-icons)
  of each skin that has a `toolbar` folder, 16 by 16 pixels each.

The tables are `inline constexpr`, so every unit that includes a header sees
one copy and a pointer to a picture is the same everywhere.

![Midnight's three-pixel bar_active.png as a pixel array and a NineSlice in the generated header, and Midnight's picture set pointing at it in place of Elementary's](images/theme-generated.svg)

The headers are rewritten only when their text changes. `make` runs the
generator when a theme or skin file or folder, `tools/mktheme.py`, or
`chrome_palette.hpp` changes, or when the list of theme roots changes, which
is how an added or removed theme shows.
Adding a theme changes `theme_list.hpp`, so the code that includes
`chrome_theme.hpp` is built again once. A colour edit changes only
`theme_colours.hpp`.

`mktheme.py` takes these options:

- `--themes <folder>`: a folder of theme folders. Repeat it for more; the
  default is `themes`.
- `--skins <folder>`: the skins, default `skins`.
- `--defaults <file>`: the 3.1 defaults, default `themes/defaults.json`.
- `--pens <header>`: the header that names the pens, default
  `common/libs/chrome_palette.hpp`.
- `--out`, `--colours`, `--list`, `--names`, `--toolbar`: where each header
  is written.
- `--check`: validate everything and write nothing.

## make theme-check

`make theme-check` runs `mktheme.py --check` over the theme roots and then
`tests/mktheme_test.py`, which tests the generator on shipped and invalid
themes. `make test` runs it before the tests.

## make check-theme-extra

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

Next: [how the engine works](Theme-Engine-Internals).
