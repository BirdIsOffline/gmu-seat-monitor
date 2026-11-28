# Local tests and demonstrations

Tests use mocks, synthetic facts, disposable databases and loopback connections.
They do not query GMU, send Bark messages or contact hosted Cloudflare services.
Dependency installation accesses package registries.

## Full Linux/POSIX validation

Use Python 3.12 and Node.js 24, matching CI:

```bash
python -m pip install --require-hashes -r requirements.txt
npm ci --prefix cloudflare
python -m unittest discover -s tests -v
npm test --prefix cloudflare
node --check dashboard/worker.js
node --test dashboard/worker.test.mjs
```

The verified suite passed 296 tests with zero failures/skips; see the
[README](../README.md#verified-results). POSIX locks, timers and outbox tests require
Linux/POSIX. Windows can run compatible subsets, such as `test_it343.py`,
`test_notification_pipeline.py` and dashboard tests, but not the complete suite.

## Demonstrations

```bash
python monitor.py --demo
python demo_history.py
python demo_live_history.py
npm run demo --prefix cloudflare
```

These cover reservation states with mocked delivery, temporary SQLite analytics,
immutable handoff/lost acknowledgement, and disposable D1 delayed repair/replay.
Fixture dates/counts are examples, not observations. Legacy fixtures may activate
retired sections to retain test coverage; they never seed production history.

## Local Worker development

Checked-in Wrangler config has placeholder bindings and disabled public previews.
The example token is intentionally local-only:

```bash
cd cloudflare
cp .dev.vars.example .dev.vars
CLOUDFLARE_SEND_METRICS=false npm run migrate:local
CLOUDFLARE_SEND_METRICS=false npm run dev
```

Keep local storage and loopback selection. Do not substitute production bindings or
remote flags. Generated databases, secrets and browser captures stay outside Git.
