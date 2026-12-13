---
status: accepted
date: 2026-12-12
---

# TypeScript everywhere, using the React family for all clients

MayPaki must ship web, iOS, Android and desktop clients plus a backend from one monorepo, built by one developer who is still learning. We use TypeScript for every target: React for web, React Native for iOS and Android, a desktop shell around the web app, and a Node.js backend. With one language, API request and response types, real-time event names and payloads, and roles and request statuses are defined once in a shared package. The backend and all four clients import them, so client and server can't drift apart. It is also the largest ecosystem, with the most learning material and the best AI-assistant support.

The specific web framework, desktop shell, mobile toolchain and backend framework are separate decisions, with their own ADRs.

## Considered Options

- **Flutter (Dart) for all clients:** the most UI sharing, since one codebase builds all four targets. Rejected because the backend would be another language with no shared types. Flutter Web is also heavy for text-heavy pages like announcements and office directories.
- **Expo with React Native Web (one React Native codebase for mobile and web):** close to Flutter-level UI sharing while staying in TypeScript. Rejected because React Native Web has edge cases, and residents on web would get an "app-like" UX rather than a native web one. It is still a fallback if keeping separate web and native UIs costs too much.

## Consequences

- Web and native use different UI primitives (DOM and React Native views), so a single shared component library can't cover every target unchanged. The shared UI decision must address this.
