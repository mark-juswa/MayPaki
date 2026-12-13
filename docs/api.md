# REST API

The Fastify backend (ADR-0006) serves the API from the same origin as the web app (ADR-0015). Every request and response body is defined once as a Zod schema in `packages/contracts` and validated by Fastify at the edge (`docs/monorepo-structure.md`). Real-time events are in `docs/realtime-events.md`.

## Conventions

| Topic | Rule |
|---|---|
| Base path | `/api`. Better Auth is mounted at `/api/auth`. Health checks are at the root: `/health`, `/ready`. |
| Format | JSON, `camelCase` fields. Times are ISO 8601 strings in UTC, for example `"2026-12-15T02:30:00.000Z"`. Clients display them in Asia/Manila time. |
| IDs | UUIDs and Better Auth IDs are strings. `bigint` IDs (messages, notifications, events) are **also sent as strings**, because JavaScript numbers lose precision above 2^53. |
| Authentication | Web: the `httpOnly` session cookie, sent automatically on the same origin. Mobile and desktop: `Authorization: Bearer <session token>` (ADR-0009). Every endpoint needs a session unless marked **public**. |
| Authorization | Checked on every call, in the route, before the engine runs. A resident who asks for someone else's request gets `404`, not `403`, so the API never reveals that the request exists. |
| Pagination | Cursor-based. Lists return `{ "items": [...], "nextCursor": "..." \| null }`. Pass `?cursor=<nextCursor>&limit=<n>` for the next page. `limit` defaults to 20, maximum 50 (messages: maximum 100). |
| Writes | All writes go through REST. Socket.IO only delivers events (`docs/architecture.md`, rule 2). |
| Idempotency | Creating a request and sending a message take a client-generated `clientId` (UUID). Retrying with the same `clientId` returns the original instead of creating a duplicate. |
| Versioning | None for now. Changes are additive only (new optional fields, new endpoints). Removing or renaming a field needs a new path, because installed mobile apps update slowly. |

## Errors

Every error has the same shape:

```json
{
  "error": {
    "code": "REQUEST_ALREADY_CLAIMED",
    "message": "Another staff member already claimed this request.",
    "details": { "assigneeName": "Ana Cruz" },
    "requestId": "req-7f3a9c"
  }
}
```

- `code` is stable and machine-readable. Clients branch on it, never on `message`.
- `message` is human-readable English and safe to show.
- `details` is optional. For validation errors it lists each invalid field.
- `requestId` matches the pino log line and the Sentry event, so a user's screenshot can be traced (ADR-0013).

| HTTP status | `code` | When |
|---|---|---|
| `400` | `VALIDATION_FAILED` | The body or query doesn't match the schema. `details.fields` lists each problem, for example `{ "path": "title", "message": "Required" }`. |
| `400` | `INVALID_STATUS_TRANSITION` | The requested status change isn't allowed from the current status (see the table below). |
| `400` | `ATTACHMENT_INVALID` | A photo key is unknown, already used, too large or the wrong type. |
| `401` | `UNAUTHENTICATED` | No session, or it expired or was revoked. The client signs out locally. |
| `403` | `FORBIDDEN` | Signed in but not allowed, for example a resident trying to post. |
| `404` | `NOT_FOUND` | It doesn't exist, or the caller isn't allowed to know it exists. |
| `409` | `REQUEST_ALREADY_CLAIMED` | Lost the claim race (`docs/database.md`, Concurrency). |
| `409` | `STATUS_CONFLICT` | The status changed since the client loaded it. `details.currentStatus` holds the new value. The client refreshes. |
| `429` | `RATE_LIMITED` | Too many requests. The `Retry-After` header says when to try again. |
| `500` | `INTERNAL` | Unexpected. Logged and sent to Sentry. The message never includes internals. |

Better Auth's own endpoints return Better Auth's error format. The `api-client` package converts them to this shape so the apps only handle one.

## Endpoints

**Role** says who may call it: **R** resident, **S** staff, **A** admin, **public** no session needed.

### Authentication (Better Auth, `/api/auth`)

| Method and path | Role | Purpose |
|---|---|---|
| `POST /api/auth/sign-up/email` | public | Resident registration. Body: `name`, `email`, `password`, `barangayId`. The role is always `resident`. |
| `POST /api/auth/sign-in/email` | public | Sign in. Body: `email`, `password`. Web gets a cookie. Mobile and desktop read the session token from the response. |
| `POST /api/auth/sign-out` | any | Deletes the current session. The client also deletes its push token first. |
| `GET /api/auth/get-session` | any | The current user and session. Each call extends a session that's in use (sliding expiry, ADR-0009). |
| `GET /api/auth/list-sessions` | any | The caller's signed-in devices. |
| `POST /api/auth/revoke-session` | any | Signs out one device. Body: `token`. |
| `POST /api/auth/revoke-other-sessions` | any | Signs out every other device, for example after using a shared office PC. |

Sign-in, sign-up and password reset are rate-limited by Better Auth's built-in limiter.

