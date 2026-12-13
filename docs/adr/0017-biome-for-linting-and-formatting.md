---
status: accepted
date: 2026-12-13
---

# Biome for linting and formatting

The monorepo has four apps and four packages, and every one of them must follow the same style and lint rules. We use **Biome** because it is **one tool and one config for everything**: a single `biome.json` at the repository root lints and formats TypeScript, TSX and JSON in every workspace. There are no plugins to keep in step and no conflicts between a linter and a formatter. It is also fast enough to run on every save and on every push in CI.

## Considered Options

- **ESLint and Prettier:** the most common setup, with the largest rule ecosystem and an official Expo config. Rejected because it is two tools with several configs, plus a plugin so they don't fight over formatting.
- **ESLint alone with stylistic rules:** one tool, but its formatting rules are slower and less complete than a real formatter.

## Consequences

- One root `biome.json`. A workspace overrides it only when it must, for example to ignore generated files (`apps/api/src/db/migrations/`, Expo's generated types).
- Biome has fewer lint rules than ESLint's ecosystem, with less coverage of React hooks and React Native edge cases. The TypeScript compiler (`tsc --noEmit`, run as the `typecheck` task) catches type errors, and Biome's recommended rules cover the common React mistakes. If a missing rule causes real bugs, ESLint can be added for that one rule set.
- Turborepo runs `lint` (`biome check`) in CI. Editors format on save with the Biome extension.
