<a name="idtop"></a>

# 2 Architecture Overview

TVI-CAMS is an internal multi-tenant compliance working layer for TVI schools running TESDA scholarship batches (TWSP/CFSP): batch lifecycle, documents, LAMR evidence, and TESDA billing documents generated as populated `.docx` files. TESDA SIS/T2MIS/BSRS stay authoritative — this is an internal working layer, and no UI copy may imply official approval or submission (RULES rule 27, locked by ADR-001).

This page is the map: stack, request path, auth chain, routing model, import boundaries, module catalog, docs precedence, build/run/test. Depth lives with the neighbours — [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies) for schema, migrations and policies; [Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern) for import zones, the fetch → map → derive contract, snapshots and the enum bridge.

## 2.1 Stack and runtime

| Concern | Choice | Notes |
| --- | --- | --- |
| Framework | Next.js 16 App Router (`next ^16.4.3`) | dev is `next dev --webpack`; Server Components by default, client islands only for interactivity (RULES rule 26) |
| UI / language | React `19.2.4`, TypeScript `strict` | typecheck via `pnpm exec tsc --noEmit` — no dedicated script |
| Styling | Tailwind v4 (`@tailwindcss/postcss`) | UI rules are [RULES.md §4](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) rules 21–26 — there is no `design-system.md` |
| Identity | Clerk `@clerk/nextjs ^7.4.1` | `ClerkProvider` sits in the root `app/layout.tsx` |
| Data | one hosted Supabase project (Postgres + Storage) | the app talks to it directly — no separate backend, **no staging environment** |
| Backend direction | none today | Express.js is documented future-only; do not build it or treat it as present ([`CLAUDE.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CLAUDE.md)) |
| Runtime | pnpm `9.15.4`, Node ≥ 22 | Node 22+ is hard-required: Vitest 4's rolldown calls `util.styleText` with an array argument that throws `ERR_INVALID_ARG_VALUE` before any test loads |

One hosted project and no staging is why RULES rule 36 is a `[deny]`: no agent statement runs against the live project, read-only `select`s included, without explicit permission.

**[Back to top](#idtop)**

## 2.2 The auth chain

Authorization is layered so that only the last layer decides and every earlier layer can only narrow.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant P as proxy.ts (clerkMiddleware)
    participant L as app/(dashboard)/layout.tsx
    participant C as lib/supabase/server.ts
    participant DB as Postgres + RLS
    B->>P: GET /t/akb/billing
    P->>P: stamp x-pathname (no gate, no redirect)
    P->>L: forward
    L->>L: requireAuthenticatedUser() → redirect('/sign-in') if no userId
    L->>C: one getProfileSnapshot + platform-admin RPC
    C->>C: accessToken callback → throw NO_CLERK_TOKEN_MESSAGE if no token
    C->>DB: query with the Clerk session token (anon key + sub claim)
    DB-->>C: RLS decides every row
```

1. **`proxy.ts` injects context; it does not gate.** It is `clerkMiddleware` with a matcher that skips static assets and adds `__clerk` and `api`/`trpc`. Its only work is stamping `x-pathname` so Server Components can read the full request path. No session check, no redirect (RULES rule 1 — no route check is the boundary).
2. **`app/(dashboard)/layout.tsx` is the sole authentication gate.** It calls `requireAuthenticatedUser()` and redirects an anonymous visitor to `/sign-in`. A route outside `(dashboard)` is unguarded until it adds its own check — `app/api-docs/page.tsx` calls the same helper directly. The gate belongs to the component that renders protected data, not to middleware, because Clerk deprecated `createRouteMatcher` in favour of exactly this.
3. **The gate resolves identity once and every downstream decision takes its input from that result.** One `getProfileSnapshot()` read supplies the nav's admin row (via `resolveTrustedRole`, which narrows the DB role to admin/coordinator/viewer/trainer or `null`), the Sidebar user card, the school switcher and its default school; `isPlatformAdmin()` is a *separate* axis read through a `security definer` RPC because `public.platform_admins` is deliberately unreadable through the anon client (ADR-006). The boolean helper is right for nav only: a failed check hides the row rather than rendering a link into a denial, while the route itself, not the nav, tells `denied` from `sync-failed` because the two need different screens (RULES rule 24).
4. **The Supabase client carries the caller, not a static key.** `lib/supabase/server.ts` builds an **anon-key** client whose `accessToken` callback returns the Clerk session token — Clerk's native third-party-auth integration, not a JWT template (deprecated 1 Apr 2025), because this schema needs no custom claims: `app_private.*` reads only `sub`. The callback is re-invoked on expiry, so `supabase.auth.*` must never be called on this client (RULES rule 3).
5. **Postgres RLS makes every authorization decision** from that identity. RLS is the boundary; hiding a button is usability only. The helper chain and policy map are on [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies).

**Failure mode — a missing token must throw, never query as `anon`** (RULES rule 3). An `anon` query returns zero rows with no error, indistinguishable from "this user has no batches" — the dangerous outcome in a compliance tool. The throw is lazy, inside the `accessToken` callback when the query runs, so it surfaces as a query error and each caller's `catch` maps it to `sync-failed`. `NO_CLERK_TOKEN_MESSAGE` is exported so "not signed in" can be told from "Supabase rejected the token"; the dev-only `/api/debug/auth-check` route reports that verdict and `404`s in production.

**Failure mode — no credentials at all.** `isSupabaseConfigured()` gates client construction, so a local run without env vars yields `unconfigured` rather than a throw. Neither `unconfigured` nor `sync-failed` may substitute mock or fabricated data, and `sync-failed` must additionally surface its banner — guard clause order that checks "empty" before "sync-failed" will swallow the banner (RULES rule 19).

Two routes sit outside the gate by design: `/api/openapi.json` checks `getAuthUserId()` itself and answers `401`; `POST /api/webhooks/clerk` is unauthenticated and verifies Clerk's signature via `verifyWebhook` instead, since no session exists to scope it.

**`service_role` is one path only.** `lib/supabase/service.ts` bypasses RLS and is confined to the webhook: route → `modules/auth/data/provisioning.ts` (creates `profiles` on `user.created`/`user.updated` as `viewer` plus, only from an invitation grant, a first membership; flips `is_active = false` on `user.deleted`; never hard-deletes). `SUPABASE_SERVICE_ROLE_KEY` must never be `NEXT_PUBLIC_`-prefixed or read outside that file (RULES rule 3).

**[Back to top](#idtop)**

## 2.3 Scoped routing — `/t/<tenantCode>`

Tenant context lives in the URL path segment (locked domain fact). `/t/<school>/<section>` is a *selection* over rows RLS already allows, never an authorization of its own (RULES rule 2) — but it is validated server-side so a wrong-school read is impossible rather than merely unlikely.

- **Legacy unscoped paths redirect.** `/batch-cards`, `/documents`, `/report`, `/table-view`, `/analytics`, `/activity-log`, `/billing` still exist as thin stubs from the `legacyRoute()` factory; `app/(dashboard)/legacy-redirect.tsx` → `redirectToDefaultScope()` → `/t/<default school>/<section>`, preserving search params. Only a caller with no school gets `NoTenantAccessState` — or a "couldn't verify" state when the profile read failed, since `unknown` is never rendered as `none`.
- **`/dashboard` is a router, not a screen.** It sends trainers to `/trainer`, admins to `/overview` (the cross-school view), and everyone else to their default school's dashboard, then falls into the legacy redirect. Both decisions read `profile.role` through `getSignedInProfile`, the trusted read.
- **`resolveRouteScope(code)`** (`app/(dashboard)/tenant-scope.ts`, `cache()`-wrapped) returns a four-way union: `ok` with a scope built by `modules/tenancy/domain/scope.ts`'s `scopeForCode`, `no-tenant-access`, `unknown` ("we could not check"), or `not-a-member` carrying a fallback scope.
- **`t/[tenantCode]/layout.tsx` renders the four scope states** — `ok` passes children through; each other arm renders an honest `EmptyState`/`NoTenantAccessState`. A foreign or unknown code never falls back to "all schools". It is the only place in the scoped tree that renders a state, so a page returning `null` from `requireScope()` renders nothing beneath it.
- **Pages then call `requireScope()`**, which returns the validated scope or `null` (the layout already owns the state). Deliberately not `notFound()`: layout and page render in parallel, so a thrown 404 could race the layout's friendlier arm. Security does not rest on either — without a scope there is no tenant id to query with. `requireScope()` is the pages' fetch-the-validated-scope step, not a second state renderer.
- **A page's own trainer redirect still reads the trusted role.** `report/page.tsx` refuses trainers at the route (EGACE and employment outcome are per-scholar financial and employment data, the same boundary `billing` enforces) from `resolveTrustedRole`, never the `?role=` preview, and derives its tenant-access verdict from the same profile snapshot rather than taking a second read. `t/[tenantCode]/dashboard/page.tsx` does the same with `profile.role` straight off the scope the layout already resolved.

The unscoped surfaces are `/overview`, `/trainer/**`, `/schools`, `/users`, `/profile`, `/api-docs`. Two answers are orthogonal and easy to conflate: `resolveRouteScope` asks "may this caller open *this* code?", while `tenant-access.ts` asks "is this person a member of *any* school?" — a join of `modules/auth` identity and `modules/tenancy`'s profile read that only `app/` may make, since a module's `data/` is private to it (RULES rule 8). Screens fold its verdict over a snapshot with `withTenantAccess`, which replaces only an `ok` snapshot, so a real failure is never masked by the tidier explanation.

**No layout owns the KPI row, and the two dashboards do not even share a widget.** App Router does not re-render a parent layout on client navigation, so a root-layout-owned row kept showing the previous school's numbers after a school switch: the school dashboard renders `KpiSummary` from its own page, and `/trainer` renders `MetricsRow` from its own page, so a furniture-level change to one never reaches the other. Both omit the row entirely when their batch snapshot is non-`ok` rather than rendering zeros.

**[Back to top](#idtop)**

## 2.4 Role: trusted authority vs. presentation

Role authority is `profiles.role` — the column RLS reads — through `resolveTrustedRole`. Clerk is identity only; its `publicMetadata` was a fallback that once let one admin render as ADMIN and VIEWER on the same screen, so authority no longer consults it. A signed-in user with no profile row resolves to `null` and callers narrow to the least-privilege `viewer`.

`resolveRouteRole`/`resolveDisplayRole` are the *presentation* variants: a `?role=` query override wins, so any caller can preview any UI. Gating on them is therefore a bug — a real trainer could request `?role=admin` and skip a redirect. `billing`, `report`, `/overview` and `/users/new` all redirect or gate on `resolveTrustedRole` and use the query override only to pick a rendered variant. Platform admin is a third, orthogonal axis and is never previewable into existence (`/schools/new`, ADR-006).

Admin is the school's proprietor, coordinator the day-to-day staff; every policy pairs them, so the difference records who someone is, not what they may do. Payload trimming is server-side, never CSS (rule 5): `MetricsRow` takes `hideBilling` for the trainer dashboard, `billing`/`report` refuse trainers outright, and viewer is read-only, server-denied on writes rather than merely hidden (rule 4). Server Actions re-derive the role server-side, so a rendered form is never the authority; RLS enforces the same distinctions underneath.

**[Back to top](#idtop)**

## 2.5 The four-layer import model

Code is grouped by domain, not by file type (DDD-influenced, TES-68). Everything sits in a one-way hierarchy — `app → modules → shared → lib/supabase` — enforced by `import/no-restricted-paths` in [`eslint.config.mjs`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/eslint.config.mjs) (RULES rule 7).

```mermaid
flowchart TD
    subgraph APP["Layer 1 — app/: thin Server Component routes"]
        A["fetch via a module data/, compose module UI"]
    end
    subgraph MOD["Layer 2 — modules/<domain>/"]
        MD["data/ — private to its own module"]
        MO["domain/ — public, pure, no I/O"]
        MU["ui/ — public, domain-aware"]
    end
    subgraph SH["Layer 3 — shared/, leaf level"]
        ST["types.ts — UI domain types"]
        SU["ui/ — props-only primitives"]
    end
    subgraph SUP["Layer 4 — lib/supabase/"]
        SF["client factories, service factory"]
        SD["database.types.ts — generated rows"]
    end

    A -->|"app may fetch any module's data/"| MD
    A --> MU
    MD --> MO
    MD --> ST
    MD --> SF
    MD --> SD
    MO --> ST
    MU --> ST
    MU --> SU
    SH -. "forbidden: shared → modules/, app/" .-> MOD
    MOD -. "forbidden: modules → app/" .-> APP
    MO -. "forbidden: raw row types outside data/" .-> SD
    MU -. "forbidden" .-> SD
```

The load-bearing zones: `database.types.ts` is importable only from `data/` layers and `lib/supabase` itself, so components take domain types from `shared/types.ts` (rule 10); `shared/` never imports upward (rule 9); every module's `data/**` is forbidden to every *other* module (rule 8); no index barrels — deep imports are the convention (rule 13). The snapshot union, the total `DB_TO_UI_STAGE` enum map and the regeneration contract are on [Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern).

**[Back to top](#idtop)**

## 2.6 Module catalog

One module per PRD FR under `modules/`, plus `shell` for app chrome — **14 modules, the same set as the ESLint `domains` array**. New code goes inside its owning module, never in a new top-level folder (RULES rule 12).

| Module | FR | One line |
| --- | --- | --- |
| [`auth`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/auth/README.md) | FR-01 | server-side Clerk access, the `requireAuthenticatedUser` gate, trusted-role resolution, invitation metadata and sign-in defence, service-role profile provisioning |
| [`tenancy`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/tenancy/README.md) | FR-02 | profile/membership and tenant-access reads, tenant scope, user administration, the ADR-006 school registry |
| [`batches`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/batches/README.md) | FR-03/04/05 | reference implementation of fetch → map → derive; urgency, alerts, attention, metrics and cross-school overview rules; dashboard, timeline and overview widgets; `data/learners.ts` carries the T2MIS terminal fields on `LearnerRow` — the dial crest rows the Report screen loads and `t2mis.ts` reads |
| [`documents`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/documents/README.md) | FR-06 | requirement catalog, per-batch records, evidence upload and signed URLs; `domain/compliance.ts` holds the sole untracked-document rule (ADR-004) |
| [`attendance`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/attendance/README.md) | FR-07 | README only, no code — plans `data/attendance.ts` and `domain/eligibility.ts` (the ADR-007 dropout rule); the `trainer/**` pages are self-contained placeholders |
| [`lamr`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/lamr/README.md) | FR-08 | README only — plans LAMR fetch/map and evidence UI |
| [`billing`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/billing/README.md) | FR-09 | document-generating engine (ADR-001): rates, three tracks, statement builder, readiness gate, ADR-003 packet projection, queue and statement-preview UI; actual `.docx` population and the `billing_records` write are still planned |
| [`import-export`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/import-export/README.md) | FR-10 | RFC 4180 CSV parser, ULI-keyed learner reconciliation, and the T2MIS terminal-report layout (`domain/t2mis.ts`) the report export builds from — **the import half is unfinished**: `ImportCsvModal` is an "isn't available yet" placeholder with no file input, holding no sample rows, and `importLearnersCsv` has never run against a live database; no screen calls it |
| [`analytics`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/analytics/README.md) | FR-11 | `ui/` only — props-only chart primitives; the page fetches the snapshot itself |
| [`activity`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/activity/README.md) | FR-12 | `data/activity.ts` snapshot (`getActivitySnapshot`) feeding the dashboard panel and activity-log feed; no `ui/` yet |
| [`notifications`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/notifications/README.md) | FR-13 | README only — alerts are computed on read (no cron, no email) |
| [`settings`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/settings/README.md) | FR-14 | `ui/` only — the design-sync overlay; toggles are session-local, "Save changes" is a toast, not a write |
| [`reports`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/reports/README.md) | FR-15 | pure EGACE/employment helpers, the dependency-free XLSX writer, and `ui/exportXlsx.ts` — the module's first real-tooling export unit (DOM/Blob download over the T2MIS layout); `{domain,ui}` only, with no `data/`, so the report page fetches through `modules/batches/data/{batches,learners}.ts` itself |
| [`shell`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/shell/README.md) | (none) | app chrome — `NavDrawerProvider`, `Sidebar`, `Topbar`, `MobileHeader`, `MetricsRow`, `AuthHeader` — a module, not `shared/`, because it carries tenant and data context |

**[Back to top](#idtop)**

## 2.7 Docs precedence and the ADR chain

`RULES.md` is the checklist of non-negotiable *what*, each rule tagged with its enforcement level (`hook`, `deny`, `lint`, `types`, `rls`, `review`); `CLAUDE.md` explains the *why*. **Where they disagree, `RULES.md` wins** and the drift gets fixed — rule 34 still claims no test runner exists, while `tests/unit/` is substantial and green is the gate.

Below the rules the order is fixed and every layer outranks the one under it: `docs/adr/` → `docs/MASTER_PRD_SRS.md` (product) → `docs/TRD.md` (engineering) → `docs/IMPLEMENTATION_PLAN.md` (phasing), the ADR chain overriding the rest (rule 31), and it must be read before touching schema or billing math (rule 30). Eight ADRs are accepted or proposed. The four with the widest blast radius:

| ADR | Effect |
| --- | --- |
| [ADR-001](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-001-billing-and-domain-model.md) | billing is a **document-generating engine** (TSF/Allowance, Training Cost, Entrepreneurship as populated `.docx`; Assessment Fee out of scope); progress = `sessions_held ÷ total_sessions`, one RQM = one batch, append-only `billing_records` |
| [ADR-003](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-003-billing-packet-queue.md) | amends ADR-001 §4: the queue is a *projection* of `(batch, billing_type, tranche)` on `draft → ready → generated → submitted → settled`, due dates derived |
| [ADR-004](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-004-untracked-document-semantics.md) | a requirement with no record is `untracked` — a third state excluded from measurement and failing closed at gates, decided in one module so no surface re-decides it |
| [ADR-006](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-006-platform-admin-and-school-registry.md) | **supersedes FR-02's "Super Admin is not implemented"**: a platform admin exists on a separate axis (a table, never a fifth `profile_role`) and provisions the school registry only — extending it to a compliance table, or letting it seat itself into a tenant, needs its own ADR (rule 30) |

Also live: ADR-007 retired the fixed ≥5-absence rule and replaced it with dropout on absences above 20% of `total_sessions` **or** 3 consecutive unexcused absences; ADR-008 (proposed) would record `batches.billing_deadline` instead of counting urgency down from `end_date`. ADR-002 and ADR-005 remain load-bearing for scope (the prototype portrays the ADR-001 target; one membership per profile, seeds never migrations — never a migration, because Clerk IDs differ per instance and a migration would insert dead identities).

Other locked facts code must not contradict: ULI is the permanent learner key; tenant context lives in the URL path; alerts are computed on read. Schema state and the migration ledger are on [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies); dev fixtures live in `supabase/seeds/`, which nothing runs automatically.

**[Back to top](#idtop)**

## 2.8 Build, run, and test

| Command | What it does |
| --- | --- |
| `pnpm dev` | Next.js dev server (`next dev --webpack`) |
| `pnpm build` / `pnpm start` | production build / serve |
| `pnpm lint` | ESLint flat config, including the import zones |
| `pnpm exec tsc --noEmit` | strict typecheck (no dedicated script) |
| `pnpm test` | Vitest unit suite over `tests/unit/` (Node 22+; on Node 21 it crashes before any test loads) |
| `pnpm test:e2e` | Playwright (`e2e/auth.spec.ts`, dev server on `:3000`) |
| `pnpm preview` | static design preview bundle on `:5000` |

`tests/unit/` is the merge gate — but a **local** one: no CI workflow runs `tsc`, `vitest`, `lint` or `build`, so green is self-imposed and a PR can merge with all checks green and the loop never run. It covers mappers, domain rules and the route-scope/tenant-access folds with fixed as-of dates. It pins the ladder's own invariants, and `tests/unit/tenant-access.test.ts` is the sharpest example — it imports `tenantAccessOf`/`withTenantAccess` from `modules/tenancy/domain/access` with `deriveTenantAccess` from `modules/tenancy/data/tenancy`, and covers the `deriveTenantAccess` verdicts (a missing profile row is `none`; `sync-failed` and `unconfigured` are `unknown`), the `withTenantAccess` partition (only an `ok` snapshot is rewritten, and never a failure), and the membership verdict every route's `withTenantAccess` call depends on — so `unknown` can never be "simplified" into `none` and a real error can never be masked by the tidier explanation. `tests/unit/supabase-server.test.ts` pins the anon-key client shape and the throw on a missing token; `tests/unit/tenant-scope.test.ts` pins that a scope is built only for a caller's own school while Clerk metadata never overrides `profiles.role`. The Playwright spec proves unauthenticated access to `/dashboard` lands on `/sign-in` — proof that the layout, not `proxy.ts`, is the gate — and it boots its own dev server, so it costs Clerk test keys. **Real-Supabase RLS/tenant-isolation tests are still outstanding** and must run against the hosted project with no mocks (rule 35) — which puts them behind rule 36's permission gate. A first-run walkthrough is on [Quickstart](01-Quickstart-and-Change-Routing).

**[Back to top](#idtop)**

## 2.9 Design material — do-not-edit zones

`assets/`, `preview/`, `screenshots/`, `ui_kits/`, `uploads/` are ported verbatim, `globalIgnores`-excluded from lint and edit-blocked by `.claude/hooks/protect-static-dirs.sh`; `FIGMA FILES/`, `diagrams/`, `.design-sync/` are review-level artifacts (rules 28–29). Edit the source design files instead, or ask first. Styling is Tailwind v4 with no `design-system.md` page — the UI rules themselves are [RULES.md §4](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md), rules 21–26.

**[Back to top](#idtop)**

## 2.10 Related pages

- [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies) — tables, enums, `app_private.*` helpers, migration ledger
- [Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern) — import zones, fetch → map → derive, snapshots, enum bridge
- [Quickstart](01-Quickstart-and-Change-Routing) — task routing and verification loop

**[Back to top](#idtop)**
