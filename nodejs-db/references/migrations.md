## Migrations

Migration files are JS modules (`export async function up(sql, logger)`) in the DAL package's
`migrations/` folder, named `<ISO timestamp>.<hint>.js` so the file name order is the creation
order. `MigrationsDAL` lives next to the client (`packages/dal/src/migrations.ts`).

### Rules (decided — do not re-litigate)

- **Applied migrations and files are compared as sets**, not "everything after the last applied
  name". `pending = files − applied` (in file name order), `unknown = applied − files`. A file
  merged late that sorts before already applied ones (two branches, deployed in the other order)
  is still applied.
- **Any mismatch stops the start.** `exec()` throws when `unknown` is not empty; `getInstance()`
  in `verify` mode throws on any non-zero `verify()`. An applied migration without a file means a
  bad merge or a version conflict — that build must not run.
- **Fix forward only.** A deploy that applied a migration cannot be rolled back by redeploying the
  previous version: the old code sees an applied migration without a file and refuses to start.
  There are no `down` migrations.
- **Who runs them:** `DB_MIGRATE=apply` (dev, tests, compose) — every service runs `exec()` in its
  first `getInstance()`, coordinated by the advisory lock. `DB_MIGRATE=verify` (production) — a
  CI/CD job runs them before the deploy; services only verify. See `db-client.md`.
- **One file = one transaction.** `up()`, then the `INSERT` into `migrations`, then `COMMIT`. A
  failure rolls back that file only; earlier files stay applied.

### The lock

- `pg_try_advisory_lock` on a **reserved** connection (session locks belong to a connection). The
  lock id is a hash of database name + table name.
- **All of `exec()` runs on that reserved connection** — create table, read applied names, every
  migration. The lock and the work live and die together, and a pool of 1 cannot deadlock
  (tested with `max: 1`).
- Advisory locks are **cooperative**: they block nothing in Postgres, only other `exec()` calls.
- **The waiter** (lock not acquired) blocks on `pg_advisory_lock`, releases it at once, then runs
  `verify()` on the same reserved connection and throws `"Migrations discrepancy"` unless it
  returns 0. So when the lock holder's migration failed, the waiter does not start on the old
  schema.
- No wait timeout: the deploy/CI timeouts cover a stuck holder.

### `verify()` return value

`> 0` — files not applied (code ahead of the schema); `< 0` — minus the applied migrations without
a file (code behind); `0` — they match. When both occur, the pending count wins. `verify()` never
throws on a mismatch (only on a DB / file system error) and creates nothing (a missing
`migrations` table means nothing is applied). The caller decides to throw.

### postgres.js 4.x notes

- `ReservedSql` has **no `begin()`** (the 3.4.x type said it had; the runtime never did). Open the
  transaction by hand on the reserved connection: `BEGIN` / `COMMIT` / `ROLLBACK`. A manual
  `BEGIN` on the pool is rejected (`UNSAFE_TRANSACTION`).
- `ReservedSql` is not assignable to `Sql`: type the parameters `ReservedSql` (or `Sql | ReservedSql`).

## Migration implementation

