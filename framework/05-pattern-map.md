# Pattern Map

This map converts observed high-value documentation patterns into reusable system rules.

## Pattern 1: Router-First Entry

Observed behavior:
- top-level policy doc routes readers by domain before any detailed guidance

Framework rule:
- every root contract includes a "Routing For Agents" section with explicit read order

## Pattern 2: Canonical Depth Split

Observed behavior:
- short policy contracts in `AGENTS.md`
- deep implementation detail in workspace `README.md`

Framework rule:
- policy lives in agent guides, implementation depth lives in README files

## Pattern 3: Canonical vs Working vs Legacy Lifecycle

Observed behavior:
- docs are not treated equally; authority is explicit

Framework rule:
- maintain lifecycle registry (`docs/INDEX.md`) and enforce promotion/archive rules

## Pattern 4: Trigger Phrases + Mode Contracts

Observed behavior:
- workflow modes are activated via natural-language trigger phrases

Framework rule:
- operational mode changes must define trigger phrases, entry rules, and exit rules

## Pattern 5: Role-Bound Ownership

Observed behavior:
- branch switching, release actions, and merge control are role-scoped

Framework rule:
- define Operator vs Feature responsibilities and forbidden actions explicitly

## Pattern 6: Handoff Packet Discipline

Observed behavior:
- cloud/parallel work requires standard handoff fields before integration

Framework rule:
- use a mandatory packet template for non-trivial or distributed work

## Pattern 7: Skills As Stable Procedure Units

Observed behavior:
- frequent/high-risk tasks are codified as skills with references/scripts

Framework rule:
- create skills only for repeatable task families with clear verification contracts

## Pattern 8: Compound Engineering Feedback Loop

Observed behavior:
- non-trivial problems are turned into permanent process upgrades

Framework rule:
- run detect -> capture -> codify -> review loop on a recurring cadence
