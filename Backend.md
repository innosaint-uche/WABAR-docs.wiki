# Backend

WABAR's backend is a set of **Firebase Cloud Functions** running on Node.js 20. It owns webhook ingestion, signature validation, token security, policy enforcement, and outbound calls to the Meta Graph API. See [`BACKEND_GUIDE.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/BACKEND_GUIDE.md) for the full guide.

## Runtime

- **Node.js 20.x** via Firebase Cloud Functions (Gen 2).
- Database: **Cloud Firestore**.
- Entrypoint: `functions/index.js` (and TypeScript sources where applicable).

## Key Functions

| Function | Trigger | Purpose | Key policy checks |
| :--- | :--- | :--- | :--- |
| `webhook` | HTTPS | WhatsApp event ingestion (verification + POST) | HMAC `X-Hub-Signature-256`, replay/timestamp |
| `completeOnboarding` | onCall | Creates org after Embedded Signup | Creates `DEFAULT_TENANT_POLICY` |
| `sendTemplateMessage` | onCall | Sends Meta-approved template | `allowed_template_categories`, OTP/auth gating |
| `sendBroadcast` | onCall | Bulk template send | `allow_broadcast`, batch + rate limits |
| `sendInteractiveMessage` | onCall | Button / list messages | Max 3 quick-reply buttons |
| `maintainTokens` | onSchedule (24h) | Refreshes long-lived tokens | Marks orgs disconnected on failure |
| `dataDeletion` | HTTPS | Meta privacy callback | Validates `signed_request` |
| `getWabaAnalytics` | onCall | Aggregated analytics | Org membership check, token decryption |
| `generateBlogWithKB` | onCall | KB-grounded AI blog generation | Admin-only via custom claim |

## Webhook Handling

The `webhook` function handles two distinct cases:

1. **`GET /webhook`** — Meta verification challenge. The function compares `hub.verify_token` to the configured `WHATSAPP_VERIFY_TOKEN` and echoes `hub.challenge` on success.
2. **`POST /webhook`** — event ingestion. The function:
   1. Validates the `X-Hub-Signature-256` header against the request body using `WHATSAPP_APP_SECRET` (constant-time comparison).
   2. Returns `200` quickly to Meta.
   3. Asynchronously processes the event payload (messages, statuses, template updates, account quality, phone-number quality).
   4. Persists events to Firestore (`messages`, `templates`, `analytics` aggregates).

See [Webhook Strategy](Webhook-Strategy) for subscriptions and payload shapes.

## Botpress Bridge

The backend exposes bridge endpoints that Botpress calls to send templates and log events on behalf of a configured tenant:

- `sendTemplate` — invoked by Botpress flows; runs full policy checks.
- `logEvent` — logs Botpress decisions/events into the analytics pipeline.

The bridge is **shared-secret authenticated** via `BRIDGE_SECRET`. See [Botpress Bridge](Botpress-Bridge).

## Outbound Calls

All outbound Meta Graph API calls go through helper modules that:
- Decrypt the per-org access token at call time (AES-256-CBC).
- Apply the tenant policy (categories, rate limits, opt-in).
- Log a structured audit record before and after the call.

## Secret Handling

The backend **never** hardcodes secrets. All credentials are sourced from Firebase environment/parameters:

- `WHATSAPP_APP_SECRET`
- `WHATSAPP_VERIFY_TOKEN`
- `WA_TOKEN`
- `BRIDGE_SECRET`
- `BP_ENCRYPTION_KEY`
- `GOOGLE_GENAI_API_KEY`

See [Security & Secrets](Security-and-Secrets) and [`DEPLOYMENT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/DEPLOYMENT.md).
