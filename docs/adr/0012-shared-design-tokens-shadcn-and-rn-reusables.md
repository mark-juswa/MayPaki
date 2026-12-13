---
status: accepted
date: 2026-12-13
---

# Shared design tokens, with shadcn/ui on web and React Native Reusables on mobile

Web and desktop render DOM elements, while mobile renders React Native views, so one component can't run on both without a cross-platform layer (ADR-0001). We use **shadcn/ui** for web and desktop (one build, ADR-0003 and ADR-0005) and **React Native Reusables** for mobile. Both are Tailwind-styled (NativeWind on mobile), copy-paste libraries with matching component names and look. A **shared `packages/ui-tokens` package** (colors, spacing, radii, typography) is the single source both sides read, so **shared tokens keep the design consistent** across all four targets while each platform uses its native primitives.

What we share is the design system and its tokens, not component code. Each component (Button, Card and so on) exists once for DOM and once for React Native.

## Considered Options

- **Tamagui:** one component set for web and React Native, but complex configuration, an optional compiler and hard-to-debug styling make it a big learning cost on a deadline.
- **gluestack-ui (universal components through React Native Web):** one component set everywhere, but the web app would render through React Native Web. That is the "app-like web" trade-off already rejected in ADR-0001.
- **MUI on web and React Native Paper on mobile:** mature, but two unrelated design languages with nothing shared.

## Consequences

- Export tokens as plain TypeScript values (plus CSS variables for web), not as a Tailwind-version-specific config. NativeWind and web Tailwind may run different major versions, and each side's Tailwind config imports the same values.
- Copy-paste components live in our repo (`apps/web` and `apps/mobile` or their UI packages), so we own and maintain them.
