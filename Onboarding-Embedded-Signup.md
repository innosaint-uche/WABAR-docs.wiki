# Onboarding (Embedded Signup)

WABAR uses **Meta's Embedded Signup** as the only sanctioned way to connect a WhatsApp Business Account. Manual WABA connection is explicitly disallowed.

## Why Embedded Signup

- It is Meta's official partner onboarding flow.
- Businesses authorize WABAR's app **without sharing a Facebook password**.
- It captures the WABA, phone number, and required scopes in a single transaction.
- It is required for the partner platform to be Meta-compliant.

(Source: [`docs/whatsapp-business-platform-faq.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/whatsapp-business-platform-faq.md))

## Flow

1. **User clicks "Connect WhatsApp"** in the WABAR dashboard.
2. **Frontend** calls `FB.login` with the `whatsapp_business_management` scope (and any additional product scopes required).
3. **Meta UI** walks the user through:
   - Selecting a Business Manager.
   - Selecting or creating a WABA.
   - Selecting or registering a phone number.
   - Granting partner permissions.
4. **Callback** returns a short-lived `code` (or access token) plus IDs.
5. **Backend** (`completeOnboarding` Cloud Function):
   1. Exchanges the `code` for a **long-lived user access token**.
   2. Fetches the WABA ID and Phone Number ID.
   3. **Subscribes the WABA to WABAR's webhooks** immediately.
   4. Encrypts the access token (AES-256-CBC) and stores it via a Secret-Manager-backed reference.
   5. Creates / updates the `organizations` record with WABA references, tier, and status.
   6. Updates the `users` record with the appropriate role for the org.
   7. Creates a `tenant_policies/{orgId}` document seeded from the `DEFAULT_TENANT_POLICY`.
6. **Coexistence check**: the system inspects `on_behalf_of_business_info` to detect whether the WABA is shared with another integration platform.

## Captured Data

- WABA ID
- Phone Number ID
- Business Manager ID
- Encrypted long-lived access token (server-side only)
- Subscribed webhook fields

## Security

- No Facebook passwords ever touch WABAR.
- Tokens are never stored client-side.
- Tokens are encrypted at rest and decrypted only inside Cloud Functions.

## Number Transfer

If the number is currently registered against the consumer WhatsApp app, the user must first deregister it from the app store. See [`docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md).
