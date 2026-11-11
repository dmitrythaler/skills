---
name: nodejs-integration-tests
description: Integration tests for Node.js/TypeScript services with node:test + tsx against real Postgres (and MinIO) in testcontainers via a per-package compose file. Covers the DB helper (start, migrate, reset, clean up on failure), an in-process HTTP/GraphQL app with injected fakes, multi-process tests in containers (lock races), crash simulation, and opt-in live tests. Use when adding or fixing tests in api/worker/dal packages, or when a test hangs, flakes, or leaks containers.
---

# Node.js Integration Tests (node:test + testcontainers)

Tests run against **real** Postgres (and MinIO when needed) in throwaway containers. No DB mocks:
SQL, transactions, locks and migrations are the parts that break, so they are what the tests
exercise. External HTTP services (geocoding, email, LLM APIs) are replaced by **injected fakes**.

## When to Use This Skill

- Adding a test file to a backend package (api, worker, dal)
- Writing a DB helper for a new package
- Testing concurrency: two instances, lock races, a crashed worker
- A test file hangs after the run, fails with `57P03`, or leaves containers behind
- Adding a test that calls a real paid API (opt-in only)

## Key Components

**DB + app helpers (compose file, start/migrate/reset, fakes, in-process server):**
See [references/helpers.md](references/helpers.md).

**Concurrency and failure tests (multi-process containers, killed sessions, waiting):**
See [references/concurrency.md](references/concurrency.md).

## Layout

```
packages/<pkg>/
├── package.json             # "test": "pnpm typecheck && NODE_ENV=test node --import tsx --test ..."
├── tsconfig.test.json       # noEmit, includes src + test
└── test/
    ├── docker-compose.test.yaml   # ephemeral db (+ storage under a profile)
    ├── helpers/
    │   ├── db.ts            # startTestDb / stopTestDb / resetData
    │   └── app.ts           # startTestApp — real server on port 0, fakes injected
    ├── <feature>.test.ts
    └── live.test.ts         # real external APIs, skipped unless LIVE_* is set
```

## Runner

```json
{
  "scripts": {
    "typecheck": "tsc -p tsconfig.test.json",
    "test": "pnpm typecheck && NODE_ENV=test node --import tsx --test --test-reporter=spec 'test/**/*.test.ts'"
  }
}
```

- **Typecheck first.** tsx strips types without checking them; `tsc` is the type gate.
- `node:test` runs each file in its own process, so each file starts its own containers.
- Filter while working: `node --import tsx --test --test-name-pattern='claim' test/job.test.ts`.

## Best Practices

1. **Real DB, migrated by the real migration runner** — `MigrationsDAL.exec()` in the helper, so
   the tests also prove the migrations apply on an empty DB.
2. **Clean up inside the helper when setup fails.** The caller never gets the handle, so its
   `after` hook cannot close it. An open client keeps the file alive until the runner's timeout,
   and the container leaks.
3. **Wait for health, by container name.** `withWaitStrategy('db-1', Wait.forHealthCheck())` —
   compose environments name containers `<service>-1`; a wait strategy keyed by the service name
   matches nothing and silently falls back to "port open".
4. **Postgres health check over TCP** (`pg_isready -h 127.0.0.1`). The socket check passes while
   the init server still runs, and the first query fails with `57P03`.
5. **Reset data, not schema, between tests** — `TRUNCATE … RESTART IDENTITY CASCADE` in
   `beforeEach`; never truncate `migrations`.
6. **Generous hook timeouts** — `before(..., { timeout: 180_000 })` for container start,
   `after(..., { timeout: 60_000 })` for teardown. Tests themselves keep the default.
7. **Inject fakes through the app factory** (`buildApp({ sql, geocodingService, ... })`), not by
   monkey-patching modules.
8. **Prove the async path, do not sleep.** Poll with `waitFor(probe, timeoutMs)`. To prove that
   `LISTEN/NOTIFY` woke a worker, set its poll interval far above the test timeout.
9. **A pool of 1 catches deadlocks.** Run code that reserves a connection with `max: 1` under a
   short timeout: any query that needs a second connection hangs and the test fails.
10. **Paid or flaky external calls are opt-in** — `live.test.ts` registers cases only when
    `LIVE_<PROVIDER>=1` is set, so `pnpm test` never spends money.

## Related Skills

- **nodejs-db**: `MigrationsDAL`, the client, and the DAL package the helpers import
- **postgres-job-queue**: the worker behaviors the concurrency tests prove
- **nodejs-local-dev-env**: the dev compose file (the test compose file is separate and smaller)
