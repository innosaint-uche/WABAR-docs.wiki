# Testing

WABAR's testing strategy has two layers:

1. **QA gates** — pre-release human/agent checklist run by the QA role.
2. **Automated tests** — emulator-based tests for Cloud Functions and Playwright tests for the frontend.

## Pre-Release QA Checklist

Before any production deploy, QA must verify:

- [ ] Webhook `GET` challenge returns the correct token.
- [ ] Webhook `POST` rejects invalid `X-Hub-Signature-256` signatures.
- [ ] `sendTemplateMessage` respects `allowed_template_categories`.
- [ ] `sendBroadcast` respects the `allow_broadcast` flag and batch limits.
- [ ] Opt-in check blocks non-consented contacts.
- [ ] `completeOnboarding` creates an org with a default `tenant_policy`.
- [ ] `dataDeletion` returns a valid confirmation code per Meta's contract.
- [ ] `maintainTokens` refreshes tokens whose expiry is `< 7 days`.

(Source: [`AGENTS.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/AGENTS.md) §5)

## Cloud Functions Tests

Tests live in `functions/__tests__/` (private repo). They run against the **Firebase Emulator Suite** so they can exercise:

- HMAC validation with synthetic Meta payloads.
- Tenant-policy enforcement (categories, OTP gating, broadcast flags).
- Opt-in registry checks.
- Token-refresh logic with a mock Graph API.

Run locally with:

```bash
cd functions
npm install
npm test    # runs Jest against emulators
```

## Frontend Tests

Frontend smoke tests use **Playwright** (`playwright.config.ts` in the private repo). The MVP focus is on critical flows:

- Sign-in / sign-out.
- Embedded Signup happy path (mocked Meta SDK).
- Template list renders and category filters work.
- Blog reader displays Sources Used.

## Webhook End-to-End Verification

Once a function URL is deployed, run a manual round-trip:

1. Configure the URL in Meta App Dashboard → WhatsApp → Configuration.
2. Use **Test Webhooks** to send a synthetic `messages` event.
3. Verify the message lands in Firestore `messages/` and an audit row is logged.

See [`DEPLOYMENT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/DEPLOYMENT.md) §7 — "Verification Checklist".

## Anti-Replay & Signature Hardening

Webhook hardening (timestamp window, replay rejection) is a Phase-3 item; status is tracked in [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) milestone M3-2.
