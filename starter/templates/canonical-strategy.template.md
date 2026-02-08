# <PRODUCT_NAME> Strategy

This document defines the operating model for delivering work in `<REPO_NAME>`.

## North Stars

- throughput without chaos
- explicit approvals for risky/UI-impacting work
- traceable handoffs
- safe release chain

## Shared Vocabulary

- Worktree:
- Operator:
- Feature agent:
- Task:
- Attempt:
- Winner:
- Batch:

## Repo Contracts To Reuse

- `AGENTS.md`
- `docs/INDEX.md`
- `.codex/skills/*`
- `<RELEVANT_RUNBOOKS>`

## Workflow (Default)

1. Intake and scope confirmation
2. Draft PR early for non-trivial work
3. Implement in scoped branch/worktree
4. Run required verification
5. UI approval loop (if UI impact exists)
6. Merge to `<TARGET_BRANCH>`
7. Run release/deploy pipeline

## Role Boundaries

- Operator responsibilities:
- Feature agent responsibilities:
- Forbidden actions by role:

## UI Approval Loop

- branch/commit must be stated
- reviewer gets 2-5 bullet checklist
- explicit approval required before merge

## Handoff Packet Template

- Goal:
- Scope summary:
- Area:
- UI impact:
- Diff summary:
- Verification:
- Risks:
- Rollback:
- Open questions:

## Release Chain

- preview/staging preflight:
- production release:
- backend deployment coupling:

## Guardrails

- no silent policy changes
- no destructive git actions without explicit approval
- no production mutation shortcuts outside runbooks

## Common Scenarios

- tiny local fix
- UI-heavy feature with variants
- backend/schema change
- parallel multi-branch release window
