---
name: cfl-plan
description: Turn a Ready spec into a short design and a table of tasks. Read the spec, the project's rules, its ADRs, and the code, then write docs/plans/PLAN-NNN-slug.md, which ends in tasks that each name the acceptance criteria they satisfy and the tasks they wait on. Record each hard-to-reverse choice as an ADR in docs/adrs/. Use after cfl-specify and before cfl-implement.
argument-hint: "<SPEC-NNN>"
---

# Plan

Decide how the spec gets built and break the work into tasks, before anyone writes code.

The output is a *plan*: a short design document at `docs/plans/PLAN-NNN-slug.md` that ends in a
table of tasks. `cfl-implement` builds from that table and records each task's status in it. A
choice that would be costly to reverse is also recorded as an *ADR*, an architecture decision
record, in `docs/adrs/`.

Paths that start with `templates/` are relative to this skill's directory, not the person's
project.

## Files beside this one

- `templates/PLAN.md` — the plan's sections and the task table. Read before writing the plan.
- `templates/ADR.md` — an ADR's sections. Read before writing one.
- `../cfl-scaffold/reference/typescript.md` — the default stack for a TypeScript project, and the
  files that set each part up. Read at step 2 when the work needs a library the project lacks.

## Process

### 1. Read before designing

- The spec. When its status is `Draft`, ask the person to approve it or say what to change. On
  approval, set its status to `Ready` with the date and commit that. For a change, run
  `cfl-specify`.
- `AGENTS.md`, for the project's rules and commands.
- Every ADR in `docs/adrs/`. An accepted ADR is a constraint on the design, not a suggestion.
- The code the work touches.

When the project has no `AGENTS.md` and no ADR, say so and offer `/cfl-scaffold` first. The person
may decline, and the plan then states the layers it assumes.

### 2. Design

Decide the approach: which component the work belongs to, what goes in each layer, which
interfaces the use cases need, and what implements them. Keep to the dependency rule the project's
ADRs state. Research a library or an API when the design depends on how it behaves, and say what
you found.

In a TypeScript project, a need the project has nothing for yet, such as a database, a server, or
a front end, takes its default from `../cfl-scaffold/reference/typescript.md` and is set up per
the file that table names. The plan gives the setup a task of its own, ahead of the tasks that
use it. A default is not put to the person as a question. They can name another library at any
time, and that one is used.

A choice that is hard to reverse, such as a storage engine, a framework, a protocol, or a public
contract, gets an ADR. Put the choice to the person when the project's rules give no default for
it, with the options and what each costs, and write the ADR from their answer.

### 3. Break the work into tasks

A task is one piece of work that can be built, tested, and committed on its own, in minutes. Each
task names the acceptance criteria it satisfies and the tasks it waits on.

- Put the shared ground first: the domain types and the interfaces the use cases own. Tasks that
  build against those interfaces then wait only on that first task, so `cfl-implement` can run
  them at the same time.
- A task depends on another only when it cannot be built or tested without it.
- Two tasks that change the same file wait on each other, or are one task.
- The last task wires the parts together at the entry point, and waits on everything it wires.
- Every acceptance criterion in the spec is named by at least one task.

### 4. Write the plan and the ADRs

Read `templates/PLAN.md`. Number the plan one past the highest `PLAN-NNN` in `docs/plans/`,
starting at `001`, and reuse the spec's slug. Leave out every optional section with nothing in it.

For each ADR, read `templates/ADR.md` and number it one past the highest `ADR-NNN` in
`docs/adrs/`. An accepted ADR is never edited afterward. A decision that changes later gets a new
ADR that supersedes the old one.

### 5. Commit the draft

Commit the plan and the ADRs as soon as they are written, with the plan's status `Draft`, on the
current branch, with a `docs:` message that names the plan, such as
`docs: add PLAN-001 short links`.

- Run `git status --short` after the commit. The files this step wrote are no longer listed.
- When git refuses the commit, stop and say why, with the fix. Do not go on with the work
  uncommitted.

### 6. Get it approved

Show the plan and the ADRs. Change what the person asks to change, and commit each change. When
they approve, set the plan's status to `Ready` with the date and commit that.

### 7. Report

Say where the plan is, its commits' short hashes, how many tasks it holds, how many can run at the
same time, and which ADRs were written. End with the next step: `/cfl-implement SPEC-NNN`.

## Rules

- The plan follows the accepted ADRs. A design that needs to break one says so and writes the ADR
  that supersedes it, with the person's agreement.
- The task table keeps its columns for the life of the plan. Only `cfl-implement` changes the
  Status column.
- A plan describes the design. It holds no code beyond a signature or a short example.
- A task with no acceptance criterion behind it is setup, and says so in its Criteria cell.
- Everything this skill writes is committed before it reports, and the report gives each commit's
  short hash. Work is never left uncommitted to wait for an answer.
- Work an earlier step left uncommitted is committed first, with a message that says what it is.
