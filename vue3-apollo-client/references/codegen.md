# GraphQL Code Generator

Generate TypeScript types and typed document nodes from the API's SDL + the frontend's `.graphql` files. Eliminates the gap where the frontend hand-rolls types that drift from the schema.

## Install

```bash
pnpm --filter <package> add -D @graphql-codegen/cli @graphql-codegen/client-preset
```

The `client-preset` is the modern path — generates **typed document nodes** that work directly with `useQuery(MyQuery)` and infer everything (variables shape, result shape). No more `Query<Result, Vars>` generics at the call site.

## Config

```typescript
// packages/storefront/codegen.ts
import type { CodegenConfig } from "@graphql-codegen/cli";

const config: CodegenConfig = {
  // Schema source — point at the running dev API. For CI, can point at a
  // committed schema.graphql instead to avoid needing a live API.
  schema: "http://localhost:4000/graphql",
  documents: ["src/graphql/**/*.graphql"],
  generates: {
    "./src/graphql-generated/": {
      preset: "client",
      config: {
        // useTypeImports: emits `import type` instead of `import` for type-only
        // imports. Helps with strict ESM and dead-code elimination.
        useTypeImports: true,
      },
    },
  },
  // Don't generate __typename fields automatically — they show up in our
  // result types and Apollo adds them at runtime anyway via the cache.
  config: { skipTypename: false },
  ignoreNoDocuments: true, // tolerable during initial scaffolding
};

export default config;
```

## Scripts

```json
// packages/storefront/package.json
{
  "scripts": {
    "codegen": "graphql-codegen --config codegen.ts",
    "codegen:watch": "graphql-codegen --config codegen.ts --watch",
    "dev": "pnpm codegen && vite",
    "build": "pnpm codegen && vue-tsc --noEmit && vite build"
  }
}
```

`codegen` runs before `dev` and `build` so the generated files always exist. `codegen:watch` is useful when editing `.graphql` files alongside running components — types update live.

## Writing query/mutation documents

One `.graphql` file per domain (mirrors the SDL split on the API side).

```graphql
# src/graphql/products.graphql

query Products($filter: ProductFilter, $limit: Int = 20, $offset: Int = 0) {
  products(filter: $filter, limit: $limit, offset: $offset) {
    items {
      ...ProductCardFields
    }
    total
    limit
    offset
  }
}

query Product($slug: String!) {
  product(slug: $slug) {
    id
    name
    slug
    description
    basePrice
    type
    beanDetails {
      roastStyle
      origin
      isDecaf
      flavorNotes
      altitude
      processingMethod
    }
    sizes {
      id
      size
      price
      stockQuantity
    }
    images {
      id
      url
      altText
      sortOrder
    }
  }
}

fragment ProductCardFields on Product {
  id
  name
  slug
  basePrice
  images {
    url
    altText
  }
  beanDetails {
    origin
  }
}
```

Fragments are how you reuse field selections across queries and components. Define them next to the query that established them; share when more than one consumer needs them.

## Using the generated docs

After `pnpm codegen`, the output has typed document nodes:

```typescript
// src/composables/useProducts.ts
import { useQuery } from "@vue/apollo-composable";
import { computed, type MaybeRef, unref } from "vue";

import { ProductsDocument, type ProductFilter } from "@/graphql-generated/graphql";

interface UseProductsArgs {
  filter?: MaybeRef<ProductFilter | undefined>;
  limit?: MaybeRef<number>;
  offset?: MaybeRef<number>;
}

export function useProducts(args: UseProductsArgs = {}) {
  const variables = computed(() => ({
    filter: unref(args.filter),
    limit: unref(args.limit) ?? 20,
    offset: unref(args.offset) ?? 0,
  }));

  const query = useQuery(ProductsDocument, variables, {
    fetchPolicy: "cache-and-network",
  });

  return {
    products: computed(() => query.result.value?.products.items ?? []),
    total: computed(() => query.result.value?.products.total ?? 0),
    loading: query.loading,
    error: query.error,
    refetch: query.refetch,
  };
}
```

`ProductsDocument` carries both its variables and result types — `useQuery` infers them. No manual generics.

## When to regenerate

- Schema changed on the API → regen the frontend codegen.
- Frontend `.graphql` file edited → regen.

Easiest: keep `pnpm codegen:watch` running in a terminal during dev. CI runs `pnpm codegen` as part of `build` and fails the build if the generated files are out of sync with the committed copy.

## Why not skip codegen?

Manual typings drift the moment someone changes the schema and forgets to update the frontend. Codegen makes that change a compile error in the consuming component instead of a runtime null. Worth the one-time setup.
