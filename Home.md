TVI-CAMS (TESDA Compliance Manager) repository wiki. Start with **[Quickstart and Change Routing](Quickstart-and-Change-Routing)**.

## [Quickstart and Change Routing](Quickstart-and-Change-Routing)

First stop before changing TVI-CAMS: what the system is and where the official-systems copy boundary lies, the doc-reading order and the full ADR precedence chain, the invariants that gate every change and their enforcement levels, the exact verification loop, the pending-vs-applied schema trap, and a task → page routing table over the fixed four-page set.

## [Architecture Overview](Architecture-Overview)

The TVI-CAMS map — stack and runtime, the proxy.ts → (dashboard) layout gate → requireAuthenticatedUser() → anon-key client → RLS auth chain with each layer's failure mode, the /t/&lt;tenantCode> selection-vs-authorization split, trusted vs. presentation role, the lint-enforced app → modules → shared → lib/supabase import model, a one-line-per-module catalog, docs/ADR precedence and the build/run/test loop. Auth-chain and catalog rows are activity-refreshed on spawn; reports has no data/ layer and neither dashboard layout owns a KPI row.

## [Module Boundaries and the Data Layer Pattern](Module-Boundaries-and-the-Data-Layer-Pattern)

How TVI-CAMS groups code into app/, modules/&lt;domain>/{data,domain,ui}, shared/, and lib/supabase/ — the lint-enforced import direction and never edges (rules 7–10), each module's private data/ surface, the fetch → map → derive contract and its write-side form (fetch existing rows → reconcile on ULI → explicit insert/update), the discriminated snapshot union every data-driven screen maps onto with its mandated guard order, the total-enum forcing function, and the ULI-only-key consequence of tenant-scoped learner rows.

## [Supabase Data Model and RLS Policies](Supabase-Data-Model-and-RLS-Policies)

Reference for the TVI-CAMS Supabase schema — the applied 26 tables / 55 foreign keys / eight enums, the one still-unrecorded migration file (the provisional ADR-008 deadline), the T2MIS terminal-report migration and the piecemeal apply whose record was inserted by hand, the #230 repo-vs-database drift and its three reconciliations, .gitignore as the second source of schema truth, the app_private RLS helper chain and per-table policy map, the ADR-007 dropout columns, storage policies for the private compliance-evidence bucket, the ADR-006 school/platform-admin boundary, the hand-maintained database.types.ts and its regeneration contract, anon-key client wiring, and RULES section 10 rule-36 agent-conduct guardrails.
