# Claude adapter

Claude product surfaces and skill support can change. Confirm the current Claude documentation for your product and account before relying on automatic discovery or tool access.

## Install as a Claude skill

When the active Claude environment supports folder-based skills:

1. Copy or clone the complete OmniSkill repository into a skill directory named `omniskill` (or another host-compliant skill name), preserving `SKILL.md`, `agents/`, `references/`, and `templates/`.
2. In Claude Code, a typical personal location is `~/.claude/skills/omniskill/`. For a project-only installation, use the project's supported `.claude/skills/omniskill/` location. Confirm the current Claude Code documentation for exact discovery rules.
3. Start or refresh the session as required by the host, then ask Claude to use the OmniSkill skill.
4. Ensure the session can read supporting files and has write access only to the project location you approve.

Example request:

> Use OmniSkill in Direct Mode to make a small 8-bit-style platformer asset set. Choose sensible defaults, state important assumptions briefly, and begin producing. Do not overwrite files or use external services without authorization.

## If folder skills are unavailable

Attach or paste `SKILL.md` and the relevant agent/reference/template files into the conversation or project knowledge area. Keep their paths clear. If the context cannot include every file, include the main workflow and only the relevant references; do not claim the omitted role guides are available.

## Delegation and tools

Use specialist subagents only if the active Claude product explicitly provides them. Otherwise simulate roles sequentially. Check current file, image, and other tool capabilities before promising deliverables; Claude chat access alone does not guarantee image editing, audio rendering, or filesystem writes.
