---
name: cfl-scaffold
description: Set up a project and record its architecture. Given a few words such as "a Node.js app", create the smallest project that runs and has a test runner, then write the Clean Architecture and dependency injection rules into AGENTS.md and one ADR. With no argument in an existing project, add only the rules and the ADR. Use once at the start of a codefall-lite session, before cfl-specify.
argument-hint: "[what to set up, such as \"a Node.js app\" — nothing in an existing project]"
---

# Scaffold

Set a project up so the code that follows has an architecture to follow and a record of it.

The skill leaves three things: a project that runs and can be tested, the rules for its layers in
`AGENTS.md`, and one *ADR*, an architecture decision record, in `docs/adrs/` that says why. Every
later skill reads the rules, and `cfl-review` checks the code against them.

Paths that start with `templates/` or `reference/` are relative to this skill's directory, not the
person's project.

## Files beside this one

- `templates/ADR-clean-architecture.md` — the ADR this skill writes. Read at step 3.
- `templates/AGENTS.md` — the rules this skill writes or adds to the project's `AGENTS.md`. Read at
  step 3.
- `reference/typescript.md` — the layout, the wiring, the commands, and example libraries for a
  TypeScript, JavaScript, or React project. Read at step 2 when the project is one.

## What this skill does not do

It installs no linter for the layer boundaries, and it builds no feature. It sets up the least a
session needs, because the session's time belongs to the feature.

## Process

### 1. Read what is there

Look at the directory: whether it is empty, what language and tools an existing project uses,
whether it is a git repository, and whether `AGENTS.md` or `docs/adrs/` already exist. Read the
newest concept in `docs/concepts/` when there is one, for what the project is for and what stack
it asks for.

Decide which case this is:

- **A new project.** The person named something to set up, or the directory holds no project.
  Take every step.
- **An existing project.** There is code and the person named nothing to set up. Skip step 2.

### 2. Create the project

Take the stack from the person's words. When they named none, take it from the concept, and when
that names none, ask once.

Create the smallest project that runs and has a test runner:

- Use the stack's own generator when it has one and the generator is quick. Otherwise write the
  few files by hand.
- For TypeScript, JavaScript, or React, read `reference/typescript.md` and follow it.
- For any other language, follow that language's conventions for a project's files and its test
  runner, and say what you chose.
- A library the person named is used. Where they named none, choose one that is widely used and
  say which.
- Run `git init` when the directory is not a repository, and write a `.gitignore` for the stack.

Lay out the source so the four layers have a place. When the concept or the person's words name
what the project does, create a folder for that first *component*, a capability of the product
such as `orders`, with the four layer directories inside it. Otherwise leave the layout to the
rules, and the first task creates the directories it needs.

Run the project's tests once, and its build when it has one, to show the setup works.

### 3. Write the rules

Read `templates/ADR-clean-architecture.md` and write it to `docs/adrs/`, numbered one past the
highest `ADR-NNN` there, starting at `001`. Fill in the date, the language's way of expressing an
interface, the entry point's path, and how the parts are wired. The reference file for the
language says how. In a language with no reference file, the parts are connected by hand at the
entry point, unless the person named a container.

Read `templates/AGENTS.md` and write the project's rules from it:

- No `AGENTS.md`: create it from the template.
- An `AGENTS.md` exists: add the sections it lacks and change nothing it already says. When a rule
  it holds contradicts the template, show both and ask.

Fill in the Commands section with the commands that run, test, build, and check this project.

When the project has no `CLAUDE.md`, create one that holds the single line `@AGENTS.md`, so a
harness that reads `CLAUDE.md` loads the same rules.

In an existing project, the rules apply to code written from now on. Move no existing code. Say
which existing directories correspond to which layer when that is clear, and write that into the
Structure section.

### 4. Commit

Check that git has a name and an email before the first commit: `git config user.name` and
`git config user.email`. When either prints nothing, ask the person for the value and set it with
`git config --global`. A new machine has neither, and every later commit fails without them.

Commit everything on the current branch, including any document an earlier step left uncommitted.
A new repository's first commit is `chore: set up the project`. In an existing project the message
is `docs: record the architecture`. Run `git status --short` afterward. It prints nothing.

### 5. Report

Say what was created, the commit's short hash, where the rules and the ADR are, and the commands
that run and test the project. End with the next step: `/cfl-specify`, with the concept's identifier when there is one.

## Rules

- Never overwrite a file the project already has. Add to it, or show the difference and ask.
- The rules are the same in every language: four layers, dependencies pointing inward, and
  collaborators passed in through the constructor. Only the words for them change.
- Choose nothing the session will have to undo. A database, a framework, or a deployment target
  nobody asked for is left out, and `cfl-plan` decides it when a spec needs it.
- Keep it quick. A setup step that fails twice is replaced with a simpler one, and the report says
  so.
