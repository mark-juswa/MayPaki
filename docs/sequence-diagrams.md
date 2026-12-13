# Sequence diagrams

How the components in `docs/architecture.md` work together over time. Endpoints are from `docs/api.md`, events from `docs/realtime-events.md`, tables from `docs/database.md`.

- **Authentication:** 1. registration and web sign-in, 2. mobile and desktop sign-in, 3. sessions staying alive (the token refresh equivalent), 4. sign-out and revocation, 5. connecting the socket
- **Messaging:** 6. sending a message, 7. a photo message, 8. reconnecting after a drop, 9. claiming a request
- **Notifications:** 10. registering for push, 11. push delivery and dead tokens, 12. a barangay advisory, 13. the accountability clock

---

## Authentication

MayPaki uses Better Auth sessions, not JWTs (ADR-0009). A session is a row in `sessions`. Each client keeps the session token in the safest place its platform offers:

| Client | Where the token lives | How it is sent |
|---|---|---|
| Web | `httpOnly`, `Secure`, `SameSite=Lax` cookie. JavaScript can't read it, so an XSS bug can't steal it. | The browser sends it automatically. The API is on the same origin (ADR-0015). |
| Mobile (Expo) | `expo-secure-store`, which uses the iOS Keychain and Android Keystore | `Authorization: Bearer <token>` |
| Desktop (Electron) | Encrypted with Electron `safeStorage` (the OS credential store), read only by the main process | `Authorization: Bearer <token>`, handed to the web code through the preload bridge |

### 1. Resident registration and web sign-in

```mermaid
sequenceDiagram
    autonumber
    actor R as Resident
    participant W as Web app
    participant A as Better Auth (in Fastify)
    participant DB as Postgres

    R->>W: Fill in name, email, password, barangay
    W->>A: POST /api/auth/sign-up/email
    A->>A: Validate input and rate limit
    A->>DB: Check email is not taken
    alt Email already registered
        A-->>W: 422 with error code
        W-->>R: Show "Email already in use"
    else New email
        A->>A: Hash password
        A->>DB: INSERT users (role resident, barangay_id) and accounts (password hash)
        A->>DB: INSERT sessions (token, expires_at = now + 7 days)
        A-->>W: 200 user, Set-Cookie session token (httpOnly, Secure, SameSite=Lax)
        W-->>R: Signed in, show Home feed
    end

    Note over R,DB: Signing in later works the same way
    R->>W: Email and password
    W->>A: POST /api/auth/sign-in/email
    A->>DB: Load account and compare password hash
    alt Wrong email or password
        A-->>W: 401
        W-->>R: Show "Wrong email or password" (never says which one)
    else Correct
        A->>DB: INSERT sessions
        A-->>W: 200 user, Set-Cookie session token
    end
```

Staff don't register. The admin creates their account with `POST /api/admin/staff`, and the staff member signs in the same way.

### 2. Mobile and desktop sign-in (bearer token)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as Mobile or desktop app
    participant S as Secure storage
    participant A as Better Auth (in Fastify)
    participant DB as Postgres

    U->>C: Email and password
    C->>A: POST /api/auth/sign-in/email
    A->>DB: Verify password hash, INSERT sessions
    A-->>C: 200 user and session token
    alt Mobile
        C->>S: expo-secure-store setItem (Keychain or Keystore)
    else Desktop
        C->>S: safeStorage.encryptString, saved by the Electron main process
    end

    Note over U,DB: Next app launch
    C->>S: Read and decrypt the token
    C->>A: GET /api/auth/get-session with Authorization Bearer token
    alt Session valid
        A-->>C: 200 user and session
        C-->>U: Open the app, already signed in
    else Expired or revoked
        A-->>C: 401
        C->>S: Delete the token
        C-->>U: Show the sign-in screen
    end
```

### 3. Sessions staying alive (the token refresh equivalent)

The requirements ask for token refresh "or an equivalent secure mechanism". MayPaki uses a **sliding session**: every authenticated call checks the session row, and a session in use is extended. There's no separate refresh token, because the session itself is checked on every request and can be revoked at any moment.

```mermaid
sequenceDiagram
    autonumber
    participant C as Any client
    participant F as Fastify route
    participant A as Better Auth
    participant DB as Postgres

    C->>F: GET /api/requests with cookie or bearer token
    F->>A: getSession(headers)
    A->>DB: SELECT session by token, join user
    alt No row, or expires_at has passed
        A-->>F: null
        F-->>C: 401 UNAUTHENTICATED
        C->>C: Clear local session, show sign-in
    else User is banned
        A-->>F: null
        F-->>C: 401 UNAUTHENTICATED
    else Valid
        opt Session last extended more than 1 day ago
            A->>DB: UPDATE sessions SET expires_at = now + 7 days
            Note over A,C: Web gets a refreshed cookie. Bearer clients keep the same token.
        end
        A-->>F: user and session
        F->>F: Check role and ownership for this route
        F-->>C: 200 data
    end
