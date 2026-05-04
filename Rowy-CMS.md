# Rowy CMS

[Rowy](https://rowy.io) is a low-code admin UI mapped directly onto Firestore. WABAR uses it as the **content & policy management plane** for non-engineering ops users.

Configuration is documented in [`ROWY_CONFIGURATION_GUIDE.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/ROWY_CONFIGURATION_GUIDE.md).

## What Rowy Manages

| Collection | Used by |
| :--- | :--- |
| `knowledge_base_resources` | Content writers / AI trainers |
| `blog_posts` | Editors (publish state, slugs, hero images) |
| `tenant_policies` | Super Admin (governance edits) |
| `templates` | Ops (read-only mirror of approved templates) |
| `messages` | Ops (debug / audit, read-only) |

## Why Rowy

- Editors don't need a full admin app for the MVP.
- Schema mirrors Firestore 1:1 — no extra translation.
- Derivative columns (Firestore-side) auto-calculate values like `primarySources.length`.
- It supports **automation triggers** that call Cloud Functions on row events (e.g. seeding a new KB resource).

## Setup Summary

1. Create a Rowy project pointed at the same Firebase project.
2. Use [`rowy-config.json`](https://github.com/innosaint-uche/WABAR-docs) (sourced from the implementation repo) to bootstrap tables, columns, and triggers.
3. Configure Firestore security rules to scope Rowy's service account to admin paths.
4. Seed the 5 anchor KB resources from `KB-DELIVERY-SUMMARY.md`.

## Permission Model

- Rowy authenticates with a Firebase service account.
- That account has admin role (`global_role = "super_admin"`); it bypasses tenant-scoped rules but still passes through Cloud Function policy checks for any actions that touch outbound messaging.

## Maintenance

- Re-run `seedInitialKnowledgeBase` after major schema changes.
- Periodically reconcile `tenant_policies` against the canonical `DEFAULT_TENANT_POLICY` to catch drift.
- See the [`KB-IMPLEMENTATION-ROADMAP.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/KB-IMPLEMENTATION-ROADMAP.md) checklist for ongoing tasks.
