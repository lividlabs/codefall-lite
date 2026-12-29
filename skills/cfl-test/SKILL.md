---
name: cfl-test
description: Test a feature end to end against its spec. Write one end-to-end test for each acceptance criterion, from the criterion's words and not from the code, run the tests against the running product, and record each failure as a bug in docs/bugs.md. Use after cfl-implement and cfl-review, or whenever the person asks whether the product does what its spec says.
argument-hint: "<SPEC-NNN>"
---

# Test

Find out whether the running product does what the spec says, one acceptance criterion at a time.

An *end-to-end test* drives the product the way its user does, through the browser, the HTTP API,
or the command line, and checks what comes back. Each test here is written from one acceptance
criterion. A failure becomes an entry in `docs/bugs.md`, which `cfl-implement` fixes on its next
pass.

Paths that start with `reference/` or `../` are relative to this skill's directory, not the
person's project.

## Files beside this one

- `reference/typescript.md` — the runner, its configuration, and the shape of a test for a
  TypeScript or JavaScript project. Read at step 2 when the project is one.
- `../cfl-specify/reference/acceptance-criteria.md` — how a criterion is worded. Read at step 3.
- `../cfl-specify/reference/bugs.md` — the bug file: an entry's fields, its numbering, and who
  writes it. Read at step 5.

## Process

### 1. Read the spec and the project

Read the spec and list its acceptance criteria. Read `AGENTS.md` for how the product starts and
how its tests run. Look at `e2e/` for tests that already cover a criterion.

### 2. Find the runner, or set one up

Use the end-to-end runner the project already has. When it has none:

- A TypeScript or JavaScript project: set one up per `reference/typescript.md`.
- Any other language: use the tool that language's projects commonly use for the surface under
  test, say which one you chose, and set it up the same way: tests under `e2e/`, one worker, no
  retries.

Add the commands that run every test and one test to the Commands section of `AGENTS.md`.

### 3. Write a test for each criterion

Read `../cfl-specify/reference/acceptance-criteria.md`. For each criterion with no test:

- Write one test, named with the criterion's identifier, in a file named for its requirement, such
  as `e2e/SPEC-001-REQ-02.e2e.ts`.
- Take what to do and what to expect from the criterion's words. Read the code only for what the
  test needs to reach the product: an address, a route, a label, a command.
- Never read the code to decide what the expected result is. A test that expects what the code
  does proves nothing.

A criterion that cannot be driven from outside the product is listed in the report as not covered,
with the reason.

### 4. Run the tests

Start the product the way `AGENTS.md` says, or let the runner start it. Run every end-to-end test
for the spec. Run them again only to confirm a failure is repeatable.

### 5. Judge each failure

For each failing test, read the criterion again and decide whose mistake it is:

- **The product's.** It does not do what the criterion says. Read
  `../cfl-specify/reference/bugs.md` and write one entry, with `Found by` set to `test` and the
  spec, `Evidence` naming the test file and the criterion, and the failed criterion repeated under
  acceptance criteria. One entry covers several tests that fail for the same cause.
- **The test's.** It drives the product wrongly, or checks something the criterion does not say.
  Fix the test and run it again.
- **The criterion's.** It contradicts another criterion or cannot be true. Say so in the report
  and leave the spec for the person to change.

Do not fix the product here.

### 6. Commit

Commit the tests, the runner's configuration, and `docs/bugs.md`, with a `test:` message, such as
`test: add end-to-end tests for SPEC-001`. Run `git status --short` to confirm nothing this step
wrote is still listed. When git refuses the commit, stop and say why.

### 7. Report

Show a table with one row for each criterion: its identifier, `pass`, `fail`, or `not covered`,
and the bug filed for a failure. Then the count of open bugs and the commit's short hash. End with the next step:
`/cfl-implement SPEC-NNN` when a bug is open, and when none is, say the spec's criteria all pass
and the branch is ready for the person to read.

## Rules

- This session writes the bug file. No agent it starts does.
- Work an earlier step left uncommitted is committed first, with a message that says what it is.
- A failing test is never deleted, skipped, or loosened to make a run pass.
- Every test names the criterion it checks, so a failure points at one line of the spec.
- A test asserts what the criterion says and nothing more.
