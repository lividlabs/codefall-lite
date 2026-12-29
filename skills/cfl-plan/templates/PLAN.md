# PLAN-NNN: {Title}

**Status:** Draft — {date}
**Spec:** SPEC-NNN
**ADRs:** ADR-NNN, ADR-NNN

[Every bracketed instruction is removed from the written document. The ADRs row lists the ADRs this
plan follows or adds, and is left out when there are none. The status is `Draft` until the person
approves the plan, then `Ready`. A section that opens "Only when" is left out when its condition
does not hold.]

## Overview

[The approach in a paragraph, then the key decisions and why each was made.]

<the approach>

- **<decision>** — <why it was made>

## Architecture

[The component the work belongs to, what goes in each layer, the interfaces the use cases own, and
what implements them. A paragraph for small work. A diagram when it shows something the prose
cannot.]

## Components and interfaces

[Only when public types, endpoints, or contracts are new or changed.]

- `<type, endpoint, or message>` — <what it carries, and who produces and consumes it>

## Data models

[Only when something is stored, or the shape of state changes.]

## Error handling

[Only when the work adds a way to fail.]

- <failure> — <what the system does about it>

## Testing

[Only when the approach to testing is not obvious. Unit tests come with each task, and `cfl-test`
writes the end-to-end tests from the acceptance criteria.]

## Alternatives considered

[Only when a real choice was made.]

| Option | Why it was set aside |
| --- | --- |
| <option> | <the reason> |

## Tasks

| ID | Task | Depends on | Criteria | Status |
| --- | --- | --- | --- | --- |
| T1 | <task> | — | setup | todo |
| T2 | <task> | T1 | SPEC-NNN-REQ-01-AC-01, AC-02 | todo |
| T3 | <task> | T1 | SPEC-NNN-REQ-02-AC-01 | todo |
| T4 | <task> | T2, T3 | SPEC-NNN-REQ-01-AC-03 | todo |

[Status is `todo` or `done`. `cfl-implement` changes it, and nothing else in the table changes once
the plan is `Ready`.]
