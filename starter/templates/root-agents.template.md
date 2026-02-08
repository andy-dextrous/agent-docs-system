# Repository Guidelines

## Routing For Agents

- Working on `<AREA_NAME_1>`: read `<AREA_PATH_1>/AGENTS.md`, then `<AREA_PATH_1>/README.md`.
- Working on `<AREA_NAME_2>`: read `<AREA_PATH_2>/AGENTS.md`, then `<AREA_PATH_2>/README.md`.
- Shared/backend work: read relevant package docs and the app docs impacted by the change.

## Product Engineering Principles

- User experience first: ship low-friction flows.
- Do not create new problems: evaluate regressions and edge cases before concluding.

## Compound Engineering

When a task is hard, leave a durable trail:
- capture root cause
- capture 2-3 commands or steps that resolved it
- capture the gotcha that wasted time

Do not silently rewrite canonical docs. Propose exact updates and get confirmation.

## Documentation Sources Of Truth

- Primary canonical docs:
  - `AGENTS.md`
  - `docs/<CANONICAL_STRATEGY_DOC>.md`
  - workspace `README.md` files
  - `.codex/skills/*/SKILL.md`
- `docs/` working notes are non-canonical unless explicitly promoted.

## Working Modes

### Pull Request Mode (default)

- Use feature branches and PRs into `<TARGET_BRANCH>`.
- Keep diffs scoped. Avoid unrelated cleanup.

### Freeform Mode (opt-in)

Trigger phrases:
- "enter freeform mode"
- "direct to main"

Rules:
- define exact station/worktree
- create rollback pointer branch before edits
- avoid deploy/ship commands unless explicitly requested

Exit phrases:
- "exit freeform mode"
- "back to PR mode"

## Role Boundaries

- Operator: owns preview/review station, merge coordination, and release steps.
- Feature agent: owns implementation and handoff packet on feature branch.
- UI review branch switching in preview station is Operator-only.

## UI Review Contract

For UI-impacting work:
- state exact branch/commit being reviewed
- provide 2-5 "what to look at" bullets
- wait for explicit approval before switching attempts or merging

## Multi-Agent Workflow

- Do not revert unknown changes by default.
- Assume overlapping edits may be intentional work by other agents.
- Ask before modifying suspicious unfamiliar changes.

## Build, Test, And Release Commands

- `yarn dev`: <describe>
- `yarn build`: <describe>
- `yarn test`: <describe>
- `<RELEASE_COMMAND>`: <describe and guardrails>

## Verification Policy

- UI-only styling/copy changes: skip expensive checks unless requested.
- Data flow, schema, business logic, navigation, auth changes: run relevant checks.

## Security And Secrets

- Never commit secrets.
- Treat client-side bundles as public.
- Keep production read operations and deploy operations in explicit runbooks.
