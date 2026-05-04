# Tenant Policy

Every Organization in WABAR has a **Tenant Policy** — a server-side governance record that gates what the tenant is allowed to do. **No outbound message goes out without a policy check.**

## Where it lives

- Firestore collection: `tenant_policies/{orgId}`.
- Loaded by every messaging Cloud Function via `loadTenantPolicy(orgId)`.
- Edited by Super Admins through Rowy or admin tooling — **never** by end users.

## Fields (illustrative)

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `allowed_template_categories` | string[] | e.g. `["UTILITY", "MARKETING"]` — `AUTHENTICATION` (OTP) is gated |
| `allow_broadcast` | boolean | If false, `sendBroadcast` is rejected |
| `messages_per_minute` | number | Soft rate-limit |
| `messages_per_day` | number | Hard rate-limit |
| `billing_stage` | enum | `pilot \| growth \| pro` — drives volume graduation |
| `kill_switch` | boolean | Master pause for the tenant |
| `marketing_opt_in_required` | boolean | Forces opt-in check on marketing templates |
| `notes` | string | Free-form ops notes |

The exact field set is owned by the implementation repo; this page documents the contract WABAR enforces.

## Default Policy

`completeOnboarding` seeds a conservative `DEFAULT_TENANT_POLICY`:

- Marketing/utility templates allowed; authentication blocked.
- `allow_broadcast` defaults to `false`.
- Conservative per-minute and per-day rate limits.
- `marketing_opt_in_required` true.

The Planner (a human) graduates a tenant by editing the policy after Meta-side quality clears.

## Enforcement Points

| Function | Checks |
| :--- | :--- |
| `sendTemplateMessage` | Template category in `allowed_template_categories`; auth/OTP gating |
| `sendBroadcast` | `allow_broadcast == true`; batch ≤ daily-limit headroom |
| `sendInteractiveMessage` | Button count ≤ 3; rate-limit headroom |
| `webhook` (outbound triggers) | Rate-limit headroom; opt-in registry check |

## Violations

| Severity | Trigger | Action |
| :--- | :--- | :--- |
| Soft violation | First over-limit minute | Log + alert ops |
| Hard violation | Multiple consecutive breaches OR Meta-quality drop | Auto-pause tenant via `kill_switch=true` |

Soft/hard violation handling is being added in [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) milestone **M1-5**.
