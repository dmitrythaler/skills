---
name: nodejs-db
description: PostgreSQL database integration patterns for Node.js using the postgres library, implementing repository pattern, service layer, transactions, and data access best practices. Use when integrating PostgreSQL databases in Node.js applications.
---

# Node.js Database Patterns (PostgreSQL)

Comprehensive guidance for PostgreSQL integration in Node.js applications using the modern `postgres` library with repository pattern, service layer architecture, and transaction handling.

## When to Use This Skill

- Integrating PostgreSQL with Node.js applications
- Implementing repository pattern for data access
- Creating service layer for business logic
- Setting up database connection pooling
- Handling database transactions
- Building type-safe database queries
- Implementing CRUD operations
- Database migrations and schema management

## Key Components

**PostgreSQL Client:**
Refer to [references/db-client.md](references/db-client.md) for:

- Singleton PostgreSQL client setup (cached start promise)
- `DB_MIGRATE=apply|verify` — who runs the migrations
- Connection pooling configuration, `connectionOptions()` for a second client
- Health checks
- Graceful shutdown

**Data Access Layer:**
Data access layer implementing the repository pattern. See [references/dal.md](references/dal.md) for:

- User DAL with full CRUD operations
- Type-safe query methods
- Pagination support
- Search functionality
- Soft delete patterns

**Migrations:**
Database migration runner with advisory locking. See [references/migrations.md](references/migrations.md) for:

- Rules: applied vs files as sets, any mismatch stops the start, fix forward only
- Transactional migration execution (one file = one transaction)
- Advisory lock coordination across instances (all work on the lock connection)
- `verify()` and its return value
- postgres.js 4.x notes (no `begin()` on a reserved connection)
- Migration file generator utility

## Architectural Pattern

All DB code lives in **one DAL package** that every service imports (`@forqueta/dal`). Keeping
the DALs per service makes them drift. It is a **source package**: `exports` points at
`src/index.ts`, nothing is built; tsx runs it in dev and tests.

```
packages/
├── dal/                          # @forqueta/dal
│   ├── package.json              # "exports": { ".": "./src/index.ts" }
│   ├── tsconfig.json             # noEmit
│   ├── src/
│   │   ├── index.ts              # re-exports everything below
│   │   ├── db-client.ts          # PostgresClient singleton, connectionOptions(), MIGRATIONS_DIR
│   │   ├── migrations.ts         # MigrationsDAL
│   │   ├── logger.ts             # own logger, `dal` channel
│   │   ├── user.dal.ts           # one file per entity; one class even when
│   │   └── job.dal.ts            #   several services use different methods
│   ├── migrations/
│   │   ├── 2026-06-14T10:00:00.create-tables.js
│   │   └── 2026-06-14T10:01:00.seed-initial-data.js
│   └── test/                     # migrations + lock tests (testcontainers)
├── api/                          # imports @forqueta/dal; services/ = business logic
└── worker/                       # imports @forqueta/dal
```

Consequences of a source package:

- A consumer's `tsc` follows the workspace link into `packages/dal/src` and fails with TS6059
  ("not under rootDir"). Typecheck configs (`noEmit`) set `rootDir` to the repo root.
- A consumer's `tsc` build cannot emit it: the production build is a bundler or
  `node --import tsx`.
- Shared literal unions (e.g. job types) come from the `shared` types package; the DAL
  re-exports them.

## Database Setup Flow

1. **PostgresClient** (Singleton, in the DAL package)
   - Manages connection pool
   - Runs or verifies migrations on the first `getInstance()` (`DB_MIGRATE`)
   - Provides SQL instance

2. **Repository Layer** (Data Access)
   - CRUD operations
   - Query builders
   - Type-safe results

3. **Service Layer** (Business Logic)
   - Uses repositories
   - Implements business rules
   - Coordinates transactions

4. **Resolvers/Controllers** (API Layer)
   - Calls services
   - Handles HTTP/GraphQL requests
   - Returns responses

## Best Practices

1. **Use Connection Pooling**: Configure appropriate pool size
2. **Type Safety**: Use TypeScript interfaces for entities
3. **Repository Pattern**: Separate data access from business logic
4. **Service Layer**: Keep business logic in services, not repositories
5. **Transactions**: Use for multi-step operations
6. **Prepared Statements**: Enabled by default for performance
7. **Error Handling**: Catch database errors at service layer
8. **Migrations**: JS modules with `up(sql, logger)`; fix forward only, no `down`
9. **Indexes**: Add indexes for frequently queried columns
10. **Health Checks**: Monitor database connection status

## Environment Variables

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp
DB_USER=postgres
DB_PASSWORD=secret
DB_POOL_SIZE=10
DB_MIGRATE=apply          # apply (default: dev, tests, compose) | verify (production)
DB_MIGRATIONS_DIR=        # optional; default: the DAL package's migrations/ folder
```

## Related Skills

- **nodejs-server**: Express server setup and middleware
- **nodejs-graphql**: GraphQL resolvers using database services
- **javascript-testing-patterns**: Testing database code with mocks/test containers
