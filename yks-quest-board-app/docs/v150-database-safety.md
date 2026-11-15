# v1.5.0 database safety

## M1

Target for development: `hswipswqulolcwqvcjvi` only. Production `jswgagzbetwviamiwcck` is not authorized for migration or deployment.

Preflight: class tables and RLS exist; private `action`, `detail`, `stats` functions are the v1.3.0 definitions plus the original privacy/history fixes. Sharing defaults are already false. Cron is available but not enabled; M1 does not enable it.

Run the output of `scripts/v150-migration.cjs` as one transaction. It saves application rows and previous function definitions to the existing server-only `ders_release_private.app_snapshots` table. Only a validation flag leaves that storage. Existing public/auth rows and all existing public policies are fingerprinted before and after, with any difference aborting the entire migration. No backups are exported to local files.

M1 adds private membership and connection periods with RLS and no client grants. Backfill retains only known intervals. Previously overwritten join/connection periods cannot be reconstructed; the code conservatively excludes unknown history. The class history and individual teacher history are still stored in their original tables.

Current class statistics use the current membership period intersected with recorded approved connection periods. A leave/rejoin starts fresh class statistics; existing class XP is not rewritten. Revoking the connection denies access immediately. Classmates' aggregates contain only consenting eligible contributors and need three contributors. Granular peer time-series and subject buckets are suppressed to prevent sparse-bucket differencing. Individual explicitly shared profile data still follows its separate name/exam/study consents.

## Recovery

If a preservation check fails, the transaction rolls back automatically. For a functional rollback after successful staging application: first revert the application commit, stop any v1.5.0 test activity, and inspect the snapshot's `_functions`. In a reviewed transaction restore the saved v1.3.0 `action`, `detail` and `stats` definitions and grants, remove the two period tracking triggers, and keep new private period tables and the snapshot for audit. Never restore old snapshots over newer user records. Do not copy staging data to production. No production recovery action has been executed.

Later milestones must add their own preflight, snapshot and verification evidence before staging application. Production requires separate approval after the complete preview is reviewed.
