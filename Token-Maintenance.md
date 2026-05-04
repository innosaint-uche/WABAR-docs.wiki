# Token Maintenance

Long-lived access tokens for each WABA must be **valid, encrypted at rest, and proactively refreshed** before they expire. WABAR handles this with a scheduled Cloud Function: `maintainTokens`.

## Function

- **Trigger**: Firebase `onSchedule` — every 24 hours (midnight UTC).
- **Source of truth**: per-org `access_token_ref` pointing at an encrypted secret.

## Logic

1. Iterate over every organization with `status == "active"`.
2. Decrypt the `encrypted_access_token` (AES-256-CBC) inside the function.
3. Validate it against Meta's `/debug_token` endpoint.
4. If `is_valid == false`:
   - Mark the organization `status = "disconnected"`.
   - Notify ops; surface in admin dashboard.
5. If the token expires in **< 7 days**:
   - Run the `fb_exchange_token` flow to obtain a new long-lived token.
   - Re-encrypt and persist via Secret Manager / encrypted reference.
   - Log an audit record.

## Why proactive refresh

Meta's long-lived tokens are typically ~60 days. Refreshing within the last 7 days gives WABAR a full week of safety margin if Meta's exchange endpoint is briefly unavailable.

## Failure Modes

| Failure | Effect | Mitigation |
| :--- | :--- | :--- |
| `/debug_token` rejects | Org flagged `disconnected`; messaging blocked until reconnect | Embedded Signup re-run by tenant admin |
| Refresh exchange fails | Audit log + alert; org stays valid until current expiry | Retried next run |
| Encryption key (`BP_ENCRYPTION_KEY`) misconfigured | All tokens unreadable; messaging halted | Bootstrap from secret store; never commit |

## Secret Inputs

- `BP_ENCRYPTION_KEY` — 32-character key used for AES-256-CBC.
- Meta `WA_TOKEN` (system-user fallback) used in supporting paths.

See [Security & Secrets](Security-and-Secrets) and [Webhook Strategy](Webhook-Strategy).
