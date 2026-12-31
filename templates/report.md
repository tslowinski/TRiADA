# Template: implementation report

**Polski:** [report.pl.md](report.pl.md) · **Rules:** [TRiADA standard](../standards/triada.md), parts T2 and T6

The developer fills in the report, the architect the review and the owner the acceptance. Copy the content below the line.

---

# [ABC-001]-R: [subject]

- Task: [ABC-001]-T
- Developer and date: [who, YYYY-MM-DD]
- Branch and commit: [name, SHA]
- Implementation: [state from T2.3 and environment]
- Verification: [state from T2.4]

## Summary

[What changed for the user and what was not achieved.]

## Criteria results

| Criterion | Expected | Measured | Assessment | Evidence and environment |
|---|---|---|---|---|
| K1 | [value from the task] | [value or "not measured"] | [met, not met, not checked] | [command, file, version] |

## Changed files

| File | Change |
|---|---|
| [path] | [description] |

## Tests

| Test | Result | Notes |
|---|---|---|
| [name] | [passed, failed, skipped] | [reason for skipping, or the error] |

## Deviations, risks and open matters

- Deviations from the task: [content or none]
- Risks: [content and safeguard]
- To be settled: [matter and authorised person]

## Independent review

Completed by: [who, YYYY-MM-DD]

- [ ] Every criterion in the task has a result and evidence.
- [ ] Measured values are separate from expected ones.
- [ ] Selected results were reproduced or checked against raw data: [which].
- [ ] The changed files are within scope.
- [ ] Skipped tests are justified.
- [ ] The rollback method is workable.
- [ ] The report contains no secrets or unnecessary personal data.

Conclusion: [content]

## Owner's acceptance

- Result: [accepted, accepted with comments, returned]
- Comments and further tasks: [content]
- Who and when: [person, YYYY-MM-DD]
- [ ] The decision register has been updated.