```

A user active at least once a week stays signed in. A device left unused for 7 days is signed out on its next call.

### 4. Sign-out and revoking a session

Revocation is why sessions beat stateless JWTs on shared office PCs: deleting the row ends the session **on the very next request**, and the server also cuts the device's open socket.

```mermaid
sequenceDiagram
    autonumber
    actor U as Staff member
    participant D1 as Desktop at the office
    participant D2 as Phone
    participant API as Fastify (REST and Better Auth)
    participant RT as Socket.IO gateway
    participant DB as Postgres

    Note over U,DB: Normal sign-out on the office PC
    U->>D1: Sign out
    D1->>API: DELETE /api/push-tokens (this device, if any)
    D1->>API: POST /api/auth/sign-out
    API->>DB: DELETE sessions WHERE token = current
    API->>RT: Session ended
    RT-->>D1: session:revoked, then disconnect
    D1->>D1: Delete token from safeStorage

    Note over U,DB: Forgot to sign out, revoke from the phone
    U->>D2: Sign out all other devices
    D2->>API: POST /api/auth/revoke-other-sessions
    API->>DB: DELETE sessions WHERE user_id = me AND token != current
    API->>RT: Sessions ended
    RT-->>D1: session:revoked, then disconnect
    D1->>D1: Delete token, show sign-in screen
    Note over D1,API: Any later REST call from D1 gets 401
```

The admin can do the same for any user with `POST /api/admin/users/:id/revoke-sessions`, for example after a lost phone. Deactivating a user bans them and deletes all their sessions.

### 5. Connecting the real-time socket

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant RT as Socket.IO gateway
    participant A as Better Auth
    participant DB as Postgres

    alt Web
        C->>RT: Handshake, cookie sent automatically
    else Mobile or desktop
        C->>RT: Handshake with auth token
    end
    RT->>A: getSession
    A->>DB: SELECT session and user
    alt Invalid
        RT-->>C: connect_error UNAUTHENTICATED
        C->>C: Sign out locally
    else Valid
        RT->>RT: Join user room
        alt Resident
            RT->>RT: Join barangay room
        else Staff
            RT->>RT: Join office room, office presence count +1
            opt First staff member online in that office
                RT-->>C: presence:office isOnline true (to every socket)
            end
        else Admin
            RT->>RT: Join admin room
        end
        RT-->>C: connected
    end
```

The client never names a room. Conversation rooms are joined later, with `conversation:open` (diagram 6).

---

## Messaging

### 6. Sending a message (resident to office)

The message is **saved first, then delivered**. Socket.IO delivers to anyone looking at the chat. A notification (and a push, if the app is closed) covers everyone else.

```mermaid
sequenceDiagram
    autonumber
    actor J as Jun (resident, mobile)
    participant M as Mobile app
    participant API as REST API
    participant E as Request engine
    participant DB as Postgres
    participant RT as Socket.IO gateway
    participant N as Notification dispatcher
    participant D as Staff desktop

    M->>RT: conversation:open (conversationId)
    RT->>DB: Check Jun is the request's resident
    RT-->>M: ack ok, Jun joins conversation room
    D->>RT: conversation:open (same conversation)
    RT-->>D: ack ok

    J->>M: Types a reply
    M->>RT: typing:start
    RT-->>D: typing (Jun is typing)
    J->>M: Taps Send
    M->>M: Show message as "sending" with a new clientId
    M->>API: POST /api/conversations/:id/messages (clientId, body)
    API->>API: Validate schema, check access, rate limit
    API->>E: sendMessage
    E->>DB: BEGIN
    E->>DB: INSERT messages (UNIQUE sender_id and clientId)
    E->>DB: UPDATE conversations SET last_message_at
    opt Request status is needs_info
        E->>DB: UPDATE requests SET status in_progress, INSERT request_events
    end
    E->>DB: COMMIT
    API-->>M: 201 message
    M->>M: Replace "sending" with the saved message
    E->>RT: Emit after commit
    RT-->>M: message:new (ignored, same id already shown)
    RT-->>D: message:new, typing stopped
    E->>N: Notify members who don't have the chat open
    N->>DB: INSERT notifications for the assignee
    N->>RT: notification:new to assignee's user room
    N->>N: Push to the assignee's devices (diagram 11)
```

**If the network drops after Send:** the app retries with the **same** `clientId`. If the first attempt had already been saved, `UNIQUE (sender_id, client_id)` rejects the duplicate and the API returns `200` with the saved message. The message appears exactly once.

