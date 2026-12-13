---
status: accepted
date: 2026-12-13
---

# Socket.IO for real-time events

MayPaki pushes new messages, typing indicators, office online presence, live queue updates (New, Mine, Overdue) and status changes to connected clients. We use **Socket.IO**, attached to the one Fastify backend, because its **rooms map directly onto our domain**: one room per conversation, one per office queue, and one for the admin. An event is sent only to the room that should see it. It also provides automatic reconnection, heartbeats, acknowledgements and a long-polling fallback, with client libraries for the browser, React Native and Electron.

## Considered Options

- **Raw WebSocket (`@fastify/websocket`):** lightest and standard, but rooms, reconnection, heartbeats and acknowledgements would all be hand-built.
- **Hosted real-time service (Ably, Pusher):** presence and channels come ready-made, but it is an extra external service with cost, lock-in and its own auth integration.
- **Server-Sent Events plus REST:** simple, but one-way only. Typing indicators would need REST calls, which is clunky for chat.

## Consequences

- **The server decides room membership.** On connect, it authenticates the session token (ADR-0009) and joins the socket to rooms based on the user's role, office and conversation membership. A client never chooses its own rooms.
- Socket.IO is not the source of truth. Messages are saved to PostgreSQL first, then emitted. After a reconnect, clients fetch missed messages over REST ("messages after ID X").
- With a single backend instance, presence is tracked in memory. Running several instances would need the Socket.IO Redis adapter. That's not needed now (YAGNI).
