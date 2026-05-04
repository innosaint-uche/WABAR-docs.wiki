# Compliance & Meta Review

WABAR is designed to clear Meta's **Tech Provider review** for the WhatsApp Business Platform. This page summarizes the relevant compliance posture. The canonical review document is [`META_REVIEW.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/META_REVIEW.md).

## What Meta Reviews

- **Use case**: legitimate B2B and customer-care messaging — no unsolicited marketing.
- **Onboarding**: Embedded Signup only; no manual WABA connecting.
- **Token handling**: server-side, encrypted, never client-exposed.
- **Webhook security**: HMAC signature validation; verify-token challenge.
- **Data deletion**: implements the `dataDeletion` privacy callback.
- **Quality**: respects Meta's quality-rating signals and reacts to `account_update` / `phone_number_quality_update` webhooks.
- **Opt-in**: every outbound marketing send is gated by an opt-in record.

## Policy Enforcement

Every outbound path runs `loadTenantPolicy(orgId)` and applies:

- `allowed_template_categories` (utility/marketing; auth gated).
- `allow_broadcast` flag.
- Rate limits (`messages_per_minute`, `messages_per_day`).
- Recipient opt-in lookup.

See [Tenant Policy](Tenant-Policy) and [Templates & Broadcasts](Templates-and-Broadcasts).

## Reference FAQ

The customer-facing FAQ at [`docs/whatsapp-business-platform-faq.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/whatsapp-business-platform-faq.md) explains how WABAR aligns with Meta's expectations on Embedded Signup, token storage, BSP vs direct, and pricing.

## Account Transfer

Number transfers (e.g. moving a phone number from another BSP into WABAR, or from the consumer WhatsApp app to WABA) follow [`docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md).

## Authority Protocol & OBA

Radoss runs a proprietary "Authority Protocol" — a verification + brand-presence workflow used to drive Meta's Official Business Account ("green tick") status for qualifying tenants.
