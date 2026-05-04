# Developer Tooling

This page summarizes the toolchain used across WABAR development. For a full local setup, see [Local Development](Local-Development).

## Languages & Runtimes

| Tool | Version |
| :--- | :--- |
| Node.js | **20.x** (Cloud Functions and frontend) |
| TypeScript | strict mode for new code |
| npm | 9+ |
| Docker / Compose | required for Botpress self-hosting |

## Frontend

- **Vite** for dev server + bundling (`npm run dev`, `npm run build`).
- **Tailwind CSS** for styling.
- **TypeScript** for all new components.
- **PostCSS** plugin chain configured via `postcss.config.js` in the implementation repo.

## Backend

- **Firebase CLI** (`npm i -g firebase-tools`) for emulators and deploys.
- **Firebase Emulator Suite** — Functions, Firestore, Auth — for end-to-end local development.
- Optional: `firebase functions:config:get` / Firebase parameters for config.

## CMS / Admin Tooling

- **Rowy** — low-code Firestore admin UI; used by content writers and ops to manage `knowledge_base_resources`, `tenant_policies`, and similar collections without writing code. See [Rowy CMS](Rowy-CMS).

## AI

- **Google Gemini** via `GOOGLE_GENAI_API_KEY`.
- **OpenAI** for some KB blog flows.
- KB-grounded generation runs server-side in `generateBlogWithKB`. See [Knowledge Base](Knowledge-Base).

## Bot Logic

- **Botpress v12 self-hosted** via Docker Compose. Botpress Cloud is explicitly **out of scope** (no `BOTPRESS_CHAT_API_URL` defaults). See [Botpress Bridge](Botpress-Bridge).

## CI

GitHub Actions pipelines under `.github/workflows/` (in the private implementation repo) drive lint, test, and build for both the frontend and Cloud Functions. Public docs are kept in sync via a [sync-docs workflow](Release-Process#docs-sync) that mirrors approved markdown into this repo on every push to `main`.

## Common Commands

```bash
# Frontend
npm install
npm run dev
npm run build

# Cloud Functions
cd functions && npm install
firebase emulators:start
firebase deploy --only functions

# Botpress
docker compose up -d
```
