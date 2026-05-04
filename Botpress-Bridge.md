# Botpress Bridge

WABAR uses **Botpress v12 (self-hosted)** as the conversational engine. The "bridge" is the layer that connects Botpress flows to WABAR's policy-enforcing Cloud Functions and the WhatsApp Cloud API.

> **Botpress Cloud is explicitly out of scope.** Do not add Botpress Cloud Chat API config (e.g. `BOTPRESS_CHAT_API_URL=https://chat.botpress.cloud`).

## Topology

```
WhatsApp ⇄ Cloud Function (webhook) ⇄ Botpress Converse API
                                 │
                                 ▼
                  Cloud Function (sendTemplate / logEvent)
                                 │
                                 ▼
                          Meta Graph API
```

- **Inbound**: the `webhook` function classifies inbound messages and, when appropriate, calls Botpress's **Converse API** to advance an active journey.
- **Outbound**: Botpress flows call **bridge endpoints** in Cloud Functions (`sendTemplate`, `logEvent`) — never the Meta Graph API directly.

## Authentication

The bridge uses a shared secret: `BRIDGE_SECRET`. Every call from Botpress to the bridge endpoints includes this secret in a header; the function rejects mismatches with `401`.

## Configuration

Botpress runs via Docker Compose using `docker-compose.yml`. Required env (configured via `.env` for local, secret store for prod):

- `BOTPRESS_MODE=self_hosted`
- `BOTPRESS_URL=http://localhost:3000` (or production URL)
- `BOTPRESS_BOT_ID=rad-bot`
- `BP_ENCRYPTION_KEY` — 32-character key used for any Botpress-side encryption.
- `BRIDGE_SECRET` — shared secret authenticating Botpress → Cloud Functions calls.
- `BRIDGE_URL`, `BRIDGE_URL_LOG` — Cloud Function endpoints.

For local dev these values can come from `.env`; in production they live in the VPS secret store (Coolify) and Firebase parameters.

## Production

- Deploy Botpress to a stable public URL, e.g. `https://bot.<your-domain>`.
- Set `BP_PRODUCTION=true` and configure `EXTERNAL_URL` accordingly.
- For high volume, attach a managed Postgres (`DATABASE_URL`).

See [`docs/botpress-self-hosted-plan.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/botpress-self-hosted-plan.md) for the deployment plan and [`docs/BOTPRESS_ROWY_IMPLEMENTATION_REPORT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/BOTPRESS_ROWY_IMPLEMENTATION_REPORT.md) for the current implementation state.
