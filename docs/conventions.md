# Conventions

One set of rules for every app and package. Formatting and lint rules are enforced by Biome from the root `biome.json` (ADR-0017). The naming rules below are enforced by code review, and where possible by Biome's `useNamingConvention` rule.

## Domain words

Use the words in `CONTEXT.md` everywhere: in code, tables, endpoints, events and the UI. A **request**, never a ticket. **Claim** for staff, **assign** for the admin. A **post**, not an announcement row. One concept, one name, in every layer.

## Naming

| What | Convention | Example |
|---|---|---|
| Files and folders | `kebab-case` | `request-engine.ts`, `push-tokens/` |
| React components (and their files) | `PascalCase` | `RequestCard.tsx`, `<RequestCard />` |
| Variables and functions | `camelCase`, functions start with a verb | `dueAt`, `claimRequest()` |
| Types, interfaces, Zod schemas | `PascalCase`. Schemas end in `Schema` | `Request`, `CreateRequestSchema` |
| Constants that never change | `SCREAMING_SNAKE_CASE` | `MAX_ATTACHMENT_BYTES` |
| Booleans | `is`, `has`, `can` prefix | `isOverdue`, `canClaim` |
| Database tables | `snake_case`, plural | `conversation_members` |
| Database columns | `snake_case`. Foreign keys end in `_id`, timestamps in `_at` | `office_id`, `read_at` |
| Database enums and their values | `snake_case` | `request_status`: `needs_info` |
| JSON fields in the API | `camelCase` (Drizzle maps columns) | `officeId`, `readAt` |
| REST paths | plural nouns, `kebab-case`. Actions as a sub-path verb | `/api/push-tokens`, `/api/requests/:id/claim` |
| Socket.IO events | `noun:action`, lowercase | `message:new`, `request:updated`, `typing:start` |
| Error codes | `SCREAMING_SNAKE_CASE` | `REQUEST_ALREADY_CLAIMED` |
| Environment variables | `SCREAMING_SNAKE_CASE`. Client-visible ones use the platform prefix | `DATABASE_URL`, `VITE_SENTRY_DSN`, `EXPO_PUBLIC_API_URL` |
| Workspace packages | `@maypaki/<folder name>` | `@maypaki/contracts`, `@maypaki/api-client` |

## Code layout

- **One layer per job** (`docs/monorepo-structure.md`): routes handle HTTP, `engine/` holds business rules, `db/` holds data access. UI components never call `fetch` directly. They go through `@maypaki/api-client`.
- **Shared code lives in `packages/` only when two or more apps use it.** Types, validation schemas and the API client are shared. UI components are not, because DOM and React Native differ (ADR-0012).
- **Imports:** packages are imported by their workspace name (`@maypaki/contracts`), never by a relative path into another workspace.

## Formatting (Biome)

Set once in `biome.json`: 2-space indentation, single quotes, semicolons, trailing commas, 100-character lines. Biome sorts imports. Nobody debates formatting, because the tool decides.

## Git

- Branches: `feat/...`, `fix/...`, `docs/...`.
- Commits: [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: claim a request`, `docs: monitoring plan`.
- CI must pass `lint`, `typecheck` and `test` before a merge to `main`.
