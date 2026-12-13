---
status: accepted
date: 2026-12-13
---

# Better Auth for authentication, running inside the backend

MayPaki needs registration, login and logout, revocable sessions (shared office PCs), token refresh or an equivalent, and three roles (resident, staff, admin). We use **Better Auth**, a TypeScript library that runs inside the Fastify backend and stores users and sessions in our own PostgreSQL through its Drizzle adapter. We chose it **to avoid adding complexity**: it gives us password hashing, session storage, revocation and role management without hand-writing security-critical code. The architecture also gains no new service, because auth stays inside the one backend and the one database.

**Equivalent of token refresh:** Better Auth uses opaque session tokens stored in the `session` table, with a sliding expiry, so a session is extended while it stays in use. Revoking a session means deleting its row, so it takes effect **on the next request**. That beats a stateless JWT access token, which stays valid until it expires (often 15 minutes), and it matters on shared office PCs. The cost is one session lookup per request, which is negligible at municipal scale. This is the "equivalent secure mechanism" the requirements allow for, instead of a JWT access and refresh token pair.

## Considered Options

- **Self-built access and refresh tokens (`argon2`, `jose`, own `sessions` table):** full control, and every step is easy to explain. Rejected because rotation, reuse detection and per-platform storage would all be our own security-critical code.
- **Hosted provider (Clerk, Supabase Auth, Auth0):** fastest setup, but users and sessions live outside our database. The required Sessions entity would become a mirror table, the provider is an extra external service with lock-in, and Electron support is awkward.

## Consequences

- Better Auth adds its own tables (`user`, `session`, `account`, `verification`). `account` holds password hashes, and `verification` holds email and reset tokens. These count against the entity budget in PROJECT_CONTEXT section 12.
- Roles: the admin plugin provides roles, staff account creation by the admin, and session revocation per user. Residents self-register. The admin creates staff accounts. Office membership is a custom field on the user.
- Clients: web uses `httpOnly` cookies. Mobile uses the Expo integration, which keeps the session in `expo-secure-store`. Desktop (Electron loads local files, so cookies to the API are unreliable) sends the session token as a bearer token and stores it with `safeStorage`. Verify this during the scaffold.
- WebSocket connections authenticate with the same session token during the handshake.
