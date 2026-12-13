# Real-time events

Socket.IO runs inside the same Fastify process as the REST API (ADR-0010). It **delivers** changes. It never makes them. Every change is first saved through a REST call (`docs/api.md`), then emitted. Payload types live in `packages/contracts/src/events.ts`, so the server and every client share one definition and a misspelled event name fails to compile.

## Connecting

```ts
// Web: same origin, the session cookie is sent automatically
const socket = io({ withCredentials: true });

// Mobile and desktop: send the session token in the handshake
const socket = io(API_URL, { auth: { token: sessionToken } });
```

1. On the handshake, the server validates the session with Better Auth (the same check as a REST call).
2. An invalid or missing session fails with `connect_error` and the message `UNAUTHENTICATED`. The client signs out locally.
3. A valid session joins the socket to its rooms (below). **The server chooses the rooms. A client can never join a room by name.**

## Rooms

| Room | Who is in it | Joined |
|---|---|---|
| `user:{userId}` | All of one user's devices | Automatically, on connect |
| `barangay:{barangayId}` | Residents of that barangay | Automatically, on connect (residents) |
| `office:{officeId}` | Staff of that office | Automatically, on connect (staff) |
| `admin` | The admin | Automatically, on connect (admin) |
| `conversation:{conversationId}` | Users with the conversation open on screen | When the client sends `conversation:open` and the server authorizes it |

Conversation rooms are joined only while a conversation is **open on screen**, not for every conversation a user has. Typing indicators only matter to someone looking at the chat, and the `user:{userId}` room already covers "you have a new message" for everything else.

## Acknowledgements

Client-to-server events take a callback. The server always answers with the same shape, using the error codes from `docs/api.md`:

```ts
type Ack<T> = { ok: true; data: T } | { ok: false; error: { code: string; message: string } };
```

## Client → server

| Event | Payload | Ack data | What the server does |
|---|---|---|---|
| `conversation:open` | `{ conversationId }` | `{ typing: TypingUser[] }` | Checks the caller can see the conversation (same rule as REST), then joins `conversation:{id}`. Returns `NOT_FOUND` otherwise. |
| `conversation:close` | `{ conversationId }` | none | Leaves the room, and clears the caller's typing state there. |
| `typing:start` | `{ conversationId }` | none | Broadcasts `typing` to the room, except the sender. Only works in an open conversation. |
| `typing:stop` | `{ conversationId }` | none | Broadcasts `typing` with `isTyping: false`. |

**Typing rules.** The client sends `typing:start` at most once every 3 seconds while the user types, and `typing:stop` when they send or clear the input. The server expires a typing state after 5 seconds without a new `typing:start`, so a dropped client never shows "typing…" forever. Typing is never stored.

## Server → client

| Event | Sent to | Payload | Client reaction |
|---|---|---|---|
| `message:new` | `conversation:{id}` | `{ message }` (the same shape as the REST response) | Appends the message, unless one with the same `id` is already shown. |
| `typing` | `conversation:{id}`, except the sender | `{ conversationId, user: { id, displayName }, isTyping }` | Shows or hides "… is typing". For staff, `displayName` is the office name ("Municipal Engineering Office is typing…"). |
| `request:created` | `office:{officeId}`, `admin` | `{ request }` (summary) | Adds it to the New queue. Electron shows a native notification. |
| `request:updated` | `office:{officeId}` (old and new office after a transfer), `admin`, `conversation:{id}`, `user:{residentId}` | `{ request }` (summary, including `status`, `officeId`, `assignee`, `updatedAt`) | Each queue recomputes whether the request belongs in it. If `officeId` is no longer the caller's office, it is removed. |
| `notification:new` | `user:{userId}` | `{ notification, unreadCount }` | Updates the badge and the Notifications tab. Electron shows a native notification (ADR-0011). |
| `post:new` | `barangay:{id}` for each target, or every socket for everyone posts | `{ post }` (summary) | Adds it to the top of the Home feed. |
| `presence:office` | Every socket | `{ officeId, isOnline }` | Updates the online dot on office pages and the "Ask this office" button. |
| `session:revoked` | The revoked session's sockets | `{}` | Signs out locally. The server then disconnects the socket. |

**Request summaries** carry only what queues need: `id`, `trackingNo`, `title`, `status`, `module`, `officeId`, `assignee`, `dueAt`, `isOverdue`, `updatedAt`. The full detail is fetched over REST when a request is opened.

**What triggers each event:**

| REST call or job | Events emitted (after the database commit) |
|---|---|
| `POST /api/requests` | `request:created`, `notification:new` to the office's staff |
| `POST /api/conversations/:id/messages` | `message:new`. `notification:new` to each member who doesn't have the conversation open. A resident's message on a `needs_info` request also emits `request:updated`. |
| Claim, assign, status change | `request:updated`, `notification:new` to the resident (and to the assignee when assigned) |
| Transfer | `request:updated` to both offices, `notification:new` to the resident and the new office's staff |
| `POST /api/posts` | `post:new`, `notification:new` to each targeted resident |
| Accountability clock | `request:updated` with `isOverdue: true`, `notification:new` to the admin (near the deadline and when overdue) |
| Session revoked or user deactivated | `session:revoked` |

Pushes (Expo and Web Push) are sent by the notification dispatcher for the same `notification:new` records. A device that is connected gets the socket event, and a closed app gets the push. The in-app record is the same either way.

## Presence

An office is **online** when at least one of its staff has a connected socket. The server keeps a count per office in memory: +1 on connect, −1 on disconnect. It emits `presence:office` only when the count changes between 0 and 1, so a busy office doesn't flood clients. Desktop staff stay connected while the app is open, which is the "always-open workstation" use (ADR-0005).

The count lives in one process's memory. That is correct while there is one backend instance. A second instance would need the Socket.IO Redis adapter (ADR-0010).

## Reconnecting

Socket.IO reconnects automatically with backoff. Events sent while a client was disconnected are **not replayed**, because the database is the source of truth. On every `connect` after the first, the client:

1. Re-sends `conversation:open` for the conversation on screen.
2. Fetches missed messages: `GET /api/conversations/:id/messages?after=<newest shown id>`.
3. Refetches the queue on screen (staff) and `GET /api/notifications/unread-count`.

Rooms other than conversations are rejoined by the server on its own, because the server joins them on every connect.

This also covers Render's free tier waking from sleep (ADR-0015): sockets drop, clients reconnect, and REST fills the gap.

## Security

- The session is checked on connect. When a session is revoked, the server finds that session's sockets and sends `session:revoked`, then disconnects them, so a revoked device stops receiving events immediately, not at its next reconnect.
- Every client event is validated against its Zod schema. An invalid payload gets an ack with `VALIDATION_FAILED` and is otherwise ignored.
- `typing:start` is rate-limited per socket (at most 1 per second is processed).
- Message bodies are never logged (ADR-0013).
