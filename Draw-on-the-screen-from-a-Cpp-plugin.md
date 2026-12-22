GTA VI has no natives that draw, so ViceHook draws a layer of its own over the game. This page has every drawing function: boxes, text, pictures, the game's own fonts, and drawing in the game's frame with Direct3D 12.

This plugin shows your speed in a panel with a bar, while you're in a vehicle.

```cpp
#include <stdio.h>

#include "natives.h"

static void scriptMain() {
    VhTextStyle look = {};
    look.size = sizeof(look);
    look.font = 1;  // Impact
    look.textSize = 0.05f;
    look.rgba = 0xFFFFFFFF;
    look.rgbaBottom = 0xFFB347FF;  // white at the top, orange at the bottom
    look.outline = 0.003f;
    look.outlineRgba = 0x000000FF;
    look.align = 1;
    const int style = textStyleCreate(&look);

    for (;;) {
        const Vehicle car = PED::GET_VEHICLE_PED_IS_USING(PLAYER::PLAYER_PED_ID(), FALSE);
        if (car.valid()) {
            const float kmh = ENTITY::GET_ENTITY_SPEED(car) * 3.6f;
            char text[24];
            snprintf(text, sizeof(text), "%.0f km/h", kmh);
            drawGradient(0.40f, 0.84f, 0.20f, 0.11f, 0x101418E0, 0x10141880, 0, 0.015f, 0.0f);
            drawTextStyled(text, 0.40f, 0.855f, 0.20f, 0.0f, style);
            const float part = kmh > 250.0f ? 1.0f : kmh / 250.0f;
            drawRect(0.41f, 0.925f, 0.18f, 0.008f, 0xFFFFFF30);
            drawRect(0.41f, 0.925f, 0.18f * part, 0.008f, 0xFFB347FF);
        }
        WAIT(0);
    }
}

BOOL APIENTRY DllMain(HMODULE module, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) scriptRegister(module, scriptMain);
    else if (reason == DLL_PROCESS_DETACH) scriptUnregister(module);
    return TRUE;
}
```


## How drawing works

- Places and sizes go from 0 to 1 across the game's picture. 0, 0 is the top left.
- Draw every frame. The list is emptied after each one, so what you don't draw again is gone.
- A colour is `0xRRGGBBAA`. The last two digits are how solid it is: `FF` is solid, `00` draws nothing.
- What you draw later is on top.
- A text's size, a line's width, a corner's radius and an outline are parts of the picture's **height**.
- All drawing functions work from any thread. What you draw lands in the frame being made.
- Don't pass a NaN or a number over a million. `drawRect`, `drawText`, `drawImage` and `drawImageFrame` don't check for it. The others draw nothing then.

## Boxes, lines and shapes

| Export | |
|---|---|
| `drawRect(x, y, w, h, rgba)` | A filled box. |
| `drawGradient(x, y, w, h, from, to, across, radius, line)` | A box that fades from one colour to another, top to bottom, or left to right when `across` is 1. `radius` rounds the corners. `line` over 0 draws only its edge, that wide. Since 0.24.0. |
| `drawLine(x1, y1, x2, y2, width, rgba)` | A straight line. Width 0 is the thinnest one. Since 0.11.0. |
| `drawPoly(xy, n, rgba)` | A filled shape of 3 to 64 points, given as x, y pairs. Since 0.11.0. |
| `drawBlur(x, y, w, h, strength, tint)` | Blurs the game's picture behind a panel, and puts `tint` over it. Draw your panel after it. Since 0.21.0. |

The blur works only with `in_frame=1` in [ViceHook.ini](ViceHook-ini-every-setting). Without it you get only the tint, so pick a tint that also looks right alone.

## Text

