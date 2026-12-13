---
status: accepted
date: 2026-12-12
---

# Vite and React single-page app for the web client

Most of MayPaki sits behind a login (request chats, request tracking and staff dashboards), where SEO doesn't matter. We build the web client as a **Vite + React single-page app**. It compiles to static files, so the one backend API stays the only server in the architecture. The desktop app can also load the same static build directly, which keeps the desktop wrapper trivial. The trade-off is weaker SEO and a slower first load on public announcement pages. That is acceptable, because residents open a municipal app directly rather than finding it through search.

## Considered Options

- **Next.js:** server-side rendering and good SEO, but its server becomes a second backend to deploy, which blurs the line with our API. The desktop app would need static export (`output: 'export'`), which drops those server features anyway.
- **React Router v7 in framework mode (formerly Remix):** simpler server-side rendering than Next.js, but it has the same second-server problem and a smaller ecosystem.
