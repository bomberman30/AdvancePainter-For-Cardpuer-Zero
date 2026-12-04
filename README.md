
# AdvancePainter

**A lightweight pixel art and bitmap editor for Cardputer Zero.**

AdvancePainter is a simple yet powerful drawing application designed for the M5Stack Cardputer Zero. It provides an easy way to create pixel art, edit images, and draw directly on your device.

The application features a collection of drawing tools, a color palette, customizable canvas sizes, and image loading capabilities.

## Features

- **Image Support** – Open PNG and BMP images.
- **Drawing Tools** – Pencil, eraser, line, rectangle, circle, triangle, and fill bucket.
- **Outline Tool** – Create borders around connected areas.
- **Color Palette** – Choose from 16 built-in colors.
- **Custom Canvas** – Create canvases with predefined or custom dimensions.
- **Zoom Controls** – Multiple zoom levels for precise pixel editing.
- **Adjustable Brush** – Change brush size while drawing.
- **Undo System** – Undo previous drawing operations.
- **Shape Filling** – Draw filled or outlined shapes.
- **File Management** – Open and save your artwork.

## Screenshots

<!-- Add application screenshots here -->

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

## File Storage

Your drawings are stored in:

`~/AdvPainter/`

## Built With

- C++
- raylib
- Cardputer Zero SDK

## License

See the repository license for usage and distribution terms.
