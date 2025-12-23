# SVG Glitch Effect Editor

A browser-based tool for applying customizable glitch effects to SVG logos and graphics.

![Glitch Effect Demo](https://img.shields.io/badge/Effect-Glitch%20Art-ff0040)

## Features

### 🎨 Visual Effects
- **RGB Channel Splitting** — Separate red, cyan, green, and blue channels with customizable offset
- **Horizontal Slice Glitching** — Cut the image into slices that shift independently
- **CRT Scan Lines** — Retro monitor scan line overlay
- **Screen Flicker** — CRT-style flicker effect
- **Noise Overlay** — Adjustable grain/static noise

### 🎛️ Full Control Panel
- **Background & Tile Colors** — Customize page and logo frame colors
- **Glitch Intensity & Speed** — Control how aggressive and fast the effect runs
- **RGB Split Settings** — X/Y offset, frequency, and mode (Red/Cyan, Red/Blue, or full RGB)
- **Slice Settings** — Count, offset distance, and trigger frequency
- **Scan Line Settings** — Opacity, line size, and flicker speed

### 📥 Import/Export
- Paste custom SVG code to apply effects to any logo
- Reset to default SVG
- Export as PNG

## Usage

1. Open `index.html` in a modern web browser
2. Use the floating settings panel on the right to adjust effects
3. Paste your own SVG code in the "Custom SVG" section
4. Click "Download PNG" to export your glitched logo

## Controls

| Section | Controls |
|---------|----------|
| **Colors** | Background color, Tile background color |
| **Main Effect** | Enable/disable, Intensity (0-100), Speed (0.1-5x) |
| **RGB Split** | Enable/disable, X offset, Y offset, Frequency, Mode |
| **Slice Effect** | Enable/disable, Slice count, Offset distance, Frequency |
| **Scan Lines** | Enable/disable, Opacity, Line size, Flicker speed |
| **Extra** | CRT Flicker toggle, Noise amount |

## Browser Support

Works in modern browsers that support:
- CSS `mix-blend-mode`
- SVG filters
- CSS custom properties
- Canvas API

Tested in Chrome, Firefox, Edge, and Safari.

## License

MIT License - Feel free to use and modify for your projects.

