# EnglishPals deployment readiness

## Confirmed from the supplied project files

- Frontend: React 18, TypeScript, Vite.
- Backend: FastAPI, Python, SQLAlchemy and Alembic.
- Database: PostgreSQL is expected by the backend configuration.
- Integrations: an OpenAI-compatible AI API and Stripe are referenced in code.
- The backend has an AWS Lambda handler, but the frontend build and backend still need deployment-specific configuration.

## Must be completed before accepting payments

1. Replace one-off Stripe Checkout (`mode="payment"`) with recurring subscription Checkout using Stripe Price IDs.
2. Add and verify Stripe webhooks for subscription creation, renewal, payment failure, cancellation and expiry.
3. Persist each user's subscription state in the database and enforce plan limits in backend endpoints. Do not rely on the frontend pricing display.
4. Verify a Checkout Session belongs to the currently authenticated user before returning its status.
5. Restrict CORS to the deployed frontend domain(s); the current backend allows every origin.
6. Set all production credentials as hosting-provider environment secrets, not in source files or Git.
7. Review privacy, parental consent, retention and child-safety requirements before opening registration to children.

## Deployment is not yet complete

No cloud hosting service, production database, Stripe account credentials, DNS domain or production environment variables are configured by this source archive. These must be supplied/configured separately.
