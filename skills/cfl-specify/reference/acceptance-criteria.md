# Acceptance criteria

How a criterion is worded and what makes it testable. `cfl-specify` reads this before writing
criteria for a spec or a bug, and `cfl-test` reads it to turn each criterion into a test.

## The form

Criteria are written in *EARS*, the Easy Approach to Requirements Syntax, which gives every
criterion the same parts in the same order:

```
While <optional pre-condition>, when <optional trigger>,
the <system> shall <system response>
```

| Pattern | Shape | Use for |
| --- | --- | --- |
| Ubiquitous | `The system shall <response>` | facts that are always true |
| State driven | `While <precondition>, the system shall <response>` | what holds throughout a state |
| Event driven | `When <trigger>, the system shall <response>` | a response to an expected event |
| Unwanted behaviour | `If <trigger>, then the system shall <response>` | a response to a failure or bad input |
| Complex | `While <precondition>, when <trigger>, the system shall <response>` | a combination of these |

An example:

```
SPEC-003-REQ-01-AC-01
  WHEN the user selects export on a list that has at least one task,
  the system SHALL produce a file containing each task's title and whether it is done

SPEC-003-REQ-01-AC-02
  IF the list is empty, THEN the system SHALL say so and SHALL produce no file

SPEC-003-REQ-01-AC-03
  The system SHALL order exported tasks by the date they were added
```

## Rules

- **Pick the pattern that fits.** "WHEN the user views a task THEN the system SHALL display its
  tags" is always true, so it is written "The system SHALL display a task's tags".
- **A failure uses `IF … THEN`.** That keeps the failure paths visible as a group.
- **Every criterion has a subject.** Say "the system" or name the system, the same way throughout a
  document.
- **A criterion is observable in the running product.** Someone using the product, or a test
  driving it, can see whether it holds. "The system SHALL store tasks in a table" is a design, and
  "The system SHALL show a saved task after a reload" is a criterion.
- **A criterion names no technology.** No library, table, endpoint, or component name.
- **One criterion checks one thing.** Two responses that can fail separately are two criteria.
- **Numbers are stated.** "Quickly" is not testable; "within two seconds" is.
- **This form is for criteria only.** Context, assumptions, and every other section are plain
  prose with no `SHALL`.

## Identifiers

A criterion in a spec is `SPEC-NNN-REQ-NN-AC-NN`. Identifiers are never renumbered once a spec is
`Ready`, because tests and bug entries cite them. A bug's criteria are written as a plain list
under its entry and are cited as `BUG-NNN`, with no identifier of their own.
