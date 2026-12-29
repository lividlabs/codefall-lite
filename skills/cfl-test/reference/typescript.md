# End-to-end tests in a TypeScript or JavaScript project

The runner, its configuration, and the shape of a test. `cfl-test` reads this at step 2 when the
project is written in TypeScript or JavaScript and has no end-to-end runner yet.

## The runner

Playwright runs the end-to-end tests for every surface:

| Surface | How the test drives it |
| --- | --- |
| A browser front end | the `page` fixture |
| An HTTP API | the `request` fixture, with no browser |
| A command-line tool | `execFile` from `node:child_process`, inside a Playwright test |

## Setting it up

```bash
npm install --save-dev @playwright/test
npx playwright install chromium   # only when a test uses the page fixture
```

An API or a command-line tool needs no browser, so skip the second command for those. It is the
slow one.

`playwright.config.ts`, at the root of the project:

```ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "e2e",
  testMatch: "**/*.e2e.ts",
  retries: 0,
  workers: 1,
  use: { baseURL: "http://localhost:3000" },
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: true,
  },
});
```

Set `baseURL`, `command`, and `url` to what the project uses, from `AGENTS.md` or `package.json`.
Leave `webServer` out for a command-line tool. Retries stay at zero, because a test that passes on
its second try hides a bug.

Add a script to `package.json`:

```json
"test:e2e": "playwright test"
```

## Commands for `AGENTS.md`

```
- Run every end-to-end test: `npm run test:e2e`
- Run one criterion's test: `npx playwright test -g "SPEC-001-REQ-02-AC-01"`
```

## A test

One file for each requirement, one test for each criterion, and the criterion's identifier opens
the test's name.

A browser front end:

```ts
import { test, expect } from "@playwright/test";

test("SPEC-001-REQ-02-AC-01 the order total includes tax", async ({ page }) => {
  await page.goto("/cart");
  await page.getByRole("button", { name: "Add widget" }).click();
  await expect(page.getByTestId("order-total")).toHaveText("43.20");
});
```

An HTTP API:

```ts
import { test, expect } from "@playwright/test";

test("SPEC-001-REQ-01-AC-02 an empty cart is refused", async ({ request }) => {
  const response = await request.post("/orders", { data: { items: [] } });
  expect(response.status()).toBe(422);
});
```

## Rules

- Find elements by role, label, or visible text first, and by test id when those cannot tell two
  elements apart. Never by CSS class.
- Each test sets up the state it needs and depends on no other test having run.
- Never add a fixed wait. Playwright's assertions wait for the condition on their own.
- A project that already tests with another runner keeps it.
