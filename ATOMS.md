# Project Context

## Project Overview
EnglishPals is an interactive English learning platform for children. It features an AI tutor named "Buddy" with a British female voice, a booking system for 30-minute learning sessions, peer matching for collaborative learning, and a professional landing page with Stripe payment integration. The platform supports solo AI tutoring and peer-to-peer video learning sessions.

## Key Decisions
| Date | Decision | By | Rationale |
|------|----------|-----|-----------|
| 2025-10-23 | Initial project setup with React + FastAPI | Team | Modern full-stack architecture for interactive learning platform |
| 2026-02-10 | Added AI tutor voice features using Web Speech API | Alex | Browser-native TTS for cost-effective voice interaction |
| 2026-02-10 | Used DeepSeek v3.2 for AI tutor backend | Alex | Cost-effective text generation for children's English tutoring |
| 2026-02-17 | Added real-time profanity filter | Alex | Child safety requirement for chat interactions |
| 2026-02-21 | Added landing page with Stripe payment integration | Alex | Monetization and professional presentation |
| 2026-02-21 | Implemented British female voice selection for Buddy | Alex | User requested British accent for the AI tutor |
| 2026-04-17 | Added 5 new discussion topics (Sports, Art, Football, Books, Science) | Alex | Expand engagement options for young learners |
| 2026-04-17 | Fixed voice reliability with chunked speech and user-triggered audio | Alex | Browsers block auto-playing audio; chunked speech prevents Chrome cutoff |

## Constraints
- **Color Scheme**: Kid-friendly, vibrant colors with purple/blue primary palette
- **Typography**: Clear, readable fonts suitable for children
- **Voice**: British female voice (Web Speech API) with natural intonation, chunked for reliability
- **Safety**: Real-time profanity filter on all chat messages
- **Auth**: Uses Atoms Cloud authentication (kid-friendly login/signup)
- **Backend**: FastAPI on AWS Lambda with PostgreSQL database
- **Payments**: Stripe integration for subscription plans
- **Video**: Daily.co for peer learning video calls