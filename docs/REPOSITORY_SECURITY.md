# Repository security and maintenance

## Enforced settings

The recorded enforcement checks confirmed:

- Main requires pull requests, up-to-date `Offline tests (Python 3.12, Node 24)`
  from GitHub Actions, and resolved conversations. Force pushes/deletion and routine
  administrator bypass are blocked. Zero independent reviewers are required.
- Actions require full-length SHAs and an exact allowlist. Broad GitHub-owned and
  verified-publisher allowances are disabled.
- Default tokens are read-only, workflow PR creation/approval is disabled, and
  every external contributor workflow requires approval.
- Secret scanning, push protection and free dependency graph/alerts are enabled.
  No open alerts were returned at verification; automatic update PRs remain off.

Approved external references:

```text
actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
actions/checkout@11d5960a326750d5838078e36cf38b85af677262
actions/setup-python@ece7cb06caefa5fff74198d8649806c4678c61a1
actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065
actions/setup-node@249970729cb0ef3589644e2896645e5dc5ba9c38
actions/cache/restore@0057852bfaa89a56745cba8c7296529d2fc39830
actions/cache/save@0057852bfaa89a56745cba8c7296529d2fc39830
```

All checkout steps disable credential persistence. Python pins Requests and four
runtime dependencies with official artifact hashes; installation uses
`--require-hashes`. npm uses its committed lock and scoped overrides. The initial
review found missing branch/SHA controls; those historical findings no longer
describe the enforced settings. Early alert API access failures were later resolved.

## Public workflow boundaries

Offline PR CI has no Bark/ingestion secrets, OIDC, deployment job,
`pull_request_target` or privileged `workflow_run`. Approval still runs untrusted
code on a disposable runner; inspect changes before granting it.
Publicly accessible caches must contain only public seat state/package data.
PR caches cannot replace default-branch state.

Operational monitoring is separately dispatched and polling-gated. Secrets are
step-scoped, but earlier actions/dependencies in the same job can influence later
execution. Repository writers and administrators remain trusted; branch protection
alone cannot isolate third-party secrets from them. Keep scheduler and write access
narrow. Worker deployment remains manual.

## Verification and updates

The hardening release passed 252 tests and natural monitoring before/after
enforcement. Hash-verified installs took one to two seconds in those runs, within
the five-minute budget. Three Windows Git-ignore fixtures were corrected to use
explicit LF input and then passed Ubuntu. The current total is
[296 tests](../README.md#verified-results), not that historical baseline.

The earlier advisory review found an affected local Certifi version; the pinned
2026.11.20 release and inspected monitoring installation were outside the reported
range. Python metadata and npm checks returned no advisories at that review.
Those are dated checks, not a guarantee against future findings or a fully
reproducible runner image.

For updates, resolve official action commits and package hashes, review advisories,
test Windows/Linux compatibility and publish through CI/PR. Add an approved new
exact allowance before merging, then remove old entries when safe. Use corrective
PRs, not history rewrites or weakened integrity checks. Endpoint-secret migration
and targeted log cleanup are complete; private redacted evidence is retained.
See [operations](../CLOUD_SETUP.md#endpoint-privacy-and-rollout).
