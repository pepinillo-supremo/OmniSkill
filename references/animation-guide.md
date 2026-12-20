# Pixel-art animation guide

Animation should communicate gameplay and personality with as few clear frames as practical. A specification is not a rendered or playable animation; identify which deliverable was actually produced.

## Plan before drawing

For each animation, define:

- State and gameplay purpose (idle, walk, attack, hurt, interact, transition).
- Facing direction and whether mirroring is valid.
- Frame count, sequence, duration per frame, loop/one-shot behavior.
- Pivot/origin, ground line, and any intentional per-frame movement.
- Event markers (hit frame, sound cue, invulnerability window) when requested.
- Export layout and metadata format.

Use a compact table:

| Animation | Frames | Timing (ms/frame) | Loop | Pivot | Event |
| --- | ---: | --- | --- | --- | --- |
| `idle` | 2 | 250, 250 | Yes | 8, 15 | — |

Numbers above should come from the project spec, not be copied as defaults.

## Principles

- Preserve recognizable volume, silhouette, ground contact, and pivot.
- Use anticipation, key poses, contact, and recovery where they improve clarity.
- Keep timing readable; vary it intentionally rather than assuming every animation runs at one rate.
- Maintain clothing, equipment, lighting, and palette across frames.
- Use smear/impact frames only when they fit the chosen pixel-art density and can be read at native size.
- Check looping transitions, contact points, and frame-to-frame jitter.
- Avoid unrelated detail changes that flicker during motion.

## Playback and implementation

Document whether timings are milliseconds, frames at a named rate, or engine ticks. Do not mix units. State whether the first frame displays immediately, how a one-shot completes, and whether animation speed can vary. Engine-specific import settings belong in a separate adapter or project note and must be verified against that engine/version.

## QA

Check sequence, timing values, pivot consistency, clipping, transparency, loop seam, direction, and declared event markers. If no playback or image inspection tool is available, mark motion continuity not checked and provide the sheet/metadata evidence that was checked.
