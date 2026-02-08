# Recommended Tree

```text
<repo-root>/
  AGENTS.md
  README.md
  docs/
    INDEX.md
    <CANONICAL_STRATEGY_DOC>.md
    working/
      issue-log.md
      active-plan.md
    legacy/
      <archived-doc>.md
  apps/
    <app-a>/
      AGENTS.md
      README.md
    <app-b>/
      AGENTS.md
      README.md
  packages/
    <pkg-a>/
      AGENTS.md
      README.md
  .codex/
    skills/
      <skill-name>/
        SKILL.md
        references/
          <reference-doc>.md
        scripts/
          <helper-script>.sh
```

## Notes

- Keep the docs hierarchy shallow and explicit.
- Treat `docs/INDEX.md` as the lifecycle registry.
- Prefer one canonical strategy doc per major operating model.
