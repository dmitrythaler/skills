---
name: nodejs-graphql-server
description: Build production-ready Node.js HTTP servers with Apollo+Express, implementing middleware patterns, error handling, security headers, CORS, compression, and logging. Use when creating GraphQL servers, or web services.
---

# Node.js Server Setup & Patterns

Comprehensive guidance for building secure, scalable, and maintainable Node.js HTTP servers using Apollo+Express with modern middleware patterns and best practices.

## When to Use This Skill

- Setting up Express servers with proper middleware configuration
- Implementing security headers (helmet, CORS, compression)
- Creating error handling middleware and custom error classes
- Setting up structured logging
- Configuring GraphQL servers with Apollo
- Building GraphQL APIs
- Graceful shutdown handling

## Key Components

**Server Setup:**
Refer to [references/basic-server.md](references/basic-server.md) for a complete Express + Apollo GraphQL server setup with:

- Helmet security headers
- CORS configuration
- Compression middleware
- Body parsing
- Graceful shutdown

**Error Handling:**
Use custom error classes and centralized error handling middleware. See [references/errors-handling.md](references/errors-handling.md) for:

- Custom error classes (ApiError, ValidationError, NotFoundError, etc.)
- Global error handler middleware
- Error response formatting

**Authentication:**
Cookie-based auth with encrypted httpOnly cookie and server-side conditional refresh. See [references/authentication.md](references/authentication.md) for:

- AES-256-GCM token encryption/decryption
- Auth middleware with periodic DB revalidation (ban check, role sync)
- Login/logout flow
- `/me` endpoint pattern

**Middleware Patterns:**
See [references/middleware.md](references/middleware.md) for examples of:

- Logging middleware
- Request ID tracking

**Logging:**
Use structured logging with multiple channels. See [references/logger.md](references/logger.md) for:

- Multi-channel logger setup
- Environment-based log levels
- Request logging patterns

## Architectural Pattern

```
src/
├── server.ts               # Main server setup
├── graphql/                # GraphQL schemas and resolvers, see nodejs-graphql skill
│   ├── entity/
│   │   ├── entity.schema.graphql
│   │   └── entity.resolver.ts
│   ├── entity2/
│   │   ├── entity2.schema.graphql
│   │   └── entity2.resolver.ts
│   └── index.ts
├── services/               # Business logic — GraphQL resolvers call these
│   ├── user.service.ts
│   ├── entity.service.ts
│   └── ...
├── dal/                    # Data Access Layer, see nodejs-db skill
│   ├── db.ts
│   ├── migrations.ts
│   ├── user.dal.ts
│   └── entity.dal.ts
├── middleware/
│   ├── auth.middleware.ts   # Cookie-based auth with conditional refresh
│   ├── logger.middleware.ts
│   └── error-handler.ts
├── utils/
│   ├── auth-token.ts       # Token encrypt/decrypt
│   ├── errors.ts           # Custom error classes
│   └── logger.ts           # Logger setup
├── config/
│   └── index.ts            # Configuration, optional
└── types/                  # Shared TS types

```

## Best Practices

1. **Security First**: Always use helmet and CORS
2. **Proper Error Handling**: Use custom error classes and centralized handlers
3. **Structured Logging**: Log requests, errors, and important events
4. **Environment Variables**: Never hardcode configuration
5. **Graceful Shutdown**: Clean up resources on process termination
6. **Middleware Order**: helmet → cors → compression → body parsers → routes

## Related Skills

- **nodejs-db**: Database integration and repository patterns
- **nodejs-graphql**: GraphQL schema and resolver patterns
