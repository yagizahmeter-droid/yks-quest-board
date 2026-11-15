# v1.5.0 implementation ledger

Base verified 2026-11-15: production/main `2ea1d7a7013b32921f48852845b2bcfe06b70044` (v1.3.2); latest preview `65b2bc4a5a3bf078099c5258cd351ce69b404d72`; native base `293ae1c6894140f2b021b8c0fbf50acf854866b7`, identical candidate tree including optimistic feedback.

Work branch: `ders-v150-workspace`. Production deployment and production migration are prohibited for this task.

| Milestone | State | Remaining / evidence |
| --- | --- | --- |
| M1 correctness and privacy | verified in staging | Accepted-only denominator, private membership/connection spans, consent-only peer aggregates, real all-time range, selective/idempotent bulk approval with partial outcomes, terminal invite cleanup. 19 local PostgreSQL/security groups + 7 real staging/browser groups + 30 refresh regression scenarios passed. |
| M2 class architecture | verified in staging | Persistent keyed DOM, scoped/merged reads, lazy assignment details, bounded program/contribution/announcement/XP/event pages. 30 local DB/security groups, 30 refresh regression scenarios, targeted DOM/motion tests, 10 real staging/browser groups. 10/30/50/100-member benchmarks measured locally and in staging; see performance report. |
| M3 workspace | locally verified; staging blocked | Reused composer, independent student contexts, account drafts/revision conflicts, 57/43 adjustable history/real-preview split, same-node multiwindow layouts, drag/resize/snap/minimize/maximize, centered dock and 360px panels. Rapid interruption and reduced-motion checked. Broader theme/touch/load checks remain in M7. |
| M4 program tools | locally verified; staging blocked | Actual send review and per-recipient outcomes, idempotent partial retry, account templates/search/favorite/independent drafts/daily-date rebasing, real-history templates, acceptance vs progress and cancelled-program distinction, opt-out/24h reminders. Send/schedule IDs now survive refresh for the same draft and contents. |
| M5 analysis | locally verified; staging blocked | Shared validated week/month/year/custom/all dates, teacher-only comparisons with separate scopes/missing/partial exams, verified study distribution, audited contribution/correction history and non-punitive flags, reports/previous period/academic subject averages/CSV. PDF uses browser print-to-PDF; manual print dialog still needs checking. |
| M6 scheduling | local worker and browser flows verified; real Cron pending | Durable owner-only jobs, private server worker, recipient receipts, bounded retry, saved membership/connection-period checks, two-device conflicts and edit/cancel race protection. Local registration fixture is NOT real pg_cron. Native Cron activation and automatic closed-browser staging delivery remain unverified. |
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
- M2 migration `v150_m2_class_sections_guarded` applied only to staging; closed snapshot validation passed. A separate server-only staging benchmark helper rolls fixtures back before returning; independent check found zero benchmark accounts remaining. No production change.
- Latest M2 browser evidence: 10 real staging groups, fixed header/nav, open assignment/native dropdown, merged reads, search/focus and off-route query suppression. Targeted DOM test also preserves active motion face/pressed state/indicator. Chromium/WebKit touch regression passed for four themes at 360/390/430 px; not physical device tests.
- No v1.5.0 preview URL yet; full workspace and later milestones remain unfinished.

## 2026-11-16 continuation

- Latest complete local run: **76 PostgreSQL/security groups + 24 actual Chromium browser groups passed**. Auth is a local transport fixture; all data operations reach real PostgreSQL/RLS. This is not Supabase Auth staging verification.
- M3/M4/M5/M6 SQL preservation transactions run locally; no production writes. Build/syntax passed before latest scheduling UI; final build and regressions remain required.
- Staging M3 installation has expired four times at the plugin confirmation bridge despite the user's approval. Read-only checks show `teacher_workspace_drafts` is absent, and the migration log ends at M2/benchmark helper. Do not retry indefinitely or bypass `apply_migration` through `execute_sql` DDL. Finish independent code/testing and prepare a concrete guarded staging bundle if the bridge remains unavailable.
- Remote M1/M2 tests/benchmarks stay valid. No remote M3–M6 migration or v1.5.0 full preview deployment has succeeded.
- Historical task progress is explicitly the **current progress of programs belonging to the chosen date period**, not an invented retrospective snapshot; study/exam data use actual scoped event dates. This limitation appears in the report itself.
- Remaining: M7 action center/reordering, admin sandbox adapter, expanded theme/mobile/motion/privacy/reliability checks; real staging M3–M6/Cron/Auth verification; complete preview and honest final report. Production remains prohibited.
