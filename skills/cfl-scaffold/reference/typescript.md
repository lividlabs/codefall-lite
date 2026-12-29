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
has no construct for one.

A service, an API, or a command-line tool:

```bash
npm init -y
npm install --save-dev typescript tsx vitest @types/node
npx tsc --init --rootDir src --outDir dist --strict --module nodenext --target es2022
```

A React front end:

```bash
npm create vite@latest <name> -- --template react-ts
npm install --save-dev vitest @testing-library/react jsdom
```

Add the scripts under [Commands](#commands) to `package.json`. Write a `.gitignore` that holds
`node_modules/`, `dist/`, and `.cfl/`.

## Layout

```
src/
  main.ts                 the entry point: connects the parts and starts the product
  <component>/
    index.ts              the component's public face
    domain/               entities, value objects, domain errors
    application/          use cases, and the interfaces they need
    infrastructure/       implementations of those interfaces
    presentation/         routes, handlers, commands, React components
```

- A component is named for a capability, such as `orders`, never for a layer or a technology.
- Another component imports from `<component>/index.ts` and from nowhere deeper.
- A unit test sits beside the file it tests, as `<name>.test.ts`.
- In a React project the entry point is `src/main.tsx`.

## Wiring

A class takes its collaborators in its constructor, typed as interfaces:

```ts
// src/orders/application/order-repository.ts
export interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | undefined>;
}

// src/orders/application/place-order.ts
export class PlaceOrder {
  constructor(
    private readonly orders: OrderRepository,
    private readonly clock: Clock,
  ) {}

  async execute(input: PlaceOrderInput): Promise<Order> { /* … */ }
}
```

The parts are connected by hand, in one function at the entry point:

```ts
// src/main.ts
const orders = new InMemoryOrderRepository();
const clock = new SystemClock();
const placeOrder = new PlaceOrder(orders, clock);

const app = buildApp({ placeOrder });
app.listen(3000);
```

A test builds the use case the same way, with in-memory implementations:

```ts
const placeOrder = new PlaceOrder(new InMemoryOrderRepository(), new FixedClock("2026-01-01"));
```

When the person asks for a container, use Inversify: tokens in the component's
`application/types.ts`, `@inject(TYPES.Thing)` on every constructor parameter, one container built
at the entry point, and tests that rebind a token to a test double. It needs `reflect-metadata`
and `experimentalDecorators` in `tsconfig.json`. Record the change in an ADR.

## React

- A component never constructs a repository or a client. The entry point builds the use cases and
  passes them down through a context provider, and a component reads them with a hook.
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
| Running TypeScript during development | `tsx` |
| Unit tests | Vitest |
| An HTTP server | Hono, Express, or Fastify |
| Validating input | Zod |
| A front end | React with Vite |
| Server state in React | TanStack Query |
| End-to-end tests | Playwright, set up by `cfl-test` |
| A dependency injection container, when asked for | Inversify |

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
- The wiring line reads: "The parts are connected by hand, in one function at the entry point. A
  container is a later decision with an ADR of its own."
- The commands are `npm run dev`, `npm test`, `npm run typecheck`, and `npm run build`.
