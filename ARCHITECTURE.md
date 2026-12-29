# Architecture Design

## System Overview
EnglishPals uses a frontend-backend separation architecture. The React frontend communicates with a FastAPI backend deployed on AWS Lambda. The backend handles authentication, database operations (PostgreSQL), AI tutoring (DeepSeek v3.2), and third-party integrations (Stripe, Daily.co, SendGrid). The frontend uses the Atoms Cloud SDK (`@metagptx/web-sdk`) for API communication and authentication.

## Tech Stack
- **Frontend**: React 18, TypeScript, Vite, Shadcn-UI, Tailwind CSS, React Router v6
- **Backend**: FastAPI, Python, SQLAlchemy, Alembic (migrations)
- **Database**: PostgreSQL
- **AI**: DeepSeek v3.2 (AI tutor text generation)
- **Voice**: Web Speech API (browser-native TTS, British female voice)
- **Video**: Daily.co (peer learning video calls)
- **Payments**: Stripe
- **Email**: SendGrid
- **Hosting**: AWS Lambda (backend), Atoms Cloud (frontend)
- **SDK**: @metagptx/web-sdk for API client and auth

## Module Design
| Module | Responsibility | Key Files |
|--------|---------------|-----------|
| Auth | User registration, login, session management | `backend/routers/auth.py`, `backend/models/auth.py`, `frontend/src/contexts/` |
| Dashboard | Main user interface after login | `frontend/src/pages/Dashboard.tsx` |
| Booking | Session scheduling wizard | `frontend/src/pages/BookingPage.tsx`, `backend/routers/bookings.py`, `backend/models/bookings.py` |
| AI Learning | Chat with AI tutor Buddy | `frontend/src/pages/AILearningRoom.tsx`, `backend/routers/aihub.py`, `backend/routers/chat_messages.py` |
| Topics | Discussion topic management | `frontend/src/components/TopicCard.tsx`, `backend/routers/topics.py`, `backend/models/topics.py` |
| Matching | Peer matching queue | `frontend/src/pages/MatchingWaitingRoom.tsx`, `backend/routers/matching_queue.py` |
| Peer Learning | Video call interface | `frontend/src/pages/PeerLearningRoom.tsx` |
| Landing | Marketing landing page | `frontend/src/pages/LandingPage.tsx` |
| Pricing | Subscription plans display | `frontend/src/pages/PricingPage.tsx` |
| Payments | Stripe payment processing | `frontend/src/pages/PaymentSuccess.tsx`, `backend/routers/payments.py` |

## Tech Decisions
| Decision | Choice | Rationale |
|----------|--------|-----------|
| Frontend framework | React + TypeScript | Strong typing, component reusability, large ecosystem |
| UI library | Shadcn-UI + Tailwind CSS | Accessible components, rapid styling, consistent design |
| Backend framework | FastAPI | Async support, auto-generated docs, Python ecosystem for AI |
| Voice synthesis | Web Speech API | Browser-native, no additional cost, supports British voices |
| AI model | DeepSeek v3.2 | Cost-effective for text generation in tutoring context |
| Video calls | Daily.co | Easy integration, reliable WebRTC infrastructure |
| Payments | Stripe | Industry standard, comprehensive API, subscription support |
| Deployment | AWS Lambda | Serverless, auto-scaling, cost-effective for variable traffic |

## File Tree Plan
```
workspace/
├── .atoms/                    # Project context files
│   ├── ATOMS.md
│   ├── PROGRESS.md
│   └── ARCHITECTURE.md
├── .wiki.md                   # Project wiki/summary
├── start_app_v2.sh            # Application start script
└── app/
    ├── frontend/
    │   ├── package.json
    │   ├── vite.config.ts
    │   ├── index.html
    │   ├── public/
    │   └── src/
    │       ├── App.tsx         # Router configuration
    │       ├── main.tsx        # Entry point
    │       ├── lib/            # API client, config, utilities
    │       ├── components/     # Reusable UI components
    │       ├── contexts/       # React contexts (auth, etc.)
    │       ├── hooks/          # Custom React hooks
    │       └── pages/          # Page components
    │           ├── LandingPage.tsx
    │           ├── PricingPage.tsx
    │           ├── PaymentSuccess.tsx
    │           ├── Dashboard.tsx
    │           ├── BookingPage.tsx
    │           ├── AILearningRoom.tsx
    │           ├── MatchingWaitingRoom.tsx
    │           ├── PeerLearningRoom.tsx
    │           ├── AuthCallback.tsx
    │           └── NotFound.tsx
    └── backend/
        ├── main.py             # FastAPI app entry
        ├── lambda_handler.py   # AWS Lambda handler
        ├── core/               # Configuration
        ├── models/             # SQLAlchemy models
        ├── routers/            # API route handlers
        ├── services/           # Business logic
        ├── schemas/            # Pydantic schemas
        ├── dependencies/       # Dependency injection
        ├── middlewares/        # Custom middleware
        ├── utils/              # Utility functions
        ├── alembic/            # Database migrations
        └── mock_data/          # Seed data (topics.json)
```

## Implementation Guide
1. **Auth Flow**: Users sign up/login via Atoms Cloud SDK → backend validates → session created
2. **Booking Flow**: Dashboard → BookingPage (4-step wizard: topic → mode → date/time → confirm) → backend creates booking
3. **AI Session Flow**: Dashboard → AILearningRoom → chat messages sent to backend → DeepSeek generates responses → Web Speech API reads aloud with British voice
4. **Peer Session Flow**: Dashboard → BookingPage (peer mode) → MatchingWaitingRoom → backend matches users → PeerLearningRoom (Daily.co video)
5. **Payment Flow**: LandingPage/PricingPage → Stripe checkout → PaymentSuccess confirmation
6. **Voice Implementation**: British female voice selected from `speechSynthesis.getVoices()`, text chunked for reliability, user-triggered to avoid browser autoplay blocking