# MayPaki

## The problem

In many Philippine municipalities, asking the local government for help still means going in person, waiting in line, and hoping someone follows up. Residents line up for medical, burial or educational assistance, sometimes from before dawn, only to be told they're missing a document and must come back another day. Community concerns such as a clogged canal, a damaged road or uncollected garbage are written in a logbook or dropped in a box, and the resident never hears what happened to them. Meanwhile, fake Facebook pages posing as official sources spread false announcements, such as class suspensions, and residents have no quick way to check what is real.

These aren't isolated cases. Slow action and unclear procedures have been among the most common complaints to the national 8888 hotline since it opened in 2016, and slow local processing is still a top complaint to the Anti-Red Tape Authority. The law already sets a standard: the Ease of Doing Business Act (RA 11032) requires every government office, down to the barangay, to run a public assistance and complaints desk and to act on feedback within 3, 7 or 20 working days. In practice, many of these desks still run on paper. When a deadline is missed, nobody notices: not the resident, and not the municipality.

All of these problems share one root cause: **requests are invisible.** Residents can't see what is happening to their request, and they can't easily reach the person responsible for it. Offices may care, but without a record that everyone can see, there's no way for an office to show it, or for a resident to know it.

## The proposed solution

**MayPaki turns every request into a visible, owned and time-bound conversation between a resident and the office responsible for it.**

A resident files a request from their phone or browser, whether it's for assistance, a community concern, or a simple question to an office. The request goes directly to the office that handles that service, so the resident no longer has to guess which desk to visit. It opens a live conversation with that office's staff: the resident sees when the office is online, gets replies in real time, and can confirm the requirements *before* making the trip to the municipal hall.

Every request also carries a countdown to its legal deadline under RA 11032. A staff member claims the request, so it always has an owner. If no one acts as the deadline approaches, the system alerts the administrator automatically, and once the deadline passes, the request is flagged as overdue until someone handles it. Every status change is recorded, and the resident is notified at each step, so they always know where their request stands. To counter misinformation, residents can also ask the municipality directly whether an announcement is official, and verified advisories are sent only to the barangays they affect.

MayPaki does not promise faster approvals. It makes sure that no request is forgotten: residents can see that they were heard, and offices can prove that they acted.

> **Why "MayPaki"?** "Paki" is how Filipino requests begin ("paki-ayos", "paki-check"). "May paki" means "cares", the opposite of "wala akong paki" ("I don't care"). A local government that cares, and can show it.

**Status:** Part 1 (architecture and planning). No feature code yet. Part 2 is the implementation.

## How it works: one engine, many modules

Every module is a different door into the same flow, not a separate system:

1. A resident submits a **request** through a module (assistance, community concerns, "Is this official?", or "Ask this office").
2. It is routed to the office that owns the chosen **service**.
3. The resident and staff talk in a **live conversation** (messages, photos, typing indicators, office online status).
4. The request has a **status** and a **deadline**. The admin is alerted before it's missed.
5. **Push notifications** report every reply and status change.

| Role | Platform | Does |
|---|---|---|
| Resident | Mobile (iOS, Android) or web | Files requests, chats, reads barangay-targeted advisories |
| Office staff | Desktop | Claims requests from live queues and replies as the office |
| Admin | Desktop or web | Reassigns, handles escalations, verifies rumors, manages accounts |

## Part 1 deliverables

