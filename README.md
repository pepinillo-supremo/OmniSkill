# OmniSkill

OmniSkill is a portable, open-source agent skill for planning and producing cohesive 2D pixel-art game assets. It coordinates specialist workflows for sprites, effects, environments, interfaces, audio, production tools, and quality assurance.

The skill is made of plain Markdown: its core workflow does not depend on one model provider, asset editor, game engine, or paid service. A host that supports multiple agents can delegate specialist tasks; a host without delegation can run the same roles sequentially. The platform adapters document the differences instead of promising features a host may not have.

## What it helps produce

- A scoped project brief, art direction, asset list, and production plan.
- Reusable, named source assets and technical specifications—not only descriptive prompts.
- Sprite sheets, animation plans, effects, environment pieces, UI layouts, audio plans, and code-based generation where appropriate.
- A QA report covering requirements, file formats, dimensions, transparency, animation, and delivery completeness.

OmniSkill is an orchestration and instruction set, not an image generator, game engine, or bundled asset library. The agent must state which tools it actually used and must never present a specification or prompt as a finished asset.

## Repository map

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Main workflow, orchestration rules, and handoff contract |
| `agents/` | Role-specific instructions for the Director and seven specialists |
| `references/` | Pixel-art, sprite-sheet, animation, and production standards |
| `templates/` | Reusable project brief and asset specification forms |
| `adapters/` | Host-specific installation and invocation guidance |

## Installation

Choose the adapter for your host and follow its current instructions:

- [Claude](adapters/claude/README.md)
- [ChatGPT / Codex](adapters/chatgpt/README.md)
- [Google Gemini](adapters/gemini/README.md)
- [Cross-platform notes](adapters/README.md)

The portable source of truth is `SKILL.md` plus the adjacent `agents/`, `references/`, and `templates/` directories. Keep that folder structure together when installing. Do not copy only `SKILL.md` if the host will not have access to the supporting files.

## Using OmniSkill

1. Install or provide the repository files to your agent, then invoke OmniSkill or ask the agent to follow `SKILL.md`.
2. Describe the game and intended deliverables. The Director asks only for essential missing decisions, such as target engine, canvas or tile size, art style, output format, and constraints.
3. Review the project brief and asset plan before large-scale production. The Director records assumptions and obtains approval where a choice materially changes scope.
4. Specialists produce real deliverables when capable tools are available; otherwise they provide reproducible source files, scripts, structured specifications, or clearly labeled plans.
5. The QA Tester checks every requested item and reports verified, unverified, and blocked work separately.

For example:

> Use OmniSkill to plan and produce a small 16-bit-style top-down forest demo for a 320×180 game canvas. Use 16×16 tiles, a limited shared palette, and a permissive engine-independent PNG workflow. Start with a brief and asset list; ask me before making consequential assumptions.

## Working principles

- Work in small, reviewable steps and keep the user informed at decision points.
- Treat 8-bit and 16-bit as art-direction targets, not a guarantee of historical hardware constraints.
- Prefer modular, reusable assets and consistent naming, palettes, scale, and pivot conventions.
- Write deliverables into the user-approved project location; do not overwrite existing work without approval.
- Verify available tools before relying on them. If a tool is absent, use a suitable code-based workflow or report the limitation.
- Be explicit about file existence, formats, and checks actually performed.

## Contributing

Contributions to standards, examples, adapters, and templates are welcome. Keep the core provider-neutral, label platform-specific behaviors in the adapters, and ensure instructions distinguish generated source and specifications from rendered assets. There is no build step for this documentation-only project.

## License

OmniSkill is distributed under the MIT License. See [LICENSE](LICENSE).
