# Docs Framework

This folder is a reusable documentation operating system for engineering repos.
It turns documentation into a compounding asset instead of a static wiki.

Use it when you want:
- clear routing across nested docs
- strict source-of-truth hierarchy
- agent-safe operating contracts
- durable playbooks that improve with every hard problem solved

## What This Encodes

This framework captures recurring patterns from high-discipline repos:
- root `AGENTS.md` as global contract and router
- workspace `AGENTS.md` files as local operating guides
- workspace `README.md` files as deep implementation references
- one canonical strategy doc for multi-agent and release workflows
- skills with `SKILL.md` plus focused `references/` and `scripts/`
- explicit canonical vs working vs legacy docs lifecycle

## Folder Map

- `framework/`: philosophy, hierarchy, doc contracts, compound loop
- `starter/`: copy-ready templates and a recommended tree
- `playbooks/`: setup and growth workflows
- `checklists/`: quality gates and review cadences

## Quick Start (Any Repo)

1. Copy this folder into the target repo root.
2. Open `starter/recommended-tree.md` and create the missing directories/files.
3. Apply templates from `starter/templates/` and replace placeholders.
4. Mark canonical docs using `starter/templates/docs-index.template.md`.
5. Run the adoption playbook in `playbooks/01-bootstrap.md`.
6. Start the compound loop in `framework/04-compound-engineering-loop.md`.

## Operating Rule

Do not treat docs as writing tasks. Treat docs as production infrastructure:
- contracts for agents
- guardrails for risky work
- repeatable workflows for shipping
- rollback-ready records for failures and incidents

## Maturity Path

- Bootstrap: one root guide, one workspace guide per app/package, one docs index
- Operational: canonical strategy, runbooks, checklists, trigger phrases
- Scaled: parallel lanes, role boundaries, UI approval contracts, cloud handoff packets
- Hardened: incident-to-doc updates, security hardening rhythm, regular drift audits
