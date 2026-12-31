# Adopting TRiADA in a project

**Status:** Version 1.0 draft for review · **Polski:** [adoption.pl.md](adoption.pl.md)

You only need the files from this repository. The commands assume Git and a POSIX-compatible shell. You can also download an archive of the chosen commit and copy the files by hand.

## What the project should contain

| Path in your project | Purpose |
|---|---|
| `docs/triada/standards/` | Rules the agent reads without network access |
| `docs/triada/templates/` | Templates for records, tasks and reports |
| `AGENTS.md` | Roles, local rules, exceptions, version and decision register |
| `CLAUDE.md` with the line `@AGENTS.md` | Only if your tool reads this file |

Copy both directories in full so that the links between them work. The two language versions are equivalent. Point to one of them in `AGENTS.md`. Check your tool's documentation to see which instruction file it loads. If it does not read `AGENTS.md`, point it to that file when you start work.

## Copying a chosen version

There are no releases or tags yet. Choose a commit, review it and record its full identifier. In the examples, `TRIADA` is the directory with a clone of this repository and `PROJECT` is your project's directory.

```sh
TRIADA=/path/to/triada
PROJECT=/path/to/project
SHA=$(git -C "$TRIADA" rev-parse HEAD)
echo "$SHA"

mkdir -p "$PROJECT/docs/triada"
git -C "$TRIADA" archive "$SHA" standards templates | tar -x -C "$PROJECT/docs/triada"
```

If `docs/triada` already exists, start with [Updating](#updating).

## New project

1. Copy the chosen version with the commands above.
2. Create `AGENTS.md` from the content below the line in [project-agents.md](../templates/project-agents.md).
3. Enter the commit identifier and date.
4. Assign the three roles. If one person or tool holds several, describe the independent review (T1.5).
5. Add local rules, e.g. test commands and matters reserved for the owner.
6. Remove sample table rows that do not apply. Mark a table with no entries "none".
7. Save the change in version control and go to [Checking](#checking).

## Existing project

1. Save the current state so that you can return to it. Do not overwrite `AGENTS.md`.
2. Copy the chosen version to `docs/triada`.
3. Compare each rule in your `AGENTS.md` with the standard and assign it to one of these groups:

| Result of comparison | What to do |
|---|---|
| Consistent | Keep the local rule |
| Local only | Leave unchanged |
| More detailed | Keep it and cite the TRiADA rule if useful |
| Contradictory | Keep it and add it to the "Conflicts to settle" table |

4. Append the template section to the end of `AGENTS.md`. Leave the earlier content unchanged.
5. Add earlier decisions to the register. Keep their numbers and dates. Do not mark them as verified without evidence.
6. Present the conflicts to the owner. Until they are settled, the existing rule applies.
7. After the decision, move the retained local rule to the exceptions table, or change it and record the date.

### Example conflict

The data is fictional. The project has the rule "Every change, including a typo, requires the owner's consent". T3.2 allows a small fix to follow the short path.

| Local rule | TRiADA rule | Effect of the contradiction | Ruling |
|---|---|---|---|
| Every change requires the owner's consent | T3.2 | The developer does not know whether they may fix a typo without asking | Pending, the local rule applies for now |

## Checking

- [ ] `docs/triada/standards/triada.md` and the four English templates exist in the project.
- [ ] `AGENTS.md` points to the standard and the recorded identifier has 40 characters.
- [ ] People or tools are assigned to the three roles.
- [ ] Earlier rules remain and conflicts are in the table.
- [ ] `AGENTS.md` has no unfilled fields in square brackets.
- [ ] An agent without network access can say who approves a cost change and what it does for a small fix.

In an existing project, `git diff -- AGENTS.md` should show only added lines.

## Updating

An update is a deliberate decision. Do not set up automatic downloads of the `main` branch.

1. Fetch changes in the TRiADA clone and set both identifiers. Read `OLD` from `AGENTS.md`.

```sh
git -C "$TRIADA" fetch origin
OLD=identifier-from-AGENTS.md
NEW=full-identifier-of-the-chosen-commit
```

2. Check whether the local copy was changed. No output from `diff` means they match.

```sh
TMP=$(mktemp -d)
git -C "$TRIADA" archive "$OLD" standards templates | tar -x -C "$TMP"
diff -r "$TMP" "$PROJECT/docs/triada"
```

3. Move local changes to the rules or exceptions in `AGENTS.md`.
4. Review the differences between versions and `CHANGELOG.md`. Compare the changed rules with local rules and exceptions.

```sh
git -C "$TRIADA" diff "$OLD" "$NEW" -- standards templates CHANGELOG.md
```

5. Present the effects to the owner. After they consent, delete the `docs/triada/standards` and `docs/triada/templates` directories, then copy the new version. Without deleting them, files no longer in the new version would remain.
6. Change the identifier and date in `AGENTS.md`, run the check and save everything in one commit.

## Rolling back

To return to the previous version of the standard, revert the update commit with `git revert`. This restores the copy and the recorded identifier. If the commit contained other changes, copy the previous version by its identifier.

To stop using TRiADA, delete `docs/triada` and the section added to `AGENTS.md`. Keep the project's earlier rules, the register and the decision records, because they still describe the product's history. Record who made this decision and why.
