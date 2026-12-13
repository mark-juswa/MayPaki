---
status: accepted
date: 2026-12-13
---

# Expo Push Service for mobile and standard Web Push for browsers

Push notifications only matter when an app is closed or in the background. While an app is open, Socket.IO (ADR-0010) already delivers every event. We use the **Expo Push Service** for iOS and Android and **standard Web Push** (the `web-push` library with VAPID keys, plus a service worker in the Vite app) for browsers, because both **match the stack already chosen**: Expo (ADR-0004) and a Vite web app (ADR-0003). Both are free, and both report dead tokens clearly: Expo receipts return `DeviceNotRegistered`, and Web Push returns `410 Gone`. Those signals drive the required token cleanup.

The staff Electron app (ADR-0005) does not use a push service. It is meant to stay open, so it shows native OS notifications for Socket.IO events.

## Considered Options

- **Firebase Cloud Messaging directly (Android, iOS through APNs, and web):** one provider for every platform, but it needs a Firebase project, a service account and an APNs key upload. It would also replace Expo's simpler push module with raw device tokens.
- **OneSignal:** a hosted service for every platform, with segmentation, but it holds residents' data outside our system, brings lock-in, and moves barangay targeting out of our own database.

## Consequences

- The backend has two sending paths, and `push_tokens` needs a `platform` column (`expo` or `webpush`). A user can have many tokens, one per device.
- Barangay broadcasts are a query on our own data (residents in the target barangays, then their tokens), sent in batches of up to 100 per Expo request.
- Pushes are best-effort. The in-app Notifications tab is the reliable record, so a missed push is never a lost update.
- Web Push on iOS Safari only works when the site is added to the Home Screen (iOS 16.4 and later). iPhone residents should use the Expo app.
- Android push through Expo needs FCM credentials uploaded to EAS. iOS needs an APNs key, which EAS can manage.
