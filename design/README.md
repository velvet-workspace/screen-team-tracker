# Screen Team Tracker design

## Current reference — Velvet Flow 14

The current editable FigCraft source is `screen-tracker-flow14.figcraft`.

- Frames 01–05: mobile workflow at 390 × 844.
- Frame 06: desktop work view at 1440 × 1060, with the two-column counter/summary layout.
- PNG previews are in `previews/`.
- Authored and rendered with FigCraft CLI 0.20.0 on Chris.
- The design follows the latest Velvet Flow 14 system: neutral paper/surface palette, lavender/sage/clay/blue domain accents, rounded panels, subtle borders, and Rubik typography.

## Implementation

The live application is implemented in `../docs/index.html`. The FigCraft file is its editable visual reference; it is not a separate application and does not change the data model.

The previous `screen-tracker-polish.figcraft` is retained as the earlier visual iteration.

## Fonts

Rubik Hebrew and Latin subsets are bundled under `../docs/assets/fonts/` from Google Fonts. Attribution and the full SIL Open Font License 1.1 are included in `../docs/assets/fonts/LICENSES.md`. Sinhala uses the platform's Sinhala-capable system font.
