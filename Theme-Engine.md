# Theme engine

One theme decides how the whole system looks: window frames, title bars,
the screen bar, menus, requesters, gadgets and the system monitor. A theme
is pure data. It is a folder with a `theme.json` and, if you want, a few
small PNG pictures. Drop the folder into `themes/`, run `make`, and the
theme is in the system. No C++, no Python and no test changes.

## Using the themes

Open the [system monitor](System-Monitor#themes) with `F12`, go to
**Settings** and click a preview, or press `T` and `Shift`+`T`. Four
themes ship: Hombre (the default), Workbench 3.1, OS4 and Elementary. With
more than four, the previews are in pages of four, with `<` and `>`
buttons.

![The Settings tab with the first page of previews](images/theme-settings-page1.png)

The choice is one line in `ENVARC:Sys/monitor.prefs`:

```
theme=os4
```

The name after `theme=` is the theme's **prefs name**: `hombre`,
`workbench31`, `os4` or `elementary`. Case does not matter, and only the
first line is read. A line you write yourself takes effect at the next
boot. An unknown name means the default theme.

Programs need nothing to be themed. Windows, gadtools and BOOPSI gadgets,
menus, requesters and `sysiclass` images follow the theme, and their sizes
and positions are the same in every theme.

## Adding a theme

The worked example is **Midnight**, one of three example themes in
`tests/fixtures/themes`. Midnight is Elementary with dark bars and a
picture of its own.

1. Copy the folder into the theme root:

   ```
   cp -r tests/fixtures/themes/midnight themes/midnight
   ```

   The folder name is the theme's name inside the build: lower case
   letters, digits and `_`, starting with a letter, and not a C++ keyword.

2. Look at `themes/midnight/theme.json`. In short:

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

   `base` makes Midnight inherit Elementary's skin and the colours it
   does not set, and `elements` replaces one of the skin's pictures. The
   [reference](#themejson-reference) explains every key.

3. Check it, then build and run:

   ```
   make theme-check
   make
   make run
   ```

   A mistake stops `theme-check` with one line, such as
   `mktheme: themes/midnight/theme.json: needs a skin or a base`.

4. Press `F12`, open **Settings**, and pick **Midnight** on page 2.

![The system monitor in the Midnight theme](images/theme-midnight-monitor.png)

To build with the example themes without copying them, run
`make EXTRA_THEMES=tests/fixtures/themes`. Do not do both: the same theme
name twice is an error.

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

| Key | Default | Meaning |
|---|---|---|
| `name` | required | The name shown under the preview, 1 to 16 characters. |
| `prefs` | the folder name | The name after `theme=` in `monitor.prefs`, up to 24 characters from `a-z`, `0-9`, `_` and `-`. |
| `aliases` | none | More names read from `monitor.prefs`, so a renamed theme is still found. |
| `enum` | the folder name, capitalised | The C++ name, `chrome::Theme::<enum>`. |
| `order` | 1000 | Place in the list, 0 to 9999. |
| `default` | `false` | Marks the default theme. Exactly one theme has it. |
| `skin` | the base's skin | One of the folders of `skins/`. Needed when there is no `base`. |
| `base` | none | The folder name of another theme to inherit from. |
| `follow` | the skin's first mode | `pens`, `shift` or `fixed`, as the skin allows. |
| `colors` | none | Pen name to `"#rrggbb"`. |
| `monitor` | none | Monitor colour name to `"#rrggbb"`. |
| `elements` | none | Pictures to replace. |

Any other key is an error. The generator stops at the first mistake,
prints `mktheme: <file>: <what is wrong>` and writes nothing. At most 200
themes fit, and a prefs name, alias or `enum` belongs to one theme only.

### Follow modes

A screen can carry its own pen colours from the Palette preferences.
`follow` says what the theme does about them.

- `pens`: the theme's colours are computed from the screen's pens. So
  changing a title bar colour in such a theme does not change the
  Workbench screen.
- `shift`: the theme gives all its colours. On a screen that follows the
  preferences they are shifted and tinted by how far the pens are from the
  3.1 defaults.
- `fixed`: the theme's colours are always used as they are, and the
  preferences are ignored.

Where a chosen colour would make text unreadable, `pens` and `shift`
themes pick a contrasting one. `fixed` themes have no such safeguard; the
generator warns when a title ink is close to its bar in brightness.

### Base

A theme inherits from its `base` the colours it does not set, the monitor
colours its skin uses, the skin if it names none, and the picture
overrides when both have the same skin. Not inherited: `name`, `prefs`,
`aliases`, `enum`, `order`, `default` and `follow`. A base may have a
base.

### Order and the default theme

The theme with `"default": true` always comes first. It is used when
`monitor.prefs` is missing or names nothing known. The others follow by
`order`, then folder name. Themes have no stable number: only the prefs
name is ever stored.

## Skins

A **theme** is what the user picks. A **skin** is the set of shapes a
painter draws, and it is code. A theme names its skin and brings colours,
a follow mode and picture overrides. Each skin is a folder under `skins/`
with a `skin.json` that tells what a theme of it may and must give.

- **Classic:** the AmigaOS 3.1 look, flat bevels in the screen's pens. No
  pictures. Follows `pens`.
- **Hombre:** gradient title bars and rounded window corners. Follows
  `pens`, `shift` or `fixed`.
- **OS4:** striped title bars, raised faces with a bevel, rounded tabs,
  and smoothed text and a backdrop in the monitor. Follows `shift` or
  `fixed`.
- **Elementary:** rounded cards, round gadgets and a blue accent, with
  smoothed text and a backdrop in the monitor. Follows `shift` or `fixed`.

A screen of fewer than five bitplanes uses the Classic skin in every
theme.

A theme must give every **monitor colour** its skin uses, directly or
through its base, and may give no other. Classic uses `warning`; OS4
`backdrop` and `shadow`; Elementary `backdrop`, `track`, `selection`,
`knob`, `frame`, `pale` and `light`.

A theme can choose a skin, set every colour, replace any picture of its
skin and inherit the rest. It cannot change what is code: shapes drawn by
program such as the rounded corners, the size of a picture, gadget sizes
and fonts, or the layout of the monitor. Those need a
[new skin](#adding-a-skin).

## Colours

Skins draw in pen numbers, never in colours. A theme has 32 pens, which on
a screen of 8 bitplanes are the pens 220 to 251. `colors` names them:

- `kScreenBar0` to `kScreenBar3`: the screen title bar, light to dark.
- `kMenuPaperPen`, `kMenuLabelPen`, `kMenuLitPen`, `kMenuGhostPen`: the
  menus.
- `kActiveBar0` to `kActiveBar7`: the active title bar.
- `kInactiveBar0` to `kInactiveBar5`: the inactive title bar.
- `kFrameDark`, `kFrameLight`, `kCloseFill`, `kCloseRing`, `kKnob0` to
  `kKnob2`, `kTrack`, `kTitleActive`, `kTitleInactive`: frame edges, the
  close button, knobs, tracks and title text.

The names are read from `common/libs/chrome_palette.hpp`, so a pen added
there is a colour a theme can set. `themes/defaults.json` holds the
AmigaOS 3.1 default colours that every colour rule measures the
preferences against. It is not a theme.

## Pictures

Shapes that are easier to draw than to program are small indexed PNGs,
drawn as nine-slice pictures: the corners keep their size and the middle
stretches. The pictures of each skin, with their sizes and slices, are in
`skins/<skin>/` and its `skin.json`.

A pixel's palette index is a **role**, not a colour: 0 leaves the pixel as
it is, 1 to 24 are the theme pens from `kActiveBar0` to `kTitleInactive`,
and 25 to 28 are pens the code passes in, such as a field's paper. The
PNG's own palette only makes the file viewable. This is why one picture
works with any colours.

To replace a picture, name it under `elements` with an `image`, a PNG in
the theme's folder. The file must be:

- the **same size** as the skin's picture;
- **indexed**, 8 bits per pixel, **not interlaced**. Some editors drop
  unused palette entries on export, which renumbers every pixel. To check,
  compare `build/chrome_themes.hpp` before and after: it lists each
  picture as role numbers.

An entry can also set `slice` (the four borders that do not stretch),
`min` (the smallest size the picture suits) and `small` (what to draw
below that size).

## Build and checks

`tools/mktheme.py` compiles the skins and themes into headers in `build/`.
They are part of the kernel, so no theme file is read at run time and the
theme works before any disk is mounted. `make` runs the generator when a
theme or skin file changes.

- `make theme-check` validates every theme and runs the generator's own
  test. `make test` runs it first.
- `make check-theme-extra` is the proof that a theme is only a folder. It
  builds with the three example themes beside the shipped four and runs
  the tests that hold theme facts.

The tests may name the shipped four themes. Taking a shipped theme away
therefore needs test edits; adding one never does.

## How it works

- **Theme and skin.** `common/libs/chrome_theme.hpp` maps a theme to its
  skin and follow mode through a generated table. The core code names no
  theme but the default.
- **Pictures.** A painter reads its pictures through a `Look`, which holds
  the screen's depth and the theme whose pictures to draw.
- **Changing theme.** The monitor hands the pick to the kernel, and
  Intuition queues it, as the caller may have interrupted a program in the
  middle of drawing. At a safe point Intuition writes the new colours to
  its screens, and redraws the frames and gadgets where the skin or the
  pictures change.
- **At boot** the kernel reads the prefs file from the boot volume itself,
  before any 68k code runs.
- **The monitor** draws itself and its previews with the same painters,
  each preview in the colours and pictures of its own theme.

Code that draws in the theme follows three rules:

- Ask for the skin with `chrome::skin_for_depth(depth)` and handle
  Classic.
- Pass every theme pen through a `chrome::Look`, so the shape survives
  screens of fewer than 8 bitplanes, and take pictures from
  `chrome::pictures(look)`, never by a fixed name: a theme can override
  them.
- Keep the size of a gadget the same in all skins.

## Adding a skin

A new theme is data. A new **look**, with shapes the existing skins cannot
draw, is a new skin and needs code.

1. Add `skins/<name>/skin.json` with the skin's `enum`, the `follow` modes
   it allows, the `monitor` colours it uses and its `elements`, and the
   PNGs next to it.
2. Add the value to `enum class Skin` in `common/libs/chrome_theme.hpp`,
   with its answers to the questions there: rounded corners, shadow,
   backdrop, smoothed text.
3. Write the painters. Search for `Skin::Elementary` to find every place
   that tells the skins apart: the `chrome*` files, `gadtools.cpp`,
   `clicktab.cpp`, `sysimage.cpp`, `intuition.cpp` and `workbench.hpp` in
   `common/libs/`, and `bitmap_surface.hpp` and `monitor_paint.hpp` in
   `common/`.

Then give one or more themes the new skin in their `theme.json`.
