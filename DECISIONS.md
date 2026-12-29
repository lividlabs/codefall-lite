# Decisions

What was decided about codefall-lite, by whom, and what is still unconfirmed. The first section
holds the owner's decisions, made between 2026-12-27 and 2026-12-29. The second holds choices made
while writing the first version that the owner has not confirmed. The third says what has not been
tested.

## Decided by the owner

**Purpose and name**

- codefall-lite is for a 50-minute interview, or a 40-minute demo or conference talk, where much is
  unknown until the session starts. In the owner's words: "Taking the elevator pitch sound bites
  and working them into something that works in 1 hour."
- The name is codefall-lite, shortened to cfl, and every skill is `cfl-<verb>`. It is inspired by
  Codefall and stands alone.
- The repository is public.

**The skills**

- There are seven: conceptualize, scaffold, specify, plan, implement, review, test.
- The core is spec, then plan, then a loop of implement, review, and test.
- A skill that does the same job as a Codefall skill keeps its verb.
- A skill calls out to files beside it, to keep its length reasonable and to give examples of
  libraries.
- Templates exist for the concept, the spec, the plan, and the ADR.

**Conceptualize**

- The first step is `cfl-conceptualize`, and it writes `docs/concepts/CONCEPT-NNN-slug.md`. The
  owner chose "concept" because it is lighter than a vision.
- It starts from what the person brings, a few ideas and some things to read, and works from
  there. It has no modes and no required word. The owner expects it is never called with nothing.
- Its template is flexible: every section is optional, and a section the template does not list is
  allowed.

**Scaffold**

- There is no init. `cfl-scaffold` takes plain words, such as "a Node.js app", creates the project,
  and records the architecture. In an existing project with no argument it adds only the rules and
  the ADR.
- It is very light, and it keeps the guardrails: Clean Architecture and dependency injection stay.
- It sets up no boundary linter.
- Its reference files cover TypeScript, JavaScript, and React only, because the language of a
  session cannot be known ahead of time.
- A TypeScript project with an app wires its parts with Inversify from the start, which is
  Codefall's rule.
- A project that is not TypeScript connects its parts by hand at the entry point, unless the
  person names a library to use in the session.
- A TypeScript project has a default for every part of its stack, and scaffold asks nothing about
  it. A library the person names replaces a default. The defaults are Node 24, npm, Inversify,
  Vitest, Prettier, Hono, Zod, Prisma on SQLite, React with Vite and React Router, TanStack Query,
  Zustand, Tailwind CSS, and Playwright. Inversify, the state libraries, and Playwright come from
  Codefall, Prisma from the owner, and the owner accepted the rest as proposed.
- Scaffold sets up what the kind of project uses, at the agent's discretion. A part that turns
  out to be needed later, such as a database, is added then from the same defaults.

**Implement**

- Looping is a word on the command: `/cfl-implement [loop] SPEC-001`. Without it, implement runs
  one pass, and the person runs review and test.
- Implement asks how many times to loop, and asks whether to go again when the loops end.
- Waves are an option, with worktrees, on a feature branch. The person says `waves`, and when they
  say nothing, implement asks.
- Commits are small and made as the work is finished, so the work can be read as it is completed.
- Implement opens no pull request.
- Implement shows the run plan before it builds: each task, its wave, the agent that builds it,
  and its branch.

**Review and test**

- `cfl-review` is its own skill, run between implement and test. A second agent reads the changes
  against the ADRs and the rules in `AGENTS.md`, and nothing else.
- Testing end to end stays, and may be the most important part. The tools are the ones Codefall
  uses.

**Bugs and tasks**

- There is no `cfl-fix`. A bug is specified and implemented like a feature:
  `/cfl-specify bug <words>` writes the entry, and `/cfl-implement BUG-NNN` fixes it. A bug gets no
  plan.
- Bugs live in one file, `docs/bugs.md`, with one heading for each bug. Only the main session
  writes it.
