# TRiADA standard

**Status:** Version 1.0 draft for review · **Polski:** [triada.pl.md](triada.pl.md)

This file is the only source of the methodology's rules. Other documents refer to them by identifier, e.g. T1.1. A project may adopt an exception to a rule if it records it in its local `AGENTS.md` (T8.3).

## T1. Roles and permissions

- **T1.1 Originator and designer** (below: owner) sets the goal, users, direction, priorities and budget. Settles disputes, approves significant choices and accepts the result.
- **T1.2 Concept partner, analyst and architect** (below: architect) analyses the project and user needs, designs the UX and architecture, compares technologies, proposes parameters, prepares instructions and verifies reports. May write analyses and documentation. Also reports errors in their own recommendations.
- **T1.3 Developer** verifies feasibility, reports risks and carries out the approved scope. Writes application code, configuration, tests and scripts, checks results and updates documentation. By default, only this role changes code.
- **T1.4 Assignment.** A role may be held by a person, a team or an AI tool. The project records who holds it. The owner role is held by a person, or by a group of people with one named person who has the final say.
- **T1.5 Combining roles.** One person or tool may hold several roles. The project then records how it ensures an independent review of the result, e.g. by another person, another tool or a separate session that receives the criteria and raw results.
- **T1.6 Three kinds of decision.** Assign every matter to one of these groups:

| Kind | Who decides | Examples |
|---|---|---|
| Routine developer decision | Developer, within the task's limits | variable name, test layout, parameter value within an approved range |
| Proposal that needs review | Architect reviews it and passes T1.7 matters to the owner | another way of doing the work, an extra test, a change in the order of work |
| Reserved decision | Owner | matters listed in T1.7 |

- **T1.7 Owner's consent** is required before a significant change to architecture, costs, data or product scope, and before publication. When it is unclear whether a change is significant, treat it as significant.
- **T1.8 Settled matters.** Do not ask again about a matter already settled within the same scope. Return to it when new evidence appears, the scope changes or the reassessment condition is met.
- **T1.9 Contradictions.** When agreed points contradict each other, describe the contradiction and its effects, name the person who should settle it, and continue work that does not depend on it.

## T2. Evidence and states

- **T2.1 Kinds of statement.** Keep these separate in documents:

| Kind | Meaning |
|---|---|
| Fact | Confirmed by a named source: a file, measurement or document |
| Assumption | Accepted without confirmation so that work can continue |
| Hypothesis | A possible explanation, with a way to check it |
| Proposal | A possible action that has not been assessed yet |
| Recommendation | The action indicated after comparing options |
| Decision | A ruling by an authorised person, with a date and scope |

- **T2.2 Decision state:** proposed, accepted, deferred, rejected or superseded.
- **T2.3 Implementation state:** not started, in progress, implemented or rolled back. Name the environment it applies to.
- **T2.4 Verification state:** not verified, partly verified, verified or not met. Record it separately, because implementation does not confirm correctness.
- **T2.5 Expectation and measurement.** Record the expected result before the work. Enter the measured result only after measuring, together with the environment and the method. If there was no measurement, write "not measured".
- **T2.6 History.** Do not delete deferred, rejected or superseded decisions. For a deferral, give the condition for returning to it. For a rejection, give the reason. For a superseded decision, give the new decision's identifier. The new decision refers to the previous one.

## T3. Workflow

- **T3.1 The full path** applies to changes with significant consequences, in particular T1.7 matters.

| Step | Led by | Receives | Passes on |
|---|---|---|---|
| 1. Idea | Owner | a need or problem | a description of the user, expected result and constraints |
| 2. Inventory | Architect, helped by the developer | the description from step 1, access to the project | a list of existing solutions, decisions, versions and measurements |
| 3. Design | Architect | the description and inventory | the user path, data flow and component responsibilities |
| 4. Options | Architect, with the developer assessing feasibility | the design | a comparison, a recommendation, the unknowns and how to check them |
| 5. Decision | Owner | the decision record | a ruling with its scope |
| 6. Instructions | Architect | the accepted decision | a task with acceptance criteria |
| 7. Implementation | Developer | the task | the change, test results and a report |
| 8. Review and acceptance | Architect reviews the report, owner accepts | the report and raw results | the acceptance result and an updated register |

