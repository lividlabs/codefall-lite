---
name: cfl-implement
description: Build the tasks of a Ready plan, or fix a bug, on a feature branch with tests and small commits. Tasks run one at a time or in waves of parallel workers in git worktrees. With the word loop, run cfl-review and cfl-test after building and repeat for the number of rounds the person gives, fixing what each round found. Use after cfl-plan, or with a BUG-NNN from docs/bugs.md.
argument-hint: "[loop [N]] [waves | serial] <SPEC-NNN | PLAN-NNN | BUG-NNN>"
---

# Implement

Build what the plan says, with a test for each piece and a commit as each piece is finished, so the
person can read the work in the order it was done.

One *pass* builds the plan's unfinished tasks and then the open bugs in `docs/bugs.md`. With
`loop`, a pass is followed by `cfl-review` and `cfl-test`, and the three together are one *round*.

Paths that start with `reference/` or `../` are relative to this skill's directory, not the
person's project.

## Files beside this one

- `reference/waves.md` — how waves are worked out from the task table, how a worker gets a
  worktree, how workers are started in each harness, and how their branches are merged. Read at
  step 3 when the pass runs in waves.
- `reference/worker-prompt.md` — the prompt a worker is started with. Read with `waves.md`.
- `../cfl-specify/reference/bugs.md` — the bug file: an entry's fields and how a bug is marked
  fixed. Read before the first bug is fixed.
- `../cfl-review/SKILL.md` and `../cfl-test/SKILL.md` — the other two steps of a round. Run each
  as a skill where the harness can, or read it and follow it.
- `../cfl-scaffold/reference/typescript.md` — the default stack for a TypeScript project, and the
  files that set each part up. Read when a task needs a library the project lacks.

## What the person says

Words before the identifier choose how the run goes. What the person said is never asked again.

| Words | Meaning |
| --- | --- |
| `loop 2` | Run two rounds. |
| `loop` | Run rounds, and ask how many. |
| no `loop` | Run one pass and stop. The person runs `cfl-review` and `cfl-test`. |
| `waves` | Build tasks that are ready together at the same time, in worktrees. |
| `serial` | Build one task at a time on the feature branch. |
| neither | Ask, when the plan has tasks that could run together. Otherwise build serially. |

The identifier is a spec, a plan, or a bug. A bug identifier fixes that one bug, serially, with no
plan: read `AGENTS.md`, the ADRs, and the bug's entry, make sure of the branch as step 2 says, and
go to step 4.

## Process

### 1. Read before building

- The plan, and the spec it names. A spec with no plan: run `cfl-plan` for it in this run, and
  continue once the person approves the plan. A plan whose status is `Draft`: ask the person to
  approve it or say what to change, and on approval set its status to `Ready` and commit that.
- `AGENTS.md`, for the rules and the commands that build, test, and check the project.
- The ADRs in `docs/adrs/`.
- `docs/bugs.md`, for open entries that belong to this spec.

### 2. Show the run plan

Work out what this pass will build: the tasks whose status is `todo`, in the order their
dependencies allow, then the open bugs. Work the waves out from the Depends on column, per *What a
wave is* in `reference/waves.md`, whether or not the pass will run in waves.

When the person has not said waves or serial and a wave holds more than one task, or has said
`loop` with no number, ask now, in one question, and only for what they have not said. Show the
waves beside the question, so they can see what the answer buys.

Then show the *run plan*, every time, before anything is built. It says which agent builds each
task, in which wave, and on which branch:

```
Run plan: SPEC-001 on feat/SPEC-001-short-links, in waves, 2 rounds

| Wave | Task | What it builds                         | Built by     | Branch          |
| ---- | ---- | -------------------------------------- | ------------ | --------------- |
| 1    | T1   | Domain types, the repository interface | this session | the feature one |
| 2    | T2   | Create a link                          | worker 1     | cfl/SPEC-001/T2 |
| 2    | T3   | Resolve a link                         | worker 2     | cfl/SPEC-001/T3 |
| 2    | T4   | The Prisma repository                  | worker 3     | cfl/SPEC-001/T4 |
| 3    | T5   | Wire the routes and the container      | this session | the feature one |

Workers: 3 subagents, each in a worktree under .cfl/worktrees/
Then:    2 open bugs (BUG-001, BUG-002), fixed by this session
Review:  a second agent, read-only, after the build
Test:    this session, after the review
```

