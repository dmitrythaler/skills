# Apollo Client Setup

## Install

```bash
pnpm --filter <package> add @apollo/client @vue/apollo-composable graphql
```

`@apollo/client` is the core. `@vue/apollo-composable` is the Vue 3 Composition-API binding
(`useQuery`, `useMutation`, …). `graphql` is the peer dependency for parsing.

## Client construction

```typescript
// src/apollo/client.ts
import { ApolloClient, HttpLink, InMemoryCache, from } from '@apollo/client/core'

import { errorLink } from './error-link'

// Same origin (the Vite proxy in dev, the host's reverse proxy in production).
// `include` still sends the httpOnly cookies if the API moves to another origin.
const httpLink = new HttpLink({ uri: '/graphql', credentials: 'include' })

export const apolloClient = new ApolloClient({
  link: from([errorLink, httpLink]),
  cache: new InMemoryCache(), // add typePolicies (apollo/cache.ts) only when needed
  defaultOptions: {
    watchQuery: { fetchPolicy: 'cache-first', errorPolicy: 'all' },
    query: { fetchPolicy: 'cache-first', errorPolicy: 'all' },
    mutate: { errorPolicy: 'all' },
  },
  connectToDevTools: import.meta.env.DEV,
})
```

### Why a relative `/graphql`

The API is on the **same origin** as the app: the Vite dev server proxies `/graphql` to the API
(`API_URL`, see `vue3-vite-app` → `vite-config.md`), and the production host does the same.

- No CORS preflight, no API URL in the client bundle, no `VITE_API_URL`.
- The API still checks the `Origin` header (browsers send it on every POST, the proxy forwards
  it): production `ALLOWED_ORIGINS` must list the app origins.

Only if the API must be on another origin: set `uri` to it, keep `credentials: 'include'`, and
the API must answer with `Access-Control-Allow-Origin: <exact origin>` (not `*`) and
`Access-Control-Allow-Credentials: true`. Every POST then costs a preflight. `SameSite=Strict`
still works across subdomains of one site (`app.` → `api.example.com`), not across different
sites. Prefer the proxy.

## Providing the client to the app

```typescript
// src/main.ts
import { DefaultApolloClient } from '@vue/apollo-composable'
import { apolloClient } from './apollo/client'

app.provide(DefaultApolloClient, apolloClient)
```

`useQuery` / `useMutation` pick the client up through `inject`. Code outside components (stores,
the error link) imports `apolloClient` directly.

## Error link — global handling only

Only two things are global: a lost session, and logging. Every other GraphQL error stays with the
composable that made the call.

```typescript
// src/apollo/error-link.ts
import { onError } from '@apollo/client/link/error'

import { router } from '@/router'
import { useAuthStore } from '@/stores/authStore'

// Session gone → forget the user, and leave the signed-in area.
export const errorLink = onError(({ graphQLErrors, networkError, operation }) => {
  for (const err of graphQLErrors ?? []) {
    if (err.extensions?.code === 'UNAUTHENTICATED') {
      useAuthStore().clear()
      const route = router.currentRoute.value
      if (route.meta.owner) {
        void router.push({ name: 'login', query: { next: route.fullPath } })
      }
    }
    if (import.meta.env.DEV) {
      console.warn('[graphql]', operation.operationName, err.message)
    }
  }
  if (networkError && import.meta.env.DEV) {
    console.error('[network]', operation.operationName, networkError)
  }
})
```

- Match on `extensions.code` (set by the API's error classes), never on message text.
- Redirect with the router and only from routes of the signed-in group (`meta.owner`); a public
  page stays where it is.

## Cache type policies

The default identity (`__typename` + `id`) works for most entities. Add `apollo/cache.ts` with
`typePolicies` only for a real need — typically a paginated list field:

```typescript
// src/apollo/cache.ts
import type { TypePolicies } from '@apollo/client/cache'

export const typePolicies: TypePolicies = {
  Query: {
    fields: {
      // Offset pagination: merge each page into the cached list.
      items: {
        keyArgs: ['filter'],
        merge(existing, incoming, { args }) {
          const offset = args?.offset ?? 0
          const merged = existing ? existing.items.slice() : []
          for (let i = 0; i < incoming.items.length; i++) {
            merged[offset + i] = incoming.items[i]
          }
          return { ...incoming, items: merged }
        },
      },
    },
  },
}
```

Test a merge function: go to page 2, leave, come back — the cache must give the merged list.

## When to bust the cache

Picked per mutation:

1. **`update` callback** — fastest UX. The mutation writes into the cache.
2. **`refetchQueries`** — simpler; costs a round trip.
3. **`apolloClient.refetchQueries({ include: [...] })`** — for effects across pages.

See `composables.md` for examples.
