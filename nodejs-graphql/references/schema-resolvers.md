# Schema Definitions & Resolvers

## Context Type

Shared context created by Apollo Server on each request. Services are instantiated once and passed via context so resolvers stay thin.

```typescript
// types/context.ts
import type { Request } from "express";
import type { TokenPayload } from "../utils/auth-token.js";
import type { UserService } from "../services/user.service.js";

export interface Context {
  req: Request;
  user?: TokenPayload;
  services: {
    userService: UserService;
    // add more services as needed
  };
}
```

## Context Creation

Wire the context in the Apollo middleware (see nodejs-graphql-server for full server setup).

```typescript
// in server.ts — Apollo expressMiddleware context callback
import { UserDAL } from "./dal/user.dal.js";
import { UserService } from "./services/user.service.js";
import { PostgresClient } from "./dal/db-client.js";

const dbClient = await PostgresClient.getInstance();
const sql = dbClient.getSQL();

// instantiate DALs and services once
const userDAL = new UserDAL(sql);
const userService = new UserService(userDAL);

expressMiddleware(server, {
  context: async ({ req }): Promise<Context> => {
    const user = req.user; // set by auth middleware, see nodejs-graphql-server
    return {
      req,
      user,
      services: {
        userService,
      },
    };
  },
});
```

## Schema Module — User Example

### SDL

```graphql
# graphql/user/user.schema.graphql

type User {
  id: Int!
  email: String!
  username: String!
  firstName: String
  lastName: String
  isActive: Boolean!
  createdAt: String!
  updatedAt: String!
}

input CreateUserInput {
  email: String!
  username: String!
  firstName: String
  lastName: String
  password: String!
}

input UpdateUserInput {
  email: String
  username: String
  firstName: String
  lastName: String
}

type Query {
  user(id: Int!): User
  users(limit: Int, offset: Int): [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: Int!, input: UpdateUserInput!): User!
  deleteUser(id: Int!): Boolean!
}
```

### Resolver

```typescript
// graphql/user/user.resolver.ts
import type { Context } from "../../types/context.js";
import { UnauthorizedError } from "../../utils/errors.js";

//  ---------------------------------
export const userResolver = {
  Query: {
    user: async (_: unknown, { id }: { id: number }, ctx: Context) => {
      return ctx.services.userService.getUserById(id);
    },

    users: async (
      _: unknown,
      { limit, offset }: { limit?: number; offset?: number },
      ctx: Context,
    ) => {
      if (!ctx.user) throw new UnauthorizedError();
      return ctx.services.userService.getUsers(limit, offset);
    },
  },

  Mutation: {
    createUser: async (
      _: unknown,
      {
        input,
      }: {
        input: {
          email: string;
          username: string;
          firstName?: string;
          lastName?: string;
          password: string;
        };
      },
      ctx: Context,
    ) => {
      return ctx.services.userService.createUser(input);
    },

    updateUser: async (
      _: unknown,
      {
        id,
        input,
      }: {
        id: number;
        input: { email?: string; username?: string; firstName?: string; lastName?: string };
      },
      ctx: Context,
    ) => {
      if (!ctx.user) throw new UnauthorizedError();
      return ctx.services.userService.updateUser(id, input);
    },

    deleteUser: async (_: unknown, { id }: { id: number }, ctx: Context) => {
      if (!ctx.user) throw new UnauthorizedError();
      await ctx.services.userService.deleteUser(id);
      return true;
    },
  },
};
```

## Merging Schemas

The index file collects all SDL files and resolvers into arrays for Apollo Server.

```typescript
// graphql/index.ts
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";

import { userResolver } from "./user/user.resolver.js";
// import { postResolver } from './post/post.resolver.js'

//  ---------------------------------
const __dirname = dirname(fileURLToPath(import.meta.url));
const readSchema = (path: string) => readFileSync(resolve(__dirname, path), "utf-8");

//  ---------------------------------
export const typeDefs = [
  readSchema("./user/user.schema.graphql"),
  // readSchema('./post/post.schema.graphql'),
];

export const resolvers = [
  userResolver,
  // postResolver,
];
```

## DataLoader — N+1 Prevention

Field resolvers that fetch related entities (e.g. `Post.author`) execute once per parent object. Loading 20 posts triggers 20 separate `getUserById` queries. DataLoader solves this by batching all IDs collected within a single tick into one query.

### Install

```bash
pnpm install dataloader
```

### DAL — Batch Method

Add a batch-fetch method to each DAL that DataLoader will call:

```typescript
// dal/user.dal.ts — add alongside existing methods
async findByIds(ids: readonly number[]): Promise<(User | null)[]> {
  const users = await this.sql<User[]>`
    SELECT * FROM users WHERE id IN ${this.sql([...ids])}
  `
  // return in same order as input ids — DataLoader requires this
  return ids.map((id) => users.find((u) => u.id === id) ?? null)
}
```

### Loader Creation

Create loaders per request (they cache within a single request, preventing duplicate fetches):

```typescript
// loaders/index.ts
import DataLoader from "dataloader";
import type { UserDAL } from "../dal/user.dal.js";
import type { User } from "../types/entities.js";

export interface Loaders {
  userById: DataLoader<number, User | null>;
  // add more loaders as needed
}

export function createLoaders(userDAL: UserDAL): Loaders {
  return {
    userById: new DataLoader<number, User | null>((ids) => userDAL.findByIds(ids)),
  };
}
```

### Wire into Context

```typescript
// in server.ts — extend the expressMiddleware context callback
import { createLoaders } from "./loaders/index.js";

expressMiddleware(server, {
  context: async ({ req }): Promise<Context> => {
    const user = req.user;
    return {
      req,
      user,
      services: { userService },
      loaders: createLoaders(userDAL), // fresh loaders per request
    };
  },
});
```

### Use in Resolvers

```typescript
// graphql/post/post.resolver.ts
Post: {
  author: async (post: { userId: number }, _: unknown, ctx: Context) => {
    // batches all author lookups across the response into a single query
    return ctx.loaders.userById.load(post.userId)
  },
},
```

### One-to-Many Loaders

For relations like "all posts by user", the loader groups results by key:

```typescript
// loaders/index.ts — add to createLoaders
postsByUserId: new DataLoader<number, Post[]>(async (userIds) => {
  const posts = await postDAL.findByUserIds([...userIds])
  return userIds.map((id) => posts.filter((p) => p.userId === id))
}),
```

```typescript
// dal/post.dal.ts
async findByUserIds(userIds: number[]): Promise<Post[]> {
  return this.sql<Post[]>`
    SELECT * FROM posts WHERE user_id IN ${this.sql(userIds)}
    ORDER BY created_at DESC
  `
}
```

## Error Handling in Resolvers

Errors thrown in resolvers (or in services called by resolvers) are caught by Apollo and returned as GraphQL errors. Custom error classes from `utils/errors.ts` (see nodejs-graphql-server) carry HTTP-like codes that Apollo maps to error extensions.

```typescript
// Apollo formats ApiError subclasses automatically.
// For explicit control, use GraphQLError:
import { GraphQLError } from "graphql";

throw new GraphQLError("Not authorized", {
  extensions: { code: "UNAUTHORIZED" },
});

// But in most cases, just throw the custom error from the service layer —
// Apollo's formatError plugin can map ApiError.code to GraphQL error codes.
```
