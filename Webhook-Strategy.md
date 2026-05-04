# Webhook Strategy

The `webhook` Cloud Function is the single ingress for all WhatsApp Cloud API events. It must always respond to Meta within Meta's required time budget — long-running work runs **after** the `200 OK` response.

## Endpoint

`POST https://us-central1-<project>.cloudfunctions.net/webhook`

## Mandatory Subscriptions

| Field | Why we subscribe |
| :--- | :--- |
| `messages` | Inbound text/media from end users (and message status updates) |
| `message_template_status_update` | Approved/rejected template events |
| `account_update` | Tenant-level quality-rating changes, bans |
| `phone_number_quality_update` | Per-number quality flags |

## Verification (`GET`)

Meta calls `GET /webhook?hub.mode=subscribe&hub.verify_token=…&hub.challenge=…` once when configuring the webhook. The function:

1. Confirms `hub.mode == "subscribe"`.
2. Compares `hub.verify_token` to the configured `WHATSAPP_VERIFY_TOKEN` (constant-time comparison).
3. Echoes `hub.challenge` on success; returns `403` on mismatch.

## Ingestion (`POST`)

For each event, the function:

1. Reads the raw request body (must not be re-serialized before HMAC validation).
2. Validates `X-Hub-Signature-256` using `WHATSAPP_APP_SECRET` (HMAC-SHA256, constant-time compare).
3. Returns `200` immediately.
4. Asynchronously:
   - Resolves the recipient WABA + phone number to an `org_id`.
   - Persists raw events to Firestore (`messages/`, `templates/`, `analytics/`).
   - Routes inbound messages to the Botpress bridge for an active journey.
   - Triggers status-aggregate updates and quality alerts.

## Hardening Roadmap

Planned additions tracked in [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) milestone **M3-2**:

- **Replay protection**: reject events older than a configurable window.
- **Signature failure logging**: structured metrics for invalid/missing signatures.
- **Unknown-event quarantine**: drop unhandled fields into a debug bucket without halting ingestion.

## What goes wrong if any of this fails

- Missing or invalid HMAC → request rejected; never persisted.
- Slow handler → Meta retries → duplicate events. Idempotency keys on `messages/{messageId}` mitigate this.
- Decryption failure for outbound calls → org marked `disconnected` and surfaced in admin dashboard.
