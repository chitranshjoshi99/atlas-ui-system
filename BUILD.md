# BUILD.md — Atlas UI (Accessible Design System & Playground)

Executable build instructions. Read [`STANDARDS.md`](./STANDARDS.md) first —
note this repo is the **one exception** to feature-based folders (layer-based
inside `packages/ui`) and does **not** use Turborepo (pnpm workspaces only).
Source brief: `04-design-system.md`.

## 0. Scaffold (pnpm workspaces, no Turborepo)

```bash
mkdir -p apps/docs apps/playground packages/ui packages/tokens packages/config
```

Root `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

- `apps/docs`: Storybook (or Next.js + MDX docs) consuming `packages/ui`.
- `apps/playground`: a small admin product shell (dashboard layout, a
  settings page, a table view) composing `packages/ui` components — proves
  the system works in a real layout, not just isolated stories.
- `packages/ui`: the component library.
- `packages/tokens`: token JSON → generated CSS variables (color, type,
  spacing, radii, elevation), light/dark/high-contrast.
- `packages/config`: shared `tsconfig.json`, ESLint config, Prettier config,
  consumed by every other package via `extends`.

Root scripts run via `pnpm -r` (e.g. `pnpm -r run build`) since there's no
Turborepo task graph — keep each package's build fast and independent.

## 1. Required components (`packages/ui`)

Button, Link, Input, Textarea, Select/Combobox, Checkbox, Switch, Radio
group, Form field, Alert, Toast, Dialog, Dropdown menu, Tabs, Tooltip,
Table, Pagination, Empty state, Skeleton, and a data-dense dashboard layout
primitive.

Use Radix UI primitives underneath for anything with non-trivial focus
management (Dialog, Dropdown menu, Select, Tabs, Tooltip, Toast) — do not
hand-roll focus trapping without dedicated tests. Style with CSS
variables/tokens from `packages/tokens`, not a CSS framework dependency, so
the library is consumable without Tailwind/etc.

## 2. Accessibility bar (non-negotiable)

- Every interactive component: full keyboard operation + screen-reader
  labeling.
- Dialogs restore focus to the trigger on close.
- Async actions (toast, form submit) get an `aria-live` announcement.
- Automated a11y checks (axe) in CI on every story/example.
- Visual regression tests for key variants (Chromatic or Playwright
  screenshot comparison — pick one, document the choice).

## 3. Docs site (`apps/docs`)

Storybook (or equivalent): usage example, all states, anatomy diagram, prop
table, accessibility notes — per component.

## 4. ADRs (differentiator — write these as real docs, not an afterthought)

Add `docs/adr/` with three short ADRs:

1. Controlled vs uncontrolled component APIs — which you chose and why.
2. Token naming strategy (e.g. `color.bg.surface.raised` vs flat names).
3. Where you use composition (slots/children) instead of prop explosion,
   and why.

## 5. Tests (Definition of done)

- Automated a11y checks (axe) wired into CI for every component story.
- Visual regression tests for key variants.
- `apps/playground` navigable end-to-end without a mouse (Playwright
  keyboard-only test + a screen recording for the README).

## 6. Definition of done

Docs site deployed, playground demonstrates real composition, README shows
package architecture + consumer install example (`pnpm add @atlas-ui/react`
style, even if not actually published to a registry — document the intended
public API).
