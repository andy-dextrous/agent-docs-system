# Compound Engineering Loop

Use this loop to make docs stronger after each real problem.

## Loop

1. Detect:
- A failure, delay, confusion, or repeated manual step happened.

2. Classify:
- Policy gap, routing gap, runbook gap, tooling gap, or ownership gap.

3. Capture:
- Root cause in 2-4 bullets.
- Exact commands or steps that fixed it.
- Gotchas that waste time if forgotten.

4. Codify:
- Update the smallest canonical doc that prevents recurrence.
- If it is repeatable, create or update a skill/checklist.

5. Operationalize:
- Add trigger phrases, role boundaries, or decision gates as needed.
- Add a verification or rollback step if risk exists.

6. Review:
- During weekly/monthly review, verify the new rule prevented repeats.

## Update Pattern

Prefer small updates:
- one new section
- one checklist item
- one router bullet
- one command correction

Avoid:
- broad rewrites during incident response
- adding duplicate guidance in multiple canonical docs

## Suggested Cadence

- Weekly: scan active working docs and issue logs for repeat pain.
- Monthly: run `checklists/monthly-compound-review.md`.
- Quarterly: archive stale docs and collapse duplicate playbooks.
