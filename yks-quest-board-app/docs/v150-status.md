# v1.5.0 implementation ledger

Base verified 2026-11-15: production/main `2ea1d7a7013b32921f48852845b2bcfe06b70044` (v1.3.2); latest preview `65b2bc4a5a3bf078099c5258cd351ce69b404d72`; native base `293ae1c6894140f2b021b8c0fbf50acf854866b7`, identical candidate tree including optimistic feedback.

Work branch: `ders-v150-workspace`. Production deployment and production migration are prohibited for this task.

| Milestone | State | Remaining / evidence |
| --- | --- | --- |
| M1 correctness and privacy | verified in staging | Accepted-only denominator, private membership/connection spans, consent-only peer aggregates, real all-time range, selective/idempotent bulk approval with partial outcomes, terminal invite cleanup. 19 local PostgreSQL/security groups + 7 real staging/browser groups + 30 refresh regression scenarios passed. |
| M2 class architecture | in progress | Persistent DOM, demand-driven/paginated loading; measure 10/30/50/100 synthetic members. |
| M3 workspace | not started | Independent student contexts, split composer/history, window manager, layouts, dock, mobile. Reuse existing composer. |
| M4 program tools | not started | Send validation/preview/outcomes, account templates, acceptance panel and respectful reminders. |
| M5 analysis | not started | Validated periods, comparisons, contribution audit, weekly reports/export. |
| M6 scheduling | not started | Authenticated ownership, server worker, idempotent per-recipient dispatch, edit/cancel race protection; verify Cron availability. |
| M7 integration | not started | Action center, admin sandbox adapter, themes/motion, RLS, browsers/mobile/PWA, preview and final report. |

## Safety and verification

- Only isolated staging `hswipswqulolcwqvcjvi` and synthetic accounts may be mutated.
- Production `jswgagzbetwviamiwcck` stays unchanged.
- Existing board JSON, XP ledger, histories and connection records must not be rewritten by migrations.
- Additive membership/connection interval history cannot reconstruct previously lost intervals; historical uncertainty must be reported and handled conservatively.
- New migrations: inspect schema, keep a server-only schema/data preservation snapshot and rollback instructions, test locally before staging.
- Never claim mocks as real database integration or emulation as a physical device test.

## Verification log

- Initial Git state clean; production and preview refs verified through GitHub.
- Staging schema inspected read-only. Existing class defaults for sharing are already false.
- M1 migration `v150_m1_class_correctness_guarded` applied only to staging; server-only snapshot validated and period table client access denied. Production untouched; no v1.5.0 preview deployment yet.
- M1 syntax and production build checks passed. Real browser checks used desktop Chromium and a 360px viewport (emulation, not a physical phone).
