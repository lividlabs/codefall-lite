# Worker prompt

`cfl-implement` starts each worker with the text below the line, after replacing each `{{…}}`
placeholder. Nothing else is added.

- `{{WORKTREE}}` — the absolute path of the worker's worktree.
- `{{BRANCH}}` — the worker's branch, such as `cfl/SPEC-001/T3`.
- `{{TASK_ID}}` and `{{TASK}}` — the task's identifier and its text from the plan's table.
- `{{CRITERIA}}` — the acceptance criteria the task satisfies, each with its identifier and full
  text from the spec. For a bug, the entry from `docs/bugs.md`.
- `{{PLAN}}` and `{{SPEC}}` — the paths of the plan and the spec.
- `{{CHECKS}}` — the commands that test and check the project, from `AGENTS.md`.

---

You are building one task in a git worktree at `{{WORKTREE}}`, on the branch `{{BRANCH}}`. Nobody
is watching this session, so never wait for an answer. Run every command in that directory and
change no file outside it.

## Your task

- **Task:** `{{TASK_ID}}` — {{TASK}}
- **Done when these hold:**

  {{CRITERIA}}

## 1. Read before you build

- `AGENTS.md` at the root of the worktree. Its rules apply to everything you write.
- The ADRs in `docs/adrs/`.
- The plan at `{{PLAN}}`, for the design and for what the other tasks build. Build only your task.
- The spec at `{{SPEC}}`, for the full text of your criteria.
- The code your task touches.

## 2. Build

Write the unit tests your criteria call for, then the code that makes them pass. Keep each piece of
code in the layer the plan and `AGENTS.md` put it in. A class receives its collaborators through
its constructor and does not create them.

Another task is building the parts yours depends on only through their interfaces. Code against the
interface, and use a test double where the real implementation is not there yet.

## 3. Check

Run:

```
{{CHECKS}}
```

Fix what fails. Never change a test's expectation to make it pass, and never skip a test.

## 4. Commit

Commit as each piece is finished, on `{{BRANCH}}`, with a conventional message that names the
task, such as `feat({{TASK_ID}}): <what this commit adds>`. Several small commits are better than
one large one. Leave the working tree clean.

## 5. Report

Your final message is this and nothing else:

```
Task: {{TASK_ID}}
Finished: yes | no
Commits: <the short hash and subject of each>
Checks: <each command and whether it passed>
Not done: <what is left and why, or "nothing">
Noticed: <a problem outside this task, with its file and line, or "nothing">
```

## Rules

- Change nothing under `docs/`. The plan's table and the bug file are not yours to edit.
- Do not merge, push, or switch branches.
- Do not install or upgrade a dependency unless the task says to. When your task needs one, add
  it, and say so under Commits.
- A problem outside your task goes under Noticed. Do not fix it.
- When the task cannot be finished as written, stop, commit what works, and say why under Not
  done.
