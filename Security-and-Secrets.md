# Security & Secrets

WABAR follows a **zero-plaintext-secrets** policy across source code, documentation, shell history, and committed files. This page summarizes the security posture; the canonical handling rules live in [`DEPLOYMENT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/DEPLOYMENT.md) §1.

## Secret Inventory (illustrative)

| Secret | Purpose | Scope |
| :--- | :--- | :--- |
| `WHATSAPP_APP_SECRET` | HMAC validation for webhook `POST` | Backend |
| `WHATSAPP_VERIFY_TOKEN` | Echo for webhook `GET` verification | Backend |
| `WA_TOKEN` | System-user fallback access token | Backend |
| `BP_ENCRYPTION_KEY` | AES-256-CBC key for token encryption | Backend, Botpress |
| `BRIDGE_SECRET` | Botpress ↔ Cloud Functions shared auth | Both |
| `GOOGLE_GENAI_API_KEY` | Gemini access | Backend |
| `WIT_AI_TOKEN` | Optional NLU integration | Backend |

## Storage Layers

| Layer | Where the secret lives |
| :--- | :--- |
| Firebase Cloud Functions | Firebase parameters / Secret Manager |
| Frontend (Vite) | **No secrets.** Public Firebase config only. |
| Botpress | VPS secret store (Coolify) |
| CI | GitHub Actions encrypted secrets |

## Hard Rules

1. **No hardcoded tokens** in source, docs, or shell history.
2. **No client-side tokens** of any kind.
3. **No plaintext storage** of WABA access tokens — always encrypted with `BP_ENCRYPTION_KEY` (AES-256-CBC) and referenced via `access_token_ref`.
4. **Constant-time comparison** for all signature checks (`X-Hub-Signature-256`, `BRIDGE_SECRET` headers).
5. **Audit logs** for every policy decision — even denials.

## Webhook Security Posture

- HMAC-SHA256 signature validation against the **raw** request body.
- Verify-token check on `GET` with constant-time comparison.
- Replay/timestamp protection planned (see [Webhook Strategy](Webhook-Strategy)).

## Token Lifecycle

See [Token Maintenance](Token-Maintenance). All long-lived tokens are encrypted at rest, refreshed proactively, and surfaced as `disconnected` if Meta invalidates them.

## Privacy & Data Deletion

The `dataDeletion` Cloud Function is Meta's privacy callback. It validates the `signed_request` parameter and returns a confirmation code; the actual deletion job runs asynchronously and is auditable.

For the Meta Tech-Provider review posture, see [Compliance & Meta Review](Compliance-and-Meta-Review).
