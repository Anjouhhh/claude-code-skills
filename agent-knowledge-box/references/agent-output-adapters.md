# Agent Output Adapters

Agent outputs are useful sources, but they are not automatically true. Prefer verification from source files, diffs, command outputs, test logs, commits, official docs, experiment reports, raw records, or human approval.

Use these generic patterns for outputs from coding assistants, CLI coding agents, terminal agents, chat-based agents, IDE agents, autonomous research agents, browser/search agents, notebook/data agents, and build/test/deployment agents.

## Source Types To Classify

- Prompts: Record user intent, constraints, requested scope, and forbidden actions.
- Plans: Treat as proposed work until verified by implementation artifacts or explicit completion reports.
- Implementation reports: Treat as secondary unless backed by diffs, commits, file contents, or review evidence.
- Command outputs: Preserve command, working directory, timestamp when known, exit status, and relevant output excerpt.
- Diffs: Treat as strong implementation evidence when they identify exact changed files and content.
- Test results: Record command, status, failing tests, passing tests, environment, and whether logs are complete.
- Error logs: Preserve exact error messages, stack traces, affected commands, and reproduction context.
- Checkpoints: Treat as session state summaries; verify claims before promoting them to durable wiki facts.
- Summaries: Treat as secondary synthesis unless every substantive claim maps to primary artifacts.
- Generated files: Cite generated file paths and generating source or command when known.
- Postmortems: Preserve timeline, impact, root cause, remediation, unresolved risks, and evidence links.

## Agent Categories

## Coding Assistants

Classify code edits, design notes, implementation summaries, and review comments. Verify implementation claims against diffs, source files, tests, commits, or explicit human approval.

## CLI Coding Agents

Classify terminal commands, patches, diffs, command outputs, and final reports. Preserve the command context and distinguish attempted work from completed work.

## Terminal Agents

Classify shell output, filesystem observations, logs, and environment checks. Do not treat a terminal observation as global truth unless the scoped command supports that breadth.

## Chat-Based Agents

Classify prompts, responses, assumptions, decisions, and summaries. Treat chat summaries as secondary sources unless they cite primary artifacts.

## IDE Agents

Classify inline code edits, diagnostics, refactors, file references, and local reasoning. Verify claims against saved files, diffs, diagnostics, test logs, or human review.

## Autonomous Research Agents

Classify search traces, source lists, paper notes, extracted claims, hypotheses, and synthesis. Preserve uncertainty, source quality, search date, and whether claims came from primary literature, secondary commentary, or generated synthesis.

## Browser / Search Agents

Classify visited URLs, search queries, extracted snippets, screenshots, and page summaries. Preserve access date and source URL. Treat search snippets as weaker evidence than primary pages.

## Notebook / Data Agents

Classify notebooks, cells, data transformations, generated charts, metrics, and narrative conclusions. Preserve execution status, input data, transformation steps, validation checks, and stale-output risks.

## Build / Test / Deployment Agents

Classify build logs, test logs, deployment outputs, release checks, rollback notes, and environment reports. Preserve command, environment, status, and whether the output is local, CI, staging, or production.

## Verification Status

Use explicit labels:

- `unverified`: Agent claim without supporting artifact.
- `partially_verified`: Some supporting artifact exists, but scope is incomplete.
- `verified`: Supported by primary artifact, command output, test log, commit, official doc, or human approval.
- `contradicted`: A primary artifact conflicts with the agent claim.
- `superseded`: Later source or decision replaces the claim.
