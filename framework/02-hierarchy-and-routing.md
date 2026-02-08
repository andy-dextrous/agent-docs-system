# Hierarchy And Routing

## Layer Model

Use this structure in every repo:

1. Global contract: root `AGENTS.md`
2. Area contracts: nested `AGENTS.md` per app/package/domain
3. Deep implementation guides: workspace `README.md`
4. Canonical strategy docs: `docs/<CANONICAL_STRATEGY>.md`
5. Skills and automation contracts: `.codex/skills/*`
6. Working notes: active plans, audits, issue logs
7. Legacy archive: closed docs kept for context

## Read Order Contract

For any task, the reader should resolve context in this order:

1. Nearest `AGENTS.md` that covers the file area
2. Matching workspace `README.md`
3. Canonical strategy docs
4. Required skill docs (`SKILL.md` plus exact references used)
5. Working notes only if needed

## Precedence Rules

- Nearest-scope policy files override broader ones for local conventions.
- Canonical docs override working notes.
- Working notes override memory.
- Legacy docs never override canonical docs.

## Router Pattern

Root docs should include an explicit router section:
- "If working on web, read A then B."
- "If working on native, read C first."
- "If working on backend/shared, read D and E."

This avoids search-heavy onboarding and prevents cross-domain policy leakage.
