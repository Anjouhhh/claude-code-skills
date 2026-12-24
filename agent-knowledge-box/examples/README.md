# Examples

These examples are synthetic and contain no private data.

The snippets below are copy-paste prompts for compatible agent clients, not terminal commands.

`toy-vault/` is a small local demonstration vault:

```text
toy-vault/
  sources/
    project-plan.md
    validation-report.md
    agent-session-summary.md
  wiki/
    README.md
```

The `sources/` files are immutable example artifacts. The `wiki/` directory is the target derived wiki area for testing.

## Dry Run Example

```text
$obsidian-wiki-maintainer dry_run source=examples/toy-vault/sources/project-plan.md target=examples/toy-vault/wiki/
```

This should inspect the project plan and propose wiki pages, source-map entries, decisions, and open questions without writing.

## Backfill Example

```text
$obsidian-wiki-maintainer backfill source=examples/toy-vault/sources/validation-report.md target=examples/toy-vault/wiki/
```

This should create or update only derived wiki files under `examples/toy-vault/wiki/`.

## Audit-Only Example

Run this after a backfill has created derived wiki files such as `source_map.md`.

```text
$obsidian-wiki-maintainer audit_only source=examples/toy-vault/wiki/source_map.md target=examples/toy-vault/wiki/
```

This should report provenance, source-map coverage, duplicate entries, and unsupported claims without writing.
