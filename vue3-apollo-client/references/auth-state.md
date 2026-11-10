# Auth State with httpOnly Cookie Sessions

The API uses an AES-256-GCM encrypted httpOnly cookie for sessions. JS can't read or write the cookie. Apollo Client doesn't know auth exists — it just sends the cookie via `credentials: 'include'`.

What the frontend needs to track:

1. **Is the user logged in?** — derived from whether `me()` returns a user.
2. **Who is the user?** — name, email, role (admin vs customer), `emailVerified` flag.
3. **Has the auth state loaded yet?** — to avoid flashing "log in" on app boot.

The auth store handles (1)–(3) by caching `me()`'s result. No tokens, no expiry handling, no refresh dance.

## Boot sequence

```typescript
// in each entry .ts (MPA) or main.ts (SPA), after providing apolloClient
import { apolloClient } from "./apollo/client";
import { MeDocument } from "./graphql-generated/graphql";
import { useAuthStore } from "./stores/authStore";

async function hydrateAuth() {
  const auth = useAuthStore();
  try {
    const { data } = await apolloClient.query({
      query: MeDocument,
      fetchPolicy: "network-only",
      errorPolicy: "ignore", // anonymous responses must not throw
    });
    auth.setUser(data?.me ?? null);
  } catch {
    auth.clear();
  }
}

// Fire-and-forget — the app mounts immediately, components can react to
// `auth.loaded` once it flips true.
hydrateAuth();
```

This runs on every page load (MPA) or once on app boot (SPA). The query is cheap; the server hits its sessionMiddleware to validate the cookie and returns the current user or null.

## The `me` GraphQL document

```graphql
# src/graphql/auth.graphql
query Me {
  me {
    id
    email
    firstName
    lastName
    role
    emailVerified
  }
}
```

The resolver returns `null` for anonymous users — it does **not** throw. Anonymous is a normal state on the storefront (browsing without logging in).

## Reading auth in components

```vue
<!-- components/UserMenu.vue -->
<script setup lang="ts">
import { storeToRefs } from "pinia";
import { useAuthStore } from "@/stores/authStore";

const auth = useAuthStore();
const { user, loaded } = storeToRefs(auth);
</script>

<template>
  <!-- Don't flicker. Wait for auth.loaded before deciding. -->
  <div v-if="!loaded" class="h-6 w-20 animate-pulse rounded bg-gray-200" />
  <div v-else-if="user">
    <a href="/account">Hi, {{ user.firstName }}</a>
  </div>
  <div v-else>
    <a href="/auth/login">Log in</a>
  </div>
</template>
```

`storeToRefs` keeps reactivity when destructuring — without it, `user` and `loaded` lose their reactive binding.

## Login flow

1. User submits `/auth/login` form.
2. `login` mutation runs. API sets the cookie on the response.
3. Mutation's `update` callback stores the user in the auth store.
4. Page navigates to `/account` (or wherever).

The server's `Set-Cookie` lands in the browser automatically because the response goes through `credentials: 'include'`. JS doesn't touch the cookie.

## Logout flow

1. User clicks "Log out".
2. `logout` mutation runs. API clears the cookie.
3. Frontend clears the auth store and Apollo cache.
4. Redirect to `/` or `/auth/login`.

```typescript
// composables/useLogout.ts
import { useMutation } from "@vue/apollo-composable";

import { LogoutDocument } from "@/graphql-generated/graphql";
import { useAuthStore } from "@/stores/authStore";
import { apolloClient } from "@/apollo/client";

export function useLogout() {
  const auth = useAuthStore();
  const mutation = useMutation(LogoutDocument);

  async function logout() {
    await mutation.mutate();
    auth.clear();
    // Drop every cached query — next user (if any) gets a clean slate.
    await apolloClient.clearStore();
    window.location.assign("/");
  }

  return { logout, loading: mutation.loading };
}
```

`clearStore()` wipes the cache but does NOT refetch active queries. After this we navigate to `/`, so there are no active queries to worry about.

## Session expiry / global 401

Caught by the error link (see `client-setup.md`). When any query/mutation returns an auth error, the link clears the auth store and — if on a protected route — redirects to login. No per-component handling needed.

## Admin route guards (SPA)

The SPA admin needs route guards because Vue Router controls navigation. See `vue3-vite-app` → `routing-state.md` for the `router.beforeEach` pattern. The guard checks `auth.user?.role === 'admin'` after `auth.loaded` is true.

In the MPA storefront, route guards aren't needed for normal pages — the server-side resolvers reject unauthorized access and the error link handles the redirect. For pages that should never be rendered to anonymous users (e.g. `/account`), check `auth.user` in the page's setup and redirect early if null:

```typescript
// pages/AccountShell.vue setup
import { watchEffect } from "vue";
import { useAuthStore } from "@/stores/authStore";

const auth = useAuthStore();
watchEffect(() => {
  if (auth.loaded && !auth.user) {
    window.location.assign(`/auth/login?next=${encodeURIComponent(window.location.pathname)}`);
  }
});
```

## What the frontend never does

- Read or set cookies directly (`document.cookie`).
- Store tokens in `localStorage` or `sessionStorage`.
- Attach `Authorization` headers manually.
- Implement token refresh logic.
- Manually expire sessions.

If you find yourself doing any of these, the cookie pattern is being undermined. Stop and verify why.
