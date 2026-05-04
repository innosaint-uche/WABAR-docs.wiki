# System Architecture

WABAR is a multi-tenant Business Messaging Partner Platform that bridges the **Meta WhatsApp Cloud API** with multiple business tenants, enforces Meta's quality and policy rules, and provides both self-service and managed-service control planes.

The Phase-0 architecture is locked and documented in [`ARCHITECTURE_SPECS.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/ARCHITECTURE_SPECS.md).

## Component Map

```
┌────────────────────────┐        ┌────────────────────────┐
│   React 19 Frontend    │        │  Meta Graph API        │
│   (Admin / Client /    │        │  (WhatsApp Cloud API)  │
│    Agent dashboards)   │        └─────────┬──────────────┘
│   Vite · Tailwind      │                  │
└─────────┬──────────────┘                  │ webhooks /
          │ Firebase Auth                    │ outbound calls
          ▼                                  ▼
┌────────────────────────────────────────────────────────────┐
│              Firebase Cloud Functions (Node 20)            │
│  webhook · sendTemplateMessage · sendBroadcast ·           │
│  sendInteractiveMessage · completeOnboarding ·             │
│  maintainTokens · dataDeletion · getWabaAnalytics          │
└─────────┬──────────────────────────┬───────────────────────┘
          │                          │
          ▼                          ▼
┌─────────────────────┐    ┌──────────────────────────┐
│   Firestore         │    │  Self-hosted Botpress    │
│ orgs · users ·      │    │  v12 (Docker on VPS)     │
│ messages · templates│    │  via Bridge functions    │
│ tenant_policies ·   │    └──────────────────────────┘
│ knowledge_base_*    │
└─────────────────────┘
```

## Core Layers

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind | Admin/Client/Agent dashboards |
| **Backend** | Firebase Cloud Functions (Node 20) | Webhook ingestion, policy enforcement, outbound API |
| **Database** | Firestore (multi-tenant) | System of record |
| **Bot logic** | Botpress v12 (self-hosted Docker) | Conversational flows, NLU, AI replies |
| **AI** | Google Gemini, OpenAI | KB-grounded blog generation |
| **CMS** | Rowy (low-code Firestore UI) | Admin tooling for content + KB |
| **Hosting** | Coolify VPS (frontend), Firebase (Functions), Docker (Botpress) | — |

See also: [Backend](Backend), [Frontend](Frontend), [Data Layer](Data-Layer), [Infrastructure](Infrastructure).

## Tenancy Model

- A **User** is an authentication entity that may belong to many **Organizations**.
- An **Organization** is the business tenant; it holds the WABA reference, policy, and tier.
- Each org gets a **Tenant Policy** (rate limits, allowed template categories, broadcast permissions).
- Roles are scoped per-org: see [Roles & Permissions](Roles-and-Permissions).

## Major Flows

| Flow | Page |
| :--- | :--- |
| Connect a WhatsApp Business Account | [Onboarding (Embedded Signup)](Onboarding-Embedded-Signup) |
| Inbound message ingestion | [Webhook Strategy](Webhook-Strategy) |
| Outbound template/broadcast | [Templates & Broadcasts](Templates-and-Broadcasts) |
| Long-lived token refresh | [Token Maintenance](Token-Maintenance) |
| AI-grounded blog generation | [Knowledge Base](Knowledge-Base) |

## Phased Rollout

- **Phase 0** — Architecture lock (complete).
- **Phase 1** — Embedded Signup (live).
- **Phase 2** — Webhook verification & event ingestion (in progress).
- **Phase 3** — Admin control plane.
- **Phase 4** — Messaging engine.
- **Phase 5** — Analytics.

See [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) for the detailed milestones and gating model.
