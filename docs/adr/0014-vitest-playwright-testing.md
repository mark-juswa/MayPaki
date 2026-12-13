---
status: accepted
date: 2026-12-13
---

# Vitest and Playwright for testing, focused where bugs hurt most

MayPaki's riskiest logic lives in the backend and the database: the staff claim race, authorization (residents see only their own requests, staff only their office's), status transitions and deadline calculation, and real-time events reaching only the right room. **Tests focus where bugs hurt most:**

- **Vitest** for the backend, shared packages and web. Most tests are **backend integration tests against a real PostgreSQL** in Docker. Mocks would hide the claim race and permission bugs we most need to catch. Vitest is fast, handles TypeScript and ESM natively, and fits Vite.
- **Playwright** for 2–3 end-to-end web flows: login, sending a message, and a status update.
- **jest-expo** (Expo's supported setup) for a few mobile component tests.

## Considered Options

- **Jest everywhere:** one runner, but slower, with a fiddly ESM and TypeScript setup in the backend and the Vite app.
- **Backend tests only, manual client testing:** the least work, but it leaves no automated client coverage to point to.

## Consequences

- Two test runners: Vitest, plus Jest on mobile only. Each is the native choice for its platform.
- Integration tests need Docker running locally and in CI to start PostgreSQL.
