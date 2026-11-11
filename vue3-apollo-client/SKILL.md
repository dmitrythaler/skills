---
name: vue3-apollo-client
description: Apollo Client patterns for Vue 3 frontends — client setup with httpOnly cookie auth, GraphQL Code Generator integration, composable patterns wrapping queries and mutations, cache policies, and error handling. Use when wiring Apollo Client into a Vue app, adding a new GraphQL query/mutation, designing a composable for a data-fetching page, or making cache/error-handling decisions.
---

# Apollo Client for Vue 3

Wiring and usage patterns for Apollo Client in a Vue 3 frontend. Pairs with an API that uses httpOnly encrypted cookies for sessions (no token in localStorage, no Authorization headers). Tested patterns for a storefront SPA and an admin SPA, both calling the same GraphQL endpoint on their own origin (`/graphql`, proxied to the API).

## When to Use This Skill

- Setting up Apollo Client for a new Vue 3 frontend package
- Adding a new query or mutation composable
- Designing the cache policy for a page (cache-first vs network-only)
- Integrating GraphQL Code Generator for typed queries
- Handling auth state when the session lives in an httpOnly cookie
- Mapping API errors to UI feedback (validation, auth, network)

## Key Components

**Client setup — wiring, error link, cache, cookie auth:**
See [references/client-setup.md](references/client-setup.md).

**GraphQL Code Generator — config and workflow:**
See [references/codegen.md](references/codegen.md).

**Composables — query and mutation patterns:**
See [references/composables.md](references/composables.md).

**Auth state — cookie session integration, `me` hydration:**
See [references/auth-state.md](references/auth-state.md).

## Architectural Pattern

```
src/
├── apollo/
│   ├── client.ts            # ApolloClient instance + links + cache config
│   ├── error-link.ts        # Global: lost session → clear user + redirect; dev logging
│   └── cache.ts             # Type policies — only when a list needs a merge function
├── graphql/
│   ├── products.graphql     # Query/mutation documents — codegen reads these
│   ├── auth.graphql
│   └── ...
├── graphql-generated/       # Codegen output — committed, never edited by hand
│   ├── graphql.ts           # Typed documents + result/variables types
│   ├── gql.ts
│   └── index.ts
├── composables/
│   ├── useProduct.ts        # One composable per query
│   ├── useProducts.ts
│   ├── useLogin.ts          # One composable per mutation
│   └── ...
└── ...
```

## Data Flow

```
Page (e.g. CatalogPage.vue)
  → composable (e.g. useProducts({ filter, page }))
    → useQuery(ProductsDocument, variables)
      → ApolloClient
        → fetch /graphql (same origin, via proxy) with credentials: 'include'
          → API (sessionMiddleware decrypts cookie → resolver runs)
        → cache + return
      → returns { data, loading, error } reactive refs
    → composable returns refs to page
  → page hands data to dumb components
```

## Best Practices

1. **httpOnly cookie, never localStorage.** The session cookie is set by the API on login. The browser sends it automatically; the client calls the same-origin `/graphql`, so there is no CORS preflight; the API still checks `Origin` against its allowlist. JS never reads or writes the auth token. Apollo doesn't know auth exists.
2. **One composable per query, one per mutation.** Don't inline `useQuery` calls in components. Composables localize the document import, variable shape, error handling, and cache policy in one place.
3. **GraphQL Code Generator, output committed.** Run `pnpm codegen` after a schema or `.graphql` change and commit the output; `dev` and `build` do not run it. Don't hand-write TypeScript types for query results.
4. **Cache policy is per-query, not per-app.** A listing wants `cache-and-network` (show stale fast, refresh in background). Status that changes under the user (a running job) wants `network-only` or polling. Decide explicitly.
5. **Mutations update the cache via `update`, not via refetch.** Refetch is the lazy fallback. Cache updates keep the UI snappy.
6. **Auth state lives in a Pinia store hydrated from `me`.** The store has `user` (`AuthUser | null`) and a `load()` action. `main.ts` awaits `load()` before it mounts, so there is no `loaded` flag.
7. **One global error link, for the lost session only** (`extensions.code === 'UNAUTHENTICATED'` → clear the user, router redirect from signed-in routes) plus dev logging. Per-query errors (validation, business rules) stay local — the composable exposes `error` and the page renders feedback.
8. **No anonymous-vs-authenticated branching in queries.** The cookie either authenticates the request or doesn't. If a query requires auth, the resolver throws `UnauthorizedError` — composable surfaces it as a normal error. If the user could be either, the resolver handles both shapes.

## Related Skills

- **vue3-vite-app**: Project setup, folder layout, Pinia, Vue Router
- **nodejs-graphql-server**: The API's cookie auth pattern this client integrates with
- **nodejs-graphql**: Schema shape the codegen reads
