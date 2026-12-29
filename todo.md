# EnglishPals - Professional Landing Page + Pricing with Stripe

## Design Guidelines

### Design References
- **Duolingo.com**: Playful yet professional, bright colors, engaging illustrations
- **Cambly.com**: Clean pricing layout, trust signals
- **Style**: Modern, Friendly, Professional Education Platform

### Color Palette
- Primary: #7C3AED (Purple - brand color, CTAs)
- Secondary: #14B8A6 (Teal - accent, highlights)
- Accent: #F59E0B (Amber - stars, badges)
- Background: #FFFBEB (Warm cream) → #FFF7ED (Light orange)
- Dark: #1E1B4B (Deep indigo - text, footer)
- Card BG: #FFFFFF (White)
- Success: #10B981 (Green)

### Typography
- Font: Nunito (already loaded)
- H1: 800 weight, 48-56px
- H2: 700 weight, 36px
- H3: 700 weight, 24px
- Body: 400 weight, 16px
- CTA: 700 weight, 18px

### Key Component Styles
- Buttons: Rounded-full, bold, shadow-lg, hover scale
- Cards: Rounded-3xl, shadow-xl, hover lift effect
- Sections: 80-100px vertical padding
- Pricing cards: Center card (Premium) highlighted with scale and border

### Images to Generate
1. **hero-kids-learning.jpg** — Happy diverse children learning English together with a friendly robot tutor, colorful classroom, bright and cheerful atmosphere (Style: cartoon/illustration, vibrant colors)
2. **feature-ai-tutor.jpg** — Friendly cartoon robot teacher with a British flag, holding a book, warm smile, purple and teal colors (Style: cartoon, kid-friendly)
3. **feature-voice.jpg** — Child speaking into a microphone with colorful sound waves, fun learning environment (Style: cartoon/illustration)
4. **feature-safety.jpg** — Shield icon protecting a happy child on a computer, safe learning environment (Style: cartoon/illustration)
5. **testimonial-bg.jpg** — Soft gradient background with subtle stars and books pattern, warm educational feel (Style: minimalist, abstract)

---

## Development Tasks

### Files to Create/Modify (max 8 files):

1. **todo.md** — This file (done)
2. **src/pages/LandingPage.tsx** — Professional landing page with hero, features, how it works, testimonials, and footer
3. **src/pages/PricingPage.tsx** — Pricing tiers (Free, Basic £9.99/mo, Premium £19.99/mo) with Stripe checkout
4. **src/pages/PaymentSuccess.tsx** — Payment success/verification page
5. **backend/routers/payments.py** — Stripe payment routes (create session + verify)
6. **src/App.tsx** — Update routes (landing page as /, dashboard as /dashboard)
7. **src/lib/api.ts** — Add subscription interfaces
8. **index.html** — Already done, title is good

### Payment Flow:
1. User clicks "Subscribe" on pricing page
2. Frontend calls backend `/api/v1/payment/create_payment_session`
3. Backend creates Stripe checkout session (supports card + Google Pay + Apple Pay)
4. User redirected to Stripe checkout
5. On success, redirected to `/payment-success?session_id=xxx`
6. Frontend calls `/api/v1/payment/verify_payment` to confirm

### Navigation:
- `/` → Landing Page (public)
- `/pricing` → Pricing Page (public)
- `/payment-success` → Payment Success
- `/dashboard` → Dashboard (existing, requires login)
- All other existing routes stay the same