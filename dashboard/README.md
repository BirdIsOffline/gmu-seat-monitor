# Authenticated historical dashboard

A separately deployed Worker reads D1 checks, observations and opening events.
It makes no GMU requests, sends no Bark messages and exposes no mutation routes.

## Authentication

The HTML shell is public. `/api/dashboard?range=24h` and `range=7d` require
`DASHBOARD_READ_TOKEN`, independent of ingestion. Missing/invalid credentials return
401; missing server configuration fails closed. The token stays in tab memory,
is cleared from the input and goes only to the same-origin HTTPS API. Reloading
requires reentry; tokens do not belong in URLs, persistent storage or screenshots.
The binding itself permits database access; fixed SELECTs enforce application
read-only behavior, not a database read-only principal.

## Identities and charts

Cards, legends and series derive from configuration and are independent by CRN.
The [seven configured identities](../README.md#section-identity-and-lifecycle) include
one active section (IT 341 DL1) and six retired sections. Retired history stays queryable; latest
snapshots can predate the chart window and are labelled history-only. Status is
current configuration, not a rewrite of past observations.

Both ranges include active and retired history. Queries return at most 16,000
chronological samples and 50 events. Seven identities at five-minute cadence
produce 14,112 seven-day samples, or 14,119 including both boundaries. More targets
need pagination or aggregation. Equal series can overlap without sharing identity.
Gaps over 15 minutes break chart segments; a lone sample has no connecting segment.
Times are browser-local and unknown unreserved counts remain unknown.

## Freshness and recorded coverage

Each active section's latest observation across all history contributes independently.
The aggregate uses the worst state/oldest age; retired records are excluded:

| State | Condition |
| --- | --- |
| Healthy | All active observations valid and at most 10 minutes old |
| Delayed / stale | Limiting age over 10–15 / over 15 minutes |
| No data | At least one active observation missing |
| Clock issue | Invalid active timestamp or more than two minutes ahead |
| Inactive | No active sections |

The browser ages status each minute but fetches on login, refresh or range change.
Only the latest request may update data or display errors. Coverage and success
summarize stored checks, not missing dispatches, notifications or registration.
Cadence uses only gaps within the selected window.

## Verification

All 35 dashboard tests passed in the [299-test CI result](../README.md#verified-results).
Live checks of the earlier six-active configuration passed authenticated 200, unauthorized 401, seven separate identities,
both ranges, six-section freshness, historical preservation and no JavaScript errors.
IT 304 DL2 gained real observations through natural monitoring and its connecting
segment was verified. Browser-only missing-data and out-of-order response/error
fixtures passed without production writes.

The single-target update also passed authenticated 200, unauthorized 401, both ranges,
IT 341-only freshness and preservation of the six retired histories.

No historical opening events existed: the live empty state and synthetic event
rendering passed, but live event-row rendering remains unverified. Run
`node --test dashboard/worker.test.mjs` offline; use the
[deployment runbook](DEPLOYMENT.md) for updates.
