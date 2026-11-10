---
name: vue3-apollo-client
description: Apollo Client patterns for Vue 3 frontends — client setup with httpOnly cookie auth, GraphQL Code Generator integration, composable patterns wrapping queries and mutations, cache policies, and error handling. Use when wiring Apollo Client into a Vue app, adding a new GraphQL query/mutation, designing a composable for a data-fetching page, or making cache/error-handling decisions.
---

# Apollo Client for Vue 3

Wiring and usage patterns for Apollo Client in a Vue 3 frontend. Pairs with an API that uses httpOnly encrypted cookies for sessions (no token in localStorage, no Authorization headers). Tested patterns for a storefront MPA and an admin SPA both backed by the same GraphQL endpoint.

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
│   ├── error-link.ts        # Maps GraphQL/network errors to a user-facing channel
│   └── cache.ts             # Type policies (keyFields, merge functions)
├── graphql/
│   ├── products.graphql     # Query/mutation documents — codegen reads these
│   ├── auth.graphql
│   ├── cart.graphql
│   └── ...
├── graphql-generated/       # Codegen output — never edited by hand
│   └── operations.ts        # Typed documents + result/variables interfaces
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
        → fetch /graphql with credentials: 'include'  (cookie auto-sent)
          → API (sessionMiddleware decrypts cookie → resolver runs)
        → cache + return
      → returns { data, loading, error } reactive refs
    → composable returns refs to page
  → page hands data to dumb components
```

## Best Practices

1. **httpOnly cookie, never localStorage.** The session cookie is set by the API on login. The browser sends it automatically with `credentials: 'include'`. JS never reads or writes the auth token. Apollo doesn't know auth exists.
2. **One composable per query, one per mutation.** Don't inline `useQuery` calls in components. Composables localize the document import, variable shape, error handling, and cache policy in one place.
3. **GraphQL Code Generator on the file level.** Run `pnpm codegen` on schema changes (or watch in dev). Don't hand-write TypeScript types for query results.
4. **Cache policy is per-query, not per-app.** Catalog listing wants `cache-and-network` (show stale fast, refresh in background). Cart calculation wants `network-only` (stale prices are bad). Decide explicitly.
5. **Mutations update the cache via `update`, not via refetch.** Refetch is the lazy fallback. Cache updates keep the UI snappy.
6. **Auth state lives in a Pinia store hydrated from `me`.** The store has `user` (`AuthUser | null`) and `loaded`. Components read the store; the store is populated by a `useMe()` composable wired at app boot.
7. **Errors go through one global error-link** for network errors and auth (401 → log out + redirect). Per-query errors (validation, business rules) stay local — the composable exposes `error` and the page renders feedback.
8. **No anonymous-vs-authenticated branching in queries.** The cookie either authenticates the request or doesn't. If a query requires auth, the resolver throws `UnauthorizedError` — composable surfaces it as a normal error. If the user could be either, the resolver handles both shapes.

## Related Skills

- **vue3-vite-app**: Project setup, folder layout, Pinia, Vue Router
- **nodejs-graphql-server**: The API's cookie auth pattern this client integrates with
- **nodejs-graphql**: Schema shape the codegen reads
