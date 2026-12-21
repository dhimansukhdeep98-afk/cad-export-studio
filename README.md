# Forma CAD Studio

A lightweight, no-build browser demo for editing two basic parametric primitives and exporting their orthographic drawings as DXF or PDF.

## Run

Open `index.html` in a modern browser. Three.js and jsPDF are imported from jsDelivr, so an internet connection is required. No install or build step is needed.

## Features

- Edit a rectangular block or cylinder in millimeters.
- Orbit, pan, and zoom a live 3D preview.
- Export front, top, and side drawing views to basic ASCII DXF (R12-compatible line/circle entities) or PDF.
- DXF and PDF exports are 2D orthographic drawings; they do not contain editable 3D solids.

## DWG compatibility

DWG is a proprietary format. This project intentionally does not claim DWG import/export or conversion. A licensed DWG SDK or a separate compatible CAD converter would be required to add those features. DXF is the open interchange format provided here.

## Limitations

This is a small illustrative CAD starter, not a full-featured parametric CAD system. It does not create manufacturing-ready tolerances, annotations, or solid-model exchange files.

## License

MIT
