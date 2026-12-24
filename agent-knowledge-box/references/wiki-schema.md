# Wiki Schema

Use this schema for the derived Obsidian-compatible wiki layer. Raw sources remain outside the wiki or in a clearly separate source area and must not be modified by this skill.

## Canonical Layout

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

## Page Roles

- `index.md`: Human and agent navigation hub. Create it on the first write-mode run if missing.
- `projects/`: Project, product, repository, initiative, or workstream pages.
- `concepts/`: Durable ideas, terms, methods, patterns, entities, components, and reusable explanations.
- `experiments/`: Research results, analyses, validation runs, studies, evaluations, and experiment records.
- `agents/`: Agent output pages, session summaries, generated reports, checkpoints, and agent-specific traces.
- `decisions/`: One page per substantive decision when a decision needs context beyond `decision_log.md`.
- `prompts/`: Important prompts, prompt patterns, prompt revisions, and prompt provenance.
- `conflicts.md`: Cross-source contradictions, unresolved disputes, and status disagreements.
- `open_questions.md`: Unresolved questions that need human review, new sources, or future work.
- `source_map.md`: Mapping from source artifacts to derived wiki pages and key claims.
- `decision_log.md`: Append-oriented chronological decision index.
- `maintenance_log.md`: Append-oriented chronological record of wiki maintenance passes.

## Normal Derived Pages

Normal pages synthesize one topic, entity, result, decision, prompt, or agent output. They may be updated as new sources arrive, but each substantive claim must keep provenance near the claim.

Use normal pages when content needs ongoing maintenance, linking, status tracking, or synthesis across sources.

## Append-Oriented Logs

`decision_log.md` and `maintenance_log.md` are append-oriented. Do not rewrite history except for obvious formatting repair. If a prior log entry is wrong or superseded, append a correction entry.

`source_map.md` is map-oriented rather than purely append-only: update an existing source entry when the same source is reprocessed, but preserve previous derived-page mappings unless they are explicitly superseded.

## Index Page Creation

Create `wiki/index.md` when a write-mode run creates the first wiki page or when the target wiki has pages but no navigation hub.

The index should contain:

- A short wiki purpose statement.
- Links to major sections.
- Recently maintained pages or source groups.
- Links to `source_map.md`, `decision_log.md`, `maintenance_log.md`, `conflicts.md`, and `open_questions.md`.

Do not turn `index.md` into a giant summary. It should route readers to pages.

## Conflicts Page Creation

Create `conflicts.md` when any selected source conflicts with an existing wiki claim, another selected source, a decision log entry, or source-map coverage.

Conflict entries should include:

- Conflict title.
- Conflicting claims.
- Source references for each side.
- Current handling status.
- Needed human review or future evidence.

Do not resolve conflicts silently.

## Naming Conventions

- Use lowercase kebab-case filenames by default: `example-project.md`, `api-retry-policy.md`.
- Keep names stable once linked.
- Prefer descriptive names over opaque IDs unless the source artifact uses a stable ID.
- If two concepts share a name, disambiguate with a suffix: `cache-policy-software.md`, `cache-policy-data.md`.
- Avoid dates in filenames unless the page is inherently a dated report or log.

## Obsidian Link Conventions

- Use `[[page-name]]` or `[[folder/page-name]]` links.
- Use aliases when helpful: `[[concepts/provenance|provenance]]`.
- Link first meaningful mentions of related projects, concepts, experiments, agents, prompts, and decisions.
- Do not overlink common words.
- Prefer stable page names over fragile heading links.

## Minimal Metadata

Use lightweight metadata when helpful. YAML frontmatter is optional; inline fields are acceptable.

Recommended fields:

```markdown
Status: proposed | active | completed | failed | inconclusive | superseded | verified
Verification: unverified | partially_verified | verified | contradicted | superseded
Sources: `relative/source/path.md`
Last maintained: YYYY-MM-DD
```

Do not require heavy metadata for every page.

## Avoid Giant Summary Pages

- Split by durable topic, project, decision, source group, or result.
- Move detailed result content to `experiments/`, durable explanations to `concepts/`, agent traces to `agents/`, and decisions to `decisions/`.
- Keep `index.md`, `source_map.md`, and logs navigational rather than encyclopedic.
- If a page exceeds several unrelated topics, split it and leave links behind.
