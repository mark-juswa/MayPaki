# Monitoring plan

This plan covers **system monitoring**: is the API up, is the database reachable, are WebSockets and push working, and what went wrong when something broke. The tools were chosen in ADR-0013, with one tool per requirement:

| Requirement | Tool | Where it runs |
|---|---|---|
| Application logs | **pino** (built into Fastify) | Backend, writes JSON to stdout. Render collects it. |
| Error tracking | **Sentry** | All five targets: backend, web, desktop, iOS, Android |
| Health checks | **`/health` and `/ready`** | Backend |
| Availability monitoring | **UptimeRobot** | External, pings the backend every 5 minutes |

**Service monitoring** (overdue requests, response times per office) is a product feature of the accountability clock, shown to the admin in the app. It is not covered here (PROJECT_CONTEXT section 13).

```mermaid
flowchart LR
    subgraph Targets
        API["Fastify backend"]
        WEB["Web app"]
        DESK["Desktop app"]
        MOB["Mobile app"]
    end

    API -- "JSON logs to stdout" --> RLOGS["Render log stream"]
    API -- "exceptions, warnings" --> SENTRY["Sentry"]
    WEB -- "exceptions" --> SENTRY
    DESK -- "exceptions, native crashes" --> SENTRY
    MOB -- "exceptions, native crashes" --> SENTRY
    UPTIME["UptimeRobot"] -- "GET /health every 5 min" --> API
    UPTIME -- "GET /ready every 60 min" --> API
    API -- "SELECT 1" --> DB[("Neon Postgres")]

    SENTRY -- "email alert" --> DEV(["Developer"])
    UPTIME -- "email alert" --> DEV
    UPTIME -- "public status page" --> USERS(["Anyone"])
    RLOGS -- "search during an incident" --> DEV
```

## 1. Application logs (pino)

### Format

Every line is one JSON object, so it can be searched by field. Fastify adds a request ID to every log line of a request, and the same ID is returned in error responses (`docs/api.md`, Errors) and attached to Sentry events. One ID links a user's screenshot, the log lines and the Sentry issue.

```json
{"level":30,"time":"2026-12-15T02:31:12.004Z","reqId":"req-7f3a9c","userId":"u_91x","role":"resident","method":"POST","route":"/api/conversations/:id/messages","statusCode":201,"responseTime":38,"msg":"request completed"}
```

### Levels

| Level | Used for | Example |
|---|---|---|
| `error` | Something failed and a user was affected. Also sent to Sentry. | Unhandled exception, database query failed |
| `warn` | Something unusual that the system recovered from | Push batch had failures, `/ready` failed, rate limit hit |
| `info` | Normal events worth counting | Request completed, socket connected, clock run finished |
| `debug` | Development detail. Off in production. | Room joins, SQL timings |

Production runs at `info`, set by `LOG_LEVEL`.

### Events logged

Besides every HTTP request (method, route, status, duration), the backend logs these named events, so each can be found by its `event` field:

| Area | `event` | Fields |
|---|---|---|
| Auth | `auth.sign_in_failed` | `reason` (never the email or password) |
| Auth | `auth.session_revoked` | `userId`, `count`, `by` (self or admin) |
| Requests | `request.claim_conflict` | `requestId` |
| Requests | `request.transferred` | `requestId`, `fromOfficeId`, `toOfficeId` |
| Real-time | `socket.connected` and `socket.disconnected` | `userId`, `role`, `reason` on disconnect |
| Real-time | `socket.auth_failed` | `reason` |
| Push | `push.batch_sent` | `platform`, `sent`, `failed`, `tokensRemoved` |
| Push | `push.receipt_error` | `platform`, `error` (anything other than a dead token) |
| Clock | `clock.run` | `nearDeadline`, `overdue`, `durationMs` |
| Uploads | `upload.rejected` | `reason` (size or type) |
| Startup | `server.started` | `version` (git commit), `nodeVersion` |

These answer "are WebSockets failing?" (many `socket.auth_failed` lines or disconnects) and "is push failing?" (`push.batch_sent` with high `failed` counts) without a metrics system.

### Privacy (Data Privacy Act, RA 10173)

pino's `redact` option removes these before anything is written:

```ts
redact: {
  paths: [
    'req.headers.authorization',
    'req.headers.cookie',
    'res.headers["set-cookie"]',
    '*.password',
    '*.token',
    '*.body',       // message bodies and post text
    '*.email',
    '*.name',
  ],
  censor: '[redacted]',
}
```

Request bodies are never logged. Users are identified only by ID and role, never by name or email. If a value isn't on the "Events logged" list, it isn't logged.

### Retention

Render keeps logs for a short period on the free plan. That's enough to investigate a live incident, not for history. If longer retention is needed later, forward stdout to a log service with Render's log streams. Not needed now (ADR-0013).

## 2. Error tracking (Sentry)

### Setup per target

| Target | SDK | Captures |
|---|---|---|
| Backend | `@sentry/node` | Unhandled exceptions, 5xx responses, failed clock runs, unexpected push errors |
| Web | `@sentry/react` | Render errors (React error boundary), unhandled promise rejections |
| Desktop | `@sentry/electron` | Main-process crashes, renderer errors (the web code), native crashes |
| Mobile | `@sentry/react-native` (Expo config plugin) | JavaScript errors and native iOS and Android crashes |

Every event is tagged with:
- `environment`: `development` or `production`, so local errors never mix with real ones.
- `release`: the git commit SHA (backend, web, desktop) or the app version and build number (mobile), so an error points to the exact code that caused it.
- `user`: the user ID and role only.
- `requestId`: on backend events, to find the matching log lines.

