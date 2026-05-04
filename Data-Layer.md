# Data Layer

WABAR uses **Cloud Firestore** as its multi-tenant system of record. The schema is documented in [`ARCHITECTURE_SPECS.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/ARCHITECTURE_SPECS.md). Security rules and indexes are managed in the private implementation repo.

## Core Collections

### `organizations/{orgId}`

| Field | Type | Notes |
| :--- | :--- | :--- |
| `name` | string | |
| `waba_id` | string | Indexed |
| `phone_number_id` | string | |
| `business_manager_id` | string | |
| `access_token_ref` | string | Reference to Secret Manager / encrypted store. **Never plaintext.** |
| `tier` | `"self-service" \| "managed"` | |
| `status` | `"active" \| "suspended" \| "pending"` | |
| `created_at` | timestamp | |

### `users/{userId}`

| Field | Type | Notes |
| :--- | :--- | :--- |
| `email` | string | |
| `displayName` | string | |
| `roles` | `Map<orgId, role>` | e.g. `{ "org_123": "client_admin" }` |
| `global_role` | `"super_admin" \| "none"` | |

### `messages/{messageId}`

| Field | Type | Notes |
| :--- | :--- | :--- |
| `org_id` | string | Indexed |
| `waba_id` | string | |
| `phone_number_id` | string | |
| `from`, `to` | string | E.164 phone |
| `type` | `"text" \| "image" \| "template" \| ...` | |
| `direction` | `"incoming" \| "outgoing"` | |
| `status` | `"sent" \| "delivered" \| "read" \| "failed"` | |
| `timestamp` | timestamp | |
| `conversation_id` | string | Per Meta conversation |

### `templates/{templateId}`

| Field | Type | Notes |
| :--- | :--- | :--- |
| `org_id` | string | |
| `waba_id` | string | |
| `name` | string | |
| `status` | `"approved" \| "rejected" \| "pending"` | |
| `components` | array | Header / Body / Footer / Buttons |

### `analytics/{docId}`
Aggregated reporting data — cost, quality rating, volume, conversation categories.

### `tenant_policies/{orgId}`
Per-org governance: rate limits, allowed template categories, broadcast permissions, billing stage. See [Tenant Policy](Tenant-Policy).

### `opt_in_registry/{contactId}`
Compliance store recording user consent for outbound messaging.

### Knowledge-Base Collections

- `knowledge_base_resources/{resourceId}` — RAG corpus (URL/file/text + trust score + category).
- `blog_posts/{slug}` — generated articles with `primarySources` and `secondarySources` arrays.

See [Knowledge Base](Knowledge-Base).

## Indexes

Firestore composite indexes are defined for the most common access patterns: messages by `org_id` + `timestamp`, templates by `org_id` + `status`, etc. Indexes are versioned alongside the implementation repo.

## Security Rules

Security rules implement strict tenancy:
- Every `read`/`write` checks `request.auth.token` for membership in the relevant org.
- Super-admin operations require `request.auth.token.admin == true`.
- Sensitive collections (`tenant_policies`, `opt_in_registry`, `knowledge_base_resources` writes) are admin-only.
