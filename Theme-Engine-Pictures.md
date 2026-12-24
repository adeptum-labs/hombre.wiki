# Colours and pictures

What a [theme](Theme-Engine) draws with: its 32 pens, and the small
pictures of its [skin](Theme-Engine-Skins).

## Colours

Skins draw in pen numbers, never in colours. On a screen of 8 bitplanes
the theme's 32 pens are the pens 220 to 251, and `colors` in `theme.json`
names them:

- 220 to 223, `kScreenBar0` to `kScreenBar3`: the screen title bar, light
  to dark.
- 224 to 227, `kMenuPaperPen`, `kMenuLabelPen`, `kMenuLitPen`,
  `kMenuGhostPen`: menu paper, label, selected label and ghosted label.
- 228 to 235, `kActiveBar0` to `kActiveBar7`: the active title bar.
- 236 to 241, `kInactiveBar0` to `kInactiveBar5`: the inactive title bar.
- 242 to 251, `kFrameDark`, `kFrameLight`, `kCloseFill`, `kCloseRing`,
  `kKnob0`, `kKnob1`, `kKnob2`, `kTrack`, `kTitleActive`,
  `kTitleInactive`: frame edges, close button, knob, track and titles.

The names are read from `common/libs/chrome_palette.hpp`, so a pen added
there is a colour a theme can set. Screens of 5 to 7 bitplanes have no room
for these numbers. `physical_pen` places each one on such a screen; five
planes have 12 pens that the others share.

`common/libs/chrome_palette.cpp` turns a theme's colours into the colours of
a screen by its follow mode, as the [reference](Theme-Engine-Reference#follow-modes) tells:

- Hombre and Workbench 3.1 (`pens`): the title bar, knob and menu colours
  are computed from the DrawInfo pens.
- OS4 and Elementary (`shift`): the theme's colours are shifted and tinted
  by how far the preferences differ from the defaults.

So changing a title bar colour in `themes/hombre/theme.json` does not
change the Workbench screen: there it comes from the pens. A screen with
its own colours keeps them.

Where a chosen colour would make text unreadable, the engine picks a
contrasting one. On a screen this applies to `shift` themes, by the rules of
the theme's skin. A `pens` theme takes the screen's pens as they are and is
corrected in the monitor only, and a `fixed` theme never is.

`themes/defaults.json` holds the AmigaOS 3.1 defaults: the 12 DrawInfo pen
colours (`DetailPen` to `BarTrimPen`) and the 4 menu colours. It is not a
theme. Every colour rule measures the preferences against these colours, and the
screen bar and menu of a screen with nothing to follow take them.

## Pictures

Shapes that are easier to draw than to program are small indexed PNGs,
drawn as nine-slice pictures: the corners keep their size and the middle
stretches (`common/libs/chrome/nine_slice.hpp`). A picture has a `slice` (the
left, top, right and bottom borders that do not stretch), a `min` (the
smallest width and height it suits) and a `small` (what to draw below
that size: another picture's name, or `outline:<pen name>`).

![A 5 by 7 picture with two-pixel borders, drawn into a 12 by 10 button: corners copied, edges and middle stretched, and a 4 by 4 box below the smallest size drawn as an outline](images/theme-nine-slice.svg)

A pixel's palette index is a **role**, not a colour:

- 0 leaves the pixel as it is.
- 1 to 24 are the theme pens 228 to 251 (`kActiveBar0` to
  `kTitleInactive`).
- 25 to 28 are pens the code passes in, such as a field's paper.

The PNG's own palette only makes the file viewable. This is why one
picture works with any colours.

![A picture's indexes read as roles, the roles as theme pens, the pens placed by the screen's depth and coloured by the theme; one title bar picture shown in the OS4 and Slate colours](images/theme-pixel-colour.svg)

### Replacing a picture

Name the picture under `elements` in `theme.json`. The name must be one of
the skin's pictures. Each entry takes:

- `image` (required): a PNG in the theme's folder, a plain file name
  ending in `.png`.
- `slice` (default: the skin's): four whole numbers from 0 to 255. They
  must leave a middle.
- `min` (default: the skin's): width and height, 1 to 65535.
- `small` (default: the skin's): another picture of the skin, or
  `outline:` and the name of a theme pen from `kActiveBar0` to
  `kTitleInactive`.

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

Next: [build and checks](Theme-Engine-Build).
