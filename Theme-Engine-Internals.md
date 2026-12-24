# How the theme engine works

For developers: what the [theme engine](Theme-Engine) does inside, how to
draw in the theme from code, and how to add a skin.

## Theme and skin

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

## Pictures through Look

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

![A painter passes a Look of depth and theme; the Look picks the theme's picture set and the pen places; paint_nine_slice turns roles into pens and fills runs](images/theme-look.svg)

## Changing theme at run time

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
4. The theme is saved as the `monitor.theme` entry of `HOMBRE.CFG` on the
   boot volume, from the kernel's poll and not through dos.

![A theme change going from the monitor through a queued Intuition call to the input task, which recolours every screen and redraws only those whose skin or picture set changes; examples of picture set numbers](images/theme-switch.svg)

At boot the kernel takes the entry before any 68k code runs. Only when
there is none does it read an older `Prefs/Env-Archive/Sys/monitor.prefs`
from a disk, and then saves that theme as the entry.

## The monitor

The monitor draws itself in the theme with the painter of its skin
(`common/monitor/monitor_paint.hpp`, `common/monitor/monitor_theme.hpp`).
The previews on the Settings tab are drawn by the same painters at small
size, each with the colours and pictures of its own theme.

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
- Shared shapes are in `common/libs/chrome/chrome_skins.hpp` and
  `common/libs/chrome/chrome_paint.hpp`.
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
   its folder name, and a `<Name>Pictures` struct from its elements. For
   [toolbar icons](Theme-Engine-Skins#toolbar-icons) of its own, the skin has
   a `toolbar` folder with exactly the six indexed PNGs `parent`,
   `view_icons`, `view_list`, `new_drawer`, `information` and `delete`, 16
   by 16 pixels each. Without the folder its toolbar buttons have no icons.
2. Add the value to `enum class Skin` in `common/libs/chrome_theme.hpp`,
   with its answers in `has_rounded_corners`, `has_shadow`, `has_backdrop`,
   `smooths_text` and the corner insets.
3. Write the painters. These files tell the skins apart, and are the ones
   to search for `Skin::Elementary` to find every place:

   - `chrome_theme.hpp`: the `Skin` enum and what each skin has.
   - `chrome_palette.cpp`: the colour rule of the skin, in `rules_of_skin`
     and the monitor palette. A skin with no rule of its own gets Hombre's.
   - `chrome/chrome.cpp`, `chrome/chrome.hpp`: gadget and frame painting.
   - `chrome/chrome_paint.cpp`: the window frame, title bar and knobs.
   - `chrome/chrome_skins.cpp`: the shared shapes of OS4 and Elementary.
   - `gadtools/gadtools_render.cpp`, `clicktab/clicktab.cpp`,
     `chrome/sysimage.cpp`: gadtools gadgets, tabs and system images.
   - `intuition/`: windows, their gadgets, images, menus and requesters, in
     `intuition_theme.cpp`, `intuition_compose.cpp`, `intuition_windows.cpp`,
     `intuition_boopsi.cpp`, `intuition_images.cpp`, `intuition_menus.cpp`
     and `intuition_requesters.cpp`.
   - `workbench/workbench.hpp`: the Workbench drawing.
   - `common/monitor/bitmap_surface.hpp`: the monitor's pens, with the extended pens
     and the ramps of smoothed text.
   - `common/monitor/monitor_paint.hpp`: the painter of the monitor and its previews,
     and the tab inks.

   All but the last two are in `common/libs/`.

4. Give one or more themes the new skin in their `theme.json`.
