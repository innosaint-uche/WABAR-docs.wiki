# Templates & Broadcasts

WABAR's outbound messaging is **template-first** and **policy-gated**. There are three concrete message paths: per-recipient template, broadcast (bulk template), and interactive (button/list).

## Template Lifecycle

1. **Author**: Templates are authored in Meta's UI or via the Business Management API.
2. **Submit**: Submitted to Meta for review with category (`UTILITY`, `MARKETING`, `AUTHENTICATION`).
3. **Approval**: Meta returns `approved` or `rejected` via `message_template_status_update` webhook.
4. **Sync**: WABAR mirrors approved templates into `templates/{templateId}` keyed by `org_id`.
5. **Use**: Senders select an approved template by name; WABAR validates `org_id`, status, and category before each send.

## `sendTemplateMessage`

- **Type**: Firebase `onCall`.
- **Inputs**: `orgId`, `to`, `templateName`, `language`, `components` (variables).
- **Server-side checks**:
  - Caller authenticated; member of `orgId`.
  - Template exists and `status == "approved"`.
  - Template category ∈ `tenant_policy.allowed_template_categories`.
  - Authentication category blocked unless tenant explicitly trust-listed.
  - Recipient has a valid opt-in record (for marketing).
  - Rate-limit headroom checked.
- **Logging**: Each send produces an audit row plus a `messages` row.

## `sendBroadcast`

Broadcast is a bulk fan-out over `sendTemplateMessage` with extra gates:

- `tenant_policy.allow_broadcast` must be `true`.
- Batch size ≤ remaining daily quota (`messages_per_day` minus current usage).
- Per-minute throttling enforced (`messages_per_minute`).
- Recipients pre-filtered against the opt-in registry.
- Planner approval is required before any **marketing** broadcast (see [Agent Model](Agent-Model)).

## `sendInteractiveMessage`

- Sends button or list payloads (Cloud API "interactive" type).
- Quick-reply buttons capped at 3 (Meta limit).
- Subject to all standard policy + opt-in checks.

## Audit Trail

Every send writes:

- A `messages/{messageId}` row with `direction = "outgoing"` and lifecycle `status` updates.
- An audit log row capturing the policy decision (allowed / blocked + reason).

## Roadmap

Tracked in [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md):

- **M1-2**: complete interactive list/button support and frontend callable wiring.
- **M1-4**: tenant-policy edge-case validation matrix.
- **M1-5**: rate-limit escalation notifications.
