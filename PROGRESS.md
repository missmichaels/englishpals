# Requirements & Progress

## Requirements Overview
Build an interactive English learning platform for children featuring:
- AI tutor "Buddy" with British female voice
- Booking system for 30-minute sessions (solo AI or peer matching)
- Real-time chat with profanity filtering
- Peer learning with video calls
- Professional landing page with pricing and Stripe payments
- Multiple discussion topics for engagement

## User Stories
- As a child, I can sign up and log in to access the learning platform
- As a child, I can book a 30-minute English session with AI tutor Buddy
- As a child, I can chat with Buddy who speaks with a British accent
- As a child, I can choose from various discussion topics (Sports, Art, Football, Books, Science, etc.)
- As a child, I can be matched with a peer for collaborative learning via video
- As a parent, I can view pricing plans and subscribe via Stripe
- As a parent, I can see a professional landing page explaining the platform

## Task Breakdown
- [x] Initial project setup (frontend + backend)
- [x] User authentication (kid-friendly login/signup)
- [x] Dashboard with booking cards and AI tutor card
- [x] Booking system (4-step wizard)
- [x] AI Learning Room with chat interface
- [x] AI tutor voice (British female, Web Speech API)
- [x] Real-time profanity filter
- [x] Matching waiting room with animations
- [x] Peer learning room with video interface
- [x] Professional landing page
- [x] Pricing page with subscription plans
- [x] Stripe payment integration
- [x] Payment success page
- [x] Custom 404 page
- [x] Voice reliability fixes (chunked speech, user-triggered audio)
- [x] New discussion topics (Sports, Art, Football, Books, Science)

## Progress Log
- 2025-10-23: Project repository initialized with .gitignore and .gitattributes
- 2026-02-10: Initial project setup complete — frontend (React/TypeScript/Shadcn-UI) and backend (FastAPI) scaffolded
- 2026-02-10: AI tutor voice features added with clickable AI tutor card on dashboard
- 2026-02-17: Real-time profanity filter implemented for child safety
- 2026-02-21: Landing page, pricing page, and Stripe payment integration completed
- 2026-02-21: British female voice selection and natural intonation enhancements for Buddy
- 2026-02-24: App publishing link updated and accessibility issue noted
- 2026-04-17: Added 5 new discussion topics (Sports, Art, Football, Books, Science) to database
- 2026-04-17: Fixed Buddy's voice reliability — chunked speech, user-triggered audio, keep-alive mechanism