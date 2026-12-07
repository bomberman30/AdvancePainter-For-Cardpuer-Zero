
# Adv Painter

**A lightweight pixel art and bitmap editor for Cardputer Zero.**

AdvancePainter is a simple yet powerful drawing application designed for the M5Stack Cardputer Zero. It provides an easy way to create pixel art, edit images, and draw directly on your device.

The application features a collection of drawing tools, a color palette, customizable canvas sizes, and image loading capabilities.

## Features

- 10 drawing tools, shape fill, and an adjustable round brush (1-8 px)
- Up to 8 layers (add, delete, rename, hide, reorder)
- Transparent backgrounds with a checkerboard preview
- Zoom up to x8 with an automatic pixel grid
- Undo (up to 5 steps)
- Copy, cut, paste, flip, and outline for selected areas
- Add text, import images and GIF frames
- Export to PNG or BMP
- Resize the canvas by dragging any edge

## Tools

| Tool | Key | What it does |
|---|---|---|
| Pencil | N | Freehand drawing. Press P to toggle "pen down" and paint while you move |
| Eraser | E | Erases to white, or to transparent on layers above the background |
| Line | K | SPACE for the start point, SPACE again for the end point |
| Rectangle | Q | Two corners. Press R while sizing for a perfect square |
| Circle / Ellipse | O | Two corners. Free ellipse by default, press R for a perfect circle |
| Triangle | Y | Three clicks, one for each corner |
| Fill bucket | W | Flood-fills the area under the cursor |
| Outline | J | Draws a border around the shape under the cursor |
| Eyedropper | I | Picks the visible color under the cursor |
| Select | A | Select an area, then Copy, Cut, Delete, Flip, or Outline |
| Add text | M | Type text (3 sizes), then place it on the canvas |

Extra tool-panel buttons: zoom in/out, brush size -/+, and shape fill on/off.

## Controls

| Key | Action |
|---|---|
| Arrows | Move the cursor (hold to move faster) |
| SPACE / ENTER | Use the current tool |
| TAB | Switch focus: canvas, colors, tools |
| ESC | Focus tools, then open the main menu |
| P | Pen down / up |
| B | Cycle brush size |
| G | Shape fill on / off |
| R / T | Zoom out / zoom in |
| V | Paste |
| L | Layers menu |
| S | Save |
| U | Undo |
| H | Help |

## Layers

Open with L. Arrows select a layer. Press SPACE to grab a layer, then use Up/Down to move it front or back, and press SPACE again to let go. A adds a layer, D deletes, V shows or hides, R renames.

## Files

- Save format: `.adp` (keeps all layers, names, and transparency)
- Export: `.png` (keeps transparency) or `.bmp`
- Import: `.png`, `.bmp`, `.gif` (choose a frame)
- Default folder: `~/Pictures/AdvPainter`
## Screenshots

<img src="screenshots/1.png?raw=true">
<img src="screenshots/2.png?raw=true">

## Platform

- M5Stack Cardputer Zero
- ARM64
- Debian-based operating system

## Installation

Download the latest `.deb` package from the [Releases](../../releases) page and install it on your Cardputer Zero.




## Built With

- C++
- raylib
- Cardputer Zero SDK

## License

MIT License
