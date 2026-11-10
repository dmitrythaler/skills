# Tailwind CSS Setup

Tailwind CSS v4 with the Vite plugin. v4 dropped the separate config file in favor of CSS-based config via `@theme` — simpler, fewer moving parts.

## Install

Already added by `nodejs-local-dev-env` to the demo packages, but for reference:

```bash
pnpm --filter <package> add -D tailwindcss @tailwindcss/vite
```

## Vite plugin wiring

```typescript
// vite.config.ts
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [vue(), tailwindcss()],
});
```

## Single CSS entry

One file, imported once per entry point:

```css
/* src/styles/main.css */
@import "tailwindcss";

@theme {
  /* Brand tokens — keep this list tight. Add tokens only when a value
     appears in 3+ places. Hardcoded utilities (e.g. text-gray-700) are
     fine for one-offs. */
  --color-brand-50: #fdf8f3;
  --color-brand-500: #8b5a3c;
  --color-brand-700: #5e3a24;

  --font-display: "Inter", ui-sans-serif, system-ui, sans-serif;
}

/* Global resets and component-free overrides only. No @apply chains. */
html {
  -webkit-tap-highlight-color: transparent;
}
body {
  @apply bg-white text-gray-900 antialiased;
}
```

Import in each entry:

```typescript
// src/entries/home.ts
import "../styles/main.css";
```

## Conventions

1. **Utility-first** — keep classes inline in templates. They make the design intent visible at the point of use.
2. **Don't `@apply` chains.** If a button shows up 10 times with the same classes, make it a component (`<AppButton>`). Three places is the threshold — fewer is fine inline.
3. **Tokens via `@theme`, not config files.** Tailwind v4 reads `--color-*`, `--font-*`, etc. from the CSS. Don't reintroduce `tailwind.config.ts` — the v4 plugin doesn't need it.
4. **Responsive prefixes for layout only** — `md:grid-cols-3` is fine. Reaching for `lg:text-base sm:text-sm` on every span is a code smell; the design tokens should handle most font sizing through component variants instead.
5. **No inline `style=""`** — if it can't be expressed as a class, it's probably a design token gap. Add the token.
6. **Order classes consistently** — layout → spacing → typography → color → state. A formatter (`prettier-plugin-tailwindcss`) does this automatically and is worth the dep.

## Example component

```vue
<!-- components/ProductCard.vue -->
<script setup lang="ts">
import type { Product } from "@/types/product";

defineProps<{ product: Product }>();
</script>

<template>
  <a
    :href="`/product/${product.slug}`"
    class="block overflow-hidden rounded-lg border border-gray-200 transition hover:shadow-md"
  >
    <img
      :src="product.images[0]?.url"
      :alt="product.images[0]?.altText ?? product.name"
      class="aspect-square w-full object-cover"
      loading="lazy"
    />
    <div class="p-4">
      <h3 class="font-display text-base font-medium text-gray-900">{{ product.name }}</h3>
      <p v-if="product.origin" class="mt-1 text-sm text-gray-500">{{ product.origin }}</p>
      <p class="mt-3 font-medium text-brand-700">€{{ (product.basePrice / 100).toFixed(2) }}</p>
    </div>
  </a>
</template>
```

No CSS file, no scoped styles. The component is its template + classes.
