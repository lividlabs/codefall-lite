# A TypeScript project

The default stack, what each kind of project gets, the core setup, the layout, and the wiring.
`cfl-scaffold` reads this at step 2 when the project is written in TypeScript or JavaScript.
`cfl-plan` and `cfl-implement` read the table when the work needs a library the project lacks.

## Contents

- [The default stack](#the-default-stack)
- [What each kind of project gets](#what-each-kind-of-project-gets)
- [The core setup](#the-core-setup)
- [Layout](#layout)
- [Wiring](#wiring)
- [Commands](#commands)
- [What goes into the ADR and AGENTS.md](#what-goes-into-the-adr-and-agentsmd)
- [JavaScript](#javascript)

## The default stack

A TypeScript project asks the person nothing about its stack. Every concern takes the default in
this table, and a library the person names replaces that row.

| Concern | Default | Set up by |
| --- | --- | --- |
| Runtime | Node 24 | this file |
| Package manager | npm | this file |
| Running TypeScript | `tsx` | this file |
| Dependency injection | Inversify, with `reflect-metadata` | this file |
| Unit tests | Vitest | this file |
| Formatter | Prettier | this file |
| HTTP server | Hono | `typescript-api.md` |
| Input validation | Zod | `typescript-api.md` |
| ORM | Prisma | `typescript-prisma.md` |
| Database | SQLite | `typescript-prisma.md` |
| Front-end build | Vite, with React | `typescript-react.md` |
| Router | React Router | `typescript-react.md` |
| Server state in React | TanStack Query | `typescript-react.md` |
| Shared client state | Zustand | `typescript-react.md` |
| Local UI state | `useState` / `useReducer` | `typescript-react.md` |
| Styling | Tailwind CSS | `typescript-react.md` |
| End-to-end tests | Playwright | `cfl-test` |
| Boundary linter | none | — |

The commands in these files were run on 2026-12-29 with Node 24, TypeScript 7.1, Inversify 8,
Vitest 5, Hono 5, Zod 4, Prisma 7.10, Vite 8, React 19, React Router 8, and Tailwind 4. A tool
changes between major versions. When a command here fails or a tool writes something other than
what a file here shows, follow the tool's own output and its documentation.

## What each kind of project gets

Judge the kind from the person's words and the concept, and set up everything that kind uses, so
the first feature starts from a stack that runs and passes a test.

| The words say | Set up |
| --- | --- |
| an API, a service, a backend | The core, then `typescript-api.md` |
| a front end, a web app with no server | `typescript-react.md` |
| a web app with a server, a full-stack app | Both, as two packages, per `typescript-react.md` |
| a command-line tool, a worker, a script | The core |
| a library other code imports | The core without Inversify. A library connects its parts with a factory written by hand |

Add the database, per `typescript-prisma.md`, when the words or the concept say something is
stored. When they do not say, leave it out. It is added later, when a spec or the person shows
the need.

## The core setup

Install everything in as few `npm install` commands as you can:

```bash
npm init -y
npm pkg set type=module
npm install inversify reflect-metadata
npm install --save-dev typescript tsx vitest @types/node prettier
```

When a tool then reports a missing native binding, npm skipped an optional dependency. Remove
`node_modules` and `package-lock.json` and run `npm install` again.

Write `tsconfig.json` by hand:

```json
{
  "compilerOptions": {
    "rootDir": "src",
    "noEmit": true,
    "module": "preserve",
    "moduleResolution": "bundler",
    "target": "es2022",
    "types": ["node"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "skipLibCheck": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": false
  },
  "include": ["src"]
}
```

`tsx` runs the program, and `tsc` only checks types. Node's own TypeScript support cannot run
decorators, so the program is never started with plain `node`.

`vitest.config.ts`, and the setup file it names:

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: { setupFiles: ["./src/test-setup.ts"], include: ["src/**/*.test.ts"] },
});
```

```ts
// src/test-setup.ts
import "reflect-metadata";
```

Write a `.gitignore` that holds `node_modules/`, `dist/`, `.env`, `*.db`, and `.cfl/`, and a
`.prettierignore` that holds `docs/`, `dist/`, and `src/generated/`.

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
- Another component, `container.ts`, and `main.ts` import from `<component>/index.ts` and from
  nowhere deeper.
- A unit test sits beside the file it tests, as `<name>.test.ts`.
- A type is imported with `import type`.

## Wiring

A project with an *app*, a program that starts by its own entry point, wires its parts with
Inversify.

**Tokens.** Each component names what can be injected in `application/types.ts`:

```ts
export const TYPES = {
  LinkRepository: Symbol.for("LinkRepository"),
  CreateLink: Symbol.for("CreateLink"),
};
```

**Classes.** A class is marked `@injectable()` and takes its collaborators in its constructor.
Every parameter is typed as an interface and names its token:

```ts
// src/links/application/create-link.ts
import { inject, injectable } from "inversify";
import { Link } from "../domain/link";
import type { LinkRepository } from "./link-repository";
import { TYPES } from "./types";

@injectable()
export class CreateLink {
  constructor(@inject(TYPES.LinkRepository) private readonly links: LinkRepository) {}

  async execute(input: { id: string; target: string }): Promise<Link> {
    const link = new Link(input.id, input.target);
    await this.links.save(link);
    return link;
  }
}
```

**The container.** One file binds each token to its implementation:

```ts
// src/container.ts
import { Container } from "inversify";
import { CreateLink, InMemoryLinkRepository, type LinkRepository, TYPES } from "./links";

export function buildContainer(): Container {
  const container = new Container();
  container.bind<LinkRepository>(TYPES.LinkRepository).to(InMemoryLinkRepository).inSingletonScope();
  container.bind<CreateLink>(TYPES.CreateLink).to(CreateLink);
  return container;
}
```

**The entry point** imports `reflect-metadata` first, builds the container, and is the only code
that resolves from it.

**Rules.**

- Inject interfaces only. A configuration value or a client object bound by its token is the
  exception.
- Name the token on every constructor parameter with `@inject(TYPES.Thing)`. An interface has no
  type at run time, so Inversify cannot work a parameter out from its type.
- Only the entry point, and the function it calls to build the app, resolve from the container. A
  use case, a handler, or a component that calls `container.get` is using the container as a
  service locator, and `cfl-review` reports it.
- A unit test builds the class directly with in-memory implementations and needs no container. One
  test builds the real container and resolves from it, because a binding that is missing fails
  only at run time.

## Commands

```bash
npm pkg set scripts.dev="tsx watch src/main.ts" scripts.start="tsx src/main.ts" \
  scripts.test="vitest run" scripts.typecheck="tsc --noEmit" scripts.format="prettier --write ."
```

## What goes into the ADR and AGENTS.md

- The source root is `src/`, and the entry point is `src/main.ts`, or `src/main.tsx` in a front
  end.
- An interface is a TypeScript `interface`.
- The wiring line reads: "The parts are wired with Inversify. Tokens live in each component's
  `application/types.ts`, every constructor parameter names its token with `@inject`, and
  `src/container.ts` is the one place that binds implementations. Only the entry point resolves
  from the container."
- The Stack section of `AGENTS.md` lists each row of the table that was set up.
- The commands are `npm run dev`, `npm test`, `npm run typecheck`, and `npm run format`.

## JavaScript

Use TypeScript unless the person asked for JavaScript. In JavaScript the layers and the rules are
the same, an interface is a documented shape written as a JSDoc `@typedef`, and the parts are
connected by hand at the entry point, because decorators need TypeScript.
