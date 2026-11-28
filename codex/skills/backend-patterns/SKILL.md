---
name: backend-patterns
description: Use when designing, implementing, or reviewing backend architecture patterns, REST or GraphQL APIs, repository/service/controller layers, database query optimization, caching, error handling, auth, rate limiting, background jobs, structured logging, or server-side best practices for Node.js, Express, and Next.js API routes.
---

# Backend Patterns

Use this skill for backend architecture and API implementation work, especially in TypeScript, Node.js, Express, and Next.js API routes.

## Workflow

1. Inspect the existing project structure before proposing a pattern.
2. Prefer the local architecture already in use. Introduce repository, service, controller, middleware, queue, or cache layers only when they reduce real complexity.
3. Keep API shapes resource-oriented and predictable. Use query parameters for filtering, sorting, pagination, and sparse field selection.
4. Keep business logic outside route handlers when it is reused, complex, or needs isolated tests.
5. Guard database access against over-fetching, N+1 queries, missing indexes, unsafe transactions, and unbounded result sets.
6. Treat caching as an explicit consistency tradeoff. Define cache keys, TTLs, invalidation, and stale data behavior.
7. Normalize API errors. Distinguish validation, authentication, authorization, not-found, conflict, rate-limit, dependency, and unexpected errors.
8. Add observability where behavior matters: structured logs, request IDs, useful error context, and metrics where the codebase already supports them.
9. Add focused tests for changed contracts, data access behavior, authorization paths, and error handling.

## Pattern Reference

Read `references/backend-patterns.md` when you need examples for:

- REST endpoint structure
- Repository and service layers
- Middleware wrappers
- Database query optimization
- N+1 prevention
- Transactions
- Redis and cache-aside caching
- Centralized error handling
- Retry with exponential backoff
- JWT validation and role-based authorization
- Rate limiting
- Background queues
- Structured logging

The reference was imported from the pinned upstream source at:
`https://github.com/affaan-m/everything-claude-code/tree/841beea45cb25ba51f29fa45b7e272938d19b80a/.kiro/skills/backend-patterns`.
