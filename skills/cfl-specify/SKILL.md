---
name: cfl-specify
description: Turn a feature idea into a specification with testable acceptance criteria, or write up a bug. For a feature, ask the few questions whose answers change the result and write docs/specs/SPEC-NNN-slug.md. With the word bug, write one entry in docs/bugs.md that says what happened, what should happen, and the criteria for the fix. Use after cfl-conceptualize and before cfl-plan, or whenever the person describes a bug.
argument-hint: "[bug] <the feature or the bug, or CONCEPT-NNN>"
---

# Specify

Write down what the product must do, in statements a test can check, before anyone designs or
builds it.

For a feature, the output is a *spec*: a document at `docs/specs/SPEC-NNN-slug.md` that lists
requirements, each with *acceptance criteria*, testable statements of what the finished feature
does. For a bug, the output is one entry in `docs/bugs.md`.

Paths that start with `templates/` or `reference/` are relative to this skill's directory, not the
person's project.

## Files beside this one

- `templates/SPEC.md` — the spec's sections. Read before writing a spec.
- `reference/acceptance-criteria.md` — how a criterion is worded and what makes it testable. Read
  before writing criteria, for a feature or a bug.
- `reference/bugs.md` — the bug file: an entry's fields, its numbering, and who writes it. Read
  when the argument starts with `bug`.

## Which path

- The argument starts with `bug`: write a bug entry, per [A bug](#a-bug).
- Anything else: write a spec, per [A feature](#a-feature).

When the words describe a defect in something already built and the person did not say `bug`, ask
once which they want.

## A feature

### 1. Read what exists

Read the concept the person named, or the newest one in `docs/concepts/` when it covers this
feature. Read `AGENTS.md` and the ADRs in `docs/adrs/` when they exist. Look at the code the
feature touches, enough to know what is already there.

### 2. Ask what changes the spec

Ask only the questions whose answers change a requirement, one at a time, and stop when the answers
stop changing anything. What the concept or the person already settled is not asked again. A detail
with an obvious answer is decided and listed under Assumptions, where the person can overrule it.

Push back once on an answer too vague to test: say what you cannot test and offer a concrete
reading.

### 3. Write the spec

Read `templates/SPEC.md` and `reference/acceptance-criteria.md`. Write requirements as user stories
with acceptance criteria. Every criterion describes something observable in the running product
and names no technology. Number the spec one past the highest `SPEC-NNN` in `docs/specs/`, starting
at `001`.

Keep it small. A session builds what it specifies, so a spec holds what can be built and tested in
that session, and the rest goes under Out of scope.

### 4. Commit the draft

Commit the spec as soon as it is written, with its status `Draft`, on the current branch, with a
`docs:` message that names it, such as `docs: add SPEC-001 short links`.

- Run `git status --short` after the commit. The files this step wrote are no longer listed.
- When git refuses the commit, stop and say why, with the fix. Do not go on with the work
  uncommitted.

### 5. Get it approved

Show the spec. Change what the person asks to change, and commit each change. When they approve
it, set the status to `Ready` with the date and commit that.

### 6. Report

Say where the spec is, its commits' short hashes, how many requirements and criteria it holds, and
what was assumed. End with the next step: `/cfl-plan SPEC-NNN`.

## A bug

Read `reference/bugs.md` and `reference/acceptance-criteria.md`.

1. Take what the person said. Ask at most two questions, and only for what the entry cannot be
   written without: what happened, and what should have happened.
2. Write one entry at the end of `docs/bugs.md`, creating the file when it does not exist. The
   entry's `Found by` is `the person`. Its acceptance criteria say what is true once the bug is
   fixed.
3. Commit the file with a `docs:` message that names the bug, and run `git status --short` to
   confirm the file is no longer listed.
4. Report the bug's identifier and the commit's short hash. End with the next step:
   `/cfl-implement BUG-NNN`.

A bug gets no spec and no plan.

## Rules

- Acceptance criteria follow `reference/acceptance-criteria.md`, and nothing else in the document
  is written in that form.
- A spec names no library, framework, table, or endpoint. Those are `cfl-plan`'s.
- Never invent a requirement to fill a section. A section with nothing in it is left out.
- A question nobody answered is listed under Open questions.
- Everything this skill writes is committed before it reports, and the report gives each commit's
  short hash. Work is never left uncommitted to wait for an answer.
- Work an earlier step left uncommitted is committed first, with a message that says what it is.
