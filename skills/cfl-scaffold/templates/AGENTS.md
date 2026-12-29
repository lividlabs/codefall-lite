# <project name>

<One line: what this project is.>

[Every bracketed instruction is removed from the written file. This file holds the rules only. The
reasons are in the ADRs.]

## ADRs

- [ADR-NNN Clean Architecture and dependency injection](docs/adrs/ADR-NNN-clean-architecture.md)
- <each later ADR, added by the skill that writes it>

Read every accepted ADR in `docs/adrs/` before designing or changing code. An accepted ADR is
never edited. A decision that changes gets a new ADR that supersedes the old one.

## Structure

- Code is grouped by component under `<source root>/<component>/`.
- Each component holds four layers: `domain/`, `application/`, `infrastructure/`, `presentation/`.
- The entry point is `<entry point>`. It connects the parts and starts the product.

## Layer rules

- Dependencies point inward only: `presentation` and `infrastructure` → `application` → `domain`.
- `domain/` holds entities, value objects, and domain errors. It imports no other layer, no
  framework, and nothing that reads or writes outside the process.
- `application/` holds use cases and the interfaces they need. It imports `domain/` only.
- `infrastructure/` implements the application's interfaces.
- `presentation/` holds routes, handlers, commands, and components. A handler holds no business
  logic, and a use case never takes a delivery type such as a request object.
- One component uses another through its public face, never through its layers.

## Dependency injection

- A class receives its collaborators through its constructor, typed as interfaces, and never
  creates them.
- An interface lives in `application/` with the use case that calls it.
- The parts are connected only at the entry point.
- <how this project wires the parts at the entry point>
- Naming: the interface is `Thing`, an implementation is `<Qualifier>Thing`.

## Stack

- <concern>: <library>, one line for each thing the project uses, such as "HTTP server: Hono".
- A library is added here by the skill that sets it up.

## Tests

- Every task and every fix comes with a test.
- A use case is tested with in-memory implementations of its interfaces, with no database or
  network.
- End-to-end tests live in `e2e/`, one test for each acceptance criterion, named with the
  criterion's identifier.

## Commands

- Run the product: `<command>`
- Run the unit tests: `<command>`
- Build or type-check: `<command>`
- Run every end-to-end test: `<command, once cfl-test sets the runner up>`

## Documents

- `docs/concepts/` — concepts. `docs/specs/` — specs. `docs/plans/` — plans. `docs/adrs/` — ADRs.
- `docs/bugs.md` — every bug, one heading for each. Only the main session writes it.

## Workflow

- Work happens on a feature branch, in small commits with conventional messages.
- Nothing is pushed, merged into the default branch, or opened as a pull request by an agent.
