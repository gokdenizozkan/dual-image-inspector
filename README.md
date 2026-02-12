# Dual Image Inspector

Compare two images in your browser. Paste one into each view, then pan/zoom (optionally mirrored). Everything stays local: no server and no uploads.

## Features

- Paste images from your clipboard into View 1 / View 2
- Pan and zoom each image
- Mirror Actions mode to move both views together
- Switch between Side-by-Side and Vertical layout
- No build step, no CDN, works offline
- Muvazin theme (Okabe-Ito inspired palette)

## Quick start

1. Clone the repo or download it as a ZIP (keep the `sakura/` folder next to `index.html`).
2. Open `index.html` in a modern browser.
3. Click a view and paste an image (`Ctrl+V` / `Cmd+V`).
4. Wheel to zoom, drag to pan. Use **Mirror Actions** if you want both views to move together.

## Files

- `index.html`: semantic HTML + vanilla JS
- `sakura/sakura.css`: vendored [sakura.css](https://github.com/oxalorg/sakura) defaults
- `muvazin.css`: custom theme

## Customization

Edit `muvazin.css`.

## License

MIT. See `LICENSE`.
