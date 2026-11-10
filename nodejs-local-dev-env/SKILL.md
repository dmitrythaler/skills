---
name: nodejs-local-dev-env
description: Bootstraps a Node.js local development environment using Docker Compose for all services, pnpm for package management, and pnpm workspaces for a monorepo with demo `packages/{admin,storefront,api}` structure. Use when the user asks to set up a new Node.js project, scaffold a monorepo, containerize local dev, or switch an existing project to docker compose + pnpm workspaces.
---

# nodejs-local-dev-env

Scaffolds a Node.js monorepo where **every service runs in a container** via Docker Compose and **pnpm workspaces** glue the packages together. No host-installed Node required beyond what's needed to run `pnpm install` (and even that can be done from inside a container).

## When to use

- Greenfield Node.js project setup.
- Migrating a project from host-installed services to containerized local dev.
- Adding a new workspace/service to an existing pnpm monorepo.

## Non-negotiables

1. **Docker Compose runs everything** — databases, caches, message brokers, and the app services themselves. No "install Postgres locally" steps.
2. **pnpm is the only package manager.** Enforce via `packageManager` in root `package.json` and Corepack inside containers.
3. **pnpm workspaces** for the monorepo. Root `pnpm-workspace.yaml` declares package globs. Never install deps at the root unless they are genuinely dev-tooling (eslint, prettier, husky).
4. **Secrets live in a separate compose file** (`secrets.yaml`) merged at runtime via `-f docker-compose.yaml -f secrets.yaml`. The real `secrets.yaml` is gitignored; commit `secrets.yaml.example`.

## Layout

```
<project-root>/
  tools/
    docker-compose.yaml        # services: db + api + storefront + admin
    secrets.yaml               # gitignored, overrides env for api
    secrets.yaml.example       # committed template
  pnpm-workspace.yaml
  package.json                 # root, private, pnpm scripts
  packages/
    api/          package.json  -> @<scope>/api
    storefront/   package.json  -> @<scope>/storefront
    admin/        package.json  -> @<scope>/admin
  shared/         package.json  -> @<scope>/shared  (optional)
```

## Reference files

Templates are in [`references/`](references/). Copy and adapt — do not link or symlink.

- [`references/docker-compose.yaml`](references/docker-compose.yaml) — postgres + three node services bind-mounting the repo into `/workspace`. Node services run `corepack enable && pnpm --filter <pkg> dev` so the container uses the pnpm version pinned in root `package.json`.
- [`references/secrets.yaml`](references/secrets.yaml) — an overlay compose file that only sets `environment:` on the `api` service. Pattern: run `docker compose -f docker-compose.yaml -f secrets.yaml up`. Ship `secrets.yaml.example` with placeholder values; add `secrets.yaml` to `.gitignore`.
- [`references/pnpm-workspace.yaml`](references/pnpm-workspace.yaml) — workspace globs. Add entries as the project grows; do not flatten packages into the root.

## Workflow when applying this skill

1. **Root `package.json`** — private, set `"packageManager": "pnpm@<current>"`, set `"engines": { "node": ">=<current-LTS>" }`. Add these script shortcuts:

   ```
   dk:up         docker compose -f tools/docker-compose.yaml -f tools/secrets.yaml up
   dk:up:detach  docker compose -f tools/docker-compose.yaml -f tools/secrets.yaml up -d
   dk:down       docker compose -f tools/docker-compose.yaml -f tools/secrets.yaml down
   dk:logs       docker compose -f tools/docker-compose.yaml -f tools/secrets.yaml logs -f
   dk:ps         docker compose -f tools/docker-compose.yaml -f tools/secrets.yaml ps
   ```

2. **Create folder `tools` in the project root and copy ** `docker-compose.yaml` and `secrets.yaml` into it. Keep all docker/composese related stuff there.

3. **Create the three demo workspaces** under `packages/` (`api`, `storefront`, `admin`). Each gets a minimal `package.json` with a scoped name like `@<scope>/api` and a `dev` script that matches what `docker-compose.yaml` invokes.

4. **Add `pnpm-workspace.yaml`** at the root declaring `packages/*` (and `shared` if present).

5. **Gitignore** `node_modules`, `.pnpm-store`, `secrets.yaml`, and `.env`. Commit `secrets.yaml.example`.

6. **First run:** `pnpm install` on the host (or in a throwaway node container), then `pnpm docker:up`. The bind mount means `node_modules` installed on the host is reused inside containers — verify architectures match (Alpine Node uses musl; native modules built on glibc hosts may need a container-side install).

## Gotchas worth flagging to the user

- **Native modules:** If a workspace depends on native modules (`bcrypt`, `sharp`, `better-sqlite3`), run `pnpm install` _inside_ the container at least once, or switch the image from `-alpine` to the Debian-based `node:<ver>` to get glibc.
- **Vite `--host`:** Frontend dev servers bound inside a container must be started with `--host` (or `server.host: true` in `vite.config.ts`), otherwise the port forward gets nothing to connect to.
- **Port mapping:** In the reference compose, storefront maps `3000:5173` and admin maps `3001:5173`. The left number is what the user hits in the browser; the right number is Vite's default inside the container.
- **Corepack:** Alpine Node images ship with Corepack disabled. Every service command starts with `corepack enable &&` so the pinned pnpm version resolves.
- **Secrets precedence:** `docker compose -f a.yaml -f b.yaml` merges `b` onto `a`. Putting `secrets.yaml` second means it wins — that's intended. Never put real secrets in `docker-compose.yaml`.