| Export | |
|---|---|
| `drawText(text, x, y, size, rgba, align)` | Text in UTF-8. `align` 0 starts at x, 1 is centred on x, 2 ends at x. |
| `drawTextFont(text, x, y, size, rgba, align, font)` | The same in another font. Since 0.11.0. |
| `createFont(file or family, weight, italic)` | A font from a `.ttf`, `.otf` or `.ttc` file, or one Windows has by its name. A file's path starts in ViceHook's folder. `weight` is 1 to 999, and 0 is regular. Returns its number, 64 and up, or -1. 64 fonts at most. Since 0.15.0. |
| `getTextWidth(text, size)` | How wide `drawText` draws it, from 0 to 1. Since 0.10.0. |
| `getTextWidthFont(text, size, font)` | The same for another font. Since 0.15.0. |
| `textStyleCreate(style)` | Makes a style with an outline, a shadow, a fade or a box to fit in. Returns its number, or -1. 256 at most. Since 0.21.0. |
| `drawTextStyled(text, x, y, w, h, style)` | Text in that style, inside a box. `w` 0 means no box. Since 0.21.0. |

The built-in fonts are 0 Segoe UI SemiBold, 1 Impact, 2 Bahnschrift Bold Condensed, 3 Bahnschrift SemiBold SemiCondensed, 4 Bahnschrift Light and 5 Georgia. Text is never under 6 pixels high.

Measure again when the window's size changes. Until ViceHook has found the game's window, a width is 0.

### Fields of a style

| Field of `VhTextStyle` | |
|---|---|
| `size` | `sizeof(VhTextStyle)`. Set it first. |
| `font`, `textSize`, `rgba` | As in `drawTextFont`. |
| `rgbaBottom` | The colour at the bottom of a fade. 0 for one colour. |
| `outline`, `outlineRgba` | The outline's width and colour. Up to 16 pixels. |
| `shadowX`, `shadowY`, `shadowBlur`, `shadowRgba` | Where the shadow is, how soft, and its colour. 0 for none. The blur goes up to 32 pixels. |
| `tracking` | Extra space between letters, as a part of the text's size. Below 0 is tighter. |
| `noKerning` | 1 turns the font's own letter spacing pairs off. |
| `align` | 0 left, 1 centre, 2 right. |
| `fit` | `VH_TEXT_ONE_LINE`, `VH_TEXT_WRAP` (breaks lines at the box), or `VH_TEXT_SHRINK` (breaks lines, then gets smaller until it fits). |
| `lineSpacing` | Line height as a multiple of the font's. 0 is 1. |

ViceHook makes a styled text into a picture once and keeps it. The same text costs little from then on. Text that changes every frame is made anew each time, so use `drawText` for that.

## Pictures

| Export | |
|---|---|
| `createTexture(path)` | Loads a PNG, JPEG, BMP, GIF or TIFF, and returns its number. 0 is a good number, -1 means there's no such file. A file that isn't a picture gets a number too, but it draws nothing and `ViceHook.log` says so. Paths start in ViceHook's folder. Since 0.2.0. |
| `drawImage(texture, x, y, w, h, opacity)` | Draws it. `h` 0 keeps its shape. An animated GIF plays (since 0.15.0). Since 0.2.0. |
| `drawImagePart(texture, sx, sy, sw, sh, x, y, w, h, opacity)` | Draws a part of it, given in its pixels. For a sheet of icons. Since 0.19.0. |
| `drawImageFrame(texture, frame, x, y, w, h, opacity)` | Draws one frame of a GIF, for playing it on your own clock. Since 0.15.0. |
| `drawImageAdd(texture, x, y, w, h, tint)` | Adds the picture's light to what is under it, for a glow. `tint` is `0xRRGGBBSS`, and SS 128 adds it as it is. Not inside a mask or a clip. Since 0.11.0. |
| `getImageInfo(texture, width, height, frames, durationMs)` | Its size in pixels, and a GIF's frames and length. Any pointer can be null. Since 0.15.0. |
| `createTextureFromPixels(bgra, width, height)` | A picture from memory: premultiplied BGRA, up to 8192 a side. Since 0.15.0. |
| `setTexturePixels(texture, bgra, width, height)` | New pixels for a picture made that way. Make one and change it, and don't make a new one each frame. Since 0.15.0. |
| `preloadTextures(ids, n)` | Loads pictures ahead of time in the background, so the first draw doesn't stutter. Up to 64 wait at once. Since 0.11.0. |
| `releaseTexture(texture)` | Frees a picture's memory. Its number still works: draw it and it loads again. Since 0.11.0. |

