# Template: implementation task

**Polski:** [task.pl.md](task.pl.md) · **Rules:** [TRiADA standard](../standards/triada.md), parts T3 and T6

Prepare it once the decision is accepted. The developer should be able to do the task without knowing earlier conversations. Copy the content below the line.

---

# [ABC-001]-T: [subject]

- Decision: [ABC-001]-D, accepted [YYYY-MM-DD]
- Developer: [who]
- Starting point: [branch and commit]

## Goal

[The result for the user in one or two sentences.]

## Scope

- [what to change, with paths if known]

## Exclusions

- [what not to change and what this consent does not cover]

## Developer's discretion

[Routine decisions and approved parameter ranges. Other matters follow T1.6.]

## Order

1. Check feasibility and the starting state. Report discrepancies.
2. [next step]
3. Run the tests and prepare report [ABC-001]-R.

## Acceptance criteria

| Criterion | Method of checking | Expected result |
|---|---|---|
| K1 | [command or action] | [value] |

## Tests

[Correctness, integrations, regressions, accessibility, performance and restoration. Justify omissions. Overload tests only under T6.3.]

## Rollback

- When: [condition]
- How: [steps]
- What happens to data created after implementation: [content]
- How to confirm the return: [check]