**Staff replies** follow the same path. The saved message carries `sent_as_office_id`, so Jun sees "Municipal Engineering Office", not the staff member's name.

### 7. Sending a photo (ADR-0016)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jun
    participant M as Mobile app
    participant API as REST API
    participant R2 as Cloudflare R2
    participant DB as Postgres

    J->>M: Takes a photo of the canal
    M->>M: Resize and re-encode to JPEG (strips EXIF and GPS)
    M->>API: POST /api/uploads (contentType image/jpeg)
    API->>API: Check type is allowed, rate limit
    API-->>M: key, presigned PUT URL (valid 5 minutes)
    M->>R2: PUT photo bytes to the URL
    R2-->>M: 200
    M->>API: POST /api/conversations/:id/messages (clientId, body, attachmentKeys)
    API->>R2: HEAD object (size and type)
    alt Missing, over 5 MB or wrong type
        API->>R2: DELETE object
        API-->>M: 400 ATTACHMENT_INVALID
    else Valid
        API->>DB: INSERT messages and attachments in one transaction
        API-->>M: 201 message with a presigned GET URL per photo
        Note over API,M: Delivery continues as in diagram 6
    end
```

The photo never passes through the Render backend. An upload whose message is never sent is deleted by the daily cleanup.

### 8. Reconnecting after a dropped connection

Socket.IO doesn't replay missed events. The database is the source of truth, so the client asks REST for what it missed.

```mermaid
sequenceDiagram
    autonumber
    participant M as Mobile app
    participant RT as Socket.IO gateway
    participant API as REST API
    participant DB as Postgres

    Note over M,RT: Signal lost. Socket.IO retries with backoff.
    Note over RT,DB: Meanwhile staff send messages 18343 and 18344. They are saved, but M misses the events.
    M->>RT: Reconnect handshake with session token
    RT-->>M: connected (user and barangay rooms rejoined by the server)
    M->>RT: conversation:open (the chat on screen)
    RT-->>M: ack ok
    M->>API: GET /api/conversations/:id/messages?after=18342
    API->>DB: SELECT WHERE conversation_id AND id > 18342 ORDER BY id
    API-->>M: items 18343 and 18344
    M->>M: Append, skipping any id already shown
    M->>API: GET /api/notifications/unread-count
    API-->>M: count
```

This is also what happens when Render's free instance wakes from sleep (ADR-0015).

### 9. Two staff claim the same request

```mermaid
sequenceDiagram
    autonumber
    actor A as Ana (staff)
    actor B as Ben (staff)
    participant API as REST API
    participant DB as Postgres
    participant RT as Socket.IO gateway

    par Both click Claim at the same moment
        A->>API: POST /api/requests/:id/claim
    and
        B->>API: POST /api/requests/:id/claim
    end
    API->>DB: UPDATE requests SET assignee_id = Ana WHERE id AND assignee_id IS NULL
    DB-->>API: 1 row updated
    API->>DB: INSERT request_events (claimed), conversation_members (Ana)
    API->>DB: UPDATE requests SET status in_progress (was received)
    API-->>A: 200 request
    API->>DB: UPDATE requests SET assignee_id = Ben WHERE id AND assignee_id IS NULL
    DB-->>API: 0 rows updated
    API-->>B: 409 REQUEST_ALREADY_CLAIMED (assigneeName Ana)
    API->>RT: request:updated
    RT-->>A: Moves to Mine
    RT-->>B: Leaves the New queue
```

Postgres row locking makes the two `UPDATE`s run one after the other, so exactly one of them sees `assignee_id IS NULL`. No application lock is needed. In the implementation, the claim, the event and the membership are one transaction.

---

## Notifications and push

### 10. Registering a device for push

```mermaid
sequenceDiagram
    autonumber
    actor U as Resident
    participant M as Mobile app
    participant EX as Expo Push Service
    participant W as Web app
    participant SW as Service worker
    participant BP as Browser push service
    participant API as REST API
    participant DB as Postgres

    Note over U,DB: Mobile (Expo)
    M->>U: Ask permission for notifications
    U-->>M: Allow
    M->>EX: getExpoPushTokenAsync
    EX-->>M: ExponentPushToken[...]
    M->>API: POST /api/push-tokens (platform expo, token)
    API->>DB: INSERT ON CONFLICT (token) DO UPDATE user_id, last_used_at
    API-->>M: 204

    Note over U,DB: Web (Web Push)
    W->>API: GET /api/push/vapid-public-key
    API-->>W: public key
    W->>SW: Register service worker
    W->>U: Ask permission for notifications
    U-->>W: Allow
    SW->>BP: pushManager.subscribe (VAPID public key)
    BP-->>SW: endpoint URL and keys (p256dh, auth)
    W->>API: POST /api/push-tokens (platform webpush, endpoint, keys)
    API->>DB: INSERT ON CONFLICT (token) DO UPDATE
    API-->>W: 204