```typescript
// packages/dal/src/migrations.ts
import { extname, resolve, join } from "node:path";
import { readdir } from "node:fs/promises";
import crypto from "node:crypto";
import { type Sql, type ReservedSql } from "postgres";

import { logger } from "./logger.js";

export type Migration = {
  id: number;
  fileName: string;
  executedAt: Date;
};

export class MigrationsDAL {
  private static readonly tableName: string = "migrations";
  private readonly lockId: number;
  private readonly migDir: string;
  private sql: Sql;

  /**
   * PostgreSQL advisory locks are session-scoped; acquire/release must happen
   * on the same connection — hence the reserved connection passed in.
   */
  private async acquireLock(sql: ReservedSql): Promise<boolean> {
    const [row] = await sql`
      SELECT pg_try_advisory_lock(${this.lockId}) as acquired
    `;
    logger.dal.debug(`Lock ${this.lockId} ${row!.acquired ? "" : "not "}acquired.`);
    return row!.acquired;
  }

  private async releaseLock(sql: ReservedSql): Promise<boolean> {
    const [lock] = await sql`
      SELECT pg_advisory_unlock(${this.lockId}) as released
    `;
    if (!lock!.released) {
      logger.dal.warn(`WTF: Failed to release lock ${this.lockId}, it was not held!`);
    } else {
      logger.dal.debug(`Lock ${this.lockId} released.`);
    }
    return lock!.released;
  }

  private async waitLock(sql: ReservedSql): Promise<void> {
    await sql`
      SELECT pg_advisory_lock(${this.lockId})
    `;
    const [lock] = await sql`
      SELECT pg_advisory_unlock(${this.lockId}) as released
    `;
    if (!lock!.released) {
      logger.dal.warn(`WTF: Failed to release lock ${this.lockId}, it was not held!`);
    }
  }

  private async createTable(sql: ReservedSql): Promise<void> {
    try {
      await sql`
        CREATE TABLE IF NOT EXISTS ${sql(MigrationsDAL.tableName)} (
          id SERIAL PRIMARY KEY,
          name TEXT,
          applied_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
        )
      `;
      logger.dal.info(`Migration table "${MigrationsDAL.tableName}" successfully initialized.`);
    } catch (er) {
      logger.dal.error(`Migrations table "${MigrationsDAL.tableName}" creation error:`, er);
      throw er;
    }
  }

  private async loadFilesList(): Promise<string[]> {
    try {
      return (await readdir(this.migDir))
        .filter((name) => extname(name).toLowerCase() === ".js")
        .sort();
    } catch (er) {
      logger.dal.error(`Error reading "${resolve(this.migDir)}" directory!`);
      throw er;
    }
  }

  /**
   * Collects and returns:
   * - pending: files not applied, in file name order;
   * - unknown: applied migrations without a file, in the order applied.
   */
  private async pendingAndUnknown(
    sql: Sql | ReservedSql,
  ): Promise<{ pending: string[]; unknown: string[] }> {
    const files = await this.loadFilesList();
    let applied: string[];
    try {
      const [table] = await sql<{ exists: boolean }[]>`
        SELECT to_regclass(${MigrationsDAL.tableName}) IS NOT NULL AS exists
      `;
      applied = table!.exists
        ? (
            await sql<{ name: string }[]>`
              SELECT name FROM ${sql(MigrationsDAL.tableName)} ORDER BY id
            `
          ).map((r) => r.name)
        : [];
    } catch (er) {
      logger.dal.error(
        `Error retrieving executed migrations from "${MigrationsDAL.tableName}" table!`,
      );
      throw er;
    }
    const appliedSet = new Set(applied);
    const fileSet = new Set(files);
    return {
      pending: files.filter((f) => !appliedSet.has(f)),
      unknown: applied.filter((a) => !fileSet.has(a)),
    };
  }

  /**
   * Runs one migration on the lock connection, so the lock and the work live
   * and die together. A reserved connection has no `begin()`, so the
   * transaction is opened and closed by hand.
   */
  private async execOne(fileName: string, sql: ReservedSql): Promise<number> {
    const { up } = await import(resolve(join(this.migDir, fileName)));
    if (!up) {
      throw new Error(`Migration "${fileName}" does not export "up" function`);
    }
    await sql`BEGIN`;
    try {
      await up(sql, logger.dal);
      await sql`
        INSERT INTO ${sql(MigrationsDAL.tableName)} (name)
          VALUES (${fileName})
      `;
      await sql`COMMIT`;
    } catch (error) {
      logger.dal.error(`Migration "${fileName}" failed:`, (<Error>error).toString());
      // The connection can be gone already; the original error matters.
      await sql`ROLLBACK`.catch(() => {});
      throw error;
    }
    logger.dal.info(`Migration "${fileName}" applied.`);
    return 1;
  }

  /**
   * The database name is used to create a hash for lock id generation, so
   * multiple instances of the app coordinate migration operations via advisory locks.
   */
  constructor(sql: Sql, migrationDir: string, database: string) {
    this.sql = sql;
    const hash = crypto
      .createHash("SHAKE128", { outputLength: 6 })
      .update(database + MigrationsDAL.tableName)
      .digest("hex");
    this.lockId = parseInt(hash, 16);
    this.migDir = migrationDir;
  }

  /**
   * Initializes the migrations table and applies any pending migrations.
   */
  async exec(): Promise<number> {
    // get 1 reserved connection from the pool
    const reserved = await this.sql.reserve();
    let count = 0;
    try {
      const acquired = await this.acquireLock(reserved);
      if (!acquired) {
        logger.dal.info("Migration operations locked, waiting for unlock...");
        await this.waitLock(reserved);
        logger.dal.info("DB unlocked, migrations coherence checking...");
        // check for unapplied or unknown migrations
        const diff = await this.verify(reserved);
        if (diff !== 0) {
          throw new Error("Migrations discrepancy");
        }
        logger.dal.info("DB green");
        return 0;
      }
      try {
        await this.createTable(reserved);
        const { pending: filesToExecute, unknown } = await this.pendingAndUnknown(reserved);
        if (unknown.length) {
          throw new Error(
            `${unknown.length} files not found for the applied migration(s): ${unknown.join(", ")}`,
          );
        }
        for (const file of filesToExecute) {
          count += await this.execOne(file, reserved);
        }
        logger.dal.info(`${count} migrations totally applied.`);
      } finally {
        await this.releaseLock(reserved);
      }
    } finally {
      // release that reserved connection back to the pool
      reserved.release();
    }
    return count;
  }

  /**
   * Compares the migration files with the applied migrations; applies nothing,
   * creates nothing, throws only on a DB or file system error. Returns:
   * - > 0: the number of files not applied yet (code ahead of the schema);
   * - < 0: minus the number of applied migrations without a file (code behind
   *   the schema, e.g. an old instance during a rolling deploy);
   * - 0: the files and the applied migrations match.
   * When both occur, the files not applied win: that state is the dangerous one.
   */
  async verify(reserved?: ReservedSql): Promise<number> {
    const { pending, unknown } = await this.pendingAndUnknown(reserved || this.sql);
    // The caller gets counts only, so the names go to the log.
    if (pending.length) {
      logger.dal.warn(`Migrations not applied: ${pending.join(", ")}`);
    }
    if (unknown.length) {
      logger.dal.warn(`Applied migrations without a file: ${unknown.join(", ")}`);
    }
    return pending.length || -unknown.length || 0; // `|| 0`: no -0
  }

  /**
   * Retrieves the list of applied migrations (mainly for testing).
   */
  async getExecuted(): Promise<Migration[]> {
    const sql = this.sql;
    return sql`
      SELECT id, name, applied_at FROM ${sql(MigrationsDAL.tableName)}
      ORDER BY id ASC
    ` as unknown as Promise<Migration[]>;
  }
}
```

