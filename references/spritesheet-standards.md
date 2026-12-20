# Sprite sheet standards

Use a sheet only when it is a useful delivery or import format. Individual frames, an editable layered source, or structured metadata may be better for a project. Agree the exact schema with the target engine before generating engine-specific metadata.

## Sheet contract

Every sheet spec should record:

- Asset ID and filename.
- Image format, color mode, alpha policy, width, and height.
- Frame width/height and grid rows/columns, or explicit per-frame rectangles.
- Frame order and state/direction mapping.
- Padding between cells and outer margin; specify whether the exporter trims.
- Pivot/origin per frame or animation; define coordinate origin (top-left) and units.
- Logical scale, palette reference, and intended integer display scale.
- Animation names, duration per frame, loop/one-shot behavior, and event markers if used.
- Editable source path and export path.

## Grid sheets

For fixed cells with width `W`, height `H`, margins `Mx`, `My`, gaps `Gx`, `Gy`, columns `C`, and rows `R`, the expected sheet size is:

```text
sheet_width  = 2*Mx + C*W + (C-1)*Gx
sheet_height = 2*My + R*H + (R-1)*Gy
```

Use this equation to check the export. State whether empty cells are permitted. Avoid relying on automatic trimming when consistent pivots or engine import geometry matter.

## Frame layout and naming

- Keep frames in a documented order; use row-per-animation or explicit metadata, never an undocumented mixture.
- Keep frame dimensions and character pivot stable unless the target importer supports per-frame bounds and the spec defines them.
- Name source files with a stable asset ID and state, for example `chr_hero_walk_e.png`.
- Use transparent pixels for empty space; document any matte/background.
- Record each animation's frame count and timing even when all frames share one default duration.

## Metadata example

This provider- and engine-neutral JSON illustrates useful fields; it is not an engine import schema:

```json
{
  "asset_id": "CHR-HERO-WALK-E",
  "image": "chr_hero_walk_e.png",
  "image_size": [96, 24],
  "frame_size": [24, 24],
  "grid": {"columns": 4, "rows": 1, "margin": [0, 0], "spacing": [0, 0]},
  "frames": ["walk_01", "walk_02", "walk_03", "walk_04"],
  "pivot": [12, 21],
  "duration_ms": [120, 120, 120, 120],
  "loop": true,
  "origin": "top-left"
}
```

Adapt and validate against the real target tool's specification before integration.

## QA checks

Measure actual image dimensions; confirm they match the grid equation. Verify frame bounds do not overlap or leave unintended gaps. Check alpha, cell alignment, pivot, frame count, ordering, naming, and metadata. Report the method and any unverified visual or engine-specific behavior.
