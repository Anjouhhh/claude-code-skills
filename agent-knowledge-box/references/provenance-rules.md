# Provenance Rules

Every substantive wiki claim must remain traceable to a source file, source section, command output, commit, report, official document, or human-authored decision.

## Primary Project Artifacts

Treat these as primary when they directly support the claim:

- Source files
- Commits and diffs
- Test logs and build logs
- Experiment reports and validation reports
- Raw records and source datasets
- Human-authored decisions and approvals
- Official docs, specifications, and release notes
- Runtime logs, command outputs, and deployment records

## Secondary Artifacts

Treat these as secondary unless backed by primary artifacts:

- Chat summaries
- Agent reports
- Speculative plans
- Generated summaries
- Checkpoint summaries
- Search snippets
- Draft syntheses
- Unverified implementation notes

Agent-produced summaries must be treated as secondary sources unless backed by primary project artifacts.

## Claim Rules

- Put provenance near the claim, not only in a bibliography.
- Cite the nearest heading or section when line numbers are unavailable.
- Preserve uncertainty words from the source.
- Mark conflicts instead of silently resolving them.
- Do not promote secondary-source claims to stable wiki facts until verified by primary artifacts.
- If a source says a result failed, was reverted, is inconclusive, or is superseded, preserve that status.

## Suggested Claim Format

```markdown
- Claim text. Source: `relative/path/to/source.md`, section "Relevant Heading"; verification: verified.
```

For agent outputs:

```markdown
- Claim text. Source: `agent-output/session-summary.md`, section "Final Report"; verification: secondary, needs diff or test-log support.
```
