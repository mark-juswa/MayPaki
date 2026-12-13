# Database schema

PostgreSQL on Neon (ADR-0007), defined in Drizzle (ADR-0008) under `apps/api/src/db/schema/`. This document is the source for the ERD, the tables, their constraints and indexes, and the queries that need them.

## Design rules

1. **A module is a category, not a table.** `services.module` says which module a service belongs to. Adding a module adds rows, never tables (PROJECT_CONTEXT section 6).
2. **Routing comes from the service.** A request names a service, and the request's office starts as that service's office. Every request has an office. The admin's verification queue is a seeded "Office of the Administrator".
3. **Overdue is derived, not stored.** A request is overdue when `due_at < now()` and its status is not Resolved or Closed. Storing it would let the flag and the clock disagree.
4. **History is append-only.** Status changes, claims, assignments and transfers are written to `request_events` and never updated.
5. **High-volume tables use ordered `bigint` IDs.** `messages`, `notifications` and `request_events` grow fastest and are paginated by ID. Everything else uses UUIDs (Better Auth's tables use the text IDs it generates).
6. **Table names are plural.** Better Auth is configured with `usePlural: true`, so its tables are `users`, `sessions`, `accounts` and `verifications`. This also avoids `user`, which is a reserved word in Postgres.

## ERD

```mermaid
erDiagram
    barangays ||--o{ users : "residents live in"
    offices ||--o{ users : "staff work in"
    users ||--o{ sessions : has
    users ||--o{ accounts : has
    users ||--o{ push_tokens : registers
    users ||--o{ notifications : receives

    offices ||--o{ services : provides
    services ||--o{ requests : "requested as"
    offices ||--o{ requests : "currently handles"
    users ||--o{ requests : "files (resident)"
    users |o--o{ requests : "assigned to (staff)"
    requests ||--o{ request_events : "history of"
    users ||--o{ request_events : "acted by"

    requests ||--|| conversations : has
    conversations ||--o{ conversation_members : includes
    users ||--o{ conversation_members : "is member"
    conversations ||--o{ messages : contains
    users ||--o{ messages : sends
    messages ||--o{ attachments : carries

    offices ||--o{ posts : publishes
    users ||--o{ posts : authors
    posts ||--o{ post_barangays : "targets"
    barangays ||--o{ post_barangays : "targeted by"

    users {
        text id PK
        text name
        text email UK
        boolean email_verified
        text role "resident | staff | admin"
        uuid barangay_id FK "residents only"
        uuid office_id FK "staff and admin only"
        boolean banned
        timestamptz created_at
    }
    sessions {
        text id PK
        text user_id FK
        text token UK
        timestamptz expires_at
        text user_agent
        text ip_address
    }
    accounts {
        text id PK
        text user_id FK
        text provider_id
        text password "hash"
    }
    verifications {
        text id PK
        text identifier
        text value
        timestamptz expires_at
    }
    barangays {
        uuid id PK
        text name UK
    }
    offices {
        uuid id PK
        text slug UK
        text name
        text description
        text hotline
    }
    services {
        uuid id PK
        uuid office_id FK
        text module "assistance | concern | directory | verification"
        text name
        text requirements
        smallint deadline_days "3, 7 or 20"
        boolean is_active
    }
    requests {
        uuid id PK
        text tracking_no UK "MP-2026-000123"
        text resident_id FK
        uuid service_id FK
        uuid office_id FK
        text assignee_id FK "null until claimed"
        text title
        request_status status
        timestamptz due_at
        timestamptz deadline_alert_sent_at
        timestamptz overdue_alert_sent_at
        timestamptz created_at
        timestamptz updated_at
    }
    request_events {
        bigint id PK
        uuid request_id FK
        text actor_id FK
        text type "created | status_changed | claimed | assigned | transferred"
        request_status from_status
        request_status to_status
        uuid from_office_id FK
        uuid to_office_id FK
        text assignee_id FK
        text note
        timestamptz created_at
    }
    conversations {
        uuid id PK
        uuid request_id FK, UK
        timestamptz last_message_at
    }
    conversation_members {
        uuid conversation_id PK, FK
        text user_id PK, FK
        bigint last_read_message_id
        timestamptz joined_at
    }
    messages {
        bigint id PK
        uuid conversation_id FK
        text sender_id FK
        uuid sent_as_office_id FK "set when staff send"
        uuid client_id "idempotency key"
        text body
        timestamptz created_at
    }
    attachments {
        uuid id PK
        bigint message_id FK
        text object_key UK "R2 key"
        text content_type
        integer size_bytes
        integer width
        integer height
    }
    posts {
        uuid id PK
        uuid office_id FK
        text author_id FK
        text kind "announcement | advisory | clarification"
        text title
        text body
        boolean targets_everyone
        timestamptz created_at
    }
    post_barangays {
        uuid post_id PK, FK
        uuid barangay_id PK, FK
    }
    notifications {
        bigint id PK
        text user_id FK
        text type "message | status_changed | new_request | post | deadline_alert"
        text title
        text body
        uuid request_id FK
        uuid post_id FK
        timestamptz read_at
        timestamptz created_at
    }
    push_tokens {
        uuid id PK
        text user_id FK
        text platform "expo | webpush"
        text token UK "Expo token or Web Push endpoint"
        jsonb keys "p256dh and auth, webpush only"
        timestamptz created_at
        timestamptz last_used_at
    }
```

## Entities

There are 17 tables. The 6 required entities are `users`, `sessions`, `conversations`, `conversation_members`, `messages` and `push_tokens`. Better Auth adds `accounts` and `verifications`. The other 9 are MayPaki's domain, one of which (`post_barangays`) is only a join table.

### Accounts and access

| Table | Purpose | Key constraints |
|---|---|---|
| `users` | Everyone who signs in: residents, staff and the admin. Better Auth owns the core columns. MayPaki adds `role`, `barangay_id` and `office_id`. | `email` unique. `CHECK`: a resident has a `barangay_id` and no `office_id`; staff and the admin have an `office_id` (the admin's is the Office of the Administrator). |
| `sessions` | One row per signed-in device (ADR-0009). Deleting the row revokes the session on the next request. | `token` unique. `ON DELETE CASCADE` from `users`. |
| `accounts` | Better Auth's login methods. Holds the password hash. Never exposed by the API. | `ON DELETE CASCADE` from `users`. |
| `verifications` | Better Auth's email verification and password reset tokens. Short-lived. | Rows expire by `expires_at`. |
| `push_tokens` | One row per device that can receive push (ADR-0011). | `token` unique, so re-registering the same device updates its row instead of duplicating it. `CHECK (platform <> 'webpush' OR keys IS NOT NULL)`. Rows are deleted on `DeviceNotRegistered` or `410 Gone`. |

### Offices and services

| Table | Purpose | Key constraints |
|---|---|---|
| `barangays` | The municipality's barangays. Seeded, rarely changed. | `name` unique. |
| `offices` | Municipal offices, including the seeded Office of the Administrator. | `slug` unique, used in URLs. |
| `services` | What an office provides: its module, requirements and legal deadline. This is how a request is routed. | `CHECK (deadline_days IN (3, 7, 20))`. `module` is a Postgres enum. Services are deactivated with `is_active`, never deleted, because requests reference them. |

### Requests

| Table | Purpose | Key constraints |
|---|---|---|
| `requests` | The center of the engine. One row per resident submission. | `tracking_no` unique, built from a Postgres sequence. `resident_id` `NOT NULL` (no anonymous requests). `office_id` `NOT NULL`. `status` is the `request_status` enum: `received`, `in_progress`, `needs_info`, `resolved`, `closed`. `due_at` is calculated once at creation: `deadline_days` working days, skipping Saturdays and Sundays, in Asia/Manila time. |
| `request_events` | The audit trail: who did what to a request, and when. | Insert-only. `type` decides which columns are set, for example `transferred` sets `from_office_id` and `to_office_id`. |

`office_id` is stored on the request even though the service has one, because a **transfer** changes the request's office but not the service the resident asked for.

`deadline_alert_sent_at` and `overdue_alert_sent_at` make the accountability clock **idempotent**: the clock only alerts on rows where these are still null, then sets them, so a restart or a second run never sends a duplicate alert.

### Conversations

| Table | Purpose | Key constraints |
|---|---|---|
| `conversations` | The chat thread of one request. | `request_id` unique: exactly one conversation per request. `last_message_at` orders inbox lists. |
| `conversation_members` | Who is in the conversation: the resident and the assigned staff member (or the admin, when assigned). Drives Socket.IO room joins and unread counts. | Primary key `(conversation_id, user_id)`, so no one is added twice. On a transfer, staff members are removed in the same transaction. |
| `messages` | One chat entry. Staff messages carry `sent_as_office_id`, so the resident sees the office, not the person. | `CHECK (char_length(body) BETWEEN 1 AND 4000)`. `UNIQUE (sender_id, client_id)`: a message retried after a dropped connection is saved once. |
| `attachments` | Photos on a message, stored in R2 (ADR-0016). Only the key and metadata live here. | `object_key` unique. `CHECK (content_type IN ('image/jpeg', 'image/png', 'image/webp'))`. `CHECK (size_bytes <= 5242880)` (5 MB). |

A message with only a photo still needs text, so the client sends a short caption or a default such as "Photo". This keeps the body check simple.

### Posts and notifications

| Table | Purpose | Key constraints |
|---|---|---|
| `posts` | Official announcements, advisories and "Is this official?" clarifications. Only staff and the admin can create them (checked in the API). | `CHECK`: a post either targets everyone or has at least one `post_barangays` row. That rule spans two tables, so it is enforced in the engine, inside one transaction. |
| `post_barangays` | Which barangays a targeted post is for. | Primary key `(post_id, barangay_id)`. |
| `notifications` | The in-app Notifications tab: the reliable record of every reply, status change, new request, post and deadline alert. A push is one delivery of a notification. | `read_at` null means unread. |

## Indexes

Each index exists for a specific query. Primary keys and `UNIQUE` constraints already create their own indexes and aren't repeated here.

| Index | Query it serves |
|---|---|
| `requests (office_id, created_at) WHERE assignee_id IS NULL AND status NOT IN ('resolved','closed')` | The **New** queue: unclaimed open requests in my office, oldest first. Partial, so it only holds open, unclaimed rows. |
| `requests (assignee_id, updated_at) WHERE status NOT IN ('resolved','closed')` | The **Mine** queue. |
| `requests (due_at) WHERE status NOT IN ('resolved','closed')` | The **Overdue** queue and the accountability clock's scan (`due_at < now()`, or `due_at < now() + interval` for near-deadline alerts). |
| `requests (resident_id, created_at DESC)` | A resident's "My requests" list. |
| `request_events (request_id, id)` | A request's history, in order. |
| `conversation_members (user_id)` | Which conversations a user belongs to: Socket.IO room joins on connect. |
| `messages (conversation_id, id)` | Message pagination and reconnect sync (below). |
| `attachments (message_id)` | Loading the photos for a page of messages. |
| `post_barangays (barangay_id, post_id)` | The Home feed for one barangay. |
| `posts (created_at DESC, id DESC)` | The Home feed's order. |
| `notifications (user_id, id DESC)` | The Notifications tab, newest first. |
| `notifications (user_id) WHERE read_at IS NULL` | The unread badge count. |
| `push_tokens (user_id)` | Finding a user's devices to push to. |
| `users (office_id)`, `users (barangay_id)` | Office staff lists, and barangay broadcast targeting. |
| `sessions (user_id)` | Listing and revoking a user's sessions. |

## Message pagination

Messages use **keyset (cursor) pagination on `id`**, not `OFFSET`. `messages.id` is a `bigint` identity, so a higher ID always means a later message.

```sql
-- Open a conversation: the latest 50 messages
SELECT * FROM messages
WHERE conversation_id = $1
ORDER BY id DESC
LIMIT 50;

-- Scroll up: 50 messages older than the oldest one shown
SELECT * FROM messages
WHERE conversation_id = $1 AND id < $before_id
ORDER BY id DESC
LIMIT 50;

-- Reconnect sync: everything missed since the newest one shown
SELECT * FROM messages
WHERE conversation_id = $1 AND id > $after_id
ORDER BY id ASC
LIMIT 200;
```

**Why not `OFFSET`?** `OFFSET 5000` makes Postgres read and discard 5,000 rows, so it gets slower the further back you scroll. Also, if a new message arrives between two page loads, every offset shifts by one, so a message is shown twice or skipped. A cursor uses the `(conversation_id, id)` index to jump straight to the right place, costs the same on every page, and isn't affected by new messages.

The same pattern pages `notifications` (by `id`) and the Home feed (by `(created_at, id)`).

## Concurrency

| Situation | How it's handled |
|---|---|
| Two staff claim the same request | One conditional statement: `UPDATE requests SET assignee_id = $me, updated_at = now() WHERE id = $id AND assignee_id IS NULL AND status NOT IN ('resolved','closed')`. Zero rows updated means someone else won, and the API returns `409 Conflict`. The claim event and the conversation membership are written in the same transaction. |
| Two people change a request's status at once | The update includes the expected current status: `... WHERE id = $id AND status = $expected`. Zero rows means the status changed underneath, and the API returns `409 Conflict`, so the client refreshes. |
| Transfer | One transaction: update `office_id` and clear `assignee_id`, remove staff from `conversation_members`, insert a `transferred` event. Either all of it happens or none of it does. |
| A message retried after a dropped connection | `UNIQUE (sender_id, client_id)`. The retry hits the constraint, and the API returns the message that was already saved. |
| The clock runs twice, or during a restart | The alert timestamp columns (`deadline_alert_sent_at`, `overdue_alert_sent_at`) are set in the same `UPDATE ... WHERE ... IS NULL` that selects the rows, so each alert fires once. |

## Growth

Message volume is the table that grows. At municipal scale (thousands of requests a year, tens of messages each), `messages` stays in the low millions of rows for years. The `(conversation_id, id)` index keeps every page query fast regardless of total size, because each query only touches one conversation's rows. Partitioning or archiving isn't needed now (YAGNI). If it ever is, `messages` can be partitioned by `created_at` without changing the API.

Photos don't grow the database: only their keys are stored here, and the files live in R2 (ADR-0016).

## Deletion and retention

- Requests, conversations, messages and `request_events` are **never deleted**. They are the record the accountability clock and the audit trail depend on. Foreign keys to them use `ON DELETE RESTRICT`.
- A user who leaves is **deactivated** (Better Auth's `banned` flag, with all sessions deleted), not deleted, because their messages and actions must still point to them.
- `sessions`, `accounts`, `push_tokens` and `notifications` cascade from `users`, because they mean nothing without the user.
- A real erasure request under the Data Privacy Act would anonymize the user's name and email in place rather than delete the row. The procedure is out of scope for the hackathon.