- Beads is not used. Tasks live in the plan's table.

**Left out**

- Mock-up, the hook that blocks merges, and a settings file are left out.
- The person approves the spec and the plan, and nothing else stops for approval.

**Install**

- There is no installer. The skills are installed as a plugin or by hand.
- The skills work in Claude Code and in Codex.
- The repository is a plugin for both: `.claude-plugin/` holds the Claude Code manifests, and
  `.codex-plugin/plugin.json` with `.agents/plugins/marketplace.json` holds the Codex ones.
- A shared directory is allowed only if it keeps the hand install easy.
- Documents are numbered as in Codefall.

## Chosen while building, not confirmed

- No skill states a time budget or a cap on its questions. Each says to ask only what changes the
  result.
- There is no shared directory. A file two skills need lives in the skill that owns it, and the
  other reaches it as `../cfl-<verb>/reference/<file>`. The bug file's format is in `cfl-specify`.
- A bug entry's fields are Found by, What happened, What should happen, Evidence, Acceptance
  criteria, and Fixed in.
- Implement, or a worker through its report, records a problem it notices outside its task as a
  bug with `Found by: implement`.
- Conceptualize draws no mockup unless the person asks for one.
- Each skill commits the documents it writes, on the current branch, and never pushes.
- A spec and a plan are committed as `Draft` as soon as they are written, and again when they
  become `Ready`. The first version committed only on approval, and a person who approved by
  running the next skill left the document uncommitted.
- `cfl-conceptualize` runs `git init` when the directory is not a repository. The first version
  skipped the commit there.
- Each skill checks its commit with `git status --short`, reports the short hash, and stops when
  git refuses the commit.
- The feature branch is `feat/SPEC-NNN-<slug>`. Worktrees live under `.cfl/`, which is kept out of
  git through `.git/info/exclude`. A worker's branch is `cfl/SPEC-NNN/<task>`, merged with
  `--no-ff` so its commits stay visible.
- The main session makes every worktree and installs its dependencies, in both harnesses.
- `cfl-test` writes the end-to-end tests. In Codefall, implement writes each test case before the
  code.
- When the loops end with no bug open, implement says so and does not ask whether to go again.
- The run plan is shown and not asked about, so building starts without a confirmation. During
  the build, implement says in one line when each wave starts and when it is merged.
- Implement runs `cfl-plan` itself when a spec has no plan.
- A spec and a plan are `Draft` until the person approves them, then `Ready`.
- Code is grouped by component with the four layers inside each, as in Codefall.
- Scaffold writes a `CLAUDE.md` that holds `@AGENTS.md` when the project has none, so Claude Code
  reads the same rules as Codex.
- The repository root is the plugin in both agents, named `cfl`, so its skills are listed as
  `cfl:cfl-specify` and so on.
- The templates are cut down from Codefall's. Acceptance criteria keep the EARS form.

## Not yet tested

- No skill has been run in a session.
- Waves in Codex start each worker with `codex exec` in a sandbox. The command is taken from
  Codefall's `run-worker.sh` and has not been run from these skills.
- Codex's user-level skills directory is taken to be `~/.agents/skills`.
- The plugin install and its update were tried on 2026-12-29 from the published repository, in
  Claude Code and in Codex 0.172.0, each in a throwaway configuration folder. Both installed
  `cfl`, and both went from 0.2.0 to 0.2.1 with the commands in the README. In Codex, the update
  from a local folder was tried as well, and Codex listed all seven skills after the install.
- The TypeScript reference files were run by hand on 2026-12-29, on macOS with Node 24: an API
  with Inversify, Hono, Zod, and Prisma on SQLite passed its type check and tests and answered
  requests, a React front end built and passed its test, and both passed as two packages in npm
  workspaces. No skill has set them up yet, and they have not been run on Linux.
- Vite's proxy from the front end to the API, and end-to-end tests against their own database
  file, are described in the reference files and have not been run.
