---
name: cfl-conceptualize
description: Work an idea into a concept document before anyone specifies it. Start from what the person brings (a few ideas, links, files, a prompt from an interviewer), read it, think it through with them, and write docs/concepts/CONCEPT-NNN-slug.md, which says what is wrong, the rough shape of an answer, and what is still open. Use at the start of a codefall-lite session, before cfl-specify.
argument-hint: "[the idea, and any links or files to read]"
---

# Conceptualize

Think an idea through with the person and write down where it landed, before anyone decides what
the product does or how it is built.

The output is a *concept*: a short document at `docs/concepts/CONCEPT-NNN-slug.md` that says what
is wrong, who has the problem, and the rough shape of an answer. `cfl-specify` reads it.

Paths that start with `templates/` are relative to this skill's directory, not the person's
project.

## Files beside this one

- `templates/CONCEPT.md` — the concept's sections. Read before writing the document.

## Scope

A concept carries the why and the rough shape. It stops before the detail a spec needs.

| In a concept | Left to `cfl-specify` |
| --- | --- |
| The problem, and who has it | What a user observes when the product works |
| The rough shape of an answer | Acceptance criteria |
| What is deliberately not covered | Screens, fields, endpoints, data models |
| What nobody has decided yet | Tasks and their order |

## Process

The person sets the pace. They arrive with something: a sentence, a few ideas, links, files, or a
prompt someone handed them. How far the thinking goes before the document is written is theirs to
decide, and nothing here is a required step when the conversation has already covered it.

### 1. Take in what the person brought

Read every file and link they named. Say back, in a few lines, what you understand the idea to be
and what you found in the material that bears on it.

### 2. Think it through with them

Work on the idea together. Ask about what is unclear, one question at a time. Offer directions the
person has not named, with what each costs. Research when a fact would change the direction, and
say where each fact came from. Draw or describe a sketch when the person asks for one.

Stop when the person says the idea is ready to write down, or when your questions have stopped
changing the answer. Say so and move to the document.

### 3. Write the concept

Read `templates/CONCEPT.md`. Every section in it is optional, and a section it does not list is
allowed when the session produced something that belongs in the document. Write only what was said
or found. A question nobody answered goes under Open questions, never answered by a guess.

Number the document one past the highest `CONCEPT-NNN` in `docs/concepts/`, starting at `001`. The
slug is two to four words from the title.

### 4. Commit the concept

Commit the document as soon as it is written, on the current branch, with a `docs:` message that
names it, such as `docs: add CONCEPT-001 link shortener`.

- A directory that is not a git repository gets `git init` first.
- Run `git status --short` after the commit. The files this step wrote are no longer listed.
- When git refuses the commit, stop and say why, with the fix. A new machine needs
  `git config --global user.name` and `git config --global user.email` set before its first
  commit.

### 5. Show it

Show the document. Change what the person asks to change, and commit each change.

### 6. Report

Say where the document is, its commit's short hash, and what is still open. End with the next
step: `/cfl-scaffold` when the project does not exist yet, otherwise `/cfl-specify CONCEPT-NNN`.

## Rules

- A concept someone could build from has gone too far. Move that detail to the spec.
- Never invent an answer. An unknown is recorded as an open question.
- Keep the person's words where they are clear.
- Material the person brought is cited under Sources with its path or link.
- Everything this skill writes is committed before it reports, and the report gives each commit's
  short hash. Work is never left uncommitted to wait for an answer.
