# Folder Layout & `<script setup>` Conventions

## Folder layout

```
src/
├── pages/           # Top-level page components (PascalCase.vue)
├── components/      # Reusable building blocks (PascalCase.vue)
├── composables/     # useX.ts functions
├── stores/          # Pinia stores (xStore.ts)
├── router/          # Vue Router setup — one router, route groups via meta
├── apollo/          # Apollo Client setup, see vue3-apollo-client
├── graphql/         # .graphql query/mutation documents (codegen reads these)
├── graphql-generated/ # codegen output — committed, never edited by hand
├── types/           # Shared TS types — domain types, NOT generated GraphQL types
└── styles/          # Tailwind + global CSS only
```

### Naming

| Kind        | Filename                    | Identifier                               |
| ----------- | --------------------------- | ---------------------------------------- |
| Component   | `ProductCard.vue`           | `ProductCard`                            |
| Page        | `pages/HomePage.vue`        | `HomePage`                               |
| Composable  | `composables/useProduct.ts` | `useProduct`                             |
| Store       | `stores/cartStore.ts`       | `useCartStore`                           |
| GraphQL doc | `graphql/products.graphql`  | `ProductsQuery`, `CreateProductMutation` |
| Type        | `types/product.ts`          | `Product`, `ProductFilter`               |

Vue components stay PascalCase to match the import name. Everything else is kebab-case files / camelCase identifiers.

## `<script setup>` style

```vue
<!-- components/ProductCard.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import type { Product } from '@/types/product'

interface Props {
  product: Product
  highlighted?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  highlighted: false,
})

const emit = defineEmits<{
  click: [productId: number]
}>()

const priceFormatted = computed(() => `€${(props.product.basePrice / 100).toFixed(2)}`)
</script>

<template>
  <article
    class="rounded-lg border"
    :class="highlighted ? 'border-brand-500' : 'border-gray-200'"
    @click="emit('click', product.id)"
  >
    <h3>{{ product.name }}</h3>
    <p>{{ priceFormatted }}</p>
  </article>
</template>
```

### Rules

1. **`<script setup lang="ts">` always.** No Options API. No separate `<script>` block.
2. **Props/emits via type-only generics** — `defineProps<Props>()`, `defineEmits<{...}>()`. Don't use runtime declarations.
3. **`withDefaults` for optional props** — the only sane way to give type-only props defaults.
4. **No `<style>` blocks by default.** Tailwind is the styling system. A `<style scoped>` block is reserved for genuine one-off cases (e.g. an animation that doesn't fit a utility class).
5. **Imports order:** Vue built-ins → external libs → `@/` internal modules → types. Group with blank lines between groups.
6. **One responsibility per component.** A page is a layout shell that composes 3–8 components. Components do one thing.
7. **Async setup is fine — gate the template.** Use `Suspense` at the page boundary, or guard with `v-if="data"` inside the template. Don't sprinkle `await` in setup without telling the user something is loading (see `vue3-apollo-client` composables — they expose `loading` for this).

## TypeScript config

Each Vue package extends `tsconfig.base.json` at the repo root and adds Vue-specific settings:

```json
// packages/storefront/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "types": ["vite/client"],
    "noEmit": true,
    // the base config emits declarations for Node packages; an app emits nothing
    "declaration": false,
    "declarationMap": false,
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src", "vite.config.ts", "codegen.ts", "env.d.ts"]
}
```

The base config already sets `strict`, `module: ESNext` and `moduleResolution: bundler`.
`vue-tsc --noEmit` is the type check (`typecheck` and the first step of `build`).

## When to extract a component

Three places with the same pattern → extract.

Cheaper to over-inline early than to over-abstract. A 30-line page that calls one component is fine. A 300-line page that mixes layout, data, and four conditional branches is not.

## Page → component → composable flow

- **Page** (`pages/CatalogPage.vue`) — sets up state, calls composables, hands data to components. Owns the layout shell.
- **Component** (`components/ProductGrid.vue`, `components/FilterBar.vue`) — receives props, emits events. Stateless w.r.t. domain data.
- **Composable** (`composables/useProducts.ts`) — wraps an Apollo query. Returns `{ data, loading, error }` (see `vue3-apollo-client`).

Pages don't call Apollo directly. Components don't call Apollo at all. The composable boundary is where the data layer ends.
