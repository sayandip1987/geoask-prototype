# GeoAsk, an AI-first astrology guidance app

> ### What this repository is
>
> A product-definition package, not a shipped app: strategy memo, UX spec, brand
> book, and a clickable single-file prototype you can open in a browser. There is
> no backend and no astrology engine behind it. The prototype runs on scripted
> content so the flow and the copy can be reviewed before anything is built.
>
> Open [`index.html`](index.html) directly; it needs no build step and no server.

**Ancient wisdom. AI fast.** A pivot strategy, brand system and interactive
prototype for an AI-first astrology and life-guidance app aimed at India's Gen Z
and AI-native audience.

[Live prototype](https://geoask-prototype.vercel.app) · [Brand system](#brand-system) · [Strategy](#strategy) · [UX spec](#ux-spec)

Status: pre-launch design and strategy phase. Nothing here is built. Licensed
CC BY 4.0; see [LICENSE](LICENSE).

## TL;DR

GeoAsk was originally built as a horizontal marketplace of human experts: astrologers, relationship coaches, career counsellors. It ran into the two-sided-marketplace cold-start problem. It could not acquire enough quality expert supply at unit economics that worked against incumbents like AstroTalk (1.5M transacting users, ₹100 Cr profit FY24; third-party figures, **[source needed]**).

This repository documents the pivot to an AI-first model, informed by Melooha (₹12 Cr ARR, ROAS 4, LTV ₹6,111 across 190 countries; third-party figures, **[source needed]**). It contains a category strategy, pricing model, brand system, and a clickable end-to-end MVP prototype covering 27 screens, from the chart reveal through paywall, payment flow, FTUE and the Day-14 compatibility unlock.

## The strategic problem

| Constraint | Why it kills the marketplace thesis |
|---|---|
| Top astrologer supply | Locked into AstroTalk / InstaAstro at 50–70% revenue share |
| Cross-vertical supply (career, relationships) | No habitual "destination" yet; demand too niche to fund acquisition |
| Marketplace LTV defection | Repeat users go direct to the expert once trust forms, so LTV doesn't accrue to the platform |
| Cold-start tax | Three categories at launch means three cold-starts in parallel |

**The bet:** make AI the default expert, position human experts as the premium tier, and ladder users from astrology to relationships to career through earned in-app unlocks rather than paid acquisition.

## The solution architecture

```
ACQUISITION              ACTIVATION              MONETISATION                RETENTION + EXPANSION
─────────────────        ─────────────────       ─────────────────           ─────────────────
"Real horoscope          Birth chart-first       Free → ₹49 credit pack      Daily cosmic update
in 60 seconds"           (no signup wall)        → ₹149 popular pack         Day 14: Compatibility unlock
                                                 → ₹299/mo Cosmic Pass       Day 30: Career window unlock
4 acquisition            Wow moment in <90s      → ₹999 human-expert         Month 4–6: Human experts
personas                 then signup ask         session (Month 4–6)         launch as premium
```

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The clickable hi-fi prototype (27 screens, vanilla JS + CSS, no build step) |
| `GeoAsk_Strategy_Memo.docx` | Pivot strategy, category recommendation, Melooha unit economics triangulation, pricing model, GTM, creative critique, UX recommendations, 90-day plan |
| `GeoAsk_Brand_Book.docx` | Positioning, voice, four brand pillars, persona framework, full visual system (palette, type, iconography), channel playbooks, crisis guardrails |
| `GeoAsk_MVP_UX_Spec.docx` | Screen-by-screen build spec: locked copy, interactions, edge cases, analytics events, success metrics |

## Live prototype, what to click through

Open `index.html` in any modern browser. No build, no dependencies, no server needed. Use ←/→ arrow keys, the side-nav, or tap elements in the phone to walk the journey.

27 screens in 9 groups:

1. **Splash** (1 screen). Animated GeoAsk wordmark, orbiting planet system, social proof (4.8★ · 100k+ users, placeholder copy in the prototype: there is no backend and no user base behind those numbers)
2. **Onboarding** (4 screens). Birth date, then time with an "I'm not sure" escape hatch, then place (geocoded), then animated chart generation
3. **The wow moment** (1 screen). Birth chart draws line-by-line, 3 personalised insights fade in: your sign, this year, today's vibe
4. **Signup + OTP** (2 screens). Phone-first, social fallback, referral code entry that gives ₹100 wallet credits
5. **FTUE** (3 screens). Welcome celebration, notifications permission with live preview, daily update time picker
6. **Core app** (4 screens). Home with Vibe Check, streak badge, Daily Cosmic Update and starter prompts; AI chat empty state; streaming AI conversation with verdict-first replies and remedy cards; My Birth Chart
7. **Profile and sub-screens** (4 screens). Profile home, Family Pack, My Moments (saved readings), Billing and Cosmic Wallet with signup/referral/promo breakdown
8. **Monetisation** (5 screens). Paywall with credit packs and Cosmic Pass, payment method picker (UPI/Cards/Wallets/Netbanking), UPI checkout, processing, purchase confirmation with confetti
9. **Phase-2 unlock** (3 screens). Day 14 compatibility unlock hero, add a match, compatibility result with animated score ring and remedy card

## Interaction patterns and where they come from

| Pattern | Why it's here |
|---|---|
| Streaming AI text, token-by-token with a blinking cursor | Signals that the model is generating rather than replaying a scripted chatbot |
| Vibe Check, a 5-mood selector on home | Native Gen Z input, and it feeds AI tone for the day |
| Streak badge with floating flame | Retention pattern in the Duolingo lineage |
| Confetti on first paid purchase | Celebration pattern in the Cash App and Robinhood lineage |
| Birth chart draws line-by-line | SVG `stroke-dashoffset` animation. Earns the 5-second reveal before the signup wall |
| Animated score ring, counts 0 to 75 | RAF-driven easing, synced with circumference fill |
| Instrument Serif italic accents | One italicised word inside otherwise geometric headlines. Neither AstroTalk nor Melooha use this |
| Glassmorphism on cards | Blur-backdrop surfaces |
| Pulse-glow CTAs | Draws attention without flashing |

## Brand system

### Differentiation from category incumbents

| Lens | AstroTalk | Melooha | GeoAsk (ours) |
|---|---|---|---|
| Model | Per-minute human marketplace | AI-first (reports) | AI-first (chat-led) + human-as-premium |
| Primary | Hot orange-red `#F47216` | Pink-magenta + cosmic black | Saffron `#E8780C` |
| Surface | White/yellow, photo-heavy | Dark cosmic | Parchment cream `#FFF6E8` (70%+ of surfaces) |
| Imagery | Astrologer photos, zodiac wheels | Photoreal solar systems | Minimal line-art, ✦ glyph only |
| Typography | Geometric sans | Modern sans | Inter + Instrument Serif italic accent |
| Brand line | "Talk to an astrologer" | "World's Most Accurate Astrology Engine" | "Ancient wisdom. AI fast." |

### Differentiation choices

Four choices made so the app is recognisable at a glance in a category that mostly looks alike. They are recognisability bets rather than defensibility: any of them can be copied.

1. **Parchment surface dominance.** 70%+ of in-app surfaces use warm cream. Neither competitor owns this colour territory.
2. **Instrument Serif italic typography.** One italicised word per display headline, which no one else in the category uses.
3. **The ✦ four-point star.** A signature glyph used as bullet, badge and brand mark. No zodiac symbols, ever.
4. **AI-native interaction patterns.** Streaming text, vibe check, streak, confetti, animated score ring. Reads as a modern AI product rather than an astrology chatbot.

### Full palette

| Role | Hex | Use |
|---|---|---|
| Saffron (primary) | `#E8780C` | CTAs, brand mark, key moments |
| Midnight | `#0B0F2A` | Cosmic gradients, hero / ritual surfaces |
| Cosmos | `#2E1A5C` | Gradient companion to Midnight |
| Parchment | `#FFF6E8` | Default app background, the differentiator |
| Lavender 300 / 600 / 900 | `#C4B5FD` / `#7C3AED` / `#4C1D95` | Compatibility surfaces only, to distance from category-default pink |
| Forest green | `#166534` | Favourable transits / success |
| Amber | `#B45309` | Cautious transits. Never red, and no fear-mongering |

## Strategy

### Category strategy

Recommendation: launch with astrology only, and ladder users into relationships and career through Day-14 and Day-30 in-app unlocks rather than co-launching three categories.

Why: it concentrates paid spend on one keyword cluster, which means faster ROAS learning, cheaper CPI and a more memorable brand. A three-category launch dilutes both acquisition spend and brand clarity.

### Pricing

| Tier | Price | Anchors against |
|---|---|---|
| Free | ₹0 | 5 free questions/day, daily cosmic update, 1 compatibility check/week |
| Starter pack | ₹49 | First-purchase impulse trigger |
| Popular pack | ₹149 | Default-highlighted ARPPU lifter |
| Power pack | ₹499 | Bulk discount for heavy users |
| Cosmic Pass | ₹299/mo | Power-user / LTV play (₹2,499/yr saves 30%) |
| Human Expert | ₹499/₹999/₹1,999 | Month 4+ launch; AstroTalk per-minute = ₹450–₹3,000 for 30 min |

### Melooha unit economics (triangulated from disclosed data)

| Metric | Value | Method |
|---|---|---|
| Implied CAC | ₹1,500–1,800 | LTV / ROAS = ₹6,111 / 4 |
| LTV (actual, Year 1) | ₹6,111 | Disclosed; beat ₹5K plan inside 12 months |
| LTV / CAC | ~4.0x | Industry benchmark = 3x |
| Payback period | 3–4 months | Implied from ROAS 4 with front-loaded revenue |
| Monthly paying adds | ~7,200 | 50,960 / 7 months (Apr–Oct FY26) |
| Channel mix | 80 / 10 / 10 | Meta+Google+Apple / DSP / Influencers |

GeoAsk CAC ceiling Year 1: ₹900–1,200, assuming 60 to 70% of Melooha's LTV in cohort one. That targets about 50K paying customers in Year 1 on a roughly ₹6 Cr marketing budget, which is fundable on a Pre-Seed or Seed round.

## UX spec

The spec covers all 27 screens, and for each one:

- Purpose statement
- Layout and element list
- Locked-down final copy in designer-pullable table format
- Interactions
- Edge cases, including crisis-signal detection for self-harm and abuse
- Success metrics with specific thresholds
- Engineering notes for non-obvious implementation

Cross-cutting concerns: accessibility (44pt touch targets, AA contrast, voice input), language strategy (English and Hindi at Day 1, vernacular from Month 2), performance budgets (chat first-token ≤ 800ms, chart generation perceived 2.5–3s, cold launch ≤ 1.2s), privacy and DPDP compliance, and a notification strategy with a hard one-per-day cap.

## Tech and build notes

**Prototype:** single-file `index.html`. Vanilla JS, CSS variables for the design system, inline SVG for charts and brand glyphs. No framework, no build step, no dependencies. It opens in any browser and deploys anywhere static.

**Production stack (recommended):**

- React Native + Expo for the consumer app, cross-platform iOS and Android
- Node + a Python ephemeris library (Swiss Ephemeris / pyswisseph) for the chart engine. Rules-based, never LLM-only, so the chart facts cannot be hallucinated
- OpenAI or Anthropic Claude for the natural-language wrapper around those chart facts
- Razorpay for payments, UPI primary, which is about 80% of Indian digital payments
- FCM + APNs for push notifications
- AppsFlyer / Apphud for attribution, wired before any Meta spend, feeding paid-purchase events rather than app_open

## Status

Pre-launch design and strategy phase. Ready to enter Phase 1 build:

- Strategy ✔
- Brand book ✔
- UX spec ✔
- Interactive prototype ✔
- Backend chart engine, next
- AI prompt scaffolds per category, next
- 90-day GTM plan from the memo, next

## Author

Sayandip Bagchi · Product strategy, brand and UX

## License

CC BY 4.0. See [LICENSE](LICENSE). Original brand assets (the GeoAsk wordmark, mark and palette decisions) remain conceptual property of the original creators.
