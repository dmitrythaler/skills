# Vite Configuration

## MPA — multiple HTML entry points

Each `.html` file at the package root is an entry point. Vite picks them up via `rollupOptions.input` and each becomes its own bundle, but they share node_modules and any imports from `src/`.

```typescript
// packages/storefront/vite.config.ts
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import tailwindcss from "@tailwindcss/vite";
import { resolve } from "node:path";

export default defineConfig({
  plugins: [vue(), tailwindcss()],
  resolve: {
    alias: { "@": resolve(__dirname, "src") },
  },
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, "index.html"),
        catalog: resolve(__dirname, "catalog.html"),
        product: resolve(__dirname, "product.html"),
        cart: resolve(__dirname, "cart.html"),
        checkout: resolve(__dirname, "checkout.html"),
        account: resolve(__dirname, "account.html"),
        auth: resolve(__dirname, "auth.html"),
      },
    },
  },
  server: {
    port: Number(process.env.VITE_PORT) || 3000,
    // Apollo Client calls the API directly; dev proxy isn't strictly needed,
    // but useful if the API runs on a different port to avoid CORS during dev.
    proxy: {
      "/graphql": {
        target: process.env.VITE_API_URL ?? "http://localhost:4000",
        changeOrigin: true,
      },
    },
  },
});
```

## SPA — single entry point

```typescript
// packages/admin/vite.config.ts
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import tailwindcss from "@tailwindcss/vite";
import { resolve } from "node:path";

export default defineConfig({
  plugins: [vue(), tailwindcss()],
  resolve: {
    alias: { "@": resolve(__dirname, "src") },
  },
  server: {
    port: Number(process.env.VITE_PORT) || 3001,
    proxy: {
      "/graphql": {
        target: process.env.VITE_API_URL ?? "http://localhost:4000",
        changeOrigin: true,
      },
      "/admin/products": {
        // REST upload endpoint
        target: process.env.VITE_API_URL ?? "http://localhost:4000",
        changeOrigin: true,
      },
    },
  },
});
```

## HTML entry shape

Each `.html` file is a thin shell that loads its matching `.ts` entry. The entry boots Vue with the page's root component.

```html
<!-- packages/storefront/index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Coffee Shop — Specialty Beans & Equipment</title>
    <meta name="description" content="Freshly roasted specialty coffee, shipped across the EU." />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/entries/home.ts"></script>
  </body>
</html>
```

## Entry bootstrap shape

Each entry mounts the app with a router scoped to that page's island.

```typescript
// packages/storefront/src/entries/home.ts
import { createApp } from "vue";
import { createPinia } from "pinia";
import piniaPersistedstate from "pinia-plugin-persistedstate";

import HomePage from "../pages/HomePage.vue";
import { apolloClient } from "../apollo/client";
import { DefaultApolloClient } from "@vue/apollo-composable";
import "../styles/main.css";

const app = createApp(HomePage);

const pinia = createPinia();
pinia.use(piniaPersistedstate);
app.use(pinia);
app.provide(DefaultApolloClient, apolloClient);

app.mount("#app");
```

Pages that have meaningful sub-routes (account `/account/*`, auth `/auth/*`) wrap their entry in a Vue Router instance instead. Pages that are flat (home, catalog) skip router entirely.

## Environment variables

Vite exposes only `VITE_*`-prefixed env vars to client code. Use them for endpoint configuration and feature flags. Never put secrets in the client — they ship to every visitor.

```typescript
// packages/storefront/src/config.ts
export const config = {
  apiUrl: import.meta.env.VITE_API_URL ?? "/graphql",
  stripePublishableKey: import.meta.env.VITE_STRIPE_PUBLISHABLE_KEY ?? "",
} as const;

if (import.meta.env.PROD && !config.stripePublishableKey) {
  throw new Error("VITE_STRIPE_PUBLISHABLE_KEY is required in production");
}
```

## Build output

Default `dist/` layout — one `.html` per entry, hashed JS/CSS chunks shared across entries via Rollup's automatic chunking. Deploy as static files; the host (Caddy, Nginx, Vercel, Cloudflare Pages) serves them directly.
