# Copy-Paste Prompts

## 1. Dry Run One File

```text
$obsidian-wiki-maintainer dry_run source=examples/toy-vault/sources/project-plan.md target=examples/toy-vault/wiki/

This is a dry run only. Read only the selected source file. Do not write files. Propose wiki pages, claims, provenance, source-map entries, log entries, and open questions.
```

## 2. Backfill One File

```text
$obsidian-wiki-maintainer backfill source=examples/toy-vault/sources/validation-report.md target=examples/toy-vault/wiki/

This is a scoped write pass for one synthetic source file. Treat the source as immutable. Write only under the target wiki. Preserve provenance for every substantive claim.
```

## 3. Dry Run Small Batch

```text
$obsidian-wiki-maintainer dry_run sources=examples/toy-vault/sources/*.md target=examples/toy-vault/wiki/

This is a dry run only for a small explicitly scoped batch. Do not write files. Report proposed pages, conflicts, unsupported claims, and whether the batch is safe for backfill.
```

## 4. Audit-Only Wiki

```text
/obsidian-wiki-maintainer audit_only source=examples/toy-vault/wiki/source_map.md target=examples/toy-vault/wiki/

Audit only. Do not ingest new claims. Check provenance, broken links, source-map coverage, duplicate pages, and unsupported claims.
```

## 5. Incremental Update After New Report

```text
$obsidian-wiki-maintainer incremental_update source=examples/toy-vault/sources/validation-report.md target=examples/toy-vault/wiki/

Update only the derived wiki pages affected by this selected report. Use source_map.md when present. Avoid duplicate sections and preserve human-authored content.
```

## 6. Release Hygiene Audit

```text
/obsidian-wiki-maintainer audit_only source=SKILL.md target=./

Audit this skill package root for release hygiene. Check only package files for private paths, private project names, credentials, unpublished claims, vendor-specific assumptions, missing references, and implicit invocation policy.
```