### Profile

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/me` | any | The caller's profile: `id`, `name`, `email`, `role`, plus `barangay` (residents) or `office` (staff and admin). |
| `PATCH /api/me` | any | Change `name`. Residents can also change `barangayId`. |

### Directory (offices and services)

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/barangays` | public | All barangays, for the registration form. |
| `GET /api/offices` | public | All offices, each with `isOnline` (at least one staff member connected). |
| `GET /api/offices/:slug` | public | One office page: details, hotline, `isOnline`, and its active services. |
| `GET /api/services?module=assistance` | public | Active services, optionally filtered by module. |
| `GET /api/services/:id` | public | One service: requirements and `deadlineDays`. This is the "Ask before you go" page. |

The directory is public so residents can check requirements before registering.

### Requests

| Method and path | Role | Purpose |
|---|---|---|
| `POST /api/requests` | R | File a request. Creates the request, its conversation and the first message in one transaction. |
| `GET /api/requests` | R S A | List requests. The `queue` parameter depends on the role (below). |
| `GET /api/requests/:id` | R S A | One request with its service, office, assignee, status, `dueAt`, `isOverdue` and `conversationId`. |
| `GET /api/requests/:id/events` | R S A | The request's history (`request_events`), oldest first. |
| `POST /api/requests/:id/claim` | S | Claim an unassigned request in the caller's office. |
| `POST /api/requests/:id/assign` | A | Assign to a staff member of the request's office. Body: `assigneeId`. |
| `POST /api/requests/:id/status` | R S A | Change status. Body: `from`, `to`, optional `note`. See the transition table. |
| `POST /api/requests/:id/transfer` | S A | Move to another office. Body: `officeId`, `note`. Staff can only transfer out of their own office. |

**`GET /api/requests` queues:**

| Role | `queue` | Returns |
|---|---|---|
| Resident | (none) | Their own requests, newest first. |
| Staff | `new` | Unclaimed open requests in their office, oldest first. |
| Staff | `mine` | Open requests assigned to them. |
| Staff | `overdue` | Open requests in their office past `dueAt`, most overdue first. |
| Staff | `office` | Every request in their office, with optional `status`. |
| Admin | any of the above | Same queues, across all offices, with optional `officeId`. |

**Example: file a request.**

```http
POST /api/requests
Content-Type: application/json

{
  "clientId": "6f1c2e0a-8b3d-4c55-9a77-0d1e2f3a4b5c",
  "serviceId": "b0c5...",
  "title": "Clogged drainage canal on Rizal St.",
  "message": "The canal near the chapel overflows every time it rains.",
  "attachmentKeys": ["uploads/2026/12/4e2b9c.jpg"]
}
```

```http
201 Created

{
  "request": {
    "id": "9d2f...",
    "trackingNo": "MP-2026-000123",
    "title": "Clogged drainage canal on Rizal St.",
    "status": "received",
    "module": "concern",
    "service": { "id": "b0c5...", "name": "Clogged drainage" },
    "office": { "id": "e7a1...", "slug": "engineering", "name": "Municipal Engineering Office" },
    "assignee": null,
    "dueAt": "2026-12-24T09:00:00.000Z",
    "isOverdue": false,
    "conversationId": "41aa...",
    "createdAt": "2026-12-15T02:30:00.000Z",
    "updatedAt": "2026-12-15T02:30:00.000Z"
  }
}
```

**Example: lose a claim race.**

```http
POST /api/requests/9d2f.../claim

409 Conflict
{ "error": { "code": "REQUEST_ALREADY_CLAIMED", "message": "Another staff member already claimed this request.", "details": { "assigneeName": "Ana Cruz" }, "requestId": "req-81bd02" } }
```

A successful claim returns `200` with the updated request. If the request was `received`, the claim also moves it to `in_progress`.

**Status transitions.** Any change not listed returns `400 INVALID_STATUS_TRANSITION`.

| From | To | Who | Notes |
|---|---|---|---|
| `received` | `in_progress` | S A | Also happens automatically on claim or assign. |
| `in_progress` | `needs_info` | S A | The resident must act next. |
| `needs_info` | `in_progress` | S A | Also happens automatically when the resident sends a message. |
| `in_progress` | `resolved` | S A | |
| `resolved` | `in_progress` | R S A | Reopen: the resident says it isn't fixed. |
| `resolved` | `closed` | R A | The resident confirms, or the admin closes it. |

Every change writes a `request_events` row, emits `request:updated` and notifies the resident.

### Conversations and messages

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/conversations/:id/messages` | R S A | One page of messages. Query: `before` (older than this ID) or `after` (newer than this ID, for reconnect sync), and `limit`. |
| `POST /api/conversations/:id/messages` | R S A | Send a message. Body: `clientId`, `body`, optional `attachmentKeys`. |
| `POST /api/conversations/:id/read` | R S A | Mark read up to a message. Body: `lastReadMessageId`. |

Residents can access only their own conversations. Staff can access conversations of requests in their office. The admin can access any.

**Example: send a message.**

```http
POST /api/conversations/41aa.../messages

