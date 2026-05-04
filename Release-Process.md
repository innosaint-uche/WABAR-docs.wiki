# Release Process

WABAR follows a lightweight release process suited for an MVP-stage product with strict messaging-safety gates.

The canonical reference is [`docs/release-process.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/docs/release-process.md). This page summarizes it for wiki readers and adds the docs-sync detail.

## Branching

- `main` is always deployable.
- Feature work happens on short-lived branches (`devin/<timestamp>-feature-name` or similar).
- PRs require Builder + QA review before merge; production deploys require Planner approval.

## Release Cadence

- No fixed cadence during MVP; releases are cut when a milestone in [`PLAN.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/PLAN.md) is QA-approved.
- Hotfixes flow as standalone PRs through the same gates.

## Pre-Release QA Gate

QA must pass the [Testing](Testing) checklist before any production deploy.

## Deploy Steps

See [Deployment](Deployment). At a minimum:

1. Confirm secrets are populated in Firebase parameters and Coolify.
2. `firebase deploy --only functions`.
3. `npm run build` → push `dist/` via Coolify.
4. Verify webhook + dashboard health.
5. Publish release notes referencing the relevant `PLAN.md` milestone.

## Docs Sync

This public docs repo (`WABAR-docs`) is kept in sync from the **private** implementation repo via a GitHub Action: `.github/workflows/sync-docs.yml`. On every push to the private repo's `main` branch, the workflow:

1. Checks out the private repo.
2. Copies the approved markdown files and the `docs/` and `skills/` directories.
3. Commits and pushes to `main` of `WABAR-docs` using a deploy token.

This means **the only place to edit production documentation is the private repo**. Direct edits to `WABAR-docs/main` will be overwritten on the next sync.

For wiki content (this site), edits go directly to the `WABAR-docs.wiki` repo. The wiki is not auto-synced from the private repo today — open an issue if you spot drift.
