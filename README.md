
# AdvancePainter

**A lightweight pixel art and bitmap editor for Cardputer Zero.**

AdvancePainter is a simple yet powerful drawing application designed for the M5Stack Cardputer Zero. It provides an easy way to create pixel art, edit images, and draw directly on your device.

The application features a collection of drawing tools, a color palette, customizable canvas sizes, and image loading capabilities.

## Features

- **Tools:** pencil, eraser, line, rectangle, circle, triangle, paint bucket, outline
- **Shape fill** toggle (filled or outline-only shapes)
- **Brush size** 1-8 (round brush) and zoom levels x1-x8 with an automatic pixel grid
- **Pen-down mode:** the cursor paints while you move it
- **24-color palette** plus a **custom RGB color** picker
- **Undo** (up to 5 steps, including canvas resizes)
- **New canvas:** presets (8x8 to 160x100) or custom size (up to 500x500)
- **Open / Save BMP**, Save, and Save as new (default folder `~/Pictures/AdvPainter`)
- **Open GIF:** choose which frame to import (GIFs can't be saved, so Save asks for a new BMP name)
- **Append image:** insert any image from the file browser with a live placement preview
- **Add text:** rendered with a transparent background in the selected color
- **Resize canvas:** grow or crop from the top, bottom, left or right with a live preview

## Screenshots

<img src="screenshots/1.png?raw=true">
<img src="screenshots/2.png?raw=true">

## Platform

- M5Stack Cardputer Zero
- ARM64
- Debian-based operating system

## Installation

Download the latest `.deb` package from the [Releases](../../releases) page and install it on your Cardputer Zero.

## Controls

| Key | Action |
|---|---|
| F / X | Move Up / Down |
| Z / C | Move Left / Right |
| SPACE / ENTER | Draw / Select |
| TAB | Switch between canvas, colors and tools |
| ESC | Open menus |
| P | Toggle pen mode |
| B | Change brush size |
| G | Toggle shape filling |
| S | Save |
| U | Undo |
| H | Help |
| - or + | zoom in or out |

## File Storage

Your drawings are stored in:

`~/HOME/Pictures/AdvPainter/`

## Built With

- C++
- raylib
- Cardputer Zero SDK

## License

MIT License