{ "clientId": "c3d9...", "body": "Here is the exact spot.", "attachmentKeys": ["uploads/2026/12/a81f.jpg"] }
```

```http
201 Created

{
  "message": {
    "id": "18342",
    "conversationId": "41aa...",
    "sender": { "id": "u_91x", "name": "Jun Reyes", "role": "resident" },
    "sentAsOffice": null,
    "body": "Here is the exact spot.",
    "attachments": [
      { "id": "f0e2...", "contentType": "image/jpeg", "width": 1280, "height": 960, "url": "https://...r2.cloudflarestorage.com/...", "urlExpiresAt": "2026-12-15T02:45:00.000Z" }
    ],
    "createdAt": "2026-12-15T02:31:12.000Z"
  }
}
```

A retry with the same `clientId` returns `200` with the saved message. A staff message has `sentAsOffice: { "id": ..., "name": "Municipal Engineering Office" }`, and the resident's app shows the office name.

**Example: page of messages.** `GET /api/conversations/41aa.../messages?before=18342&limit=50` returns `{ "items": [ ...newest first ], "nextCursor": "18290" }`. `nextCursor` is `null` at the start of the conversation.

### Photo uploads (ADR-0016)

| Method and path | Role | Purpose |
|---|---|---|
| `POST /api/uploads` | R S A | Get a presigned upload URL. Body: `contentType` (`image/jpeg`, `image/png` or `image/webp`). Returns `key`, `uploadUrl`, `expiresAt`. |
| `GET /api/attachments/:id/url` | R S A | A fresh download URL, when the one in a message has expired. Same access rules as the conversation. |

The client uploads with `PUT uploadUrl`, then sends `key` in `attachmentKeys`. The API checks the object's size and type before saving it. Upload URLs are rate-limited per user.

### Posts and feed

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/feed` | R S A | The Home feed, newest first. Residents get posts for everyone plus their barangay. Staff and the admin get all posts. |
| `GET /api/offices/:slug/posts` | public | One office's posts, filtered the same way when signed in as a resident. |
| `POST /api/posts` | S A | Publish. Body: `kind` (`announcement`, `advisory`, `clarification`), `title`, `body`, `targetsEveryone`, `barangayIds`. Staff post as their own office. The admin posts as the Office of the Administrator. |

Publishing a post creates notifications and pushes for every targeted resident. This runs in the background, in batches, so the `201` response doesn't wait for thousands of pushes.

### Notifications and push tokens

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/notifications` | any | The Notifications tab, newest first, cursor-paginated. |
| `GET /api/notifications/unread-count` | any | `{ "count": 3 }` for the badge. |
| `POST /api/notifications/read` | any | Body: `ids` (a list) or `all: true`. |
| `GET /api/push/vapid-public-key` | public | The public key the web app needs to subscribe to Web Push. |
| `POST /api/push-tokens` | any | Register this device. Body: `platform` (`expo` or `webpush`), `token` (the Expo token or the Web Push endpoint), `keys` (Web Push only). Upserts on `token`. |
| `DELETE /api/push-tokens` | any | Unregister this device on sign-out. Body: `token`. |

### Administration

| Method and path | Role | Purpose |
|---|---|---|
| `GET /api/admin/users` | A | Users, filtered by `role` or `officeId`. |
| `POST /api/admin/staff` | A | Create a staff account. Body: `name`, `email`, `temporaryPassword`, `officeId`. Calls Better Auth's admin API, so password hashing stays in Better Auth. |
| `POST /api/admin/users/:id/deactivate` | A | Ban the user and delete all their sessions. Their requests and messages stay. |
| `POST /api/admin/users/:id/revoke-sessions` | A | Sign the user out everywhere, for example after a lost phone. |
| `POST /api/admin/offices`, `PATCH /api/admin/offices/:id` | A | Create or edit an office. |
| `POST /api/admin/services`, `PATCH /api/admin/services/:id` | A | Create or edit a service, including `module`, `requirements`, `deadlineDays` and `isActive`. |

### Health (ADR-0013)

| Method and path | Role | Purpose |
|---|---|---|
| `GET /health` | public | `200 { "status": "ok" }` if the process is running. UptimeRobot pings it every 5 minutes. Never touches the database, so a slow Neon wake-up doesn't page anyone. |
| `GET /ready` | public | `200 { "status": "ready" }` if `SELECT 1` succeeds, otherwise `503 { "status": "unavailable", "checks": { "database": "fail" } }`. |

## Rate limits

`@fastify/rate-limit`, per user (per IP when signed out). The numbers are starting points.

| Endpoints | Limit |
|---|---|
| Better Auth sign-in, sign-up, password reset | Better Auth's built-in limiter |
| `POST /api/requests` | 10 per hour |
| `POST /api/conversations/:id/messages` | 30 per minute |
| `POST /api/uploads` | 20 per hour |
| Everything else | 300 per minute |
