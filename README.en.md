# TRiADA

**Human–AI Collaboration & Engineering Framework**

From idea, through architecture, to implementation.

**Status:** Version 1.0 draft for review · **Polski:** [README.md](README.md)

TRiADA organises how people and AI tools work together on software. It sets out who decides, who designs, who writes the code and how you know the result is correct. It consists of Markdown documents. It needs no installation and no account with a particular AI vendor.

## Three roles

| Role | Responsible for | Limit |
|---|---|---|
| Originator and designer (owner) | goal, priorities, budget, significant decisions and acceptance | does not have to settle routine code details |
| Concept partner, analyst and architect | analysis, UX, architecture, options, instructions and report review | does not approve reserved matters and by default does not change code |
| Developer | feasibility, code, tests, documentation and the report | does not extend the scope or publish without consent |

Different people and tools can hold these roles. The owner is always human. Details: [Roles and permissions](standards/triada.md#t1-roles-and-permissions).

## Quick start

1. **Divide responsibility.** Copy the standard and templates into your project using the [adoption guide](docs/adoption.md). Assign the roles in the [AGENTS.md section](templates/project-agents.md).
2. **Describe the problem.** Record who has it, what result they want and what is already known. For a significant change, use the [decision record](templates/decision.md).
3. **Compare solutions.** Set out the current state, the smallest fix and a replacement. The architect gives a recommendation and the argument against it.
4. **Approve the choice.** The owner enters the decision, scope and date.
5. **Hand over the task.** The architect fills in the [implementation task](templates/task.md) with checkable criteria.
6. **Check the result.** The developer fills in the [report](templates/report.md), the architect compares it with the evidence and the owner accepts the work.

Already have a project with its own `AGENTS.md`? Go to the path for an [existing project](docs/adoption.md#existing-project). You will keep your current rules.

A small, easily reversible fix does not need a record. Write down the goal, limits, check and result.

## Example

In a fictional book catalogue, filters sometimes lose results. [Example KAT-001](examples/catalog.md) compares an interface change, a query improvement and a separate search engine. It takes the chosen solution through the decision, task and report, and shows how to mark a criterion that was not checked.

## Documents

| Document | When to use it |
|---|---|
| [Standard](standards/triada.md) | When you need the exact rule |
| [Adoption](docs/adoption.md) | When starting, updating or stopping |
| [AGENTS.md section](templates/project-agents.md) | When assigning roles and local rules |
| [Decision record](templates/decision.md) | Before a significant change |
| [Implementation task](templates/task.md) | Once the decision is accepted |
| [Report](templates/report.md) | After implementation |
| [Example](examples/catalog.md) | When you want to see completed documents |
| [Changelog](CHANGELOG.md) | Before updating |
| [Maintenance rules](AGENTS.md) | Before changing this repository |

## How to check your adoption

1. Go through the [Checking](docs/adoption.md#checking) list in the adoption guide.
2. Give an agent only the project's files and ask who approves an architecture change, what the developer may do and where the decision register is.
3. Compare the answers with `AGENTS.md`. A mismatch means the agent did not load the file or the rule is unclear.

## Status and terms of use

This is material for review. There is no release or tag. The repository contains no licence, and the project owner will set the terms of reuse before announcing an open release.
