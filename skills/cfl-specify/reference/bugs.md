# The bug file

`docs/bugs.md` holds every bug of a project, one heading for each. Four skills use it:

- `cfl-specify bug` writes an entry for a bug the person describes.
- `cfl-review` writes an entry for each finding.
- `cfl-test` writes an entry for each failed test.
- `cfl-implement` reads the open entries, fixes them, and marks them fixed. It also writes an
  entry for a problem it notices outside the task it is building.

## One writer

Only the main session writes this file. The *main session* is the one the person is talking to. A
reviewer or a worker the session started never edits the file: it returns what it found in its
final message, and the main session writes the entry. One writer means two agents never change the
file at the same time, and no bug gets a number another bug already has.

## An entry

```markdown
## BUG-003: Total ignores tax (open)

- **Found by:** test, SPEC-001
- **What happened:** the order total is 40.00 for a 40.00 cart with 8% tax.
- **What should happen:** the total is 43.20.
- **Evidence:** `e2e/SPEC-001-REQ-02.e2e.ts`, "SPEC-001-REQ-02-AC-01", fails.
- **Acceptance criteria:**
  - The system SHALL include tax at the cart's rate in the order total.
```

## Fields

- **Heading** — `## BUG-NNN: <title> (<status>)`. The title says what is wrong in a few words. The
  status is `open` or `fixed`.
- **Found by** — `the person`, `review`, `test`, or `implement`, followed by the spec the bug
  belongs to when there is one. `implement` is for a problem noticed while building something
  else.
- **What happened** — what the product does now, with the values seen.
- **What should happen** — what the product should do, with the values expected.
- **Evidence** — the failing test and criterion for a bug from `cfl-test`; the file, line, and the
  rule or ADR for a bug from `cfl-review`; the steps the person gave for a bug they described. Left
  out when there is none.
- **Acceptance criteria** — what is true once the bug is fixed, written per
  `acceptance-criteria.md`. A bug from a failed test repeats the criterion it failed.

## Numbering

A new entry takes the number one past the highest `BUG-NNN` in the file, starting at `001`, and
goes at the end of the file. Numbers are never reused or renumbered.

## Marking a bug fixed

When a fix is merged into the working branch, the main session changes `(open)` to `(fixed)` in the
heading and adds one line to the entry:

```markdown
- **Fixed in:** `a1b2c3d`
```

An entry is never deleted. A bug that was not a bug is marked `(fixed)` with `Fixed in:` saying
why no change was needed.

## A new file

When `docs/bugs.md` does not exist, create it with this first line and then the entry:

```markdown
# Bugs
```
