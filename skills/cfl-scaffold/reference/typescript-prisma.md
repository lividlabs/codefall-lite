# A database in TypeScript: Prisma on SQLite

How a TypeScript project stores data. `cfl-scaffold` reads this when the person's words or the
concept say something is stored. `cfl-plan` and `cfl-implement` read it when a project gains a
database later, and setting it up is then a task of its own.

SQLite keeps the database in one file and needs no server running. Prisma also drives PostgreSQL,
and a project moves to it by changing the provider and the adapter and making its migrations
again.

## Contents

- [Setting it up](#setting-it-up)
- [Where each piece goes](#where-each-piece-goes)
- [The client and the container](#the-client-and-the-container)
- [A repository](#a-repository)
- [Tests](#tests)
- [The decision record](#the-decision-record)
- [Rules](#rules)

## Setting it up

```bash
npm install @prisma/client @prisma/adapter-better-sqlite3 dotenv
npm install --save-dev prisma
npx prisma init --datasource-provider sqlite --no-skills
```

`prisma init` writes `prisma/schema.prisma`, a Prisma config file at the project's root, a `.env`
that holds `DATABASE_URL="file:./dev.db"`, and entries in `.gitignore`. `--no-skills` keeps it
from adding its own agent skills to the project.

The schema it writes puts the generated client inside the source tree:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "sqlite"
}
```

Add a model for each thing that is stored, then make the migration and the client:

```bash
npx prisma migrate dev --name init
npx prisma generate
```

Run both again after every change to the schema, with a new name for the migration. Add
`src/generated/` to `.prettierignore`, and `*.db` to `.gitignore`. The migrations under
`prisma/migrations/` are committed, and the database file and the generated client are not.

## Where each piece goes

- **The schema** is `prisma/schema.prisma`. It describes storage and is not the domain model.
- **A repository** in a component's `infrastructure/` directory implements an interface that
  `application/` owns. It is the only code in the component that imports Prisma.
- **Mapping** happens in the repository. It turns Prisma's rows into domain entities and back, so
  `domain/` and `application/` never import a generated type.
- **The client** is made once, in `src/container.ts`, and bound by a token.

## The client and the container

```ts
// src/container.ts
import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";
import { Container } from "inversify";
import { PrismaClient } from "./generated/prisma/client";
import { CreateLink, type LinkRepository, PrismaLinkRepository, TYPES } from "./links";

export function buildContainer(databaseUrl: string): Container {
  const container = new Container();
  const prisma = new PrismaClient({ adapter: new PrismaBetterSqlite3({ url: databaseUrl }) });
  container.bind<PrismaClient>(TYPES.PrismaClient).toConstantValue(prisma);
  container.bind<LinkRepository>(TYPES.LinkRepository).to(PrismaLinkRepository).inSingletonScope();
  container.bind<CreateLink>(TYPES.CreateLink).to(CreateLink);
  return container;
}
```

The entry point passes the address in: `buildContainer(process.env["DATABASE_URL"] ?? "file:./dev.db")`,
after `import "dotenv/config"`. Add `PrismaClient: Symbol.for("PrismaClient")` to the tokens.

## A repository

```ts
// src/links/infrastructure/prisma-link-repository.ts
import { inject, injectable } from "inversify";
import type { PrismaClient } from "../../generated/prisma/client";
import type { LinkRepository } from "../application/link-repository";
import { TYPES } from "../application/types";
import { Link } from "../domain/link";

@injectable()
export class PrismaLinkRepository implements LinkRepository {
  constructor(@inject(TYPES.PrismaClient) private readonly prisma: PrismaClient) {}

  async save(link: Link): Promise<void> {
    await this.prisma.link.upsert({
      where: { id: link.id },
      create: { id: link.id, target: link.target },
      update: { target: link.target },
    });
  }

  async findById(id: string): Promise<Link | undefined> {
    const row = await this.prisma.link.findUnique({ where: { id } });
    return row ? new Link(row.id, row.target) : undefined;
  }
}
```

## Tests

- A use case is tested with an in-memory implementation of its repository interface, with no
  database. Every repository interface gets one, in `infrastructure/`.
- One test builds the real container against the development database and calls a route, to show
  that the bindings resolve and a query runs.
- End-to-end tests use a database file of their own. Set `DATABASE_URL` to another file for the
  run, and bring it up to date first with `npx prisma migrate deploy`.

## The decision record

A database is hard to reverse, so the skill that sets it up writes an ADR for it, from
`../cfl-plan/templates/ADR.md`: Prisma on SQLite, why, and that a move to PostgreSQL changes the
provider, the adapter, and the migrations.

## Rules

- `domain/` and `application/` import nothing from Prisma or from `src/generated/`.
- Each component reads and writes its own models. It reaches another component's data through
  that component's public face, never through its tables.
- A schema change comes with its migration in the same commit.
- A generated file is never edited.
