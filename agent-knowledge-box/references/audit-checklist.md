# Audit Checklist

Use this checklist before reporting that a wiki maintenance pass or public skill cleanup is complete.

## Wiki Maintenance Audit

- Selected source scope was explicit.
- No raw source files were modified.
- No locked records, raw data, commits, logs, or source-of-truth artifacts were modified.
- Writes, if any, were limited to the target wiki.
- Every substantive claim has nearby provenance.
- Agent outputs are marked with appropriate verification status.
- Failed, negative, reverted, superseded, or inconclusive outcomes retain that status.
- Conflicting sources are recorded as conflicts, not silently resolved.
- `source_map.md` maps sources to derived pages and key claims.
- `maintenance_log.md` records the pass.
- `decision_log.md` is updated only for actual decisions supported by sources.
- `open_questions.md` is updated only for genuine unresolved questions.

## Public Skill Release Audit

- No private local paths appear in public skill files.
- No private project names appear in generic reference files.
- No vendor-specific assumptions appear unless framed as examples.
- No credentials, secrets, tokens, or machine-specific identifiers appear.
- No confidential or unpublished claims are embedded in the public skill.
- Public references do not require private adapter files.
- Any private adapters live only in an untracked local file such as `references/private-adapters.local.md`.
- Metadata remains generic and keeps implicit invocation disabled when the skill should be manually invoked.
