# Local SQLite history reference

`seat_history.py` uses Python's built-in SQLite for local analytics and independent
Worker parity tests. Its validation types support capture, but production storage
is Worker/D1, not an Actions SQLite file.

## Data and transactions

`checks` stores caller ID, execution time, duration, status, fixed error category
and request hash. `observations` links each check to term/CRN identity, counts,
classification and timestamp. `opening_events` links a current observation to its
predecessor and increased candidate count. Foreign keys, unique check/course keys,
indexes and parameterized queries support these relationships.

`SeatHistory(path).initialize()` creates the schema. `record_check` and
`record_failure` take original IDs/times and completed facts. Successful checks
need observations; failed checks may contain successful partial rows. Exact retries
return the existing ID, conflicting reuse fails. `BEGIN IMMEDIATE` commits the
whole check/events atomically with a five-second busy timeout and no silent retry.

Unlike D1 schema 0002, this local model requires increasing times per term/CRN.
Different IDs at the same time, backdated input or changed identity are rejected.
Sort local imports first. Local and HTTP hashes are not interchangeable; the
local schema has no general migration framework.

## Reservation semantics and analytics

The library shares conservative candidate calculation: full/reserved-only/ambiguous
restrictions yield zero, positive unreserved is capped by total, absent metadata
permits uncertain availability. Missing totals remain unknown and break event
inference. Invalid typed counts are rejected. The first historical observation
has no event even if seats are already available; live cold-start alerts differ.
A later increase creates one event, not one event per seat.

`statistics()`, `latest()`, `history()`, `opening_events()` and `openings_by_day()`
provide local queries. Daily aggregates use UTC detection date and retain sampled
days with no events; unsampled days are absent. They measure recorded coverage,
not phone delivery, exact opening times or future availability. Daily analytics
are optional local functionality, not a deployed dashboard feature.

Run `python demo_history.py` for a temporary synthetic database, or use the
[local tests](LOCAL_DEMO.md). Real databases are unencrypted and must stay private.
Do not store personal data, raw responses or arbitrary exception messages. Persistent
use needs explicit schema upgrades, access controls, retention and tested backups.
