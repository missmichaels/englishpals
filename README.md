# EnglishPals

EnglishPals is a React + TypeScript learning platform with a FastAPI backend. The project includes learner accounts, the AI tutor Buddy, speaking/listening features, discussion topics, session booking, peer matching/video-room screens, and a Stripe checkout flow.

## Project structure

- `app/frontend/` — React, TypeScript and Vite application.
- `app/backend/` — FastAPI API, database models, authentication, AI and payment services.
- `.atoms/` — original project architecture and progress notes.

## Local development

### Frontend

```bash
cd app/frontend
pnpm install
pnpm dev
```

### Backend

```bash
cd app/backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The backend requires environment variables. See `app/backend/.env.example`. The frontend uses `VITE_API_BASE_URL` when building for a separately hosted API. For local development, Vite proxies `/api` to `http://localhost:8000`.

## Deployment notes

This is a split frontend/backend application. GitHub stores the source code; GitHub Pages alone cannot host the Python API or PostgreSQL database. Deploy the frontend to a static hosting service and the FastAPI backend to a Python-capable host, then configure a managed PostgreSQL database and the required environment variables.

**Do not treat the current payment flow as a production subscription system.** The pricing page advertises monthly plans, but the current backend creates Stripe Checkout sessions with `mode="payment"` (one-off payment). Before charging customers, this needs recurring Stripe Price IDs, `mode="subscription"`, webhook-based subscription lifecycle handling, and server-side entitlement checks. The current verification endpoint only reports Checkout status and does not grant/revoke plan access.

Before public launch, also review authentication configuration, CORS restrictions, child-safety/privacy requirements, and production logging. Never commit real API keys, database passwords, or Stripe secrets.
