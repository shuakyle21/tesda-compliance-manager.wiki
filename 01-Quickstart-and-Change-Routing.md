<a name="idtop"></a>

# 1 Quickstart and Change Routing

The first page to open before touching TVI-CAMS. It orients you, points at the page that owns your task, lists the invariants no change may cross, and states how to verify work. It is a router, not a tutorial — mechanism lives on the three architecture pages.

## 1.1 What TVI-CAMS is

![TVI-CAMS sign-in](<screenshots/login page.png>)

TVI-CAMS (TESDA Compliance Manager) is an **internal multi-tenant compliance working layer** for TVI schools running TESDA scholarship batches (TWSP/CFSP). It tracks batch lifecycle, documents, attendance, and LAMR evidence, and generates the school's billing documents as populated `.docx` templates — TSF/Allowance, Training Cost, Entrepreneurship; Assessment Fee is out of scope (ADR-001).

**The official-systems boundary.** This tool never holds official standing. TESDA's **SIS, T2MIS, and BSRS remain authoritative** for official records, approved qualification maps, schedules, ULI records, attendance submissions, billing documents, and required reports; the database stores internal working copies, evidence, status tracking, and references to official records. UI copy must never imply official TESDA approval or submission (rule 27), and a packet marked `submitted` or `settled` is a person's bookkeeping note, not an official fact (ADR-003 P3). Practical consequence: never "fix" a discrepancy by editing the app to match a screen, and never write "submitted to TESDA" for an action that only flips a column here.

Two facts you need before reading code, which the [overview](02-Architecture-Overview) explains: every office screen is scoped by the URL's `/t/<tenantCode>` segment, validated server-side against the caller's memberships, while `/schools/new` sits outside the tenant segment; and role authority is the lowercase `profiles.role` value read through `resolveTrustedRole`, with Clerk as identity only. Platform admin (ADR-006) is a separate axis that reaches the school registry and nothing else.

