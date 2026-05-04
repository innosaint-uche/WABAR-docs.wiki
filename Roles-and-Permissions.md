# Roles & Permissions

WABAR cleanly separates **Users** (authentication entities) from **Organizations** (business tenants). A single user may belong to many orgs, with a different role in each.

## Role Matrix

| Role | Scope | Key capabilities |
| :--- | :--- | :--- |
| **Super Admin** | System-wide | Full access to all tenants, billing, system config |
| **Admin (Ops)** | System-wide | Support / QA / view-only access to client data for debugging |
| **Client (Self-Service)** | Single org | Create templates, send campaigns (gated by policy), view analytics. **Cannot** override quality/safety limits. |
| **Client (Managed)** | Single org | View analytics, approve content. **No destructive access.** |
| **Agent** | Single org | Inbox-only access for live conversations |

## Where roles are stored

- `users/{userId}.global_role` — `"super_admin" \| "none"`.
- `users/{userId}.roles[orgId]` — per-org role string.
- Server-side checks read both before authorizing any privileged operation.

## Custom Claims

Selected high-privilege roles are also propagated as Firebase Auth **custom claims** (e.g. `admin: true`) so security rules and Cloud Functions can check membership without an extra Firestore read.

## What "Cannot Override Quality/Safety Limits" Means

Even Client (Self-Service) admins cannot:

- Edit their own `tenant_policies` document.
- Approve their own marketing broadcasts.
- Send to contacts without an opt-in record.

These actions all require Super Admin or **Planner** approval (see [Agent Model](Agent-Model)).

## Embedded Signup & Roles

When a user completes Embedded Signup for a brand-new org, `completeOnboarding` assigns them `client_admin` for that org. Subsequent invitees can be added by an existing org admin via the dashboard.
