<a name="idtop"></a>

TVI-CAMS (TESDA Compliance Manager) repository wiki: how the system is built and where each kind of change belongs. Start with **[1 Quickstart and Change Routing](01-Quickstart-and-Change-Routing)**.

## Contents

**[1 Quickstart and Change Routing](01-Quickstart-and-Change-Routing)**: First stop before changing TVI-CAMS: what the system is and where the official-systems copy boundary lies, the doc-reading order and the full ADR precedence chain, the invariants that gate every change and their enforcement levels, the exact verification loop, the pending-vs-applied schema trap, and a task → page routing table over the fixed four-page set.

**[2 Architecture Overview](02-Architecture-Overview)**: The TVI-CAMS map — stack and runtime, the proxy.ts → (dashboard) layout gate → requireAuthenticatedUser() → anon-key client → RLS auth chain with each layer's failure mode, the /t/&lt;tenantCode&gt; selection-vs-authorization split, trusted vs. presentation role, the lint-enforced app → modules → shared → lib/supabase import model, a one-line-per-module catalog, docs/ADR precedence and the build/run/test loop. Auth-chain and catalog rows are activity-refreshed on spawn; reports has no data/ layer and neither dashboard layout owns a KPI row.

**[3 Supabase Data Model and RLS Policies](03-Supabase-Data-Model-and-RLS-Policies)**: Reference for the TVI-CAMS Supabase schema — the applied 26 tables / 55 foreign keys / eight enums, the one still-unrecorded migration file (the provisional ADR-008 deadline), the T2MIS terminal-report migration and the piecemeal apply whose record was inserted by hand, the #230 repo-vs-database drift and its three reconciliations, .gitignore as the second source of schema truth, the app_private RLS helper chain and per-table policy map, the ADR-007 dropout columns, storage policies for the private compliance-evidence bucket, the ADR-006 school/platform-admin boundary, the hand-maintained database.types.ts and its regeneration contract, anon-key client wiring, and RULES section 10 rule-36 agent-conduct guardrails.

**[4 Module Boundaries and the Data Layer Pattern](04-Module-Boundaries-and-the-Data-Layer-Pattern)**: How TVI-CAMS groups code into app/, modules/&lt;domain&gt;/{data,domain,ui}, shared/, and lib/supabase/ — the lint-enforced import direction and never edges (rules 7–10), each module's private data/ surface, the fetch → map → derive contract and its write-side form (fetch existing rows → reconcile on ULI → explicit insert/update), the discriminated snapshot union every data-driven screen maps onto with its mandated guard order, the total-enum forcing function, and the ULI-only-key consequence of tenant-scoped learner rows.

<details>
<summary><a href="01-Quickstart-and-Change-Routing">1 Quickstart and Change Routing</a></summary>

