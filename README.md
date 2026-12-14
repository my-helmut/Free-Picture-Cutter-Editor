# Free Picture Cutter Editor

[English](README.md) | [Deutsch](README.de.md) | [Ελληνικά](README.el.md)

A freehand image cropping editor that runs entirely in the browser. Draw a selection around the part of an image you want to keep, crop it, and export it locally — no uploads and no server.

## Features

### Selection modes

- **Rectangle (default)** — drag a rectangular selection, move or resize it with the handles, hold `Shift` for a square, or use **Select all** to select the whole image.
- **Freehand** — hold the mouse button and draw freely around the subject.
- **Polygon** — click to add corners; click the starting point or double-click to close the shape.

### Canvas & navigation

- Zoom with the mouse wheel, the zoom slider, the +/− buttons, or reset it to 100%.
- Pan by holding `Space` and dragging, or with the middle mouse button. This works in every mode.
- **Move image** toggle: in every selection mode, dragging moves the photo instead of creating or changing a selection. One-finger touch dragging is supported too.
- Toolbar actions use larger icons with localized hover tooltips and accessible labels to stay compact in every language.
- **Undo Move** and **Clear** for the current selection.

### Crop settings

- **Settings** opens a modal with feathering, export background, and auto-trim; changes take effect immediately.
- **Straighten** sits next to the zoom control in the toolbar; both compact sliders stack vertically on small screens. Its localized tooltip explains the keyboard control: click the icon to focus the slider, then use Left/Right arrows for 1° steps. The active control is highlighted. Rotate from **−45° to +45°** before cropping. Rotation always uses the original image to avoid repeated resampling; changing the angle resets the current selection and undo history. After rotating, **Save** can export the entire changed image without requiring a selection.
- **Edge feathering** — soften the edges from 0 to 20 px.
- **Auto-trim transparent bounds** — available in Freehand and Polygon modes, enabled by default.
- **Export background** — Transparent, White or Black. Applied when the cropped image is exported.

### Export

- **Save** is always available once an image is loaded. Clicking it automatically creates a full-resolution crop from the current selection and settings. A valid closed selection is required.
- **Save** then opens a modal with an editable file name and a choice of export format: **PNG**, **JPG** or **WebP**. **OK** starts the export, while **Cancel** closes the dialog without saving and discards unconfirmed edits.
- The export format is preselected based on the original image:
  - JPG → JPG
  - PNG → PNG
  - WebP → WebP
  - Other formats (e.g. SVG, GIF, BMP, AVIF) → PNG to preserve transparency.
- **OK** opens the browser's native Save As dialog when supported. Browsers without the File System Access API fall back to a normal download into the Downloads folder. Cancelling either dialog does not export a file.
- If the original image can contain transparency (e.g. PNG, WebP, SVG, GIF) and JPG is selected for export, a confirmation warns that transparent areas will be filled with white or the selected background color.
- English, German and Greek user interface.
- A localized info dialog highlights the README for the selected language and links equally to this project and billys149's original repository.

## Getting started

No build step or installation is required:

1. Open `index.html` in a modern browser.
2. Drag and drop an image onto the drop zone, or click **Choose File**.
3. Pick a selection mode and draw around the area you want to keep.
4. Open **Settings** to adjust feathering, the export background, or auto-trim.
5. Click **Save** to crop the current selection automatically and open the Save dialog.
6. Choose the file name and format, then click **OK**, or use **Cancel** to return without exporting.

The page loads Tailwind CSS, the Inter font and Lucide icons from CDNs, so an internet connection is needed for the full styling and icons.

## Browser support

- Modern versions of Chrome, Edge, Firefox and Safari.
- The native Save As dialog uses the File System Access API and is available in Chromium-based browsers. Other browsers use the download fallback.
- Supported export formats depend on the browser's canvas encoder (PNG, JPG and WebP are supported by current browsers).

## Tech stack

- Single-file HTML, CSS and JavaScript
- Tailwind CSS (CDN)
- Lucide icons
- Canvas API for cropping, feathering, transparency and export

## Project structure

- `index.html` — the complete application (UI, styles and logic)
- `favicon.svg` — the app icon and browser favicon
- `README.md` — English documentation
- `README.de.md` — German documentation
- `README.el.md` — Greek documentation
