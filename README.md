# GMU Seat Monitor

[![CI](https://github.com/BirdIsOffline/gmu-seat-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BirdIsOffline/gmu-seat-monitor/actions/workflows/ci.yml)

Read-only course availability monitoring with reservation-aware iPhone alerts and
an authenticated history dashboard. The Python monitor checks exact public catalog
sections, compares observations and sends Bark alerts when candidate seats increase.
An external dispatcher invokes GitHub Actions every five minutes, best-effort.
Cloudflare Workers store sanitized history in D1 and serve the dashboard.

## Architecture

[System diagram](docs/SYSTEM_DIAGRAM.md) · [Design decisions](docs/ARCHITECTURE.md)

| Component | Purpose |
| --- | --- |
| Python monitor and health runner | Section matching, reservations, alerts and lookup health |
| GitHub Actions | Permission gate, cached comparison state, separate history submission and offline CI |
| Ingestion Worker and D1 | Authentication, validation, atomic history storage and chronological events |
| Dashboard Worker | Authenticated cards, charts, freshness and recorded coverage |

Stack: Python 3.12, Requests, SQLite, JavaScript, Node.js 24, GitHub Actions,
Cloudflare Workers/D1, Miniflare/workerd and Bark. The optional persistent outbox
and local SQLite analytics are tested libraries, not the deployed storage path.

## Section identity and lifecycle

The updated configuration monitors only IT 341 DL1 in Spring 2027 (`202710`). The other six sections are retired and retain their history. The single-target monitor and dashboard are deployed and verified.

| Section | CRN | Status |
| --- | --- | --- |
| IT 304 DL1 | 17582 | Retired; history retained |
| IT 341 DL1 | 17593 | Active |
| IT 342 DL1 | 17596 | Retired; history retained |
| IT 343 DL1 | 17599 | Retired; history retained |
| IT 343 DL2 | 20981 | Retired; history retained |
| IT 343 DL3 | 21051 | Retired; history retained |
| IT 304 DL2 | 21146 | Retired; history retained |

Matching includes term, subject, number, section and CRN. State/dashboard identities
use CRNs; history uses `(term, crn)`. Sections never share baselines or alerts just
because their course numbers match. Retirement stops polling and notifications
without removing history. [Lifecycle changes](docs/TERM_LIFECYCLE.md) are explicit.

## Alerts and dashboard

Reserved-only seats do not trigger alerts. Known unreserved counts are capped by
total availability; absent reservation metadata remains uncertain. Conflicting or
unparseable restrictions suppress actionable alerts. Increases notify; unchanged
or decreasing counts remain silent while comparison state survives. Notifications
identify section and CRN and use `sound=alarm`, `call=1`, `level=critical`, `volume=10`.

The dashboard has seven independent identities in 24-hour and seven-day views.
Healthy aggregate freshness requires a recent valid IT 341 DL1 observation.
Retired history is excluded. Charts are bounded to 16,000 samples and
50 events; unknown counts remain unknown.

## Dashboard preview

[![Synthetic dashboard preview](docs/assets/dashboard-synthetic.png)](docs/assets/dashboard-synthetic.png)

*Local synthetic observations and events using the earlier six-identity
configuration; no production history or live monitoring.*

## Verified results

[Main CI run 50425937277](https://github.com/BirdIsOffline/gmu-seat-monitor/actions/runs/50425937277)
passed **299 tests, zero failures or skips**: 234 Python, 30 Worker/D1 integration
and 35 dashboard tests. The deployed seven-identity dashboard passed authentication,
both ranges, six-section freshness and baseline-history preservation checks.
After the retirement update, natural monitoring passed one active check and ingested history. The dashboard verified both ranges, IT 341 freshness and exact preservation of 46,670 baseline observations.

A controlled Bark alarm test rang for about 20 seconds. This tested playback,
not a genuine seat opening. Live event-row rendering remains unverified because
no historical events existed; synthetic rendering and the live empty state passed.
See [dashboard verification](dashboard/README.md#verification).

## Run offline

Use Python 3.12, Node.js 24 and Linux/POSIX for the full suite:

```bash
python -m pip install --require-hashes -r requirements.txt
npm ci --prefix cloudflare
python -m unittest discover -s tests -v
npm test --prefix cloudflare
node --test dashboard/worker.test.mjs
```

Tests use mocks and disposable local databases, not GMU, Bark or hosted Cloudflare.
Installation accesses package registries. [Local demos](docs/LOCAL_DEMO.md) cover
Windows support and synthetic examples.

## Operating limits

Polling requires permission and `GMU_POLLING_APPROVED`. Brief openings can be
missed; lost cache state can allow repeat alerts. Counts do not establish
registration eligibility, and the monitor never signs into student accounts or
registers for classes. Phone playback depends on Bark and iOS settings.

History can be lost before an ephemeral runner receives a D1 acknowledgement.
There is no automatic pruning or production recovery guarantee. The dashboard
is single-term. A Git push deploys neither Worker.

[Operations](CLOUD_SETUP.md) · [History recovery](docs/CLOUDFLARE_DURABLE_HISTORY.md) ·
[Security](SECURITY.md) · [Limitations](docs/ROADMAP.md)
