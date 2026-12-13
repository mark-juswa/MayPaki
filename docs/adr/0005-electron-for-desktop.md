---
status: accepted
date: 2026-12-12
---

# Electron for the staff desktop app

Office staff use a desktop app that wraps the Vite web build (ADR-0003). We use **Electron so that everything stays in one language, TypeScript** (ADR-0001). It is mature, has the largest ecosystem, and bundles its own Chromium, so the app renders the same on every office PC. Native notifications, a tray icon and auto-update (`electron-updater`) are well documented.

## Considered Options

- **Tauri v2:** a tiny installer and low RAM use thanks to the system webview, but it needs the Rust toolchain, and rendering can differ between operating systems' webviews.
- **Installed PWA:** zero extra code, but arguably not a separate desktop target as the hackathon requires, and its system integration is weaker.

## Consequences

- Electron is heavy: installers are about 100 MB or more, and it uses 150–300 MB of RAM idle, which matters on older office PCs. We mitigate this with one window and no heavy background work.
- Security: keep `contextIsolation: true` and `nodeIntegration: false`, and expose only a minimal preload API. Office PCs are shared, so session revocation (see the auth decision) matters here.
