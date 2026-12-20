# 8-bit-style pixel-art guide

“8-bit” is a broad visual reference, not a universal technical specification. Historical machines varied in resolution, palette, display, and graphics capability. Do not claim hardware accuracy unless a specific target and its documented limits are part of the brief.

## Visual goals

- Use strong silhouettes and a small number of deliberate color/value clusters.
- Favor high-contrast shapes, simple shading, and restrained texture.
- Make characters and interactive objects recognizable at their native logical size.
- Keep detail subordinate to silhouette; remove single-pixel noise that does not clarify form or motion.
- Use a deliberately limited palette as an art-direction choice. State palette size and role colors rather than implying an assumed system limit.

## Practical starting ranges

These are recommendations, not hard requirements:

- Character height: often 8–24 logical pixels for compact designs, larger when gameplay readability requires it.
- Tile grid: often 8×8 or 16×16 logical pixels.
- Palette: start with roughly 4–16 colors for a compact asset family, including outline and transparency conventions; expand only with a reason.
- Shading: one base and one or two value steps per material are usually enough at small scale.

Agree on actual values in the asset spec. Use integer scaling for presentation (for example, 3× or 4×); avoid non-integer scaling that blurs hard edges.

## Pixel and palette discipline

- Choose a light direction and apply it consistently.
- Cluster pixels into readable shapes; avoid noisy checkerboarding unless it communicates texture.
- Use palette ramps with purposeful hue/value changes, not merely uniform darkening.
- Reserve the strongest contrast for the player, focal objects, and interaction cues.
- If outlines are used, make their thickness and color consistent and avoid outlining every internal detail.
- Preserve transparency explicitly and avoid accidental antialiasing or semitransparent fringe pixels.

## Export and review

Prefer lossless PNG for raster delivery and preserve a source or palette file when practical. Inspect at 100% logical size and at intended integer-scaled size. Review over both light and dark backgrounds when transparency matters. Record logical dimensions, palette, integer scale recommendation, and whether the style targets a named historical system or only evokes one.
