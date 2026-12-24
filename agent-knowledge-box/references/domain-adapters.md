# Domain Adapters

Use these generic adapters to classify source material without hard-coding private project rules. Preserve the source's own status language when it is more specific than these categories.

## Research / Experiment Projects

Treat preregistrations, experiment plans, locked protocols, validation gates, phase records, negative results, failed experiments, and superseded hypotheses as integrity-critical.

- Never reinterpret failed or negative results as success unless a source explicitly supports that interpretation.
- Preserve statuses such as `proposed`, `planned`, `preregistered`, `locked`, `running`, `completed`, `failed`, `rejected`, `superseded`, `inconclusive`, and `verified`.
- Separate exploratory notes from confirmatory results.
- Do not edit locked records; create supersession notes instead.
- Record validation status and source window when available.

## Software Engineering Projects

Capture architecture decisions, implementation plans, debugging notes, test results, changelogs, pull request summaries, issue resolutions, and release notes.

- Do not treat a plan as implemented unless supported by code diff, commit log, test output, release note, or explicit implementation report.
- Preserve statuses such as `proposed`, `implemented`, `tested`, `failed`, `reverted`, `deprecated`, and `superseded`.
- Preserve links between specs, plans, commits, tests, issues, pull requests, and generated docs.
- Distinguish expected behavior, observed behavior, root cause, fix, and verification.

## Data / Analysis Pipelines

Capture datasets, transformations, assumptions, validation checks, cleaning rules, known data-quality issues, and generated reports.

- Do not treat generated results as valid unless provenance includes source data, transformation step, and validation status.
- Preserve the distinction between raw data, processed data, derived reports, and interpreted conclusions.
- Record known data-quality issues next to affected claims.
- Mark assumptions separately from validated findings.

## Simulation / Paper / Live Systems

Separate simulated, paper, sandbox, staging, and live results.

- Never convert simulated or paper results into live claims.
- Preserve run logs, decision traces, operator reports, postmortems, risk controls, and guardrails.
- Mark risk-sensitive claims clearly.
- Record environment, run date, configuration, and validation status when available.

## Knowledge-Base / Writing Projects

Respect human-authored notes.

- Prefer appending agent-maintained sections over rewriting full pages.
- Preserve drafts, revisions, source materials, outlines, editorial decisions, publication status, and open questions.
- Distinguish notes, claims, interpretations, drafts, and final published material.
- Keep provenance visible even when synthesizing across many sources.
