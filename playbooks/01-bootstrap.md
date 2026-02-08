# Playbook 01: Bootstrap A Repo

## Goal

Install a complete docs operating system in 60 minutes.

## Step 1: Create Core Files

Create:
- `AGENTS.md`
- `docs/INDEX.md`
- `docs/<CANONICAL_STRATEGY_DOC>.md`
- one `AGENTS.md` and `README.md` per app/package area

Use templates from `starter/templates/`.

## Step 2: Define Canonical Docs

In `docs/INDEX.md`:
- list canonical docs
- list active working docs
- list legacy docs
- add lifecycle rules

## Step 3: Add Routing

In root `AGENTS.md`, add a clear router:
- if working in area X, read docs A then B
- if working in area Y, read docs C then D

## Step 4: Add Guardrails

Document:
- irreversible command restrictions
- release/deploy ownership
- UI approval contract
- multi-agent conflict policy

## Step 5: Add Skills For Repeatable Work

Only add skills for tasks that are:
- frequent
- risky
- expensive to relearn

## Step 6: Run First Quality Gate

Use `checklists/doc-quality-gate.md` to validate:
- no policy conflicts
- no missing read-first pointers
- no orphan docs without ownership

## Step 7: Start Working Docs Lifecycle

Create `docs/working/issue-log.md`.
Begin capturing:
- repeated failures
- command gotchas
- unresolved operating questions