| Brief item | Document |
|---|---|
| 1. Architecture diagram: clients, API, real-time server, database, push and monitoring | [`docs/architecture.md`](docs/architecture.md) |
| 2. Monorepo folder structure, and why | [`docs/monorepo-structure.md`](docs/monorepo-structure.md) |
| 3. Tech stack per layer, with reasons and rejected alternatives | [Tech stack](#tech-stack) below, and [`docs/adr/`](docs/adr/) (17 decision records) |
| 4. Database ERD and schema: tables, fields, types, relations, indexes | [`docs/database.md`](docs/database.md) |
| 5. API endpoints and WebSocket events | [`docs/api.md`](docs/api.md), [`docs/realtime-events.md`](docs/realtime-events.md) |
| 6. Auth flow, message flow and push flow | [`docs/sequence-diagrams.md`](docs/sequence-diagrams.md) (13 sequence diagrams) |
| 7. Monitoring plan | [`docs/monitoring.md`](docs/monitoring.md) |
| Naming, linter and formatter conventions | [`docs/conventions.md`](docs/conventions.md) |
| Domain glossary | [`CONTEXT.md`](CONTEXT.md) |

All diagrams are Mermaid and render directly on GitHub.

## Architecture at a glance

```mermaid
flowchart LR
    WEB["Web app<br/>Vite + React"] & DESK["Desktop app<br/>Electron"] & MOB["Mobile app<br/>Expo"]
    WEB & DESK & MOB -- "REST + Socket.IO" --> API["One Fastify process<br/>REST API, Socket.IO, Better Auth,<br/>request engine, push dispatcher,<br/>accountability clock"]
    API -- SQL --> DB[("Neon PostgreSQL")]
    API -- "presigned URLs" --> R2[("Cloudflare R2<br/>photos")]
    API --> PUSH["Expo Push + Web Push"]
    PUSH -.-> MOB & WEB
    API & WEB & DESK & MOB -. errors .-> SENTRY["Sentry"]
    UPTIME["UptimeRobot"] -- "/health" --> API
```

One backend process holds every server-side responsibility, each in its own folder. The full diagram, with protocols and the job of each component, is in [`docs/architecture.md`](docs/architecture.md).

## Tech stack

| Layer | Choice | Why (in short) | Not chosen | ADR |
|---|---|---|---|---|
| Language | TypeScript, React family | One language for every target, so types are shared end to end | Flutter for all clients, Expo + React Native Web | [0001](docs/adr/0001-typescript-everywhere-react-family.md) |
| Monorepo | pnpm workspaces + Turborepo | Strict dependencies, builds in dependency order with caching, one `turbo.json` | Nx (too much config), npm or Yarn workspaces | [0002](docs/adr/0002-pnpm-workspaces-and-turborepo.md) |
| Web | Vite + React SPA | Fast builds. The same build is wrapped by Electron. No SSR needed behind a login | Next.js, React Router framework mode | [0003](docs/adr/0003-vite-react-spa-for-web.md) |
| Mobile | Expo (iOS + Android) | One codebase for both. EAS builds iOS without a Mac. Built-in push support | Bare React Native CLI, Capacitor | [0004](docs/adr/0004-expo-for-mobile.md) |
| Desktop | Electron wrapping the web build | Stays in TypeScript, renders the same on every office PC, native notifications | Tauri (needs Rust), installed PWA | [0005](docs/adr/0005-electron-for-desktop.md) |
| Backend | Fastify, one long-running Node process | Built-in pino logging and schema validation cover two requirements with no extra libraries | NestJS (ceremony), Express, Hono | [0006](docs/adr/0006-fastify-for-backend.md) |
| Database | PostgreSQL | Relational data, strong constraints, one-statement claim race fix, partial indexes | MySQL, MongoDB, SQLite | [0007](docs/adr/0007-postgresql-database.md) |
| Data access | Drizzle ORM | Typed SQL-like queries and migrations, no heavy runtime | Prisma, Kysely or raw `pg` | [0008](docs/adr/0008-drizzle-orm.md) |
| Auth | Better Auth, inside the backend | Hashing, sessions, revocation and roles without hand-written security code, stored in our own Postgres | Self-built JWTs, Clerk or Auth0 | [0009](docs/adr/0009-better-auth.md) |
| Real-time | Socket.IO | Rooms map onto conversations and office queues. Reconnection and heartbeats built in | Raw WebSockets, Ably or Pusher, SSE | [0010](docs/adr/0010-socket-io-for-real-time.md) |
| Push | Expo Push Service + Web Push | Matches Expo and the Vite app, free, reports dead tokens clearly | Firebase Cloud Messaging directly, OneSignal | [0011](docs/adr/0011-expo-push-and-web-push.md) |
| Components | shadcn/ui (web, desktop) + React Native Reusables (mobile), shared design tokens | Same look on all four targets while each uses its native primitives | Tamagui, gluestack-ui, MUI + Paper | [0012](docs/adr/0012-shared-design-tokens-shadcn-and-rn-reusables.md) |
| Monitoring | pino, Sentry, `/health` + `/ready`, UptimeRobot | One tool per requirement, all free at this scale | Self-hosted Grafana stack, Better Stack | [0013](docs/adr/0013-sentry-uptimerobot-monitoring.md) |
| Testing | Vitest (real Postgres), Playwright, jest-expo | Tests focus where bugs hurt most: claims, permissions, deadlines | Jest everywhere, backend-only tests | [0014](docs/adr/0014-vitest-playwright-testing.md) |
| Hosting | Render (API + web, one origin), Neon, EAS, GitHub Releases | Zero cost. One origin makes cookie auth work without CORS | Railway, a VPS, split hosting | [0015](docs/adr/0015-render-neon-free-tier-deployment.md) |
| File storage | Cloudflare R2 | Most free space (10 GB). Photos go straight to storage, never through the backend | Postgres `bytea`, Supabase Storage | [0016](docs/adr/0016-cloudflare-r2-for-photo-attachments.md) |
| Lint and format | Biome | One tool and one config for every workspace | ESLint + Prettier | [0017](docs/adr/0017-biome-for-linting-and-formatting.md) |

**Component library:** we use existing libraries instead of building our own. They are copy-paste libraries, so the components live in our repo and we own them. Web and mobile can't share component code (DOM vs React Native), so what's shared is the design system: one `packages/ui-tokens` package that both Tailwind configs read (ADR-0012).

## Monorepo layout

```text
apps/
  api/        Fastify backend: REST, Socket.IO, auth, request engine, push, clock, database schema
  web/        Vite + React SPA (residents and admin), also the UI the desktop app loads
  desktop/    Electron shell: window, tray, native notifications, secure token storage
  mobile/     Expo app for iOS and Android
packages/
  contracts/  Zod schemas, API types, Socket.IO event names, error codes (used by the API and all clients)
  api-client/ One typed REST and Socket.IO client for web, desktop and mobile
  ui-tokens/  Colors, spacing, radii, typography
  config/     Shared tsconfig bases
docs/         Every Part 1 deliverable
```

Each folder's reason is in [`docs/monorepo-structure.md`](docs/monorepo-structure.md).

## How the design principles were applied

**KISS**
- **One backend process.** REST, Socket.IO, auth, the scheduled deadline check and the web build all run in one Fastify process on one host. No microservices, no message queue, no Redis.
- **Postgres solves the hard problems.** The race of two staff claiming the same request is one conditional `UPDATE ... WHERE assignee_id IS NULL`. No locks or extra services.
- **One origin.** The backend serves the web app, so cookie auth needs no CORS setup.

**DRY**
- **One definition of every shape.** `packages/contracts` holds the Zod schemas the backend validates with and the clients type their forms with. Change a field once, and TypeScript flags every app that breaks.
- **One API client** (`packages/api-client`) for web, desktop and mobile, including reconnect handling.
- **One UI build for web and desktop.** Electron loads the web build instead of a second UI.
- **One engine for every module.** A module is a category on a service, not a set of tables. Adding a module adds rows, not code paths.

**YAGNI**
- No API versioning, Redis adapter, partitioned tables, log shipping or performance tracing yet. Each is written down with the trigger that would justify adding it.
- Deferred on purpose: scheduled visits, the emergency module, holidays in deadlines, hidden identity for complaints, and document attachments.

**Separation of concerns**
- Backend: `routes/` (HTTP) → `engine/` (business rules) → `db/` (data access). The deadline clock calls the engine directly, without HTTP.
- Real-time and push only **deliver**. Every change is saved to Postgres first, then emitted.
- Clients: screens → `features/` (logic) → `@maypaki/api-client` (network). UI components never call `fetch`.

**Consistency**
- One naming convention ([`docs/conventions.md`](docs/conventions.md)), one Biome config for linting and formatting (ADR-0017), and the domain words from [`CONTEXT.md`](CONTEXT.md) used in every layer.

## Is it buildable in Part 2?

Yes, deliberately so:
- **Every hard part has a known answer** in the docs: the claim race, idempotent message sends, reconnect sync, dead push tokens and deadline alerts.
- **The scope is cut.** Payments, permit processing, AI chatbots, maps, SMS and multi-municipality support are explicitly excluded.
- **Zero hosting cost**, using free tiers only.
- **A suggested build order** that keeps a working demo at each step:
  1. Monorepo scaffold
  2. Auth
  3. Requests and the conversation
  4. Real-time
  5. Push
  6. Posts and the feed
  7. The accountability clock
  8. Monitoring

## Known risks

- **The admin holds both system and content authority.** One compromised admin account controls everything. Mitigations: revocable sessions, and the admin's actions recorded in `request_events`.
- **Free tiers.** Render sleeps when idle, which UptimeRobot's ping prevents, and Neon limits compute time. Check both before the demo.
- **Privacy.** Residents' messages and photos are personal data under the Data Privacy Act (RA 10173). They're kept out of logs, Sentry and push payloads, and photos are in a private bucket.
- **Honesty.** MayPaki improves visibility, routing and accountability. It doesn't claim to speed up approvals, and it shows emergency hotlines rather than replacing them.
