# DB and App Helpers

## Test compose file

One per package that needs a DB. Container ports only — Docker picks a random host port, and the
helper reads it with `getMappedPort()`. Compose environments need the port declared here;
testcontainers does not publish it on its own.

```yaml
# packages/<pkg>/test/docker-compose.test.yaml
services:
  db:
    image: postgres:16-alpine
    ports:
      - '5432'
    environment:
      POSTGRES_DB: app_test
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
    healthcheck:
      # TCP, not the unix socket: on first boot the image runs a temporary init
      # server on the socket only, and a socket check reports healthy while the
      # real server is still starting up (57P03).
      test: ['CMD-SHELL', 'pg_isready -h 127.0.0.1 -U test -d app_test']
      interval: 2s
      timeout: 3s
      retries: 15

  # Only for test files that call startTestDb({ storage: true }).
  storage:
    image: minio/minio
    profiles: [storage]
    command: server /data
    ports:
      - '9000'
    environment:
      MINIO_ROOT_USER: test
      MINIO_ROOT_PASSWORD: testtest
    healthcheck:
      test: ['CMD', 'curl', '-f', 'http://127.0.0.1:9000/minio/health/live']
      interval: 2s
      timeout: 3s
      retries: 15
```

## `startTestDb` / `stopTestDb` / `resetData`

```typescript
// test/helpers/db.ts
import path from 'node:path'
import { fileURLToPath } from 'node:url'
import postgres, { type Sql } from 'postgres'
import {
  DockerComposeEnvironment,
  Wait,
  type StartedDockerComposeEnvironment,
} from 'testcontainers'

import { MIGRATIONS_DIR, MigrationsDAL } from '@app/dal'

const __dirname = path.dirname(fileURLToPath(import.meta.url))
const TEST_DIR = path.resolve(__dirname, '..')
export const TEST_DB_NAME = 'app_test'

export type TestDb = {
  sql: Sql
  env: StartedDockerComposeEnvironment
  // A new client to the test DB, e.g. a one-connection lock session.
  connect(opts?: { max?: number; onclose?: () => void }): Sql
}

export async function startTestDb(opts: { storage?: boolean } = {}): Promise<TestDb> {
  // Wait strategies match container names ("db-1"), not service names.
  let compose = new DockerComposeEnvironment(TEST_DIR, 'docker-compose.test.yaml').withWaitStrategy(
    'db-1',
    Wait.forHealthCheck(),
  )
  if (opts.storage) {
    compose = compose.withProfiles('storage').withWaitStrategy('storage-1', Wait.forHealthCheck())
  }
  const env = await compose.up()
  const db = env.getContainer('db-1')
  const connect: TestDb['connect'] = (o = {}) =>
    postgres({
      host: db.getHost(),
      port: db.getMappedPort(5432),
      database: TEST_DB_NAME,
      username: 'test',
      password: 'test',
      onnotice: () => {},
      transform: { column: { from: postgres.toCamel, to: postgres.fromCamel } },
      ...(o.max ? { max: o.max, idle_timeout: 0, max_lifetime: 0 } : {}),
      ...(o.onclose ? { onclose: o.onclose } : {}),
    })
  const sql = connect()
  // The caller never gets a TestDb when setup fails, so its `after` hook can't
  // clean up. Do it here: an open client keeps the test file alive until the
  // runner's timeout, and the container leaks.
  try {
    await new MigrationsDAL(sql, MIGRATIONS_DIR, TEST_DB_NAME).exec()
    return { sql, env, connect }
  } catch (err) {
    await sql.end()
    await env.down()
    throw err
  }
}

export async function stopTestDb(db: TestDb | undefined): Promise<void> {
  await db?.sql?.end()
  await db?.env?.down()
}

// All application tables, never `migrations`.
export async function resetData(sql: Sql): Promise<void> {
  await sql`TRUNCATE jobs, assets, menus, places, users RESTART IDENTITY CASCADE`
}
```

## A test file

```typescript
import { after, before, beforeEach, describe, it } from 'node:test'
import assert from 'node:assert/strict'

import { resetData, startTestDb, stopTestDb, type TestDb } from './helpers/db.js'

let db: TestDb

before(
  async () => {
    db = await startTestDb()
  },
  { timeout: 180_000 },
)
after(
  async () => {
    await stopTestDb(db)
  },
  { timeout: 60_000 },
)
beforeEach(async () => {
  await resetData(db.sql)
})

describe('places', () => {
  it('creates an unclaimed place', async () => {
    // ...
  })
})
```

## In-process app with injected fakes

The app factory takes its dependencies, so a test passes the test `sql` and fakes for every
external service. The server listens on port 0 (a free port).

```typescript
// test/helpers/app.ts
import type { AddressInfo } from 'node:net'
import type { Sql } from 'postgres'

import { buildApp } from '../../src/server.js'
import type { GeocodingService } from '../../src/services/geocoding.service.js'

// Secrets the app validates on first use.
process.env.TOKEN_SECRET ??= 'test-secret-at-least-32-characters-long'

export async function startTestApp(opts: { sql: Sql; geocodingService?: GeocodingService }) {
  const { httpServer, apollo } = await buildApp({ sql: opts.sql, ...opts })
  await new Promise<void>((resolve) => httpServer.listen(0, '127.0.0.1', resolve))
  const { port } = httpServer.address() as AddressInfo
  return {
    baseUrl: `http://127.0.0.1:${port}`,
    // apollo.stop() drains the http server (ApolloServerPluginDrainHttpServer);
    // an extra httpServer.close() would throw ERR_SERVER_NOT_RUNNING.
    close: () => apollo.stop(),
  }
}
```

A fake is a small class that implements the service interface and records calls:

```typescript
class FakeGeocoder implements GeocodingService {
  calls: string[] = []
  constructor(private answer: GeocodeResult) {}
  async geocode(address: string): Promise<GeocodeResult> {
    this.calls.push(address)
    return this.answer
  }
}
```

## A separate database for one test

When a test needs an empty or special database (e.g. "the migrations table does not exist"),
create one in the same container and drop it in `finally`:

```typescript
await db.sql.unsafe('CREATE DATABASE verify_empty')
const empty = postgres({
  /* same host/port */ database: 'verify_empty',
  username: 'test',
  password: 'test',
})
try {
  // ...
} finally {
  await empty.end()
  await db.sql.unsafe('DROP DATABASE verify_empty')
}
```

## Opt-in live tests

```typescript
// test/live.test.ts — skipped unless asked for: LIVE_CLAUDE=1 pnpm test
const live: [string, () => Extractor][] = []
if (process.env.LIVE_CLAUDE) {
  live.push(['claude', () => new ClaudeExtractor()])
}
for (const [name, make] of live) {
  it(`${name} extracts a clean page`, { timeout: 120_000 }, async () => {
    // smoke test against the real API, not an eval
  })
}
```
