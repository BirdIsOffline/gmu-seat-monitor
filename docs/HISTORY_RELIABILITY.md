# Optional persistent POSIX outbox

`history_outbox.py` is a tested library, **not deployed on Actions**. Production
uses the temporary [handoff](LIVE_HISTORY_ADAPTER.md). This queue needs persistent
private SQLite storage, POSIX locking/fsync, one owner and supervised delivery.
Recreating it per ephemeral runner does not provide cross-run recovery.

## Ordering and receipts

Prepare each completed check once with its original UUID4, UTC time and sanitized
facts. `enqueue` validates and commits immutable bytes, hash and course keys.
Exact re-enqueue is a no-op even after delivery; changed UUID contents fail.
`ENQUEUED` means local commit, not remote acceptance.

Pending records are time-ordered. The earliest unresolved record blocks later
records sharing a term/CRN, including through multi-course batches; independent
courses can progress. Equal times for the same course are ambiguous. Retirement
does not discard queued history.

A nonblocking `flock` covers enqueue/drain and HTTP, without an expiring lease.
Contention returns `OUTBOX_BUSY`; ordinary monitoring should not wait for it.
Before HTTP, attempt count, retry time and a per-course attempted frontier commit.
New older input at/below that frontier is rejected as `OUTBOX_LATE_RECORD`, even
though current direct D1 ingestion accepts delayed facts. Original bodies remain
retryable. All writers must use one queue authority; aliases, clones or unsupported
shared storage can invalidate ordering.

Only a matching `INGESTED` acknowledgement records delivery. A lost response or
receipt leaves original bytes pending for idempotent retry. No pruning is implemented.

## Failures and local use

Transport, acknowledgement and 408/429/5xx failures retain pending bodies with
60, 120, 240… second backoff capped at 3,600. Permanent HTTP failures block affected
courses for diagnosis. Unexpected client errors stay pending with a fixed category.
A drain attempts up to `--limit` records, default 20, once each; it never sleeps
through backoff. Pending/blocked records produce a nonzero outcome separate from
monitoring health. Inactivity timeouts alone require an independent bounded consumer.

Local `init`, `enqueue`, `status` and `retry` commands perform no network calls;
`drain` needs explicit client configuration and the history gate. Check
`python history_outbox.py --help` before using local fixtures. Never recover history
from fresh lookups, new UUIDs or comparison state.

## Recovery boundaries

Stop the owner before copying the database, sidecars and lock-related state.
Preserve bodies, receipts and frontiers. Disk loss, corruption or death before
local commit can lose facts; never silently recreate or drop pending rows.

After destination restore, a local delivered receipt may refer to a missing remote
row. Preserve the original queue, then build a new isolated replay queue from all
retained bodies—including delivered ones—in time order. Re-enqueueing into the
original queue is intentionally a no-op. Verify restored identities, rows/events
and pending/blocked state before any cutover. Do not edit frontiers to admit old
records or assume older strict-order Workers support current delayed replay.

No persistent host or production recovery objective is supplied. Tests cover locks,
interruption, conflicts and replay on disposable local storage; see
[local validation](LOCAL_DEMO.md) and [D1 recovery](CLOUDFLARE_DURABLE_HISTORY.md#failures-and-recovery).
