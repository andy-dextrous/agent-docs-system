# Playbook 02: Grow And Govern

## Goal

Scale docs quality as the repo and team grow, without creating noise.

## Weekly Loop

1. Review active working docs for repeated friction.
2. Promote only proven rules into canonical docs.
3. Archive stale working docs.
4. Update issue log with open operating risks.

## Monthly Loop

Run `checklists/monthly-compound-review.md`:
- drift audit
- policy conflict audit
- release and safety gap audit
- skill coverage audit

## Promotion Rules (Working -> Canonical)

Promote a rule when:
- it solved a recurring problem
- it applies beyond one branch/session
- it can be written as a stable contract

Do not promote:
- temporary experiments
- branch-specific details
- one-time incident narration

## Documentation Debt Signals

If any signal appears twice, update docs:
- repeated "where is this documented?" questions
- repeated wrong-branch releases
- repeated role confusion in review flow
- repeated missing env/setup steps

## Ownership Model

Assign owners:
- root policy owner
- area doc owners
- strategy/runbook owner
- skills owner

Ownership means:
- review incoming changes
- keep commands current
- resolve contradictions

## Change Governance

Use `checklists/doc-change-proposal-template.md` for non-trivial policy edits.
Require:
- exact section to change
- why now
- risk of not changing
