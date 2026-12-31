# Example: missing results in a book catalogue

**Polski:** [catalog.pl.md](catalog.pl.md) · **Rules:** [TRiADA standard](../standards/triada.md)

**All data is fictional.** This covers the project, people, dates and numbers, including those in the "Measured" column. They show how to fill in the documents and are not the result of a real test.

Case KAT-001 goes through three documents: the [decision record](#kat-001-d-decision-record), the [task](#kat-001-t-task) and the [report](#kat-001-r-report). Each was made from a template in the [templates](../templates/decision.md) directory and leaves out fields that add nothing in this case.

## Starting point

A reader selects a language and subject in the catalogue. Sometimes they see an empty list even though the library has matching books. The owner wants the filters to show every matching item and the catalogue to stay fast on a phone. They do not plan any new running costs.

## KAT-001-D: decision record

- Decision state: accepted
- Author and date: architect, 2030-01-10
- Supersedes: none

### Evidence and unknowns

| Kind | Statement | Source or way to check |
|---|---|---|
| Fact | 13 of 60 reference queries return an incomplete list | Comparison with a list prepared directly from the data |
| Fact | The application fetches the 200 most relevant books and only then applies the filters | Reading the query code |
| Fact | p95 latency is 180 ms | Measurement in the test environment |
| Assumption | The 60 queries represent catalogue use well | A comparison with anonymous filter statistics could undermine it |
| Hypothesis | Matching books outside the first 200 are lost before filtering | Apply the filters before the limit and repeat the measurement |

Flow: filter form → catalogue service → book database → filtering in the service → list. All of these exist in code. A separate search engine does not exist even as a prototype.

### Options

| Criterion | W0: current state | W1: interface change | W2: query improvement | W3: separate search engine |
|---|---|---|---|---|
| Functionality | Loses results | Still loses results | Filtering before the limit removes the suspected cause | Could remove the cause and add new features |
| UX quality and accessibility | Empty list with no explanation | A message and a button to clear filters | Full list, the message can be added | Depends on separate interface work |
| Compatibility | No change | No change | Same service interface | New integration |
| Security | No change | No change | No change | One more service to secure |
| Privacy | No change | No change | No change | Queries reach another component |
| Licence | No change | No change | No change | To be checked once a product is chosen |
| Support | Current team | Current team | Current team | New knowledge needed |
| Performance | p95 180 ms | No change | To be measured, target up to 300 ms | Unknown |
| Maintenance | Reader complaints | Small | One additional database index | Synchronisation and monitoring |
| Implementation and running cost | None | 1 day, no running cost | 3 days, no running cost | 15 days and a running service cost |
| Vendor dependence | No change | No change | No change | Possible |
| Reversibility | Not applicable, no change | Easy | Easy, no data changes | Medium, the database remains the source |

W3 adds an index that can be rebuilt from the database. It does not replace the data source (T4.7). W2 adds an index on the language and subject fields to the current database. It speeds up reads, but takes up space and slows writes slightly.

### Parameter

| Field | Content |
|---|---|
| Name and meaning | `catalog.candidate_limit`, the largest number of books passed to sorting |
| Level | Application |
| Type and unit | Integer, books |
| Configuration location | Catalogue service configuration file |
| Current value and source | 200, read from the configuration file |
| Proposal | The smallest of 200, 500 and 1000 that meets K1 and K2 |
| Allowed range | 200–1000 |
| Dependencies | Filtering order, database index, service memory |
| Measurement of effects | Completeness of 60 queries and p95 latency on the same data |
| Reverting | Restore 200 and restart the service |

### Recommendation

- **Optimise** the query according to W2 and add the message from W1. The code shows that the limit works before the filters. W1 alone would explain the missing results but would not bring them back.
- **Defer** W3. Current needs do not justify the running cost and synchronisation.
- Strongest argument against: the limit still exists, so the problem may return as the catalogue grows.
- Expected result: 60 of 60 complete lists and p95 up to 300 ms.
- Reassessment: when the largest filtered set exceeds 800 books or p95 exceeds 300 ms.

### Owner's decision

W2 with the message from W1 was accepted. W3 was deferred until the reassessment condition is met. The consent covers the test environment and a limit of 200–1000. Releasing it to readers requires separate consent. Owner, 2030-01-11.

## KAT-001-T: task

- Decision: KAT-001-D, accepted 2030-01-11
- Developer: developer

**Goal:** after selecting filters, the reader sees every matching book or a clear message that there are none.

**Scope:** filters applied in the query before the limit, an index on the language and subject fields, an empty-list message with a button to clear filters, choosing the limit.

**Exclusions:** a separate search engine, changes to sorting, changes to book data and release to readers.

**Developer's discretion:** choosing the limit from 200, 500 and 1000 according to the rule in the record.

**Order:**

1. Repeat the measurement of the starting state on a fictional set of 40,000 books.
2. Add the index and apply the filters before the limit.
3. Measure limits of 200, 500 and 1000. Change only the limit.
4. Add the message, run the tests and prepare the report.

| Criterion | Method of checking | Expected result |
|---|---|---|
| K1 | Comparison of 60 queries with the reference list | 60 of 60 complete lists |
| K2 | p95 of 1000 consecutive requests, one at a time, after 100 warm-up requests | Up to 300 ms |
| K3 | Filters with no matching books on a 360 px wide screen | Message and button visible |
| K4 | Using the filters and button with the keyboard only | All actions possible |
| K5 | Reading the message with a screen reader | Message read out without moving focus |

**Measuring completeness:** for each query, compare the identifiers of the returned books with the reference list. A list is complete when the two sets are equal. One missing or extra book makes the list incomplete.

**Skipped tests:** overload, because the traffic profile does not change. K2 measures latency for single requests.

**Rollback:** if completeness drops or p95 exceeds 300 ms, restore the previous service version and the limit of 200, then remove the index. Book data stays unchanged. A measurement matching the starting state confirms the return: 47 of 60 and about 180 ms.

## KAT-001-R: report

- Task: KAT-001-T
- Developer and date: developer, 2030-01-16
- Implementation: implemented in the test environment, not started for readers
- Verification: partly verified

### Choosing the parameter

| Setting | Complete lists | p95 |
|---|---|---|
| Starting state, limit 200, filters after the limit | 47 of 60 | 180 ms |
| Filters before the limit, limit 200 | 56 of 60 | 150 ms |
| Filters before the limit, limit 500 | 59 of 60 | 190 ms |
| Filters before the limit, limit 1000 | 60 of 60 | 240 ms |

The value 1000 was chosen as the smallest tested value that meets K1 and K2. The largest filtered set had 640 books, so a limit of 500 was not enough. The measurement confirmed the hypothesis in the record: the change of order alone fixed 9 queries, and the higher limit fixed the remaining 4.

### Criteria results

| Criterion | Expected | Measured (fictional data) | Assessment | Evidence and environment |
|---|---|---|---|---|
| K1 | 60 of 60 | 60 of 60 | Met | Comparison log, test environment |
| K2 | Up to 300 ms | 240 ms | Met | Log of 1000 requests, test environment |
| K3 | Message and button | Both visible | Met | 360 px screenshot |
| K4 | All actions | All possible | Met | List of steps performed |
| K5 | Message read out | Not measured | Not checked | No screen reader in the environment |

"Expected" was copied from the task written before implementation. "Measured" comes from the measurement logs. For K5, no result was entered on the basis of the code alone.

### Changes, tests and risks

| File | Change |
|---|---|
| `catalog/query` | Filters before the limit |
| `catalog/config` | Limit changed from 200 to 1000 |
| `catalog/migrations/add-filter-index` | Index on the language and subject fields |
| `catalog/ui/empty-state` | Message and button |

- Tests: correctness and sorting regression passed, rollback passed, screen reader and overload skipped.
- Deviations: the K5 check was not carried out.
- Risk: a set larger than 1000 books will be incomplete again. The 800 condition in the record leaves time to react.
- To be settled by the owner: K5 and consent to release to readers.

### Independent review

The architect recalculated K1 and K2 from the measurement logs and got the same values. The files are within scope. They recommended checking K5 before release to readers. 2030-01-17.

### Owner's acceptance

Accepted with comments, 2030-01-18. Release to readers waits for K5, which a separate task, KAT-002, will check.

Register entry:

| Identifier | Subject | Decision | Implementation | Verification | Supersedes or superseded by |
|---|---|---|---|---|---|
| KAT-001 | Complete results after filtering | Accepted, W3 deferred | Implemented in the test environment | Partly verified, K5 missing | None |

## For comparison: the short path

A typo on the "Clear fliters" button does not need a decision record (T3.2). This description is enough:

- Goal: correct the label to "Clear filters".
- Limits: the button text only.
- Check: open an empty list and read the button.
- Result: the label is correct.
