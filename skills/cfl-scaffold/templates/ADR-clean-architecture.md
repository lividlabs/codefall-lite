# ADR-NNN: Clean Architecture and dependency injection

## Status

Accepted — <date>

## Context

The project needs one way to structure its code that keeps the business logic testable and
independent of frameworks, databases, and the way the product is delivered. Without one, each
feature decides again where logic goes, and the code that talks to a database or a framework ends
up mixed with the rules of the business.

Clean Architecture, as Robert C. Martin describes it, answers this with one rule about which way
dependencies point. Something must then connect the parts at run time, which is what dependency
injection does.

## Decision

### The dependency rule

Source-code dependencies point inward only. An inner layer knows nothing of an outer one. When an
inner layer needs something an outer layer provides, the inner layer defines an interface and the
outer layer implements it.

### Layers

From the inside out:

- **`domain/`** — entities, value objects, and domain errors. No framework, no input or output, and
  no interfaces to the outside world.
- **`application/`** — use cases, and the interfaces those use cases depend on, such as a
  repository or a client for another service.
- **`infrastructure/`** — implementations of the application's interfaces: databases, clients for
  other services, the file system, the clock.
- **`presentation/`** — delivery: routes, handlers, commands, and user-interface components. It
  turns a request into a call on a use case and turns the result into a response.

`domain` imports nothing from the other three. `application` imports `domain` only.
`infrastructure` and `presentation` import inward.

### Components

Code is grouped first by *component*, a capability of the product such as `orders`, and the four
layers sit inside each component. One component uses another through the other's public face,
never by reaching into its layers.

### Dependency injection

- A class receives its collaborators through its constructor, typed as interfaces, and does not
  create them. A plain value, such as a date, an amount, or an error, is the exception.
- An interface lives with the code that calls it. A use case owns the interfaces it needs, so they
  sit in `application/`, and the implementation sits in `infrastructure/`.
- The parts are connected in one place, the entry point at `<entry point>`, and nowhere else. No
  use case, handler, or component looks up or constructs its own collaborators.
- <how this project wires the parts at the entry point>
- An interface is named for the thing, such as `OrderRepository`. An implementation adds what
  makes it particular, such as `InMemoryOrderRepository` or `PostgresOrderRepository`.

In this project an interface is written as <the language's construct, such as a TypeScript
`interface` or a Python `Protocol`>.

### Handlers

A handler or controller holds no business logic. A use case never takes a delivery type, such as
an HTTP request object.

## Consequences

- The business logic is tested without a database, a framework, or a network, by passing an
  in-memory implementation to a use case.
- An implementation is replaced without changing the code that uses it.
- There is more indirection than in a plain layered application. For a few lines of simple
  create-and-read code this can feel heavy, and it is accepted for the testability.
- No tool enforces these rules in this project. `cfl-review` reads the code against this ADR, and
  a boundary linter is a later decision with an ADR of its own.

## Related

- Robert C. Martin, "The Clean Architecture" (2012).
