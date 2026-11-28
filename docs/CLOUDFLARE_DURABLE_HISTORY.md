# D1 history storage and recovery

The deployed ingestion Worker stores sanitized checks, observations and chronological
events in one D1 transaction. It sends no notifications and needs no pending inbox,
scheduled processor or persistent application host. The [HTTP protocol](CLOUD_HISTORY.md)
and [runner handoff](LIVE_HISTORY_ADAPTER.md) define the surrounding boundaries.

## Transactions and delayed observations

Capture assigns a UUID4 and UTC cycle-start timestamp once. The Worker validates
and hashes the public facts, then one `DB.batch()` upserts the check and inserts
observations. Triggers enforce identity, timestamp and immutability constraints and
repair adjacent events. Receipt means the whole transaction committed; a response
lost afterward is unconfirmed, not proof of failure. Identical facts deduplicate;
changed facts under the same UUID conflict.

First receipt time is stored separately from sample time; legacy unknown receipt
times remain null. New observation IDs are UUID5 using check UUID4 and `term:crn`;
legacy UUID4 mappings must survive exports. SHA-1 here constructs identity, not
authentication. Integer row/event IDs are local to a database.

Inserting sample `x` between `p` and `n` replaces edge `p → n` with `p → x` and
`x → n`. Only increases in comparable candidate counts create opening events.
Unknown totals interrupt inference; reserved-only increases are excluded. A delayed
sample can split or remove an earlier inferred event without changing original
observations. Events describe sampled history, never instructions to notify Bark.
Use observation UUIDs for durable event identity, not integer event IDs.

Distinct checks at the same timestamp for one term/CRN conflict. Changing that
identity's subject, number or section also conflicts. One bad row rolls back the
whole batch. There is no lateness cutoff; indexed neighbor lookups bound repair
work. Do not fabricate timestamps or UUIDs to bypass conflicts.

## Bounds and capacity

The protocol permits 64 KiB and 50 observations per check. Bulk insertion uses two
D1 API statements; each observation changes at most three event edges. This does
not guarantee every batch fits account CPU limits.

Six active targets at five-minute cadence imply up to 288 checks and 1,728
observations daily: 2,016 base rows before events, indexes and repair work. This is
not a billable-write estimate. Storage grows without automatic pruning. Monitor
CPU, row reads/writes, receipt age, lag, failures and active-course gaps against
[Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and
[D1 limits/pricing](https://developers.cloudflare.com/d1/platform/limits/).

## Failures and recovery

A storage, constraint or projection error rolls back receipt too. Retry surviving
original UUID/body after resolving the failure; do not repeat catalog lookups.
D1 cannot recover facts lost before receipt, missed dispatches or failed lookups.
A restored destination may lack acknowledged rows, so local receipts can overstate
its contents. No production RPO/RTO has been established.

Pause historical writers and preserve the database, migration ledger, matching
Worker and original bodies/exports. Restore into an isolated target, replay retained
facts, then verify identities, UUID mappings, timestamps, gaps, statuses and events
before cutover. Replaying in order reduces repair work. Never regenerate missing
IDs or pretend a present lookup is a historical sample.

## Migration compatibility

`0001_history.sql` used strict append ordering. `0002_ordered_timeline.sql` adds
receipt time, observation UUIDs, chronological uniqueness and neighbor-repair triggers
while preserving accepted facts and replay IDs. It introduces no pending tables.
Do not edit applied migrations. Test populated upgrades, conflicts and recovery
before a future coordinated schema/Worker change.

An older Worker is not safe against the new schema: it omits UUIDs and assumes
strict ordering. Prefer a forward fix or restore a matched snapshot/code pair on
an isolated target. Keep newly accepted facts. Submission can remain paused while
ordinary monitoring continues. Local integration tests do not establish production
restore guarantees; see [local validation](LOCAL_DEMO.md).
