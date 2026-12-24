# Host Adapter Research

Research date: 2026-04-29

Scope: identify realistic host adapters or installation targets for Agent Knowledge Box without adding unverified adapter files.

Core package remains:

- `SKILL.md`
- `references/`
- `examples/`
- Optional host metadata under `agents/`

Plain Markdown / Obsidian-compatible output is the common denominator. Obsidian is not required.

## Summary Recommendations

| Host | Confidence | Recommendation |
| --- | --- | --- |
| Claude Code | verified | Document installation; `SKILL.md` works as-is. |
| OpenCode | verified | Document installation; `SKILL.md` works as-is. |
| OpenClaw | verified | Document installation; `SKILL.md` works as-is. |
| OpenAI Codex / OpenAI-style skills | verified for Agent Skills format; likely for current `agents/openai.yaml` metadata | Keep `agents/openai.yaml`; document as optional host adapter; defer additional config. |
| Cursor | verified for Rules / AGENTS.md; no direct `SKILL.md` skill mechanism verified | Document rule/AGENTS.md use; defer dedicated adapter. |
| Gemini CLI | verified for `GEMINI.md` context and custom commands; no direct `SKILL.md` skill mechanism verified | Document context-file bridge; defer dedicated adapter. |
| Hermes | likely to verified depending on source used | Document cautiously; `SKILL.md` likely works; defer dedicated adapter until upstream docs are confirmed. |
| Generic terminal/chat agents | likely | Document prompt-file/manual-read use; no adapter needed. |

## OpenAI Codex / OpenAI-Style Skill Hosts

1. Real skill/plugin/instruction mechanism: yes. OpenAI documents Agent Skills as folders containing `SKILL.md` plus optional resources, and Codex product pages describe skills as reusable playbooks.
2. Install location: public OpenAI docs confirm the format but do not clearly document a universal local filesystem install path for every Codex surface. Codex also supports `AGENTS.md` for repo instructions.
3. File format: `SKILL.md` with metadata and Markdown instructions; optional supporting resources. `AGENTS.md` is plain Markdown for project instructions.
4. Frontmatter: yes for skills, via `SKILL.md` metadata.
5. Invocation: Codex can use skills based on task relevance; OpenAI pages also describe explicit skill usage in supported surfaces.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: yes for Agent Skills-compatible hosts.
7. Dedicated adapter needed: already has `agents/openai.yaml` as optional metadata. Do not add more until official install-path docs are stable.
8. Confidence: verified for skill format and Codex skill support; likely for local adapter metadata conventions.
9. Sources:
   - OpenAI Academy, "Skills": https://academy.openai.com/public/resources/skills
   - OpenAI, "From model to agent..." agent skills section: https://openai.com/index/equip-responses-api-computer-environment
   - OpenAI Codex product page: https://openai.com/codex
   - OpenAI, "Unrolling the Codex agent loop" for `AGENTS.md`: https://openai.com/index/unrolling-the-codex-agent-loop/
10. Recommendation: keep `agents/openai.yaml`; document it as optional; do not add additional Codex-specific files yet.

## Claude Code

1. Real skill/plugin/instruction mechanism: yes. Claude Code supports Agent Skills.
2. Install location: personal skills in `~/.claude/skills/`; project skills in `.claude/skills/`; plugin skills can bundle skills.
3. File format: skill directory containing `SKILL.md`; optional supporting files.
4. Frontmatter: yes. `SKILL.md` uses YAML frontmatter with `name` and `description`.
5. Invocation: Claude can discover matching skills automatically; users can also ask Claude to use a skill.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: yes.
7. Dedicated adapter needed: no. A copy/symlink into a Claude skill directory is sufficient.
8. Confidence: verified.
9. Source: https://docs.claude.com/en/docs/claude-code/skills
10. Recommendation: document installation only; do not add a Claude-specific adapter file.

## OpenCode

1. Real skill/plugin/instruction mechanism: yes. OpenCode has Agent Skills.
2. Install location: `.opencode/skills/<name>/SKILL.md`, `~/.config/opencode/skills/<name>/SKILL.md`, `.claude/skills/<name>/SKILL.md`, `~/.claude/skills/<name>/SKILL.md`, `.agents/skills/<name>/SKILL.md`, and `~/.agents/skills/<name>/SKILL.md`.
3. File format: skill directory with `SKILL.md`.
4. Frontmatter: yes, Agent Skills-style metadata.
5. Invocation: loaded on demand through OpenCode's native `skill` tool.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: yes.
7. Dedicated adapter needed: no.
8. Confidence: verified.
9. Source: https://opencode.ai/docs/skills
10. Recommendation: document supported paths; no adapter file needed.

## Cursor

