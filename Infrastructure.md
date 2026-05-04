# Infrastructure

WABAR is intentionally a **hybrid hosting** stack to balance Meta-compliance, cost, and operational control.

| Component | Hosting | Why |
| :--- | :--- | :--- |
| Frontend (React/Vite) | **VPS via Coolify** | Independent of Firebase Hosting; full control of headers, caching |
| Cloud Functions | **Firebase** | Tight integration with Firestore + Auth; managed scaling |
| Firestore | **Firebase** | Native fit for the data model; easy security rules |
| Botpress v12 | **Self-hosted Docker** on VPS | Botpress Cloud is intentionally **out of scope** |
| Rowy CMS | Hosted Rowy instance | Reads/writes Firestore directly |

## Why this split

- **Cost discipline**: keeps WABAR within Firebase free-tier limits for early MVP scale while running heavier services (Botpress, frontend) on a single VPS.
- **Open-source preference**: the platform leans toward self-hostable tooling so customers and Radoss can audit behavior end-to-end.
- **Meta-compliance**: server-side functions are the only place that holds WABA access tokens, simplifying app-review surface area.

## Deployment Targets

| Surface | Command |
| :--- | :--- |
| Frontend | `npm run build` → deploy `dist/` via Coolify |
| Cloud Functions | `firebase deploy --only functions` |
| Botpress | `docker compose up -d` |

See [Deployment](Deployment) for the full canonical guide.

## Networking

- The Botpress bridge calls Cloud Functions over HTTPS using `BRIDGE_SECRET` for shared-secret auth.
- Cloud Functions call Meta Graph API egress with per-org decrypted tokens.
- Webhook ingress comes from Meta into the `webhook` function URL.

## Environments

WABAR currently supports two logical environments:

- **Local**: emulators + self-hosted Botpress on `localhost`. See [Local Development](Local-Development).
- **Production**: VPS + Firebase project + production Botpress at a stable public URL.

Staging is not formalized as of MVP; see [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) for upcoming roadmap.
