# Docs Index

Use this file to classify docs by lifecycle and authority.

## Canonical Docs

These define required behavior and source-of-truth contracts.

- `AGENTS.md`: global operating contract
- `docs/<CANONICAL_STRATEGY_DOC>.md`: end-to-end operating model
- `<WORKSPACE_PATH>/README.md`: deep implementation guide
- `.codex/skills/*/SKILL.md`: task-family contracts

## Active Working Docs

These support current work but are not policy by default.

- `docs/working/issue-log.md`
- `docs/working/active-plan.md`
- `docs/working/<feature-note>.md`

## Legacy Archive

These are preserved for context and postmortems.

- `docs/legacy/<doc-name>.md`

## Lifecycle Rules

1. New docs start in `docs/working/` unless they are clearly canonical.
2. Promote to canonical only after review and explicit agreement.
3. Move stale/closed docs to `docs/legacy/` with superseded date.
4. Avoid duplicate canonical docs for the same contract.

## Review Cadence

- Weekly: prune stale working docs.
- Monthly: check canonical docs for drift against real workflows.
- Quarterly: archive stale docs and merge duplicates.
