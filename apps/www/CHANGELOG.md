# www

## 4.10.2

### Patch Changes

- 3e72135: Update dependencies.

## 4.10.1

### Patch Changes

- 3c09ba3: Update dependencies.
- 9d47e9d: Remove the unused `postgres` driver. The app connects through `pg`.
- Updated dependencies [0da40c9]
- Updated dependencies [74e78b6]
- Updated dependencies [efb9f59]
- Updated dependencies [f6bc813]
  - cadence-core@5.1.2

## 4.10.0

### Minor Changes

- ffc5989: Add "Delete user" to the www admin dashboard (DBA-416). superAdmins can permanently delete an account from `/admin/users` after typing the user's email to confirm; plain admins do not see the action, and the server action refuses them and self-deletion. Deleting also removes the user's PostHog person and events (needs `POSTHOG_PERSONAL_API_KEY` with `person:write`), and records an `account_deleted` event on the acting superAdmin as an audit trail. `analytics` gains the `account_deleted` event and `AccountDeletionMethod` type.
- 72279d3: Add analytics-cookie consent (DBA-287). PostHog now starts cookieless (`cookieless_mode: 'on_reject'`, opted out by default): visitors who have not answered, or who decline, are counted with a server-side hash and nothing is stored on their device. Accepting the new banner switches to cookies and a persistent id, and `identify()` only runs for signed-in users who have accepted. The choice is a first-party `dba_analytics_consent` cookie, and the footer gains a "Cookie settings" button that reopens the banner. Cookieless server hash mode must be enabled in the PostHog project settings, or events from visitors who have not accepted are dropped.
- 0ff1db2: Replace Sentry with PostHog error tracking (DBA-289). Browser exceptions are captured by posthog-js (`capture_exceptions: true`) and `global-error.jsx`; server errors are captured by `onRequestError` through a new `posthog-node` client, attributed to the visitor via their PostHog cookie. `@sentry/nextjs`, its config files, and `withSentryConfig` are removed.

### Patch Changes

- 6c12d3a: Update dependencies, clearing critical advisories in Next.js, Vite and Storybook, and
  remove packages nothing used. `better-auth` is held on 1.6 until the 1.7 OAuth migration.
- 41d35fe: Upgrade Cypress to 15.21.2. Chrome 158 and later made `cypress run` stop with `* is not a valid URL` when it opened a second spec, which failed the smoke tests on every PR and hid most of the full E2E run on `main`.
- 7b42cac: Give the full E2E run on `main` the PostHog settings its analytics spec needs, and stop the run hanging for hours after a spec fails.
- 1aa788a: Fix newsletter and file-download sign-ups, which failed on every attempt because `RESEND_DEFAULT_AUDIENCE_ID` was never configured in production. Resend has replaced Audiences with Segments, so contacts are now added to the segment in `RESEND_SEGMENT_ID`, and deleting a contact needs only the email.

  The Resend actions also now check the `error` Resend returns rather than relying on it throwing. Before, a failed API call showed a success toast and still fired the analytics event. The underlying error is now logged before the generic message is thrown.

- Updated dependencies [ffc5989]
- Updated dependencies [6c12d3a]
  - analytics@0.4.0
  - auth-permissions@1.1.2
  - cadence-core@5.1.1
  - cadence-icons@1.9.1

## 4.9.2

### Patch Changes

- 2599c24: Update dependencies.
- b630560: Fix `notation_rendered` firing many times per page view.

  The de-duplication guard lived in a `useRef` inside `OpenSheetMusicDisplay` and was keyed
  on the MusicXML `file`. Both halves of that were wrong for an event whose payload is
  `{ slug }`:

  - the component mounts once per notation excerpt, so a page with six excerpts fired six
    events all carrying the same slug
  - transposing swaps the file being rendered, so every key change reset the guard and fired
    again

  Neither is visible in the data, because `slug` is the only property the event carries. In
  production this produced 19–31 events in a single session on one article — a chart that
  looks plausible and overcounts by roughly 10–20×.

  The guard now lives at module scope in `notation-analytics.ts` and is keyed on the slug, so
  one page view produces one event however many excerpts it holds and however often the
  reader transposes. Navigating away and back still counts as a new view, matching
  `TrackContentView`. A null or empty slug is never captured.

- b3564a8: Add `password_reset_completed` and `oauth_authorization_granted` to the auth funnel.

  Both were planned in the original epic and never shipped. `password_reset_completed` pairs
  with `password_reset_requested` to give the completion rate of the reset flow — the
  requested event alone cannot distinguish "reset the password" from "never opened the
  email". It uses better-auth's `onPasswordReset`, which runs only after the password has
  actually changed, and covers the token-based reset route only; changing a password while
  signed in is a different action and is not reported as a reset.

  `oauth_authorization_granted` carries `client_id`, and is the only signal of _which_
  consumer app people authorise — `sign_in_completed` says someone signed in, not what they
  signed in to.

  It hangs off an `after` hook on `/oauth2/token` rather than a database hook, because
  `databaseHooks` only reach better-auth's base models and the OAuth token row belongs to the
  provider plugin. It reads `sub` and `aud` from the issued `id_token`, both OIDC-spec claims,
  which keeps it tied to the protocol rather than to plugin internals — the authorize endpoint
  signals success by throwing a redirect, and anchoring on that would break silently on a
  minor version bump. Refresh grants are excluded, or the event would measure session length
  instead of authorisation, and an exchange that resolves to no grant logs a warning rather
  than going quiet.

  Note for anyone instrumenting the consent step later: there isn't one. `consentPage:
