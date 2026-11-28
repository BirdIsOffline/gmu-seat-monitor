# Dashboard deployment and rollback

Deploy only the reviewed dashboard Worker. Git publication does not deploy it.
This procedure does not change ingestion, D1 schema, credentials, scheduling or alerts.

## Preflight and update

1. Verify an immutable reviewed commit, successful CI and local/remote source parity.
   Keep production mappings private; local Wrangler examples are not production config.
2. Verify the existing `DB` binding and `DASHBOARD_READ_TOKEN`. Record the current
   version, runtime settings and traffic assignment for rollback. Do not rotate tokens.
3. Preserve baseline counts/fingerprints for checks, observations and events.
   Normal ingestion may append rows during verification; keep raw evidence private.
4. Upload the exact reviewed `dashboard/worker.js` blob, preserving bindings,
   secrets and compatibility settings. Record the returned version before activation.
5. Activate it and verify 100% traffic. If acceptance is unclear, inspect status
   before another upload or activation.
6. Require authenticated HTTP 200, missing/invalid credentials 401 and served HTML
   matching the selected source. Evaluate configuration-generated HTML, not unevaluated
   template text; use explicit UTF-8 in local helpers.
7. Verify all seven cards, identities, legends, latest rows and chart series;
   IT 304 DL1 stays retired and six sections stay active. Check independent freshness,
   both ranges, missing data, nullable values, events/empty state and browser errors.
8. Compare baseline history, accounting for normal ingestion. Verify unchanged
   schema, ingestion deployment and unrelated settings. Observe natural monitoring;
   do not dispatch extra checks or insert synthetic records.

Use isolated fixtures for missing data, overlapping requests and event rendering.
Never place real tokens or private dashboard URLs in logs, screenshots or public evidence.

## Rollback

If required checks fail, reactivate the known-good version after verifying runtime
and binding compatibility. Repeat authentication, source and history checks.
Preserve the Worker and database; do not migrate or delete records to roll back a UI.
A rollback crossing an earlier token rotation must retain the current secret rather
than accidentally restoring obsolete access. Handle any credential exposure separately.
Keep the previous version and redacted verification record for recovery.
