# Concurrency and Failure Tests

## Waiting without sleeping

```typescript
export async function waitFor<T>(
  probe: () => Promise<T | null | undefined | false>,
  timeoutMs = 5000,
): Promise<T> {
  const until = Date.now() + timeoutMs
  for (;;) {
    const value = await probe()
    if (value) {
      return value
    }
    if (Date.now() > until) {
      throw new Error('waitFor: timed out')
    }
    await new Promise((r) => setTimeout(r, 50))
  }
}
```

To prove an event path (e.g. `LISTEN/NOTIFY` wakes a worker), make the fallback path impossible
in the test's time: set the poll interval to 60 s and keep the default test timeout.

## Two clients are not two processes

Two `postgres()` clients in one test process share the event loop and module state. That is fine
for **row-level** races (two concurrent claims must not return the same row — run them with
`Promise.all` on two clients). It is not enough for **startup** races between app instances
(e.g. two instances migrating at the same time): run real processes.

## Multi-process tests in containers

Each "instance" is a container that runs a small runner script with tsx and prints one JSON event
per line. The test reads the logs and asserts on the events.

```typescript
import path from 'node:path'
import { fileURLToPath } from 'node:url'
import { GenericContainer, Network, Wait, type StartedNetwork } from 'testcontainers'

const PKG_DIR = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..')
// pnpm links node_modules into the root store: mount the whole repo, at the same path.
const REPO_DIR = path.resolve(PKG_DIR, '../..')

let network: StartedNetwork // Network().start(); the db container joins it with alias "db"

async function runInstance(who: string, dbName: string) {
  const container = await new GenericContainer('node:24-bookworm-slim')
    .withNetwork(network)
    .withBindMounts([{ source: REPO_DIR, target: REPO_DIR, mode: 'ro' }])
    .withWorkingDir(PKG_DIR)
    .withEnvironment({ WHO: who, DB_HOST: 'db', DB_NAME: dbName })
    .withCommand(['node', '--import', 'tsx', 'test/helpers/migrate-runner.ts'])
    .withWaitStrategy(Wait.forOneShotStartup()) // runs to completion
    .withStartupTimeout(60_000)
    .start()
  let output = ''
  for await (const chunk of await container.logs()) {
    output += chunk.toString()
  }
  await container.stop()
  const events = output
    .split('\n')
    .filter((l) => l.startsWith('{"event"'))
    .map((l) => JSON.parse(l))
  return { who, events, output }
}

const [a, b] = await Promise.all([runInstance('a', dbName), runInstance('b', dbName)])
```

```typescript
// test/helpers/migrate-runner.ts — one "instance"
import postgres from 'postgres'

const who = process.env.WHO!
const sql = postgres({
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  username: 'test',
  password: 'test',
  max: 1, // the code under test must not need a second connection
  connection: { application_name: who }, // lets SQL inside the run see who it is
})
const event = (name: string, extra: Record<string, unknown> = {}) =>
  console.log(JSON.stringify({ event: name, who, t: Date.now(), ...extra }))

event('start')
try {
  event('done', { applied: await runTheThing(sql) })
} catch (err) {
  event('failed', { error: String(err) })
} finally {
  await sql.end()
}
```

Rules:

- **One fresh database per test case** (`CREATE DATABASE lock_<n>`) — the cases cannot see each
  other's state.
- **Record side effects in the DB, with timestamps** (`clock_timestamp()`), and assert on order:
  "the waiter finished after the holder's migration ended".
- **Make the critical section slow on purpose** (`pg_sleep(3)`) so both instances really overlap.
- Always print `output` in assertion messages — it is the only debug trace of the container.

## Simulating a crashed process

A crashed process loses its socket, and Postgres ends its session (its session locks go with it).
Do the same from the test: find the backend that holds the lock and terminate it.

```typescript
export async function killLockOwner(sql: Sql, jobId: number): Promise<void> {
  const [row] = await sql<{ pid: number }[]>`
    SELECT pid FROM pg_locks
    WHERE locktype = 'advisory' AND classid = ${JOBS_LOCK_CLASS} AND objid = ${jobId}
      AND objsubid = 2 AND granted
  `
  if (!row) {
    throw new Error(`job ${jobId}: no lock owner`)
  }
  await sql`SELECT pg_terminate_backend(${row.pid})`
}
```

(`objsubid = 2` selects the two-key form `pg_advisory_lock(classid, objid)`.)

## Checklist for a lock/queue feature

- Two concurrent acquirers: exactly one wins; the other waits or skips, as designed.
- The holder fails: the waiter does not continue on a half-done state.
- The holder's session dies: the resource becomes free without a timeout.
- A stale owner finishes late: its write updates 0 rows.
- Shutdown: work in progress goes back without a penalty.
- `max: 1` pool: no hidden second connection.
