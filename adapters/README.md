# Platform adapters

OmniSkill's portable source is `SKILL.md` with its neighboring `agents/`, `references/`, and `templates/` directories. A host needs access to those files for the complete workflow. Platform products change; verify the host's current documentation and capabilities before promising automatic discovery or multi-agent features.

## Choose an adapter

- [Claude](claude/README.md) — install as a Claude skill when the active product/runtime supports skills.
- [ChatGPT / Codex](chatgpt/README.md) — instructions for Codex skill folders and ChatGPT file/project workflows.
- [Google Gemini](gemini/README.md) — instructions for Gemini CLI/project context and explicit file-based invocation.

## Portability rules

- Keep skill content and technical standards provider-neutral.
- Treat each adapter as installation guidance, not a guarantee that every product surface loads skills automatically.
- Multi-agent delegation is optional. If unavailable, execute specialist roles sequentially and say so.
- Asset generation requires a capable tool. Otherwise provide source code/specifications and clearly identify unproduced outputs.
- Do not send project files to external tools or services without user authorization.

When contributing an adapter, include exact supported file placement, a clear manual fallback, invocation guidance, and any limitations that affect delegation or file access.