**Source maps** are uploaded at build time (the Sentry Vite plugin for web and desktop, the Expo plugin through EAS for mobile), so stack traces show the original TypeScript, not minified code. The maps are uploaded to Sentry, not served to browsers.

### What is not sent

`beforeSend` runs on every target and removes request bodies, cookies, `Authorization` headers, message text, emails and names before an event leaves the device or server. Breadcrumbs that record HTTP calls keep the URL and status only.

Expected errors are **not** sent to Sentry, because they aren't bugs: validation failures (`400`), `401`, `403`, `404`, `409` claim conflicts and `429`. They are logged at `info` or `warn`.

### Quota

The free plan has a monthly error quota. To stay within it:
- Errors are sampled at 100%. They are rare and each one matters.
- Performance tracing is off at launch. It can be turned on later at a low sample rate (for example 10%) if a slowness problem needs investigating.
- Noisy known errors, such as browser extension errors, are filtered with `ignoreErrors`.

### Alerts

| Rule | Action |
|---|---|
| A new issue appears (first time this error is seen) | Email the developer |
| An issue happens more than 50 times in 1 hour | Email the developer |
| A resolved issue comes back in a new release (regression) | Email the developer |

## 3. Health checks

| Endpoint | Answers | Checks | Response |
|---|---|---|---|
| `GET /health` | "Is the process alive?" | Nothing outside the process | `200 {"status":"ok","version":"<commit>","uptimeSeconds":1234}` |
| `GET /ready` | "Can it serve real requests?" | `SELECT 1` on Postgres, with a 3-second timeout | `200 {"status":"ready"}`, or `503 {"status":"unavailable","checks":{"database":"fail"}}` |

**Why two endpoints?** If `/health` also checked the database, a Neon outage would make the app look dead and Render would restart a process that is working fine. Keeping them separate tells apart "the server is down" from "the database is down", which need different fixes.

- **Render's health check path** is set to `/health`. Render uses it during deploys and restarts the instance if it stops answering.
- Both endpoints are public, return no personal data and are excluded from request logging, so the uptime pings don't flood the logs.

## 4. Availability monitoring (UptimeRobot)

| Monitor | Interval | Alert when | Also serves as |
|---|---|---|---|
| `GET https://<app>.onrender.com/health` | 5 minutes | Not `200` twice in a row | **Keep-alive.** Render's free instance sleeps after about 15 idle minutes, and the ping prevents it (ADR-0015). |
| `GET https://<app>.onrender.com/ready` | 60 minutes | Not `200` | Database reachability |

**Why `/ready` only every 60 minutes?** Each `/ready` call runs a query, which wakes Neon's compute. Neon's free plan limits compute time, and Neon suspends after a few idle minutes. Pinging the database every 5 minutes would keep it awake around the clock and use up the allowance. Once an hour is enough to catch a database outage during a hackathon. Check Neon's current free-plan limits before Part 2.

**Alerts** go to the developer by email. UptimeRobot also hosts a free **public status page** showing both monitors. Its link can go in the README.

## 5. Real-time and push

These are the parts most likely to fail quietly, because a dropped socket or a failed push doesn't produce an error that a user sees.

| Signal | How it's watched |
|---|---|
| Socket connections failing | `socket.auth_failed` and `socket.disconnected` log lines. A burst of `transport error` disconnects after a deploy is normal, because clients reconnect. A steady stream isn't. |
| Clients not catching up after reconnecting | Client-side errors on the `?after=` fetch are captured by Sentry. |
| Push delivery failing | `push.batch_sent` with high `failed` counts. `push.receipt_error` for Expo receipt errors other than `DeviceNotRegistered` (for example invalid credentials), also sent to Sentry as a warning. |
| Push credentials expired | Expo returns `InvalidCredentials`, or Web Push returns `401` or `403` for every token. Sent to Sentry as an error, because no push will work until the FCM or APNs credentials or VAPID keys are fixed. |
| Dead tokens piling up | `tokensRemoved` in `push.batch_sent`. Dead tokens are deleted when they fail, so the table cleans itself. |

## 6. Incident checklist

| Symptom | First check | Likely fix |
|---|---|---|
| UptimeRobot: `/health` down | Render dashboard: deploy failed, instance crashed, or free hours used up | Roll back the deploy, or read the last `error` log lines before the crash |
| UptimeRobot: `/ready` down, `/health` up | Neon dashboard: is the project suspended or over its limits? | Wait for Neon, or check `DATABASE_URL` |
| Sentry: error spike after a release | The issue's `release` tag and stack trace | Roll back, or fix and redeploy |
| Users say messages arrive late | `socket.disconnected` rate, and whether the instance slept (a cold start in the logs) | Confirm the keep-alive monitor is running |
| Users say they get no pushes | `push.batch_sent` failures and Sentry `push.*` events | Renew push credentials, check the VAPID keys match |

## 7. Configuration

All set as environment variables, never committed:

| Variable | Used by |
|---|---|
| `LOG_LEVEL` | Backend (`info` in production) |
| `SENTRY_DSN` | Backend. Each client has its own DSN set at build time: `VITE_SENTRY_DSN` (web and desktop), `EXPO_PUBLIC_SENTRY_DSN` (mobile). A DSN only allows sending events, so it is safe inside client builds. |
| `SENTRY_AUTH_TOKEN` | CI and EAS builds only, for uploading source maps. Secret. |
| `SENTRY_ENVIRONMENT`, `SENTRY_RELEASE` | Set by the build or deploy (`release` = git commit SHA) |

UptimeRobot needs no code: its two monitors are configured in its dashboard.
