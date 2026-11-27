# Lepidoptera Terminal

<p align="center">
  <img src="assets/demo.gif" alt="A monarch butterfly drawn in 0s and 1s, flapping its wings in 3D" width="720">
</p>

Real-time 3D butterflies rendered entirely in ASCII characters, in the browser. No libraries, no build step: one HTML file.

## Features

- **3D rendering in text**: each butterfly is a lit point cloud projected into a character grid with a depth buffer. Brightness picks the glyph.
- **Natural flight**: wing beats with hindwings lagging the forewings, occasional glides, banking turns and body bob.
- **Six species**: Monarch, Blue Morpho, Luna Moth, Tiger Swallowtail, Glasswing and Aurora (a fantasy species). Each has its own wing shape and pattern. The Morpho's blue shifts with viewing angle, like real structural color.
- **Interactive**: drag to orbit, scroll to zoom, click to release more butterflies, or turn on follow mode and they chase your cursor.
- **Glyph sets**: classic, dense, binary and blocks, in color or monochrome.
- **Copy frame**: copies the current frame as plain text, ready to paste anywhere.

## Run it

Open `index.html` in any modern browser. That's it.

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit the camera |
| Scroll | Zoom |
| Click | Release a butterfly |
| `1`–`7` | Switch species |
| `Space` | Pause |
| `C` | Toggle color |
| `F` | Toggle follow cursor |
| `G` | Cycle glyph set |
