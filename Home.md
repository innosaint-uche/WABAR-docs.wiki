# WABAR Documentation Wiki

Welcome to the **WABAR** (WhatsApp Business by Radoss) public documentation wiki.

WABAR is a multi-tenant **Business Messaging Partner Platform** that lets organizations run WhatsApp Business API operations safely at scale. It enforces Meta's quality, policy, and scaling rules, integrates AI-powered bots, and provides a self-service and managed-service control plane.

This wiki is the long-form, browsable reference. For shorter top-level summaries, see the [README](https://github.com/innosaint-uche/WABAR-docs#readme) and the in-repo `.md` files.

## How to read this wiki

The wiki is organized into nine top-level sections:

1. **[System Architecture](System-Architecture)** — high-level component diagram, tenancy model, and major flows.
2. **[Backend](Backend)** — Firebase Cloud Functions, webhook handling, Botpress bridge.
3. **[Frontend](Frontend)** — React 19 + Vite dashboards for Admin, Client, and Agent.
4. **[Data Layer](Data-Layer)** — Firestore schema, security rules, indexes.
5. **[Infrastructure](Infrastructure)** — hosting (Coolify VPS, Firebase), Botpress Docker, secrets.
6. **[Agent Model](Agent-Model)** — multi-agent operating model (Planner, Builder, UX, QA, Copilot) and approval gates.
7. **[Developer Tooling](Developer-Tooling)** — local dev, emulators, Rowy admin, scripts.
8. **[Testing](Testing)** — pre-release QA checklist, emulator-based tests, smoke tests.
9. **[Glossary](Glossary)** — domain terminology used across the docs.

## Deeper dives

These pages drill into specific subsystems and are linked from the sections above:

- [Onboarding (Embedded Signup)](Onboarding-Embedded-Signup)
- [Webhook Strategy](Webhook-Strategy)
- [Tenant Policy](Tenant-Policy)
- [Token Maintenance](Token-Maintenance)
- [Knowledge Base](Knowledge-Base)
- [KB ↔ Blog Integration](KB-Blog-Integration)
- [Rowy CMS](Rowy-CMS)
- [Botpress Bridge](Botpress-Bridge)
- [Templates & Broadcasts](Templates-and-Broadcasts)
- [Roles & Permissions](Roles-and-Permissions)
- [Security & Secrets](Security-and-Secrets)
- [Compliance & Meta Review](Compliance-and-Meta-Review)
- [Deployment](Deployment)
- [Local Development](Local-Development)
- [Release Process](Release-Process)

## Status

WABAR is in **MVP development**. Architecture is locked at Phase 0; deployment hardening is in progress (see [Release Process](Release-Process)).
