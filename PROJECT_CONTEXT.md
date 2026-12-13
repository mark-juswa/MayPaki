# Project Context: MayPaki, a Municipal Services App

> **For AI coding assistants:** Read this whole file before writing any code. It describes what this project is, why it exists, what has been decided, and how the developer wants to work with you. When this file and a request conflict, ask the developer.

Last updated: 2026-12-13

---

## 1. How to work with the developer (read first)

This is a hackathon project, and the developer's **main goal is to learn how to build a system**, not to have one built for them.

- **Guide, don't take over.** Explain the reasoning behind technical decisions. Present options and trade-offs. Let the developer decide.
- **Don't generate the whole application** or large parts of it unasked. Work in small, understandable steps.
- **Don't choose the tech stack** or other undecided items (see section 11) on the developer's behalf. Discuss the options first.
- **Challenge weak ideas.** Don't agree with a decision just because the developer made it.
- **Don't assume understanding** just because the developer recognizes a term.
- **Follow KISS, DRY and YAGNI.** No microservices, no enterprise tooling, no speculative features. One well-structured backend is enough.
- **Balance teaching with deadlines.** Don't withhold essential information just to make the developer figure it out alone.

---

## 2. The hackathon

| Phase | Deliverable | Deadline |
|---|---|---|
| Part 1 | Architecture and planning (diagrams, docs, schema, API design). No feature code required | December 15, 2026 |
| Part 2 | Implementation | To be announced |

### Mandatory technical requirements
- **Platforms:** Web, iOS, Android and Desktop, **all from a single monorepo**
- **Separate targets:** backend, database, web frontend, iOS app, Android app, desktop app
- **Real-time:** live messaging, online presence, typing indicators, real-time event handling
- **Push notifications:** mobile push, web push, notification delivery and management
- **Authentication:** registration, login and logout, session management, token refresh (or an equivalent secure mechanism), roles and authorization
- **Monitoring:** application logs, error tracking, health checks, availability monitoring
- **Component library:** a shared UI package or an existing library, with a justification for the choice
- **Minimum database entities:** Users, Sessions, Conversations, Conversation members, Messages, Push tokens

### Part 1 submission must include
A public GitHub repo, a README, a `docs/` folder, a system architecture diagram, the monorepo folder structure, tech stack choices with justifications (each with at least one alternative considered), an ERD, schema docs, API endpoint docs, real-time event docs, authentication sequence diagrams, messaging and notification sequence diagrams, and a monitoring plan.

**Optional bonus:** a working monorepo scaffold where every target builds and runs, even if it only shows "Hello World." Don't prioritize this over the required deliverables.

---

## 3. The project in one sentence

A municipal services app where residents have **two-way, accountable conversations** with their local government: they request assistance, report community concerns, verify announcements and reach the right office, with every request tracked against a legal deadline.

**App name: MayPaki.** The name is a Filipino double meaning. "Paki" is how Filipino requests begin ("paki-ayos," "paki-check"), and "may paki" means "cares," the opposite of the slang "wala akong paki" ("I don't care"). Together it means a local government that cares and listens to residents' requests. Some people may first read it as sarcastic, so pair it with a tagline that makes the caring meaning clear (tagline not decided yet).

---

## 4. The problem (why this exists)

These are long-standing problems in Philippine local government services:

1. **Slow requests, no action, unclear procedures.** These have been among the most common complaints to the national 8888 hotline since it launched in 2016. The Anti-Red Tape Authority still reports slow local permit and license processing as a top complaint.
2. **Complaint desks run on paper.** The Ease of Doing Business law (RA 11032) requires every government office, barangays included, to run a Public Assistance and Complaints Desk, and to address public feedback within **3, 7 or 20 working days**. In practice, many offices still use logbooks and drop boxes.
3. **Long lines and wasted trips.** Residents line up, sometimes overnight, for assistance, often because they were misinformed about requirements. National government is now moving to scheduled return dates to reduce queues.
4. **Fake and scattered announcements.** Fake Facebook pages posing as official LGU or agency pages regularly spread false class suspensions. Official information is split across many separate pages.

**Root cause shared by all four:** residents can't see what's happening with their request, and they can't easily reach the right person to ask.

---

## 5. The vision and what makes it original

