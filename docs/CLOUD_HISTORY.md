# Historical ingestion protocol

Only `POST /v1/checks` accepts ingestion. There are no SQL, read or notification
routes; unknown paths/query strings and unsupported methods are rejected. HTTPS,
JSON and `Authorization: Bearer <secret>` are required outside explicit loopback tests.
The Worker secret `INGEST_TOKEN` is independent of Cloudflare management credentials.

## Request contract

Bodies are UTF-8, at most 64 KiB, with at most 50 distinct observations. Unknown
fields are rejected. Tokens are 43–128 base64url characters. Bad server configuration
returns 503; missing/wrong credentials return 401 before parsing or D1 access.
Authentication compares fixed-length SHA-256 digests without an early byte mismatch.
CORS and overlapping-token rotation are not implemented.

| Check field | Required value |
| --- | --- |
| `version` | Integer 1 |
| `check_id` | Canonical lowercase UUID4, assigned once |
| `executed_at_utc` | `YYYY-MM-DDTHH:MM:SS.ffffff+00:00` |
| `duration_seconds` | Finite 0–86,400 |
| `status` | `success` or `failed` |
| `error_code` | Null on success; fixed TIMEOUT, LOOKUP_TIMEOUT, COURSE_LOOKUP_FAILED or CHECK_FAILED on failure |
| `observations` | Nonempty on success; partial or empty on failure |

Observation fields are `term` (six digits), `subject` (1–10 uppercase letters),
`course_number` (1–10 uppercase letters/digits), `section` (1–10 uppercase letters/
digits/hyphens), `crn` (1–10 digits), `total_available` and `reserved_summary`.
Term/CRN is unique within a check. Counts are null or integers 0–1,000,000; booleans,
floats and numeric strings are invalid.

Reservation input is null, `unknown`, or bounded count fields:
`unreservedAvailable`, `unreservedRemaining`, `reservedAvailable`, `reservedRemaining`.
Duplicate semantic counts must agree. Public text becomes counts or `unknown`;
raw labels, personal details, responses and arbitrary errors are not accepted.
Validation cannot prove where numeric facts came from.

## Results and retries

The Worker derives classifications and candidate counts. A missing total breaks
inference; zero is full, explicit zero unreserved is reserved-only, positive
unreserved is capped by total. Absent reservation metadata permits uncertain
availability; ambiguous restrictions suppress candidates. First observations have
no historical event. Later increases can create `unreserved_increase` or `possible_increase`.

HTTP 200 with `INGESTED` and the matching UUID acknowledges a complete commit.
Statuses 400/401/409/413/415/503 mean invalid input/authentication/conflict/size/media/
unavailable. Responses are `no-store` with fixed categories, not SQL or raw exceptions.

`prepare_check` creates immutable bytes; `validate_prepared` checks them before
storage/transmission. Keep the UUID, time and facts for retries. The generic client
makes up to three attempts with bounded backoff and 3.05/10-second connection/read
inactivity limits. It retries transport/acknowledgement failures and 408/429/5xx,
not permanent errors or redirects. These are not total wall-clock limits.

Generic `from_env()` uses `GMU_HISTORY_ENDPOINT`/`GMU_HISTORY_TOKEN`; production uses
only dedicated production names in [operations](../CLOUD_SETUP.md#configuration-boundaries).
The supervised [handoff](LIVE_HISTORY_ADAPTER.md) supplies a total deadline. Schema
0002 accepts delayed facts; the optional outbox retains stricter ordering. See
[D1 recovery](CLOUDFLARE_DURABLE_HISTORY.md#failures-and-recovery).
