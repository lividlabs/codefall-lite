# Building in waves

How `cfl-implement` builds several tasks at the same time. Read at step 3 when the pass runs in
waves.

## Contents

- [What a wave is](#what-a-wave-is)
- [Before the first wave](#before-the-first-wave)
- [One worktree for each worker](#one-worktree-for-each-worker)
- [Starting the workers](#starting-the-workers)
- [When the workers finish](#when-the-workers-finish)
- [Merging](#merging)
- [Cleaning up](#cleaning-up)
- [Rules](#rules)

## What a wave is

A *wave* is the set of tasks that are ready at the same time. Work the waves out from the plan's
task table:

1. Wave 1 holds every `todo` task whose Depends on cell is empty or names only `done` tasks.
2. Wave 2 holds every task that depends only on `done` tasks and tasks in wave 1.
3. Continue until every `todo` task is in a wave.

Each task in a wave is built by its own *worker*: an agent this session starts, which builds one
task in its own copy of the repository and reports back. A wave that holds one task needs no
worker, and this session builds it on the feature branch.

Two tasks in one wave that will change the same file are not built together. Move one to the next
wave and say so.

Number the workers of a wave from 1, in the order of their tasks. The run plan that `SKILL.md`
shows before the build names each worker beside its task and its branch, and the lines that report
a wave starting and merging use the same names.

## Before the first wave

- The feature branch is checked out and its working tree is clean.
- Worktrees and the files for workers live under `.cfl/` at the root of the repository. Keep the
  directory out of git without touching the project's `.gitignore`:

  ```bash
  echo ".cfl/" >> "$(git rev-parse --git-common-dir)/info/exclude"
  ```

## One worktree for each worker

A *worktree* is a second checkout of the same repository in another directory, on a branch of its
own. This session makes one for each task in the wave, from the feature branch's current commit:

```bash
git worktree add -b cfl/SPEC-001/T3 .cfl/worktrees/T3 HEAD
```

A new worktree has no installed dependencies. Install them in each worktree before its worker
starts, with the project's own command, such as `npm ci`. A worker in a sandbox has no network and
cannot install them itself.

## Starting the workers

Read `worker-prompt.md` and fill in its placeholders for each task. Start every worker of the wave
before waiting for any of them.

**Where the harness has subagents**, start one subagent for each task, all in the same message so
they run at the same time. Each subagent is given the filled-in prompt, which names its worktree.

**Otherwise**, write each prompt to `.cfl/prompts/<task>.md` and start one headless run of the
harness in each worktree, in the background. In Codex, for a wave that holds T3 and T4:

```bash
common=$(git rev-parse --path-format=absolute --git-common-dir)
root=$(git rev-parse --show-toplevel)
mkdir -p "$root/.cfl/prompts" "$root/.cfl/reports"
for task in T3 T4; do
  ( cd "$root/.cfl/worktrees/$task" && codex exec \
      --sandbox workspace-write \
      --add-dir "$common" \
      -c approval_policy=never \
      --output-last-message "$root/.cfl/reports/$task.md" \
      - < "$root/.cfl/prompts/$task.md" ) &
done
wait
```

The worker's commits are written to the repository's common git directory, which is outside the
worktree, so `--add-dir` makes that directory writable. Without it the worker can edit files and
cannot commit them.

## When the workers finish

Each worker's final message says whether it finished, what it committed, and anything it noticed
outside its task. For each worker:

- Read its report, then read its commits: `git log --oneline HEAD..cfl/SPEC-001/T3` and the diff.
- A worker that did not finish, or whose checks fail, is not merged. Finish the task in its
  worktree yourself, or start a new worker with what the first one learned.
- A problem the worker noticed outside its task becomes an entry in `docs/bugs.md`, written by
  this session after the wave is merged.

## Merging

Merge the wave's branches into the feature branch one at a time, keeping each worker's commits:

```bash
git merge --no-ff cfl/SPEC-001/T3 -m "merge(T3): compute the order total with tax"
```

After each merge, run the project's checks on the feature branch. Resolve a conflict yourself by
reading both sides, and run the checks again. When the merge is in and the checks pass, set the
task's Status to `done` in the plan's table. Commit the table once for the wave.

The next wave's worktrees are made from the feature branch after the merges, so its workers start
from everything the earlier waves built.

## Cleaning up

After a branch is merged:

```bash
git worktree remove .cfl/worktrees/T3
git branch -d cfl/SPEC-001/T3
```

Remove `.cfl/prompts/` and `.cfl/reports/` when the pass ends.

## Rules

- A worker never edits the plan, `docs/bugs.md`, or any file under `docs/`. It reports, and this
  session records.
- A worker never merges, pushes, or touches another worker's worktree.
- This session reads every worker's diff before merging it. A report that says the checks passed
  is not a substitute for running them on the feature branch.
- When a wave keeps producing merge conflicts, build the rest of the plan serially and say why.
