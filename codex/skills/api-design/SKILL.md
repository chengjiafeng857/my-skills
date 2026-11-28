---
name: api-design
description: Use when designing, implementing, or reviewing REST API contracts, endpoint naming, HTTP methods and status codes, response envelopes, pagination, filtering, sorting, search, authentication, authorization, rate limiting, API versioning, OpenAPI docs, or public and partner-facing API design.
---

# API Design

Use this skill to design or review consistent, developer-friendly REST APIs.

## Workflow

1. Inspect existing API conventions before proposing changes. Keep naming, envelope style, error shape, and versioning consistent unless there is a strong reason to change them.
2. Model URLs as plural, lowercase, kebab-case resources. Use nested resources for ownership and relationship traversal. Use action verbs sparingly for operations that do not map cleanly to CRUD.
3. Match HTTP methods and status codes to semantics. Do not return `200` for every outcome. Use `201` with `Location` for creations, `204` for successful empty responses, `400` or `422` for validation, `401` for unauthenticated, `403` for unauthorized, `404` for missing resources, `409` for conflicts, and `429` for rate limits.
4. Standardize response bodies. For public APIs, prefer a predictable envelope with `data`, optional `meta`, optional `links`, and an `error` object with stable machine-readable codes.
5. Require pagination on list endpoints. Prefer cursor pagination for large, public, or infinite-scroll APIs; use offset pagination where page-number navigation is expected and datasets are bounded.
6. Keep filtering, sorting, search, sparse fieldsets, and includes explicit in query parameters. Validate allowed fields and operators.
7. Treat authentication and authorization as part of the contract. Specify required headers, scopes, ownership checks, role checks, and public endpoint exceptions.
8. Define rate-limit behavior with headers and a useful `429` response. Include `Retry-After` where applicable.
9. Version deliberately. Avoid new versions for additive non-breaking changes; create a new version for renamed, removed, or type-changing fields and other breaking behavior.
10. Update OpenAPI or equivalent docs and add contract tests for changed endpoints.

## Pattern Reference

Read `references/api-design.md` when you need examples for:

- Resource URL naming
- HTTP method semantics
- Status code selection
- Success and error response formats
- Offset and cursor pagination
- Filtering, sorting, full-text search, sparse fieldsets, and includes
- Token and API-key authentication
- Resource-level and role-based authorization
- Rate-limit headers and tiers
- URL and header API versioning
- TypeScript, Django REST Framework, and Go implementation patterns
- Endpoint release checklist

The reference was imported from:
`https://github.com/affaan-m/ECC/blob/main/.kiro/skills/api-design/SKILL.md`.
