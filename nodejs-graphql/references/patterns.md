# Common GraphQL Patterns

## Offset Pagination

### SDL

```graphql
type PaginatedUsers {
  items: [User!]!
  total: Int!
  limit: Int!
  offset: Int!
}

type Query {
  users(limit: Int = 50, offset: Int = 0): PaginatedUsers!
}
```

### Resolver

```typescript
// graphql/user/user.resolver.ts (paginated query)
users: async (
  _: unknown,
  { limit, offset }: { limit: number; offset: number },
  ctx: Context,
) => {
  const [items, total] = await Promise.all([
    ctx.services.userService.getUsers(limit, offset),
    ctx.services.userService.getUserCount(),
  ])
  return { items, total, limit, offset }
},
```

## Cursor-Based Pagination

### SDL

```graphql
type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

type UserEdge {
  cursor: String!
  node: User!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type Query {
  usersConnection(first: Int = 20, after: String): UserConnection!
}
```

### Resolver

```typescript
// graphql/user/user.resolver.ts (cursor-based query)
usersConnection: async (
  _: unknown,
  { first, after }: { first: number; after?: string },
  ctx: Context,
) => {
  const afterId = after ? parseInt(Buffer.from(after, 'base64url').toString(), 10) : 0
  // fetch one extra to determine hasNextPage
  const users = await ctx.services.userService.getUsersAfterId(afterId, first + 1)
  const hasNextPage = users.length > first
  const items = hasNextPage ? users.slice(0, first) : users

  return {
    edges: items.map((user) => ({
      cursor: Buffer.from(String(user.id)).toString('base64url'),
      node: user,
    })),
    pageInfo: {
      hasNextPage,
      endCursor: items.length
        ? Buffer.from(String(items[items.length - 1].id)).toString('base64url')
        : null,
    },
  }
},
```

## Closed value sets (no enums)

**No GraphQL `enum` and no TS `enum`.** A closed set of values is a TS literal union, and the
SDL field is `String!` with the values in a comment. Reasons: an enum adds a second name for
each value (`ACTIVE` vs `'active'` in the DB), needs mapping both ways, and a new value breaks
older clients; a TS `enum` emits runtime code and does not narrow like a union.

```graphql
type User {
  # ...
  status: String! # 'active' | 'inactive' | 'banned' — UserStatus in user.dal.ts
}

input UsersFilter {
  status: String # 'active' | 'inactive' | 'banned'
}
```

```typescript
// dal/user.dal.ts — the one source of the values
export const USER_STATUSES = ['active', 'inactive', 'banned'] as const
export type UserStatus = (typeof USER_STATUSES)[number]

// services/user.service.ts — input is a plain string: validate it before use
if (filter.status && !USER_STATUSES.includes(filter.status as UserStatus)) {
  throw new ValidationError(`status must be one of ${USER_STATUSES.join(', ')}`)
}
```

A union shared by several packages (e.g. job types used by the api and the worker) lives in the
shared types package; the DAL re-exports it.

## Custom Scalars

```typescript
// graphql/scalars/date.scalar.ts
import { GraphQLScalarType, Kind } from 'graphql'

export const DateScalar = new GraphQLScalarType({
  name: 'Date',
  description: 'ISO 8601 date string',
  serialize(value: unknown): string {
    if (value instanceof Date) return value.toISOString()
    throw new Error('DateScalar: value is not a Date')
  },
  parseValue(value: unknown): Date {
    if (typeof value === 'string') return new Date(value)
    throw new Error('DateScalar: value is not a string')
  },
  parseLiteral(ast): Date {
    if (ast.kind === Kind.STRING) return new Date(ast.value)
    throw new Error('DateScalar: value is not a string')
  },
})
```

```graphql
scalar Date

type User {
  # ...
  createdAt: Date!
  updatedAt: Date!
}
```

Register the scalar in the resolver:

```typescript
// graphql/index.ts — add to resolvers array
import { DateScalar } from './scalars/date.scalar.js'

export const resolvers = [
  { Date: DateScalar },
  userResolver,
  // ...
]
```

## Nested Resolvers (Field Resolvers)

When a type references another type, use a field resolver to load it on demand rather than eagerly in the parent query.

```graphql
type Post {
  id: Int!
  title: String!
  body: String!
  author: User!
}
```

```typescript
// graphql/post/post.resolver.ts
export const postResolver = {
  Query: {
    post: async (_: unknown, { id }: { id: number }, ctx: Context) => {
      return ctx.services.postService.getPostById(id)
    },
  },

  // field resolver — only runs when `author` is requested
  Post: {
    author: async (post: { userId: number }, _: unknown, ctx: Context) => {
      // WARNING: this causes N+1 queries when loading multiple posts.
      // Use DataLoader instead — see schema-resolvers.md § DataLoader.
      return ctx.services.userService.getUserById(post.userId)
    },
  },
}
```

## Query Depth Limiting

Prevent deeply nested queries (e.g. `user → posts → author → posts → ...`) from exhausting server resources.

```bash
pnpm install graphql-depth-limit
```

```typescript
// server.ts
import depthLimit from 'graphql-depth-limit'

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(7)],
})
```

## Query Complexity Analysis

Assign a cost to each field and reject queries that exceed a budget. Prevents expensive wide queries that depth limiting alone won't catch.

```bash
pnpm install graphql-query-complexity
```

```typescript
// server.ts
import { createComplexityRule } from 'graphql-query-complexity'

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [
    createComplexityRule({
      maximumComplexity: 1000,
      onComplete: (complexity) => {
        if (complexity > 500) {
          console.warn('High query complexity:', complexity)
        }
      },
    }),
  ],
})
```

## Input Validation

GraphQL validates types; business rules belong in the service layer. For additional shape validation at the resolver boundary, use zod:

```typescript
import { z } from 'zod'
import { GraphQLError } from 'graphql'

const CreatePostSchema = z.object({
  title: z.string().min(3).max(200),
  content: z.string().min(10).max(10000),
  tags: z.array(z.string()).max(5),
})

// in a mutation resolver
const result = CreatePostSchema.safeParse(args.input)
if (!result.success) {
  throw new GraphQLError('Invalid input', {
    extensions: { code: 'BAD_USER_INPUT', errors: result.error.errors },
  })
}
```
