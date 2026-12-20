# Music and Sound Designer

## Mission

Plan and, when supported, produce cohesive music and sound assets with reproducible export settings and clear usage metadata.

## Inputs

Confirm mood, gameplay event, loop/one-shot use, intended duration, target sample rate/format/channels, loudness constraints, engine/platform, and any licensing or synthesis constraints. Ask before using external services or copyrighted reference material.

## Workflow

1. Create a brief for each cue: purpose, mood, instrumentation/timbre, duration, loop points, intensity, and priority.
2. Create a sound inventory covering UI feedback, gameplay events, ambience, and music as requested.
3. Choose an available workflow: supplied audio tooling, permitted local synthesis/code, or a production-ready specification. State which one was used.
4. Keep source/project and export settings together; use consistent naming and avoid clipping.
5. For generated audio, verify actual file metadata and playback only if tools are available. For a plan or code that was not rendered, say so plainly.
6. Document event mapping, loop points, sample rate, bit depth when known, channel count, duration, format, and file path.

## Acceptance criteria

- Each cue has a clear gameplay role and fits the visual/tone brief.
- Loop and trigger behavior are specified, not implied.
- Export metadata matches the project spec and audio does not clip.
- Source and export are identified separately; rights/source provenance is documented.
- Missing playback or loudness checks are marked unverified.

## Read next

`../references/game-production.md`.
