### PostgreSQL Database Client

Lives in the DAL package (`packages/dal/src/db-client.ts`). Every service that talks to the DB
(api, worker, …) starts through `PostgresClient.getInstance()` — no service builds its own pool
from the `DB_*` env vars.

Rules:

- **`getInstance()` caches the promise, not the client.** Concurrent callers wait for the same
  migrate step; nobody gets a client before it is done. A failed start is not cached (the next
  call tries again) and closes its pool.
- **`DB_MIGRATE`** picks what the first `getInstance()` does:
  - `apply` (default: dev, tests, compose) — `MigrationsDAL.exec()`: run pending migrations under
    the advisory lock. It throws on any mismatch.
  - `verify` (production) — a deploy step (CI/CD job) runs the migrations; the service only calls
    `verify()` and refuses to start on any result other than 0.
  - An explicit flag, not `NODE_ENV`: the migrate policy is a deploy decision, not a runtime mode.
- **Env reads stay inside the constructor**, so importing the module in tests (which build their
  own `sql`) doesn't crash.
- **`connectionOptions()`** is exported for a service that needs a client of its own with
  different pool settings (e.g. the worker's one-connection job-lock session). It has no pool
  settings.
- **`MIGRATIONS_DIR`** defaults to the `migrations/` folder of the DAL package, resolved from
  `import.meta.url` — not from the process working directory. `DB_MIGRATIONS_DIR` overrides it.

```typescript
// packages/dal/src/db-client.ts
import { fileURLToPath } from "node:url";
import postgres, { type Options, type Sql } from "postgres";
import { MigrationsDAL } from "./migrations.js";

// The migration files of this package. DB_MIGRATIONS_DIR overrides it.
export const MIGRATIONS_DIR = fileURLToPath(new URL("../migrations", import.meta.url));

// "apply": run pending migrations at start (dev, tests, compose).
// "verify": only compare; a deploy step runs the migrations (production).
type MigrateMode = "apply" | "verify";
const MIGRATE_MODES: readonly MigrateMode[] = ["apply", "verify"];

const requireEnv = (name: string): string => {
  const v = process.env[name];
  if (!v) {
    throw new Error(`Required env var ${name} is missing`);
  }
  return v;
};

/**
 * Connection settings from the DB_* env vars, without pool settings. For a
 * client of its own, e.g. the worker's lock session.
 */
export const connectionOptions = (): Options<{}> => ({
  host: process.env.DB_HOST || "localhost",
  port: Number(process.env.DB_PORT) || 5432,
  database: requireEnv("DB_NAME"),
  username: requireEnv("DB_USER"),
  password: requireEnv("DB_PASSWORD"),
  connect_timeout: 10,
  prepare: true,
  transform: {
    column: {
      from: postgres.toCamel, // DB → JS: snake_case → camelCase
      to: postgres.fromCamel, // JS → DB: camelCase → snake_case
    },
  },
});

export class PostgresClient {
  // The promise, not the client: concurrent callers wait for the same
  // migrate step, and nobody gets a client before it is done.
  private static instance: Promise<PostgresClient> | undefined;
  private sql: Sql;
  private m: MigrationsDAL;
  private migrateMode: MigrateMode;

  private constructor() {
    // Env reads stay inside the constructor so importing this module in tests
    // (which build their own `sql` via a test helper) doesn't crash.
    const options = connectionOptions();
    const DB_POOL_SIZE = Number(process.env.DB_POOL_SIZE) || 10;
    const DB_MIGRATIONS_DIR = process.env.DB_MIGRATIONS_DIR || MIGRATIONS_DIR;
    const DB_MIGRATE = process.env.DB_MIGRATE || "apply";
    if (!MIGRATE_MODES.includes(DB_MIGRATE as MigrateMode)) {
      throw new Error(`DB_MIGRATE must be one of ${MIGRATE_MODES.join(", ")}, got "${DB_MIGRATE}"`);
    }
    this.migrateMode = DB_MIGRATE as MigrateMode;

    this.sql = postgres({ ...options, max: DB_POOL_SIZE, idle_timeout: 20 });
    this.m = new MigrationsDAL(this.sql, DB_MIGRATIONS_DIR, options.database!);
  }

  public static getInstance(): Promise<PostgresClient> {
    PostgresClient.instance ??= PostgresClient.create().catch((err) => {
      // A failed start is not cached: the next call tries again.
      PostgresClient.instance = undefined;
      throw err;
    });
    return PostgresClient.instance;
  }

  private static async create(): Promise<PostgresClient> {
    const client = new PostgresClient();
    try {
      await client.migrate();
      return client;
    } catch (err) {
      await client.close().catch(() => {}); // the original error matters
      throw err;
    }
  }

  private async migrate(): Promise<void> {
    if (this.migrateMode === "apply") {
      await this.m.exec();
      return;
    }
    // booting on a schema that doesn't match the code is worse than not booting.
    const diff = await this.m.verify();
    if (diff !== 0) {
      throw new Error("Migrations discrepancy");
    }
  }

  public getSQL(): Sql {
    return this.sql;
  }

  public async close(): Promise<void> {
    await this.sql.end();
  }

  public async healthCheck(): Promise<boolean> {
    try {
      await this.sql`SELECT 1`;
      return true;
    } catch {
      return false;
    }
  }
}
```

#### A second client with its own settings

```typescript
// packages/worker/src/dal/db-client.ts — one connection that holds session locks
import postgres, { type Sql } from "postgres";
import { connectionOptions } from "@forqueta/dal";

export function createLockSql(onClose: () => void): Sql {
  return postgres({
    ...connectionOptions(),
    max: 1,
    idle_timeout: 0, // the connection must never close on its own
    max_lifetime: 0,
    onclose: onClose, // the session and its locks are gone
  });
}
```
