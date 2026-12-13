# System architecture

MayPaki is **one backend process, one database, one photo store and three clients**. The backend is a single Fastify process on Render (ADR-0006, ADR-0015). Inside it there are several logical components, each with one job. They are shown as separate boxes so each responsibility is visible, but they deploy and scale together. There are no microservices.

## Diagram

```mermaid
flowchart LR
    subgraph Clients
        WEB["Web app<br/>Vite + React SPA<br/>(residents, admin)"]
        DESK["Desktop app<br/>Electron wrapping the web build<br/>(staff, admin)"]
        MOB["Mobile app<br/>Expo, iOS + Android<br/>(residents)"]
    end

    subgraph Render["Render web service: one Fastify process (Node.js)"]
        STATIC["Static file server<br/>serves the web build"]
        AUTH["Auth<br/>Better Auth: sessions, roles"]
        API["REST API<br/>routes + schema validation"]
        RT["Real-time gateway<br/>Socket.IO rooms, presence, typing"]
        ENGINE["Request engine<br/>requests, routing, claims,<br/>transfers, status history"]
        NOTIFY["Notification dispatcher<br/>in-app records + push fan-out"]
        CLOCK["Accountability clock<br/>scheduled deadline check"]
        HEALTH["Health endpoints<br/>/health, /ready"]
    end

    DB[("Neon PostgreSQL<br/>via Drizzle")]
    R2[("Cloudflare R2<br/>private photo bucket")]

    subgraph External["External services"]
        EXPO["Expo Push Service<br/>(APNs, FCM)"]
        WPUSH["Browser push services<br/>(Web Push, VAPID)"]
        SENTRY["Sentry<br/>error tracking"]
        UPTIME["UptimeRobot<br/>uptime + keep-alive"]
        EAS["EAS Build / Submit"]
        GHR["GitHub Releases<br/>desktop installers + updates"]
    end

    WEB -- "HTTPS GET (same origin)" --> STATIC
    WEB -- "HTTPS REST + session cookie" --> API
    DESK -- "HTTPS REST + bearer token" --> API
    MOB -- "HTTPS REST + bearer token" --> API
    WEB <-- "Socket.IO (WSS)" --> RT
    DESK <-- "Socket.IO (WSS)" --> RT
    MOB <-- "Socket.IO (WSS)" --> RT

    API --> AUTH
    RT -- "authenticate on connect" --> AUTH
    API --> ENGINE
    ENGINE -- "after commit: emit to rooms" --> RT
    ENGINE -- "after commit: notify" --> NOTIFY
    CLOCK -- "overdue + near-deadline" --> ENGINE

    AUTH -- SQL --> DB
    ENGINE -- SQL --> DB
    NOTIFY -- SQL --> DB
    HEALTH -- "SELECT 1 (/ready)" --> DB
    ENGINE -- "presign URLs, HEAD size check (S3 API)" --> R2
    Clients -- "HTTPS PUT / GET with presigned URL" --> R2

    NOTIFY -- "HTTPS, batches of 100" --> EXPO
    NOTIFY -- "HTTPS, VAPID-signed" --> WPUSH
    EXPO -. push .-> MOB
    WPUSH -. push .-> WEB

    UPTIME -- "GET /health every 5 min" --> HEALTH
    Render -. errors .-> SENTRY
    Clients -. errors .-> SENTRY
    EAS -. "store builds" .-> MOB
    GHR -. "electron-updater" .-> DESK
```

## Components and responsibilities

### Clients

| Component | Responsibility | Talks to |
|---|---|---|
| **Web app** (Vite + React SPA, ADR-0003) | Resident and admin interface in the browser. Registers a service worker for Web Push. | Backend over same-origin HTTPS (cookie session) and Socket.IO. |
| **Desktop app** (Electron, ADR-0005) | Staff workstation: live queues, claiming, chat. Shows native OS notifications for Socket.IO events instead of using a push service (ADR-0011). | Backend over HTTPS with a bearer token kept in Electron `safeStorage`, and Socket.IO. |
| **Mobile app** (Expo, ADR-0004) | Resident interface on iOS and Android. Registers an Expo push token. | Backend over HTTPS with a bearer token kept in `expo-secure-store`, and Socket.IO. Receives pushes from the Expo Push Service. |

All three clients share the API client, types and validation schemas from shared monorepo packages (phase 3).

### Backend (one Fastify process)

