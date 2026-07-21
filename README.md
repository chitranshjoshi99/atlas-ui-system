# Atlas UI

> A compact, opinionated, accessibility-first design system — tokens,
> theming, and keyboard-complete primitives, proven in a real admin shell.

**Status:** scaffolding stage — see [`BUILD.md`](./BUILD.md) and
[`STANDARDS.md`](./STANDARDS.md).

## Why this exists

_(Fill in once built.)_

## Architecture

pnpm workspaces (no Turborepo): `apps/docs`, `apps/playground`,
`packages/ui`, `packages/tokens`, `packages/config`. See `BUILD.md` for the
package-by-package breakdown and the three ADRs in `docs/adr/`.

## Local setup

```bash
pnpm install
pnpm -r run build
pnpm --filter docs dev
```

## Scripts

`lint` · `typecheck` · `test` · `test:e2e` · `build` · `format:check`
(no `seed` — no database in this repo)