- **T3.2 The short path** applies to a small, easily reversible fix outside T1.7. Recording four things is enough, e.g. in the commit message: goal, limits, check and result.
- **T3.3 Changing paths.** If a small fix turns out to have T1.7 consequences, stop that part of the work and go to step 4.
- **T3.4 Feasibility issues.** The developer reports a problem with the task before carrying out the part that depends on it. They do not change acceptance criteria on their own.
- **T3.5 Independent review.** The reviewer compares the report with the criteria and evidence. The developer's statement alone is not evidence.

## T4. Design and technology selection

- **T4.1 The user's goal** is the starting point. Assess the number of steps, mobile devices, accessibility, keyboard use, loading, empty results, errors and recovery of work.
- **T4.2 Flow.** Trace the path from the interface to the data source and integrations. Mark what exists in code, what works only in a prototype and what is only planned.
- **T4.3 Options.** Compare at least the current state, the smallest fix and a justified replacement. If one of them does not exist, explain why.
- **T4.4 Shared criteria.** Assess every option for functionality, UX quality, compatibility, security, privacy, licence, support, performance, maintenance, costs, vendor dependence and reversibility. Mark an irrelevant criterion "not applicable" and give the reason.
- **T4.5 A recommendation** uses one of these terms: keep, configure, optimise, consider replacing, replace, retire, defer. Give the evidence, the strongest argument against it and the reassessment condition.
- **T4.6 A database change** requires covering queries, indexes, locks, connections, transactions, consistency, backups, restoration and cutover. Also describe what a rollback does to records created after the migration.
- **T4.7 Index and data source.** An additional search index is a copy that can be rebuilt from the source. It needs synchronisation and may be briefly out of date. Replacing the data source moves the place where the authoritative record lives, so it needs a migration and rollback plan under T4.6.
- **T4.8 Neutrality.** The standard does not name a language, database, vendor or tool. The choice belongs to the project.

## T5. Parameters

- **T5.1 A parameter description** covers the name, meaning, type, unit, configuration location, current value and its source, proposal, allowed range, dependencies, measurement of effects and how to revert.
- **T5.2 Levels.** Separate product, application, infrastructure and test settings.
- **T5.3 Unknown value.** If the current value has not been read, enter "unknown" and how to find it. Do not present a default from documentation as the current value.
- **T5.4 One change at a time.** When measuring effects, change one parameter and keep the other conditions the same.
- **T5.5 Secrets.** Record a secret's name and storage location. Never record its value.

## T6. Tests and verification

- **T6.1 Match tests to risk.** Consider correctness, integrations, regressions, accessibility, performance and restoration. Justify omissions.
- **T6.2 Acceptance criteria** must be checkable. Each has an identifier, a method of checking and an expected result.
- **T6.3 Run an overload test** only in an environment whose owner has agreed to its use. The plan covers synthetic data, a traffic profile, limits, stop criteria and a check that the system returns to normal.
- **T6.4 Honest results.** Report the tests that were run, failed and skipped. Do not remove a test or weaken a criterion to get a positive result.

## T7. Documents

- **T7.1 A shared identifier** links the decision record, task and report, e.g. `ABC-001-D`, `ABC-001-T` and `ABC-001-R`.
- **T7.2 The decision record** links the problem with evidence, options, costs, a recommendation, the owner's decision and a reassessment date or condition. Template: [decision.md](../templates/decision.md).
- **T7.3 The task** states the decision, goal, scope, exclusions, order, tests, acceptance and rollback. Template: [task.md](../templates/task.md).
- **T7.4 The report** shows the result of every criterion, changed files, tests run and skipped, deviations, risks and open matters. Template: [report.md](../templates/report.md).
- **T7.5 The decision register** gives the identifier, decision state, implementation state and verification state. A project has one register in a stated location.
- **T7.6 Privacy.** A document contains no secrets and no personal data beyond what its purpose needs. Before publication, also check for internal addresses and details of other projects.

## T8. The standard's version in a project

- **T8.1 Local copy.** A project keeps the version of the standard and templates it uses, so that an agent knows the rules without network access.
- **T8.2 Identifier.** A project records the full identifier of the commit its copy came from, or an existing released version. It does not follow a branch automatically.
- **T8.3 Local rules** take precedence over the standard. An exception names the rule, the reason and the owner's decision.
- **T8.4 An update** requires a review of the differences and the owner's decision. The adoption guide in the TRiADA repository describes how.
- **T8.5 Permanent identifiers.** A rule number does not change its meaning and is not reused. A withdrawn rule stays in the standard with a note.
