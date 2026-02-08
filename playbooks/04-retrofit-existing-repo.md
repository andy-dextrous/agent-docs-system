# Playbook 04: Retrofit Existing Repo

## Goal

Adopt this framework without rewriting all existing docs.

## Step 1: Inventory Current Docs

Collect:
- all `AGENTS.md` files
- all workspace `README.md` files
- all strategy/runbook docs
- all skills
- all working and legacy notes

## Step 2: Classify

For each doc, assign one status:
- canonical
- active working
- legacy

Record the result in `docs/INDEX.md`.

## Step 3: Resolve Conflicts

When two canonical docs conflict:
1. choose one authority
2. merge missing value into authority doc
3. downgrade or archive the duplicate

## Step 4: Install Router Contracts

Update root and workspace guides so every domain has:
- read-first pointer
- local conventions
- verification policy

## Step 5: Introduce Missing Guardrails

Backfill:
- role boundaries
- mode triggers
- UI approval contract
- release and rollback constraints

## Step 6: Promote Repeatable Work

Convert repeated task families into skills or checklists.

## Step 7: Freeze And Review

After retrofit:
- run `checklists/doc-quality-gate.md`
- run first monthly review cadence
- avoid major rewrites for one cycle; patch only high-signal gaps
