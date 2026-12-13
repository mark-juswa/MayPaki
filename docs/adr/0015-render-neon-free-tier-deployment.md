---
status: accepted
date: 2026-12-13
---

# Free-tier deployment: Render web service, Neon Postgres and a same-origin web app

MayPaki is a hackathon project, **not planned for production, with no hosting budget**. The backend must be a long-running Node process (WebSockets and the scheduled deadline check), so serverless platforms are out. We deploy at zero cost:

- **Backend:** a free **Render** web service running the Fastify backend. **Fastify also serves the Vite web build** (`@fastify/static`), so the web app and API share one origin. Better Auth's cookies then work without cross-site cookie or CORS problems (ADR-0009).
- **Database:** free **Neon** PostgreSQL. Render's free Postgres expires after a time limit, which could delete the data before the Part 2 demo. Neon's free tier doesn't expire.
- **Keep-alive:** Render's free service sleeps after about 15 minutes idle. **UptimeRobot's 5-minute ping to `/health`** (ADR-0013) keeps it awake, so availability monitoring and keep-alive are one tool with no extra cron job.
- **Mobile:** EAS Build and Submit, to TestFlight and Google Play internal testing (ADR-0004).
- **Desktop:** `electron-builder` installers published on GitHub Releases, with updates through `electron-updater` (ADR-0005).

## Considered Options

- **Railway (backend, Postgres and web on one platform):** one deploy and the same origin, but about $5 a month after the trial, which is over budget.
- **A VPS (Hetzner or DigitalOcean) with Docker Compose:** cheap with full control, but OS, TLS, backups and security updates become our job.
- **Split hosting (Vercel for web, Neon, plus Railway or Fly for the backend):** generous free tiers, but three vendors. The web app and API would also be on different sites, which breaks cookie auth without a custom domain.

## Consequences

- If the keep-alive ping fails, the first request after sleeping has a cold start of about 30–60 seconds, and open WebSockets drop. Clients reconnect and fetch missed messages over REST (ADR-0010).
- Neon scales to zero when idle, so the first query after idling is slower.
- Render's free monthly instance hours cover only **one** always-on service. MayPaki has exactly one.
- Free-tier terms change: check Render's and Neon's current limits before the Part 2 deploy.
- Moving to production later means paid instances. The architecture stays the same.
