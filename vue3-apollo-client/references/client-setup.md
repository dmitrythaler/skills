# Apollo Client Setup

## Install

```bash
pnpm --filter <package> add @apollo/client @vue/apollo-composable graphql
```

`@apollo/client` is the core. `@vue/apollo-composable` is the Vue 3 Composition-API binding (provides `useQuery`, `useMutation`, etc.). `graphql` is the peer dependency for parsing.

## Client construction

```typescript
// src/apollo/client.ts
import { ApolloClient, HttpLink, InMemoryCache, from } from "@apollo/client/core";

import { errorLink } from "./error-link";
import { typePolicies } from "./cache";
import { config } from "@/config";

const httpLink = new HttpLink({
  uri: config.apiUrl,
  // CRITICAL: sends and receives the httpOnly auth cookie automatically.
  // Without this, the server sees every request as anonymous.
  credentials: "include",
});

export const apolloClient = new ApolloClient({
  link: from([errorLink, httpLink]),
  cache: new InMemoryCache({ typePolicies }),
  // Sensible defaults; per-query can still override.
  defaultOptions: {
    watchQuery: { fetchPolicy: "cache-first", errorPolicy: "all" },
    query: { fetchPolicy: "cache-first", errorPolicy: "all" },
    mutate: { errorPolicy: "all" },
  },
  // Dev-only — wires Apollo Client devtools extension. Disabled in prod for perf.
  connectToDevTools: import.meta.env.DEV,
});
```

`credentials: 'include'` is **mandatory** — same-origin defaults to `same-origin` which does not send cross-origin cookies, and `omit` strips even same-origin cookies. With it, the cookie set on `/auth/login` is sent on every subsequent `/graphql` request.

For CORS to work with credentials, the API must:

- Set `Access-Control-Allow-Origin` to the specific origin (not `*`)
- Set `Access-Control-Allow-Credentials: true`

The existing API CORS middleware (`nodejs-graphql-server`) already handles this.

## Providing the client to the app

```typescript
// in each entry .ts (MPA) or main.ts (SPA)
import { createApp } from "vue";
import { DefaultApolloClient } from "@vue/apollo-composable";

import { apolloClient } from "./apollo/client";
import App from "./App.vue";

const app = createApp(App);
app.provide(DefaultApolloClient, apolloClient);
app.mount("#app");
```

Components use `useQuery` / `useMutation` from `@vue/apollo-composable` — they pick up the client via `inject`.

## Error link — network + auth global handling

```typescript
// src/apollo/error-link.ts
import { onError } from "@apollo/client/link/error";

import { useAuthStore } from "@/stores/authStore";

export const errorLink = onError(({ graphQLErrors, networkError, operation }) => {
  // GraphQL errors: log for visibility, but let composables surface them locally.
  // Exception: auth errors trigger a global logout + redirect to login.
  if (graphQLErrors) {
    for (const err of graphQLErrors) {
      if (
        err.extensions?.code === "UNAUTHENTICATED" ||
        err.message.toLowerCase().includes("not authenticated")
      ) {
        // Clear local cached user, redirect to login on protected pages.
        // The server has already invalidated/rejected the session.
        const auth = useAuthStore();
        auth.clear();
        // Only redirect if we're not already on a public page.
        if (!window.location.pathname.startsWith("/auth/")) {
          window.location.assign(
            `/auth/login?next=${encodeURIComponent(window.location.pathname)}`,
          );
        }
      }
      if (import.meta.env.DEV) {
        console.warn("[graphql]", operation.operationName, err.message);
      }
    }
  }

  if (networkError) {
    // Surface separately from GraphQL errors — usually means API is down,
    // or the user is offline. Composables can render a banner; we just log here.
    if (import.meta.env.DEV) {
      console.error("[network]", operation.operationName, networkError);
    }
  }
});
```

## Cache type policies

Type policies define identity (`keyFields`) and merge behavior. Default behavior (merge by `__typename` + `id`) works for most entities; override only where it doesn't.

```typescript
// src/apollo/cache.ts
import type { TypePolicies } from "@apollo/client/cache";

export const typePolicies: TypePolicies = {
  Query: {
    fields: {
      // Pagination merge — when paginating `products` query, merge incoming
      // page into the cached list. Without this, the cache overwrites on every
      // page change. Adjust to your pagination shape (offset or cursor).
      products: {
        keyArgs: ["filter"],
        merge(existing, incoming, { args }) {
          const offset = args?.offset ?? 0;
          const merged = existing ? existing.items.slice() : [];
          for (let i = 0; i < incoming.items.length; i++) {
            merged[offset + i] = incoming.items[i];
          }
          return { ...incoming, items: merged };
        },
      },
    },
  },
  // Most entities inherit the default keyFields: ['id']. Override only if needed:
  // Customer: { keyFields: ['id'] },  // already default — don't bother
};
```

Pagination merge functions are subtle. Test by paginating to page 2, then navigating away and back — the cache should produce the merged list.

## When to bust the cache

Three options, picked per-mutation:

1. **`update` callback** — fastest UX. The mutation writes directly into the cache.
2. **`refetchQueries`** — the cache is invalidated and refetched. Round-trip, but simpler.
3. **Manual `client.refetchQueries({ include: [...] })`** — for cross-component invalidation.

See `composables.md` for examples.
