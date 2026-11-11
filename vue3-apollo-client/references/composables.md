# Query and Mutation Composables

One composable per query, one per mutation. Composables are where decisions about cache policy, variables, error handling, and result shape are made — once.

## Query composable

```typescript
// src/composables/useProduct.ts
import { useQuery } from '@vue/apollo-composable'
import { computed, type MaybeRef, unref } from 'vue'

import { ProductDocument } from '@/graphql-generated/graphql'

export function useProduct(slug: MaybeRef<string>) {
  const query = useQuery(ProductDocument, () => ({ slug: unref(slug) }), {
    // Product detail rarely changes. Show cached version, no background refetch.
    fetchPolicy: 'cache-first',
    // Skip the request entirely if slug is empty (e.g. mounting before route param ready)
    enabled: computed(() => !!unref(slug)),
  })

  return {
    product: computed(() => query.result.value?.product ?? null),
    loading: query.loading,
    error: query.error,
  }
}
```

Then in the page:

```vue
<!-- pages/ProductPage.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

import { useProduct } from '@/composables/useProduct'

const route = useRoute()
const slug = computed(() => String(route.params.slug ?? ''))
const { product, loading, error } = useProduct(slug)
</script>

<template>
  <ProductDetailSkeleton v-if="loading && !product" />
  <ErrorState v-else-if="error" :error="error" />
  <NotFound v-else-if="!product" />
  <ProductDetail v-else :product="product" />
</template>
```

## Mutation composable

```typescript
// src/composables/useLogin.ts
import { useMutation } from '@vue/apollo-composable'

import { LoginDocument, type LoginInput } from '@/graphql-generated/graphql'
import { useAuthStore } from '@/stores/authStore'

export function useLogin() {
  const auth = useAuthStore()
  const mutation = useMutation(LoginDocument, {
    // The server set the cookie; we just cache the user shape locally.
    update(_cache, { data }) {
      if (data?.login) auth.setUser(data.login)
    },
  })

  return {
    login: (input: LoginInput) => mutation.mutate({ input }),
    loading: mutation.loading,
    error: mutation.error,
  }
}
```

Then in the page:

```vue
<!-- pages/LoginPage.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import { useLogin } from '@/composables/useLogin'

const route = useRoute()
const router = useRouter()
const email = ref('')
const password = ref('')
const { login, loading, error } = useLogin()

async function onSubmit() {
  const result = await login({ email: email.value, password: password.value })
  if (result?.data?.login) {
    const next = typeof route.query.next === 'string' ? route.query.next : '/'
    await router.push(next)
  }
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <input v-model="email" type="email" required />
    <input v-model="password" type="password" required />
    <p v-if="error" class="text-red-600">{{ error.message }}</p>
    <button :disabled="loading" type="submit">
      {{ loading ? 'Logging in…' : 'Log in' }}
    </button>
  </form>
</template>
```

## Cache policy cheat sheet

Match policy to data volatility:

| Data               | Volatility | Policy                                                  |
| ------------------ | ---------- | ------------------------------------------------------- |
| Product catalog    | Low        | `cache-and-network` — show stale, refresh in background |
| Single product     | Low        | `cache-first` — only refetch if not cached              |
| Cart pricing       | High       | `network-only` — stale prices are wrong                 |
| Stock availability | Very high  | `no-cache` — always fresh                               |
| Order history      | Medium     | `cache-and-network`                                     |
| Order detail       | Low        | `cache-first`                                           |
| `me` query         | Medium     | `network-only` on app boot, `cache-first` afterwards    |

Set per-query in the composable. Don't override the client default for everything — the default (`cache-first`) is right for most reads.

## Mutation patterns — cache update strategies

### `update` callback — fastest

For mutations that produce a new entity in a known list. Updates the cache directly; no refetch.

```typescript
// Adding a new product image — write into the product's images array.
const mutation = useMutation(DeleteProductImageDocument, {
  update(cache, { data }, { variables }) {
    if (!data?.deleteProductImage) return
    cache.modify({
      id: cache.identify({ __typename: 'Product', id: variables.productId }),
      fields: {
        images(existing, { readField }) {
          return existing.filter((ref: unknown) => readField('id', ref) !== variables.id)
        },
      },
    })
  },
})
```

### `refetchQueries` — simplest

For mutations whose effect crosses multiple cache regions. Cheaper to refetch than to figure out invalidation:

```typescript
const mutation = useMutation(CancelOrderDocument, {
  refetchQueries: [
    { query: MyOrdersDocument },
    { query: OrderDocument, variables: { id: orderId } },
  ],
})
```

### Manual invalidation — for cross-page effects

```typescript
import { apolloClient } from '@/apollo/client'

async function onLogout() {
  await logoutMutation.mutate()
  // Wipe everything — different user might be next. See auth-state.md → useLogout.
  await apolloClient.clearStore()
}
```

## When to bypass composables

Don't. Inline `useQuery` calls in components are a code smell — they duplicate variable shape, hide cache policy decisions, and make it hard to refactor when the query shape changes.

The one exception: **truly one-off internal experiments** that you know will be deleted. Mark with a TODO and replace before merging.

## Composables vs Pinia stores — the line

- **Composable** wraps an async operation. Returns reactive refs. Throwaway state — lives as long as the calling component.
- **Pinia store** holds long-lived state across components and routes. No async-by-default (you can put actions on it, but it shouldn't _be_ an async wrapper).

Don't dump query results in a store "for convenience" — Apollo's cache is already a store and it knows about staleness. Stores are for cross-page state that Apollo can't represent (cart contents pre-checkout, optimistic UI flags, settings).
