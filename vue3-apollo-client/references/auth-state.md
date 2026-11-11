# Auth State with httpOnly Cookie Sessions

The API keeps the session in an encrypted httpOnly cookie. JS cannot read or write it. Apollo
Client does not know auth exists — the browser sends the cookie with every `/graphql` request.

The frontend tracks only:

1. **Is there a user?** — `me` returns a user or `null`.
2. **Who is it?** — the fields `me` selects (email, role, `emailVerified`, …).

No tokens, no expiry handling, no refresh logic.

## The `me` document

```graphql
# src/graphql/auth.graphql
query Me {
  me {
    id
    email
    role
    emailVerified
  }
}
```

The resolver returns `null` for an anonymous visitor — it does **not** throw. Anonymous is a
normal state in a public funnel.

## Boot sequence — load, then mount

The auth store's `load()` runs `me` once (`network-only`, `errorPolicy: 'ignore'`). `main.ts`
**awaits** it before it installs the router and mounts:

```typescript
// src/main.ts
void useAuthStore()
  .load()
  .finally(() => {
    app.use(router)
    app.mount('#app')
  })
```

So the route guard and the first render already know the user: no `loaded` flag, no skeleton
for the nav, no "logged-out flash". The cost is one small request before the first paint.

The store itself: see `vue3-vite-app` → `routing-state.md` (`AuthUser` is
`NonNullable<MeQuery['me']>` from codegen).

## Reading auth in components

```vue
<!-- App.vue (nav) -->
<script setup lang="ts">
import { storeToRefs } from 'pinia'

import { useAuthStore } from '@/stores/authStore'

const { user } = storeToRefs(useAuthStore())
</script>

<template>
  <nav class="flex gap-4 text-sm">
    <template v-if="user">
      <RouterLink :to="{ name: 'places' }">My places</RouterLink>
      <span class="text-gray-500">{{ user.email }}</span>
    </template>
    <RouterLink v-else :to="{ name: 'login' }">Log in</RouterLink>
  </nav>
</template>
```

`storeToRefs` keeps reactivity when you destructure.

## Login flow

1. The login form calls the `login` mutation composable.
2. The API sets the cookie on the response; the browser stores it.
3. The composable puts the returned user into the store (`auth.setUser`).
4. The page navigates with the router to `route.query.next` or a default route.

## Logout flow

```typescript
// composables/useLogout.ts
import { useMutation } from '@vue/apollo-composable'
import { useRouter } from 'vue-router'

import { apolloClient } from '@/apollo/client'
import { LogoutDocument } from '@/graphql-generated/graphql'
import { useAuthStore } from '@/stores/authStore'

export function useLogout() {
  const auth = useAuthStore()
  const router = useRouter()
  const mutation = useMutation(LogoutDocument)

  async function logout() {
    await mutation.mutate() // the API clears the cookie
    auth.clear()
    await apolloClient.clearStore() // the next user starts with an empty cache
    await router.push({ name: 'landing' })
  }

  return { logout, loading: mutation.loading }
}
```

`clearStore()` empties the cache and does not refetch active queries.

## Session expiry

The error link handles it (see `client-setup.md`): an `UNAUTHENTICATED` error clears the store
and, on a signed-in route, redirects to login with `next`. No per-component handling.

## Guards

The router guard (`vue3-vite-app` → `routing-state.md`) keeps anonymous users out of the
signed-in route group; a staff app checks `user.role === 'admin'`. A guard is UX only — every
protected resolver checks the session on the API.

## What the frontend never does

- Read or set cookies (`document.cookie`).
- Store tokens in `localStorage` or `sessionStorage`.
- Attach `Authorization` headers.
- Implement token refresh or expiry logic.

If code does any of these, the cookie pattern is being undermined. Stop and find out why.
