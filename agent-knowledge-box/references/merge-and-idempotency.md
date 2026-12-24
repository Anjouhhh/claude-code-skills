# Merge And Idempotency

Repeated runs must be safe. A second run over the same source should update or confirm existing wiki state, not duplicate pages, log entries, decisions, or source-map mappings.

## Existing Source Map Entries

Before writing, check `source_map.md` for:

- Exact source path match.
- Same basename with moved or renamed path.
- Source title, stable ID, checksum, commit, timestamp, or other durable identifier if available.
- Existing derived pages for the source.

If an entry exists, update that entry rather than creating a duplicate. Preserve old path information when a source moved.

Suggested moved-source note:

```markdown
Previous source path: `old/path.md`
Current source path: `new/path.md`
Move status: path_changed | rename_confirmed | uncertain
```

Stop for human review if it is unclear whether two source paths represent the same artifact.

## Decision Log Deduplication

Before adding to `decision_log.md`, check for:

- Same decision title.
- Same source path.
- Same decision date.
- Same durable decision ID or linked decision page.

If the decision already exists, do not add another entry. Append a short update only when the new source changes status, rationale, implementation state, or supersession.

## Maintenance Log Deduplication

`maintenance_log.md` records runs, so repeated runs may have separate entries. Avoid duplicate entries only when retrying the same failed write or when no new action occurred.

Include enough scope information to distinguish runs:

- Date.
- Mode.
- Source scope.
- Files created or modified.
- Whether the run was dry-run, write, retry, or audit.

## Updating Derived Pages

When updating a derived page:

- Search for an existing section with the same heading or source reference.
- Update the existing section if it is agent-maintained.
- Append a dated update if preserving chronology matters.
- Do not duplicate a claim already present with equivalent provenance.
- If a claim is superseded, mark it superseded rather than deleting it.
- If a claim conflicts, add or update `conflicts.md`.

## Preserving Human-Authored Content

Assume existing prose may be human-authored unless clearly marked as agent-maintained.

- Do not rewrite the whole page.
- Prefer adding a new section or updating an existing `Agent-maintained notes` section.
- Preserve headings, wording, comments, and local conventions.
- If a clean merge would require rewriting human prose, stop and ask for review.

## Agent-Maintained Notes Section

Use this section to isolate generated maintenance from human-authored material:

```markdown
## Agent-Maintained Notes

Last maintained: YYYY-MM-DD

- Claim. Source: `relative/source.md`, section "Heading"; verification: verified.
```

If the section exists, update it idempotently. If it does not exist and the page has human-authored content, append it near the end.

## Moved Or Renamed Source Files

When a source appears moved or renamed:

- Preserve the previous path in `source_map.md`.
- Add the current path.
- Record whether the move is confirmed or inferred.
- Do not delete old source mappings unless the user explicitly asks.
- Stop for review if two paths may be different artifacts.

## Avoid Duplicate Obsidian Pages

Before creating a page:

- Check likely singular, plural, acronym, and alias names.
- Check existing folders for the same concept under a different category.
- Prefer adding aliases or links over creating near-duplicates.
- Use a disambiguating filename only when concepts are genuinely distinct.

Examples:

- Prefer one `concepts/retry-policy.md` page over `retry.md`, `retries.md`, and `retry-strategy.md`.
- Use `decisions/retry-policy.md` only when documenting a specific decision rather than the general concept.

## When To Stop For Human Review

Stop and ask for review when:

- Existing human-authored content would need substantial rewriting.
- Sources conflict and the conflict cannot be represented neutrally.
- A source appears to modify or supersede a locked record.
- It is unclear whether an artifact is primary or secondary.
- More than 10 files are selected for write-mode backfill without explicit expansion.
- A source path looks moved or renamed but identity is uncertain.
- The requested write target is outside the wiki.
