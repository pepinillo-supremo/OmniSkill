# Google Gemini adapter

Gemini CLI, Gemini web experiences, and other Google products can expose different file, extension, and delegation capabilities. Check current documentation for the exact product/version in use. Do not assume that a folder named `skills` is automatically discovered.

## Gemini CLI or project workspace

If the active Gemini CLI environment can read project files:

1. Keep the complete OmniSkill repository in the workspace or a stable location the session can read, preserving `SKILL.md`, `agents/`, `references/`, and `templates/`.
2. Explicitly instruct Gemini to read and follow `SKILL.md` and the relevant neighboring files. If the host uses a project context file such as `GEMINI.md`, add a short pointer to the installed OmniSkill path rather than duplicating the full skill.
3. Confirm that the current CLI supports the requested file writes, tools, and any extension mechanism before relying on them.
4. Use the requested output directory or a safe, non-destructive default; avoid overwriting existing project work.

Example:

> Read `path/to/OmniSkill/SKILL.md` and its relevant references. Follow Direct Mode to start creating a 16-bit-style UI and sprite set in `game-art/`, choosing sensible defaults. Do not overwrite existing files.

## Gemini web or a host without workspace access

Attach or provide `SKILL.md` and relevant supporting files in the conversation/project context. If the product cannot retain the full directory structure, provide the needed contents explicitly. A conversational prompt alone does not grant filesystem access or automatically load adjacent references.

## Delegation and tools

Use delegated specialists only if the current Gemini host explicitly offers a suitable feature. Otherwise simulate each role sequentially. Confirm image/audio generation and local file capabilities before using them; when unavailable, deliver reproducible code or specifications and mark binary assets unproduced.
