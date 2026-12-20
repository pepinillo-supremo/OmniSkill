# ChatGPT / Codex adapter

ChatGPT product surfaces and Codex skill discovery differ and change over time. Use the installation option that matches the actual host, and verify its current documentation.

## Codex CLI / Codex environments with skills

When the active Codex environment supports folder-based Agent Skills:

1. Place the complete repository under `$CODEX_HOME/skills/omniskill/` (commonly `~/.codex/skills/omniskill/`), preserving `SKILL.md`, `agents/`, `references/`, and `templates/`.
2. Alternatively, place it in a project-local skill directory only if that Codex host currently supports project-level skills.
3. Restart or refresh the session if required by the host, then ask Codex to use OmniSkill.
4. Confirm filesystem permissions and working directory before asking it to create or edit assets.

Example:

> Use OmniSkill in Direct Mode to create a 16-bit-style top-down demo. Choose sensible defaults and start with a useful first asset set in `game-art/`; do not install dependencies or overwrite files without authorization.

## ChatGPT without local skill discovery

Upload or attach `SKILL.md` and relevant supporting files to the conversation or project, or paste their contents into instructions where supported. Tell the model to follow `SKILL.md`. ChatGPT file upload or project knowledge is not the same as a locally installed, automatically discovered Codex skill.

If only a subset can be attached, provide the main skill file and necessary role/reference files. Do not say that the complete repository is loaded unless it is.

## Delegation and tools

Delegate to specialist agents only if the current host exposes a suitable agent/delegation feature. Otherwise perform roles sequentially. Codex with filesystem/runtime access may be able to write source or run scripts; a ChatGPT conversation without those capabilities may provide only code and specifications. Verify actual image/audio tooling before claiming binary assets were generated.
