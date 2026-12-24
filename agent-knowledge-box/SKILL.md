---
name: obsidian-wiki-maintainer
description: Use when explicitly asked to maintain a provider-neutral, provenance-preserving Markdown knowledge layer for long-running AI-assisted projects, especially for multi-agent handoff, dry runs, backfills, incremental updates, audits, decision logs, source maps, research notes, agent outputs, prompts, reports, checkpoints, and experiment records.
---

# Agent Knowledge Box

Public product name: Agent Knowledge Box (知识盒子).

Maintain a derived plain-Markdown knowledge layer from selected source files. The output is Obsidian-compatible, but Obsidian is optional and not required. Treat raw sources as immutable source of truth; the Markdown knowledge layer is the only agent-maintained layer.

The skill identifier remains `obsidian-wiki-maintainer` for host compatibility.

## Invocation Policy

This skill is designed for explicit/manual invocation across CLI agents, IDE agents, chat agents, terminal agents, coding assistants, and multi-agent workflows. If a host adapter disables implicit invocation, explicit invocation still works when the user names the skill.

Do not casually auto-trigger this skill from vague references to notes, research, or markdown. Require an explicit user request, selected source scope, and target knowledge-layer path before scanning or writing.

## Manual Invocation Examples

```text
Use Agent Knowledge Box in dry_run mode on selected files and target wiki/.
Use Agent Knowledge Box to backfill docs/plans/*.md into wiki/, preserving provenance.
Use Agent Knowledge Box in audit_only mode for wiki/source_map.md and target wiki/.
$obsidian-wiki-maintainer dry_run source=reports/validation-summary.md target=wiki/
/obsidian-wiki-maintainer backfill sources=docs/plans/*.md target=wiki/
```

## Modes

- `dry_run`: Inspect selected sources and propose knowledge-layer changes without writing.
- `backfill`: Ingest explicitly selected legacy sources into the derived wiki layer.
- `incremental_update`: Update the knowledge layer after new files are produced.
- `audit_only`: Check wiki provenance, broken links, unsupported claims, and source-map coverage without ingesting new claims.

Default to `dry_run` unless the user explicitly requests wiki writes.

## References

Read only the reference files needed for the task:

- [Domain adapters](references/domain-adapters.md): generic handling for research, software, data, simulation, live-system, writing, and knowledge-base projects.
- [Agent output adapters](references/agent-output-adapters.md): generic classification and verification rules for outputs from coding, terminal, chat, IDE, research, browser, notebook, build, test, and deployment agents.
- [Provenance rules](references/provenance-rules.md): primary versus secondary artifacts, citation requirements, conflict handling, and verification status.
- [Audit checklist](references/audit-checklist.md): final checks before reporting wiki maintenance or preparing the skill for public release.
- [Wiki schema](references/wiki-schema.md): canonical target Markdown/Obsidian-compatible layout, file roles, naming conventions, links, metadata, and anti-giant-summary rules.
- [Page templates](references/page-templates.md): reusable templates for indexes, project pages, concept pages, result pages, decisions, agent outputs, prompts, conflicts, questions, source maps, and logs.
- [Operation modes](references/operation-modes.md): detailed read/write boundaries, prechecks, final reports, failure conditions, and examples for `dry_run`, `backfill`, `incremental_update`, and `audit_only`.
- [Merge and idempotency](references/merge-and-idempotency.md): rules for repeated runs, preserving human content, deduplicating logs, updating source mappings, and deciding when to stop for review.

## Backfill / Legacy Ingest Mode

Use this mode to retroactively build wiki pages from already-existing project files, reports, prompts, programs, plans, checkpoints, experiment outputs, and other source files created before this skill existed.

Backfill requirements:

- The user must explicitly scope the source files or directories.
- Treat raw source files as read-only.
- Do not scan the entire home directory.
- Start with dry-run planning unless the user explicitly asks for wiki updates.
- Create or update only the derived Markdown knowledge layer.
- Preserve provenance for every substantive claim.
- Record the backfill pass in `maintenance_log.md`.
- Update `source_map.md` with mappings from legacy source files to new or updated wiki pages.

## Hard Rules

