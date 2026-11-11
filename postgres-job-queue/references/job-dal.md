# Schema and `JobDAL`

## Table

```sql
CREATE TABLE jobs (
  id SERIAL PRIMARY KEY,
  type VARCHAR(32) NOT NULL,                       -- literal union in the shared types package
  status VARCHAR(16) NOT NULL DEFAULT 'queued'
    CHECK (status IN ('queued', 'running', 'done', 'failed')),
  owner_id INT,                                    -- the entity the job works on, if any (add the FK)
  payload JSONB NOT NULL DEFAULT '{}'::jsonb,
  result JSONB,
  attempts INT NOT NULL DEFAULT 0,                 -- fencing token: +1 on every claim
  last_error TEXT,
  scheduled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), -- backoff moves it forward
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_jobs_claim ON jobs (status, scheduled_at);
CREATE INDEX idx_jobs_owner ON jobs (owner_id);
```

## `JobDAL`

One class in the DAL package: producer methods (used by the API) and consumer methods (used by
the worker). Methods that take `lock` must get the worker's lock session.

```typescript
// packages/dal/src/job.dal.ts
import type postgres from 'postgres'
import type { Sql, TransactionSql } from 'postgres'
import type { JobStatus, JobType } from '@app/shared'

export type { JobStatus, JobType }

// The api produces jobs (enqueue, requeue); the worker claims and runs them.
//
// Every type must be safe to re-run: a job can run twice when a worker is
// alive but unreachable. Write the rule per type, e.g.:
//   IMPORT_FEED    — de-dupes rows by their source id
//   RENDER_REPORT  — overwrites the output object
//   SEND_DIGEST    — records the send first; skips when already recorded

export interface Job {
  id: number
  type: JobType
  status: JobStatus
  ownerId: number | null
  payload: unknown
  result: unknown
  // Fencing token: every claim increments it, every finish checks it.
  attempts: number
  lastError: string | null
  scheduledAt: Date
  startedAt: Date | null
  finishedAt: Date | null
  createdAt: Date
  updatedAt: Date
}

// First key of the two-key advisory lock held for a running job ("jobs" in
// ASCII). The migrations lock uses the one-key form, so they cannot collide.
export const JOBS_LOCK_CLASS = 0x6a6f6273

const MAX_ERROR_LENGTH = 2000

// Thrown when the job is no longer ours: it was swept and claimed again.
export class LostOwnershipError extends Error {
  constructor(jobId: number) {
    super(`job ${jobId}: ownership lost`)
    this.name = 'LostOwnershipError'
  }
}

// Methods that take `lock` must get the worker's lock session (a client with
// one connection, see the worker's db-client.ts): the job lock is a session
// lock, so claim, finish and unlock share one session.
export class JobDAL {
  constructor(private sql: Sql) {}

  // --- producer side (api) ---

  // INSERT + NOTIFY in one transaction: NOTIFY is delivered on commit, so the
  // worker never wakes for a job that was rolled back. Pass `tx` to enqueue as
  // part of a caller's transaction (e.g. create an entity + enqueue its import).
  async enqueue(
    type: JobType,
    ownerId: number | null,
    payload: postgres.JSONValue = {},
    tx?: TransactionSql,
  ): Promise<Job> {
    const run = async (t: TransactionSql): Promise<Job> => {
      const [job] = await t<Job[]>`
        INSERT INTO jobs (type, owner_id, payload)
        VALUES (${type}, ${ownerId}, ${t.json(payload)})
        RETURNING *
      `
      await t`SELECT pg_notify('jobs', ${String(job!.id)})`
      return job!
    }
    return tx ? run(tx) : this.sql.begin(run)
  }

  // App-specific reads go here too, e.g. the job joined with its owner entity
  // for an access check in the API.

  // Callers that must not race on the answer hold the owner's row lock.
  async hasQueued(type: JobType, ownerId: number, tx: TransactionSql): Promise<boolean> {
    const [row] = await tx<{ exists: boolean }[]>`
      SELECT EXISTS (
        SELECT 1 FROM jobs WHERE type = ${type} AND owner_id = ${ownerId} AND status = 'queued'
      ) AS exists
    `
    return row!.exists
  }

  async listByOwner(ownerId: number): Promise<Job[]> {
    return this.sql<Job[]>`
      SELECT * FROM jobs WHERE owner_id = ${ownerId} ORDER BY created_at, id
    `
  }

  // Staff retry of a failed job: a fresh start with a full attempt budget.
  // Returns null when the job does not exist or is not `failed` — a queued or
  // running job belongs to the worker.
  async requeue(id: number): Promise<Job | null> {
    return this.sql.begin(async (t) => {
      const [job] = await t<Job[]>`
        UPDATE jobs
        SET status = 'queued', attempts = 0, last_error = NULL, result = NULL,
            scheduled_at = NOW(), started_at = NULL, finished_at = NULL, updated_at = NOW()
        WHERE id = ${id} AND status = 'failed'
        RETURNING *
      `
      if (!job) {
        return null
      }
      await t`SELECT pg_notify('jobs', ${String(job.id)})`
      return job
    })
  }

  // --- consumer side (worker) ---

  // Claims the oldest due job of the given types and takes its session lock.
  // The lock survives the commit and lives as long as the session.
  async claim(lock: Sql, types: JobType[]): Promise<Job | null> {
    const [job] = await lock<Job[]>`
      UPDATE jobs
      SET status = 'running', attempts = attempts + 1, started_at = NOW(),
          finished_at = NULL, updated_at = NOW()
      WHERE id = (
        SELECT id FROM jobs
        WHERE status = 'queued' AND scheduled_at <= NOW() AND type IN ${lock(types)}
        ORDER BY scheduled_at, id
        FOR UPDATE SKIP LOCKED
        LIMIT 1
      )
      RETURNING *, pg_advisory_lock(${JOBS_LOCK_CLASS}, id)
    `
    if (!job) {
      return null
    }
    delete (job as { pgAdvisoryLock?: unknown }).pgAdvisoryLock
    return job
  }

  // All finish methods are fenced by the claimed `attempts`. They return false
  // when the job is no longer ours; the caller drops the result.
  async complete(lock: Sql, job: Job, result: postgres.JSONValue): Promise<boolean> {
    const rows = await lock`
      UPDATE jobs
      SET status = 'done', result = ${lock.json(result)}, last_error = NULL,
          finished_at = NOW(), updated_at = NOW()
      WHERE id = ${job.id} AND status = 'running' AND attempts = ${job.attempts}
      RETURNING id
    `
    return rows.length === 1
  }

  // `retry` false: a permanent error (bad payload, unsupported file) fails the
  // job at once. Otherwise it goes back to the queue with exponential backoff
  // until `maxAttempts`.
  async fail(
    lock: Sql,
    job: Job,
    error: string,
    opts: { retry: boolean; maxAttempts: number; retryBaseS: number },
  ): Promise<JobStatus | null> {
    const final = !opts.retry || job.attempts >= opts.maxAttempts
    const delayS = opts.retryBaseS * 2 ** (job.attempts - 1)
    const [row] = await lock<{ status: JobStatus }[]>`
      UPDATE jobs
      SET status = ${final ? 'failed' : 'queued'},
          last_error = ${error.slice(0, MAX_ERROR_LENGTH)},
          scheduled_at = CASE WHEN ${final} THEN scheduled_at
                              ELSE NOW() + make_interval(secs => ${delayS}) END,
          finished_at = CASE WHEN ${final} THEN NOW() ELSE NULL END,
          updated_at = NOW()
      WHERE id = ${job.id} AND status = 'running' AND attempts = ${job.attempts}
      RETURNING status
    `
    return row?.status ?? null
  }

  // Shutdown: back to the queue and give the attempt back, so a deploy does
  // not use up the retry budget.
  async release(lock: Sql, job: Job): Promise<boolean> {
    const rows = await lock`
      UPDATE jobs
      SET status = 'queued', attempts = attempts - 1, scheduled_at = NOW(),
          started_at = NULL, updated_at = NOW()
      WHERE id = ${job.id} AND status = 'running' AND attempts = ${job.attempts}
      RETURNING id
    `
    return rows.length === 1
  }

  async unlock(lock: Sql, jobId: number): Promise<void> {
    await lock`SELECT pg_advisory_unlock(${JOBS_LOCK_CLASS}, ${jobId})`
  }

  // Requeues `running` jobs that have no owner session: the owner's session
  // ended, so nobody holds the job lock. Run it on the pool, never on the
  // lock session — a session re-acquires its own locks and would sweep
  // its own live job. The attempt counts; at the cap the job fails.
  //
  // The CTE takes the row locks first (skipping rows in a claim transaction),
  // so the lock probe runs only on rows that are `running` and stable.
  async sweep(maxAttempts: number): Promise<{ id: number; status: JobStatus }[]> {
    return this.sql<{ id: number; status: JobStatus }[]>`
      WITH running AS MATERIALIZED (
        SELECT id FROM jobs WHERE status = 'running' FOR UPDATE SKIP LOCKED
      )
      UPDATE jobs j
      SET status = CASE WHEN j.attempts >= ${maxAttempts} THEN 'failed' ELSE 'queued' END,
          last_error = 'worker lost',
          scheduled_at = NOW(),
          finished_at = CASE WHEN j.attempts >= ${maxAttempts} THEN NOW() ELSE NULL END,
          updated_at = NOW()
      FROM running r
      WHERE j.id = r.id AND pg_try_advisory_xact_lock(${JOBS_LOCK_CLASS}, r.id)
      RETURNING j.id, j.status
    `
  }

  // Runs a handler's own writes in a transaction that first checks the job is
  // still ours. A run that lost its job (swept, claimed again) cannot write.
  async fenced<T>(job: Job, fn: (tx: TransactionSql) => Promise<T>): Promise<T> {
    return this.sql.begin(async (tx) => {
      const rows = await tx`
        SELECT 1 FROM jobs
        WHERE id = ${job.id} AND status = 'running' AND attempts = ${job.attempts}
        FOR UPDATE
      `
      if (rows.length === 0) {
        throw new LostOwnershipError(job.id)
      }
      return fn(tx)
    }) as Promise<T>
  }
}
```

Notes:

- `claim()` returns the advisory-lock column too (`pgAdvisoryLock`); it is deleted before the
  row is returned.
- `sweep()` locks candidate rows first (`FOR UPDATE SKIP LOCKED` in a materialized CTE), so the
  lock probe runs only on rows that are `running` and not in a claim transaction right now.
- `fenced()` runs on the pool, not on the lock session: handler writes may be long, and the lock
  session must stay free for the finish.
