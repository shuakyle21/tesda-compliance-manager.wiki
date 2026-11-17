Code in this repository is grouped **by domain, not by file type** — a DDD-influenced layout introduced with TES-68. Every feature lives in a `modules/<domain>/` folder split into three sub-layers (`data/`, `domain/`, `ui/`), and everything sits inside a four-layer hierarchy with a strictly one-way import direction: `app → modules → shared → lib/supabase`. [`CLAUDE.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/CLAUDE.md) §Architecture explains the *why*; [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §2–§3 states the *what* as checklist rules, each tagged with its enforcement level (`[lint]`, `[types]`, `[review]`). Where the two documents disagree, `RULES.md` wins and the drift gets fixed. The request path those rules protect is described in [overview.md](Architecture-Overview). How a `ui/` layer must look once a screen exists is `RULES.md` §4 (rules 21–26); this page stops at the boundary.

The rules that matter most for day-to-day work:

- **No business logic in `app/`.** Routes are thin Server Components: they fetch via a module's `data/` layer and compose module `ui/` + `shared/ui/` primitives (RULES rule 11, `[review]`).
- **A module's `data/` is private to that module.** Another module imports its `domain/` or `ui/` surface instead; only `app/` may fetch from any module's `data/` (RULES rule 8, `[lint]`).
- **`domain/` is pure** — business rules with no I/O (RULES rule 14, `[review]`).
- **`shared/` must never import `modules/` or `app/`** (RULES rule 9, `[lint]`).
- **No index barrels** — deep imports are the convention everywhere, including `shared/` (RULES rule 13, `[review]`; no `index.ts` exists in the tree).
- **Only module `data/` layers may import `lib/supabase/database.types.ts`** (besides `lib/supabase` itself); components import domain types from `shared/types.ts` or a module's `domain/` (RULES rule 10, `[lint]`).
- **Every entity contract returns a discriminated snapshot** — four states, no fabricated data (RULES rule 19). See [The snapshot union](#the-snapshot-union-ok--sync-failed--unconfigured-plus-no-tenant-access).

## Layer model

```mermaid
flowchart TD
    APP["app/ — thin Server Components, Server Actions"]
    MOD["modules/&lt;domain&gt;/{ui,data,domain}"]
    SH["shared/ — types, ui primitives, vocab, text"]
    LIB["lib/supabase/ — clients + database.types.ts"]
    APP --> MOD
    MOD --> SH
    SH -. "database.types.ts is data-layer only" .-> LIB
    MOD -- "only data/ may reach it" --> LIB
```

Four layers, one direction. The full zone matrix (with the "never" edges spelled out) is below.

## The four zones

| Zone | Holds | May import |
|---|---|---|
| `app/` | App Router routes, layouts, Server Actions | any `modules/` surface, `shared/`, `lib/supabase` |
| `modules/<domain>/{data,domain,ui}` | one module per PRD FR | its own layers, other modules' `domain/` + `ui/`, `shared/`, and — from `data/` only — `lib/supabase` |
| `shared/` | leaf-level types, presentational primitives, vocabulary, text helpers | `shared/` itself, `lib/supabase` clients (never `database.types.ts`) |
| `lib/supabase/` | the external data boundary | external packages only |

The rules are not stylistic preferences. Each one closes a specific failure:

- **A module's `data/` is private.** `modules/tenancy/data/tenancy.ts` reaches the `profiles` table through a mapper no other module can see, and screens import `getBatchesSnapshot` from `modules/batches/data/batches.ts` but never `mapBatchRow`.
- **`shared/` is leaf level.** A primitive in `shared/ui/` that starts reading module data or encoding a module rule has crossed the boundary and belongs in the owning module.
- **Raw DB types stay in `data/`.** `modules/batches/data/batches.ts` imports `Database` and defines `BatchRowWithProgram` privately, so no component depends on a column name.

The lesson generalizes past readability. `database.types.ts` stubs every table's `Relationships` as `[]`, which leaves supabase-js unable to infer embedded joins, so six long-standing `as unknown` row casts survive in `activity.ts`, `batches.ts`, `learners.ts` (twice), `tenancy.ts` and `users.ts`. The casts are a boundary seam, not a hole in it: all of them live in `data/`, and the file header records adopting the generator's real `Relationships` as the way to retire them.

One thing the zones cannot see: each `data/`-privacy zone is written with `modules/!(${d})/**` as the *target*, and a single zone's target set is evaluated as "path is any module except `d`, **and** a `data/` folder is imported". A module's own `data/` file importing a sibling `data/` file therefore matches the can-except-`d` half, so same-module `data/` → `data/` imports (e.g. `batches.ts` → `learners.ts`) pass lint and relying on the rule to catch them would not. Same-module `data/` → its own `domain/` is legal anyway.

These restrictions are enforced in [`eslint.config.mjs`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/eslint.config.mjs) with `import/no-restricted-paths` (RULES rule 7) and reviewed in PRs. The `domains` array at the top of that file generates one `data/`-privacy zone per module, so the enforcement is only as complete as the array: a folder added under `modules/` but not to the array has no enforced boundary at all. A violation otherwise surfaces as a lint error naming the offending import.

```mermaid
flowchart TD
    subgraph APP["app/"]
        R1["pages, layouts"]
        A1["Server Actions"]
    end

    subgraph TEN2["modules/tenancy/"]
        TD1["data/tenancy.ts"]
        TD2["data/platform.ts"]
        TU1["data/users.ts"]
        TM1["data/schools.ts"]
        TDO1["domain/access.ts"]
        TDO2["domain/scope.ts"]
        TO1["ui/…"]
    end

    subgraph BAT2["modules/batches/"]
        BD1["data/batches.ts"]
        BD2["data/learners.ts"]
        BO1["domain/metrics.ts"]
        BU1["ui/*"]
    end

    subgraph DOC2["modules/documents/"]
        DD1["data/documents.ts"]
        DD2["domain/compliance.ts"]
        DU1["ui/*"]
    end

    subgraph SH["shared/"]
        S1["types.ts"]
        S2["ui/*"]
        S3["vocab.ts, text.ts"]
    end

    subgraph LIB["lib/supabase/"]
        P1["database.types.ts"]
        P2["server.ts, client.ts, service.ts"]
    end

    A1 --> TD1
    A1 --> BD1
    A1 --> BD2
    A1 --> BU1
    R1 --> TD1
    TD1 --> P1
    TD1 --> P2
    TD1 --> S1
    BD1 --> P1
    BD1 --> P2
    BD1 --> S1
    BD1 --> BD2
    BD1 --> DD2
    TD1 --> TDO1
    TD2 --> P2
    TU1 --> TD2
    TM1 --> P2
    A1 --> DD1
    DD1 --> DD2
    DD1 --> P1
    DD1 --> P2
    DD2 --> S1
    TD2 --> S1
    BO1 --> DD2
    BO1 --> S1
    BU1 --> S1
    BU1 --> S2
    BD2 --> P1
    BD2 --> P2
    BD2 --> S1
    BD2 -- "cross-module domain/" --> TDO1
    S3 --> S1
    SH -. "never: shared must not import modules or app" .-> TEN2
    TEN2 -. "never: another module's data/ is private" .-> BD1
    BAT2 -. "never: another module's data/ is private" .-> TD1
    DOC2 -. "never: another module's data/ is private" .-> BD1
```

Solid arrows are allowed import directions; dashed arrows are rejected by `import/no-restricted-paths` in [`eslint.config.mjs`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/eslint.config.mjs). The tenancy/batches/documents trio illustrates the cross-module rule with real modules — `BO1 → DD2` shows a batches domain file reaching documents' public `domain/` (compliance) but never its `data/`, and `BD2 → TDO1` shows an `import-export` `domain/` helper (`ageOn`) reached from `batches/data`, the same one-way move across a module boundary rather than a copy.

One arrow is mislabelled above: the zone at rule 8 targets `modules/*/domain/**` too, so a `data/` → `domain/` import is only legal **inside the same module**. What crosses a module boundary from `data/` is a *domain* file of the other module (`BD2 → TDO1`, `BO1 → DD2`) — never that module's `data/`.

## The layer rules in detail

### `data/` — the fetch layer and the raw-type boundary

`data/` is the only layer that talks to Supabase and the only one allowed to import `lib/supabase/database.types.ts` (RULES rule 10). Its job: issue a typed query whose rows RLS has already scoped, map them to UI domain objects, and return a discriminated snapshot instead of throwing. It also owns the *roles*-omission boundary — a query that selects contact, address or employment columns is declared in the file's header as trainer-denied, and the route is what redirects.

The shape every data function follows, from `modules/batches/data/batches.ts` (RULES rule 17 names it the reference):

1. `if (!isSupabaseConfigured()) return { status: 'unconfigured' }` — checked **first**, so a missing env var never masquerades as a query failure.
2. `try { … }` around `createSupabaseServerClient()` and the query; both the client construction and the query can throw.
3. On success, map rows and return `{ status: 'ok', … }` with the mapped rows plus a freshness pair.
4. On a Postgrest `error`, return `{ status: 'sync-failed', error }` with the raw message **kept server-side**.
5. On a thrown error, return `{ status: 'sync-failed', error: String(err) }`.

No branch ever returns fixture data. `selectBatchesForDisplay` is the display adapter (below); it turns the union into an array. (The residual `shared/mocks/` seed dataset backs only a hand-set `?state=` preview override, not any snapshot branch.)

### `domain/` — pure rules, the only cross-module surface

`domain/` holds functions and types with no I/O — input in, output out, no `await` (RULES rule 14). `modules/tenancy/domain/access.ts` maps a profile snapshot to an access verdict; `modules/batches/domain/metrics.ts` maps a `Batch[]` to `DashboardMetrics`; `modules/documents/domain/compliance.ts` maps document records plus a catalog to compliance figures.

`modules/batches/domain/metrics.ts` is also where the boundary shapes a design: its `deriveDashboardMetrics` needs document compliance, which lives in the documents module, so metrics sits in `domain/` — the only layer allowed to reach another module's `domain/`. It is called by the school dashboard and by the trainer page's metrics row, and reused per school by `modules/batches/domain/overview.ts` so the cross-school overview and a school's own dashboard cannot disagree about that school.

`domain/` is what other modules may import (rule 8) and what `data/` layers import for shaping. It is also the natural hoist target: when two modules need the same rule, it moves into one of their `domain/` layers and the other imports it — never into `shared/`, which cannot import modules.

### `ui/` — components that know their domain

`ui/` renders domain types and may read domain helpers, but performs no queries. Server Components in `app/` may compose another module's `ui/` freely; `ui/` may import its own module's `domain/` and `shared/ui/` primitives, never a `data/` layer.

### `shared/` — leaf level, never module-aware

`shared/` holds a fixed set and nothing else:

- `shared/types.ts` — the single hand-written UI domain type file (`Batch`, `Tenant`, `ScholarRow`, `DocRecord`, `DashboardMetrics`, …). `ScholarRow` is shaped as the T2MIS terminal-report row and `BatchT2misFacts` as the batch-level facts the export repeats on each line, both fed from `learner_details` and `tenant_qualifications`; `Batch` is the hub referencing shapes from several other domains. It is a UI-report shape, not an entity model of its own — `LearnerRow` in `database.types.ts` remains the DB row, and `mapLearnerRow` is the only bridge.
- `shared/ui/` — props-only presentational primitives.
- `shared/vocab.ts` — closed TESDA vocabulary (employment statuses, EGACE stages).
- `shared/text.ts` — pure string shaping (`pluralize`, `initials`).
- `shared/mocks/` — the hand-written seed dataset; it is what backs forced-preview states (a `?state=` override), not the `unconfigured` branch.

`shared/` imports no module and no `database.types.ts` (RULES rule 9, rule 10). The dependency direction is total: everything may import `shared/`, `shared/` imports only itself.

`shared/` also carries no data access and no accessibility knowledge beyond generic props. It does **not** re-export module code — that is the rule that keeps `shared/` a leaf (rule 9) — and a primitive that grows module-specific behaviour moves out.

The two remaining `shared/` files describe a world with no data layer: `vocab.ts` records that the closed TESDA terms stay here because the consumers live in two modules, and `text.ts` carries copy shaping. Neither substitutes for a `data/` layer, because `shared/` cannot query.

No `shared/ui/` primitive imports `modules/`, so one always renders from props.

## The never edges

Four edges are forbidden outright, each for a concrete reason (RULES rules 7–10):

| Edge | Why it is forbidden | Signature |
|---|---|---|
| `modules/*/data → another module's data/` | the other module's mapper is an internal detail; a `domain/` import or a caller-passed parameter beats coupling two private layers | `import/no-restricted-paths` zone per domain (same-module `data/` removal is not caught — see above) |
| any layer other than `data/ → lib/supabase/database.types.ts` | raw columns must not leak outside the mapper, or a rename ripples through components | same, restricted to `data/` |
| `shared/ → modules/` | `shared/` would stop being a leaf and start a cycle | same |
| `shared/, modules/ → app/` | `app/` is the composition root; anything under it is a leaf-ward violation | same |

The reverse (allowed) edges exist so every layer has a legitimate way to get what it needs without bending the private-`data/` rule. Cross-module data needs are met with a `domain/` import or a parameter the caller passes — `batches/data/learners.ts` importing `ageOn` from `import-export/domain/t2mis` is the working example; `app/` may call two modules' `data/` layers side by side because it is allowed to see both, which is exactly how the report route pairs the batch snapshot with the roster.

The alternative, for pure logic that both modules genuinely own half of, is duplication kept in sync by hand: [`modules/batches/data/batches.ts`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/modules/batches/data/batches.ts) re-implements `modules/documents/data/documents.ts`'s document mapper and says so in its header, because two private `data/` layers may not import each other.

## The snapshot union: `ok` | `sync-failed` | `unconfigured` (plus `no-tenant-access`)

Every data function returns a discriminated union the caller must narrow before touching rows. Three members are always present and the fourth is route-folded:

- `ok` — mapped rows, plus the freshness pair below.
- `sync-failed` — the query errored or the client threw; `error` retained for logging only.
- `unconfigured` — no Supabase env; not an error, just "nothing wired yet".
- `no-tenant-access` — **never returned by a query** (RULES rule 19 names only three), because RLS answers an unattached caller with a *successful empty read*. The route folds it in via `withTenantAccess`, which rewrites only an `ok` snapshot so a real failure is never masked, and leaves an access verdict of `unknown` ("could not check") untouched.

Because three of the four states carry no rows, **the display adapter always collapses to `[]`** — `selectBatchesForDisplay(snapshot)` returns the rows for `ok` and `[]` for everything else — and the route must therefore inspect the *status* before deciding which empty-looking screen to render. That is the ordering trap [below](#guard-ordering).

`ok` also carries freshness: `dataAsOf` (the newest `updated_at`) and `fetchedAt` (the moment of the read, which is what the "Data as of" label prints, since edit recency is not staleness). `BatchesSnapshot` documents both.

### Guard ordering

A screen holds only its narrowed rows by the time it renders, so guarding wrongly is silent: a `sync-failed` and a `no-tenant-access` both look identical to "zero rows". The fixed order is:

1. **denied** — a route with a hard role redirect resolves that first; `/report` sends training staff to `/trainer` on `resolveTrustedRole` (the trusted `profiles.role`, never the `?role=` preview override), and nothing else matters.
2. **`sync-failed` with zero rows** — the retry banner must win over "no batches yet".
3. **`no-tenant-access`** — an import action is useless to a caller with no school.
4. **empty** — a real fact about a reachable school.
5. **no-results** — the client island's filtered-to-nothing state, which is not a snapshot fact at all.

`…/t/[tenantCode]/(sections)/batch-cards/page.tsx` destructures the two statuses into booleans and, inside its zero-row branch, returns the sync-failed callout **before** the `NoTenantAccessState` **before** the `EmptyState`; `…/t/[tenantCode]/dashboard/page.tsx`'s `guardState` runs denied → `syncFailed && batchCount === 0` → `noTenantAccess` → empty. `(sections)/billing/page.tsx` holds the same shape (`sync-failed` with zero rows, then the access state). The report route guards both snapshots it holds: `syncFailed` is `batches.status === 'sync-failed' || roster.status === 'sync-failed'`, so a failed roster still raises the banner even when the banner's own copy only mentions batch data.

The ordering is a convention, not a type constraint: nothing stops a screen writing the `EmptyState` first, and a reviewer is the only thing that catches it. Because the access check is `after` the failure check, a caller who both has no school and hit a query error is told the read failed — which is why `withTenantAccess` never rewrites a non-`ok` snapshot (next section).

### Verify before display

A data-driven screen never derives the verdict itself. Two helpers convert a profile read into one without inventing a fact: `tenantAccessOf(profile)` in `modules/tenancy/domain/access.ts` (pure, and what a page holding an already-resolved scope uses) and `deriveTenantAccess(profileSnapshot)` in `modules/tenancy/data/tenancy.ts` (what a route holding a profile *snapshot* uses, mapping `not-found` to `none` but `sync-failed`/`unconfigured` to `unknown`). Either result is passed into `withTenantAccess`, which is the only thing that ever writes `no-tenant-access`.

## The freshness pair

The pair is optional in practice: a mapper computes `dataAsOf` from whatever `updated_at` values it has and returns `null` when the set is empty. `ok` snapshots otherwise carry `dataAsOf` and `fetchedAt` (`BatchesSnapshot`, `ActivitySnapshot`, and the dashboard's metric input all use the pair). `dataAsOf` is the newest `updated_at` in the loaded set — *when the data was last edited*; `fetchedAt` is *when it was read*. Because every request is a live read, screens print `fetchedAt` as "Data as of" and reserve `dataAsOf` for edit recency. A non-`ok` snapshot carries neither, so the label degrades to "not available" rather than printing a stand-in time. `LearnersSnapshot` and `TenantRosterSnapshot` are the exceptions: the roster is ordered by name and carries no `updated_at` back, so they expose no pair and the route takes its stamp from the batch snapshot alone.

## Writing data: discriminated result unions

Writes cannot return an `ok` snapshot with rows because there are no rows to return, so write paths use a *result union* with the same discipline: an outcome discriminant plus a payload, never a throw. Representative cases:

- `UserAssignmentSnapshot` — `assigned`, `not-registered`, `denied`, `sync-failed`, `unconfigured`. The `denied` state is what keeps an RLS refusal from being reported as a broken connection: the shared `writeFailureSnapshot` helper classifies Postgres `42501` as `denied` and anything else as `sync-failed`.
- `UserLookupSnapshot` — `found`, `not-registered`, `sync-failed`, `unconfigured`.
- `LearnerImportSnapshot` — `ok { inserted, updated, skipped[] }`, `validation-failed { errors[] }`, `sync-failed { error }`, `unconfigured`; every validation branch runs before any Supabase client exists.

The `CreateUserFormState` in `app/(dashboard)/users/new/actions.ts` wraps the same distinction for a Server Action: it distinguishes `denied`, `failed`, `unconfigured`, `invalid`, and the success outcomes so the form can show the right message.

### The import write path, in full

`importLearnersCsv` in `modules/import-export/data/learnerImport.ts` (line 175 opens it) is the one shipped mutation, and it is the fetch → map → derive pattern run backwards: **fetch** the existing teaching rows, **reconcile** them in `domain/`, then **write** explicitly. An import has nothing to render at all, so it is also where the `unconfigured` state changes meaning: not "render an empty state" but "disable the importer rather than pretend the import ran". The file's header says so — and nothing in `app/` calls it yet: `ImportCsvModal` is a "not available yet" overlay with no upload or sample picker, so `shared/mocks/` is not standing in for it either.

In order (lines 176–217):

1. `unconfigured` first, then the `parseLearnerCsv` / `validateRows` gates, so a bad file never reaches the network. A file spanning more than one batch is rejected here too.
2. `fetchBatchTenant` re-reads the batch's `tenant_id` through an RLS-scoped `select`, so inserted rows can only target a tenant the caller could already read.
3. `fetchExistingLearners` reads `id, uli` for the batch; `reconcileWithExisting` (a `Map` on `uli`) splits the validated rows into inserts and updates by `existingId`.
4. `insertLearners` puts all unmatched learners in one statement, then upserts each one's `learner_details` on `learner_id` (skipped when the file filled no details, so a names-only CSV never touches that table).
5. `updateLearners` issues one `learners` update plus one details upsert per matched row — supabase-js has no "many rows, many values" update.
6. `summariseWrites` (pure, and unit-tested) decides the status: `ok` when neither step errored, `sync-failed` when nothing was saved, `partial` otherwise, with the real counts carried forward so a half-applied file reports exactly how much landed.

Every mutation is built from a narrow, fixed identity set — `learner_no`, the four name columns, `assessment_result` — and the detail columns reach `learner_details` only. The domain parser is what makes that safe: `details` is a `Partial` keyed by `learner_details` column name, populated only from non-blank T2MIS cells, so the detail write can never carry a key the file did not fill. That is the "names-only re-import must not blank earlier detail" guard, and it is why the parser lowercases and rewrites the sheet's headers into column keys (`DETAIL_COLUMNS`, dates normalised to ISO, sex normalised to Male/Female) instead of the write layer guessing.

Two invariants matter more than the mechanics. **ULI is the only reconciliation key**, not `learner_no`, which is unique only per batch and is not guaranteed to appear in a source report; a row whose `uli` repeats *inside the same file* is rejected in validation so the unique index is never what fails.

There is no transaction and no rollback: the two tables are written in separate requests, and a failure stops the step (an insert failure skips the update step entirely) while the counts already saved are preserved. Re-importing the same file is safe because rows match on ULI and details upsert per learner.

Raw Postgres messages are accepted on this path: `sync-failed` and `partial` carry table, column and constraint names, and the header records a `TODO` to map them to user copy at the action boundary (RULES rule 6) — work that has to happen before a UI calls this, which is part of why the modal says nothing is wired yet.

## The enum bridge

Every database `Row` field that a domain type names differently is translated in the mapper through a **total (non-`Partial`) map**, so a new DB enum variant fails compilation until its UI treatment is settled (RULES rule 18). The property to preserve is totality, not the map itself: the compiler, not a runtime lookup, is what forces the decision. `DB_TO_UI_STAGE` in `batches.ts` is the canonical example — `training`/`assessment`/`billing` → `train`/`assess`/`bill`, `entre` UI-only with no DB column, `completed`/`blocked` → `null` because `deriveLifecycle` treats them as special cases rather than a pipeline position.

`ASSESSMENT_RESULT_TO_UI` in `learners.ts` is where the forcing function earns its keep: `Record<DbAssessmentResult, string>` makes each new `assessment_result` variant a compile error until someone decides whether it reads `''` or a word. The deliberate exception is `DOCUMENT_ICONS` in `documents.ts`: a `Partial` map with a generic fallback, because `document_key` is per-program configured data rather than a closed enum.

## ULI is a key by value, not by row

"ULI is the permanent learner key" (RULES, locked domain facts) is a statement about **identity**, and the schema only backs the part a wrong write would corrupt in place. `learners` stays tenant-scoped: the same person enrolled at two schools is two `learners` rows that merely carry the same `uli`, so cross-school double-enrollment detection is *not* a feature of this data model, and TESDA's own systems remain the authoritative lifetime record.

What `20261111120000` adds is narrower — a partial unique index `learners_tenant_batch_uli_key` on `(tenant_id, batch_id, uli) where uli is not null`, i.e. one learner appears once **per batch**, alongside the canonical `(tenant_id, batch_id, learner_no)` uniqueness. `learner_identities` (`uli` primary key, no policies, no grant, deliberately unpopulated) is the planned seam that would span tenants; nothing joins to it today.

Two consequences reach the data layer. The import reconciles inside one batch, so the same ULI elsewhere in the school inserts rather than colliding, and a ULI repeated within the file is rejected during validation so the index is never what fails. And because the index is partial it is not a legal `on conflict` target for a supabase-js upsert — which is why reconciliation is application code rather than a database upsert.

## The reference implementation

`modules/batches/data/batches.ts` is the file to copy. Its shape, in order:

- A private `BatchRowWithProgram` type built from the generated `Database` type, plus the embedded-join `as` casts the stub `Relationships` still force.
- `mapBatchRow` — pure, no I/O, the only place a column name appears. Gaps get `TODO(contract)` defaults and an `orEmpty`/`orZero` guard so a runtime null cannot put `NaN` into a progress bar.
- `deriveLifecycle`, `daysUntil`, `toDisplayDate` — date and lifecycle helpers, with `daysUntil` returning `Number.POSITIVE_INFINITY` as the explicit "no known deadline" sentinel.
- `BatchesSnapshot` and `getBatchesSnapshot` — union type and `cache()`-wrapped fetch, the `unconfigured` check first. `tenantId` is optional: supplied, it is scope *selection* on top of RLS for one school; omitted, the query spans every school RLS allows, which is what the admin overview and trainer routes use.
- `selectBatchesForDisplay` — the display adapter.

Three things make this file the reference rather than an example: the state union is exhaustive, the mapper is exported for tests, and the fetch is `cache()`d. The caching matters because `app/(dashboard)/layout.tsx` and each page call `getBatchesSnapshot` independently in one request; the same treatment is applied where one request reaches the same contract twice — `getProfileSnapshot` (the layout's admin nav row, the Sidebar user card and the school switcher all read one snapshot) and `getPlatformAdminSnapshot` (the layout's boolean `isPlatformAdmin()` helper, and `schools/new`'s page and Server Action, which call it directly to tell `sync-failed` from `denied`). `cache()` scopes that sharing to the request, so a later navigation re-queries.

## Two loading routes, and why the roster is separate

The learner roster is its own contract in the same module, `modules/batches/data/learners.ts`, and its later additions changed where screen data comes from: the report's scholars are no longer assembled from `Batch` fields a component reads; they are `ScholarRow`s only this file maps (`Batch` gained `scholars_list` / `t2mis` to carry them).

- `getBatchLearnersSnapshot(batchId)` fetches one batch's roster ordered `last_name, first_name, id`. The ordering is not cosmetic — `seq` is a 1-based position with no column behind it, so an unstable tiebreak would reshuffle `seq` between identical queries. It returns every learner regardless of `is_active`, leaving dropout policy to callers.
- `getTenantRosterSnapshot(tenantId)` is the school-wide form the report uses. It pages the `learners` table 1000 rows at a time in `fetchRosterRows` (the API caps a response and would otherwise shorten a large export in silence), and takes a **separate** second `batches` query for the `tenant_qualifications` and training-calendar facts so the qualification embed stays out of the learner rows. It then maps with `todayInManila()`, not a UTC date, since a date computed in UTC is a day behind in the schools' timezone until 08:00. A not-yet-migrated error code (`42703`, `PGRST200`, `PGRST204`) is **not** handled specially here any more — either query's error returns `sync-failed`, so a missing column fails the snapshot rather than blanking cells that would be indistinguishable from "not recorded". The roster is keyed by `batch_code`, not `id`: `mapTenantRoster` first checks `row.batches` and skips a learner whose batch embed is null, then groups under `batch_code` and fills `t2mis` from the facts rows matching that code.
- `attachRoster` hangs each batch's `scholars_list` and `t2mis` onto the matching `Batch` from the batch snapshot, **keyed by `Batch.id`** — the same value `mapBatchRow` puts there (the human `batch_code`, e.g. `BAT-2`). A batch with no roster entry passes through untouched. The `Batch.scholars` count still comes from the batch row; the scholar data now comes from the roster. That key choice is load-bearing: because stats group by `batch_code` while `attachRoster` looks up by `Batch.id`, a batch code that ever stopped being equal to `Batch.id` would silently attach nothing.

Both mappers share `mapLearnerRow`'s two conventions: a null column and a not-yet-migrated column both read `''` through `orEmpty` (the report renders blank rather than failing), and `age` is computed by `ageOn(dob, asOf)` from `modules/import-export/domain/t2mis` — a cross-module `domain/` import — against an `asOf` the caller supplies so the mapper stays pure. `employmentStatus`, the post-training outcome, is not a T2MIS terminal-report column and stays `''` with a `TODO(contract)`.

The split is deliberate and the delivery route (`app/(dashboard)/t/[tenantCode]/(sections)/report/page.tsx`) says why: the roster carries contact and employment columns no other screen should load, and the route is trainer-denied on `resolveTrustedRole`. So the batch snapshot stays the source of the batch *list* and of the "Data as of" stamp, `attachRoster` feeds the per-scholar data onto those batches, and the route treats a failed roster as its own banner condition rather than letting it read as an empty report.

## Testing the pattern

`tests/unit/batches.test.ts` exercises the reference implementation end to end. Its value lies in the assertions, not the coverage number:

- `mapBatchRow` gets a fully populated fixture and asserts each field, including that snake_case columns become camelCase and enum strings become UI lifecycle entries.
- A separate block asserts that an unavailable value is `null`, never a fabricated zero — the same rule the failure table below states.
- `selectBatchesForDisplay` is asserted to return `[]` for `unconfigured` and `sync-failed`, and to return the rows for `ok` — including an `ok` snapshot with zero rows, which stays authoritative. (`no-tenant-access` is not exercised here; `tenant-access.test.ts` covers the fold that produces it, not the adapter.)
- The `ok` path is asserted not to touch mock data.

No test currently pins the guard *order*, which is why the failure table's first two rows are real risk rather than hypothetical.

`tests/unit/documents.test.ts`, `tests/unit/doc-compliance.test.ts`, `tests/unit/doc-blockers.test.ts` and `tests/unit/evidence-path.test.ts` cover the document rules. `tests/unit/evidence-path.test.ts` asserts that a path containing a separator in any segment is rejected, and that the tenant segment is checked first.

`tests/unit/dashboard-domain.test.ts` is the domain-tier counterpart: it drives `deriveDashboardMetrics`, `attentionItems`, `sessionProgress` and `schoolSummaries`/`crossSchoolExceptions` from fixed as-of dates, so the "anything without a source is `null`" rule and the active-population rule are pinned without a database.

`tests/unit/tenant-access.test.ts` pins the fold's two silent failure modes directly: `deriveTenantAccess` must read `not-found` as `none` but `sync-failed`/`unconfigured` as `unknown`, and `withTenantAccess` must leave a real failure untouched.

`tests/unit/learner-import.test.ts` is the write-side counterpart and tests the `domain/` half plus the pure summariser: CSV quoting, header aliasing, the empty and missing-column gates, a blank assessment result defaulting to `pending`, rejection of a missing name / malformed ULI / duplicate ULI in the file, `reconcileWithExisting` marking a ULI match as an update while leaving the rest as inserts, and `summariseWrites` choosing `ok` / `partial` / `sync-failed` from the saved counts. The Supabase-facing query-and-write flow of `importLearnersCsv` has no test yet.

Real-Supabase RLS/tenant-isolation integration tests are still outstanding; the current suite is pure function-in/function-out against fixtures.

## Extending the pattern

**A new read contract:**

1. Add the type to `shared/types.ts`.
2. Create `modules/<domain>/data/<entity>.ts` following the batches reference: `unconfigured` first, `try/catch` around the client and query, raw error retained, mapper exported, `select*ForDisplay` returning `[]` for non-`ok`.
3. Add a member to the snapshot union only if it is genuinely distinct in kind (`not-found`, `validation-failed`), and omit `no-tenant-access` where the data is not tenant-scoped; keep any freshness pair on `ok` only.
4. Write the unit tests against a fixture typed with `Parameters<typeof map…>[0]`, and guard the failure-before-empty ordering in each consuming route.

**A new enum column:** add a total map in the mapper, and let the compiler drive every call site.

**A write path:** return a result union, keep the raw error server-side, and check `denied` distinctly from `sync-failed`. If the write can match an existing row, decide the match key in `domain/` (as `reconcileWithExisting` does for ULI) and materialise it as separate parse / validate / reconcile / insert / update steps — do not expect a partial index to serve as a conflict target. A partial-success `ok` carries the rejected rows so the caller can show them.

**A new module:** create `modules/<name>/{data,domain,ui}` and add the name to the `domains` array in `eslint.config.mjs` — the array entry is what generates that module's `data/`-privacy zone, so a folder it omits has no enforced boundary at all.

## Failure modes recap

| Failure | Symptom | Guard |
|---|---|---|
| `empty` checked before `sync-failed` | retry banner swallowed behind "no batches yet" | status checked first, rows collapsed to `[]` |
| `empty` checked before `no-tenant-access` | caller told to import with no school | fold runs before rendering |
| `withTenantAccess` rewriting a non-`ok` snapshot | real failure hidden behind "no school" | fold rewrites `ok` only |
| `unknown` access rendered as `none` | "you have no school" when the check merely failed | `unknown` untouched |
| throwing from a data function | digest-only error, nothing to render | union instead of throw |
| raw error string printed | SQL text and table names in the UI | `error` retained, fixed copy shown; import carries a `TODO` to map it at the action |
| a fake row on `unconfigured` | UI that looks live but is not | no snapshot branch returns fixtures |
| a `Partial` enum map | new DB variant silently `undefined` | total maps, compile error |
| a raw column read in a component | rename ripples past the mapper | `database.types.ts` restricted to `data/` |
| reconciling on `learner_no` | same person re-imported as a second row; pairing lost when the source report omits it | reconcile on `uli` only, reject in-file duplicates |
| an update built from every column | a names-only re-import blanks earlier T2MIS detail | detail columns go to `learner_details` only, as an upsert of the filled keys |
| treating a failed write as one transaction | silent partial state on a mid-file failure | `partial` carries the real counts and the error |
| relying on the partial ULI index as an upsert target | `on conflict` never fires; duplicate rows per batch | reconcile in JS, index as backstop only |
| trusting the `data/`-privacy zone for same-module imports | a `data/` → sibling `data/` import lints clean | treat the zone as cross-module only; `domain/` is the public surface |

## Related

- [Data model and RLS](Supabase-Data-Model-and-RLS-Policies) — the schema, the `learners_tenant_batch_uli_key` index and `learner_identities` in full, the RLS functions the snapshot states depend on, and the `database.types.ts` regeneration contract (RULES rule 20).
- [Architecture overview](Architecture-Overview) — where these layers sit in a request.
- [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §1–§3 — the boundary and data-layer rules and their enforcement levels quoted above.
- [`RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §4 (rules 21–26) — the UI rules a `ui/` layer is held to.
RULES.md`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/RULES.md) §4 (rules 21–26) — the design-system rules a `ui/` layer is held to.
