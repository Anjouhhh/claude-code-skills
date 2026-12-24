# Host Adapters

This directory contains optional host adapter metadata.

Agent Knowledge Box is not tied to one provider or runtime. The canonical core is:

- `../SKILL.md`
- `../references/`
- `../examples/`

## Current Files

- `openai.yaml`: optional OpenAI/Codex-style metadata for hosts that understand this interface.

## Adapter Policy

- Do not treat `agents/openai.yaml` as the canonical interface.
- Do not add fake adapters for hosts whose file format has not been verified.
- Keep adapter files minimal and provider-specific.
- Keep shared behavior in `SKILL.md` and `references/`.
- Do not put credentials, private paths, or project-specific rules in adapter files.

For research notes and host recommendations, see `../docs/host-adapter-research.md`.
