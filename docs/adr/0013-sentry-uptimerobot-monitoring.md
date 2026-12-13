---
status: accepted
date: 2026-12-13
---

# Sentry, UptimeRobot, pino logs and health endpoints for system monitoring

The system monitoring requirement has four parts: application logs, error tracking, health checks and availability monitoring. We picked **one tool per requirement**, so each part has exactly one clear owner:

| Requirement | Tool |
|---|---|
| Application logs | **pino** (built into Fastify, ADR-0006) writes JSON to stdout, and the hosting platform collects it |
| Error tracking | **Sentry** on all five targets: `@sentry/node`, `@sentry/react`, `@sentry/react-native` (Expo config plugin) and `@sentry/electron` |
| Health checks | `GET /health` (the process is alive) and `GET /ready` (the database is reachable), served by the backend |
| Availability monitoring | **UptimeRobot** pings `/health` every 5 minutes and alerts when it fails |

All of them are free at hackathon scale and need almost no infrastructure. Business ("service") monitoring, such as overdue requests and response times, is part of the accountability clock, not this decision.

## Considered Options

- **Self-hosted Grafana, Loki, Prometheus and GlitchTip:** full control, but four more services to run. That is enterprise tooling for a solo project.
- **One all-in-one vendor (for example Better Stack):** one dashboard and searchable logs, but weaker error tracking for mobile and desktop than Sentry, and a smaller free tier.

## Consequences

- Three dashboards (Sentry, UptimeRobot and host logs) instead of one.
- **Privacy:** residents' messages and personal details must not leak into Sentry events or logs (Philippine Data Privacy Act, RA 10173). Scrub message bodies and personal fields with Sentry's `beforeSend` and pino's `redact`.
- Host log retention is short. If longer retention is needed later, ship the pino output to a log service. Not needed now.
