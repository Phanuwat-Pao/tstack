---
name: stack-audit
description: Trigger this if the user says 'stack audit'.
---

# Stack audit

Check whether a repo still follows its template stack, and report where it
drifted. The audit reads code, and for loading states it runs the app to take
screenshots. It never edits the repo, adds dependencies, commits or pushes.
Fixes are a separate request from the user.

## What to audit, against what

- **Repo:** the path after "stack audit", otherwise the repo in the current
  directory. If neither is a Node repo, ask which one.
- **Template:** the template repo your instructions name for stack audits
  (CLAUDE.md, AGENTS.md or a rules file). Without one, use
  `~/create-t3-turbo`. If that does not exist either, ask.
- **Reference data table:** your instructions may name a repo whose data
  table follows the contract below. Read it when it exists, and cite it in
  findings as the code to copy.
- **Account and data for screenshots:** your instructions may name a test
  account and the data it sees. Section 4 uses them to see pages with rows.

Audit what ships, not a stale checkout. Run `git fetch` in both repos. If a
checkout is behind its default branch on origin, or has local changes, add a
detached worktree of `origin/<default>` under `~/.cache/stack-audit/` and
audit that. Remove the worktree when done. Say in the report which commit of
each repo you audited.

## 1. Dependencies and tooling

Compare the repo's `package.json` files with the template's. Read only
tracked files in the workspaces that `pnpm-workspace.yaml` lists (or
`workspaces` in the root `package.json`), so vendored code and fixtures do
not count. A `catalog:` version comes from the `catalog:` or `catalogs:`
section of `pnpm-workspace.yaml`. Check:

- `packageManager`, the lockfiles (only `pnpm-lock.yaml`) and `engines.node`
- the template's root files the repo lacks: `pnpm-workspace.yaml`,
  `turbo.json`, `lefthook.yml`, `oxlint.config.ts`, `oxfmt.config.ts`,
  `AGENTS.md`, `t3.json`, `idp.yaml`
- the root scripts `check`, `check:fix`, `typecheck`, `lint:ws` and `build`
  where they differ from the template's
- packages the template replaced:

  | Repo uses | Template uses |
  | --- | --- |
  | react-hook-form, `@hookform/*`, formik, final-form | `@tanstack/react-form` |
  | `@trpc/*` | `@orpc/*` |
  | next-auth, `@auth/*`, lucia, `@clerk/*` | better-auth |
  | prisma, typeorm, sequelize, mongoose | drizzle-orm |
  | swr | `@tanstack/react-query` |
  | AG Grid, MUI DataGrid, react-data-table-component, Mantine or Material React Table, react-table 7 | `@tanstack/react-table` with the shadcn data table |
  | next-intl, react-intl, `@lingui/*` | i18next and react-i18next |
  | yup, joi, valibot, superstruct | zod |
  | moment, dayjs, luxon | date-fns |
  | ESLint, Prettier, Biome | ultracite (oxlint and oxfmt) |
  | husky, lint-staged | lefthook |
  | tailwindcss-animate | tw-animate-css |
  | `@radix-ui/react-form` | the UI package's TanStack Form hook |

- template packages the repo has a major or more behind (for `0.x`, the
  minor counts as the major)
- core packages the repo lacks: next, react, `@orpc/server`, `@orpc/client`,
  `@orpc/tanstack-query`, `@tanstack/react-query`, `@tanstack/react-form`,
  better-auth, drizzle-orm, zod, tailwindcss, i18next, react-i18next, turbo,
  ultracite, oxlint, oxfmt, lefthook, typescript, vitest, expo
- packages several workspaces share but pin each on their own instead of
  through the catalog

Judge each difference. A missing core package can be correct: an app without
a database has no Drizzle. Say which differences are real drift and which are
features the repo does not need. Summarize the other template packages the
repo lacks; never list them one by one.

Also check the template's guards in the repo, because they exist for
outages that already happened:

