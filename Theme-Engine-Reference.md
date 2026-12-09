# theme.json reference

Every key of a `theme.json`, for a [theme](Theme-Engine) of your own:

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

## Follow modes

A screen can carry its own DrawInfo pen colours from the Palette
preferences. `follow` says what the theme does about them.

- `pens`: the theme's colours are computed from the screen's pens. The
  theme gives the 24 window pens only; its close button colours are used
  and the rest is derived. Without pens to follow, the screen bar and menu
  use the 3.1 defaults and the rest is the theme's.
- `shift`: the theme gives all 32 colours. On a screen that follows the
  preferences they are shifted and tinted by how far the pens are from the
  3.1 defaults, and corrected where text would become unreadable.
  Otherwise the colours are used as they are.
- `fixed`: the theme gives all 32 colours and they are always used as they
  are. The preferences are ignored, on screens and in the monitor, and the
  legibility corrections are skipped.

![The eight active title bar colours before and after FillPen changes from #6688BB to #CC7733: recomputed under pens, shifted under shift, unchanged under fixed](images/theme-follow.svg)

A skin lists the modes it allows; the first is the default. Asking for
another is an error. The generator prints a warning, not an error, when a
`fixed` theme has a title ink whose brightness is within 96 (of 255) of
the average of its bar, because `fixed` has no safeguard for it.

## Base

`base` names a theme folder. The theme inherits:

- the **colours** of the base, then its own `colors` replace them. With
  `follow` `pens`, the inherited screen bar and menu colours are dropped,
  since that mode computes them.
- the **monitor colours** of the base that the theme's skin uses.
- the **picture overrides** of the base, when both themes have the same
  skin.
- the **skin**, if the theme names none.

![The 32 pens of Midnight filled from its own colours and, where it sets none, from Elementary; and Workbench 3.1 taking Hombre's window colours with the screen bar and menu left to the pens](images/theme-base.svg)

Not inherited: `name`, `prefs`, `aliases`, `enum`, `order`, `default` and
`follow`. A base may have a base. A chain that returns to its start is an
error (`base cycle a -> b -> a`). In the shipped set Workbench 3.1 takes
the colours of Hombre but uses the Classic skin.

## Order and the default theme

Exactly one theme has `"default": true`. It always has id 0, whatever its
`order`, so a zero-initialised theme is the default. The others follow in
order of `order`, then folder name. The shipped orders are Hombre 10,
Workbench 3.1 20, OS4 30 and Elementary 40. A theme with no `order` has
1000. The default theme is the one used when `monitor.prefs` is missing or
names nothing known.

## Limits and errors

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
header. The message names the key or file at fault, as in
`colors.X needs #rrggbb`, `needs a skin or a base` or
`X is WxH, skin Y has WxH`.

The pen names for `colors` and the rules for pictures are on
[Colours and pictures](Theme-Engine-Pictures).
