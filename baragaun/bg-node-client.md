---
name: BG Node Client
id: 019d2e1bdf0f7cb3a0d6a67d70aa878a
description: "@baragaun/bg-node-client - Node.js/Web SDK for Baragaun backend services"
tags:
  - sdk
  - nodejs
  - typescript
  - npm-package
  - baragaun
aliases: ["baragaun:bg-node-client"]
---

# BG Node Client

**Package:** `@baragaun/bg-node-client`
**Version:** 0.0.73
**License:** MIT
**Repository:** https://github.com/baragaun/bg-node-client

## Overview
Node.js/Web SDK for Baragaun backend services. Provides a unified `BgNodeClient` class that handles authentication, messaging, marketplace/wallet operations, and offline-first data sync.

## Architecture
- **Core class:** `BgNodeClient` — main entry point with an operations-based pattern
- **Transport layers:** NATS (real-time events), RxDB (offline-first DB), GraphQL (API queries)
- **Build:** TypeScript, outputs to `lib/`, uses Vitest for testing and ESLint for linting
- **Module:** ESM (`"type": "module"`), requires Node >= 20

## Capabilities
- Authentication & session management
- Messaging (real-time via NATS)
- Marketplace & wallet operations
- Offline-first database sync (RxDB)
- Real-time event streaming