- Next.js 16.4.5 or later with oRPC's `CompressionPlugin` in a route
  handler is a broken API (double gzip). `grep -rnE "new CompressionPlugin\(|import .*CompressionPlugin" apps/*/src/app/api`.
- Every Drizzle `timestamp(` column has `withTimezone: true`.
- `lefthook.yml` runs the same gates as the template's. Compare the two
  files.

## 2. Data tables

The stack's data table is shadcn's data table pattern on
`@tanstack/react-table`, paged on the server by page number. Check the latest
TanStack Table version with `npm view @tanstack/react-table version` first.
A repo on an older major is drift.

A list page passes when all of these hold:

1. **One shared component.** A `DataTable` built on `@tanstack/react-table`
   and the shadcn `Table` primitives lives in the UI package
   (`packages/ui/src/data-table.tsx` or similar). Pages use it. No other
   table library (AG Grid, MUI DataGrid, Mantine/Material React Table,
   react-data-table-component).
2. **Server-side.** The table sets `manualPagination: true` (and
   `manualSorting` / `manualFiltering` when the server sorts or searches) and
   gets the row count or page count from the API. Server data never goes
   through `getPaginationRowModel()`, which pages rows already in the browser.
3. **Page number contract.** The API input is `page` (1-based) and
   `pageSize` with a server-side maximum. The output is one page of rows plus
   the total. It is not `limit`/`offset` from the client, a cursor,
   `useInfiniteQuery`, or "load more". Sort and search changes go back to
   page 1.
4. **Numbered pages in the UI.** The pager shows page numbers (shadcn
   `Pagination` with `PaginationLink`, or the same buttons), plus previous and
   next and a rows-per-page select. Previous and next alone fails.

Find candidates with
`git grep -nE "@tanstack/react-table|useReactTable|getPaginationRowModel|manualPagination|useInfiniteQuery|<Table[ >]"`
and the API's list inputs
(`git grep -nE "\b(limit|offset|cursor|page|pageSize)\b\s*:" -- 'packages/api/**/*.ts' 'packages/validators/**/*.ts'`).
A page that renders API rows in a raw `<Table>` with no paging, where the
list can grow without bound, is a finding too. Small fixed lists (settings
with three rows) are fine as plain tables; say so when you skip one.

If the template itself breaks this contract (for example a list procedure
with `limit`/`offset`), report that as template drift in its own section, so
the user can fix the template too.

## 3. Forms

Forms use TanStack Form through the template's form hook: `useAppForm` from
the UI package (`createFormHook` in `packages/ui/src/form.tsx`), fields as
`form.AppField`, validation with zod schemas from the validators package or
the component, and submit through a TanStack Query mutation. Read one of the
template's forms (`apps/nextjs/src/components/forms/`) before judging.

Findings:

- `react-hook-form`, `@hookform/resolvers`, Formik, or shadcn's old
  `<Form>`/`<FormField>` components
- `useForm` from `@tanstack/react-form` used directly in pages, skipping the
  shared `useAppForm` and its field components
- hand-rolled forms: a `<form>` with one `useState` per field and manual
  validation (`git grep -lE "<form[ >]" -- '*.tsx' '*.jsx'` lists the files;
  read each one that does not use `useAppForm`)
- a mobile app with its own form approach when the template's Expo app has
  `apps/expo/src/components/ui/form.tsx`

## 4. Loading states and skeletons

While a page waits for data, it shows a skeleton in the shape of the loaded
page, built from the UI package's `Skeleton` (shadcn,
`packages/ui/src/skeleton.tsx`). The header, filters, table columns and pager
are already in place, with grey blocks where text and numbers will go. When
the data arrives it fills those blocks, and nothing on the page moves.

Use a skeleton wherever the shape is known, which is nearly every page that
loads data: a route's `loading.tsx`, a `<Suspense fallback>`, the
`isPending` branch of a query, and the shared data table's `loading` prop,
which draws skeleton rows. A spinner is still right inside a button while
its action runs, and for a wait with nothing to draw, such as a callback page
that redirects.

### In the code

