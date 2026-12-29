# A TypeScript, JavaScript, or React project

The layout, the wiring, the commands, and example libraries. `cfl-scaffold` reads this at step 2
when the project is written in TypeScript or JavaScript, with or without React.

## Contents

- [Creating the project](#creating-the-project)
- [Layout](#layout)
- [Wiring](#wiring)
- [React](#react)
- [Libraries](#libraries)
- [Commands](#commands)
- [What goes into the ADR and AGENTS.md](#what-goes-into-the-adr-and-agentsmd)

## Creating the project

Use TypeScript unless the person asked for JavaScript. The rules are the same in both. In
JavaScript an interface is a documented shape, written as a JSDoc `@typedef`, because the language
has no construct for one, and the parts are connected by hand, because decorators need TypeScript.

A service, an API, or a command-line tool:

```bash
npm init -y
npm install inversify reflect-metadata
npm install --save-dev typescript tsx vitest @types/node
npx tsc --init --rootDir src --outDir dist --strict --module nodenext --target es2022
```

A React front end:

```bash
npm create vite@latest <name> -- --template react-ts
npm install inversify reflect-metadata
npm install --save-dev vitest @testing-library/react jsdom
```

In `tsconfig.json`, or `tsconfig.app.json` in a Vite project, turn decorators on and leave their
metadata off:

```json
"experimentalDecorators": true,
"emitDecoratorMetadata": false
```

Add the scripts under [Commands](#commands) to `package.json`. Write a `.gitignore` that holds
`node_modules/`, `dist/`, and `.cfl/`.

## Layout

```
src/
  main.ts                 the entry point: builds the container and starts the product
  container.ts            the one place that binds implementations to interfaces
  test-setup.ts           imports reflect-metadata for the unit tests
  <component>/
    index.ts              the component's public face
    domain/               entities, value objects, domain errors
    application/          use cases, the interfaces they need, and types.ts with the tokens
    infrastructure/       implementations of those interfaces
    presentation/         routes, handlers, commands, React components
```

- A component is named for a capability, such as `orders`, never for a layer or a technology.
- Another component imports from `<component>/index.ts` and from nowhere deeper.
- A unit test sits beside the file it tests, as `<name>.test.ts`.
- In a React project the entry point is `src/main.tsx`.

## Wiring

A project with an app wires its parts with Inversify. A project has an *app* when it holds a
program that starts by its own entry point, such as a service, an API, a command-line tool, or a
front end. A library that another program loads has no app, and connects its parts with factories
written by hand.

**Tokens.** Each component names what can be injected in `application/types.ts`:

```ts
// src/orders/application/types.ts
export const TYPES = {
  OrderRepository: Symbol.for("OrderRepository"),
  Clock: Symbol.for("Clock"),
  PlaceOrder: Symbol.for("PlaceOrder"),
};
```

**Classes.** A class is marked `@injectable()` and takes its collaborators in its constructor.
Every parameter is typed as an interface, imported with `import type`, and names its token:

```ts
// src/orders/application/place-order.ts
import { inject, injectable } from "inversify";
import type { Clock } from "./clock";
import type { OrderRepository } from "./order-repository";
import { TYPES } from "./types";

@injectable()
export class PlaceOrder {
  constructor(
    @inject(TYPES.OrderRepository) private readonly orders: OrderRepository,
    @inject(TYPES.Clock) private readonly clock: Clock,
  ) {}

  async execute(input: PlaceOrderInput): Promise<Order> { /* … */ }
}
```

**The container.** One file binds each token to its implementation, and the entry point is the
only code that resolves from it:

```ts
// src/container.ts
import { Container } from "inversify";

export function buildContainer(): Container {
  const container = new Container();
  container.bind<OrderRepository>(TYPES.OrderRepository).to(InMemoryOrderRepository).inSingletonScope();
  container.bind<Clock>(TYPES.Clock).to(SystemClock);
  container.bind<PlaceOrder>(TYPES.PlaceOrder).to(PlaceOrder);
  return container;
}

// src/main.ts
import "reflect-metadata";

const container = buildContainer();
const app = buildApp({ placeOrder: container.get<PlaceOrder>(TYPES.PlaceOrder) });
app.listen(3000);
```

**Rules.**

- Inject interfaces only. A configuration value injected by its token is the one exception.
- Name the token on every constructor parameter with `@inject(TYPES.Thing)`. An interface has no
  type at run time, so Inversify cannot work a parameter out from its type.
- Only the entry point resolves from the container. A use case, a handler, or a component that
  calls `container.get` is using the container as a service locator, and `cfl-review` reports it.
- As the project grows, each component may export a `ContainerModule` that binds its own classes,
  and `container.ts` loads the modules. Follow the installed Inversify version's documentation for
  the module's form.

**Tests.** A unit test builds the class directly with in-memory implementations and needs no
container:

```ts
const placeOrder = new PlaceOrder(new InMemoryOrderRepository(), new FixedClock("2026-01-01"));
```

A test that needs the whole app builds the container and rebinds a token to a test double before
resolving. The decorators need `reflect-metadata` loaded, so the unit tests load it once:

```ts
// src/test-setup.ts
import "reflect-metadata";

// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({ test: { setupFiles: ["./src/test-setup.ts"] } });
```

## React

- The container wires the logic that does not depend on React: use cases, repositories, clients.
  The entry point builds it and puts it in a context provider, and a component reads a use case
  through a `useInjection` hook. A component never constructs a repository or calls the container
  directly.
- The query client and any store stay out of the container. They are set up the way React expects,
  through their own providers and hooks.
- Server state is held by TanStack Query, navigation state by the router, and local state by
  `useState`. Add a store such as Zustand only for client state that several distant components
  share.
- Components sit in the component's `presentation/` directory. A component holds no business
  rule: it calls a use case and shows the result.

## Libraries

These are examples. A library the person names comes first, and a project that already uses one
keeps it.

| Need | Example |
| --- | --- |
| Dependency injection | Inversify, with `reflect-metadata` |
| Running TypeScript during development | `tsx` |
| Unit tests | Vitest |
| An HTTP server | Hono, Express, or Fastify |
| Validating input | Zod |
| A front end | React with Vite |
| Server state in React | TanStack Query |
| End-to-end tests | Playwright, set up by `cfl-test` |

## Commands

```json
"scripts": {
  "dev": "tsx watch src/main.ts",
  "test": "vitest run",
  "typecheck": "tsc --noEmit",
  "build": "tsc"
}
```

A Vite project keeps the `dev` and `build` scripts its template wrote, and gets `test` and
`typecheck` added.

## What goes into the ADR and AGENTS.md

- The source root is `src/`, and the entry point is `src/main.ts` or `src/main.tsx`.
- An interface is a TypeScript `interface`.
- The wiring line reads: "The parts are wired with Inversify. Tokens live in each component's
  `application/types.ts`, every constructor parameter names its token with `@inject`, and
  `src/container.ts` is the one place that binds implementations. Only the entry point resolves
  from the container."
- The commands are `npm run dev`, `npm test`, `npm run typecheck`, and `npm run build`.
