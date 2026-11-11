---
name: nodejs-graphql
description: GraphQL schema definitions, resolver patterns, DataLoader, and context setup for Apollo Server. Use when creating or modifying GraphQL schemas, resolvers, queries, mutations, or handling N+1 query prevention.
---

# GraphQL Schema & Resolver Patterns

Guidance for writing GraphQL schemas (SDL) and resolvers using Apollo Server, wired into the service layer.

## When to Use This Skill

- Defining GraphQL schemas (types, queries, mutations)
- Writing resolvers
- Setting up Apollo context with authentication
- Merging multiple schema modules
- DataLoader for N+1 query prevention
- Pagination patterns
- Query depth and complexity limiting
- Error handling in resolvers

## Key Components

**Schema & Resolvers:**
See [references/schema-resolvers.md](references/schema-resolvers.md) for:

- SDL type definitions
- Query and mutation resolvers
- Resolver context typing
- Merging schemas from multiple modules
- DataLoader setup and N+1 prevention

**Pagination & Common Patterns:**
See [references/patterns.md](references/patterns.md) for:

- Cursor-based and offset pagination
- Closed value sets as literal unions + `String!` (no enums), custom scalars
- Query depth and complexity limiting
- Input validation in resolvers

## Architectural Pattern

```
src/
├── graphql/
│   ├── index.ts                    # Merges all schemas and resolvers
│   ├── user/
│   │   ├── user.schema.graphql     # SDL type definitions
│   │   └── user.resolver.ts        # Resolver implementations
│   ├── post/
│   │   ├── post.schema.graphql
│   │   └── post.resolver.ts
│   └── ...
├── loaders/
│   └── index.ts                    # DataLoader factories (per-request)
├── services/                       # Business logic (see nodejs-graphql-server)
│   ├── user.service.ts
│   └── ...
├── dal/                            # Data access (see nodejs-db)
│   └── ...
└── types/                          # Shared TS types
```

## Data Flow

```
GraphQL Request
  → Apollo Server (context creation — auth, services, loaders)
  → Resolver (thin — delegates to service or loader)
  → Service (business logic, validation)
  → DAL (database query) ← DataLoader batches here
  → Response
```

## Best Practices

1. **Thin resolvers**: Resolvers delegate to services, no business logic in resolvers
2. **One module per entity**: Each entity gets its own `.schema.graphql` + `.resolver.ts`
3. **Use context for dependencies**: Pass services and loaders via Apollo context, not imports
4. **Use DataLoader for relations**: Every field resolver that fetches a related entity should use a DataLoader to prevent N+1 queries
5. **Validate at the service layer**: Resolvers trust input shape (GraphQL validates types), services validate business rules
6. **Never expose passwords**: Return safe types, not raw DB entities
7. **Use SDL files**: Keep `.schema.graphql` separate from resolver code
8. **Limit query depth and complexity**: Protect against abusive or accidental expensive queries

## Related Skills

- **nodejs-graphql-server**: Server setup, middleware, error handling, authentication
- **nodejs-db**: Data access layer and database patterns