List the loading states with `git ls-files '*loading.tsx'` and
`git grep -nE "<Suspense|fallback=|isPending|isLoading|Skeleton|animate-pulse|animate-spin|Loader2|Spinner" -- '*.tsx'`.
Read each one next to the content it stands in for. Findings:

- a spinner, a "Loading" text or an empty screen where the page's shape is
  known
- `return null` while loading, so the content pops in with nothing before it
- a skeleton built from hand-made `animate-pulse` divs instead of the shared
  `Skeleton`
- a skeleton that does not match what it stands in for: a card for a table,
  other columns, no header, filters or pager when the loaded page has them,
  or blocks and rows of another height
- a list page that does not pass `loading` to the shared `DataTable`

### On screen

The code shows which loading states exist. Only a screenshot shows whether a
skeleton looks like the page. Take them for every page that loads data: each
list page from section 2, each detail page, and each page with a
`loading.tsx` or a `Suspense` fallback.

1. Start the app with the repo's own dev command and `.env`, on a free port,
   as a background task of your session. Do not start a database or a
   container for it. Stop the server when you are done.
2. Use data. An empty list shows its empty state, and a skeleton compared
   with an empty state tells you nothing. Sign in with the account your
   instructions name for audits. Without one, say which pages you could not
   see with rows.
3. Screenshot each page in three states at the same viewport (1280 by 800
   works), with any browser tool you have, such as Playwright from the repo's
   e2e app or your harness's browser:
   - **First paint.** Load the page with JavaScript off. React streams
     resolved content into a hidden element and swaps it in with a script,
     so with scripts off the screen keeps what the server sent first:
     `loading.tsx`, `Suspense` fallbacks and queries rendered as pending.
   - **Pending.** JavaScript on, with the API requests (`/api/`) held for a
     few seconds, for example with Playwright's `page.route`. This is what
     the user sees while client queries load.
   - **Loaded.** The same page once those requests finish.

   Put the three side by side in one image, so you compare like with like.
   With scripts off, a theme that a script sets (next-themes) does not
   apply, so a dark page can paint light first. Compare shapes, not colors.
   Also sum the layout shift from first render to loaded: a
   `PerformanceObserver` for `layout-shift` entries, added before the page
   loads. Save the shots under `~/.cache/stack-audit/<repo>-shots/`. Check
   the final URL too. A page that redirects (no session, missing permission)
   shows the redirect target, not itself.
4. Judge both loading shots against the loaded one:
   - Same frame: header, sidebar, title, filters and pager in the same
     places.
   - Same shape: a table skeleton has the same columns and rows of the same
     height, a card grid has cards of the same size, a form has the same
     fields. The row count can differ, because the data decides it.
   - Nothing moves: layout shift at most 0.1 (Google's "good" limit) and
     about the same page height. More than that means the skeleton has the
     wrong size.
   - A spinner in a loading shot of a page with a known shape is a finding,
     unless it sits in a button.
   - An empty first paint with a skeleton only in the pending shot means the
     page draws nothing until JavaScript runs. A `loading.tsx` or a
     server-rendered fallback shows the skeleton sooner.

If the app cannot run (no `.env`, the database does not answer), do the code
check and say in the report that there are no screenshots and why. If the
template's own pages fail this section, report it as template drift, as in
section 2.

## Report

Start with one line per area: aligned, drift, or missing.

| Area | Status | Summary |
| --- | --- | --- |
| Dependencies and tooling | drift | 3 majors behind, ESLint instead of ultracite |
| Data tables | drift | 4 of 9 list pages page in the browser |
| Forms | aligned | 12 forms, all `useAppForm` |
| Loading states | drift | 3 of 11 pages show a spinner, the users table skeleton has 4 columns for 7 |

Then each finding, most important first: the file and line, what the repo
does, what the template does instead (with the template's file), and the
size of the change to align it. For loading states, add the path of the
screenshot that shows it. Count everything you checked, not only what
failed, so "aligned" has evidence. Finish with the commits you audited.
