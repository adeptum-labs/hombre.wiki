# Preferences and screen modes

Palette, WBPattern, Input, Font, Pointer, ScreenMode, Overscan and Locale
from the **Prefs** drawer of the Extras disk run today.

## Palette

![Palette Preferences with two colours changed](images/palette.png)

Pick one of the eight colours, click in the colour wheel and watch the
sample windows. Click **Use** and the Workbench closes and opens again in
the new colours, drawers where they were. `IPrefs`, which the
Startup-Sequence starts, applies the palette from the background.

The picture shows Palette with the AGA chip set picked on the
[Hardware tab](System-Monitor#hardware). With ECS, the default, Palette
gives each colour in 4-bit steps and has a **Color Wheel...** button in
place of the wheel.

![The Workbench in the new colours](images/palette-applied.png)

The whole system follows, not only the programs: title bars, frames and
buttons, sliders and scroll arrows, the menus and the shaded screen title
bar.

## WBPattern

![A WBPattern preset as the Workbench backdrop](images/wbpattern.png)

Pick a preset pattern, or an IFF picture with **Select Picture...**, and
click **Test** or **Use**. The backdrop changes at once.

## Input

![Input Preferences](images/input.png)

Input opens with the built-in American keymap in its list. Its Double-Click
Delay sets the time Intuition's `DoubleClick` goes by.

## Font and Pointer

**Font** sets the icon, system and screen fonts. **Pointer** edits the
mouse pointer.

## Screen modes

![The Workbench in HOMBRE:800x600, 24-bit](images/hombre-mode.png)

Hombre starts as a PAL machine, and the Workbench opens as
`PAL:High Res Laced`, 640x512. ScreenMode lists the PAL and the NTSC
modes; a screen in an NTSC mode makes the machine NTSC while it is in
front ([Which standard](Amiga-Hardware-Video#which-standard)).

Beside the Amiga's own modes, ScreenMode lists those of the HOMBRE monitor:
fifteen PC and widescreen sizes from 800x600 to 3840x2160, plus the
monitor's own size, each with its shape, as `HOMBRE:1920x1080 (16:9)`. The
Colors slider picks the depth: up to 256 colours gives 8 bits, up to 65536
gives 16, more gives 24.

Windows, menus, requesters, icons, shadows and antialiased text all draw
on 16 and 24-bit screens, and the pixels stay square
([Supported hardware](Supported-Hardware#display)). CyberGraphX programs
find the modes through cybergraphics.library, lock a screen's bitmap to
write into it, and move pixel arrays in RGB, ARGB, RGBA, grey and palette
formats. A program that asks for a depth gets a mode of that format, such
as `HOMBRE:1920x1080 24bit`.

![A CyberGraphX test program's gradient on a 24-bit screen](images/cgxtest.png)

Back to the [feature tour](Feature-Tour).
