# Security and responsible operation

## Boundaries

The monitor only reads public catalog data. It does not sign into student accounts,
bypass access controls or register for classes. Polling requires permission and the
approval gate; stop on denied access or expired permission.

Ingestion writes sanitized public observations to D1. Dashboard history uses a
separate token and fixed SELECT queries. Its binding is not an SQL-enforced read-only
role. There is no per-user authorization, application rate limiting or overlapping-token
rotation. Shared-token exposure can disclose history.

## Credentials and data

Keep the Bark key, ingestion endpoint and ingestion token in Actions secrets.
Keep the separate dashboard token in a Cloudflare secret and private password
manager. Dispatcher credentials stay outside source; management credentials do
not belong in monitoring steps or payloads. Never publish real endpoints, student
information, cookies, raw responses, databases, exports or recovery records.

Runner setup can print variables before application masking. Use the secret context
for the endpoint and fixed error categories for reports. See
[endpoint privacy](CLOUD_SETUP.md#endpoint-privacy-and-rollout). A secret removed from
the latest file can remain in history or clones; exposure needs containment and
rotation, not just deletion. Git-ignore rules are only a guardrail.

## Workflows and dependencies

Offline PR CI has no live credentials, OIDC or deployment privilege. Operational
monitoring, historical submission and manual Worker deployments remain separate.
Actions use immutable verified SHAs, read-only repository tokens and disabled
checkout credential persistence. Python has hash-locked requirements; npm uses
its lockfile. [Repository controls](docs/REPOSITORY_SECURITY.md) describe enforcement.

Tokens are scoped to their steps, but earlier code in the same job and trusted
repository writers can still influence secret-bearing execution. Read-only GitHub
permissions do not make Bark or ingestion credentials read-only.

Use synthetic test data. Counts cannot establish eligibility or phone delivery;
ephemeral runners and caches cannot guarantee durable capture. Report vulnerabilities
through an existing private contact with the owner, not public secret-bearing
issues. No dedicated private reporting channel is configured.
