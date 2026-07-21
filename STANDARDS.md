# Architecture & Engineering Standards (locked)

These decisions are locked across all six repos in this portfolio
(`launchrail-feature-flags`, `pulsetrace-web-vitals`, `flowforge-workflows`,
`atlas-ui-system`, `relaydesk-support-inbox`, `stockroom-ops-console`). Do not
deviate without updating this file in every repo. Also read
`00-github-quality-standard.md` (shared brief) and this repo's `BUILD.md`.

## Stack

- Next.js, current stable, App Router. TypeScript `strict: true`.
- Node LTS, package manager **pnpm** only (no npm/yarn lockfiles).
- **Prisma** ORM against a **Supabase** Postgres project (one Supabase
  project per repo, not shared).
- **Auth.js (NextAuth)** with the Prisma adapter. No Clerk. Roles/membership
  modeled in your own tables, not a third-party dashboard.
- **TanStack Query** for all server-state (data from DB/API). **Zustand** for
  client-only state that isn't shareable via URL. No Redux, no Recoil, no
  Jotai, no bare Context for data.
- **Zod** for every server input: server actions, route handlers, forms.
- **ESLint + Prettier** (not Biome). `format:check` must pass in CI.
- **Vitest** for unit/integration tests. **Playwright** for e2e/smoke.
- Chart library: **Recharts** when a project needs charts (LaunchRail,
  PulseTrace, Stockroom, RelayDesk reporting).
- Atlas UI is the one true monorepo: **pnpm workspaces only, no Turborepo**
  (decided small enough not to need build-graph caching yet).

## Naming conventions

- Files: **kebab-case** (`flag-editor.tsx`). Exports: **PascalCase**
  components (`export function FlagEditor()`), camelCase functions/vars.
- Route segments: kebab-case, matching Next.js App Router folder names.
- Prisma models: PascalCase singular (`FlagVersion`); DB tables snake_case
  via `@@map("flag_versions")`.
- Zod schemas: `<Entity>Schema` (e.g. `CreateFlagSchema`), colocated with the
  server action/route that consumes them.
- Server actions: verbNoun (`createFlag`, `publishFlagVersion`,
  `assignConversation`).
- Env vars: `SCREAMING_SNAKE_CASE`; `NEXT_PUBLIC_` prefix only for values
  actually needed client-side (never secrets).

## Folder structure

Default for the five single-app repos — **feature-based**:

```
src/
  app/                     Next.js routes only — thin, no business logic
  features/<feature>/
    components/            client + server components for this feature
    actions.ts              server actions (mutations)
    queries.ts               server-side reads
    schemas.ts                zod schemas
    hooks.ts                   TanStack Query wrappers over actions/queries
    store.ts                    Zustand slice, only if the feature needs one
  lib/                      cross-feature: db client, auth.ts, logger, rate-limit
  components/ui/           local design-system primitives (or workspace import in Atlas UI's consumers)
e2e/                        Playwright specs
```

`atlas-ui-system` is the exception (it's a component library, not a domain
app) — **layer-based** inside `packages/ui`:

```
apps/docs, apps/playground          (Storybook / demo shell — feature-based each, they're apps)
packages/ui/src/
  components/    one folder per primitive (button/, dialog/, table/...)
  hooks/
  styles/        CSS variables / token consumption
packages/tokens/  token JSON + generated CSS vars
packages/config/  shared eslint/tsconfig/tailwind config
```

Rationale: domain apps (flags, workflows, inventory, support, perf) have
multiple growing entities and benefit from feature isolation. A component
library has one axis of growth (more components), so layering by
component/hook/style is simpler and matches how consumers import it.

## State management

- **Server state** (anything from Postgres/API): TanStack Query, colocated
  in `features/<feature>/hooks.ts`, wrapping server actions or route
  handlers. Query keys namespaced `[feature, entity, params]`.
- **Client-only state** (canvas node selection, tri-pane open/closed,
  wizard step, unsaved-changes flag): Zustand, one store per feature in
  `features/<feature>/store.ts`. Never put server data in a Zustand store.
- **Shareable/filterable state** (search text, table filters, pagination,
  selected environment): URL search params via `useSearchParams` /
  `nuqs`-style parsing, not client state — so filters survive refresh/share.
- Context is reserved for theme, locale, and a11y announcements only — never
  for data that TanStack Query or Zustand should own.

## Auth & multi-tenancy

- Auth.js (NextAuth) + Prisma adapter, Supabase Postgres as the session/user
  store.
- Every domain table carries a `workspaceId` (or `projectId` where the brief
  says "Project" instead of "Workspace"). Every query and server action
  scopes by it — never trust a client-hidden UI control for authorization.
- A shared `requireRole(workspaceId, [...roles])` helper in `lib/auth.ts`
  gates every mutation server-side. Roles are project-specific (see each
  repo's `BUILD.md`) but the helper shape is identical everywhere.
- API keys (LaunchRail, PulseTrace ingest keys): hash at rest, show the
  secret once on creation.

## Data & money

- Prisma schema + `prisma migrate dev` / `deploy`, seed via `prisma/seed.ts`
  run through the `seed` pnpm script.
- Money and any currency values: **integer minor units** (cents), never
  floating point. Document this in the repo's README.
- Any mutation touching permissions, settings, prices, or inventory writes
  an `AuditEvent` row (actor, before/after, timestamp) and a structured log
  line.

## Testing

- Vitest: unit tests for domain logic and Zod validation, colocated as
  `*.test.ts` next to the source file.
- Vitest integration tests for authorization and important mutations, named
  `*.integration.test.ts` inside the feature folder.
- Playwright specs in `e2e/`: sign-in/demo mode, one core workflow, one
  regression-prone interaction, per the shared quality standard.

## CI (GitHub Actions, identical shape per repo)

`.github/workflows/ci.yml` runs on every PR: install (pnpm, frozen
lockfile) → lint → typecheck → unit/integration tests → build → Playwright
smoke. Required `package.json` scripts in every repo: `lint`, `typecheck`,
`test`, `test:e2e`, `build`, `format:check`, `seed`.

## Repo hygiene

- MIT license. `.env.example` committed, real `.env` gitignored, never
  commit secrets or production data.
- Conventional commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`,
  `refactor:`).
- README follows `00-github-quality-standard.md`: value prop, screenshot/GIF,
  demo link, features, architecture diagram, setup, env vars, demo
  credentials, test commands, a11y/perf decisions, trade-offs, roadmap, and
  a first-person "Why this exists" section.
