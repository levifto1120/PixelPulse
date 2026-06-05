# PixelPulse(TM)

PixelPulse is a small native Windows utility that draws a transparent FOV overlay and monitors pixel changes inside it. AKA a Universal triggerbot

## Creation Note

PixelPulse was made with AI assistance. I did not personally code the source by hand; I guided the project by giving prompts, testing the app, and choosing the features/changes.

## Features

- Adjustable FOV size
- Adjustable FOV color, thickness, and opacity
- Optional rainbow FOV
- FOV can stay centered on the screen or follow the mouse
- Config slots for saving/loading settings
- Custom hotkey/button selection
- Reset option for restoring default settings

## Download

Download `PixelPulse(TM).exe` from the Releases section.

## Usage

Run the executable, then use the small config window:

- `VISUALS`: show/hide the FOV outline, toggle rainbow mode, pick the FOV color, set thickness, and adjust opacity.
- `MONITOR`: choose the hold key/button, changed-pixel trigger amount, and FOV size.
- `MISC`: change UI colors, switch FOV anchor between `CENTER` and `MOUSE`, save/load config slots, and reset settings.

Configs are stored beside the executable in:

```text
PixelPulse_configs.ini
```

## Notes

PixelPulse uses Windows screen capture and mouse input APIs. Some antivirus tools may flag this kind of behavior.

Some apps, games, or platforms may not allow tools that monitor pixels or send input. Use responsibly and follow the rules of any software you use it with.

## Source Code

This public release does not include source code.