### small util to generate migration file template

```typescript
import { argv } from "node:process";
import { writeFileSync } from "node:fs";
import { fileURLToPath } from "node:url";

//  ---------------------------------
const migHint = argv[2];
if (!migHint) {
  console.error('Error: Migration hint should be provided, like "create root user"\n');
  process.exit(1);
}

const migDate = new Date().toISOString().slice(0, -5);
const fileName = `${migDate}.${migHint
  .toLowerCase()
  .replace(/[ _.@#^$%&*()]/g, "-")
  .replace(/--+/g, "-")
  .replace(/^-+|-+$/g, "")}.js`;

const baseContent = `
export const up = async (sql, logger) => {
  await sql\`
    CREATE TABLE IF NOT EXISTS "public"."users" (
      id SERIAL PRIMARY KEY,
      email TEXT NOT NULL UNIQUE,
      first_name TEXT,
      last_name TEXT,
      username TEXT,
      password TEXT NOT NULL,
      is_active BOOLEAN DEFAULT TRUE,
      created_by uuid DEFAULT NULL,
      created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP WITH TIME ZONE DEFAULT NULL,
      last_login TIMESTAMP WITH TIME ZONE DEFAULT NULL
    );
    CREATE INDEX idx_users_email ON users(email);
    CREATE INDEX idx_users_username ON users(username);
    CREATE INDEX idx_users_created_at ON users(created_at);
  \`
  logger.info('Users table initialized')
}
`;
const absDirname = fileURLToPath(new URL("../migrations/", import.meta.url));
console.log(`Creating new empty migration at ${absDirname}${fileName}`);

writeFileSync(`${absDirname}${fileName}`, baseContent);
console.log("done\n");
```
