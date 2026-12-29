# A React front end in TypeScript

The build, the router, the state libraries, the styling, and how a component reaches a use case.
`cfl-scaffold` reads this for a front end or a full-stack app, and `cfl-plan` reads it when a
project gains a front end later.

## Contents

- [Setting it up](#setting-it-up)
- [Where each piece goes](#where-each-piece-goes)
- [Reaching a use case from a component](#reaching-a-use-case-from-a-component)
- [The entry point](#the-entry-point)
- [A page and its test](#a-page-and-its-test)
- [State](#state)
- [A front end with an API](#a-front-end-with-an-api)
- [Rules](#rules)

## Setting it up

```bash
npm create vite@latest <name> -- --template react-ts
cd <name>
npm install react-router @tanstack/react-query zustand inversify reflect-metadata
npm install --save-dev tailwindcss @tailwindcss/vite vitest @testing-library/react jsdom prettier
```

In `tsconfig.app.json`, turn decorators on. The template sets `erasableSyntaxOnly`, which refuses
them and refuses constructor parameters declared with `private readonly`:

```json
"erasableSyntaxOnly": false,
"experimentalDecorators": true,
"emitDecoratorMetadata": false
```

`vite.config.ts`:

```ts
import tailwindcss from "@tailwindcss/vite";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  test: { environment: "jsdom", setupFiles: ["./src/test-setup.ts"] },
});
```

`src/index.css` holds one line, `@import "tailwindcss";`, and `src/test-setup.ts` holds
`import "reflect-metadata";`. Delete the template's `App.tsx` and `App.css`.

```bash
npm pkg set scripts.test="vitest run" scripts.typecheck="tsc -b" scripts.format="prettier --write ."
```

## Where each piece goes

The layout and the wiring are the ones in `typescript.md`. In a front end:

- **Components and pages** live in a component's `presentation/` directory. They show data and
  call use cases, and hold no business rule.
- **A gateway** is the interface a use case needs to reach the server. The interface sits in
  `application/`, and the implementation that calls `fetch` sits in `infrastructure/`.
- **The container** wires the code that does not depend on React: use cases and gateways.

## Reaching a use case from a component

The entry point puts the container in a context, and a component reads a use case with a hook:

```tsx
// src/injection.tsx
import type { Container } from "inversify";
import { createContext, type ReactNode, useContext } from "react";

const ContainerContext = createContext<Container | undefined>(undefined);

export function InjectionProvider(props: { container: Container; children: ReactNode }) {
  return <ContainerContext value={props.container}>{props.children}</ContainerContext>;
}

export function useInjection<T>(token: symbol): T {
  const container = useContext(ContainerContext);
  if (!container) throw new Error("useInjection needs an InjectionProvider above it");
  return container.get<T>(token);
}
```

## The entry point

```tsx
// src/main.tsx
import "reflect-metadata";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter, Route, Routes } from "react-router";
import { buildContainer } from "./container";
import "./index.css";
import { InjectionProvider } from "./injection";
import { LinksPage } from "./links";

const container = buildContainer();
const queryClient = new QueryClient();

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <InjectionProvider container={container}>
      <QueryClientProvider client={queryClient}>
        <BrowserRouter>
          <Routes>
            <Route path="/" element={<LinksPage />} />
          </Routes>
        </BrowserRouter>
      </QueryClientProvider>
    </InjectionProvider>
  </StrictMode>,
);
```

## A page and its test

```tsx
// src/links/presentation/links-page.tsx
import { useQuery } from "@tanstack/react-query";
import { useInjection } from "../../injection";
import type { ListLinks } from "../application/list-links";
import { TYPES } from "../application/types";

export function LinksPage() {
  const listLinks = useInjection<ListLinks>(TYPES.ListLinks);
  const { data = [] } = useQuery({ queryKey: ["links"], queryFn: () => listLinks.execute() });
  return (
    <ul className="p-4 text-lg">
      {data.map((link) => (
        <li key={link.id}>{link.target}</li>
      ))}
    </ul>
  );
}
```

A component's test builds a container of its own and binds the gateway to a test double:

```tsx
const container = new Container();
const gateway: LinkGateway = { list: async () => [{ id: "a", target: "https://example.com" }] };
container.bind<LinkGateway>(TYPES.LinkGateway).toConstantValue(gateway);
container.bind<ListLinks>(TYPES.ListLinks).to(ListLinks);

render(
  <InjectionProvider container={container}>
    <QueryClientProvider client={new QueryClient()}>
      <LinksPage />
    </QueryClientProvider>
  </InjectionProvider>,
);

expect(await screen.findByText("https://example.com")).toBeTruthy();
```

## State

| Kind of state | Held by |
| --- | --- |
| Data from the server | TanStack Query |
| Where the user is | the router |
| Client state several distant components share | a Zustand store |
| State of one component | `useState` or `useReducer` |

Server data and the current route are never copied into a store. The query client and a store
stay out of the container: each is set up the way React expects, through its own provider or
hook.

## A front end with an API

A full-stack app is two packages in one repository, each with the layout in `typescript.md`:

```
package.json        "workspaces": ["api", "web"]
api/                the API, per typescript-api.md
web/                the front end, per this file
```

The root `package.json` runs both:

```json
{
  "private": true,
  "workspaces": ["api", "web"],
  "scripts": {
    "test": "npm test --workspaces",
    "typecheck": "npm run typecheck --workspaces"
  }
}
```

Run `npm install` once, at the root. In development the front end reaches the API through Vite's
proxy, so the browser sees one address. Add to `web/vite.config.ts`:

```ts
server: { proxy: { "/api": "http://localhost:3000" } },
```

The API then serves its routes under `/api`. Each package has its own `AGENTS.md` section for its
commands, and the architecture ADR covers both.

## Rules

- A component never constructs a gateway and never imports the container. It asks for a use case
  through `useInjection`.
- Only `useInjection` resolves from the container below the entry point.
- Styling is Tailwind classes on the element. A component library is added only when the person
  asks for one.
- Find elements in tests by role, label, or visible text.
