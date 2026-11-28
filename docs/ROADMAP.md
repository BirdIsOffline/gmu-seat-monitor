# Limitations and extension points

The deployed system has deliberate limits:

| Area | Possible improvement |
| --- | --- |
| Single term and CRN-only cache | Per-term state and dashboard filtering |
| Best-effort scheduling | Independent missing-dispatch detection |
| Ephemeral source handoff | Durable capture outside the runner |
| Shared tokens | Reviewed access controls, rate limits and rotation |
| Growing history | Retention/export preserving replay identities |
| Untested production recovery objectives | Isolated restore drills and defined targets |
| Bounded dashboard queries | Pagination or aggregation before expansion |
| Dependency overrides/pins | Regular reviewed updates |

These are not completed features. Preserve polling permission, reservation rules,
original history and separate delivery outcomes when extending the project.
Automatic registration and reconstruction of unobserved samples remain outside scope.
See [architecture](ARCHITECTURE.md), [lifecycle](TERM_LIFECYCLE.md) and
[recovery](CLOUDFLARE_DURABLE_HISTORY.md#failures-and-recovery).
