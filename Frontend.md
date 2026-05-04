# Frontend

The WABAR frontend is a **React 19 + TypeScript + Vite + Tailwind CSS** SPA. It is served as static assets from a VPS via **Coolify** — Firebase Hosting is intentionally not used.

## Surfaces

| Surface | Audience | Key capabilities |
| :--- | :--- | :--- |
| **Admin Dashboard** | Super Admin / Ops | View all orgs, billing, system config, support tooling |
| **Client Dashboard** | Org admins (self-service or managed) | Templates, broadcasts (gated), analytics |
| **Agent Inbox** | Per-org agents | Read/reply within the 24h customer-service window |
| **Blog Reader** | Public marketing site | KB-cited articles |

## Auth

- **Firebase Auth** (email/password and OAuth) backs the user identity.
- The user's Firestore record carries a `roles` map keyed by `orgId`, plus a `global_role` for super-admin access. See [Roles & Permissions](Roles-and-Permissions).

## Build & Bundling

- Vite is the build tool. Output is placed under `dist/`.
- Tailwind drives the design system; no separate component library is required.
- TypeScript strict mode is on for new code.

## Frontend ↔ Backend

All privileged operations go through Firebase callable functions (`onCall`), not direct REST. This ensures:

1. The function authenticates `context.auth` (and any custom claims).
2. Tenant-policy and opt-in checks run server-side before any Meta API call.
3. The frontend never holds a WABA access token.

## Embedded Signup

The "Connect WhatsApp" CTA invokes Meta's JavaScript SDK (`FB.login`) with the `whatsapp_business_management` scope. The resulting code is exchanged server-side by `completeOnboarding`. See [Onboarding (Embedded Signup)](Onboarding-Embedded-Signup).

## Blog Reader (KB-cited)

The blog reader displays an AI-generated article alongside its **Sources Used** section, which lists the top primary KB resources with their trust score. See [KB ↔ Blog Integration](KB-Blog-Integration).
