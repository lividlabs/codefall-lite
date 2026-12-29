---
name: cfl-review
description: Have a second agent read the changes on the current branch against the project's ADRs and the rules in AGENTS.md, and record each place the code breaks one as a bug in docs/bugs.md. Use after cfl-implement and before cfl-test, or whenever the person asks whether the code still follows its architecture.
argument-hint: "[SPEC-NNN, a range of commits, or nothing for the current branch's changes]"
---

# Review

Compare the code that was written with the decisions the project recorded, and write down every
place they disagree.

A second agent does the reading, so the code is judged by a context that did not write it. This
session records what the reviewer found. Each finding becomes an entry in `docs/bugs.md`, which
`cfl-implement` fixes on its next pass.

Paths that start with `reference/` or `../` are relative to this skill's directory, not the
person's project.

## Files beside this one

- `reference/reviewer-prompt.md` — the prompt the reviewer is started with, and the questions it
  asks. Read at step 2.
- `../cfl-specify/reference/bugs.md` — the bug file: an entry's fields, its numbering, and who
  writes it. Read at step 4.

## Scope

This review asks one thing: does the code follow `AGENTS.md` and the ADRs in `docs/adrs/`? Whether
the code does what the spec says is `cfl-test`'s question, answered by running it.

## Process

### 1. Find what to review

- No argument, or a spec: the changes on the current branch since it left the default branch,
  `git diff <base>...HEAD`, where `<base>` is the default branch.
- A range of commits: that range.
- On the default branch with nothing named: the uncommitted changes, and when there are none, ask
  which commits to review.

Stop when there is nothing to review, or when the project has no `AGENTS.md` and no ADR. Say which,
and for the second name `/cfl-scaffold`.

### 2. Start the reviewer

Read `reference/reviewer-prompt.md` and fill in its placeholders. Start one agent with it:

- Where the harness has subagents, start a subagent with the prompt.
- Otherwise start a headless run of the harness that can read and cannot write. In Codex:

  ```bash
  codex exec --sandbox read-only --output-last-message "$report" - < "$prompt"
  ```

The reviewer reads and reports. It edits nothing.

### 3. Check each finding

Read the lines each finding cites and the rule or ADR it names. Keep a finding you can confirm.
Drop one that misreads the code or cites a rule the project does not have, and keep the reason for
the report.

### 4. Record the findings

Read `../cfl-specify/reference/bugs.md`. Write one entry for each kept finding, with `Found by`
set to `review` and the spec when there is one. `Evidence` names the file, the line, and the rule
or ADR. The acceptance criteria say what is true once the code follows the rule.

Commit the file with a `docs:` message, such as `docs: record review findings for SPEC-001`, and
run `git status --short` to confirm it is no longer listed. When git refuses the commit, stop and
say why.

### 5. Report

List each bug filed with its identifier and one line, the commit's short hash, then each finding
dropped with its reason.
Say so plainly when the reviewer found nothing. End with the next step: `/cfl-test SPEC-NNN` when
no test run has followed these changes, otherwise `/cfl-implement SPEC-NNN` to fix what is open.

## Rules

- This session writes the bug file. The reviewer never does.
- Work an earlier step left uncommitted is committed first, with a message that says what it is.
- A finding about style the project holds no rule for is dropped.
- A finding is never fixed here. Fixing is `cfl-implement`'s, so the fix gets a test and a commit
  of its own.
- An ADR the code contradicts is not edited to match the code. The code changes, or a new ADR
  supersedes the old one, and that choice is the person's.
