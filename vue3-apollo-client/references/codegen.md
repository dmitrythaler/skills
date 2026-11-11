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
import type { CodegenConfig } from '@graphql-codegen/cli'

// Reads the schema from the running API. Run `pnpm codegen` after a schema
// change or a .graphql edit; the output is committed, so `dev` and `build` do
// not need the API.
const config: CodegenConfig = {
  schema: process.env.CODEGEN_SCHEMA_URL ?? 'http://localhost:4000/graphql',
  documents: ['src/graphql/**/*.graphql'],
  generates: {
    './src/graphql-generated/': {
      preset: 'client',
      // Fragments are for reusing selections, not for data masking: with
      // masking on, fields of a spread fragment need useFragment() to read.
      presetConfig: { fragmentMasking: false },
      config: { useTypeImports: true },
    },
  },
  // The formatter runs on the output, so a regeneration keeps fmt:check green.
  hooks: { afterAllFileWrite: ['oxfmt'] },
}

export default config
```

Output: `src/graphql-generated/{gql.ts,graphql.ts,index.ts}`. Import the typed documents and
result types from `@/graphql-generated/graphql`.

## Scripts and workflow

```json
// packages/storefront/package.json
{
  "scripts": {
    "codegen": "graphql-codegen --config codegen.ts",
    "dev": "vite",
    "build": "vue-tsc --noEmit && vite build"
  }
}
```

- **The output is committed.** `dev`, `build` and CI do not need a running API, and a schema
  change shows up as a reviewable diff of the generated types.
- **Run `pnpm codegen`** (with the API up, e.g. `pnpm dk:up`) after an SDL change on the API or an
  edit of a `.graphql` file, and commit the result with the change.
- `vue-tsc` then turns every schema drift into a compile error in the code that uses the field.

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
import { useQuery } from '@vue/apollo-composable'
import { computed, type MaybeRef, unref } from 'vue'

import { ProductsDocument, type ProductFilter } from '@/graphql-generated/graphql'

interface UseProductsArgs {
  filter?: MaybeRef<ProductFilter | undefined>
  limit?: MaybeRef<number>
  offset?: MaybeRef<number>
}

export function useProducts(args: UseProductsArgs = {}) {
  const variables = computed(() => ({
    filter: unref(args.filter),
    limit: unref(args.limit) ?? 20,
    offset: unref(args.offset) ?? 0,
  }))

  const query = useQuery(ProductsDocument, variables, {
    fetchPolicy: 'cache-and-network',
  })

  return {
    products: computed(() => query.result.value?.products.items ?? []),
    total: computed(() => query.result.value?.products.total ?? 0),
    loading: query.loading,
    error: query.error,
    refetch: query.refetch,
  }
}
```

`ProductsDocument` carries both its variables and result types — `useQuery` infers them. No manual generics.

## When to regenerate

- The API schema changed → `pnpm codegen`, commit the output.
- A frontend `.graphql` file changed → `pnpm codegen`, commit the output.

## Why not skip codegen?

Manual typings drift the moment someone changes the schema and forgets to update the frontend. Codegen makes that change a compile error in the consuming component instead of a runtime null. Worth the one-time setup.
