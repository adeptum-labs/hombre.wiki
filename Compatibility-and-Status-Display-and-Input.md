# Display and input

What programs can show and read: screens, fonts, pictures, windows,
gadgets, preferences, the keyboard and the mouse.

## Screens and drawing

| Area | Today |
|---|---|
| Screens | Every standard PAL and NTSC mode: Low, High and Super-High Res, plain and laced, in up to 256 colours, each scaled to fill the display. The HOMBRE modes: fifteen PC and widescreen sizes from 800x600 to 3840x2160 and the monitor's own, each in 8, 16 and 24-bit with square pixels. The Workbench opens in NTSC High Res Laced, 640x400 in 256 colours, and ScreenMode switches it to any of them. HAM and Extra-Half-Brite modes are known but not drawn as such yet. |
| Screen handling | The depth gadget at the right end of the title bar sends the front screen to the back. A quiet screen (`SCREENQUIET`, `SA_Quiet`) has no title bar. What a program writes straight into the front screen's bitplanes shows too. |
| Fonts | topaz and Hasklig are built in; Hasklig is antialiased on 256-colour screens. Fonts on disk open as well. |
| Deep bitmaps | Chunky bitmaps in 256 colours, R5G6B5 and ARGB in fast memory, through AllocBitMap and graphics.library's drawing calls, WriteChunkyPixels and the pixel array calls, and cybergraphics.library's locks and pixel arrays. |
| Pictures | picture.datatype is native, with PNG, JPEG and 24-bit ILBM datatypes beside it, so MultiView and other datatypes programs open those pictures. The Workbench backdrop can be a PNG, JPEG or true colour ILBM picture. Beside a true colour Workbench, PNG and JPEG pictures name a true colour mode that holds them, so MultiView's separate screen is true colour too. |

## Windows and gadgets

| Area | Today |
|---|---|
| Windows | Drag, live resize, depth, close, menus, requesters, GimmeZeroZero and super bitmap windows, shaded chrome in the colours of the palette. |
| Requesters | `EasyRequest`, `AutoRequest` and `Request` with its boolean gadgets. |
| Gadgets | Intuition boolean, string and proportional gadgets. GadTools buttons, checkboxes, radio buttons, cycle, palette, slider, scroller, list view, string and integer gadgets, and text and number displays. Tabs through a native clicktab.gadget. |
| BOOPSI | rootclass, gadgetclass, buttongclass, propgclass, imageclass, frameiclass, sysiclass, icclass, modelclass and pointerclass are native. Classes on disk run as 68000 code. Gadget notifications arrive as `IDCMP_IDCMPUPDATE`. |
| Preferences | `GetPrefs`, `SetPrefs` and `SetIPrefs`. The palette, pens, fonts, mouse pointer and screen mode IPrefs passes on reach the screen, the window chrome, the menus and the Workbench. |

## Keyboard and mouse

| Area | Today |
|---|---|
| Input | USB keyboard and USB mouse with wheel, or a PS/2 keyboard and mouse. Swedish keyboard layout. See [Supported hardware](Supported-Hardware#keyboard-and-mouse). |
| Keymaps | keymap.library and console.device offer programs the built-in American keymap, with its Alt characters and dead keys. Programs get raw and vanilla key events. |
| Input handlers | Programs and commodities see, change and swallow key and mouse events through input.device, so commodity hotkeys work. Key repeat is not made yet. |

## Next

[Programs on the Amiga hardware](Compatibility-and-Status-Amiga-Hardware)
shows what programs find when they skip all of this and drive the chips.
The [Feature tour](Feature-Tour) has screenshots of the screens, windows
and Preferences editors.
