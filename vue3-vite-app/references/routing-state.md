# Vue Router + Pinia Patterns

## Vue Router — SPA with route groups

One router for the whole app. Audiences are **route groups** marked by `meta`, not separate
apps: e.g. a public group (landing, funnel, login) and an owner group behind a guard. Moving from
one group to the other (signup, login) is a router navigation, not a page load.

```typescript
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

import { useAuthStore } from '@/stores/authStore'

declare module 'vue-router' {
  interface RouteMeta {
    // Owner area: needs a signed-in user.
    owner?: boolean
  }
}

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'landing', component: () => import('@/pages/LandingPage.vue') },
    { path: '/login', name: 'login', component: () => import('@/pages/LoginPage.vue') },
    {
      path: '/places',
      meta: { owner: true }, // children inherit it through to.meta
      children: [
        { path: '', name: 'places', component: () => import('@/pages/owner/PlacesPage.vue') },
      ],
    },
    {
      path: '/:path(.*)*',
      name: 'not-found',
      component: () => import('@/pages/NotFoundPage.vue'),
    },
  ],
})

// main.ts loads the user before the router starts, so `user` is known here.
router.beforeEach((to) => {
  if (to.meta.owner && !useAuthStore().user) {
    return { name: 'login', query: { next: to.fullPath } }
  }
})
```

Rules:

- **Type `RouteMeta`** with module augmentation — no string-keyed `meta` lookups.
- **Lazy-load pages** with `() => import(...)`.
- **Navigate by `name`**, not by path strings.
- **The guard is UX, not security.** Every protected resolver checks the session on the API.
- A role-gated app (staff admin) uses the same guard with `useAuthStore().user?.role === 'admin'`.

## Pinia stores

Convention: one store per file in `stores/`, named `xStore.ts`, exporting `useXStore()`.

### Auth store — no persistence

Auth uses an httpOnly cookie set by the API. JS cannot read the cookie. The store only caches the
result of the `me` query so components and the guard can read `user` synchronously. The type
comes from codegen, not a hand-written interface.

```typescript
// stores/authStore.ts
import { defineStore } from 'pinia'

import { apolloClient } from '@/apollo/client'
import { MeDocument, type MeQuery } from '@/graphql-generated/graphql'

export type AuthUser = NonNullable<MeQuery['me']>

// The httpOnly session cookie is the source of truth; this only caches `me`.
// No persistence: it is loaded again on every app start.
export const useAuthStore = defineStore('auth', {
  state: () => ({
    user: null as AuthUser | null,
  }),
  actions: {
    async load() {
      try {
        const { data } = await apolloClient.query({
          query: MeDocument,
          fetchPolicy: 'network-only',
          errorPolicy: 'ignore', // anonymous must not throw
        })
        this.user = data?.me ?? null
      } catch {
        this.user = null
      }
    },
    setUser(user: AuthUser | null) {
      this.user = user
    },
    clear() {
      this.user = null
    },
  },
})
```

`main.ts` awaits `load()` before it mounts the app, so there is no `loaded` flag and no
"logged-out flash".

### Client-only state with localStorage

State that exists only on the client (a draft, a cart without a server cart, UI settings) can
persist across reloads with `pinia-plugin-persistedstate`. Never for auth.

```typescript
// stores/draftStore.ts
import { defineStore } from 'pinia'

export const useDraftStore = defineStore('draft', {
  state: () => ({
    address: '',
  }),
  persist: true, // localStorage key "draft"
})
```

```typescript
// main.ts — only when a store uses `persist`
import piniaPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPersistedstate)
app.use(pinia)
```

### When to use a store vs a composable

- **Store** — state that is read by many components and lives longer than one page interaction:
  auth, client-only drafts, settings.
- **Composable** — one async operation (query, mutation) and component-local helpers.

Do not copy query results into a store. They go stale, and the Apollo cache is already a store.

## MPA option — routers per island

In an MPA (see `vite-config.md`), flat pages have no router. An island with sub-routes gets its
own router scoped to its prefix — `createWebHistory('/account')` — and the host serves
`account.html` for `/account/*`. Guards then live per island; a page with no router checks
`useAuthStore().user` in setup and redirects with `window.location.assign`.
