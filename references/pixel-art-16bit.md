# 16-bit-style pixel-art guide

“16-bit” is a visual direction rather than a fixed resolution, palette count, or guarantee of compatibility with any particular console. Historical capabilities differed across devices and modes. Emulate a named system only when the brief supplies a specific technical target and reliable constraints.

## Visual goals

- Support richer forms, color ramps, selective highlights, and controlled material texture while preserving crisp pixel clusters.
- Maintain a clear silhouette and value hierarchy at native resolution.
- Use hue shifts to distinguish light, shadow, and materials; avoid adding colors without improving readability.
- Keep the chosen perspective, light direction, outline treatment, and cluster scale consistent across the set.
- Let UI, character, and environment detail share a coherent density rather than treating “more colors” as “more detail everywhere.”

## Practical starting ranges

Starting recommendations only; agree final values in the brief:

- Character height: often 24–64 logical pixels, adjusted for camera and gameplay scale.
- Tile grid: often 16×16 or 32×32 logical pixels.
- Palette: begin around 12–32 colors for an asset family, with deliberate ramps; there is no universal 16-bit palette size.
- Material ramps: commonly 3–5 useful values per material, with selective hue shifts and highlights.

Use the smallest dimensions and palette that preserve the desired detail. For smooth presentation, upscale by integer multiples and retain nearest-neighbor sampling.

## Color and texture

- Define palette ramps for skin, foliage, stone, metal, UI, and other recurring materials.
- Separate foreground and background through value, saturation, hue, or outline—not detail alone.
- Add texture in directional or shape-following clusters; avoid random speckling.
- Apply consistent light direction and reserve highlights for meaningful forms.
- Use ramps consistently between sprites, environments, VFX, and UI.

## Export and review

Use lossless PNG for pixel-art exports unless the project requires another format. Preserve editable sources and palette definitions where possible. Inspect at native size, on representative backgrounds, and at intended integer scale. Record dimensions, palette conventions, transparency, and whether the goal is a stylistic reference or a named-system emulation.
