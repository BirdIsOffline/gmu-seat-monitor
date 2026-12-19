# GMU Seat Monitor — system diagram

The deployed path separates monitoring/notifications, historical ingestion and the
read-only dashboard. The optional persistent outbox is not part of this diagram.

```mermaid
flowchart TB
    A["External scheduler\n5-minute best-effort dispatch"] -->|"Scoped workflow_dispatch"| B["GitHub Actions\ncheck-seats job"]
    B -->|"Read-only HTTP/JSON"| C["GMU public course catalog\nSpring 2027 exact section + CRN"]
    C --> D["Python monitor.py\nseat parsing + change detection"]
    E["Previous snapshot\nGitHub Actions cache"] <-->|"public section-only state"| D
    D -->|"Potentially available seats increase"| F["Bark API"]
    F --> G["iPhone notification"]
    D -->|"Completed observations"| H["Independent structured\nhistory capture + submit"]
    H -->|"Authenticated ingestion"| I["Cloudflare ingestion Worker"]
    I -->|"Atomic transaction"| J[("Cloudflare D1\nchecks + observations + events")]
    J -->|"Fixed SELECT queries"| K["Separate Cloudflare\ndashboard Worker"]
    L["Authenticated browser\ndashboard read token"] --> K
    K -->|"24h / 7d charts,\ncadence + freshness"| L
    M["GitHub CI\nOffline regression tests"] -.-> D
    M -.-> I
    M -.-> K
```

One active section (IT 341 DL1) and six retired sections have separate CRN identities. Only
active observations affect freshness. Ingestion and dashboard use different tokens;
Git publication does not deploy either Worker. Runner loss before acknowledgement
can lose observations. No student login or registration operation is included.

[Design decisions](ARCHITECTURE.md) · [Offline tests](LOCAL_DEMO.md) ·
[Current targets](../README.md#section-identity-and-lifecycle)
