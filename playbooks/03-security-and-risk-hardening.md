# Playbook 03: Security And Risk Hardening

## Goal

Make docs actively prevent security mistakes and high-impact operational errors.

## Core Controls To Document

1. Secrets safety:
- where secrets may live
- where secrets must never appear
- redaction expectations for logs and tickets

2. Production access:
- read-only data access path
- mutation/deploy approvals
- command ownership by role

3. Release controls:
- required branch/commit source for releases
- preview-before-production policy
- rollback command path

4. UI approval controls:
- explicit human approval requirement
- review checklist structure
- branch switching ownership

## Hardening Cadence

- Weekly:
  - scan for leaked secret patterns in docs and scripts
  - verify critical commands still match reality
- Monthly:
  - run a release drill using current docs only
  - identify missing safety steps
- Quarterly:
  - revalidate access model, role boundaries, and escalation paths

## Incident-To-Doc Rule

If a high-risk mistake happens:
1. capture root cause in issue log
2. patch canonical doc in smallest possible section
3. add a checklist item that would have prevented it
4. schedule follow-up review in the next monthly cadence

## Minimum Security Section For Root `AGENTS.md`

Include explicit bullets for:
- no credential commits
- no production mutations outside runbooks
- no hidden bypass flags
- required approval gates for shipping actions
