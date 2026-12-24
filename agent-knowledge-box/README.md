# Agent Knowledge Box

**Portable project memory for multi-agent development.**

Agent Knowledge Box (**知识盒子**) helps CLI agents, IDE agents, chat agents, terminal agents, coding assistants, and multi-agent workflows maintain a provenance-preserving Markdown knowledge layer for long-running AI-assisted projects.

It is plain Markdown first. The output is Obsidian-compatible, but Obsidian is optional and not required.

## Why This Exists

AI coding and vibe coding make projects grow faster than context windows. After enough sessions, every new agent has to reconstruct a huge resume context from scattered plans, reports, prompts, logs, diffs, failures, and half-remembered decisions.

Agent Knowledge Box turns selected project artifacts into a durable handoff layer so future agents can resume from verified decisions, source maps, failures, open questions, and current project state.

Inspired by Andrej Karpathy's LLM Wiki pattern, this project keeps raw sources as the source of truth and maintains an agent-derived knowledge layer on top. The focus here is multi-agent project handoff and provenance.

## Quick Start

Use this as a prompt with a compatible agent client:

```text
Use Agent Knowledge Box in dry_run mode on reports/result.md and target wiki/.
Read only the selected source. Do not write files. Propose pages, claims, provenance, source-map entries, and open questions.
```

If the dry run looks right, run a scoped write pass:

```text
Use Agent Knowledge Box in backfill mode on reports/result.md and target wiki/.
Treat the source as immutable. Write only under the target wiki. Preserve provenance for every substantive claim.
```

There is no standalone executable installed by this package. Invocation snippets are prompts for compatible agent clients, not terminal commands.

## Install / Copy Into Your Agent

Agent Knowledge Box is the product. Host-specific files are adapters.

- `SKILL.md` is the portable skill instruction file.
- `agents/openai.yaml` is an optional OpenAI/Codex-style host adapter, not the canonical interface.
- Other hosts can use the same package through their own skill, plugin, prompt, or local-instruction mechanism.

Common local targets:

```text
~/.agents/skills/obsidian-wiki-maintainer/
.agents/skills/obsidian-wiki-maintainer/
~/.claude/skills/obsidian-wiki-maintainer/
```

The skill identifier remains `obsidian-wiki-maintainer` for host compatibility, while the public project name is Agent Knowledge Box.

## See It Work

Before handoff:

```text
The next agent receives a long prompt: project goal, old decisions, failed attempts, test status, open questions, and links to scattered files.
```

After Agent Knowledge Box:

```text
The next agent reads:
- wiki/index.md for navigation
- wiki/source_map.md for source coverage
- wiki/decision_log.md for decisions
- wiki/open_questions.md for unresolved work
- project/concept/result pages with provenance beside each claim
```

Try the synthetic toy vault:

```text
Use Agent Knowledge Box in dry_run mode with source=examples/toy-vault/sources/project-plan.md and target=examples/toy-vault/wiki/.
```

Then backfill one source:

```text
Use Agent Knowledge Box in backfill mode with source=examples/toy-vault/sources/validation-report.md and target=examples/toy-vault/wiki/.
```

After backfill creates derived wiki files such as `source_map.md`, audit them:

```text
Use Agent Knowledge Box in audit_only mode with source=examples/toy-vault/wiki/source_map.md and target=examples/toy-vault/wiki/.
```

## The Handoff Loop

```text
Source -> Extract -> Link -> Verify -> Handoff -> Resume
```

- Source: Select raw plans, reports, prompts, logs, diffs, results, or summaries.
- Extract: Pull out stable facts, decisions, failures, TODOs, open questions, and constraints.
- Link: Create modular Markdown pages with `[[double-bracket links]]`.
- Verify: Attach provenance and mark verification status.
- Handoff: Maintain indexes, source maps, decision logs, and maintenance logs.
- Resume: Future agents start from the knowledge layer instead of reconstructing context from scratch.

## Modes

- `dry_run`: Inspect selected sources and propose knowledge-layer changes without writing.
- `backfill`: Ingest explicitly selected legacy sources into the derived Markdown layer.
- `incremental_update`: Update the knowledge layer after new files are produced.
- `audit_only`: Check provenance, broken links, unsupported claims, and source-map coverage without ingesting new claims.

## Works With Different Agents

Agent Knowledge Box is provider-neutral. Codex/OpenAI, Claude Code, Hermes, Cursor, OpenCode, terminal agents, IDE agents, browser/search agents, notebook agents, and chat agents are host adapters or runtime environments, not the product identity.

Host-specific invocation syntax may look like:

```text
$obsidian-wiki-maintainer dry_run source=reports/result.md target=wiki/
/obsidian-wiki-maintainer audit_only source=wiki/source_map.md target=wiki/
```

Prefer provider-neutral prompts when writing documentation or examples.

## Safety Guarantees

- No source mutation.
- Explicit scope required.
- No whole-home scans.
- Provenance required for substantive claims.
- Failed, inconclusive, rejected, reverted, and superseded results stay labeled correctly.
- Agent summaries are secondary sources unless verified by primary artifacts such as source files, diffs, command outputs, test logs, commits, official docs, or human approval.
- Write-mode runs update only the target Markdown knowledge layer.

## Repository Layout

```text
agent-knowledge-box/
  SKILL.md
  agents/
    openai.yaml
  references/
    agent-output-adapters.md
    audit-checklist.md
    domain-adapters.md
    merge-and-idempotency.md
    operation-modes.md
    page-templates.md
    provenance-rules.md
    wiki-schema.md
  examples/
    README.md
    prompts.md
    toy-vault/
      sources/
        project-plan.md
        validation-report.md
        agent-session-summary.md
      wiki/
        README.md
```

## Private Local Adapters

Keep private project-specific rules outside the public skill. A local untracked file can be used when needed:

```text
references/private-adapters.local.md
```

The public skill must not require that file or assume it exists.

## What This Is Not

- Not a full RAG system.
- Not an automatic file organizer.
- Not a replacement for source control.
- Not a license to edit raw artifacts.
- Not a tool for silently resolving conflicting sources.
- Not tied to one model provider, IDE, CLI, or notes app.

## Publishing Layout

For a public GitHub repository, publish one canonical skill package. Do not publish duplicate `.agents` and `.claude` mirrors in the same repo.

Users can copy or install the same canonical package into their preferred agent-specific skill directory. OpenAI, Codex, Claude, terminal agents, IDE agents, and other systems are host adapters or runtime environments.
