# Document Contracts

Each document type has a fixed job, required sections, and update triggers.

## 1) Root `AGENTS.md`

Job:
- define global constraints, workflows, safety rules, and routing

Required sections:
- Routing for agents
- Product engineering principles
- Documentation sources of truth
- Working modes and trigger phrases
- Role boundaries and escalation rules
- Build/test/release commands
- Multi-agent conflict policy

Update triggers:
- workflow change
- release policy change
- new critical tool or environment rule

## 2) Workspace `AGENTS.md`

Job:
- constrain area-specific behavior for one app/package

Required sections:
- Canonical docs for this area
- Local coding conventions
- UI/data patterns to copy
- Verification expectations
- Related skills

Update triggers:
- new local pattern
- area-specific bug class discovered
- local workflow friction repeated twice

## 3) Workspace `README.md`

Job:
- deep technical guide for architecture, workflows, and operations

Required sections:
- Table of contents
- Product context and objectives
- Setup and environment
- Architecture and module map
- Core workflows (build/test/release)
- Safety and troubleshooting
- Known constraints and future direction

Update triggers:
- architecture changes
- command changes
- production workflow changes

## 4) Canonical Strategy Doc (`docs/...`)

Job:
- explain end-to-end operating model for complex workflows

Required sections:
- north stars
- vocabulary
- contracts and references
- role boundaries
- approval loop
- handoff templates
- common scenarios

Update triggers:
- recurring coordination failures
- scaling from single lane to parallel lanes
- new release or review model

## 5) Skill (`.codex/skills/<name>/SKILL.md`)

Job:
- executable procedure for repeatable task families

Required sections:
- overview
- intake requirements
- workflow
- verification
- output contract
- references/scripts

Update triggers:
- recurring task in same domain
- repeated mistakes in same workflow
- missing guardrail discovered during incident

## 6) Docs Index (`docs/INDEX.md` or equivalent)

Job:
- classify docs as canonical, active working, or legacy

Required sections:
- canonical docs
- active working docs
- archive docs
- lifecycle rules

Update triggers:
- new canonical file
- working doc closed or superseded
- archive move

## Contract Quality Rules

- Every operational doc has a "read this first" pointer.
- Every policy doc has explicit trigger phrases if mode switching exists.
- Every runbook has copy-ready commands.
- Every risky workflow includes rollback steps.
- Every doc includes ownership and "when to update" criteria.
