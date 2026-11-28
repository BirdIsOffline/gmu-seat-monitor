# Structured observation handoff

This is the deployed capture/submission path, not the optional persistent outbox.
Completed lookups supply facts directly; history is not reconstructed from cached
state or health logs. Capture and submission have separate default-off gates.

## Capture and files

One cycle creates one UUID4 and UTC cycle-start timestamp before term discovery.
Every observation shares that time; it is not an exact opening or lookup-completion
time. Duration uses a monotonic clock. After each course's Bark decision and state
save, capture copies the successful result before the normal pause, adding no
catalog request. Failed lookups create no invented rows.

Any lookup failure marks the check failed while retaining successful partial rows.
Capture preparation errors use a fixed category and do not replace alert decisions,
state persistence or health. Counts and identities are sanitized; raw reservation
text, personal fields, responses and arbitrary errors are excluded. Invalid totals
become unknown, not zero.

Each private UUID directory contains:

| File | Meaning |
| --- | --- |
| `owner.lock` | POSIX owner lock during production/submission; never unlink a live lock |
| `pending.json` | Atomic/fsynced checkpoint; never sent |
| `check.json` | Once-sealed original request bytes; never rewritten |
| `receipt.sha256` | Destination/body-scoped acknowledgement digest, no token or URL |

Until normal finalization the checkpoint is failed with `CHECK_FAILED`. A submitter
must acquire the producer's lock nonblockingly, validate UUID/directory agreement
and seal the checkpoint before sending. Interruption can leave completed partial
facts; it does not justify inventing final duration or successful missing courses.
A death before checkpoint publication can lose a lookup even after its alert/state
work completed. Slow capture can delay the next section.

## Submission and deadlines

The independent HTTP process has a default 20-second total deadline, configurable
only within `(0, 45]`. It covers imports, filesystem work, DNS, transport, retries
and backoff. The supervisor kills/reaps it on deadline or interruption; a separate
POSIX timer limits an orphan if the supervisor dies. Three attempts use 2/4-second
connection/read timeouts. A trickling response cannot evade the overall deadline.
At most 50 check directories are processed, stopping at the first unsuccessful one.

A matching `INGESTED` UUID confirms commit. Missing receipts trigger identical-byte
retry, not another catalog check or Bark call. Receipts include destination scope,
so changing endpoints cannot falsely skip a check. Rerunning monitoring creates a
new original check, not a historical-delivery retry.

## Separate outcomes and privacy

The submitter writes fixed codes/counts and a separate Actions summary. It never
changes `run_health.json`; history failure uses a nonzero process exit but the
workflow keeps it separate with `continue-on-error: true`. `INGESTED` can describe
a successfully stored failed check, not successful monitoring. Timeout, interruption
or lost acknowledgement is unconfirmed: D1 may already contain facts even if
reported counts are zero. Runner termination can prevent any report.

Only submission receives the production token, never in arguments, files or bodies.
The client rejects redirects, URL credentials/query strings, non-HTTPS destinations
and ambient proxy/netrc authentication. Explicit local HTTP is loopback-only.
There is no staging fallback, artifact upload or history in the alert-state cache.

**Delivery is not lossless.** Temporary Actions storage can disappear with unsent
facts, and cancellation can skip submission. Preserve surviving sealed bodies for
replay. Gates and endpoint settings are in [operations](../CLOUD_SETUP.md);
[D1](CLOUDFLARE_DURABLE_HISTORY.md) retains only committed facts. A durable source
independent of the runner would be needed for stronger guarantees.
