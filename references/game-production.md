# Game-art production guide

## Small, reviewable stages

1. **Discover:** infer game concept, view, art direction, constraints, scope, deliverables, and output location from context; ask only about genuine blockers or product-defining ambiguity.
2. **Brief:** record requirements, open decisions, assumptions, reference vocabulary, and a useful first milestone. A brief is a coordination aid, not a prerequisite to production.
3. **Contract:** choose a coherent scale/grid, palette, naming, pivots, source/export policy, formats, and acceptance criteria; seek user input only for major consequential decisions.
4. **Prototype:** create one representative asset or low-cost sample. Offer review where useful, but do not make review a gate unless requested or needed to avoid costly rework.
5. **Produce:** work in dependency order; delegate independent tasks only after shared decisions are stable.
6. **Integrate:** assemble source and exports, verify consistency, document intended engine handoff.
7. **QA and hand off:** report actual files, measured checks, limitations, and next steps.

## Asset inventory

Use stable IDs and track status with explicit values such as `planned`, `in_progress`, `needs_review`, `done`, and `blocked`. An inventory row should include asset ID, description, owner role, dependencies, priority, output path, spec link, and status. Mark a task done only when the requested artifact exists and its acceptance checks have been addressed.

## Naming and folders

Prefer lowercase `snake_case` filenames and readable asset IDs, for example:

```text
CHR-PLAYER-IDLE
chr_player_idle.png
chr_player_idle.source.aseprite
```

Do not promise a source format that the available tools cannot create. Keep brief/specs, editable sources, final exports, scripts, and QA reports separate. Follow an existing project layout rather than imposing a new one.

## Reproducibility and tool use

- Record tool name/version when directly observable and relevant.
- Document commands, inputs, outputs, and dependencies for scripts.
- Ask before installing dependencies, transmitting user data, accessing a paid service, or replacing existing files.
- Fail visibly on invalid inputs or missing tools; do not create a success-shaped empty output.
- Keep temporary files out of final exports unless needed to reproduce them.

## Licensing and references

Use clear source/provenance notes by default and ask only when the user's licensing or attribution requirements materially affect the deliverable. Do not copy a commercial game's sprites, logos, music, or distinctive character designs. Use references for broad direction and describe the intended qualities. Record licenses or attribution for third-party fonts, samples, tools, or source assets when applicable. Do not claim all generated output is automatically exclusive or rights-cleared.

## Review and handoff

Review visual choices at native scale and intended presentation scale. Brief, style/technical contract, sample, integration, and QA are production stages, not mandatory user-approval gates. Specialists coordinate internally; ask for user input only on a major decision, genuine blocker, explicit review request, or required authorization. Handoff a file inventory with format and dimensions/duration, source/export relationships, reproducible commands where applicable, test evidence, unverified items, and blockers.