- A serial pass shows the same table with one wave for each task and `this session` in every
  row.
- The Workers line says how the workers run in this harness: subagents, or headless runs of the
  harness.
- The Review and Test lines appear only with `loop`.
- A later round shows its own run plan, with the tasks and bugs that round builds.

The run plan is shown, not asked about. Building starts as soon as it is on the screen, unless a
question above is still open. During the build, say in one line when each wave starts and when it
is merged.

Start from a clean working tree. Run `git status --short`, and commit work an earlier step left
uncommitted, with a message that says what it is, before building anything.

Make sure the work is on a feature branch. On the default branch, create `feat/SPEC-NNN-<slug>`
and switch to it, or `fix/BUG-NNN-<slug>` for a bug named on its own. On any other branch, stay on
it. A repository with no commit yet gets one first,
holding what is there.

### 3. Build the tasks

Serially, for each task in order:

1. Write the unit tests the task's criteria call for, then the code that makes them pass. Follow
   the layers and the rules in `AGENTS.md`.
2. Run the project's checks: the tests, and the build or type check when it has one.
3. Commit as each piece is finished, with a conventional message that names the task, such as
   `feat(T3): compute the order total with tax`. Several small commits for one task are better
   than one large one. After each commit, `git status --short` lists nothing from that piece.
4. Set the task's Status to `done` in the plan's table and commit that.

In waves, read `reference/waves.md` and follow it. This session makes the worktrees, starts the
workers, merges their branches, and updates the task table. A wave that holds one task is built
serially.

### 4. Fix the open bugs

Read `../cfl-specify/reference/bugs.md`. For each open bug that belongs to this spec, or the one
bug named:

1. Find the cause. Write a test that fails because of the bug, then the change that makes it pass.
   A bug from `cfl-test` already has its failing end-to-end test, and gets a unit test where the
   cause is in one unit.
2. Run the project's checks and commit, with a message that names the bug, such as
   `fix(BUG-003): include tax in the order total`.
3. Mark the entry fixed with the commit, and commit the bug file.

Bugs are fixed serially unless the person asked for waves, and then a wave holds bugs that touch
different files.

### 5. Run the rest of the round

Without `loop`, skip to the report.

With `loop`, run `cfl-review` and then `cfl-test` for the spec, each to its own report. What they
find lands in `docs/bugs.md`. When rounds remain and a bug is open, start the next round at step 3.
A round with no unfinished task and no open bug at its start ends the loop early.

### 6. Ask whether to go again

When the rounds the person asked for are done, say how many bugs are open and ask whether to run
more rounds, and how many. On yes, continue from step 3. When no bug is open, there is nothing for
another round to build: say so and do not ask.

### 7. Report

Say what was built: the tasks finished, the bugs fixed, each commit's short hash and subject, and
what is still open. Name the branch. End with the next step: `/cfl-review SPEC-NNN` after a pass with no loop, or reading
the branch when the last round left nothing open.

## Rules

- This session is the only writer of the plan's task table and of `docs/bugs.md`. A worker reports
  and this session records.
- Every task and every fix comes with a test. Code with no test for it is not done.
- Every task and every fix is committed when it is finished, and no pass ends with uncommitted
  work. When git refuses a commit, stop and say why, with the fix.
- Never change an acceptance criterion or a test to make a check pass. A criterion that is wrong
  goes back to the person.
- Work stays on the feature branch. This skill does not push, open a pull request, or merge into
  the default branch. Those are the person's.
- A problem outside the task being built is not fixed in passing. It is written to `docs/bugs.md`
  with `Found by` set to `implement`, and a later pass fixes it.
- A task that turns out to need a decision the plan did not make stops and asks the person. A
  library a TypeScript project lacks is not such a decision: it is the default from
  `../cfl-scaffold/reference/typescript.md`, unless the person named another, and it is added to
  the Stack section of `AGENTS.md`.