- **Inspired by MyNaga** (Naga City's official app), but **better** in a specific way. MyNaga, as publicly described, is mostly one-way information and transactions, with complaints often handled by email. This app is built on **two-way, real-time, accountable conversations**.
- **Facebook is a UI reference only** (feed, pages, inbox), because residents already know those patterns. **This is not a Facebook clone.** There are no friends, no resident posts, no sharing and no groups.
- **What makes it original:** every conversation belongs to an office, has an owner and a deadline, and escalates if it's ignored.

| | MyNaga (as publicly described) | This app |
|---|---|---|
| Scope | City information, news, directory, transactions | Assistance, community concerns, announcements, office services |
| Communication | Mostly one-way; complaints often by email | Two-way, real-time conversations with the responsible office |
| Accountability | Not visible to the resident | Status, deadline and escalation on every request |
| Targeting | City-wide | By barangay |
| Trust | Official app | Official app plus a channel to verify rumors |

**Scope:** a single municipality (not multi-tenant).

---

## 6. Core design principle: one engine, many modules

Every module runs on the **same flow**. A module is a different door into the same engine, not a separate system.

1. A resident submits a request through a module.
2. The request is routed to the responsible office.
3. The resident and staff talk in a live conversation tied to the request.
4. The request has a status and a legal deadline.
5. Push notifications report every reply and status change.
6. Staff resolve the request, and the history stays as a record.

**Breadth through configuration, not duplication.** In the database, a module is a **category on the request**, not a new set of tables. Adding a module adds categories and offices, not new flows. **Don't build a separate subsystem per module.**

---

## 7. Roles

| Role | Who | Main platform |
|---|---|---|
| **Resident** | Any citizen of the municipality | Mobile (Android, iOS) or web |
| **Office staff** | Employees of MSWDO, the engineering office, MDRRMO, the treasurer's office and others | Desktop |
| **Admin** | System administrator. Also handles escalations, reassignment and announcement verification | Desktop or web |

**Decided:** there are no Office head, PIO or Family helper roles. The admin covers those duties.

**Authorization rules:**
- Residents register themselves. Staff accounts are created **only by the admin**.
- Residents see **only their own** requests.
- Staff see **only their own office's** requests.
- Only staff and the admin can publish posts. **Residents can't post publicly.**

**Known risk:** the admin holds both system control and content authority, so one compromised admin account controls everything. This must be acknowledged in the security docs.

---

## 8. Modules

| Module | Problem it addresses | How it works on the engine | Status |
|---|---|---|---|
| **Assistance requests** | Medical, burial and educational aid; misinformed requirements; long lines | Resident checks requirements, asks the MSWDO, files a request, tracks it to resolution | ✅ Included |
| **Community concerns** | Flooding, damaged roads, uncollected garbage, broken streetlights that go unresolved | Resident reports; it's routed to engineering, environment or another office; tracked to resolution | ✅ Included |
| **Announcements and verification** | Fake and scattered official announcements | Verified office posts targeted by barangay, plus "Is this official?" checks | ✅ Included |
| **Office directory and services** | Not knowing which office handles what | Office pages with services, requirements, hotlines, online status and "Ask this office" | ✅ Included |
| **Emergency and disaster support** | Not knowing where to go or how to ask for help around typhoons and floods | Relief and follow-up requests routed to the MDRRMO | ⏸️ **Future work** |

**Disaster advisories are still supported** as announcements targeted by barangay.

**Why emergency support is deferred:** life-threatening emergencies must go to 911 or local rescue hotlines, and networks often fail during disasters. The app is most useful before and after a disaster, which needs more design time.

---

## 9. Features

### 9.1 Core features

**Requests as conversations**
- A resident picks a module, describes the need and sends it to the responsible office. This creates a request with its own chat thread.
- Messages arrive instantly on both sides.
- Typing indicators ("Staff is typing…").
- Office online presence (shows whether a quick reply is likely).
- Missed messages sync after a dropped connection comes back.
- Staff reply **as the office**, not from a personal account. A colleague can take over with the full history.

**Request tracking**
- Each request has a tracking number, a status and a deadline.
- Statuses: **Received → In progress → Needs info → Resolved → Closed**
- "Needs info" means the resident must act next.
- Requests can be **transferred** between offices. The conversation moves with them, and conversation members change.
- Every status change is recorded (who changed it and when) as an audit trail.

**Notifications**
- Residents: push (mobile or web) for replies and status changes.
- Staff: notified of new requests in their office.
- An in-app Notifications tab lists everything, in case a push was missed.
- Multiple devices per user, and cleanup of expired push tokens.

**Staff dashboard (desktop)**
- New, Mine and Overdue queues that update live.
- Staff claim a request so two people don't answer the same one. *(This is a concurrency problem; handle the race condition.)*
- The admin sees every office's requests and can reassign them.

**Office pages and official feed** (the announcements and directory modules; Facebook-inspired patterns)
- Each office has a page with its services, requirements, posts and online status.
- The Home feed shows every post targeted to "Everyone" or to the resident's barangay. There are no follows.
- Only verified staff and admin accounts can post.

**Accounts and security**
- Secure sessions with token refresh, and the ability to revoke them (important on shared office computers).

### 9.2 Signature innovation features (approved)

**1. "Is this official?" checker** (announcements and verification module)
1. A resident sees a suspicious announcement elsewhere, taps "Verify an announcement," and pastes the text or link.
2. It arrives as a special request type in the admin's queue.
3. The admin replies in chat (for example, "This is fake").
4. If many residents ask about the same rumor, the admin publishes one official clarification post, pushed to everyone.

*Implementation note:* reuse requests and chat with a special request type. No new subsystem.

**2. Accountability clock** (all modules, part of the engine)
- Every request shows a countdown to its legal deadline (3, 7 or 20 working days, set per service).
- Near the deadline with no action, the **admin is alerted automatically**.
- Past the deadline, the request is marked **Overdue** and stays visible until handled.
- *Optional:* each office page shows its average response time. This may be politically sensitive, so it's not required.

*Implementation note:* needs a scheduled background check. Deadlines count working days, skipping Saturdays and Sundays (Asia/Manila time). The deadline is calculated once, when the request is created, and stored on it.

**3. "Ask before you go"** (office directory and assistance modules)
- Every service page lists its requirements, with a one-tap "Ask this office" button.
- Residents confirm what to bring before traveling. Office online status shows whether an answer is likely now.

*Implementation note:* reuses the core chat.

### 9.3 Recommended feature (approved)

**Barangay-targeted advisories** (announcements module)
- The resident's profile includes their barangay.
- When posting, staff choose "Everyone" or specific barangays.
- Only affected residents get the push. This is **broadcast push with filtering**, which is different from one-to-one message push.

### 9.4 Deferred (future work)
- **Scheduled visits:** staff assign a time slot for in-person visits, with a reminder push. Deferred because slots, capacity and rescheduling would blow the scope.
- **Emergency and disaster support module** (see section 8).
- **Hidden identity from staff:** a resident could hide their name from staff (the admin still sees it), for complaints about officials. Deferred because the name must be masked in every staff-facing view.
- **Holidays in deadlines:** a `holidays` table so deadlines also skip public holidays. Until then a deadline near a holiday lands a day early.

### 9.5 Explicitly excluded (don't build)
Public comments, resident posts, reactions, friends, sharing, groups, family helper accounts, payments, permit processing (the eBOSS system covers it), document or certificate generation, AI chatbots, SMS fallback, multiple municipalities, maps, tourism info, transparency reports and video calls.

---

## 10. User stories

**Maria checks a rumor.** Maria sees a Facebook post saying classes are suspended tomorrow. She taps "Verify an announcement." Ten minutes later the admin replies that it's fake. Many others asked too, so the admin posts an official clarification and every resident gets a push.

**Lola Rosa needs medical assistance.** With her son helping on her phone, Lola Rosa opens the MSWDO page and taps "Ask this office" under Medical Assistance. A staff member, shown as online, replies with the requirements while they watch "Staff is typing…". She files the request, and the accountability clock shows "Due in 7 days." On day 6 there's still no action, so the admin is alerted and reassigns it. The request is resolved and she gets a push.

**Jun reports a clogged canal.** After heavy rain, Jun reports a clogged drainage canal through Community concerns. It's routed to the engineering office, where a staff member claims it and asks in chat for the exact location. Jun gets a push when the status changes to In progress, and again when it's resolved.

---

## 11. Open decisions (don't assume answers)

- [x] **Tech stack:** done (phase 1). See ADR-0001 to ADR-0015 in `docs/adr/` and the decision log.
- [x] **Follows:** dropped. Barangay targeting only.
- [x] **Office routing:** each request names a service, and the service's office receives it. Assistance goes to MSWDO, roads, drainage and streetlights to engineering, garbage to MENRO, inquiries to each office, verification to an "Office of the Administrator", advisories are MDRRMO posts.
- [ ] **Tagline** for MayPaki.
- [x] **Attachments:** photos only, stored in Cloudflare R2 (ADR-0016).
- [x] **Working days or calendar days:** working days, skipping weekends only. Holidays are future work.
- [x] **Anonymous complaints:** not allowed. Hiding the resident's name from staff is future work.
- [ ] **Desktop justification:** the weakest requirement fit. Candidate arguments: an always-open workstation app, native system notifications, logging walk-in requests (also helps the digital divide). Not finalized.
- [x] **System architecture:** done (phase 2). See `docs/architecture.md`.
- [x] **Monorepo structure:** done (phase 3). See `docs/monorepo-structure.md`.
- [x] **Database schema:** done (phase 4). See `docs/database.md`.
- [x] **API and real-time event design:** done (phase 5). See `docs/api.md` and `docs/realtime-events.md`.
- [x] **Sequence diagrams:** done (phase 6). See `docs/sequence-diagrams.md`.
- [x] **Monitoring plan:** done (phase 7). See `docs/monitoring.md`.
- [x] **README and conventions:** done. See `README.md` and `docs/conventions.md`. Part 1 deliverables are complete; the Hello World scaffold (bonus) is not started.

---

## 12. Data model

**Final schema: `docs/database.md`** (17 tables). The notes below were the starting direction.

**Required entities:** Users, Sessions, Conversations (one per request), Conversation members (resident plus assigned staff; changes on transfer), Messages, Push tokens.

**Likely additional entities:**
- offices
- services (requirements and deadline days; may be merged into offices)
- requests (with module category, status, deadline)
- request status history
- posts
- barangays (plus post targets)

**Scope warning:** this is about seven extra entities, which is the limit. Modules must **not** add new tables. Design concerns to address: message pagination, indexes, growing message volume, and concurrent claims of the same request.

---

## 13. Two kinds of monitoring (keep them separate)

- **System monitoring** (the hackathon requirement): is the API up, is the database reachable, are WebSockets and push failing? Covers logs, error tracking, health checks and uptime.
- **Service monitoring** (a business feature): overdue requests and response times. This belongs to the accountability clock, not to observability.

---

## 14. Decision log

| Decision | Status |
|---|---|
| App name: **MayPaki** | ✅ Approved |
| Municipality level, single municipality | ✅ Approved |
| Vision: a broad municipal services app in the spirit of MyNaga, built on accountable conversations; Facebook as a UI reference only | ✅ Approved |
| Principle: one engine (request → conversation → status → push), many modules | ✅ Approved |
| Modules: assistance, community concerns, announcements and verification, office directory | ✅ Approved |
| Roles: resident, office staff, admin | ✅ Approved |
| Signature features: "Is this official?", accountability clock, "Ask before you go" | ✅ Approved |
| Barangay-targeted advisories | ✅ Approved |
| Emergency and disaster support module | ⏸️ Future work (advisories covered by announcements) |
| Scheduled visits | ⏸️ Future work |
| Family helper accounts, Office head role, PIO role | ❌ Removed |
| General "barangay management system," announcements-only app, Facebook clone | ❌ Rejected |
| About seven extra entities; trimming may be needed | ⚠️ Risk |
| The admin holds both system and content authority | ⚠️ Risk |
| Don't claim the app speeds up approvals; it improves visibility, routing and accountability | ⚠️ Honesty constraint |
| Emergency hotlines must be shown, never replaced | ⚠️ Safety constraint |
| Language: TypeScript everywhere, using the React family (ADR-0001) | ✅ Approved |
| Monorepo: pnpm workspaces and Turborepo (ADR-0002) | ✅ Approved |
| Web: Vite and React single-page app (ADR-0003) | ✅ Approved |
| Mobile: Expo, with EAS cloud builds for iOS (ADR-0004) | ✅ Approved |
| Desktop: Electron wrapping the web build (ADR-0005) | ✅ Approved |
| Backend: Fastify, as one long-running Node.js process (ADR-0006) | ✅ Approved |
| Database: PostgreSQL (ADR-0007) | ✅ Approved |
| Database access: Drizzle ORM (ADR-0008) | ✅ Approved |
| Authentication: Better Auth inside the backend, using our own Postgres (ADR-0009) | ✅ Approved |
| Real-time: Socket.IO, with rooms per conversation and office queue (ADR-0010) | ✅ Approved |
| Push: Expo Push Service for mobile, Web Push for browsers; Electron uses native notifications over Socket.IO (ADR-0011) | ✅ Approved |
| Shared UI: shadcn/ui (web and desktop) plus React Native Reusables (mobile), with shared design tokens (ADR-0012) | ✅ Approved |
| Monitoring: pino logs, Sentry errors, `/health` and `/ready` endpoints, UptimeRobot (ADR-0013) | ✅ Approved |
| Testing: Vitest (backend integration tests on real Postgres, shared packages, web), Playwright end-to-end tests, jest-expo on mobile (ADR-0014) | ✅ Approved |
| Deployment (free tier, not production): Render web service serving the API and web build from one origin, Neon Postgres, UptimeRobot as keep-alive, EAS for mobile, GitHub Releases for desktop (ADR-0015) | ✅ Approved |
| Architecture: one Fastify process with logical components (auth, REST API, request engine, real-time gateway, notification dispatcher, accountability clock, health); see `docs/architecture.md` | ✅ Approved |
| Writes go through REST; Socket.IO carries server events and typing only; write to Postgres first, then emit | ✅ Approved |
| Claims use one conditional `UPDATE ... WHERE assignee_id IS NULL`; zero rows changed returns a conflict | ✅ Approved |
| Monorepo: `apps/` (api, web, desktop, mobile) and `packages/` (contracts, api-client, ui-tokens, config); the database code lives in `apps/api`; see `docs/monorepo-structure.md` | ✅ Approved |
| Backend splits `routes/` (HTTP) from `engine/` (business rules), so the clock and tests call the rules without HTTP | ✅ Approved |
| Attachments: **photos only** (no documents) on requests and messages, because photos show the problem better than text. Documents such as medical records stay out to avoid storing sensitive data | ✅ Approved |
| Photo storage: Cloudflare R2, private bucket, presigned URLs, because it has the most free space and keeps photo traffic off Render (ADR-0016) | ✅ Approved |
| Follows: **dropped**. The Home feed shows posts targeted to everyone or the resident's barangay, because barangay targeting already filters what matters | ✅ Approved |
| Deadlines: **working days, skipping weekends only**; holidays are future work, because it stays faithful to RA 11032 without a holidays table | ✅ Approved |
| Anonymous complaints: **not allowed**; every request belongs to a logged-in resident, because it keeps every request tied to an owner | ✅ Approved |
| Routing: a request names a **service**, and the service's office receives it. The admin's verification queue is a seeded "Office of the Administrator", because every request then gets an office automatically | ✅ Approved |
| Schema: 17 tables (6 required, 2 more from Better Auth, 9 domain). Status history is generalized to `request_events` (status changes, claims, assignments, transfers); Overdue is derived from `due_at`, not stored; see `docs/database.md` | ✅ Approved |
| Message pagination: keyset on `messages.id` (bigint), never `OFFSET`; retries deduplicated by `UNIQUE (sender_id, client_id)` | ✅ Approved |
| API: REST under `/api`, one error shape with stable `code`s, cursor pagination, `clientId` idempotency, `404` instead of `403` for records the caller may not see, additive-only changes instead of versioning; see `docs/api.md` | ✅ Approved |
| Status transitions: claim moves Received to In progress; a resident reply moves Needs info back to In progress; the resident confirms Resolved to Closed or reopens it | ✅ Approved |
| Real-time: server-chosen rooms (`user`, `barangay`, `office`, `admin`); conversation rooms only while open; no event replay, clients refetch over REST after reconnect; see `docs/realtime-events.md` | ✅ Approved |
| Sequence diagrams: 13 flows covering auth (web cookie, Expo and Electron bearer tokens, sliding sessions, revocation, socket auth), messaging (send, photo, reconnect, claim race) and notifications (push registration, delivery and dead tokens, barangay broadcast, clock); see `docs/sequence-diagrams.md` | ✅ Approved |
| Push payloads carry no message bodies, only a short status line and the request ID, because they pass through Apple, Google and browser vendors and show on lock screens | ✅ Approved |
| Monitoring plan: named log events with a shared request ID across logs, error responses and Sentry; expected errors (4xx) stay out of Sentry; Render's health check uses `/health`; UptimeRobot pings `/health` every 5 minutes and `/ready` every 60 minutes so Neon can still suspend; see `docs/monitoring.md` | ✅ Approved |
| Lint and format: **Biome**, one root `biome.json`, because it is one tool and one config for everything (ADR-0017) | ✅ Approved |
| Naming conventions: `docs/conventions.md` (kebab-case files, snake_case database, camelCase JSON, `noun:action` socket events, `@maypaki/*` packages) | ✅ Approved |
