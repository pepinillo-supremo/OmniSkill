# Asset specification

> Copy one spec per asset or tightly coupled asset family. Mark unknown values `TBD`; do not infer them silently.

## Identity and purpose

- **Asset ID:** [stable ID, e.g. CHR-PLAYER-IDLE]
- **Name:** [short readable name]
- **Category/owner role:** [sprite, environment, VFX, UI, audio / role]
- **Gameplay purpose:** [what the player should understand or do]
- **Priority/status:** [P0/P1/P2; planned/in progress/review/done/blocked]
- **Dependencies:** [asset IDs or none]
- **Brief/revision:** [path or version]

## Art/audio direction

- **Style/palette:** [established reference and palette; use a coherent default if unset]
- **View/projection/light direction:** [as applicable]
- **Silhouette, value, and contrast requirements:** [specific]
- **Composition/state/direction:** [what must be shown]
- **Accessibility/readability:** [relevant requirements]

## Technical contract

- **Source path/format:** [editable source or reproducible script; mark unsupported if unavailable]
- **Export path/format:** [path and actual expected format]
- **Logical dimensions / frame dimensions:** [pixels]
- **Grid, rows/columns, margin, spacing:** [pixels or not applicable]
- **Pivot/origin:** [x,y from top-left, units]
- **Palette/color mode/alpha:** [requirements]
- **Animation:** [frame order, timing and units, loop, event markers]
- **Audio metadata:** [duration, sample rate, channels, bit depth/codec where relevant]
- **Engine/import target:** [target/version or engine-neutral]

## Acceptance criteria

- [ ] [Measurable content/style requirement]
- [ ] [Dimension, grid, or metadata check]
- [ ] [Format, transparency, or playback requirement]
- [ ] [Source/export or reproducibility requirement]
- [ ] [Integration/consistency requirement]

## Delivery report

- **Files actually produced:** [paths, formats, dimensions/duration]
- **Tools actually used:** [name and version if known; otherwise state not checked]
- **Checks performed and evidence:** [measurements or visual checks and method]
- **Not checked / limitations:** [explicit items]
- **Remaining work / reviewer decision:** [items or none]