1. Real skill/plugin/instruction mechanism: yes, but not a direct `SKILL.md` skill system in the verified docs. Cursor supports Project Rules, User Rules, `AGENTS.md`, and legacy `.cursorrules`.
2. Install location: Project Rules live in `.cursor/rules`; `AGENTS.md` can live in the repository; User Rules are configured in Cursor settings.
3. File format: Project Rules use `.mdc`; `AGENTS.md` is Markdown; User Rules are plain text.
4. Frontmatter: Cursor Project Rules use MDC metadata; `AGENTS.md` has no strict frontmatter requirement.
5. Invocation: rules can be always applied, auto-attached, or agent-requested. `AGENTS.md` is a simple Markdown instruction path.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: not verified. Cursor can likely use the content if copied into a rule or referenced by `AGENTS.md`.
7. Dedicated adapter needed: possibly a `.cursor/rules/agent-knowledge-box.mdc` file, but do not create until desired and verified against Cursor's current MDC metadata.
8. Confidence: verified for Cursor Rules and `AGENTS.md`; speculative for direct `SKILL.md`.
9. Source: https://docs.cursor.com/context/rules
10. Recommendation: document a rule/AGENTS.md bridge; defer dedicated adapter.

## OpenClaw

1. Real skill/plugin/instruction mechanism: yes. OpenClaw uses AgentSkills-compatible skill folders.
2. Install location: docs list bundled skills, `~/.openclaw/skills`, `~/.agents/skills`, `<workspace>/.agents/skills`, and `<workspace>/skills`, with precedence rules.
3. File format: directory containing `SKILL.md`.
4. Frontmatter: yes. `SKILL.md` must include at least `name` and `description`.
5. Invocation: skills are eligible based on loaded skill snapshots and can be controlled by agent allowlists.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: yes.
7. Dedicated adapter needed: no.
8. Confidence: verified.
9. Sources:
   - https://docs.openclaw.ai/tools/skills
   - https://docs.openclaw.ai/skills
10. Recommendation: document install paths; no adapter file needed.

## Gemini CLI

1. Real skill/plugin/instruction mechanism: yes for context files and custom commands, not verified for `SKILL.md` skills.
2. Install location: `~/.gemini/GEMINI.md` for global context; `GEMINI.md` in project/workspace hierarchy; custom commands in `~/.gemini/commands/` or `<project>/.gemini/commands/`.
3. File format: Markdown context files; custom command files.
4. Frontmatter: not required for `GEMINI.md`; docs focus on Markdown content and imports.
5. Invocation: `GEMINI.md` context is loaded into model context; custom commands provide reusable prompt shortcuts.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: not directly verified. The content can be bridged by importing or summarizing instructions in `GEMINI.md`.
7. Dedicated adapter needed: maybe `GEMINI.md` or `.gemini/commands/agent-knowledge-box.md`, but defer until a minimal adapter pattern is chosen.
8. Confidence: verified for context/custom-command mechanisms; speculative for direct `SKILL.md`.
9. Sources:
   - https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html
   - https://google-gemini.github.io/gemini-cli/docs/cli/custom-commands.html
10. Recommendation: document bridge usage; do not add adapter files yet.

## Hermes

1. Real skill/plugin/instruction mechanism: likely yes. Public Hermes-oriented docs describe `SKILL.md` skills and slash-command invocation.
2. Install location: sources cite `~/.hermes/skills/` and project `skills/`; some docs also mention external/shared skill directories.
3. File format: `SKILL.md` with frontmatter and Markdown instructions.
4. Frontmatter: likely yes.
5. Invocation: sources describe automatic slash command registration and contextual skill loading.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: likely yes.
7. Dedicated adapter needed: no, if the host supports Agent Skills as documented.
8. Confidence: likely. Treat as verified only after confirming upstream official docs for the exact Hermes distribution being targeted.
9. Sources:
   - https://hermes-agent.nousresearch.com/docs/guides/work-with-skills
   - https://hermes-agent.ai/blog/hermes-agent-skills-guide
10. Recommendation: document as likely supported; defer adapter.

## Generic Terminal / Chat Agents

1. Real skill/plugin/instruction mechanism: varies.
2. Install location: none universal. Users can keep `SKILL.md`, `README.md`, or a prompt file in a project docs folder.
3. File format: plain Markdown works broadly.
4. Frontmatter: not universally supported.
5. Invocation: ask the agent to read `SKILL.md` and the relevant references before acting.
6. Can Agent Knowledge Box work as-is through `SKILL.md`: yes if the agent can read Markdown files and follow instructions.
7. Dedicated adapter needed: no.
8. Confidence: likely.
9. Source notes: based on the plain-Markdown nature of the package and common agent file-reading workflows; no universal host standard.
10. Recommendation: document manual prompt usage.

## Adapter Implementation Priority

1. Keep current `agents/openai.yaml` as the only adapter file for now.
2. Add `agents/README.md` to explain optional host adapters.
3. Document verified install targets in user-facing docs.
4. Defer Cursor, Gemini CLI, and Hermes-specific adapter files until each minimal file format is tested against the target host.
5. Consider an `AGENTS.md` bridge later because it is broadly supported across coding agents, but only after deciding whether the public repo should ship host bridges or remain a pure skill package.
