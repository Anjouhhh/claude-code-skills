# Release Checklist

## 1. Public Content Hygiene

- [ ] No private local paths.
- [ ] No private project names.
- [ ] No credentials or secrets.
- [ ] No unpublished research claims.
- [ ] No user-specific examples.
- [ ] `.gitignore` excludes `references/private-adapters.local.md`.
- [ ] `.gitignore` excludes generated toy wiki outputs while keeping `examples/toy-vault/wiki/README.md`.
- [ ] Public repository contains one canonical skill package, not duplicate agent-specific mirrors.
- [ ] Public README is provider-neutral.
- [ ] OpenAI/Codex is described only as an optional host adapter.

## 2. Skill Structure

- [ ] `SKILL.md` has `name` and `description` frontmatter.
- [ ] References are one level deep.
- [ ] `agents/openai.yaml` is minimal.
- [ ] `allow_implicit_invocation` remains `false`.

## 3. Documentation

- [ ] `README.md` exists.
- [ ] Examples exist.
- [ ] Prompt examples exist.
- [ ] Toy vault exists.
- [ ] `LICENSE` exists.
- [ ] `CHANGELOG.md` exists.

## 4. Functional Smoke Tests

- [ ] Run `dry_run` on a toy-vault source.
- [ ] Run `backfill` on a toy-vault source into `toy-vault/wiki`.
- [ ] Run `audit_only` on `toy-vault/wiki`.
- [ ] Confirm repeated backfill is idempotent.

## 5. Release Notes

- [ ] Version set.
- [ ] Known limitations listed.

## Known Limitations

- The skill is instruction-only and does not include deterministic lint scripts.
- Link checking depends on the host agent's file-reading capabilities.
- Large multi-file backfills should be split into small scoped passes.
- The toy vault is synthetic and does not exercise every domain adapter.