- Do not modify raw source files.
- Do not modify registered hypotheses, locked protocols, validation records, checkpoints, experiment outputs, commits, raw data, or other source-of-truth artifacts.
- Do not run new experiments, tests, builds, deployments, or data pipelines unless explicitly asked.
- Do not invent conclusions not supported by source files.
- Do not collapse uncertainty into certainty.
- Do not treat generated summaries or agent reports as automatically true.
- Do not overwrite human-authored notes without preserving prior content.
- Do not create a giant undifferentiated summary file.
- If sources conflict, record the conflict instead of resolving it silently.
- Every important wiki claim must point back to a source file or source section.
- Public skill references must not hard-code user-specific private project names, local file paths, credentials, or unpublished research claims.
- Complex, multi-file, write-mode, or repeated runs must consult [Operation modes](references/operation-modes.md) and [Merge and idempotency](references/merge-and-idempotency.md) before writing.
- Write-mode runs should create `wiki/index.md` if missing, using [Wiki schema](references/wiki-schema.md) and [Page templates](references/page-templates.md).
- Repeated runs must be idempotent: do not duplicate pages, sections, source-map entries, decisions, or maintenance-log entries.

## Expected Markdown Knowledge Layer Layout

```text
wiki/
  index.md
  projects/
  concepts/
  experiments/
  agents/
  decisions/
  prompts/
  conflicts.md
  open_questions.md
  source_map.md
  decision_log.md
  maintenance_log.md
```

## Workflow

1. Confirm mode, selected source scope, and target wiki path.
2. Refuse or narrow requests that imply scanning the whole home directory or unscoped project trees.
3. Read only the selected sources and relevant existing Markdown knowledge-layer pages.
4. Load only the reference files needed for the domain, source type, operation mode, schema, and merge risk.
5. Extract stable facts, decisions, conclusions, failures, TODOs, open questions, constraints, conflicts, and verification status.
6. Keep failed, negative, reverted, deprecated, superseded, or inconclusive outcomes labeled accurately.
7. Plan modular page updates using `[[double-bracket links]]`.
8. In `dry_run` or `audit_only`, report proposed changes only and write nothing.
9. In write modes, consult schema, templates, operation mode, and idempotent merge rules before editing.
10. In write modes, update only knowledge-layer Markdown files and preserve prior human-authored content.
11. Add source references beside substantive claims.
12. Update `index.md`, `source_map.md`, `decision_log.md`, `conflicts.md`, `open_questions.md`, and `maintenance_log.md` when relevant.
13. End with a provenance audit: list unsupported claims avoided, conflicts recorded, verification statuses, idempotency checks, and files changed.

## Provenance Standard

Every substantive claim needs a nearby source reference:

```markdown
- Claim text. Source: `relative/path/to/source.md`, section "Validation Results".
```

If the source section is unclear, cite the file path and nearest heading. If provenance cannot be established, do not promote the claim into the wiki; record it as an open question or omit it.

Agent-produced summaries are secondary sources unless backed by primary project artifacts. Prefer verification from source files, diffs, command outputs, test logs, experiment reports, commits, official docs, or human-authored decisions.

## Generic Domain Handling

Use generic categories rather than private project adapters:

- Research and experiment projects: Preserve preregistrations, locked protocols, validation gates, phase records, negative results, failed experiments, and superseded hypotheses.
- Software engineering projects: Capture architecture decisions, implementation plans, debugging notes, test results, changelogs, issue resolutions, and release notes.
- Data and analysis pipelines: Preserve distinctions between raw data, processed data, derived reports, assumptions, validation checks, and interpreted conclusions.
- Simulation, paper, sandbox, staging, and live systems: Separate result environments and never convert simulated or paper results into live claims.
- Knowledge-base and writing projects: Respect human-authored notes and prefer appending agent-maintained sections over rewriting full pages.

See [Domain adapters](references/domain-adapters.md) for detailed generic rules.

## Private Local Adapters

Users may keep private project-specific rules in a local untracked file such as:

```text
references/private-adapters.local.md
```

This file is optional, should not be required for the public skill, and should not be assumed to exist. Do not copy private adapter details into public skill references.
