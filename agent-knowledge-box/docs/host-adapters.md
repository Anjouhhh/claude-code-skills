# Host Adapters

Agent Knowledge Box is provider-neutral. The canonical core is:

- `SKILL.md`
- `references/`
- `examples/`

Host adapters are optional. They help specific agents discover or present the same core instructions, but they are not the product identity.

## Current Adapter

| Adapter | File | Status |
| --- | --- | --- |
| OpenAI/Codex-style metadata | `agents/openai.yaml` | Included; optional. |

## Known Good Installation Targets

| Host | Install target | Status |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/<name>/` or `.claude/skills/<name>/` | Verified. |
| OpenCode | `.opencode/skills/<name>/`, `~/.config/opencode/skills/<name>/`, `.agents/skills/<name>/`, `~/.agents/skills/<name>/`, `.claude/skills/<name>/`, or `~/.claude/skills/<name>/` | Verified. |
| OpenClaw | `<workspace>/skills`, `<workspace>/.agents/skills`, `~/.agents/skills`, or `~/.openclaw/skills` | Verified. |
| OpenAI Codex / OpenAI-style skills | Agent Skills-compatible `SKILL.md` package; exact install target varies by surface | Verified for format; adapter details may vary. |

## Document-Only Bridges

| Host | Bridge | Status |
| --- | --- | --- |
| Cursor | Copy or summarize instructions into `.cursor/rules/*.mdc` or `AGENTS.md` | Verified for rule mechanism; no direct `SKILL.md` support verified. |
| Gemini CLI | Reference or import instructions from `GEMINI.md`, or create a custom command prompt | Verified for context/custom commands; no direct `SKILL.md` support verified. |
| Hermes | Place the skill in the host's skills folder if using a Hermes distribution with Agent Skills support | Likely; verify against the exact Hermes distribution. |
| Generic terminal/chat agents | Ask the agent to read `SKILL.md` and relevant references before acting | Likely. |

Do not add new adapter files until the target host format and invocation behavior are verified.
