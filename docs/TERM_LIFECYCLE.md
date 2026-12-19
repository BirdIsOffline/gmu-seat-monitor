# Course lifecycle and term changes

The [current configuration](../README.md#section-identity-and-lifecycle) has one active
Spring 2027 section (IT 341 DL1) and six retired sections. Monitor/dashboard status parity is tested.
Retirement stops polling/alerts, preserves state and history, and excludes retired
records from active freshness. No section retires automatically.

## Retirement and pause

Change status in both configurations, test active lookup/health rules, retained
history and freshness, then publish through the protected PR procedure. Deploy
dashboard presentation separately. Reactivation reuses state; openings missed while
retired cannot be reconstructed. Delayed original historical submissions remain valid.

To pause all requests, stop dispatch and set `GMU_POLLING_APPROVED=false` or disable
the workflow. Inspect remaining runs and preserve state/database contents.

## Another term and archives

Multi-term monitoring is not implemented. D1 uses `(term, crn)`, but comparison
state is CRN-only and dashboard queries lack term filters. Reused CRNs could mix
baselines/history unless the components are extended or isolated together.

Before another term, obtain polling permission, configure exact identities, separate
comparison state and add term-filtered queries. Preserve original rows/replay IDs;
do not relabel existing history. Test reused CRNs, cold starts, invalid terms,
multiple sections, statuses and reservations. Review backups and rollback before
releasing monitor/dashboard independently.

Archives need private storage and preserved identities. Retention must preserve
comparison/event baselines and a tested restore path; see
[D1 recovery](CLOUDFLARE_DURABLE_HISTORY.md#failures-and-recovery).
