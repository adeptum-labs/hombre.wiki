# Theme engine

One theme decides how the whole system looks: window frames, title bars,
the screen bar, menus, requesters, gadgets and the system monitor. This
page tells how to use the themes, how the engine works and how to make a
theme of your own.

## Using the themes

Open the [system monitor](System-Monitor#themes) with `F12`, go to
**Settings** and click a preview, or press `T` and `Shift`+`T`. Open
screens and windows repaint at once.

The four themes are Hombre (the default), Workbench 3.1, OS4 and
Elementary.

The choice is one line in `ENVARC:Sys/monitor.prefs`:

```
theme=os4
```

The names are `hombre`, `workbench31`, `os4` and `elementary`. A line you
write yourself takes effect at the next boot. An unknown name means
Hombre.

Programs need nothing to be themed. Windows, gadtools and BOOPSI gadgets,
menus, requesters and `sysiclass` images follow the theme, and their sizes
and positions are the same in every theme. There is no call for a program
to read or set the theme.

## How it works

### Theme and skin

A **theme** is what the user picks. A **skin** is the set of shapes a
painter draws. `common/libs/chrome_theme.hpp` maps one to the other for
each screen:

| Theme | Skin on 5 or more bitplanes | Skin below 5 |
|---|---|---|
| Hombre | Hombre | Classic |
| Workbench 3.1 | Classic | Classic |
| OS4 | OS4 | Classic |
| Elementary | Elementary | Classic |

The Classic skin is the AmigaOS 3.1 look, drawn in the screen's DrawInfo
pens. A new theme can reuse a skin with colours of its own, or bring a new
skin.

### Pens

Skins draw in pen numbers, never in colours. On a screen of 8 bitplanes the
theme's pens are:

| Pens | Use |
|---|---|
| 220 to 223 | Screen title bar, light to dark |
| 224 to 227 | Menu paper, label, selected label, ghosted label |
| 228 to 235 | Active title bar |
| 236 to 241 | Inactive title bar |
| 242 to 251 | Frame edges, close button, knob, track, titles |

Screens of 5 to 7 bitplanes have no room for these numbers. `physical_pen`
places each one on such a screen; five planes have 12 pens that the others
share.

### Colours

Each theme's colours are in `themes/<name>/theme.json`.
`common/libs/chrome_palette.cpp` turns them into the colours of a screen,
and lets them follow the Palette preferences:

| Theme | On a screen that follows the preferences |
|---|---|
| Hombre, Workbench 3.1 | The title bar, knob and menu colours are computed from the DrawInfo pens. |
| OS4, Elementary | The theme's colours are shifted and tinted by how far the preferences differ from the defaults. |

So changing a title bar colour in `themes/hombre/theme.json` does not
change the Workbench screen: there it comes from the pens. A screen with
its own colours keeps them.

Where a chosen colour would make text unreadable, the engine picks a
contrasting one.

### Pictures

Shapes that are easier to draw than to program are small indexed PNGs
(`themes/hombre`, `themes/os4`, `themes/elementary`), drawn as nine-slice
pictures: the corners keep their size and the middle stretches
(`common/libs/nine_slice.hpp`).

A pixel's palette index is a **role**, not a colour:

| Index | Meaning |
|---|---|
| 0 | Leave the pixel as it is |
| 1 to 24 | Theme pen 228 to 251 |
| 25 to 28 | A pen the code passes in, such as a field's paper |

The PNG's own palette only makes the file viewable. This is why one picture
works with any colours.

### Build

`tools/mktheme.py` compiles every `themes/*/theme.json` and its PNGs into
`build/chrome_themes.hpp` (the pictures) and `build/theme_colours.hpp` (the
colours). Both are part of the kernel, so no theme file is read at run
time and the theme works before any disk is mounted. The script stops the
build on a wrong PNG format, an unknown key, or a missing or unknown
colour.

### Changing theme at run time

1. The monitor hands the pick to the kernel.
2. `Intuition::set_theme` queues the change, as the caller may have
   interrupted a program in the middle of drawing.
3. At a safe point Intuition writes the new colours to its screens. On
   screens whose skin changes it redraws the screen bar, window frames and
   gadgets.
4. The theme is written to `ENV:` and `ENVARC:`.

At boot the kernel reads the file from the boot volume itself, before any
68k code runs.

### The monitor

The monitor draws itself in the theme with its own painters
(`common/monitor_paint.hpp`, `common/monitor_theme.hpp`). The previews on
the Settings tab are drawn by the same painters at small size, so a
preview follows its theme's colours by itself.

## Drawing something in the theme

Ask for the skin of the screen's depth, and handle Classic:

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

- Pass every theme pen through `look(...)`, so the shape survives screens
  of fewer than 8 bitplanes.
- Shared shapes are in `common/libs/chrome_skins.hpp` and
  `common/libs/chrome_paint.hpp`.
- Keep the size of a gadget the same in all skins.

## Changing how a theme looks

**Colours.** Edit `"colors"` in the theme's `theme.json`, run `make`, boot.

**Shapes.** Edit the PNG and keep it indexed, 8 bits, not interlaced, with
the palette in the same order. Some editors drop unused palette entries on
export, which renumbers every pixel. Compare `build/chrome_themes.hpp`
before and after: it lists each picture as role numbers.

Each picture is described under `"elements"`:

| Key | Meaning |
|---|---|
| `image` | PNG file in the theme's folder |
| `slice` | Left, top, right and bottom borders that do not stretch |
| `min` | Smallest width and height the picture suits |
| `small` | Below that size: another element's name, or `outline:<pen name>` |

A new element needs code that draws it. The Workbench 3.1 theme has no
pictures.

## Making your own theme

### Example: turn a slot into "Midnight"

The quickest way to a theme of your own is to take over one of the four.
This turns Elementary into a theme with dark title bars.

1. In `themes/elementary/theme.json`, change the active title bar:

   ```json
   "kActiveBar0": "#303848",
   "kActiveBar1": "#303848",
   ```

   and so on to `kActiveBar7`. Eight steps of one colour give a flat bar;
   eight different colours give a gradient. Check that `kTitleActive`, the
   title text, can be read on it.

2. Rename it in `common/monitor_view.hpp`:

   ```cpp
   "Hombre", "Workbench 3.1", "OS4", "Midnight",
   ```

3. Rename its prefs name in `common/monitor_prefs.hpp`, in both lists:

   ```cpp
   "theme=hombre\n", "theme=workbench31\n", "theme=os4\n", "theme=midnight\n",
   ```

   ```cpp
   "hombre", "workbench31", "os4", "midnight",
   ```

4. Run `make test`. Two tests hold the shipped values and now fail:
   `test_chrome_theme` (the colour table) and `test_monitor_prefs` (the
   names). Update the expected values in them. The pixel tests still pass,
   because they compare pen numbers; they fail when a picture changes.

5. Run `make run`, press `F12` and pick **Midnight** under Settings.

A saved `theme=elementary` no longer matches and falls back to Hombre.

For new shapes too, edit the PNGs in the same folder.

### Adding a fifth theme

This takes C++ changes. The Settings tab has room for four previews in a
row, so a fifth also needs a new layout there.

| File | Change |
|---|---|
| `common/libs/chrome_theme.hpp` | Add the value to `Theme`, raise `kThemeCount`, map it in `skin_of`. For new shapes, add a `Skin` too. |
| `themes/<name>/theme.json` | The colours. Pictures only for a new skin. |
| `tools/mktheme.py` | Say which colours the new theme must have (`colour_requirements`, `COLOUR_EXTRAS`). Without this every colour is rejected as unknown. |
| `common/libs/chrome_palette.hpp`, `.cpp` | The theme's colour table, and its cases in `theme_palette`, `monitor_theme_palette` and `monitor_theme_backdrop`. |
| `common/monitor_view.hpp` | The shown name. |
| `common/monitor_prefs.hpp` | The prefs name and line. |
| `common/bitmap_surface.hpp` | The monitor's pens. Each preview takes 16 pens from 156 up; five would reach the screen bar's pen 220, so `kPreviewBase` must move down. |
| `common/monitor_ui.hpp` | The preview layout (`kPreviewLeft`, `kPreviewGap` and the rest). |
| `common/monitor_paint.hpp` | Which painter draws the monitor and the preview, and the tab and frame inks. |
| `kernel/monitor.cpp` | `backdrop_rgb`, if the theme has its own backdrop. |
| `tests/` | `test_chrome_theme`, `test_monitor_prefs`, `test_monitor_themes`. |

Search for `Theme::Elementary` and `Skin::Elementary` to find every place
that tells themes apart. A new skin also needs drawing code in
`chrome.cpp`, `chrome_paint.cpp`, `gadtools.cpp`, `clicktab.cpp`,
`sysimage.cpp` and `intuition.cpp`.
