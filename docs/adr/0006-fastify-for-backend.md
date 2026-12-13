---
status: accepted
date: 2026-12-12
---

# Fastify for the backend API

MayPaki has one backend: a long-running Node.js process, because WebSockets for live chat rule out pure serverless. It serves the REST API, the real-time connections and the accountability clock's scheduled check. We use **Fastify** because its **built-in pino logging** directly supplies the structured application logs that the monitoring requirement asks for. Its **built-in schema validation** (with Zod or TypeBox) rejects malformed requests at the edge. Together they cover two requirements with no extra libraries, with little ceremony, good TypeScript support and solid WebSocket and Socket.IO integration.

## Considered Options

- **NestJS:** strong structure (modules, guards, WebSocket gateways), but its dependency injection and decorator concepts are too much ceremony for a solo hackathon project.
- **Express 5:** the most tutorials, but no built-in validation, logging or strong typing, so we would assemble them ourselves.
- **Hono:** modern, with a typed RPC client, but a younger ecosystem with fewer WebSocket examples on Node.

## Consequences

- Logging covers only part of monitoring. Error tracking, health checks and uptime monitoring are still separate decisions.