**[Back to top](#idtop)**

## 1.2 Run it locally

```bash
pnpm install
pnpm dev          # Next.js dev server (next dev --webpack) on :3000
```

`.env.example` documents the Clerk test keys (`pk_test_*` / `sk_test_*`) the e2e suite needs. The Supabase pair goes through [`lib/supabase/server.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/lib/supabase/server.ts) with an anon key; `SUPABASE_SERVICE_ROLE_KEY` is read only by [`lib/supabase/service.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/lib/supabase/service.ts) and must never reach client code (rule 3). With the Supabase pair unset, data functions return `unconfigured` snapshots instead of fabricated data (rule 19) — a half-configured run fails honestly. **Node 22+ is required** (`engines` in [`package.json`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/package.json)); see the verification loop for why.

**[Back to top](#idtop)**

## 1.3 Read the docs in this order

1. [`README.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/README.md) — what this is, features, roles, layout, commands.
2. [`CONTEXT.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CONTEXT.md) — domain model and ubiquitous language (Batch, RQM, NTP, ULI, tranche, readiness gate, "untracked"…).
3. [`CLAUDE.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CLAUDE.md) — architecture guidance and the *why*.
4. [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) — the *what*: the non-negotiable checklist, each rule tagged with its enforcement level. **Read it before any code change.** Where `CLAUDE.md` and `RULES.md` disagree, **RULES.md wins** and the drift gets fixed. Rule 34 is one such stale line: it still says there is no test runner, while [`package.json`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/package.json) defines `pnpm test` as `vitest run`.

### 1.3.1 ADR precedence

RULES rule 30 is the chain, and it resolves one way: `docs/adr/` wins over anything in `docs/MASTER_PRD_SRS.md`, `docs/TRD.md`, and `docs/IMPLEMENTATION_PLAN.md` (rule 31); never quote superseded PRD wording as current.

| ADR | Effect on the chain | Status |
| --- | --- | --- |
| [ADR-001](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-001-billing-and-domain-model.md) | Billing is a document-generating engine; supersedes "billing = preparation signal only" PRD/TRD wording. Locks progress `=` `sessions_held ÷ total_sessions`, one RQM = one batch, NoLedger. **Its `Elig` row is struck through, not current.** | base of the chain |
| [ADR-002](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-002-design-prototype-portrays-adr-001-target.md) | Scope fact: the ported prototype portrays the ADR-001 target, so a prototype/spec mismatch resolves toward ADR-001. | accepted |
| [ADR-003](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-003-billing-packet-queue.md) | **Amends ADR-001 §4**: the packet queue is a derived projection; `due_date` derived, never stored (P5). | amends |
| [ADR-004](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-004-untracked-document-semantics.md) | A requirement with no record is `untracked` — excluded from measurement, failing closed at gates, decided once in `modules/documents/domain/compliance.ts`. | accepted |
| [ADR-005](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-005-demo-account-tenant-scoping.md) | One membership per profile; seeds, never migrations. | accepted |
| [ADR-006](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-006-platform-admin-and-school-registry.md) | **Supersedes FR-02's "no Super Admin"**: a platform admin exists, registry-scoped only. Extending its reach needs its own ADR. | supersedes |
| [ADR-007](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-007-attendance-based-dropout-rule.md) | **Supersedes ADR-001's `Elig` row**: dropout is absences above 20% of `total_sessions` **or** 3 consecutive unexcused absences. The retired ≥5-absence count and `max_absences` column are gone. "Consecutive" counts attendance rows; an unmarked date is not an absence. | supersedes |
| [ADR-008](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-008-recorded-batch-billing-deadline.md) | **Amends ADR-003 P5** for the batch-level deadline only: `batches.billing_deadline` is recorded, null means *not recorded* and is never inferred from `end_date`; packet `due_date` stays derived. | proposed, unapplied |

**[Back to top](#idtop)**

## 1.4 The fixed four-page wiki

Four pages: this one plus three architecture pages. No fifth page — in particular no `design-system.md`. Anything about UI, tokens, states, icons, or copy routes to [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §4–§5 (rules 21–27); [`CLAUDE.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CLAUDE.md) carries the *why*. Cite rules, never stylesheets or token values.

| Page | Answers |
| --- | --- |
| [Architecture Overview](02-Architecture-Overview) | The map: stack, the Clerk → proxy → `requireAuthenticatedUser()` → RLS [auth chain](02-Architecture-Overview#22-the-auth-chain), [scoped `/t/<tenantCode>` routing](02-Architecture-Overview#23-scoped-routing--ttenantcode) and the legacy redirects, [role authority vs. presentation role](02-Architecture-Overview#24-role-trusted-authority-vs-presentation), the lint-enforced [import model](02-Architecture-Overview#25-the-four-layer-import-model), the [module catalog](02-Architecture-Overview#26-module-catalog), build/run/test. |
| [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies) | Schema shape, enums, the [migration history](03-Supabase-Data-Model-and-RLS-Policies#31-migration-history), the `app_private.*` helper chain and [per-table policy map](03.05-Supabase-Data-Model-and-RLS-Policies#36-per-table-policy-map), the [ADR-006 boundary](03.03-Supabase-Data-Model-and-RLS-Policies#33-school-registry-and-platform-admin-adr-006), the [regeneration contract](03.09-Supabase-Data-Model-and-RLS-Policies#310-the-database-types-regeneration-contract), rule-36 guardrails. |
<!-- openwiki: broken internal link [/openwiki/architecture/module-boundaries-and-data-pattern.md#the-enum-bridge-and-the-total-map-rule] heading anchor "the-enum-bridge-and-the-total-map-rule" does not exist in "/openwiki/architecture/module-boundaries-and-data-pattern.md". Fix the href or restore the target, then delete this comment. -->
| [Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern) | Where code goes, [import direction](04-Module-Boundaries-and-the-Data-Layer-Pattern#44-the-never-edges), the private `data/` surface, [fetch → map → derive](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#410-the-reference-implementation), the [snapshot union](04-Module-Boundaries-and-the-Data-Layer-Pattern#45-the-snapshot-union-ok--sync-failed--unconfigured-plus-no-tenant-access) and its [guard ordering](04-Module-Boundaries-and-the-Data-Layer-Pattern#451-guard-ordering), [enum bridges](04-Module-Boundaries-and-the-Data-Layer-Pattern). |

**[Back to top](#idtop)**

## 1.5 Invariants that gate every change

Each row names its enforcement level and the rule to cite in review. **[hook]** and **[deny]** cannot be talked past; **[lint]** and **[types]** fail a gate you must run below; **[rls]** is not application code at all.

| # | Invariant | Lock |
| --- | --- | --- |
| 1 | **RLS is the security boundary; UI hiding is usability only.** A JS-side tenant check used *as* access control is a bug even when it returns the right answer. A `tenant_id = scope.tenantId` filter off a validated `TenantScope` is allowed because it only *selects* among rows RLS already allows. | rule 1, rule 2, **[rls]** / **[review]** |
| 2 | **The service-role key never reaches client code**, and the server client authenticates by the Clerk `accessToken` callback (never a hand-set `Authorization` header, never a JWT template). A missing token throws rather than querying as `anon`. | rule 3, **[review]** |
| 3 | **Reviewers are read-only and live in the repo** (`.claude/agents/`, a `tools:` list without Edit/Write). | rule 37, **[review]** |
| 4 | **Import direction is `app → modules → shared → lib/supabase`**; another module's `data/` is private; raw `database.types.ts` rows are data-layer only. | rules 7, 8, 10, **[lint]** |
| 5 | **The enum bridge is a total map in the mapper**, so a new DB variant fails compilation until its UI treatment is chosen. | rule 18, **[types]** |
| 6 | **Discriminated snapshots are never faked.** Neither `unconfigured` nor `sync-failed` substitutes mock data, and the guard clause must check "empty" *before* `sync-failed`. | rule 19, **[review]** |
| 7 | **Never execute statements against the live Supabase project without explicit permission** — `execute_sql` *including read-only `select`s*, `apply_migration`, branch create/merge/reset, edge deploys, by any route (MCP, CLI, `psql`). One hosted project, no staging. | rule 36, **[deny]** |
| 8 | **After any migration, regenerate `lib/supabase/database.types.ts`**, then update affected mappers and domain types; new migrations are additive. | rule 20, **[review]** |
| 9 | **ADR precedence closes doors.** Granting `app_private.is_platform_admin()` any compliance table, or letting it seat itself into a tenant, needs its own ADR; no surface re-decides untracked-document semantics. | rule 30, **[review]** |
| 10 | **Locked domain facts code must not contradict**: progress is `sessions_held / total_sessions`; the ADR-007 dropout rule; one RQM code = one batch; ULI is the permanent learner key; tenant context in the URL path; alerts computed on read (no cron, no email); packet lifecycle `draft → ready → generated → submitted → settled`. | `RULES.md` §"Locked domain facts", **[review]** |
| 11 | **`assets/`, `preview/`, `screenshots/`, `ui_kits/`, `uploads/` are do-not-edit handoff** — ported verbatim, `globalIgnores`d, edit-blocked. | rule 28, **[hook]** |

Viewer is read-only and server-denied on writes (rule 4); trainer-facing DTOs omit billing deadline, billing preparation, NTP lag, BSRS, and financial fields server-side (rule 5) — both are trimming rules a `hidden` class silently breaks. The report route enforces the trainer half with a server `redirect('/trainer')` gated on `resolveTrustedRole`, never `resolveRouteRole`, whose `?role=` preview would let a trainer walk past it.

**[Back to top](#idtop)**

## 1.6 Verification loop

Run these in order, commands exactly as invoked, and see green before calling work done:

```bash
pnpm exec tsc --noEmit  # strict typecheck — rule 18 compiles against it; there is no script for this
pnpm lint               # ESLint flat config — rules 7, 8, 9, 10 are import/no-restricted-paths zones in eslint.config.mjs
pnpm test               # Vitest over tests/unit/ — rules 19 and 35, guard-ordering and domain rules
```

Only with permission thereafter, because it needs Clerk test keys and boots the dev server:

```bash
pnpm test:e2e           # Playwright — rule 1: proves the layout gate, not proxy.ts, redirects
```

- `pnpm test` runs `vitest run` over `tests/unit/**/*.test.ts` ([`vitest.config.mts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/vitest.config.mts)). It covers pure `domain/` layers and mappers, including the import pipeline's [`learner-import.test.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/tests/unit/learner-import.test.ts) and [`t2mis.test.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/tests/unit/t2mis.test.ts), which pins the export's 48 header strings and the Excel-serial date parse. Time-dependent behavior is pinned by fixing the clock rather than trusting the runner's (see [`dashboard-domain.test.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/tests/unit/dashboard-domain.test.ts) precomputing `daysToBilling` on its fixtures); a spec that reads the real clock goes red on an unrelated day.
- **Node 22+ is required for `pnpm test`:** Vitest 4's rolldown calls `util.styleText` with an array argument and throws `ERR_INVALID_ARG_VALUE` at startup on Node 21 or older. The failure is a bundler stack trace before any test loads — do not read it as a test failure.
- The `e2e/` suite holds **one** spec. `pnpm test:e2e` boots the app through the `webServer` (`pnpm dev`) in [`playwright.config.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/playwright.config.ts); [`e2e/auth.spec.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/e2e/auth.spec.ts) asserts that an unauthenticated `/dashboard` visit redirects to `/sign-in`, proving the `requireAuthenticatedUser()` gate in `app/(dashboard)/layout.tsx`, not `proxy.ts`. **Clerk test keys only**, never production keys.
- No CI workflow runs this loop — `.github/workflows/` holds Qodana, OpenWiki, Claude, and Stale, none of which lints, typechecks, or tests. Green is a local, self-imposed gate. Real-Supabase RLS/tenant-isolation tests are still outstanding and must run against the hosted project with no mocks (rule 35) — which puts them behind rule 36.

**[Back to top](#idtop)**

## 1.7 Durable substrate facts a change must account for

Read these from checked-in records, but **trust neither the repo nor the wiki on pending-versus-applied**: a migration header's `NOT APPLIED` line and any wiki sentence are both claims with a date on them, and checked-in text never runs. The only authority is `list_migrations` plus the objects present by name (`supabase/migrations/README.md` says how), and reaching them is gated by rule 36.

1. **Two checked-in migrations are NOT APPLIED, each stating so in its own header.** `20261024110000` (`batches.billing_deadline`, ADR-008) and `20261111120000` (the T2MIS terminal-report fields) both carry a `NOT APPLIED — RULES.md rule 36` line. `20261111120000` is also the first migration running app code depends on: [`modules/batches/data/learners.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/batches/data/learners.ts) selects its learner detail columns for the report roster. Every read is defensive — `?? ''` per cell, and a qualification-facts query failing with `42703` / `PGRST200` / `PGRST204` blanks only those cells instead of failing the whole snapshot — so the report exports with blanks rather than erroring. Keep it: those three codes are the only tolerated failure, and any other one must still fail the snapshot, because a blank cell has to stay distinguishable from "not recorded".
2. **Nothing reads the ADR-007 columns yet.** `max_absence_percent` and `excused` have no code caller — `modules/attendance/` holds a README only and `domain/eligibility.ts` is planned, not built. [`modules/batches/data/batches.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/batches/data/batches.ts) reads `row.billing_deadline ?? null`, so every batch reports "not recorded" until `20261024110000` applies, and no edit path exists to enter a deadline. ADR-007 is currently schema and docs.
3. **The type layer and the schema are out of step in both directions.** `lib/supabase/database.types.ts` carries the terminal-report columns and `billing_deadline` **by hand** ahead of their migrations, while holding no `excused`, no `max_absence_percent` and no billing tables. Regeneration is only safe against a database that already has everything the file describes.

Broader state — the migration ledger's dated blocks, the two renamed files, the one policy no migration defines — belongs to the [data model page](03-Supabase-Data-Model-and-RLS-Policies#31-migration-history); consult it rather than assuming.

**[Back to top](#idtop)**

## 1.8 Task → page routing

Every row names the owning page, the rule that locks the change, and the ADR when one governs. Before any of them, read `RULES.md`. A change that only adds a checked-in migration (apply nothing, just commit the SQL) routes by *migration*, not by feature: the file is a pending claim until someone records it in `supabase/migrations/README.md` with permission.

| Task family | Route | Lock |
| --- | --- | --- |
| Orient: stack, auth chain, scoped routing, roles, module catalog | [overview](02-Architecture-Overview), [the auth chain](02-Architecture-Overview#22-the-auth-chain) | rules 1, 2 |
| Sign-in, post-sign-in redirect handling, MFA, error shaping | [overview, the auth chain](02-Architecture-Overview#22-the-auth-chain) + `modules/auth` (`sanitizeRedirectUrl` in [`modules/auth/domain/redirectUrl.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/auth/domain/redirectUrl.ts), covered by `tests/unit/redirect-url.test.ts`) | rule 3 |
| Where code goes, adding a module, import boundaries | [module-boundaries, layer model](04-Module-Boundaries-and-the-Data-Layer-Pattern#41-layer-model) | rules 7, 8, 9, 10, 11, 12 |
| New entity data layer, snapshot states, enum bridges, `no-tenant-access` fold | [module-boundaries, the reference implementation](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#410-the-reference-implementation) and [guard ordering](04-Module-Boundaries-and-the-Data-Layer-Pattern#451-guard-ordering) | rules 17, 18, 19 |
| Document compliance (untracked, gate vs. measurement, evidence paths) | [module-boundaries](04-Module-Boundaries-and-the-Data-Layer-Pattern) + [ADR-004](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-004-untracked-document-semantics.md) | rule 19, ADR-004 |
| Learner intake: T2MIS sheet / roster CSV → `modules/import-export` | [`modules/import-export/README.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/import-export/README.md) is authoritative for the pipeline and its column scoping; `importLearnersCsv` has no caller in `app/` yet, so the **(sections)/report workflow is the surface** — `ImportCsvModal` is still a canned three-sample picker. Only one batch per file: a multi-batch sheet is rejected, and ULI is required per row because it is the reconciliation key | rules 17, 19; ADR-007 (ULI) |
| T2MIS export, EGACE/employment report | `modules/reports` — `exportXlsx.ts` wraps the 48-column layout from [`t2mis.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/import-export/domain/t2mis.ts) (the layout is owned by `import-export`, the workbook writer by `reports`). Surface `/t/<tenantCode>/report`, which redirects trainers server-side | rule 27 (producing a file is not a submission); rule 5 (trainer) |
| Schema, migrations, enums, triggers, the evidence bucket | [data-model-and-rls](03-Supabase-Data-Model-and-RLS-Policies) | rules 20, 36 |
| **Migration-only change** (a checked-in file nobody has applied) | [data-model-and-rls, migration history](03-Supabase-Data-Model-and-RLS-Policies#31-migration-history) + [`supabase/migrations/README.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/supabase/migrations/README.md) in the same PR; the file's own `NOT APPLIED` header is a claim, not evidence | rules 20, 36 |
| Adding a migration or regenerating `database.types.ts` | [data-model-and-rls, the regeneration contract](03.09-Supabase-Data-Model-and-RLS-Policies#310-the-database-types-regeneration-contract) | rules 20, 36 |
| RLS policies, `app_private.*` helpers, tenant isolation | [data-model-and-rls, the RLS decision machinery](03.05-Supabase-Data-Model-and-RLS-Policies#35-the-rls-decision-machinery) and [policy map](03.05-Supabase-Data-Model-and-RLS-Policies#36-per-table-policy-map) | rules 1, 2, 4 |
| Provisioning a school; platform admin; registry; COPR | [data-model-and-rls, ADR-006 boundary](03.03-Supabase-Data-Model-and-RLS-Policies#33-school-registry-and-platform-admin-adr-006); path `app/(dashboard)/schools/new/actions.ts` → [`modules/tenancy/data/schools.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/tenancy/data/schools.ts) | rules 30, 36; ADR-006 |
| Adding a user; profile provisioning | [data-model-and-rls, profile provisioning](03.05-Supabase-Data-Model-and-RLS-Policies#38-profile-provisioning-and-user-administration) | rule 3 (service-role-only path) |
| Billing and packet work | [ADR-001](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-001-billing-and-domain-model.md) → [ADR-003](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-003-billing-packet-queue.md) → [ADR-008](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-008-recorded-batch-billing-deadline.md); stale P5 wording is not current | rule 30 |
| Dropout / eligibility | [ADR-007](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/docs/adr/ADR-007-attendance-based-dropout-rule.md) — the ≥5-absence rule, `max_absences`, and the `Elig` row are retired even where older prose still cites them; "unmarked is not absent" stands | rule 30 |
| Dashboard urgency, alerts, attention ordering | [overview, module catalog](02-Architecture-Overview#26-module-catalog); logic is live in `modules/batches/domain/` (`urgency.ts`, `attention.ts`), covered by `dashboard-domain.test.ts` | rule 14 (pure `domain/`), ADR-008 BD2/BD4 |
| UI rules, tokens, states, copy, icons (no `design-system.md`) | [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §4–§5; [`CLAUDE.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CLAUDE.md) carries the why | rules 21–27 |
| Domain vocabulary, locked facts | [`CONTEXT.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CONTEXT.md) + `RULES.md` §"Locked domain facts" | — |
| Touching the live database at all | [data-model-and-rls, operations](03.09-Supabase-Data-Model-and-RLS-Policies#312-operations-and-agent-constraints-rules-10) | rule 36, **[deny]** |
| Verifying a change | the [verification loop](#16-verification-loop) above | — |

**[Back to top](#idtop)**

## 1.9 Related pages

- [Architecture Overview](02-Architecture-Overview)
- [Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies)
- [Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern)

**[Back to top](#idtop)**
