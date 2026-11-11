# Vite Configuration

## SPA — single entry point (default)

One `index.html`, one `src/main.ts`, one router. Use this unless public pages need SEO (then see
"MPA option" below).

```typescript
// packages/storefront/vite.config.ts
import { fileURLToPath } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

// /graphql goes through the dev server to the API: one origin for the browser,
// so SameSite=strict cookies work without CORS.
export default defineConfig({
  plugins: [vue(), tailwindcss()],
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  server: {
    host: true, // reachable from outside the container
    port: 5173,
    proxy: {
      '/graphql': { target: process.env.API_URL ?? 'http://localhost:4000' },
    },
  },
})
```

## One origin for the API — proxy, not CORS

The client calls the relative `/graphql`. In dev the Vite server proxies it to the API; in
production the host that serves the static build (Caddy, Nginx, CDN rule) reverse-proxies
`/graphql` to the API.

- The browser sees one origin: no CORS preflight, no API URL in the bundle, and one build works
  in every environment (a `VITE_*` URL is fixed at build time).
- **The API still checks `Origin`.** Browsers send `Origin` on every POST, same-origin too, and
  the proxies forward it. Keep the API's origin allowlist (`ALLOWED_ORIGINS`) and list the app
  origins in production — it is a cheap server-side CSRF guard next to `SameSite=Strict`.
- **`API_URL`, not `VITE_API_URL`.** Only the Vite dev server (Node) reads it; a `VITE_*` name
  suggests client code uses it.
- In compose the target is the service name: `API_URL: http://api:4000`.

## Environment variables

Vite exposes only `VITE_*` vars to client code, and they are public (inlined at build time). Use
them only for non-secret flags. Never put a secret in a `VITE_*` var.

```typescript
// packages/storefront/src/config.ts — only when a flag is really needed
export const config = {
  sentryDsn: import.meta.env.VITE_SENTRY_DSN ?? '',
} as const
```

## HTML entry shape

```html
<!-- packages/storefront/index.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>App</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

## Entry bootstrap (`main.ts`)

The user is loaded **before** the router starts, so the route guard decides once and nothing
flickers (see `routing-state.md`).

```typescript
// packages/storefront/src/main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import { DefaultApolloClient } from '@vue/apollo-composable'

import App from './App.vue'
import { apolloClient } from './apollo/client'
import { router } from './router'
import { useAuthStore } from './stores/authStore'
import './styles/main.css'

const app = createApp(App)
app.use(createPinia())
app.provide(DefaultApolloClient, apolloClient)

void useAuthStore()
  .load()
  .finally(() => {
    app.use(router)
    app.mount('#app')
  })
```

## Build output

`dist/` with `index.html` and hashed JS/CSS chunks. Deploy as static files; the host needs an
SPA fallback (every unknown path → `index.html`) and the `/graphql` reverse proxy.

## MPA option — only when public pages need SEO

Use several HTML entry points only when public pages must be indexed and SSR is not an option.
Each `.html` is its own entry with its own small app; page-to-page navigation is a full load.

```typescript
// vite.config.ts — additions for MPA
build: {
  rollupOptions: {
    input: {
      main: fileURLToPath(new URL('./index.html', import.meta.url)),
      catalog: fileURLToPath(new URL('./catalog.html', import.meta.url)),
      account: fileURLToPath(new URL('./account.html', import.meta.url)),
    },
  },
},
```

- Each `.html` loads `src/entries/<name>.ts`, which boots its own app.
- Flat pages need no router. An island with sub-routes (e.g. `/account/*`) gets its own router
  with `createWebHistory('/account')`, and the host serves `account.html` for `/account/*`.
- The `/graphql` proxy and the cookie rules above are the same.