ViceHook keeps 64 pictures in memory, and 64 MB of a GIF's frames. More still work, but they load again.

### Your own picture on screen

`drawImage` puts your picture over the game. `drawImageAdd` adds its light to what you have drawn under it, so black adds nothing and bright parts glow.

| | `drawImage` | `drawImageAdd` |
|---|---|---|
| Use it for | Logos, icons, photos | Glows, sparks, light streaks |
| Black in the picture | Black | Nothing |
| Last value | Opacity, 0 to 1 | A color and a strength, `0xRRGGBBSS` |
| Height 0 | Keeps the picture's shape | Draws nothing |
| In a mask or a clip | Works | Draws nothing |

Put `logo.png` and `glow.png` in a folder `my-mod` in ViceHook's folder. Then:

```cpp
const int logo = createTexture("my-mod\\logo.png");
const int glow = createTexture("my-mod\\glow.png");
for (;;) {
    if (logo >= 0) drawImage(logo, 0.05f, 0.05f, 0.10f, 0.0f, 1.0f);
    if (glow >= 0) drawImageAdd(glow, 0.03f, 0.03f, 0.14f, 0.20f, 0xFFB34780);
    WAIT(0);
}
```

`FFB347` is orange. The last two digits are the strength: `80` adds the picture as it is and `FF` about twice that. The glow is worked out on the CPU, so draw several glows one after another and keep them small.

### Pictures from the game

`createTexture` also takes pictures the game already has:

| Path | |
|---|---|
| `game-picture:<name>` or `game-picture:#<key>` | Any picture of the game's menus, by its texture's name or key. It keeps its own size, halved while a side is over 2048. Since 0.16.0. |
| `game-preview:v/<key>` | A vehicle's or an animal's picture. Since 0.12.0. |
| `game-preview:i/<key>` | An icon on a dark background. Since 0.12.0. |

A key is 16 small hex digits. `menu/nativepictures.h` in the repo has them. **-2 means "not yet"**: the game's store is still opening. Ask again in a later frame, and never hand -2 to `drawImage`. -1 means there's no such picture.

