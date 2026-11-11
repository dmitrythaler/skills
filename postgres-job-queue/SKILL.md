---
name: postgres-job-queue
description: A Postgres-backed job queue for Node.js (postgres.js) — no Redis. Claim with FOR UPDATE SKIP LOCKED, wake with LISTEN/NOTIFY, own a running job with a session advisory lock on a dedicated one-connection client, fence every finish with the attempts counter, and sweep jobs whose owner session is gone. No leases, no heartbeats. Use when building or changing the worker, adding a job type, enqueueing from the API, or debugging stuck, duplicated or lost jobs.
---

# Postgres Job Queue

A `jobs` table is the queue. The API inserts rows (and `NOTIFY`s); one or more worker processes
claim and run them. Fits low to moderate volume when Postgres is already in the stack.

## When to Use This Skill

- Building the worker process or the `JobDAL`
- Adding a job type (handler, deadline, idempotency rule)
- Enqueueing a job from the API, inside a business transaction
- A job is stuck in `running`, ran twice, or its result was dropped
- Deploy/shutdown behavior of the worker

## Key Components

**Schema and `JobDAL` (enqueue, claim, finish, sweep, fence):**
See [references/job-dal.md](references/job-dal.md).

**Worker process (lock session, loop, handlers, shutdown, crash):**
See [references/worker.md](references/worker.md).

## Liveness: who detects what

A worker's death is **never guessed** with leases or heartbeats. Each failure is detected by the
party that knows for sure; only host/network failure is left to a timeout, and that case is made
harmless.

| Failure                                  | Detected by                                                                        |
| ---------------------------------------- | ---------------------------------------------------------------------------------- |
| Job throws, an API call returns an error | worker `try/catch` → fenced fail                                                   |
| An API call hangs                        | the handler's own deadline (`AbortSignal`)                                         |
| Unhandled exception                      | `uncaughtException` / `unhandledRejection` → fenced fail, exit                     |
| OOM kill, SIGKILL, segfault              | kernel closes the socket → Postgres ends the session → its advisory lock is free   |
| Host dies, network cut, VM paused        | Postgres TCP keepalive (the one timeout) → lock free                               |
| Worker alive but unreachable (partition) | undetectable → the fencing token + idempotent jobs make the duplicate run harmless |

## Mechanics

1. **Claim** — one statement on the worker's **lock session**: pick the oldest due `queued` row
   with `FOR UPDATE SKIP LOCKED`, set `running`, `attempts = attempts + 1`, and take
   `pg_advisory_lock(JOBS_LOCK_CLASS, id)`. A session lock survives the commit.
2. **Run** — the handler gets an `AbortSignal` (deadline, shutdown, lost lock) and a `fenced(tx)`
   helper for its writes.
3. **Finish** — on the lock session, fenced: `WHERE id = $id AND status = 'running' AND
attempts = $claimed`. Then `pg_advisory_unlock`. **0 rows → ownership lost:** drop the result.
4. **Sweep** — before every claim, **on the pool**: `running` rows whose lock
   `pg_try_advisory_xact_lock` can take have no owner → back to `queued` (or `failed` at the cap).
5. **Wake** — `LISTEN jobs` on the pool; `NOTIFY` in the enqueue transaction (delivered on
   commit). Polling every few seconds is the fallback.

## Rules

1. **The lock session is a separate client with `max: 1`, no idle timeout, no lifetime limit, and
   an `onclose` hook.** Session locks belong to one connection; a pooled connection can be
   swapped, closed or re-used with locks still held.
2. **Never sweep on the lock session.** A session re-acquires its own advisory locks, so it would
   "sweep" its own running job.
3. **`attempts` is the fencing token.** Every finish and every handler write checks it. A run
   that lost its job (swept and claimed again) cannot write.
4. **Every job type is idempotent** — a job can run twice (partition case). Write the per-type
   rule next to the type ("overwrites X", "de-dupes by Y").
5. **Enqueue inside the business transaction** (`enqueue(type, …, tx)`): the job exists if and
   only if the business change committed, and the worker never wakes for a rolled-back row.
6. **Permanent vs retryable errors.** A handler throws `PermanentError` when a retry cannot help
   (bad payload, unsupported file) → `failed` at once. Everything else retries with exponential
   backoff (`base · 2^(n-1)`) until `maxAttempts`.
7. **Shutdown gives the attempt back.** SIGTERM: stop claiming, wait a grace period, abort, and
   release the job (`queued`, `attempts - 1`) — a deploy does not burn the retry budget.
8. **Postgres TCP keepalive ≈ 60 s** (`tcp_keepalives_idle=30`, `_interval=10`, `_count=3`); the
   Linux default is 2 h. Needs direct connections — no PgBouncer transaction pooling (session
   locks do not survive it).
9. **Job types are a literal union** in the shared types package; the worker claims only types
   that have a handler, so a new type can be enqueued before its handler ships.
10. **The advisory-lock key spaces must not collide.** Jobs use the two-key form
    `(JOBS_LOCK_CLASS, id)`; a migrations lock uses the one-key form.

## Tests to have

Two concurrent claims never get the same row · killing the owner's session → the sweep requeues
the job · a live worker's job is not swept (by its own sweep either) · a stale finish after a
re-claim updates 0 rows · retries with backoff until the cap, then `failed` · `PermanentError` →
`failed` at once · shutdown release keeps `attempts` · NOTIFY wakes the worker (poll interval set
far above the test timeout). See `nodejs-integration-tests` → `concurrency.md`.

## Related Skills

- **nodejs-db**: the client, the DAL package (`JobDAL` lives there), `connectionOptions()`
- **nodejs-integration-tests**: helpers for the tests above (`killLockOwner`, `waitFor`)
- **nodejs-local-dev-env**: compose; set the keepalive flags on the `db` service
