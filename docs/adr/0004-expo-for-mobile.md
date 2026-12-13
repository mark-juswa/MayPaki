---
status: accepted
date: 2026-12-12
---

# Expo for the iOS and Android apps

The developer works on Windows, and iOS apps normally need macOS and Xcode to build. We use **Expo** (React Native with Expo Router, development builds and EAS Build), because **EAS Build compiles the iOS app in the cloud, so no Mac is needed**. Expo also provides ready-made modules for push notifications (`expo-notifications`), secure token storage (`expo-secure-store`) and routing, and it is the default React Native setup the React Native docs recommend.

## Considered Options

- **React Native CLI (bare):** full native control, but iOS builds need a Mac, and push, storage and routing would have to be wired by hand.
- **Capacitor (wrapping the Vite web app):** one UI codebase for every target, but the app runs in a webview, which is less native for mobile-first residents. It would also contradict ADR-0001.

## Consequences

- Push notifications don't work in Expo Go, so testing them needs a **development build**.
- Installing on a real iPhone needs a paid Apple Developer account. The EAS free tier has build queues and monthly limits.
