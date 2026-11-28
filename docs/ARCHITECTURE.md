# Architecture and decisions

The [system diagram](SYSTEM_DIAGRAM.md) shows deployed components. A five-minute
external dispatcher starts gated GitHub Actions monitoring. Exact term/subject/number/
section/CRN matching prevents sections sharing a course number from sharing state.
Comparison state is cached by CRN; durable history uses `(term, crn)`.

For each successful lookup, alerts and state saving occur before optional capture.
The health runner supervises monitoring. A separate process sends sanitized immutable
checks to the ingestion Worker; D1 stores facts and repairs chronological events
atomically. The dashboard reads that history through independent authentication.

## Reservation and state rules

Live alerts and capture share parsing. Recognized counts must agree and stay within
0–1,000,000. Explicit unreserved availability is capped by total; reserved-only
seats are non-actionable. Absent metadata permits uncertain candidates, while
ambiguous/unparseable restrictions suppress them. Worker validation remains independent.

State must be a JSON object. Valid active and retired entries survive loading;
missing, unreadable, non-object or malformed per-course state has no previous
candidate count. Cold starts can notify on already-visible availability. This cache
is not durable history or proof a seat just opened.

## Failure boundaries

| Event | Consequence |
| --- | --- |
| Failed lookup | No invented observation; partial successful rows remain distinguishable |
| Missed/delayed dispatch | Gaps and brief openings cannot be reconstructed |
| Bark error | No automatic retry; lookup health does not prove delivery |
| Runner lost before acknowledgement | Original observations may be lost |
| Lost acknowledgement after commit | Identical UUID/body retry deduplicates effects |
| Delayed historical sample | Adjacent events repaired without phone notifications |
| Invalid identity, tied timestamp or conflicting UUID | Entire history batch rejected |
| Missing active observation | Dashboard freshness remains incomplete |

Direct D1 ingestion avoids a pending inbox/processor without claiming durable capture
before receipt. The [optional persistent outbox](HISTORY_RELIABILITY.md) needs surviving
POSIX storage and is not deployed. The single-term cache/UI must be extended or
isolated before CRNs are reused in another term. See [lifecycle](TERM_LIFECYCLE.md).
