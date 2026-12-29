# An HTTP API in TypeScript

The server and the input validation for an API, a service, or a backend. `cfl-scaffold` reads this
after the core setup in `typescript.md`, and `cfl-plan` reads it when a project gains a server
later.

## Contents

- [Setting it up](#setting-it-up)
- [Where each piece goes](#where-each-piece-goes)
- [A route](#a-route)
- [The app and the entry point](#the-app-and-the-entry-point)
- [What scaffold leaves](#what-scaffold-leaves)
- [Rules](#rules)

## Setting it up

```bash
npm install hono @hono/node-server zod dotenv
```

## Where each piece goes

- **Routes** live in a component's `presentation/` directory. A route parses the request, calls
  one use case, and turns the result into a response. It holds no business rule.
- **Validation** of what comes in from outside happens in the route, with Zod. A use case takes
  plain values and never a request object.
- **The app** is built by one function, `buildApp`, which resolves the use cases from the
  container and hands them to the routes.
- **The entry point** starts the server.

## A route

```ts
// src/links/presentation/routes.ts
import { Hono } from "hono";
import { z } from "zod";
import type { CreateLink } from "../application/create-link";

const CreateLinkBody = z.object({ id: z.string().min(1), target: z.url() });

export function linkRoutes(createLink: CreateLink): Hono {
  const routes = new Hono();

  routes.post("/links", async (c) => {
    const body = CreateLinkBody.safeParse(await c.req.json());
    if (!body.success) return c.json({ error: "invalid body" }, 422);
    const link = await createLink.execute(body.data);
    return c.json({ id: link.id, target: link.target }, 201);
  });

  return routes;
}
```

## The app and the entry point

```ts
// src/app.ts
import { Hono } from "hono";
import type { Container } from "inversify";
import { type CreateLink, linkRoutes, TYPES } from "./links";

export function buildApp(container: Container): Hono {
  const app = new Hono();
  app.get("/health", (c) => c.json({ ok: true }));
  app.route("/", linkRoutes(container.get<CreateLink>(TYPES.CreateLink)));
  return app;
}
```

```ts
// src/main.ts
import "reflect-metadata";
import "dotenv/config";
import { serve } from "@hono/node-server";
import { buildApp } from "./app";
import { buildContainer } from "./container";

const port = Number(process.env["PORT"] ?? 3000);
serve({ fetch: buildApp(buildContainer()).fetch, port });
console.log(`listening on http://localhost:${port}`);
```

## What scaffold leaves

A new API has `src/app.ts` with the `/health` route, `src/main.ts`, `src/container.ts` with no
bindings yet, and one test that builds the container and calls the route:

```ts
// src/app.test.ts
import { expect, test } from "vitest";
import { buildApp } from "./app";
import { buildContainer } from "./container";

test("the container resolves and the app answers", async () => {
  const app = buildApp(buildContainer());
  expect((await app.request("/health")).status).toBe(200);
});
```

`app.request` calls the app in the test's own process, with no port and no server to start.

## Rules

- A route calls a use case it was given. It never imports the container and never constructs a
  repository.
- A response is built from plain values. A domain entity is not returned as it is.
- A failure the caller caused answers with a 4xx status and a short reason, and the route decides
  the status, not the use case.
