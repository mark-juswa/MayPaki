---
status: accepted
date: 2026-12-12
---

# Drizzle ORM for database access and migrations

The backend needs typed queries, versioned migrations and one place where the schema is defined. We use **Drizzle ORM** because its queries are **SQL-shaped**, so the ERD, the schema docs and the code all speak the same language. The schema is written in TypeScript, query types are inferred with no code generation step, and `drizzle-kit` generates migrations. Postgres features we rely on, such as partial indexes and `CHECK` constraints, are expressed directly in the schema.

## Considered Options

- **Prisma:** the friendliest developer experience (Prisma Studio, generated client), but it hides SQL behind its own API. Some Postgres features may need hand-edited migrations, and every schema change needs a generate step.
- **Kysely or raw `pg`:** full SQL control, but migrations and schema types are more manual, which makes it easier for types and the database to drift apart.

## Consequences

- The Drizzle schema lives in the backend only. Clients get shared API types from a separate shared package, never database table definitions.
