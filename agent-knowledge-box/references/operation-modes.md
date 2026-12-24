# Operation Modes

Use this reference before complex, multi-file, write-mode, or repeated runs.

## Global Safety Rules

- Operate only on explicitly scoped sources.
- Never scan the whole home directory.
- Never infer that a broad directory should be scanned unless the user explicitly scopes it.
- Dry-run first unless the user explicitly requests a scoped write pass.
- Default maximum for write-mode backfill is 10 source files per pass unless the user explicitly expands the limit.
- Exclude `.git`, `data/cache`, `node_modules`, `.venv`, `__pycache__`, build outputs, large binaries, generated dependency folders, and opaque archives unless explicitly scoped and safe to read.
- Treat raw sources as read-only.
- Write only under the target wiki path.

## dry_run

Purpose: Inspect selected sources and propose wiki changes without writing.

Allowed reads:

- Explicitly selected source files.
- Existing target wiki files only when needed to predict merge impact.
- Relevant skill reference files.

Allowed writes:

- None.

Required prechecks:

- Confirm source scope and target wiki path.
- Verify sources exist and are readable.
- Refuse unscoped home-directory or whole-machine scans.

Required final report:

- Pages that would be created or updated.
- Claims, decisions, failures, TODOs, open questions, and conflicts that would be extracted.
- Source-map, decision-log, maintenance-log, conflict, and open-question entries that would be added.
- Unsupported claims intentionally avoided.
- Whether the source scope is safe for a later write pass.

Failure conditions:

- Source does not exist or is unreadable.
- User asks for unscoped broad scan.
- Source type cannot be interpreted safely.

Examples:

```text
$obsidian-wiki-maintainer dry_run source=reports/result.md target=wiki/
/obsidian-wiki-maintainer dry_run source=reports/result.md target=wiki/
```

## backfill

Purpose: Retroactively ingest explicitly selected legacy sources into the derived wiki.

Allowed reads:

- Explicitly selected legacy sources.
- Existing target wiki pages needed for merge and idempotency.
- Relevant skill reference files.

Allowed writes:

- Derived wiki pages under the target wiki path.
- `index.md`, `source_map.md`, `decision_log.md`, `maintenance_log.md`, `conflicts.md`, and `open_questions.md` when relevant.

Required prechecks:

- Confirm the user explicitly requested a write pass.
- Count selected source files and stop if more than 10 unless user explicitly expanded the limit.
- Check for existing source-map entries for each selected source.
- Check target pages for existing human-authored content and agent-maintained sections.

Required final report:

- Exact files created.
- Exact files modified.
- Source-map entries added or updated.
- Decision-log entries added or skipped as duplicates.
- Maintenance-log entry added.
- Claims omitted due to insufficient provenance.

Failure conditions:

- More than 10 selected source files without explicit expansion.
- Target path is not a wiki path or is outside allowed writes.
- Existing wiki content conflicts in a way that requires human review.
- Selected files include excluded directories or large binaries without explicit safe handling.

Examples:

```text
$obsidian-wiki-maintainer backfill sources=reports/*.md target=wiki/
/obsidian-wiki-maintainer backfill sources=reports/*.md target=wiki/
```

## incremental_update

Purpose: Update the wiki after new or changed source files are produced.

Allowed reads:

- Explicitly selected new or changed source files.
- Existing wiki pages mapped to those sources.
- `source_map.md`, `index.md`, logs, and relevant references.

Allowed writes:

- Existing derived wiki pages that are affected by the selected sources.
- New derived pages when new topics are introduced.
- Source map and logs.

Required prechecks:

- Identify whether each source is new, changed, moved, renamed, or already processed.
- Load merge-and-idempotency rules.
- Identify pages affected by existing source-map entries.

Required final report:

- Files created and modified.
- Existing mappings reused.
- New claims added.
- Old claims superseded or left unchanged.
- Conflicts and open questions.

Failure conditions:

- Cannot determine whether a repeated source should update or duplicate.
- Existing human-authored content would need rewriting.
- Source conflicts with established wiki claims and no conflict entry can safely represent it.

Examples:

```text
$obsidian-wiki-maintainer incremental_update source=reports/new-result.md target=wiki/
/obsidian-wiki-maintainer incremental_update source=reports/new-result.md target=wiki/
```

## audit_only

Purpose: Check wiki health, provenance, broken links, unsupported claims, source-map coverage, and release hygiene without ingesting new claims.

Allowed reads:

- Explicitly selected wiki files.
- Explicitly selected source-map or log files.
- Relevant skill reference files.

Allowed writes:

- None unless the user separately requests a scoped write fix.

Required prechecks:

- Confirm audit scope.
- Refuse whole-home or unbounded repository audits.
- Identify whether the audit is provenance, link, coverage, release, or consistency focused.

Required final report:

- Unsupported claims found.
- Missing or weak provenance.
- Broken or suspicious links.
- Duplicate pages or duplicate log entries.
- Source-map coverage gaps.
- Recommended fixes, with no writes performed.

Failure conditions:

- Audit scope is too broad or ambiguous.
- Required wiki files are missing and the user requested only audit, not creation.
- Evidence needed to evaluate claims is outside the explicit scope.

Examples:

```text
$obsidian-wiki-maintainer audit_only source=wiki/source_map.md target=wiki/
/obsidian-wiki-maintainer audit_only source=wiki/source_map.md target=wiki/
```
