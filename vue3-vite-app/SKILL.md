---
name: vue3-vite-app
description: Scaffold and structure a Vue 3 + Vite + TypeScript app with Tailwind, Vue Router, and Pinia. Covers both MPA (multi-page storefront) and SPA (single-page admin) modes from one project layout. Use when setting up a new Vue 3 frontend package, adding a new entry point to an MPA, or making project-wide layout decisions (routing, state, styling, folder conventions).
---

# Vue 3 + Vite App Setup

Project scaffolding and structural conventions for Vue 3 apps using Vite, TypeScript, Tailwind, Vue Router, and Pinia. Two delivery modes from one codebase shape: **MPA** (multi-page, distinct HTML entry points — for an SEO-friendly storefront) and **SPA** (single-page — for an admin panel).

## When to Use This Skill

- Setting up a new Vue 3 frontend package in the monorepo
- Adding a new entry point to an existing MPA storefront
- Configuring Tailwind for a Vue 3 app
- Setting up Vue Router (per-page in MPA, app-wide in SPA)
- Setting up Pinia with localStorage persistence (cart, auth)
- Establishing folder conventions and `<script setup>` style guide

## Key Components

**Vite configuration (MPA vs SPA, env handling, build):**
See [references/vite-config.md](references/vite-config.md).

**Tailwind setup and design-token approach:**
See [references/tailwind.md](references/tailwind.md).

**Vue Router and Pinia patterns:**
See [references/routing-state.md](references/routing-state.md).

**Folder layout, naming, `<script setup>` conventions:**
See [references/conventions.md](references/conventions.md).

## Architectural Pattern

### MPA storefront layout

Each user-facing route is a distinct HTML entry point. Each entry point boots its own Vue app with its own Vue Router instance scoped to that entry. Shared code (components, composables, stores) lives at the package root.

```
packages/storefront/
├── index.html                       # / — home
├── catalog.html                     # /catalog
├── product.html                     # /product/:slug — bound via Vue Router inside
├── cart.html                        # /cart
├── checkout.html                    # /checkout
├── account.html                     # /account/* — sub-routes within this SPA island
├── auth.html                        # /auth/* — login, register, reset
├── vite.config.ts
├── tailwind.config.ts
├── src/
│   ├── entries/                     # One .ts entry per .html — minimal bootstrap
│   │   ├── home.ts
│   │   ├── catalog.ts
│   │   └── ...
│   ├── pages/                       # Top-level page components (one per entry)
│   ├── components/                  # Shared building blocks (PascalCase)
│   ├── composables/                 # useX() functions (camelCase, prefix `use`)
│   ├── stores/                      # Pinia stores (cartStore, authStore, ...)
│   ├── router/                      # Per-entry router setup
│   ├── apollo/                      # Apollo Client setup (see vue3-apollo-client)
│   ├── types/                       # Shared TS types
│   └── styles/
│       └── main.css                 # Tailwind imports + global resets only
```

### SPA admin layout

One entry point, one Vue Router covering the whole app.

```
packages/admin/
├── index.html
├── vite.config.ts
├── tailwind.config.ts
├── src/
│   ├── main.ts                      # Single entry — boots Vue + Router + Pinia + Apollo
│   ├── App.vue
│   ├── pages/                       # Route components
│   ├── components/
│   ├── composables/
│   ├── stores/
│   ├── router/
│   │   └── index.ts                 # All admin routes here
│   ├── apollo/
│   └── types/
```

## Best Practices

1. **MPA islands, not full Nuxt** — each `.html` boots its own Vue app. No SSR. Vue handles in-page interactivity; the browser handles page-to-page nav. SEO-friendly without a Node SSR runtime.
2. **One entry per page in MPA** — keeps bundles tight per page and lets the browser cache JS independently. Don't try to centralize routing across HTML files.
3. **Pinia for cross-component state, composables for queries** — stores hold long-lived state (cart, auth user). Composables wrap one-off async (`useProduct(slug)`). Don't put query results in stores by default; they go stale.
4. **localStorage persistence on Pinia** — use `pinia-plugin-persistedstate` for the cart store. Not for the auth store — auth lives in an httpOnly cookie that the browser can't access from JS anyway, so the only client-side state is the `me` query result.
5. **Tailwind utility-first, no `@apply` chains** — keep classes in templates. Extract a component when the same combo appears 3+ times.
6. **`<script setup lang="ts">` everywhere** — no Options API, no separate `<script>` block.
7. **Strict TypeScript, inheriting from repo root** — `tsconfig.json` extends `../../tsconfig.base.json`.
8. **Folder conventions per CLAUDE.md:**
   - Components: `PascalCase.vue` in `components/`
   - Pages: `PascalCase.vue` in `pages/`
   - Composables: `useX.ts` in `composables/`
   - Stores: `xStore.ts` in `stores/`
   - All filenames kebab-case except Vue components (which use PascalCase to match the import name)

## Related Skills

- **vue3-apollo-client**: Apollo Client wiring, composables, codegen, cookie auth
- **nodejs-local-dev-env**: Monorepo bootstrap (this skill assumes `packages/*` already exists)
