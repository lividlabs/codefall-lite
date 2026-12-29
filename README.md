# codefall-lite

codefall-lite is a set of seven skills that take an idea to tested code in a session of about an
hour: an interview, a demo, or a conference talk, where the problem is not known until the session
starts. A *skill* is a set of instructions a coding agent follows when you type its command, such
as `/cfl-specify`. The skills work in Claude Code and in Codex.

codefall-lite is inspired by [Codefall](https://github.com/lividlabs/codefall) and stands alone. It
keeps Codefall's order of work, its documents, its architecture, and its testing, and leaves out
everything that needs an installer or a tracker.

## How it works

```
conceptualize → scaffold → specify → plan → implement → review → test
                                              └────── one round ──────┘
```

Each skill writes something the next one reads, so you can clear the agent's context between steps
and lose nothing.

- **Conceptualize** starts from what you bring, a few ideas, links, or a prompt someone handed
  you, thinks the idea through with you, and writes a *concept*: a short document that says what
  is wrong and the rough shape of an answer.
- **Scaffold** sets the project up from a few words, such as "a Node.js app", and records its
  architecture as rules in `AGENTS.md` and one *ADR*, an architecture decision record.
- **Specify** asks the few questions that matter and writes a *spec*: the feature's requirements,
  each with *acceptance criteria*, testable statements of what the finished feature does.
- **Plan** reads the spec and the code and writes a *plan*: a short design that ends in a table of
  tasks. It records each hard-to-reverse choice as another ADR.
- **Implement** builds the tasks on a feature branch, each with tests, in small commits.
- **Review** has a second agent read the changes against the ADRs and the rules, and records each
  place the code breaks one as a bug.
- **Test** writes an end-to-end test for each acceptance criterion, runs them against the running
  product, and records each failure as a bug.

Implement, review, and test make one *round*. Bugs from review and test go to one file,
`docs/bugs.md`, and the next round's implement fixes them.

## Installation

codefall-lite has no installer. Install it as a plugin in Claude Code or in Codex, or copy the
skills by hand.

### As a Claude Code plugin

```
/plugin marketplace add lividlabs/codefall-lite
/plugin install cfl@codefall-lite
```

### As a Codex plugin

```sh
codex plugin marketplace add lividlabs/codefall-lite
codex plugin add cfl@codefall-lite
```

A plugin's skills carry its name in both agents, so they are listed as `cfl:cfl-specify` and so
on.

### By hand

Copy the skill folders into your own skills directory, and every project on the machine has them:

```sh
git clone https://github.com/lividlabs/codefall-lite.git
mkdir -p ~/.claude/skills ~/.agents/skills
cp -R codefall-lite/skills/cfl-* ~/.claude/skills/    # Claude Code
cp -R codefall-lite/skills/cfl-* ~/.agents/skills/    # Codex
```

To install into one project only, copy them into `.claude/skills/` or `.agents/skills/` at the
project's root. Copy all seven: a skill reads files that sit in its neighbours' folders.

In Claude Code the commands are `/cfl-specify` and so on. In Codex, name the skill in your message,
as `$cfl-specify`.

The skills need `git`, with a name and an email set, because every skill commits what it writes:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

`cfl-test` installs an end-to-end test runner into the project when it has none.

## Updating

Each agent installs a plugin from its own saved copy of this repository. Refresh that copy first,
or the agent reports that the old version is the latest.

Claude Code:

```sh
claude plugin marketplace update codefall-lite
claude plugin update cfl@codefall-lite
claude plugin list
```

`claude plugin list` shows the installed version.

Codex, when the marketplace was added by repository name:

```sh
codex plugin marketplace upgrade codefall-lite
ls ~/.codex/plugins/cache/codefall-lite/cfl/
```

The upgrade refreshes the copy and replaces the installed plugin in one step, and the folder's
name is the installed version. When the marketplace was added from a folder on your machine, the
upgrade refuses it. Update the folder and add the plugin again:

```sh
git -C <the folder> pull
codex plugin add cfl@codefall-lite
```

A hand install is updated by pulling the repository and copying `skills/cfl-*` again.

Start a new session afterward. A session that is already open keeps the skills it started with.

## A session

```
/cfl-conceptualize a tool that shortens links, here are my notes: notes.md
/cfl-scaffold a Node.js API
/cfl-specify CONCEPT-001
/cfl-plan SPEC-001
/cfl-implement loop 2 waves SPEC-001
```

The last command builds the plan's tasks, reviews them, tests them, and repeats once to fix what
the first round found. Each step can also be run on its own:

```
/cfl-implement SPEC-001
/cfl-review SPEC-001
/cfl-test SPEC-001
```

A bug you notice yourself takes two commands:

```
/cfl-specify bug the short link ignores the custom alias
/cfl-implement BUG-004
```

## The skills

| Command | What it does | What it writes |
| --- | --- | --- |
| `/cfl-conceptualize [the idea, links, files]` | Thinks an idea through with you | `docs/concepts/CONCEPT-NNN-slug.md` |
| `/cfl-scaffold [what to set up]` | Sets the project up and records its architecture | the project, `AGENTS.md`, `docs/adrs/ADR-001-…md` |
| `/cfl-specify [bug] <the feature or bug>` | Writes requirements with acceptance criteria, or one bug | `docs/specs/SPEC-NNN-slug.md`, or an entry in `docs/bugs.md` |
| `/cfl-plan <SPEC-NNN>` | Designs the change and breaks it into tasks | `docs/plans/PLAN-NNN-slug.md`, ADRs |
| `/cfl-implement [loop [N]] [waves\|serial] <SPEC-NNN\|BUG-NNN>` | Builds the tasks and fixes open bugs | code, tests, commits on a feature branch |
| `/cfl-review [SPEC-NNN]` | Checks the code against the ADRs and the rules | entries in `docs/bugs.md` |
| `/cfl-test <SPEC-NNN>` | Tests every acceptance criterion end to end | `e2e/` tests, entries in `docs/bugs.md` |

### Words on `/cfl-implement`

- `loop 2` runs two rounds of implement, review, and test. `loop` alone asks how many. With no
  `loop`, implement builds once and stops.
- `waves` builds tasks that are ready at the same time in parallel, each by its own worker in a
  git worktree. `serial` builds one task at a time. When you say neither and the plan has tasks
  that could run together, implement asks.
- When the rounds end with bugs still open, implement asks whether to go again.

Before it builds, implement shows a run plan: a table of each task, the wave it is in, the agent
that builds it, and its branch.

## What a project holds afterward

```
AGENTS.md                       the rules for the layers, and the project's commands
docs/
  concepts/CONCEPT-001-….md
  specs/SPEC-001-….md
  plans/PLAN-001-….md
  adrs/ADR-001-clean-architecture.md
  bugs.md                       every bug, one heading for each
e2e/                            one end-to-end test for each acceptance criterion
src/<component>/
  domain/  application/  infrastructure/  presentation/
```

## The architecture

Scaffold records Clean Architecture and dependency injection, in any language:

- Code is grouped by component, and each component holds four layers: `domain`, `application`,
  `infrastructure`, and `presentation`.
- Dependencies point inward only. A use case owns the interfaces it needs, and an outer layer
  implements them.
- A class receives its collaborators through its constructor and never creates them. The parts
  are connected in one place, at the entry point. A TypeScript project does this with Inversify.

Scaffold installs no linter for these rules. Review is what checks the code against them.

In a language other than TypeScript, scaffold follows the language's own conventions and keeps
the same rules.

## TypeScript defaults

A TypeScript project asks nothing about its stack. Every concern has a default, and a library you
name replaces it: `/cfl-scaffold a TypeScript API on Fastify with Postgres` changes two rows and
keeps the rest.

| Concern | Default |
| --- | --- |
| Runtime and package manager | Node 24, npm |
| Dependency injection | Inversify |
| Unit tests | Vitest |
| Formatter | Prettier |
| HTTP server | Hono |
| Input validation | Zod |
| ORM and database | Prisma on SQLite |
| Front end | React with Vite and React Router |
| State in React | TanStack Query for server data, Zustand for shared client state, `useState` for the rest |
| Styling | Tailwind CSS |
| End-to-end tests | Playwright |

Scaffold sets up what the kind of project uses: an API gets the server, a front end gets React, and
a full-stack app gets both as two packages. A part nobody mentioned is left out, and plan or
implement adds it from the same defaults when a spec shows the need, such as a database.

Inversify, the state libraries, and Playwright are Codefall's choices. The rest fill what
Codefall's TypeScript profile leaves open.

## How it differs from Codefall

| | Codefall | codefall-lite |
| --- | --- | --- |
| Meant for | code you ship and maintain | a session of about an hour |
| Setup | the `codefall` command installs skills, settings, and hooks | a plugin, or a copy of seven folders |
| Tasks | beads in Beads, with a dependency graph | a table in the plan |
| Bugs | beads | one file, `docs/bugs.md` |
| Delivery | a pull request for each task | commits on a feature branch, and no pull request |
| Review | several lenses | one: the ADRs and the rules |
| Boundaries | a linter | review |
| First document | a vision | a concept |
| Left out | | mock-up, report, fix, equip, refresh, upgrade |

## License

[MIT](LICENSE)
