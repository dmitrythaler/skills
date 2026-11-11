---
name: vue3-vite-app
description: Scaffold and structure a Vue 3 + Vite + TypeScript app with Tailwind, Vue Router, and Pinia. Default is one SPA with route groups (public vs signed-in) and a same-origin /graphql proxy; MPA only as an option when public pages need SEO. Use when setting up a new Vue 3 frontend package, adding routes or route groups, or making project-wide layout decisions (routing, state, styling, folder conventions).
---

# Vue 3 + Vite App Setup

Project scaffolding and structural conventions for Vue 3 apps using Vite, TypeScript, Tailwind,
Vue Router, and Pinia. No SSR.

**Default: one SPA per audience-facing app.** Several audiences that share one app (e.g. anonymous
visitors and signed-in owners) are **route groups** in one router, not separate apps. **MPA** —
one HTML entry per page — is an option only when public pages must be indexed by search engines.

## When to Use This Skill

- Setting up a new Vue 3 frontend package in the monorepo
- Adding routes, a route group, or a route guard
- Configuring Tailwind for a Vue 3 app
- Setting up Pinia (auth store, client-only persisted state)
- Wiring the dev server to the API (same-origin proxy)
- Establishing folder conventions and `<script setup>` style guide

## Key Components

**Vite configuration (SPA, API proxy, env handling, build, MPA option):**
See [references/vite-config.md](references/vite-config.md).

**Tailwind setup and design-token approach:**
See [references/tailwind.md](references/tailwind.md).

**Vue Router and Pinia patterns (route groups, guard, auth store):**
See [references/routing-state.md](references/routing-state.md).

**Folder layout, naming, `<script setup>` conventions:**
See [references/conventions.md](references/conventions.md).

## Architectural Pattern

```
packages/storefront/
├── index.html                       # the only HTML entry
├── vite.config.ts                   # vue + tailwind plugins, @ alias, /graphql proxy
├── codegen.ts                       # see vue3-apollo-client
├── src/
│   ├── main.ts                      # Pinia + Apollo, load user, then router + mount
│   ├── App.vue                      # shell: header/nav + <RouterView />
│   ├── router/index.ts              # all routes; route groups via meta; one guard
│   ├── pages/                       # route components (PascalCase.vue)
│   │   └── owner/                   # pages of the signed-in group
│   ├── components/                  # shared building blocks (PascalCase.vue)
│   ├── composables/                 # useX() — one per query/mutation
│   ├── stores/                      # Pinia stores (authStore, ...)
│   ├── apollo/                      # client + error link (see vue3-apollo-client)
│   ├── graphql/                     # .graphql documents
│   ├── graphql-generated/           # codegen output, committed, never edited
│   └── styles/main.css              # Tailwind import + global resets only
```

A staff/admin panel is a **separate** SPA package with the same shape and a role-checking guard.

## Best Practices

1. **One SPA, route groups, no SSR.** Public and signed-in pages live in one router; signup/login
   moves the user between groups without a page load. Choose MPA only for an SEO need.
2. **One origin for the API.** The client calls relative `/graphql`; the Vite dev server (and the
   production host) proxies it to the API: no CORS preflight, no API URL in the bundle. The API
   keeps its `Origin` allowlist (the app origins in production). The proxy target is `API_URL`
   (dev-server only), never a `VITE_*` var.
3. **Load the user before mounting.** `main.ts` awaits `useAuthStore().load()`, then installs the
   router and mounts. The guard decides once; no `loaded` flag, no flicker.
4. **Pinia for cross-component state, composables for queries.** Stores hold long-lived state
   (auth user, client-only drafts). Composables wrap async. Do not copy query results into stores.
5. **No persistence for auth.** The httpOnly cookie is the truth; the store caches `me` only.
   `pinia-plugin-persistedstate` is for client-only state.
6. **Tailwind utility-first, no `@apply` chains** — keep classes in templates. Extract a component
   when the same combination appears 3+ times.
7. **`<script setup lang="ts">` everywhere** — no Options API, no separate `<script>` block.
8. **Strict TypeScript, inheriting from repo root** — `tsconfig.json` extends
   `../../tsconfig.base.json`; `vue-tsc --noEmit` is the type gate.
9. **Folder conventions:**
   - Components: `PascalCase.vue` in `components/`
   - Pages: `PascalCase.vue` in `pages/`
   - Composables: `useX.ts` in `composables/`
   - Stores: `xStore.ts` in `stores/`
   - All other filenames kebab-case

## Related Skills

- **vue3-apollo-client**: Apollo Client wiring, composables, codegen, cookie auth
- **nodejs-local-dev-env**: Monorepo bootstrap and the compose services (`API_URL` for the proxy)