```

Upserting on the token means a device that changes hands (sign out, sign in as someone else) moves to the new user instead of pushing to both. The desktop app registers no push token: it uses native notifications from Socket.IO events (ADR-0011).

### 11. Push delivery and dead-token cleanup

Every notification is **stored first** (the Notifications tab is the reliable record), then pushed. A failed push never loses the update.

```mermaid
sequenceDiagram
    autonumber
    participant E as Request engine
    participant N as Notification dispatcher
    participant DB as Postgres
    participant RT as Socket.IO gateway
    participant EX as Expo Push Service
    participant BP as Browser push service
    participant Dev as Resident's devices

    E->>N: Status changed to in_progress (after commit)
    N->>DB: INSERT notifications (user, type status_changed, request_id)
    N->>RT: notification:new to user room
    RT-->>Dev: Badge updates on any connected device
    N->>DB: SELECT push_tokens WHERE user_id
    par Mobile tokens
        N->>EX: POST /push/send (up to 100 messages)
        EX-->>N: tickets
        Note over N,EX: About 15 minutes later
        N->>EX: POST /push/getReceipts (ticket ids)
        EX-->>N: receipts
        opt DeviceNotRegistered
            N->>DB: DELETE push_tokens WHERE token
        end
        EX-->>Dev: Push via APNs or FCM
    and Web tokens
        N->>BP: web-push sendNotification (VAPID signed, encrypted)
        alt 404 or 410 Gone
            N->>DB: DELETE push_tokens WHERE token
        else 201
            BP-->>Dev: Push to the service worker
        end
    end
```

The push payload carries only a title, a short line ("Your request MP-2026-000123 is now In progress") and the request ID. **Message bodies are not put in pushes**, because they pass through Apple, Google and browser vendors' servers and show on lock screens.

### 12. Barangay-targeted advisory (broadcast with filtering)

```mermaid
sequenceDiagram
    autonumber
    actor S as MDRRMO staff
    participant D as Desktop app
    participant API as REST API
    participant DB as Postgres
    participant RT as Socket.IO gateway
    participant N as Notification dispatcher
    participant EX as Expo and Web Push

    S->>D: Write flood advisory, choose barangays San Isidro and Poblacion
    D->>API: POST /api/posts (kind advisory, barangayIds)
    API->>API: Check role is staff or admin
    API->>DB: INSERT posts and post_barangays in one transaction
    API-->>D: 201 post
    API->>RT: post:new to barangay rooms San Isidro and Poblacion
    API->>N: Fan out in the background
    loop Batches of 500 residents
        N->>DB: SELECT users WHERE role resident AND barangay_id IN targets
        N->>DB: INSERT notifications for the batch
        N->>DB: SELECT push_tokens for the batch
        N->>EX: Send in chunks of 100
    end
    Note over N,EX: Residents of other barangays get nothing
```

The `201` returns before the fan-out finishes, so staff don't wait for thousands of pushes. A post for **everyone** skips the barangay filter and emits `post:new` to every socket. An "Is this official?" clarification is a post like this one, usually targeted to everyone.

### 13. The accountability clock

```mermaid
sequenceDiagram
    autonumber
    participant CK as Accountability clock (every 5 minutes)
    participant DB as Postgres
    participant N as Notification dispatcher
    participant RT as Socket.IO gateway
    actor AD as Admin

    CK->>DB: UPDATE requests SET deadline_alert_sent_at = now WHERE open AND due_at within 1 working day AND deadline_alert_sent_at IS NULL RETURNING rows
    DB-->>CK: Lola Rosa's request (no action for 6 days)
    CK->>N: Near-deadline alert
    N->>DB: INSERT notifications (admin, deadline_alert)
    N->>RT: notification:new to admin room
    RT-->>AD: Native notification on the desktop
    AD->>AD: Reassigns the request (POST /api/requests/:id/assign)

    CK->>DB: UPDATE requests SET overdue_alert_sent_at = now WHERE open AND due_at before now AND overdue_alert_sent_at IS NULL RETURNING rows
    DB-->>CK: rows now overdue
    CK->>RT: request:updated (isOverdue true) to office and admin rooms
    CK->>N: Overdue alert to admin
```

Setting the timestamp and selecting the rows in **one `UPDATE ... RETURNING`** makes each alert fire exactly once, even if the job overlaps itself or the server restarts mid-run. Overdue itself isn't stored: queues compute it from `due_at` (`docs/database.md`).
