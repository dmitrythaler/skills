# Worker Process

One process, one job at a time. Scale with more processes.

## Two clients

```typescript
// The pool: handlers, the sweep, LISTEN. PostgresClient.getInstance() from the DAL package.
const db = await PostgresClient.getInstance()
const sql = db.getSQL()

// The lock session: one connection that holds the job locks. It must never close on its
// own (no idle timeout, no lifetime limit); `onclose` says its locks are gone.
export function createLockSql(onClose: () => void): Sql {
  return postgres({
    ...connectionOptions(),
    max: 1,
    idle_timeout: 0,
    max_lifetime: 0,
    onclose: onClose,
  })
}
const lockSql = createLockSql(() => worker.lockSessionLost())
```

Why not `sql.reserve()`: on postgres.js 3.4.9 a query on a reserved connection that the server
closed threw an uncaught `TypeError`. Re-check on a newer version before switching. The
dedicated client also reconnects by itself, as a new session; the fence keeps that safe.

## Handler contract

```typescript
export interface JobContext {
  job: Job
  // Aborts on the deadline, on shutdown, and when the job lock is lost.
  // Pass it to every network call (LLM, S3, fetch).
  signal: AbortSignal
  sql: Sql
  log: Channel
  // Every DB write of the handler: the transaction fails with
  // LostOwnershipError when the job is no longer ours.
  fenced<T>(fn: (tx: TransactionSql) => Promise<T>): Promise<T>
}

// Safe to re-run. The return value is stored as `jobs.result` — keep it small.
export interface Handler {
  deadlineMs: number
  run(ctx: JobContext): Promise<postgres.JSONValue | void>
}

// The worker claims only the types listed here; others stay queued.
export type Handlers = Partial<Record<JobType, Handler>>

// A retry cannot help (bad payload, unsupported input) → `failed` at once.
export class PermanentError extends Error {
  constructor(message: string) {
    super(message)
    this.name = 'PermanentError'
  }
}
```

## The loop

```typescript
private async loop(): Promise<void> {
  while (!this.stopping) {
    let claimed = false
    try {
      await this.sweep() // on the pool, never on the lock session
      const job = this.types.length > 0 ? await this.dal.claim(this.lockSql, this.types) : null
      if (job) {
        claimed = true
        await this.run(job)
      }
    } catch (err) {
      // DB down, schema not migrated yet, or the lock session broke.
      this.log.error({ msg: 'queue error', error: errorText(err) })
      // A failed finish may have skipped the unlock; a held lock would block
      // the sweep of that job while this worker lives.
      await this.lockSql`SELECT pg_advisory_unlock_all()`.catch(() => {})
    }
    if (!claimed) {
      await this.idle() // resolves on NOTIFY (wakeUp) or after pollMs
    }
  }
}

private async run(job: Job): Promise<void> {
  const handler = this.handlers[job.type]!
  const abort = new AbortController()
  const signal = AbortSignal.any([abort.signal, AbortSignal.timeout(handler.deadlineMs)])
  this.current = { job, abort }

  let outcome: { ok: true; result: postgres.JSONValue } | { ok: false; error: unknown }
  try {
    const run = handler.run({
      job, signal, sql: this.sql, log: this.log,
      fenced: (fn) => this.dal.fenced(job, fn),
    })
    // Rejects when the signal aborts, even if the handler ignores it; its
    // fenced writes fail once the job is finished.
    outcome = { ok: true, result: (await untilAborted(run, signal)) ?? null }
  } catch (error) {
    outcome = { ok: false, error }
  }

  try {
    if (outcome.ok) {
      await this.dal.complete(this.lockSql, job, outcome.result) // false → ownership lost
    } else if (outcome.error instanceof ShutdownError) {
      await this.dal.release(this.lockSql, job) // back to queued, attempt given back
    } else {
      await this.dal.fail(this.lockSql, job, errorText(outcome.error), {
        retry: !(outcome.error instanceof PermanentError),
        ...this.config, // maxAttempts, retryBaseS
      })
    }
  } finally {
    this.current = null
    await this.dal.unlock(this.lockSql, job.id).catch(() => {})
  }
}
```

A finish that returns `false` / `null` means the job is no longer ours: log a warning and drop
the result.

## Start, stop, lost session, crash

```typescript
async start(): Promise<void> {
  const { unlisten } = await this.sql.listen('jobs', () => this.wakeUp())
  this.unlisten = unlisten
  this.loopDone = this.loop()
}

// Stop claiming, give the current job `graceMs`, then abort it with ShutdownError
// (→ release: back to the queue without using up an attempt).
async stop(graceMs: number): Promise<void> {
  this.stopping = true
  this.wakeUp()
  const timer = setTimeout(() => this.current?.abort.abort(new ShutdownError()), graceMs)
  await this.loopDone
  clearTimeout(timer)
  await this.unlisten?.().catch(() => {})
}

// The lock session closed: its locks are gone, another worker may sweep and
// claim the current job. Abort it at once.
lockSessionLost(): void {
  this.current?.abort.abort(new LostOwnershipError(this.current.job.id))
}

// Crash path: fail the current job, fenced. The caller exits right after.
async failCurrent(err: unknown): Promise<void> {
  if (this.current) {
    await this.dal.fail(this.lockSql, this.current.job, errorText(err), { retry: true, ...this.config })
  }
}
```

```typescript
// index.ts — process wiring
const shutdown = async (signal: string): Promise<void> => {
  if (stopping) return
  stopping = true
  await worker.stop(config.shutdownGraceMs)
  await Promise.all([db.close(), lockSql.end({ timeout: 5 })])
  process.exit(0)
}

// State is unknown after an uncaught error: fail the current job and exit;
// the process manager restarts the worker.
const crash = async (err: unknown): Promise<void> => {
  logger.fatal({ msg: 'worker crashed', error: err instanceof Error ? err.stack : err })
  setTimeout(() => process.exit(1), 5000).unref() // upper limit for the crash path
  await worker.failCurrent(err).catch(() => {})
  process.exit(1)
}

process.on('SIGINT', () => void shutdown('SIGINT'))
process.on('SIGTERM', () => void shutdown('SIGTERM'))
process.on('uncaughtException', (err) => void crash(err))
process.on('unhandledRejection', (err) => void crash(err))
```

## Config

| Env                        | Default | Meaning                                |
| -------------------------- | ------- | -------------------------------------- |
| `WORKER_MAX_ATTEMPTS`      | 3       | total runs of a failing job            |
| `WORKER_RETRY_BASE_S`      | 30      | retry n waits `base · 2^(n-1)` seconds |
| `WORKER_POLL_MS`           | 5000    | fallback poll when no NOTIFY arrives   |
| `WORKER_SHUTDOWN_GRACE_MS` | 30000   | time the current job gets on SIGTERM   |

Per-type deadlines live on the handler (`deadlineMs`).

## Postgres keepalive (compose / production)

```yaml
db:
  image: postgres:16-alpine
  # ~60 s instead of the 2 h Linux default: when a worker host dies, the server
  # ends its session, which frees the job locks.
  command: postgres -c tcp_keepalives_idle=30 -c tcp_keepalives_interval=10 -c tcp_keepalives_count=3
```
