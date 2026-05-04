# Local Development

A condensed local setup. Full walkthrough in [`LOCAL_DEPLOY.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/LOCAL_DEPLOY.md).

## Prerequisites

- Node.js 20.x, npm 9+
- Docker & Docker Compose (for Botpress)
- Firebase CLI (`npm i -g firebase-tools`)
- Access to a development Firebase project

## Setup

```bash
# Frontend
npm install
npm run dev       # Vite dev server

# Backend (Cloud Functions)
cd functions
npm install
firebase emulators:start
cd ..

# Botpress (self-hosted)
docker compose up -d   # http://localhost:3000
```

## Environment

Copy `.env.example` to `.env`. Use **placeholder/dev values** — never paste real production tokens into local files. For exact configuration, follow [`DEPLOYMENT.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/DEPLOYMENT.md) §1.

## Webhook Verification (Local)

To test the webhook verification flow against the emulators:

1. Start Functions emulator (`firebase emulators:start`).
2. Construct a `GET` to the local emulator URL with `hub.mode=subscribe&hub.verify_token=<your token>&hub.challenge=12345`.
3. The function should echo `12345` if the verify token matches.

(Full curl example in [`LOCAL_DEPLOY.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/LOCAL_DEPLOY.md).)

## Tunneling for Real Meta Callbacks

If you need Meta to actually call your local function during development, use a tunneling tool (e.g. `ngrok`) and register the tunnel URL in the Meta App Dashboard. Remember to revert to the production webhook before deploys.

## Troubleshooting

- **Botpress can't reach functions**: check `BRIDGE_URL` and `BRIDGE_URL_LOG`. From Botpress containers, use `http://host.docker.internal:5001/...`.
- **Webhook signature mismatch**: ensure your function reads the **raw** body before any JSON parsing.
- **Token decryption errors**: confirm `BP_ENCRYPTION_KEY` matches between encryption and decryption sites.