[`thumbGet`](Game-files-catalogues-and-textures-in-Cpp#pictures-of-vehicles-and-weapons) makes pictures of vehicles, weapons and animals from their models.

## Show only a part

| Export | |
|---|---|
| `clipBegin(x, y, w, h)` | Keeps what you draw next inside this box. For a list that scrolls. Since 0.24.0. |
| `clipEnd()` | Ends the last clip. Since 0.24.0. |
| `beginMask(alpha, w, h)` | Shows what you draw next only where a grid lets it through: `w` by `h` bytes, 0 hidden to 255 shown, stretched over the whole picture. Up to 512 a side. A bigger grid hides nothing. Since 0.11.0. |
| `endMask()` | Ends the last mask. Since 0.11.0. |

Clips and masks can sit inside each other. Change a mask's grid seldom, because that repaints everything.

## Keep a panel in a layer

A big panel can be a hundred calls each frame. Record it once and draw it with one call:

| Export | |
|---|---|
| `layerBegin(layer)` | Starts recording. 0 makes a new layer. Returns its number, or -1. 1,024 at most. Since 0.21.0. |
| `layerEnd()` | Stops recording. Since 0.21.0. |
| `layerDraw(layer, dx, dy)` | Draws the layer this frame, moved by `dx`, `dy`. Since 0.21.0. |
| `layerFree(layer)` | Lets it go. Since 0.21.0. |

```cpp
static int panel = 0;
if (!panel) {
    panel = layerBegin(0);
    drawGradient(0.02f, 0.30f, 0.20f, 0.20f, 0x202830F0, 0x101418F0, 0, 0.012f, 0.0f);
    drawText("Today", 0.03f, 0.315f, 0.028f, 0xFFFFFFFF, 0);
    layerEnd();
}
layerDraw(panel, 0.0f, 0.0f);
WAIT(0);
```

Don't `WAIT` while recording: that ends it. To change a layer, call `layerBegin(panel)` and draw it all again.

## A message in the corner

| Export | |
|---|---|
| `showNotification(text)` | A message for a few seconds. Up to five stack. Any thread. Since 0.2.0. |

For the game's own message lines, see [Phone, map and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp).

## The game's own fonts and button icons

The game has 17 fonts and 38 button icons. ViceHook makes one picture of them from the player's own game files. That needs [vicerpf](Game-files-catalogues-and-textures-in-Cpp#what-you-need) installed.

| Export | |
|---|---|
| `drawGameText(font, text, x, y, w, h, style)` | `drawTextStyled` in one of the game's fonts, for example `"pricedown"`. This is the easy way. Since 0.21.0. |
| `gameAtlasFont(index, name, cap, ascent, descent)` | The fonts' names, by number from 0. FALSE after the last. Since 0.19.0. |
| `gameAtlas(texture, width, height, em)` | The picture with all fonts and icons, 32 pixels to a letter's height. Since 0.19.0. |
| `gameAtlasError(out, cap)` | Why that failed. Since 0.19.0. |
| `gameAtlasGlyph(font, code, out)` | Where a letter is in that picture. FALSE when the font doesn't have it. Since 0.19.0. |
| `gameAtlasIcon(name, out)` | Where a button icon is, for example `"Main_Button_23"`. Since 0.19.0. |
| `gameAtlasIconName(index, name, cap)` | The icons' names, by number from 0. Since 0.19.0. |
| `gameAtlasAt(font, em, texture, width, height)` | A picture at another size, 8 to 512, of one font, or of all with an empty name. For big text. Since 0.20.0. |
| `gameAtlasAtError(font, em, out, cap)` | Why that failed. Since 0.20.0. |
| `gameAtlasAtGlyph(atlasFont, em, font, code, out)` | Where a letter is in it. Since 0.20.0. |
| `gameAtlasAtIcon(em, name, out)` | Where an icon is in it. Since 0.20.0. |
| `gameAtlasSdf(font, texture, width, height, em, spread)` | A picture that stays sharp at any size (a signed distance field), of one font (48 pixels to a letter's height), or of all with an empty name (32 pixels). Since 0.20.0. |
| `gameAtlasSdfError(font, out, cap)` | Why that failed. Since 0.20.0. |
| `gameAtlasSdfGlyph(atlasFont, font, code, out)` | Where a letter is in it. Since 0.20.0. |
| `drawImagePartSdf(texture, sx, sy, sw, sh, x, y, w, h, rgba, spread)` | Draws a letter from it, in any colour. Since 0.20.0. |

`gameAtlas`, `gameAtlasAt` and `gameAtlasSdf` return 1 when the picture is ready, 0 while it's being made, and -1 when it failed. The first call starts it. It takes a few seconds, so ask again in later frames.

A `VhAtlasPlace` has the letter's box in the picture (`x`, `y`, `w`, `h`), where its pen point is in that box (`originX`, `originY`), and how far to move on for the next letter (`advance`).

```cpp
int texture = -1, width = 0, height = 0;
float em = 0.0f;
VhAtlasPlace icon;
if (gameAtlas(&texture, &width, &height, &em) == 1 && gameAtlasIcon("Main_Button_23", &icon))
    drawImagePart(texture, float(icon.x), float(icon.y), float(icon.w), float(icon.h), 0.48f, 0.90f, 0.03f, 0.0f, 1.0f);
WAIT(0);
```

## In the game's own frame

ViceHook's layer is a window over the game. A game capture doesn't record it. To draw into the game's picture with Direct3D 12:

| Export | |
|---|---|
| `presentRegister(fn, ctx)` | Calls `fn` once a frame, just before the picture goes out, with an open command list. Returns an id, or 0 when it can't here. Any thread. Since 0.14.0. |
| `presentUnregister(id)` | Stops it. Any thread. Since 0.14.0. |
| `presentSeen()` | TRUE when a frame came through in the last 2 seconds. Any thread. Since 0.14.0. |

`fn` gets a `VhPresent` with the device, the queue, the swap chain, the command list and the back buffer. The render target, viewport and scissor are already set.

- It runs on the thread that shows the picture, not the script thread. No natives there.
- Record your commands and return. Don't wait, and don't close or run the list.
- If it crashes, ViceHook takes it out.

## Save a picture of the game

| Export | |
|---|---|
| `captureScreen(path, overlay)` | Saves the next frame as a PNG. `overlay` FALSE is the game alone. TRUE also has what is drawn in the game's own frame. Returns an id, or 0 when it's refused. Any thread. Since 0.21.0. |
| `captureScreenState(id)` | 0 while it waits, 1 when the file is written, -1 when it failed or no frame came in 10 seconds. Any thread. Since 0.21.0. |

The path must end in `.png`, and its folder has to be there. A path without a drive starts in ViceHook's folder. A file with that name is replaced. Eight can wait at once. It is refused when ViceHook couldn't hook the game's frames.

## The overlay

What you draw is in a window that lies over the game and lets clicks through.

- It's gone when there's nothing to draw, and only repaints what changed.
- It covers the game's window on any monitor, and stays there while another program is in front that doesn't cover the game.
- It's left out of what Lossless Scaling and Magpie capture, and is drawn over their picture.
- On Wine, and with some DXVK setups, there's no Direct2D for it. Then ViceHook paints it in software, and fonts can look different.
- `ViceHook.log` says where the window went, and why when something is drawn but not shown.

If your text shows up in the wrong place, make an empty file named `overlay-legacy-dpi.txt` next to `ViceHook.dll`. That turns the scaling for each monitor off.

## Next

- [Menu pages](Add-menu-pages-from-a-Cpp-plugin): a page in ViceMenu needs no drawing at all.
- [Keys, pad and mouse](Keys-pad-and-mouse-in-a-Cpp-plugin)
- [Drawing in Lua](Draw-on-the-screen-from-a-Lua-mod)


## Declarations

From `main.h`. Each name opens its own page.

| Export | Since | Declaration |
|---|---|---|
| [`drawRect`](https://projects.ethanaldrich.net/vicehook/api/c/drawRect.html) | 0.1.0 | `void drawRect(float x, float y, float w, float h, uint32_t rgba)` |
| [`drawText`](https://projects.ethanaldrich.net/vicehook/api/c/drawText.html) | 0.1.0 | `void drawText(const char* utf8, float x, float y, float size, uint32_t rgba, int align)` |
| [`getTextWidth`](https://projects.ethanaldrich.net/vicehook/api/c/getTextWidth.html) | 0.10.0 | `float getTextWidth(const char* utf8, float size)` |
| [`createTexture`](https://projects.ethanaldrich.net/vicehook/api/c/createTexture.html) | 0.2.0 | `int createTexture(const char* utf8Path)` |
| [`drawImage`](https://projects.ethanaldrich.net/vicehook/api/c/drawImage.html) | 0.2.0 | `void drawImage(int texture, float x, float y, float w, float h, float opacity)` |
| [`createTextureFromPixels`](https://projects.ethanaldrich.net/vicehook/api/c/createTextureFromPixels.html) | 0.15.0 | `int createTextureFromPixels(const uint32_t* bgra, int width, int height)` |
| [`setTexturePixels`](https://projects.ethanaldrich.net/vicehook/api/c/setTexturePixels.html) | 0.15.0 | `BOOL setTexturePixels(int texture, const uint32_t* bgra, int width, int height)` |
| [`showNotification`](https://projects.ethanaldrich.net/vicehook/api/c/showNotification.html) | 0.2.0 | `void showNotification(const char* utf8)` |
| [`drawTextFont`](https://projects.ethanaldrich.net/vicehook/api/c/drawTextFont.html) | 0.11.0 | `void drawTextFont(const char* utf8, float x, float y, float size, uint32_t rgba, int align, int font)` |
| [`drawPoly`](https://projects.ethanaldrich.net/vicehook/api/c/drawPoly.html) | 0.11.0 | `void drawPoly(const float* xy, int n, uint32_t rgba)` |
| [`drawLine`](https://projects.ethanaldrich.net/vicehook/api/c/drawLine.html) | 0.11.0 | `void drawLine(float x1, float y1, float x2, float y2, float width, uint32_t rgba)` |
| [`beginMask`](https://projects.ethanaldrich.net/vicehook/api/c/beginMask.html) | 0.11.0 | `void beginMask(const uint8_t* alpha, int w, int h)` |
| [`endMask`](https://projects.ethanaldrich.net/vicehook/api/c/endMask.html) | 0.11.0 | `void endMask()` |
| [`drawImageAdd`](https://projects.ethanaldrich.net/vicehook/api/c/drawImageAdd.html) | 0.11.0 | `void drawImageAdd(int texture, float x, float y, float w, float h, uint32_t tint)` |
| [`preloadTextures`](https://projects.ethanaldrich.net/vicehook/api/c/preloadTextures.html) | 0.11.0 | `void preloadTextures(const int* ids, int n)` |
| [`releaseTexture`](https://projects.ethanaldrich.net/vicehook/api/c/releaseTexture.html) | 0.11.0 | `void releaseTexture(int texture)` |
| [`createFont`](https://projects.ethanaldrich.net/vicehook/api/c/createFont.html) | 0.15.0 | `int createFont(const char* utf8PathOrFamily, int weight, BOOL italic)` |
| [`getTextWidthFont`](https://projects.ethanaldrich.net/vicehook/api/c/getTextWidthFont.html) | 0.15.0 | `float getTextWidthFont(const char* utf8, float size, int font)` |
| [`getImageInfo`](https://projects.ethanaldrich.net/vicehook/api/c/getImageInfo.html) | 0.15.0 | `BOOL getImageInfo(int texture, int* width, int* height, int* frames, int* durationMs)` |
| [`drawImageFrame`](https://projects.ethanaldrich.net/vicehook/api/c/drawImageFrame.html) | 0.15.0 | `void drawImageFrame(int texture, int frame, float x, float y, float w, float h, float opacity)` |
| [`drawImagePart`](https://projects.ethanaldrich.net/vicehook/api/c/drawImagePart.html) | 0.19.0 | `void drawImagePart(int texture, float sx, float sy, float sw, float sh, float x, float y, float w, float h, float opacity)` |
| [`gameAtlas`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlas.html) | 0.19.0 | `int gameAtlas(int* texture, int* width, int* height, float* em)` |
| [`gameAtlasError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasError.html) | 0.19.0 | `int gameAtlasError(char* out, int cap)` |
| [`gameAtlasFont`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasFont.html) | 0.19.0 | `BOOL gameAtlasFont(int index, char* name, int cap, float* ascent, float* descent)` |
| [`gameAtlasGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasGlyph.html) | 0.19.0 | `BOOL gameAtlasGlyph(const char* font, uint32_t code, VhAtlasPlace* out)` |
| [`gameAtlasIcon`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasIcon.html) | 0.19.0 | `BOOL gameAtlasIcon(const char* name, VhAtlasPlace* out)` |
| [`gameAtlasIconName`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasIconName.html) | 0.19.0 | `BOOL gameAtlasIconName(int index, char* name, int cap)` |
| [`gameAtlasAt`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAt.html) | 0.20.0 | `int gameAtlasAt(const char* font, float em, int* texture, int* width, int* height)` |
| [`gameAtlasAtError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtError.html) | 0.20.0 | `int gameAtlasAtError(const char* font, float em, char* out, int cap)` |
| [`gameAtlasAtGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtGlyph.html) | 0.20.0 | `BOOL gameAtlasAtGlyph(const char* atlasFont, float em, const char* font, uint32_t code, VhAtlasPlace* out)` |
| [`gameAtlasAtIcon`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtIcon.html) | 0.20.0 | `BOOL gameAtlasAtIcon(float em, const char* name, VhAtlasPlace* out)` |
| [`gameAtlasSdf`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdf.html) | 0.20.0 | `int gameAtlasSdf(const char* font, int* texture, int* width, int* height, float* em, float* spread)` |
| [`gameAtlasSdfError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdfError.html) | 0.20.0 | `int gameAtlasSdfError(const char* font, char* out, int cap)` |
| [`gameAtlasSdfGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdfGlyph.html) | 0.20.0 | `BOOL gameAtlasSdfGlyph(const char* atlasFont, const char* font, uint32_t code, VhAtlasPlace* out)` |
| [`drawImagePartSdf`](https://projects.ethanaldrich.net/vicehook/api/c/drawImagePartSdf.html) | 0.20.0 | `void drawImagePartSdf(int texture, float sx, float sy, float sw, float sh, float x, float y, float w, float h, uint32_t rgba, float spread)` |
| [`textStyleCreate`](https://projects.ethanaldrich.net/vicehook/api/c/textStyleCreate.html) | 0.21.0 | `int textStyleCreate(const VhTextStyle* style)` |
| [`drawTextStyled`](https://projects.ethanaldrich.net/vicehook/api/c/drawTextStyled.html) | 0.21.0 | `void drawTextStyled(const char* utf8, float x, float y, float w, float h, int style)` |
| [`drawGameText`](https://projects.ethanaldrich.net/vicehook/api/c/drawGameText.html) | 0.21.0 | `void drawGameText(const char* font, const char* utf8, float x, float y, float w, float h, int style)` |
| [`layerBegin`](https://projects.ethanaldrich.net/vicehook/api/c/layerBegin.html) | 0.21.0 | `int layerBegin(int layer)` |
| [`layerEnd`](https://projects.ethanaldrich.net/vicehook/api/c/layerEnd.html) | 0.21.0 | `void layerEnd()` |
| [`layerDraw`](https://projects.ethanaldrich.net/vicehook/api/c/layerDraw.html) | 0.21.0 | `void layerDraw(int layer, float dx, float dy)` |
| [`layerFree`](https://projects.ethanaldrich.net/vicehook/api/c/layerFree.html) | 0.21.0 | `void layerFree(int layer)` |
| [`drawBlur`](https://projects.ethanaldrich.net/vicehook/api/c/drawBlur.html) | 0.21.0 | `void drawBlur(float x, float y, float w, float h, float strength, uint32_t tint)` |
| [`drawGradient`](https://projects.ethanaldrich.net/vicehook/api/c/drawGradient.html) | 0.24.0 | `void drawGradient(float x, float y, float w, float h, uint32_t from, uint32_t to, int across, float radius, float line)` |
| [`clipBegin`](https://projects.ethanaldrich.net/vicehook/api/c/clipBegin.html) | 0.24.0 | `void clipBegin(float x, float y, float w, float h)` |
| [`clipEnd`](https://projects.ethanaldrich.net/vicehook/api/c/clipEnd.html) | 0.24.0 | `void clipEnd()` |
| [`presentRegister`](https://projects.ethanaldrich.net/vicehook/api/c/presentRegister.html) | 0.14.0 | `int presentRegister(VhPresentFn fn, void* ctx)` |
| [`presentUnregister`](https://projects.ethanaldrich.net/vicehook/api/c/presentUnregister.html) | 0.14.0 | `BOOL presentUnregister(int id)` |
| [`presentSeen`](https://projects.ethanaldrich.net/vicehook/api/c/presentSeen.html) | 0.14.0 | `BOOL presentSeen()` |
| [`captureScreen`](https://projects.ethanaldrich.net/vicehook/api/c/captureScreen.html) | 0.21.0 | `int captureScreen(const char* utf8Path, BOOL overlay)` |
| [`captureScreenState`](https://projects.ethanaldrich.net/vicehook/api/c/captureScreenState.html) | 0.21.0 | `int captureScreenState(int id)` |
