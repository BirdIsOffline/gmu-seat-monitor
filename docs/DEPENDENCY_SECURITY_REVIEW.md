# Historical dependency remediation

This records the earlier npm remediation, not a fresh advisory scan. Current
[CI results](../README.md#verified-results) are maintained separately.

The original graph had three high-severity affected packages: Miniflare, Sharp and
Undici. That was a package count, not three advisories: Sharp had two findings and
Undici 23; Miniflare inherited their severity.

| Dependency under Miniflare 4.20260730.0 | Before | Selected fix |
| --- | --- | --- |
| Sharp | 0.35.2 | 0.35.5, covering libheif and librsvg findings |
| Undici | 7.28.0 | 7.30.1, covering all reviewed ranges |

Version-scoped overrides retained the direct stable Miniflare and existing Wrangler
rather than introducing a new beta upgrade. No `npm audit fix --force` was used.
The full advisory inventory, affected ranges and artifact evidence remain private.
Example upstream records include [Sharp](https://github.com/advisories/GHSA-wq5f-xc86-pv6w)
and [Undici](https://github.com/advisories/GHSA-xjj6-f33q-929c).

That revision passed clean `npm ci`, zero npm audit findings, 86 Python tests,
14 Worker/D1 tests, syntax checks and both then-existing demos. A synthetic Sharp
PNG roundtrip checked native library loading. These are historical results, not
the current suite count or tests of every unused dependency feature.

Reassess overrides when upstream stable Miniflare adopts the fixes. Registry audit
coverage does not cover every runtime or unknown vulnerability. The later
[workflow hardening](REPOSITORY_SECURITY.md) added verified action SHAs and
hash-locked Python installs without changing the scoped npm overrides.
