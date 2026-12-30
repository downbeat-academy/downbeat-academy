# cadence-links

## 1.2.5

### Patch Changes

- 6c12d3a: Update dependencies, clearing critical advisories in Next.js, Vite and Storybook, and
  remove packages nothing used. `better-auth` is held on 1.6 until the 1.7 OAuth migration.
- Updated dependencies [6c12d3a]
  - auth-permissions@1.1.2
  - cadence-core@5.1.1
  - cadence-icons@1.9.1

## 1.2.4

### Patch Changes

- 2599c24: Update dependencies.
- Updated dependencies [f952851]
- Updated dependencies [2599c24]
- Updated dependencies [3ee9142]
- Updated dependencies [c36a74a]
  - cadence-core@5.1.0
  - cadence-icons@1.9.0

## 1.2.3

### Patch Changes

- Updated dependencies [ba91571]
- Updated dependencies [b678cb1]
- Updated dependencies [3aab1c6]
- Updated dependencies [2961de4]
- Updated dependencies [51280f3]
  - cadence-core@5.0.0

## 1.2.2

### Patch Changes

- Updated dependencies [50af95d]
- Updated dependencies [213053c]
- Updated dependencies [17303d1]
- Updated dependencies [dc2e8fc]
- Updated dependencies [1eabdb6]
- Updated dependencies [1c94d3d]
- Updated dependencies [908a01d]
- Updated dependencies [6690786]
- Updated dependencies [84b5bf8]
- Updated dependencies [dc2e8fc]
- Updated dependencies [dc2e8fc]
- Updated dependencies [dc2e8fc]
- Updated dependencies [b46f883]
- Updated dependencies [85d321b]
- Updated dependencies [cb7e26c]
- Updated dependencies [dc2e8fc]
- Updated dependencies [dc2e8fc]
- Updated dependencies [a918b1d]
- Updated dependencies [1a08d62]
- Updated dependencies [2afdc0e]
  - cadence-core@4.0.0

## 1.2.1

### Patch Changes

- 927c0b8: Repair the repo-wide verification loop so `lint`, `typecheck`, and `test` are trustworthy gates.

  **`pnpm test` now terminates.** `www`, `cadence-core`, `cadence-core-web-components`, and `cadence-icons` defined `test` as bare `vitest` (watch mode), so the root task hung forever and no exit code was ever observed. All four now run `vitest run`, with `test:watch` kept for interactive use.

  **Typechecking exists.** Every workspace gained a `typecheck` script and a matching `typecheck` task in `turbo.json`. Previously type errors only surfaced during `next build`.

  **CI covers the whole monorepo.** New `ci-monorepo.yml` runs lint + typecheck + test across all workspaces. `ci-www.yml` is removed: its lint/unit jobs are superseded, and its E2E job duplicated `ci-www-e2e.yml`, so PRs touching `apps/www` ran Cypress twice.

  Fixes surfaced by turning the gates on:
  - `cms-sanity` — migrated the legacy `.eslintrc` to flat config (ESLint 9 could not read it, so `eslint .` exited 2). Corrected four `dashboardTool` widget `layout` props from `'medium'`/`'large'` to `{ width: … }`, matching `@sanity/dashboard` v5's `LayoutConfig`.
  - `cadence-core` — the sidebar border assertion tested something jsdom cannot evaluate: jsdom does not resolve `var()`, so `border: 1px solid var(--cds-color-border-faint)` computes as `borderStyle: 'none'`. Now asserted against the declared CSS rule.
  - `auth-permissions` — negative permission assertions ("a student cannot manage users") were type errors, because `ac.newRole()` narrows `authorize()` to the resources a role declares. Added a `denies()` helper that keeps the runtime check.
  - `apps/auth` — added the missing `cypress` dependency and scripts; five E2E specs had been unrunnable.
  - Removed a malformed `packages/cadence-core/.prettierrc` (`"printWidth": "80"` as a string, `tabWidht` misspelled) and a dead `.eslintrc` referencing six uninstalled plugins.
  - Aligned pnpm on 9 across `packageManager` and both workflows (was 8 / 9 / 8).
  - Added `.env*` to `.gitignore`; removed the stale `scripts/test-vercel-build.sh`.

  Also fixed: `button.test.tsx` imported `'../Button'` where the file is `button.tsx`.
  macOS is case-insensitive so it resolved locally; Linux CI is not, and this suite had
  never run there before. The new workflow caught it on its first run.

  Known gaps deliberately left, documented in code where they live: 14 `radio-card` tests are quarantined pending an accessibility fix to `RadioCardItem`; `cadence-core` has no lint setup; `pnpm format:check` is not yet gated in CI.

- Updated dependencies [927c0b8]
  - cadence-core@3.3.1
  - cadence-icons@1.8.1
  - auth-permissions@1.1.1

## 1.2.0

### Minor Changes

- d927b23: Add OAuth 2.1 provider to auth service and integrate cadence-links via OAuth flow.

  The auth service now acts as an OAuth 2.1 provider, enabling cross-domain authentication for apps that don't share the `.downbeatacademy.com` cookie domain. Cadence-links uses the generic OAuth plugin to authenticate via the auth service, with auto-consent for trusted first-party clients.

- c539ead: Replace local authentication layer with centralized auth service integration. Auth operations (sign-in, sign-up, password reset) are now handled by the auth service at auth.downbeatacademy.com. The cadence-links app now only validates sessions against the shared auth database.

### Patch Changes

- 6a1710d: Create shared auth-permissions package with expanded RBAC roles and permissions. Replaces duplicated permissions.ts files across all apps with a single shared source of truth. Integrates Better Auth's defaultStatements for proper admin endpoint RBAC gating. Defines four differentiated roles: student, educator, admin, and superAdmin.
- 2ea6f1c: Update tier 1 and tier dependencies
- Updated dependencies [52bdad7]
- Updated dependencies [4d3d348]
- Updated dependencies [f7a0524]
- Updated dependencies [6a1710d]
- Updated dependencies [2ea6f1c]
  - cadence-core@3.2.1
  - cadence-icons@1.7.1
  - auth-permissions@1.1.0
  - cadence-tokens@2.3.1

## 1.1.0

### Minor Changes

- ad032e7: Created a Select and Data Table component, replaced in cadence-links and www.

### Patch Changes

- Updated dependencies [64f45b6]
- Updated dependencies [8b7e7d2]
- Updated dependencies [4ef0ac1]
- Updated dependencies [fe5605e]
- Updated dependencies [0c24c43]
- Updated dependencies [d35466e]
- Updated dependencies [ec4b702]
- Updated dependencies [3101235]
- Updated dependencies [09ae87b]
- Updated dependencies [b276e41]
- Updated dependencies [ad032e7]
  - cadence-core@3.0.0
  - cadence-icons@1.6.1
