---
status: accepted
date: 2026-12-12
---

# pnpm workspaces and Turborepo for the monorepo

The monorepo holds about six targets (backend, web, iOS, Android, desktop) and shared packages. Each needs to import the others and build in dependency order. We use **pnpm workspaces** to link local packages, because pnpm is fast, uses little disk space and is strict about undeclared ("phantom") dependencies. On top of that, **Turborepo** runs `build`, `dev`, `lint` and `test` across packages in dependency order, with caching. It costs one `turbo.json` file. It is also the most common setup in Expo and React monorepo templates.

## Considered Options

- **pnpm workspaces only:** fewer tools, but no caching and no automatic build order, so we would hand-write ordering scripts.
- **Nx:** generators, dependency graph and affected builds. Rejected as too much configuration and too many concepts for a solo hackathon project (KISS).
- **npm or Yarn workspaces:** npm is slower and allows phantom dependencies. Yarn Berry's Plug'n'Play mode breaks React Native unless it's turned off.

## Consequences

- Expo and React Native have historically struggled with pnpm's symlinked `node_modules`. If the mobile build can't resolve modules, set `node-linker=hoisted` in `.npmrc`. Verify this during the scaffold.
