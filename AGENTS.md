# codefall-lite — operative rules

The rules for working on this repository. What was decided and why is in
[`DECISIONS.md`](DECISIONS.md).

## What this is

Seven skills under `skills/`, each named `cfl-<verb>`, for Claude Code and Codex. There is no
installer, no command-line tool, no settings file, no hook, and no tracker. A person installs the
skills as a plugin or by copying the folders.

## Shape of a skill

- Named as a verb, one directory each: `skills/cfl-<verb>/SKILL.md`.
- Frontmatter holds `name`, `description`, and `argument-hint`, and nothing a single harness alone
  understands.
- A skill says what to produce and in what order, and leaves how to the agent. It asks only what
  the person has not already said. A step the conversation has already covered is not repeated.
- Every skill's report ends with one next step.
- Each handoff is a file, so no skill relies on the conversation that ran the one before it.

## Files and paths

- Supporting files sit beside `SKILL.md`: `templates/` for what a skill writes into a project,
  `reference/` for what it reads on demand. `SKILL.md` links each one directly and says when to
  read it.
- A path inside a skill is relative to the skill's own directory. A file two skills need lives in
  the skill that owns it, and the other names it as `../cfl-<verb>/reference/<file>`. There is no
  shared directory, so a hand install stays one copy of `skills/cfl-*`.
- A `SKILL.md` stays under 200 lines. A supporting file over 100 lines opens with a table of
  contents.

## Rules every skill keeps

- Only the main session writes `docs/bugs.md` and a plan's task table. A reviewer or a worker
  reports, and the main session records.
- Documents are numbered: `CONCEPT-NNN`, `SPEC-NNN`, `PLAN-NNN`, `ADR-NNN`, `BUG-NNN`.
- No skill pushes, opens a pull request, or merges into the default branch.
- Every skill commits what it writes as soon as it is written, checks with `git status --short`
  that the commit landed, and gives the commit's short hash in its report. A skill never leaves
  work uncommitted while it waits for the person, and it stops when git refuses a commit.
- A skill works in Claude Code and in Codex. Where the two differ, the skill gives both ways.
- The plugin's version is the same in `.claude-plugin/plugin.json` and
  `.codex-plugin/plugin.json`. Change both together.
- Beads is not used.

## Prose

Every file a person reads is written in the classic style: the writer has seen something and shows
it to the reader.

- State the fact. No "note that", "in order to", "simply", or "essentially".
- Define a term the first time it appears, in the same sentence and in italics. One thing has one
  name throughout.
- A sentence names who does what, with an active verb.
- One idea per sentence.
- Banned everywhere: *arm*, *load-bearing*, *honest* and *honestly*, and *fork* unless it means a
  GitHub fork.

## Workflow

- Conventional commits, with a body that says why.
- A change to how the skills behave is recorded in `DECISIONS.md` in the same commit, and the
  README is brought up to date with it.
