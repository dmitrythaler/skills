# Vue Router + Pinia Patterns

## Vue Router — MPA mode

Most storefront pages are flat — one HTML, one Vue root, no sub-routes. Skip Vue Router entirely on those pages.

A few "islands" inside the MPA have sub-routes (account, auth). Wrap their entry in a Router instance scoped to a path prefix:

```typescript
// src/entries/account.ts
import { createApp } from "vue";
import { createRouter, createWebHistory } from "vue-router";

import AccountShell from "../pages/AccountShell.vue";
import AccountProfile from "../pages/account/Profile.vue";
import AccountOrders from "../pages/account/Orders.vue";
import AccountOrderDetail from "../pages/account/OrderDetail.vue";
import AccountAddresses from "../pages/account/Addresses.vue";

const router = createRouter({
  history: createWebHistory("/account"),
  routes: [
    { path: "/", component: AccountProfile },
    { path: "/orders", component: AccountOrders },
    { path: "/orders/:id", component: AccountOrderDetail, props: true },
    { path: "/addresses", component: AccountAddresses },
  ],
});

// ... pinia + apollo setup omitted

const app = createApp(AccountShell);
app.use(router);
app.mount("#app");
```

The host (Nginx/Caddy) needs a try_files-style rule for `/account/*` to serve `account.html` so deep links work — same as any SPA fallback, but scoped to the island.

## Vue Router — SPA mode (admin)

Whole app under one router:

```typescript
// src/router/index.ts
import { createRouter, createWebHistory } from "vue-router";
import { useAuthStore } from "@/stores/authStore";

import Dashboard from "@/pages/Dashboard.vue";
import LoginPage from "@/pages/LoginPage.vue";
import ProductList from "@/pages/products/ProductList.vue";
import ProductEdit from "@/pages/products/ProductEdit.vue";
// ...

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: "/login", component: LoginPage, meta: { public: true } },
    { path: "/", component: Dashboard },
    { path: "/products", component: ProductList },
    { path: "/products/new", component: ProductEdit },
    { path: "/products/:id", component: ProductEdit, props: true },
    // ...
  ],
});

router.beforeEach((to) => {
  const auth = useAuthStore();
  if (!to.meta.public && !auth.user) {
    return { path: "/login", query: { next: to.fullPath } };
  }
});
```

Auth guard uses the auth store, which is hydrated via `me()` query on app boot (see `vue3-apollo-client` for the auth integration).

## Pinia stores

Convention: one store per file in `stores/`, named `xStore.ts`, exporting `useXStore()`.

### Cart store with localStorage

The cart is the canonical example of state that lives on the client only (no server cart). Persists across reloads via `pinia-plugin-persistedstate`.

```typescript
// stores/cartStore.ts
import { defineStore } from "pinia";

export interface CartItem {
  productId: number;
  sizeId: number | null;
  name: string; // snapshot for display when product is unavailable
  unitPrice: number; // cents; snapshot too
  quantity: number;
}

export const useCartStore = defineStore("cart", {
  state: () => ({
    items: [] as CartItem[],
  }),
  getters: {
    count: (s) => s.items.reduce((n, i) => n + i.quantity, 0),
    subtotal: (s) => s.items.reduce((n, i) => n + i.unitPrice * i.quantity, 0),
  },
  actions: {
    add(item: CartItem) {
      const existing = this.items.find(
        (i) => i.productId === item.productId && i.sizeId === item.sizeId,
      );
      if (existing) existing.quantity += item.quantity;
      else this.items.push(item);
    },
    setQuantity(productId: number, sizeId: number | null, quantity: number) {
      const item = this.items.find((i) => i.productId === productId && i.sizeId === sizeId);
      if (!item) return;
      if (quantity <= 0) {
        this.items = this.items.filter((i) => i !== item);
      } else {
        item.quantity = quantity;
      }
    },
    clear() {
      this.items = [];
    },
  },
  // Persists to localStorage under key "cart" by default.
  persist: true,
});
```

### Auth store — no persistence

Auth uses an httpOnly cookie set by the API. JS can't read the cookie. The store just caches the result of the `me` query so components can sync-read `user`:

```typescript
// stores/authStore.ts
import { defineStore } from "pinia";

export interface AuthUser {
  id: number;
  email: string;
  firstName: string;
  lastName: string;
  role: "customer" | "admin";
  emailVerified: boolean;
}

export const useAuthStore = defineStore("auth", {
  state: () => ({
    user: null as AuthUser | null,
    loaded: false, // true once me() has returned (even null)
  }),
  actions: {
    setUser(user: AuthUser | null) {
      this.user = user;
      this.loaded = true;
    },
    clear() {
      this.user = null;
      this.loaded = true;
    },
  },
  // No persist — the cookie is the source of truth, refetched on each app boot.
});
```

### When to use a store vs a composable

- **Store** — state that's read by multiple components and outlives a single page interaction. Cart, auth, settings.
- **Composable** — one-off async (queries, mutations) and component-local helpers. `useProduct(slug)`, `useDebounce(fn)`.

Don't dump query results into a store by default. They get stale, and Apollo's cache is already a store.

## Pinia setup

```typescript
// in each entry .ts
import { createPinia } from "pinia";
import piniaPersistedstate from "pinia-plugin-persistedstate";

const pinia = createPinia();
pinia.use(piniaPersistedstate);
app.use(pinia);
```

Persistedstate only does anything for stores that opt in (`persist: true`). Cheap to include globally.
