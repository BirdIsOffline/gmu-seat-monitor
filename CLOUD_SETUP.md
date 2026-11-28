# Deployment and operations

Live monitoring and history ingestion are deployed; Worker updates remain manual.
Checked-in Wrangler examples are local-only, not production resource mappings.

## Configuration boundaries

| Setting | Location / purpose |
| --- | --- |
| `GMU_POLLING_APPROVED` | Repository variable; literal `true` permits polling |
| `BARK_DEVICE_KEY` | Actions secret for notifications |
| `GMU_HISTORY_CAPTURE_ENABLED` | Variable; literal `true` enables capture |
| `GMU_HISTORY_CAPTURE_DIR` | Temporary per-run directory under `runner.temp` |
| `GMU_HISTORY_ENABLED` | Variable; literal `true` enables submission |
| `GMU_HISTORY_PRODUCTION_ENDPOINT` | Actions secret for the HTTPS ingestion `/v1/checks` endpoint |
| `GMU_HISTORY_PRODUCTION_TOKEN` | Submission-only Actions secret matching Worker `INGEST_TOKEN` |
| `DB` | Existing D1 binding on both Workers |
| `DASHBOARD_READ_TOKEN` | Separate dashboard Worker secret |

Keep dispatcher credentials, Cloudflare management credentials, real endpoints and
account/database mappings private. Clients do not need Cloudflare management access.
Capture and submission default off when their gates are unset.

## Endpoint privacy and rollout

Endpoint migration to an Actions secret and targeted historical log cleanup are
complete. Runner setup can expose variables before Python masking starts, so there
is no variable fallback. Tokens and endpoints must be masked before step output;
reports use fixed categories rather than exception text or destination values.

For another installation migrating from a variable, create the secret with exactly
the existing value first. Retain the variable while old jobs finish, publish the
secret-based workflow through CI, then verify natural ingestion and masking before
removing the variable. Do not rotate unrelated credentials or rerun monitoring to
repair delivery. Historical log removal needs its own reviewed manifest and log-only
deletions, preserving run records and unaffected evidence. Masking does not alter
old logs. Private redacted cleanup evidence is retained outside Git.

## Polling and workflow behavior

The external scheduler dispatches `seat-monitor.yml` with `mode=check` every five
minutes. The workflow checks permission, restores comparison state, supervises the
monitor, validates/caches state and separately submits history when enabled.
`cancel-in-progress: false` prevents cancellation but is not a durable dispatch queue.

The supervisor allows 240 seconds, the whole job five minutes, and historical
submission has a separate 20-second deadline within the remaining time. Six active
sections require 24 catalog requests plus six two-second pauses. A synthetic
250 ms/request fixture takes 18 seconds, excluding discovery, notifications and
setup; this is not measured live latency. Slow responses can exceed the unchanged
limit and must fail health rather than report complete checks.

Pause by stopping dispatch and setting `GMU_POLLING_APPROVED=false`, or disabling
the monitoring workflow. Check remaining runs and preserve comparison state/history.
Offline CI is separate and needs no live credentials.

## Course retirement and release

The [target table](README.md#section-identity-and-lifecycle) is the configuration
reference. Update monitor and dashboard statuses together; CI checks parity.
Retired sections retain state, delayed historical submissions and events. Invalid
status is rejected; an all-retired configuration makes no catalog lookups or captures.

Publish through protected PR/CI. Adding a section under the current protocol needs
no ingestion deployment, schema migration, credential rotation or cadence change.
Dashboard changes use the [dashboard runbook](dashboard/DEPLOYMENT.md). Verify
natural monitoring rather than inserting examples into production history.

## Bark notification contract

Actionable increases use `sound=alarm`, `call=1`, `level=critical`, `volume=10`;
call and volume are strings. Reservation filtering and duplicate suppression run
first. Delivery makes one request with a 15-second timeout and no automatic retry.
State persistence can suppress another attempt after a rejected push.

Workflow `mode=test` sends an ordinary `timeSensitive` message, not the actionable
alarm. The separate labelled alarm test was accepted and rang for about 20 seconds;
it did not test a real opening. Duration was observed, not configured. Playback
requires suitable Bark/iOS support, permissions and device settings.

[Official parameters](https://github.com/Finb/Bark/blob/master/docs/en-us/params.md) ·
[API contract](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md)

## Historical delivery and recovery

Submission retries the same sealed UUID/body without rerunning lookups or Bark.
Timeout is unconfirmed because D1 may have committed. Disable `GMU_HISTORY_ENABLED`
to pause delivery independently; retain original bodies if they survive. A full
monitoring rerun creates a new check, not a delivery retry. Temporary Actions disk
is not an archive. See [handoff](docs/LIVE_HISTORY_ADAPTER.md) and
[D1 recovery](docs/CLOUDFLARE_DURABLE_HISTORY.md#failures-and-recovery).
