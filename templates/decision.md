# Template: decision record

**Polski:** [decision.pl.md](decision.pl.md) · **Rules:** [TRiADA standard](../standards/triada.md), parts T2, T4 and T5

Use it for changes with significant consequences. For a small fix, the short path in T3.2 is enough. Copy the content below the line.

---

# [ABC-001]-D: [subject]

- Decision state: proposed
- Author and date: [who, YYYY-MM-DD]
- Supersedes: [identifier or none]

## Problem and user

[Who has the problem, in what situation, what result they want and what the constraints are.]

## Evidence and unknowns

| Kind | Statement | Source or way to check |
|---|---|---|
| Fact | [content] | [file, measurement, document] |
| Assumption | [content] | [what would undermine it] |
| Hypothesis | [content] | [how to check] |

## Current state and flow

[The path from the interface to the data source. Mark what is in code, in a prototype and in plans.]

## Options

| Criterion | W0: current state | W1: smallest fix | W2: replacement |
|---|---|---|---|
| Functionality | | | |
| UX quality and accessibility | | | |
| Compatibility | | | |
| Security | | | |
| Privacy | | | |
| Licence | | | |
| Support | | | |
| Performance | | | |
| Maintenance | | | |
| Implementation and running cost | | | |
| Vendor dependence | | | |
| Reversibility | | | |

[For a database change, add the analysis required by T4.6 and T4.7.]

## Parameters

Repeat the table for each parameter. Do not enter secret values.

| Field | Content |
|---|---|
| Name and meaning | |
| Level | [product, application, infrastructure or test] |
| Type and unit | |
| Configuration location | |
| Current value and source | |
| Proposal | |
| Allowed range | |
| Dependencies | |
| Measurement of effects | |
| Reverting | |

## Recommendation

- Term from T4.5: [e.g. optimise]
- Option and evidence: [content]
- Strongest argument against: [content]
- Expected result: [values before measurement]
- Reassessment: [date or condition]

## Owner's decision

- Ruling: [accepted, deferred, rejected]
- Scope and exclusions: [content]
- Reason or condition for returning: [content]
- Who and when: [person, YYYY-MM-DD]