'/consent'` points at a route that does not exist and is never reached, because all three
  consumer apps are registered with `skipConsent`.

- 572e53e: Document that `apps/auth` needs `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` at Infisical `/auth`,
  and that the service must be redeployed after adding it.

  The token was missing for the first two weeks after the authentication funnel shipped, so
  every auth event was dropped in silence — `getClient()` returns `null` without it, nothing
  logs, and `pnpm verify` stays green. The Infisical table in `docs/architecture/infrastructure.md`
  did not list the variable, `apps/auth/AGENTS.md` never mentioned it, and the live-QA
  checklist said only "the same token is set for the `auth` service" without saying where.
  All three now say it, and the QA checklist adds the redeploy step, since `getClient()`
  caches its gate decision in a module-level singleton and a synced variable alone does not
  restart the process.

- Updated dependencies [f952851]
- Updated dependencies [2599c24]
- Updated dependencies [3ee9142]
- Updated dependencies [b3564a8]
- Updated dependencies [c36a74a]
  - cadence-core@5.1.0
  - cadence-icons@1.9.0
  - analytics@0.3.0

## 4.9.1

### Patch Changes

- Updated dependencies [ba91571]
- Updated dependencies [b678cb1]
- Updated dependencies [3aab1c6]
- Updated dependencies [2961de4]
- Updated dependencies [51280f3]
  - cadence-core@5.0.0

## 4.9.0

### Minor Changes

- 8916afc: Instrument educational content and enrich person identification.

  Nothing about content engagement was tracked, on a site whose whole purpose is
  educational content. Adds `article_viewed`, `handbook_page_viewed`,
  `lexicon_term_viewed`, `category_browsed`, and `contributor_viewed` via a shared
  `TrackContentView` component, mounted from the server component that already fetched
  the slug and title — so the analytics cannot disagree with what was rendered.

  Adds `article_read`, which fires when the reader reaches the end of an article. Paired
  with `article_viewed` it gives a completion rate, which is the question actually worth
  asking of a lesson.

  Adds `notation_rendered` on the first successful OSMD render, so it is possible to tell
  whether the music-notation feature is used and whether it renders successfully.

  `PostHogIdentify` now sets `email`, `role`, and `is_admin` alongside `name`. Without
  `is_admin` there was no way to exclude staff traffic from product metrics.

### Patch Changes

- f01436e: Add a shared analytics event taxonomy and remove the events that never fired.

  `packages/analytics` is a new source-only package holding every event name and its
  property types. It has no runtime and no PostHog SDK dependency, because `www` uses
  `posthog-js` and `auth` uses `posthog-node` — each app supplies its own thin typed
  `capture` wrapper on top of it.

  In `www`, the four live call sites now go through `src/lib/posthog/capture.ts`, so only
  names in the taxonomy compile.

  Removes four captures that sat on the dead email-auth path and had never fired:
  `user_signed_up`, `user_signed_in`, `user_signed_out`, and `password_reset_requested`.
  Real sign-in happens through the OAuth provider in `apps/auth`, which is where these are
  re-instrumented. `src/lib/posthog-server.ts` and the `posthog-node` dependency go with
  them, since nothing in `www` captures server-side any more.

- 8b5a17e: Fix three defects in the PostHog setup that was generated by the PostHog wizard.
  - Exclude `/ingest` from the `proxy.ts` matcher. The proxy runs `auth.api.getSession()` — a
    database round trip — on every path it matches, so every analytics event and every proxied
    PostHog asset was triggering one, including for anonymous visitors.
  - Gate initialisation on the production hosts via `shouldInitPostHog`, mirroring Fathom's
    `includedDomains`. Local development and preview deploys were writing into the same PostHog
    project as production, making the data impossible to trust. `NEXT_PUBLIC_POSTHOG_DEBUG=true`
    is the documented escape hatch for verifying instrumentation locally.
  - Turn off PostHog's `capture_exceptions`. Sentry is the system of record for errors; both were
    capturing every exception.

  Also renames `getPostHogClient` to `createPostHogClient`, which is what it has always done — it
  constructs a new client per call rather than returning a cached one.

- 63230ae: Add the two verification layers that unit tests cannot provide.

  `cypress/e2e/analytics/posthog-events.cy.ts` stubs `/ingest` and asserts events genuinely
  leave the browser. It is the only check that exercises the `/ingest` rewrite, the
  `proxy.ts` matcher, and the init gate — all of which fail silently. It joins the blocking
  PR smoke set, which required giving the CI build a fake PostHog token and
  `NEXT_PUBLIC_POSTHOG_DEBUG=true` so the app emits anything at all on localhost.

  `docs/testing/analytics-qa.md` is the manual checklist for a deployed environment: missing
  Infisical secrets, ad blockers, cross-app identity stitching, and what
  `defaults: '2026-01-30'` actually enables — none of which any local test can determine.

- dc2e8fc: `Radio` and `RadioGroup` are now native `<input type="radio">` elements instead of
  `@radix-ui/react-radio-group`. This is the clearest case in the Radix removal for the
  platform being better than the library: radios that share a `name` get arrow-key
  navigation, single selection, wrapping, roving tabindex and form participation **from the
  browser**, with no JavaScript. `@radix-ui/react-roving-focus` was reimplementing all of it.

  **Breaking.**

  | Before (Radix)                                                                      | After (native)                                                                |
  | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
  | `<RadioGroup onValueChange={(v) => …}>`                                             | `<RadioGroup onChange={(v) => …}>` — same `(value: string) => void` signature |
  | `<RadioGroup loop>`                                                                 | removed; native radios always wrap                                            |
  | `RadioGroupProps extends ComponentPropsWithoutRef<typeof RadioGroupPrimitive.Root>` | `extends Omit<ComponentPropsWithoutRef<'div'>, 'onChange' \| 'defaultValue'>` |
  | `RadioProps extends ComponentPropsWithoutRef<typeof RadioGroupPrimitive.Item>`      | `extends Omit<ComponentPropsWithoutRef<'input'>, 'type'>`                     |
  | `Radio` ref is `HTMLButtonElement`                                                  | ref is `HTMLInputElement`                                                     |
  | `RadioCardGroupProps.loop`                                                          | removed for the same reason                                                   |

  `onValueChange` is renamed rather than removed. A radio group is the one abstraction the
  platform genuinely lacks — HTML has no group element and no group change event — so a
  group-level callback stays, but it no longer carries a Radix-shaped name. `Radio` still
  accepts its own DOM `onChange`, which fires alongside the group callback.

  `RadioGroup` now generates a shared `name` with `useId()` when none is given. This is not
  cosmetic: the shared `name` is the only thing that makes the browser treat the inputs as
  one group, and therefore the only reason keyboard navigation works at all. Two groups on
  one page stay independent without any wiring.

  `value` is now typed `string` rather than Radix's looser type, and `RadioGroupOrientation`
  is newly exported. `orientation` sets both `aria-orientation` and the `data-orientation`
  styling hook the stylesheet already used.

  Styling moved off `[data-state]` and `[data-disabled]` onto `:checked` and `:disabled`,
  with `appearance: none` on the input. Because a radio is a void element and cannot contain
  its own dot, the indicator is now an `aria-hidden` sibling revealed by CSS — which keeps
  uncontrolled groups working, since React never learns which radio the browser selected.
  The dot's existing 8×6 dimensions are reproduced exactly, so there is no visual change.

  Consumers updated: `radio-card` internally (its own public `onValueChange` is unchanged),
  and `www`'s admin role-change dialog, which is a one-word rename.

  Testing: the previous 15 tests asserted the Radix surface — `aria-checked`,
  `data-disabled`, and a `value` _attribute_ on a `<button role="radio">`. Replaced with 37
  tests on the native contract, including a full keyboard block covering arrow keys in both
  axes, wrapping at both ends, single-tab-stop entry at the selected radio, and Space
  selection — none of which the component implements. Adds 7 axe tests; `Radio` had none.

  `@radix-ui/react-radio-group` is dropped from `dependencies` and the Rollup `external`
  array, and leaves `pnpm-lock.yaml` entirely.

  The `RadioCardItem` accessibility defect is **not** fixed here — that is task A.4, which
  this unblocks. It now carries a comment pointing at its 14 quarantined tests so its
  passing suite is not mistaken for correctness.

- b46f883: Two Radix dependency-hygiene fixes, found while auditing the Radix removal epic.

  `@radix-ui/react-collapsible` and `@radix-ui/react-slot` were missing from the Rollup
  `external` array, so both were bundled into `dist/index.esm.js` while the other ten Radix
  packages stayed external. Consumers were shipping a second copy of code they already had
  installed. Marking them external drops the ESM bundle from 317,829 to 285,457 bytes.

  `www` declared six `@radix-ui/*` dependencies it never imported — it consumes Radix only
  indirectly through `cadence-core`. Removed.

  No API or behavior change in either package.

- 5f93123: Removes `@neondatabase/serverless` from `apps/www`. Neon is no longer used — the database
  moved to Railway — and the package had **zero imports** anywhere in the repo. `www` reaches
  Postgres through `pg` + `drizzle-orm`, which are unchanged.

  Same class of dead weight as the six unused `@radix-ui/*` dependencies removed in Radix
  task 0.1: declared, installed, never imported.

  `@neondatabase/serverless` still appears in `pnpm-lock.yaml` as part of `drizzle-orm`'s
  optional-peer resolution identity (`drizzle-orm@0.45.2(@neondatabase/serverless@1.1.0)…`).
  That is a pnpm bookkeeping artifact, not an installed direct dependency; it clears on the
  next `drizzle-orm` or `better-auth` bump. The package's own lockfile entry and the
  `apps/www` importer entry are both gone.

- Updated dependencies [f01436e]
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
- Updated dependencies [6175ce0]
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
  - analytics@0.2.0
  - cadence-core@4.0.0

## 4.8.1

### Patch Changes

- b4e0250: Fix the two Sentry issues raised by the admin dashboard work: connection churn on `/admin` and a subscriber cache shape hazard.

  `DOWNBEATACADEMY-4E` was filed as an N+1 query, but there is no per-row loop — `/admin` issues nine distinct queries and the repeated span is the connection acquire, one per query. The cost came from those acquires missing a warm pool: in production `/admin` averaged 30ms per `pg-pool.connect` while `GET /api/auth/[...all]` on the same pool averaged 0.23ms.
  - `lib/db/drizzle.ts` passed a connection string straight to `drizzle()`, which builds a `pg.Pool` with zero options and so inherited pg's 30s idle timeout. Connections were dropped between page views and the next render paid a fresh TCP+TLS+auth handshake per query. The pools are now built explicitly with a 60s idle timeout, a 10s connection timeout, and `keepAlive`.
  - There was also no `globalThis` guard, so dev HMR leaked a new pool on every edit and connections were never warm locally — the reason development connects averaged 180–260ms against the remote database versus 30ms in production. Guarded following the pattern already used in `cadence-links`.
  - better-auth shares `authDb`, so session lookups get the warm pool too — a win on every authenticated route, not just `/admin`.
  - The four scalar counts (`countUsers`, `countUsersSince` ×2, `activeSessionCount`) collapse into a single `dashboardStats()` round trip. Because the page fans them out through `Promise.all`, four separate queries meant four _concurrent_ acquires against an empty pool, which is what forced new physical connections. `/admin` drops from ~9 queries to ~6.
  - `requireAdmin` / `requireAuth` are wrapped in React `cache()`. `/admin/users` guards in both the admin layout and the page itself, and each call was a full better-auth session lookup.

  `DOWNBEATACADEMY-4F` (`subscribers.filter is not a function`) was already fixed, but the change that fixed it altered `listSubscribers` from returning `Subscriber[]` to `{ subscribers, error }` without changing its `unstable_cache` key. Two versions reading the same persistent cache therefore collide in both directions: old code on a new-shape entry throws exactly the reported error, and new code on an old-shape entry destructures an array into `undefined` and throws instead.
  - The cache key is now versioned, which is what makes a rollback safe.
  - A shared `readCache()` narrows the entry with `Array.isArray` before use, so an unexpected shape degrades into the existing error banner rather than throwing. `countSubscribers` goes through it too — it runs on the overview page, so an unguarded throw there took down the whole dashboard and not just `/admin/subscribers`.
  - `usersOverTime` gets the same versioned-key treatment. `MetricPoint` is JSON-native so a stale entry is harmless today, but the hazard is identical if its shape ever changes.

  Sentry SDK configuration, which is why both issues were raised from localhost in the first place:
  - `sentry.edge.config.ts` existed but nothing imported it, so edge-runtime errors went unreported. `instrumentation.ts` now uses the canonical `register()` runtime split and the server init moves to `sentry.server.config.ts`.
  - Neither server config set `environment` — only `instrumentation-client.ts` did. Both set it now.
  - `tracesSampleRate` drops to 0.1 outside production. Sampling every local request burns quota and distorts triage: a dev machine reaches the database over the internet, so its spans run roughly an order of magnitude slower than production and trip detectors production would not.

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

## 4.8.0

### Minor Changes

- dc70942: Add admin dashboard at `/admin`, gated to `admin` and `superAdmin` roles.
  - Overview page with user KPIs, users-over-time chart, auth provider breakdown, and recent-activity lists
  - Users page with server-side paginated/filterable table and moderation actions (ban, unban, change role, revoke all sessions) backed by better-auth's admin plugin
  - Subscribers page listing the Resend audience with a remove action
  - Guards against self-modification and demoting the last super admin
  - Adds `recharts` for chart visualization
  - Admin button in the main header nav (banner + mobile menu), shown only to `admin` and `superAdmin` roles
  - Admin layout uses the shared `AppFrame` + `HeaderNavigation` shell, with a sticky in-page sidebar for section navigation
  - Admin sidebar migrated to the new `Sidebar` primitive from `cadence-core` (uses `SidebarLink asChild` + Next `Link`, `usePathname`-driven active state, and a `SidebarToggle` for collapsing the rail)
  - Rename the header nav's on-dark-banner button CSS class from `.sign-out-button` to `.banner-ghost-button` in `header-navigation.module.css` so the name reflects intent (now shared by Sign Out + Admin buttons)
  - Switch admin server actions from `revalidateTag(tag)` to `updateTag(tag)` — Next.js 16 requires a second `profile` argument on `revalidateTag`, and `updateTag` is the read-your-own-writes-safe replacement for Server Actions
  - Extract admin action result types to a shared `apps/www/src/actions/admin/types.ts` (types declared inline in `'use server'` files were being lost during the Next.js 16 build type-check), and flatten the shape to `{ ok: boolean; error?: string }` so consumers don't rely on discriminated-union narrowing
  - Minor admin UI fixes surfaced by the same type-check pass: swap invalid toast `variant: 'info'` → `'default'` in the two "copy to clipboard" toasts; use `type="text"` (not the invalid `"search"`) on the users filter search input

### Patch Changes

- d4bdae8: Prevent dynamic page `generateMetadata` from throwing on missing content.

  The articles, handbook, lexicon, categories, and contributors routes re-threw errors from their `catch` blocks and accessed Sanity fields without null checks, so a slug resolving to `null` (unpublished, deleted, draft-only, or stale ISR paths) surfaced as a thrown error in Sentry. These routes now null-check the fetched document (and nested metadata) and return empty metadata instead of throwing, mirroring the existing `[slug]` route. Also hardened the shared helpers: `getOgTitle` no longer emits `"undefined ♪ Downbeat Academy"` for missing titles, and `limitDescription` now correctly returns a truncated value.

- c284a74: Phase 3 tokenization: z-index, content widths, breakpoints, icon sizes, and SCSS mixins.

  New tokens added to cadence-tokens:
  - `--cds-z-index-{base,raised,dropdown,overlay,sticky}` — semantic z-index scale
  - `--cds-content-width-{sidebar,dialog,form}` — common layout widths
  - `--cds-breakpoint-{sm,md,lg,xl}` — responsive breakpoints (SCSS use only)
  - `--cds-size-icon-{small,medium,large}` — icon sizing scale

  New `mixins.scss` exported from cadence-tokens providing SCSS breakpoint helpers (`bp-sm-up`, `bp-md-down`, etc.).

  cadence-core components updated to use `--cds-z-index-overlay` and `--cds-z-index-dropdown` tokens in dialog, drawer, dropdown-menu, hover-card, and toast. Restored accidentally removed `max-width: 450px` on dialog content.

  www app updated to replace hardcoded `600px` form widths, `400px` dialog widths, `300px` sidebar widths, and `1px` border declarations with their corresponding design tokens.

- 3921b5e: Add a Vitest unit/integration test layer for `apps/www` covering pure utilities,
  Zod form schemas, the reading-length calculator, the music-notation transformers,
  and the server actions (auth, email, profile). Fix bugs surfaced by the new tests:
  - `limitDescription()` now returns its result and compares string length (it
    previously returned `undefined` for every input).
  - `transformAccidental()` handles the `"sharp"` accidental (was a `"share"`
    typo) and returns `null` for unsupported input instead of `undefined`.
  - `linkResolver()` drops a duplicate, unreachable `category` case.
  - The update-password schema maps its "passwords do not match" error to the
    real `confirmNewPassword` field.

- Updated dependencies [279b512]
- Updated dependencies [fa814d3]
- Updated dependencies [d054a3d]
- Updated dependencies [9a1d49a]
- Updated dependencies [c284a74]
- Updated dependencies [f9cbbd0]
  - cadence-core@3.3.0
  - cadence-icons@1.8.0
  - cadence-tokens@2.4.0

## 4.7.2

### Patch Changes

- d927b23: Add OAuth 2.1 provider to auth service and integrate cadence-links via OAuth flow.

  The auth service now acts as an OAuth 2.1 provider, enabling cross-domain authentication for apps that don't share the `.downbeatacademy.com` cookie domain. Cadence-links uses the generic OAuth plugin to authenticate via the auth service, with auto-consent for trusted first-party clients.

- 20e1641: Finalize auth service extraction: fix cross-origin sign-in flow (return redirect URL instead of server-side redirect), enable cross-subdomain cookies for local dev, trust localhost in redirect URI validation, fix nav auth button flash by rendering banner immediately without waiting for Sanity data, consolidate auth UI logic between header-navigation and nav-content, update file-download sign-in link to use auth service, add 'use client' to Button wrapper, and remove update-password page from www (handled by auth service).
- 02878ae: Fix navigation not showing authenticated state by fetching session server-side instead of relying on cross-origin client-side fetch
- d775ea6: Resolve all 42 React Compiler lint warnings introduced by eslint-config-next 16.2.
  - `react-hooks/error-boundaries`: remove try/catch wrappers around JSX in server page route functions; data fetching errors now propagate naturally via Next.js error handling
  - `react-hooks/set-state-in-effect`: replace setState-in-effect patterns with `useMemo`, during-render state resets, and `useSyncExternalStore` for browser API subscriptions (window resize, mount detection)
  - `react-hooks/immutability`: replace `window.location.href` assignment with `window.location.assign()` in header navigation
  - `react-hooks/incompatible-library`: replace react-hook-form `watch()` with `useWatch()` and derive computed values in render instead of via effect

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

## 4.7.1

### Patch Changes

- 29b5ea4: Migrate Link, Blockquote, SectionContainer, SectionTitle, SkeletonLoader, and AudioPlayer from www to cadence-core
  - **cadence-core**: Six new design system components with Storybook stories and vitest unit tests:
    - **Link**: Polymorphic component with `as` prop for framework-agnostic routing (defaults to `<a>`, accepts Next.js `Link` or any element type). Supports `primary`, `secondary`, `brand`, and `inherit` color variants.
    - **Blockquote**: Quote display with optional attribution and source link.
    - **SectionContainer**: Layout wrapper with background and border color variants, polymorphic `tag` prop.
    - **SectionTitle**: Section heading with alignment, border, and background options.
    - **SkeletonLoader**: Wraps `react-loading-skeleton` with Cadence design token defaults.
    - **AudioPlayer**: Multi-file audio player system (AudioPlayer, Controls, DisplayTrack, ProgressBar, PlayerButton) with a generic `Track` interface decoupled from Sanity CMS.
  - **cadence-core** (fixes): Added missing React import in Drawer stories, `text-decoration: none` baseline in Link CSS for `isUnderline={false}`, and `react-loading-skeleton` CSS import in Storybook preview for SkeletonLoader visibility.
  - **www**: All imports updated from local `@components/*` to `cadence-core`. A thin `@components/link` wrapper bakes in `NextLink` to avoid passing function references across the RSC serialization boundary. AudioPlayer consumers resolve Sanity asset URLs before passing tracks. Sanity client gracefully handles missing env vars during build. Deleted 6 local component directories (blockquote, section-container, section-title, loader, audio, separator).

- Updated dependencies [29b5ea4]
  - cadence-core@3.2.0

## 4.7.0

### Minor Changes

- af86b9f: Add changelog feature for tracking content changes

  Introduces a changelog system that lets editors document meaningful content updates in Sanity CMS, displayed to readers via a slide-out drawer on content pages.
  - **cadence-core**: New Drawer component built on Radix UI Dialog, with slide-in animation, scrollable body, left/right side support, and full keyboard accessibility. Includes DrawerContent, DrawerTrigger, DrawerHeader, DrawerBody, DrawerFooter, DrawerTitle, and DrawerDescription sub-components.
  - **cms-sanity**: New `changelogEntry` object schema (date, summary, description) and `changelog` array field added to all educational content document types — articles, resources, snippets, handbook, lexicon, courses, lessons, and curricula — each with a dedicated Changelog tab (groups added where applicable).
  - **www**: New ChangelogDrawer component with an "Updated" badge trigger near content metadata. GROQ queries updated to fetch changelog data for educational content types.
  - **cadence-icons**: Added a logs icon.

### Patch Changes

- 61d7ee8: Fix nested anchor tag hydration error in HandbookReference component
  - Use `asChild` on `HoverCardTrigger` so the Radix primitive delegates to the child `Link` element instead of wrapping it in a second `<a>` tag.
  - Render the `QuestionCircleOutline` icon directly inside the `Link` since `asChild` bypasses the trigger's built-in icon rendering.

- 0694c9e: Fix top 5 Sentry issues for improved stability and reduced error noise
  - **OSMD race condition**: Prevent `render()` calls before `load()` completes during component remount cycles by tracking load state with a dedicated ref.
  - **OSMD mobile crash**: Wrap resize and transposition render calls in try/catch to gracefully handle OSMD internal layout errors on narrow viewports.
  - **Music notation lazy loading**: Defer OSMD component loading with IntersectionObserver so notation blocks only fetch MusicXML files when near the viewport.
  - **TableOfContents hydration mismatch**: Use a `hasMounted` pattern to ensure the initial client render matches SSR before applying viewport-based collapsed state.
  - **Sentry noise filter**: Drop non-actionable `<unknown>` errors from `head > link` resource load failures via `beforeSend`.

- Updated dependencies [af86b9f]
  - cadence-core@3.1.0
  - cadence-icons@1.7.0

## 4.6.0

### Minor Changes

- 0c24c43: Removed local instances of migrated Flex component. Updated Storybook examples.
- 377561d: Extracted auth service to it's own application.
- ad032e7: Created a Select and Data Table component, replaced in cadence-links and www.

### Patch Changes

- 8b7e7d2: Update dependencies across monorepo

  ## www
  - Next.js 15.4.5 → 16.1.1
  - React/React DOM 19.1.0 → 19.2.3
  - Zod 3.x → 4.2.1
  - @hookform/resolvers 3.x → 5.2.2
  - @sentry/nextjs 9.x → 10.32.1
  - @portabletext/react 3.x → 6.0.0
  - next-sanity 9.x → 12.0.5
  - Cypress 14.x → 15.8.1
  - drizzle-orm 0.44.x → 0.45.1
  - resend 4.x → 6.6.0
  - All Radix UI components updated to latest patches

  ## cms-sanity
  - Sanity 4.20.0 → 4.22.0
  - React/React DOM 19.1.0 → 19.2.3
  - ESLint 9.32.0 → 9.39.2
  - TypeScript 5.8.3 → 5.9.3

  ## cadence-core
  - @rollup/plugin-commonjs 28.x → 29.0.0
  - Storybook packages 8.6.14 → 8.6.15
  - Radix UI components updated to latest patches
  - rollup 4.46.2 → 4.54.0
  - sass 1.89.4 → 1.97.1
  - vitest 3.x → 4.0.16
  - TypeScript 5.8.3 → 5.9.3

  ## cadence-icons
  - @vitejs/plugin-react 4.x → 5.1.2
  - Vite 7.0.6 → 7.3.0
  - Vitest 3.x → 4.0.16
  - TypeScript 5.8.3 → 5.9.3
  - vite-tsconfig-paths 5.x → 6.0.3

  ## email
  - @react-email/components 1.0.1 → 1.0.3
  - React 19.1.0 → 19.2.3
  - react-email 5.0.5 → 5.1.1

- ec4b702: Migrate Dialog component from www to cadence-core shared library. The new Dialog is a compound component built on Radix UI primitives, providing Dialog, DialogTrigger, DialogContent, DialogOverlay, DialogClose, DialogHeader, DialogFooter, DialogTitle, and DialogDescription sub-components with full accessibility support. The www app now imports Dialog from cadence-core instead of its local implementation.
- 3101235: Migrate DropdownMenu component from www to cadence-core

  ## cadence-core
  - Added new DropdownMenu component built on `@radix-ui/react-dropdown-menu`
  - Includes styled sub-components: Content, Item, CheckboxItem, RadioItem, Label, Separator, SubTrigger, SubContent, and Shortcut
  - CSS module styling using Cadence design tokens for colors, spacing, typography, and radii
  - Slide-in animations matching the existing Tooltip and HoverCard patterns
  - Storybook documentation covering all sub-components and common usage patterns

  ## www
  - Removed local DropdownMenu component in favor of the shared cadence-core version

- 11fde72: Renamed middleware -> proxy and added some validation and testing.
- cdba1a8: Remove Infisical from CI, secrets are injected automatically
- 1d35e6d: Fixed issues with the author metadata component rendered in the featured post of the homepage.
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

## 4.5.0

### Minor Changes

- ec34ac9: Update cypress tests to be more comprehensive and fix authentication tests.
- ea961bd: feat: migrate HoverCard and Tooltip components to cadence-core

  This migration centralizes the HoverCard and Tooltip components from the www app into the cadence-core design system package, providing:

  **HoverCard Component**:
  - Complete migration with all primitives (HoverCard, HoverCardContent, HoverCardTrigger, HoverCardTitle, HoverCardMain, HoverCardFooter, HoverCardArrow)
  - Comprehensive Storybook documentation with 11 stories covering all use cases
  - 39 passing unit tests with full coverage
  - Accessibility improvements (WCAG 2.1 AA compliance)
  - Snake-case file naming convention
  - Portal rendering for proper DOM structure

  **Tooltip Component**:
  - Full migration with TooltipProvider, Tooltip, TooltipTrigger, TooltipContent, TooltipArrow
  - Complete Storybook documentation with 8 stories
  - 39 passing unit tests with comprehensive coverage
  - Proper accessibility support for screen readers
  - Design system integration with CSS modules and tokens

  **Breaking Changes**:
  - Updated import paths for HoverCard components in www app
  - Added TooltipProvider requirement at app level
  - Removed local HoverCard and Tooltip implementations from www

  **Technical Improvements**:
  - Added "use client" directives for all Radix UI-based components
  - Updated rollup configuration for proper external dependencies
  - Maintained backward compatibility for component APIs
  - Enhanced build process for component library distribution

### Patch Changes

- 89b4d4c: Fix table-of-contents sidebar width collapsing in production builds by making CSS grid layout more explicit and adding flex-shrink prevention
- Updated dependencies [ea961bd]
- Updated dependencies [2fbf737]
  - cadence-core@2.3.0

## 4.4.0

### Minor Changes

- 5ae0244: Added new detailed test coverage throughout the application with Cypress.

### Patch Changes

- 245ca6e: Fix tests for efficiency and hang-ups
- 950dabf: Fixed image layout in cards and did some cleanup
- Updated dependencies [3de90cf]
- Updated dependencies [950dabf]
  - cadence-tokens@2.3.0
  - cadence-core@2.1.0

## 4.3.1

### Patch Changes

- 82c8bb3: Fixed useEffect rendering of OSMD component.
- Updated dependencies [8918592]
- Updated dependencies [0130ae8]
- Updated dependencies [eec9469]
- Updated dependencies [1b2e672]
- Updated dependencies [3800d36]
- Updated dependencies [53421c0]
- Updated dependencies [7345fbb]
  - cadence-core@2.0.0
  - cadence-icons@1.6.0

## 4.3.0

### Minor Changes

- 6d74383: Updated middleware for `better-auth` according to NextJS 15 guidelines.

### Patch Changes

- 294cd52: Migrate Banner component from www app to cadence-core package
  - Move Banner, BannerActions, and BannerContent components to cadence-core
  - Add comprehensive Storybook stories for Banner component variants
  - Add basic test coverage for Banner components
  - Update www app to use Banner components from cadence-core instead of local components
  - Remove original Banner component files from www app

- 77fb3a6: Migrate Card component from www app to cadence-core package
  - Move Card, CardContent, and CardImage components to cadence-core
  - Add comprehensive Storybook stories for Card component variants and usage patterns
  - Add basic test coverage for Card components including props, tag rendering, and children handling
  - Update www app to use Card components from cadence-core instead of local components
  - Remove original Card component files from www app
  - Simplify CardImage component to work without Next.js dependencies for better portability

- 9c1bf2b: Migrate Button component from www app to cadence-core package

  This migration centralizes the Button component in the design system while maintaining framework-agnostic compatibility through a polymorphic component design.

  ## New Features
  - **Button Component**: Added polymorphic Button and ButtonWrapper components to cadence-core
  - **Framework Agnostic**: Button component accepts `linkComponent` prop for framework-specific routing
  - **Storybook Documentation**: Comprehensive Button component documentation and examples

  ## Changes
  - Move Button & ButtonWrapper components from apps/www to packages/cadence-core
  - Implement polymorphic Button component with linkComponent prop support
  - Create framework wrapper in www app that injects Next.js Link component
  - Update all Button imports across www app (17+ files) to use new wrapper
  - Remove old button component files and tests from www app

  ## Button Component Features
  - Standard button behavior when no href is provided
  - Automatic anchor tag rendering with href but no custom link component
  - Framework-specific link components via linkComponent prop (e.g., Next.js Link)
  - Zero breaking changes to existing button usage in www app

  ## Usage

  ```tsx
  // In React apps with custom routing
  import { Button } from 'cadence-core'
  import { Link } from 'react-router-dom'

  <Button text="Navigate" href="/about" linkComponent={Link} />

  // In Next.js apps (via wrapper)
  import { Button } from '@components/ui/button'

  <Button text="Go Home" href="/" />
  <Button text="Submit" onClick={handleSubmit} />
  ```

- d0e7699: Migrate Form components from www app to cadence-core package

  This migration centralizes all form components in the design system while maintaining framework-agnostic compatibility and direct import usage.

  ## New Components in cadence-core
  - **Form**: Main form container with configurable spacing (none, small, medium, large)
  - **FormField**: Field wrapper supporting horizontal/vertical layouts
  - **Input**: Text input with validation state support and react-hook-form integration
  - **Textarea**: Multi-line text input with configurable rows
  - **Label**: Form field labels with proper typography
  - **HelperText**: Descriptive text for form fields
  - **ValidationMessage**: Success/warning/error messages with icons from cadence-icons
  - **HorizontalWrapper**: Layout helper for side-by-side form fields with responsive behavior

  ## Features
  - **Framework Agnostic**: All components work without framework-specific dependencies
  - **TypeScript Support**: Full TypeScript definitions with proper HTML element inheritance
  - **React Hook Form**: Optional integration support for form validation
  - **Accessible**: Proper ARIA attributes and semantic HTML
  - **Design System Integration**: Uses cadence-tokens for consistent styling
  - **Responsive**: Layout components adapt to mobile viewports

  ## Usage

  All form components can now be imported directly from cadence-core:

  ```tsx
  import {
  	Form,
  	FormField,
  	Input,
  	Label,
  	ValidationMessage,
  } from 'cadence-core'

  function MyForm() {
  	return (
  		<Form spacing="medium">
  			<FormField>
  				<Label htmlFor="name">Name</Label>
  				<Input id="name" name="name" placeholder="Enter your name" />
  				<ValidationMessage type="success">Name is valid</ValidationMessage>
  			</FormField>
  		</Form>
  	)
  }
  ```

  ## Breaking Changes
  - Form components are no longer available from `@components/form` in www app
  - All form imports must be updated to use `cadence-core` directly
  - Switch component was not migrated (requires Radix UI dependency decision)

  ## Migration
  - Old: `import { Form } from '@components/form'`
  - New: `import { Form } from 'cadence-core'`

  ## Storybook
  - Standardized all component stories to use "Cadence/Components" category
  - Added comprehensive Form component documentation and examples
  - Updated Button component story to match new category structure

- 9efca4b: Updated Sentry configuration to use instrumentation hooks.
- Updated dependencies [294cd52]
- Updated dependencies [77fb3a6]
- Updated dependencies [9c1bf2b]
- Updated dependencies [d0e7699]
  - cadence-core@1.7.0

## 4.2.0

### Minor Changes

- 594cf0e: Added newsletter subscription component.
- f7bfaef: Update to NextJS 15
- 81e5fc2: Cleaning up the notation component.
- 0866f6d: Added a table of contents component and some updates to the text components to support and ID'
- e0aea36: Added a reading length calculator and dependent components

### Patch Changes

- d2134d0: Fixed a bug in the update-profile form and refactored how article and homepage data are fetched to correctly revalidate it.
- 3141cdc: Update dependencies
- Updated dependencies [f7bfaef]
- Updated dependencies [0866f6d]
- Updated dependencies [3141cdc]
  - cadence-icons@1.5.1
  - cadence-core@1.6.0
  - cadence-tokens@2.2.1

## 4.1.0

### Minor Changes

- 562b40d: Further configuration and cleanup.

### Patch Changes

- 7fc1762: Bug fix for database connections

## 3.15.0

### Minor Changes

- 4bf67e4: Refactored the db connection pooling, added a test page for querying the Payload db.
- 22e0094: Migrated from Sass to vanilla CSS

### Patch Changes

- 4d412ce: Fixed overscroll on the mobile nav and added in the authentication entry point

## 3.14.0

### Minor Changes

- d4e50e1: Added basic setup and database schema for organizations

## 3.13.0

### Minor Changes

- b001b28: Add suppoert for authorization and user roles in the authentication service
- 8a5d081: Added email authentication to the `better-auth` configuration, and added a React email template.
- 3793fa9: Add support for password reset with better-auth and Resend, created a new email template for password reset emails.

## 3.12.0

### Minor Changes

- 74aa785: Added support for Drizzle ORM
- 91f4e72: Add support for Neon Postgres database
- f136820: Migrated from Supabase auth to better-auth backed by Neon.
- 31c4455: Removed authentication entry points in prep for new authentication service
- 1ab7212: Added authentication with `better-auth`

## 3.11.0

### Minor Changes

- 4ebf7d1: Migrated `Grid` component from a local component to `cadence-core`

### Patch Changes

- Updated dependencies [4ebf7d1]
- Updated dependencies [85bd2f1]
  - cadence-core@1.5.0

## 3.10.0

### Minor Changes

- Migrated Text component from `www` to `cadence-core`
- 28d5e80: Abstracted Brand components to `cadence-core`

### Patch Changes

- Updated dependencies
- Updated dependencies [28d5e80]
  - cadence-core@1.4.0

## 3.9.1

### Patch Changes

- 25e8844: Fixed null rendering in the audio player

## 3.9.0

### Minor Changes

- 46b8cb2: Added Switch component

## 3.8.0

### Minor Changes

- Update core dependencies

### Patch Changes

- Updated dependencies
  - cadence-tokens@2.2.0
  - cadence-icons@1.5.0
  - cadence-core@1.3.0

## 3.7.2

### Patch Changes

- Updated dependencies [9fa61f3]
- Updated dependencies [a4a847f]
  - cadence-core@1.2.0

## 3.7.1

### Patch Changes

- c601ce8: Formatting cleanup, etc
- Updated dependencies [c601ce8]
- Updated dependencies [8c4cb6b]
  - typeface-tiempos-text@1.0.3
  - typeface-favorit@1.0.3
  - cadence-tokens@2.1.1
  - cadence-icons@1.4.1
  - cadence-core@1.1.0

## 3.7.0

### Minor Changes

- 8eec2e2: Added a basic Table component and migrated the list of Lexicon items to a table.

### Patch Changes

- e25e682: Fixed the routing and links in the mobile navigation.

## 3.6.0

### Minor Changes

- 0594e4c: Added support for NextJS bundle analyzer

## 3.5.0

### Minor Changes

- 07b8e74: Restructured the project to move some things out of the app folder.

## 3.4.0

### Minor Changes

- 1504f9f: Updating the layout and routing of auth pages
- 3a93e7b: Add support for more complex account management

### Patch Changes

- e802d8a: Added not-allowed cursor to disabled variant
- Updated dependencies [3a93e7b]
  - cadence-icons@1.4.0

## 3.3.0

### Minor Changes

- d11bb98: Add support for link in bio
- Adding support for a Lexicon content model, various additional icons to support an audio player, addition of the audio player component.
- 76420c2: Updated the styling for some music notation and stuff and a bit of cleanup'

### Patch Changes

- Updated dependencies
  - cadence-icons@1.3.0

## 3.2.0

### Minor Changes

- c5a0cdf: Updated Almanac to Handbook

## 3.1.0

### Minor Changes

- Updated Almanac to Handbook
- 7ddaad9: Added a newsletter signup page

## 3.0.0

### Major Changes

- c6953e4: Cleanup, and release of www v3

### Minor Changes

- ff4d7fe: Reconfigured Fathom analytics implementation in the App router
- 8af0b1a: Added a connection to Supabase and a basic authentication setup
- 2c58a00: Added some additional properties to the toast to animate the direction
- 029e4ab: Added support for the Almanac and created a preview of the content to be used in rich text
- 4c25c81: Model cleanup and launch of new CSS strategy
- 986557a: Moved a bunch of route handlers to server actions and updated the forms accordingly
- d1d65dd: Added testing criteria to queries to exclude test pages.
- 70cc2e1: Add transactional email with Resend, react-hook-form, and zod. Add custom toast component.
- 2376784: Add tooltip component
- 7dd226a: Added support for an email download component and accompanying email API routes.

### Patch Changes

- 4c25c81: Small updates to models and migration to typescript and new CSS approach
- ead7b71: Fixing and cleaning up some of the Auth stuff
- 39fe2bc: Fixed global import of css and font files
- d6c0912: Fixed the sort order of articles and fixed a bug in undefined keys for the category links
- 6a67204: Small fix to the Auth setup with Supabase
- cf61994: Added basic metadata to the auth pages
- 01a260b: Fixed icon color rendering a bit and updated the icon colors in the footer
- 01fbdf4: Updating the toast styling and cleanup of the authentication experience
- b8d6aef: Small bugfix to the auth URL redirect
- Updated dependencies [70cc2e1]
- Updated dependencies [01a260b]
- Updated dependencies [01fbdf4]
  - cadence-icons@1.2.0
  - cadence-tokens@2.1.0

## 2.5.2

### Patch Changes

- d7426d9: Added copyright bar and fixed a bug in the Flex component
- Updated dependencies [d7426d9]
  - cadence-core@1.3.0

## 2.5.1

### Patch Changes

- Added account actions to mobile nav

## 2.5.0

### Minor Changes

- Lots of cleanup work in components and typeface packages as well as the new navigation for www

### Patch Changes

- Updated dependencies
  - cadence-core@1.2.0
  - typeface-tiempos-text@1.0.2
  - typeface-favorit@1.0.2

## 2.4.0

### Minor Changes

- Migration of data layer to new NextJS instance and app directory
