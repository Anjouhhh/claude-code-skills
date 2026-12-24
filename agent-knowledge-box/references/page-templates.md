# Page Templates

Use these templates as starting points. Preserve existing human-authored content and add an agent-maintained section when merging into existing pages.

## Index Page

```markdown
# Wiki Index

Status: active
Verification: mixed
Last maintained: YYYY-MM-DD

## Purpose

Short description of what this derived wiki covers.

## Sections

- [[projects/]]
- [[concepts/]]
- [[experiments/]]
- [[agents/]]
- [[decisions/]]
- [[prompts/]]
- [[source_map]]
- [[decision_log]]
- [[maintenance_log]]
- [[conflicts]]
- [[open_questions]]

## Recently Maintained

- [[page-name]] - one-line reason. Source: `relative/source.md`, section "Heading"; verification: verified.

## Agent-Maintained Notes

Add navigation notes here. Do not turn this page into a giant summary.
```

## Project Page

```markdown
# Project Name

Status: proposed | active | completed | paused | deprecated | superseded
Verification: unverified | partially_verified | verified | mixed
Sources: `relative/source.md`
Last maintained: YYYY-MM-DD

## Summary

Concise project summary with source provenance.

## Current State

- Claim. Source: `relative/source.md`, section "Heading"; verification: verified.

## Decisions

- [[decisions/example-decision]]

## Related Links

- [[concepts/example-concept]]
- [[experiments/example-result]]

## Source Coverage

- `relative/source.md` - covered claims or sections.

## Agent-Maintained Notes

Append updates here when preserving human-authored content above.
```

## Concept Page

```markdown
# Concept Name

Status: active | disputed | superseded
Verification: mixed
Sources: `relative/source.md`

## Summary

Definition or explanation. Source: `relative/source.md`, section "Heading"; verification: verified.

## Key Claims

- Claim. Source: `relative/source.md`, section "Heading"; verification: verified.

## Related Links

- [[projects/example-project]]
- [[concepts/related-concept]]

## Source Coverage

- `relative/source.md` - sections used.

## Agent-Maintained Notes

Optional synthesis notes with provenance.
```

## Experiment / Research Result Page

```markdown
# Result Name

Status: proposed | planned | preregistered | locked | running | completed | failed | rejected | superseded | inconclusive | verified
Verification: unverified | partially_verified | verified | contradicted | superseded
Sources: `relative/source.md`

## Summary

Outcome summary that preserves negative, failed, inconclusive, or superseded status. Source: `relative/source.md`, section "Outcome"; verification: verified.

## Protocol Or Setup

- Setup claim. Source: `relative/source.md`, section "Method"; verification: verified.

## Results

- Result claim. Source: `relative/source.md`, section "Results"; verification: verified.

## Interpretation Limits

- Limitation. Source: `relative/source.md`, section "Limitations"; verification: verified.

## Related Links

- [[projects/example-project]]
- [[concepts/example-method]]

## Agent-Maintained Notes

Optional synthesis notes with clear provenance.
```

## Software Decision Page

```markdown
# Decision Title

Status: proposed | accepted | implemented | tested | reverted | deprecated | superseded
Verification: unverified | partially_verified | verified
Sources: `relative/source.md`

## Summary

Decision in one paragraph. Source: `relative/source.md`, section "Decision"; verification: verified.

## Context

- Context claim. Source: `relative/source.md`, section "Context"; verification: verified.

## Options Considered

- Option and tradeoff. Source: `relative/source.md`, section "Alternatives"; verification: verified.

## Outcome

- Outcome or implementation status. Source: `relative/source.md`, section "Outcome"; verification: partially_verified.

## Related Links

- [[projects/example-project]]
- [[concepts/example-concept]]
```

## Agent Output Page

```markdown
# Agent Output Title

Status: draft | reviewed | verified | superseded
Verification: unverified | partially_verified | verified
Agent/source type: coding assistant | terminal agent | chat agent | research agent | notebook agent | deployment agent
Sources: `relative/agent-output.md`

## Summary

What the agent output claims. Source: `relative/agent-output.md`, section "Summary"; verification: secondary.

## Verified Claims

- Claim backed by primary artifact. Source: `relative/source.md`, section "Heading"; verification: verified.

## Unverified Claims

- Agent claim needing support. Source: `relative/agent-output.md`, section "Final Report"; verification: unverified.

## Related Links

- [[prompts/example-prompt]]
- [[projects/example-project]]
```

## Prompt Page

```markdown
# Prompt Title

Status: draft | used | revised | deprecated
Verification: source_only
Sources: `relative/prompt-source.md`

## Prompt Purpose

Purpose and scope. Source: `relative/prompt-source.md`, section "Prompt"; verification: verified.

## Constraints

- Constraint. Source: `relative/prompt-source.md`, section "Prompt"; verification: verified.

## Outputs Linked

- [[agents/example-agent-output]]

## Revisions

- YYYY-MM-DD - Revision note. Source: `relative/source.md`; verification: verified.
```

## Conflict Entry

```markdown
## Conflict Title

Status: open | under_review | resolved | superseded
Verification: disputed

Conflicting claims:

- Claim A. Source: `relative/source-a.md`, section "Heading"; verification: verified.
- Claim B. Source: `relative/source-b.md`, section "Heading"; verification: verified.

Current handling:

- Do not resolve silently. Keep both claims visible until reviewed.

Related links:

- [[projects/example-project]]
```

## Open Question Entry

```markdown
## Question Title

Status: open | answered | obsolete
Source trigger: `relative/source.md`, section "Heading"
Related links: [[projects/example-project]], [[concepts/example-concept]]

Question:

- What needs to be answered?

Why it matters:

- Impact or blocked decision.

Needed evidence:

- Source, experiment, review, or decision needed.
```

## Source Map Entry

```markdown
## `relative/source.md`

Source type: report | plan | prompt | result | log | diff | decision | generated file
Source status: immutable | external | generated | human-authored
Last processed: YYYY-MM-DD

Derived pages:

- [[projects/example-project]]
- [[concepts/example-concept]]

Claim mappings:

- Claim summary. Source section: "Heading"; derived page: [[concepts/example-concept]]; verification: verified.
```

## Maintenance Log Entry

```markdown
## YYYY-MM-DD - mode | source-scope

Mode: dry_run | backfill | incremental_update | audit_only
Scope: selected source files or directories
Writes: none | list of wiki files

Summary:

- What was done.

Guardrails:

- Raw sources unchanged.
- Writes limited to target wiki.
```

## Decision Log Entry

```markdown
## YYYY-MM-DD - Decision Title

Decision: One-sentence decision.
Status: proposed | accepted | implemented | reverted | superseded

Rationale:

- Rationale claim. Source: `relative/source.md`, section "Heading"; verification: verified.

Related:

- [[decisions/example-decision]]
- [[projects/example-project]]
```
