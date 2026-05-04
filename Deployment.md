# Deployment

This page summarizes WABAR's production deployment process. The **canonical source of truth** is [`DEPLOYMENT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/DEPLOYMENT.md). For local-machine development, see [Local Development](Local-Development).

## Topology

| Component | Target |
| :--- | :--- |
| Frontend (React/Vite) | VPS via **Coolify** |
| Cloud Functions | **Firebase** |
| Botpress v12 | **Docker Compose** on VPS |

## Prerequisites

- Docker & Docker Compose
- Node.js 20.x, npm 9+
- Firebase CLI (`npm i -g firebase-tools`)
- Meta Developer Account (WhatsApp Cloud API)
- VPS with Coolify configured

## Step-by-Step

### 1. Configure secrets
Copy `.env.example` → `.env` for **local runtime only**. Production secrets live in Firebase parameters and Coolify's secret store. **Never** commit real values.

Critical variables (see [Security & Secrets](Security-and-Secrets)):

`FIREBASE_PROJECT_ID`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_APP_SECRET`, `WA_TOKEN`, `BP_ENCRYPTION_KEY`, `BRIDGE_SECRET`, `BOTPRESS_MODE=self_hosted`, `BOTPRESS_URL`, `BOTPRESS_BOT_ID`.

### 2. Install dependencies
```bash
npm install
cd functions && npm install && cd ..
```

### 3. Deploy Botpress
```bash
docker compose up -d
```

### 4. Deploy Cloud Functions
```bash
cd functions && npm install && cd ..
firebase deploy --only functions
```

Record the deployed `webhook` URL.

### 5. Configure WhatsApp webhook in Meta App Dashboard
- **Callback URL**: deployed `webhook` URL.
- **Verify Token**: value of `WHATSAPP_VERIFY_TOKEN`.
- Subscribe to `messages` (and `message_template_status_update`, `account_update`, `phone_number_quality_update` once available).

### 6. Build & deploy frontend
```bash
npm run build
```
Deploy `dist/` via Coolify.

## Verification Checklist

- [ ] Webhook receives and processes test inbound messages.
- [ ] Webhook signature validation uses `WHATSAPP_APP_SECRET`.
- [ ] Dashboard login + analytics render.
- [ ] Botpress bridge endpoints (`sendTemplate`, `logEvent`) work with configured secrets.

## Cross-References

- [`BACKEND_GUIDE.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/BACKEND_GUIDE.md) — backend implementation specifics.
- [`LOCAL_DEPLOY.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/LOCAL_DEPLOY.md) — local walkthrough.
- [Release Process](Release-Process) — versioning and rollout.