| Component | Responsibility | Owns |
|---|---|---|
| **Static file server** (`@fastify/static`) | Serves the built web app, so the web app and API share one origin and cookie auth works without CORS (ADR-0015). | Nothing stateful. |
| **Auth** (Better Auth, ADR-0009) | Registration, login, logout, session creation, refresh and revocation. Resolves who is calling and what role they have. | `user`, `session`, `account`, `verification` tables. |
| **REST API** | The only entry point for writes. Validates input with schemas, checks authorization, calls the request engine, returns JSON. | Route definitions and the error format (phase 5). |
| **Request engine** | The core domain: create a request, route it to an office, set its deadline from the service, change status, claim, assign, transfer, save messages and their photo attachments, write status history. Issues presigned R2 URLs only to users allowed to see the conversation. Enforces the rules in one place for every module. | Requests, conversations, members, messages, attachments, status history, offices, services, posts. |
| **Real-time gateway** (Socket.IO, ADR-0010) | Delivers events to connected clients: new messages, typing, office presence, queue updates, status changes. The server decides room membership after authenticating the socket. | Room membership and in-memory presence. Not a source of truth. |
| **Notification dispatcher** | Turns a domain event into an in-app notification record, then pushes it to the user's devices. Deletes dead tokens (`DeviceNotRegistered`, `410 Gone`). Handles barangay-filtered broadcasts. | Notifications and push tokens. |
| **Accountability clock** | A scheduled job inside the process that finds requests near or past their deadline, alerts the admin and marks them Overdue, through the request engine. The same scheduler runs the daily cleanup of orphan photo uploads (ADR-0016). | No tables of its own. |
| **Health endpoints** | `GET /health` (the process is alive) and `GET /ready` (the database answers). | Nothing. |

### Data

| Component | Responsibility |
|---|---|
| **Neon PostgreSQL** (ADR-0007, ADR-0008) | The single source of truth for every entity. Accessed only by the backend, through Drizzle. |
| **Cloudflare R2** (ADR-0016) | Stores photo files in a private bucket. Postgres holds only each photo's object key and metadata. Clients upload and download directly with short-lived presigned URLs, so image bytes never pass through Render. |

### External services

| Service | Used for |
|---|---|
| **Expo Push Service** | Mobile pushes. It forwards them to APNs (iOS) and FCM (Android). |
| **Browser push services** | Web pushes, sent with the `web-push` library and VAPID keys. |
| **Sentry** | Error tracking on all five targets (ADR-0013). |
| **UptimeRobot** | Availability monitoring, and the keep-alive for Render's free tier (ADR-0015). |
| **EAS** | Builds and store submission for the mobile app. |
| **GitHub Releases** | Desktop installers and auto-updates. |

## Architectural rules

1. **Write to the database first, then emit.** A change is committed to Postgres before any Socket.IO event or push is sent. A client that missed events (offline, reconnected, cold start) fetches them over REST ("messages after ID X"). Real-time and push are only ways of delivering the change, never the record of it.
2. **Writes go through REST and reads come through Socket.IO.** Sending a message, claiming, changing a status and transferring are REST calls, so they share one validation, authorization and error path. Socket.IO carries server-to-client events, plus typing indicators, which are short-lived and never stored.
3. **Every module goes through the request engine.** Assistance, community concerns, verification requests and "Ask this office" are all request categories. No module gets its own routes, tables or flow (PROJECT_CONTEXT section 6).
4. **The server decides who sees what.** Authorization is checked in the REST API for every call and when the socket joins rooms. Every user joins their own `user` room, residents their barangay room, staff their office room and the admin the admin room. A conversation room is joined only while that conversation is open on screen, and only after the same access check as REST (`docs/realtime-events.md`).
5. **Claims are atomic.** A claim is one conditional `UPDATE ... WHERE assignee_id IS NULL`. If zero rows change, someone else claimed it first, and the API returns a conflict. No locks, no queue.
6. **Push is best-effort, the Notifications tab is reliable.** Every notification is stored before it is pushed.
7. **Photos go straight between the client and R2.** The backend only signs URLs and checks size and type. It never streams image bytes (ADR-0016).
8. **No personal data in logs or Sentry.** Message bodies and personal fields are redacted (pino `redact`, Sentry `beforeSend`) under the Data Privacy Act (ADR-0013).

## Tracing a user story: Jun reports a clogged canal

1. Jun submits a community concern on mobile: `POST` to the **REST API** with a bearer token. **Auth** identifies Jun as a resident.
2. The **request engine** routes the request to the engineering office, sets the deadline from the service, and saves the request, its conversation and Jun as a member to **Postgres**.
3. After the commit, the **real-time gateway** emits a queue update to the engineering office room. Staff see it live in the **desktop app**, which shows a native notification.
4. A staff member claims it (`POST` claim). The conditional update succeeds, and the staff member becomes a conversation member.
5. Staff reply asking for the exact location. Jun answers with a photo of the canal: the app gets a presigned URL from the API, uploads the photo to **R2**, then sends the message with the photo's key.
6. Each message is saved, then emitted to the conversation room. When Jun's app is closed, the **notification dispatcher** stores a notification and sends it through the **Expo Push Service**.
7. Staff set the status to In progress, then Resolved. Each change writes status history and triggers a push.
8. If nobody had acted, the **accountability clock** would have alerted the admin near the deadline and marked the request Overdue after it.

## Not yet in the diagram

- **Horizontal scaling.** One instance keeps presence in memory. More than one instance would need the Socket.IO Redis adapter and a single owner for the clock job (ADR-0010). Not needed now.