&emsp;[1.1 What TVI-CAMS is](01-Quickstart-and-Change-Routing#11-what-tvi-cams-is)<br>
&emsp;[1.2 Run it locally](01-Quickstart-and-Change-Routing#12-run-it-locally)<br>
&emsp;[1.3 Read the docs in this order](01-Quickstart-and-Change-Routing#13-read-the-docs-in-this-order)<br>
&emsp;&emsp;[1.3.1 ADR precedence](01-Quickstart-and-Change-Routing#131-adr-precedence)<br>
&emsp;[1.4 The fixed four-page wiki](01-Quickstart-and-Change-Routing#14-the-fixed-four-page-wiki)<br>
&emsp;[1.5 Invariants that gate every change](01-Quickstart-and-Change-Routing#15-invariants-that-gate-every-change)<br>
&emsp;[1.6 Verification loop](01-Quickstart-and-Change-Routing#16-verification-loop)<br>
&emsp;[1.7 Durable substrate facts a change must account for](01-Quickstart-and-Change-Routing#17-durable-substrate-facts-a-change-must-account-for)<br>
&emsp;[1.8 Task → page routing](01-Quickstart-and-Change-Routing#18-task--page-routing)<br>
&emsp;[1.9 Related pages](01-Quickstart-and-Change-Routing#19-related-pages)<br>
</details>

<details>
<summary><a href="02-Architecture-Overview">2 Architecture Overview</a></summary>

&emsp;[2.1 Stack and runtime](02-Architecture-Overview#21-stack-and-runtime)<br>
&emsp;[2.2 The auth chain](02-Architecture-Overview#22-the-auth-chain)<br>
&emsp;[2.3 Scoped routing — /t/&lt;tenantCode&gt;](02-Architecture-Overview#23-scoped-routing--ttenantcode)<br>
&emsp;[2.4 Role: trusted authority vs. presentation](02-Architecture-Overview#24-role-trusted-authority-vs-presentation)<br>
&emsp;[2.5 The four-layer import model](02-Architecture-Overview#25-the-four-layer-import-model)<br>
&emsp;[2.6 Module catalog](02-Architecture-Overview#26-module-catalog)<br>
&emsp;[2.7 Docs precedence and the ADR chain](02-Architecture-Overview#27-docs-precedence-and-the-adr-chain)<br>
&emsp;[2.8 Build, run, and test](02-Architecture-Overview#28-build-run-and-test)<br>
&emsp;[2.9 Design material — do-not-edit zones](02-Architecture-Overview#29-design-material--do-not-edit-zones)<br>
&emsp;[2.10 Related pages](02-Architecture-Overview#210-related-pages)<br>
</details>

<details>
<summary><a href="03-Supabase-Data-Model-and-RLS-Policies">3 Supabase Data Model and RLS Policies</a></summary>

&emsp;[3.1 Migration history](03-Supabase-Data-Model-and-RLS-Policies#31-migration-history)<br>
&emsp;[3.2 Core tables](03.02-Supabase-Data-Model-and-RLS-Policies#32-core-tables)<br>
&emsp;&emsp;[3.2.1 Table catalog](03.02-Supabase-Data-Model-and-RLS-Policies#321-table-catalog)<br>
&emsp;&emsp;[3.2.2 The enums](03.02-Supabase-Data-Model-and-RLS-Policies#322-the-enums)<br>
&emsp;&emsp;[3.2.3 Triggers](03.02-Supabase-Data-Model-and-RLS-Policies#323-triggers)<br>
&emsp;[3.3 School registry and platform admin (ADR-006)](03.03-Supabase-Data-Model-and-RLS-Policies#33-school-registry-and-platform-admin-adr-006)<br>
&emsp;[3.4 The ADR-001 billing domain (row 8)](03.04-Supabase-Data-Model-and-RLS-Policies#34-the-adr-001-billing-domain-row-8)<br>
&emsp;&emsp;[3.4.1 The ULI key: what is not unique](03.04-Supabase-Data-Model-and-RLS-Policies#341-the-uli-key-what-is-not-unique)<br>
&emsp;&emsp;[3.4.2 Three deliberate non-changes, recorded in the header as load-bearing decisions](03.04-Supabase-Data-Model-and-RLS-Policies#342-three-deliberate-non-changes-recorded-in-the-header-as-load-bearing-decisions)<br>
&emsp;[3.5 The RLS decision machinery](03.05-Supabase-Data-Model-and-RLS-Policies#35-the-rls-decision-machinery)<br>
&emsp;[3.6 Per-table policy map](03.05-Supabase-Data-Model-and-RLS-Policies#36-per-table-policy-map)<br>
&emsp;[3.7 Storage policies](03.05-Supabase-Data-Model-and-RLS-Policies#37-storage-policies)<br>
&emsp;[3.8 Profile provisioning and user administration](03.05-Supabase-Data-Model-and-RLS-Policies#38-profile-provisioning-and-user-administration)<br>
&emsp;[3.9 Dev-only seeds](03.09-Supabase-Data-Model-and-RLS-Policies#39-dev-only-seeds)<br>
&emsp;[3.10 The database types regeneration contract](03.09-Supabase-Data-Model-and-RLS-Policies#310-the-database-types-regeneration-contract)<br>
&emsp;[3.11 Client wiring and the anon-key pattern](03.09-Supabase-Data-Model-and-RLS-Policies#311-client-wiring-and-the-anon-key-pattern)<br>
&emsp;&emsp;[3.11.1 Failure semantics](03.09-Supabase-Data-Model-and-RLS-Policies#3111-failure-semantics)<br>
&emsp;[3.12 Operations and agent constraints (RULES §10)](03.09-Supabase-Data-Model-and-RLS-Policies#312-operations-and-agent-constraints-rules-10)<br>
&emsp;[3.13 Related pages](03.09-Supabase-Data-Model-and-RLS-Policies#313-related-pages)<br>
</details>

<details>
<summary><a href="04-Module-Boundaries-and-the-Data-Layer-Pattern">4 Module Boundaries and the Data Layer Pattern</a></summary>

&emsp;[4.1 Layer model](04-Module-Boundaries-and-the-Data-Layer-Pattern#41-layer-model)<br>
&emsp;[4.2 The four zones](04-Module-Boundaries-and-the-Data-Layer-Pattern#42-the-four-zones)<br>
&emsp;[4.3 The layer rules in detail](04-Module-Boundaries-and-the-Data-Layer-Pattern#43-the-layer-rules-in-detail)<br>
&emsp;&emsp;[4.3.1 data/ — the fetch layer and the raw-type boundary](04-Module-Boundaries-and-the-Data-Layer-Pattern#431-data--the-fetch-layer-and-the-raw-type-boundary)<br>
&emsp;&emsp;[4.3.2 domain/ — pure rules, the only cross-module surface](04-Module-Boundaries-and-the-Data-Layer-Pattern#432-domain--pure-rules-the-only-cross-module-surface)<br>
&emsp;&emsp;[4.3.3 ui/ — components that know their domain](04-Module-Boundaries-and-the-Data-Layer-Pattern#433-ui--components-that-know-their-domain)<br>
&emsp;&emsp;[4.3.4 shared/ — leaf level, never module-aware](04-Module-Boundaries-and-the-Data-Layer-Pattern#434-shared--leaf-level-never-module-aware)<br>
&emsp;[4.4 The never edges](04-Module-Boundaries-and-the-Data-Layer-Pattern#44-the-never-edges)<br>
&emsp;[4.5 The snapshot union: ok | sync-failed | unconfigured (plus no-tenant-access)](04-Module-Boundaries-and-the-Data-Layer-Pattern#45-the-snapshot-union-ok--sync-failed--unconfigured-plus-no-tenant-access)<br>
&emsp;&emsp;[4.5.1 Guard ordering](04-Module-Boundaries-and-the-Data-Layer-Pattern#451-guard-ordering)<br>
&emsp;&emsp;[4.5.2 Verify before display](04-Module-Boundaries-and-the-Data-Layer-Pattern#452-verify-before-display)<br>
&emsp;[4.6 The freshness pair](04-Module-Boundaries-and-the-Data-Layer-Pattern#46-the-freshness-pair)<br>
&emsp;[4.7 Writing data: discriminated result unions](04-Module-Boundaries-and-the-Data-Layer-Pattern#47-writing-data-discriminated-result-unions)<br>
&emsp;&emsp;[4.7.1 The import write path, in full](04-Module-Boundaries-and-the-Data-Layer-Pattern#471-the-import-write-path-in-full)<br>
&emsp;[4.8 The enum bridge](04-Module-Boundaries-and-the-Data-Layer-Pattern#48-the-enum-bridge)<br>
&emsp;[4.9 ULI is a key by value, not by row](04-Module-Boundaries-and-the-Data-Layer-Pattern#49-uli-is-a-key-by-value-not-by-row)<br>
&emsp;[4.10 The reference implementation](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#410-the-reference-implementation)<br>
&emsp;[4.11 Two loading routes, and why the roster is separate](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#411-two-loading-routes-and-why-the-roster-is-separate)<br>
&emsp;[4.12 Testing the pattern](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#412-testing-the-pattern)<br>
&emsp;[4.13 Extending the pattern](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#413-extending-the-pattern)<br>
&emsp;[4.14 Failure modes recap](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#414-failure-modes-recap)<br>
&emsp;[4.15 Related](04.10-Module-Boundaries-and-the-Data-Layer-Pattern#415-related)<br>
</details>

## About this wiki

Every page is generated from [`openwiki/`](https://github.com/shuakyle21/tesda-compliance-manager/tree/main/openwiki) by [`.github/scripts/sync-github-wiki.mjs`](https://github.com/shuakyle21/tesda-compliance-manager/blob/main/.github/scripts/sync-github-wiki.mjs). Headings are numbered chapter.section.division, and a chapter longer than 4000 words continues on a page numbered by the section it starts at (for example `03.05`). Use the sidebar to move between pages.

**[Back to top](#idtop)**
