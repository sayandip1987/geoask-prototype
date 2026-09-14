# GeoAsk — AI-First Astrology Guidance App

> ### What this repository is
>
> A product-definition package, not a shipped app: strategy memo, UX spec, brand
> book, and a clickable single-file prototype you can open in a browser. There is
> no backend and no astrology engine behind it — the prototype runs on scripted
> content so the flow and the copy can be reviewed before anything is built.
>
> Open [`index.html`](index.html) directly; it needs no build step and no server.


> **Ancient wisdom. AI fast.** A pivot-strategy + brand + interactive prototype for an AI-first astrology and life-guidance app built for India's Gen Z and AI-native audience.

**🔗 [Live Prototype Demo](https://geoask-prototype.vercel.app)** &nbsp;·&nbsp; **🎨 [Brand Book](#brand-system)** &nbsp;·&nbsp; **📊 [Strategy Memo](#strategy)** &nbsp;·&nbsp; **🛠 [UX Handoff Spec](#ux-spec)**

---

## TL;DR

GeoAsk was originally built as a horizontal marketplace of human experts (astrologers, relationship coaches, career counsellors). It ran into the classic two-sided-marketplace cold-start problem: it could not acquire enough quality expert supply at unit economics that worked against incumbents like AstroTalk (1.5M transacting users, ₹100 Cr profit FY24).

This repository documents the pivot to an **AI-first model**, inspired by Melooha (₹12 Cr ARR, ROAS 4, LTV ₹6,111 across 190 countries). It contains a complete category strategy, pricing model, brand system, and a clickable end-to-end MVP prototype covering 27 screens — from the wow-moment chart reveal through paywall, payment flow, FTUE, and Day-14 compatibility unlock.

---

## The strategic problem

| Constraint | Why it kills the marketplace thesis |
|---|---|
| Top astrologer supply | Locked into AstroTalk / InstaAstro at 50–70% revenue share |
| Cross-vertical supply (career, relationships) | No habitual "destination" yet; demand too niche to fund acquisition |
| Marketplace LTV defection | Repeat users go direct to the expert once trust forms — LTV doesn't accrue to platform |
| Cold-start tax | Three categories at launch = three cold-starts in parallel |

**The bet:** make AI the default expert, position human experts as the premium tier, and ladder users from astrology → relationships → career through earned in-app unlocks rather than paid acquisition.

---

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

---

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The clickable hi-fi prototype (27 screens, vanilla JS + CSS, no build step) |
| `GeoAsk_Strategy_Memo.docx` | Pivot strategy, category recommendation, Melooha unit economics triangulation, pricing model, GTM, creative critique, UX recommendations, 90-day plan |
| `GeoAsk_Brand_Book.docx` | Positioning, voice, four brand pillars, persona framework, full visual system (palette, type, iconography), channel playbooks, crisis guardrails |
| `GeoAsk_MVP_UX_Spec.docx` | Screen-by-screen build spec — locked copy, interactions, edge cases, analytics events, success metrics |

---

## Live Prototype — what to click through

Open `index.html` in any modern browser. No build, no dependencies, no server needed. Use ←/→ arrow keys, the side-nav, or tap elements in the phone to walk the journey.

**27 screens across 6 acts:**

1. **Splash** — animated GeoAsk wordmark, orbiting planet system, social proof (4.8★ · 100k+ users)
2. **Onboarding** (4 screens) — Birth date → Time (with "I'm not sure" escape hatch) → Place (geocoded) → Animated chart generation
3. **The Wow Moment** — Birth chart draws line-by-line, 3 personalised insights fade in (your sign, this year, today's vibe)
4. **Signup + OTP** — Phone-first, social fallback, **referral code entry (gives ₹100 wallet credits)**
5. **FTUE** (3 screens) — Welcome celebration → Notifications permission (with live preview) → Daily update time picker
6. **Core App** (4 screens) — Home with Vibe Check + streak badge + Daily Cosmic Update + starter prompts → AI Chat empty state → **Streaming AI conversation with verdict-first replies and remedy cards** → My Birth Chart
7. **Profile + Sub-screens** (4 screens) — Profile home → Family Pack → My Moments (saved readings) → Billing + Cosmic Wallet (signup/referral/promo breakdown)
8. **Monetisation** (5 screens) — Paywall (credit packs + Cosmic Pass) → Payment Method picker (UPI/Cards/Wallets/Netbanking) → UPI Checkout → Processing → **Purchase confirmation with confetti**
9. **Phase-2 Unlock** (3 screens) — Day 14 compatibility unlock hero → Add a match → Compatibility result with animated score ring + remedy card

---

## Hi-fi delight engineering

| Pattern | Why it's here |
|---|---|
| **Streaming AI text** (token-by-token with blinking cursor) | The universal AI-native signal — proves "real AI, not scripted chatbot" |
| **Vibe Check** (5-mood selector on home) | Native Gen Z input, feeds AI tone for the day |
| **Streak badge with floating flame** | Duolingo-lineage retention pattern |
| **Confetti on first paid purchase** | Cash App / Robinhood celebration lineage |
| **Birth chart draws line-by-line** | SVG `stroke-dashoffset` animation. Earns the 5-second wow before signup wall |
| **Animated score ring (counts 0 → 75)** | RAF-driven easing, synced with circumference fill |
| **Instrument Serif italic accents** | One italicised word inside otherwise geometric headlines — typographic differentiation that neither AstroTalk nor Melooha use |
| **Glassmorphism on cards** | Modern, blur-backdrop surfaces |
| **Pulse-glow CTAs** | Subtle attention drawn without flashing |

---

## Brand System

### Strategic differentiation from category incumbents

| Lens | AstroTalk | Melooha | **GeoAsk (ours)** |
|---|---|---|---|
| Model | Per-minute human marketplace | AI-first (reports) | **AI-first (chat-led) + human-as-premium** |
| Primary | Hot orange-red `#F47216` | Pink-magenta + cosmic black | **Saffron `#E8780C`** |
| Surface | White/yellow, photo-heavy | Dark cosmic | **Parchment cream `#FFF6E8` (70%+ of surfaces)** |
| Imagery | Astrologer photos, zodiac wheels | Photoreal solar systems | **Minimal line-art, ✦ glyph only** |
| Typography | Geometric sans | Modern sans | **Inter + Instrument Serif italic accent** |
| Brand line | "Talk to an astrologer" | "World's Most Accurate Astrology Engine" | **"Ancient wisdom. AI fast."** |

### The four moats (what makes the brand defensible)

1. **Parchment surface dominance** — 70%+ of in-app surfaces use warm cream. Neither competitor owns this colour territory.
2. **Instrument Serif italic typography** — one italicised word per display headline. Unique typographic voice in the category.
3. **The ✦ four-point star** — a signature glyph used everywhere (bullet, badge, brand mark). No zodiac symbols, ever.
4. **AI-native interaction patterns** — streaming text, vibe check, streak, confetti, animated score ring. Reads as "modern AI product," not "astrology chatbot."

### Full palette

| Role | Hex | Use |
|---|---|---|
| Saffron (primary) | `#E8780C` | CTAs, brand mark, key moments |
| Midnight | `#0B0F2A` | Cosmic gradients, hero / ritual surfaces |
| Cosmos | `#2E1A5C` | Gradient companion to Midnight |
| Parchment | `#FFF6E8` | Default app background — *the differentiator* |
| Lavender 300 / 600 / 900 | `#C4B5FD` / `#7C3AED` / `#4C1D95` | Compatibility surfaces only — distances from category-default pink |
| Forest green | `#166534` | Favourable transits / success |
| Amber | `#B45309` | Cautious transits — *never red*, no fear-mongering |

---

## Strategy

### Category strategy

Recommendation: **launch with astrology only**, ladder users into relationships and career through Day-14 and Day-30 in-app unlocks rather than co-launching three categories.

**Why:** concentrates paid spend on one keyword cluster → faster ROAS learning → cheaper CPI → memorable brand. Three-category launch dilutes acquisition spend and brand clarity.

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

**GeoAsk CAC ceiling Year 1:** ₹900–1,200 (assuming 60–70% of Melooha's LTV in cohort one). Targets ~50K paying customers in Year 1 on a ~₹6 Cr marketing budget — fundable on a Pre-Seed / Seed round.

---

## UX Spec

The spec covers all 27 screens with for each:
- Purpose statement
- Layout + element list
- Locked-down final copy (designer-pullable table format)
- Interactions
- Edge cases (including crisis-signal detection for self-harm / abuse)
- Success metrics with specific thresholds
- Engineering notes for non-obvious implementation

**Cross-cutting concerns:** accessibility (44pt touch targets, AA contrast, voice input), language strategy (English+Hindi Day 1, vernacular Month 2+), performance budgets (chat first-token ≤ 800ms, chart generation perceived 2.5–3s, cold launch ≤ 1.2s), privacy + DPDP compliance, and a notification strategy with a hard one-per-day cap.

---

## Tech / Build notes

**Prototype:** single-file `index.html`. Vanilla JS, CSS variables for the design system, inline SVG for charts and brand glyphs. No framework, no build step, no dependencies — opens in any browser, deploys anywhere static.

**Production stack (recommended):**
- React Native + Expo for the consumer app (cross-platform iOS/Android)
- Node + Python ephemeris library (Swiss Ephemeris / pyswisseph) for the chart engine — rules-based, never LLM-only, to eliminate astrological hallucinations
- OpenAI / Anthropic Claude for the natural-language wrapper around chart facts
- Razorpay for payments (UPI primary, ~80% of Indian digital payments)
- FCM + APNs for push notifications
- AppsFlyer / Apphud for attribution (must wire BEFORE Meta spend — feed paid-purchase events, not app_open)

---

## Status

Pre-launch design + strategy phase. The product is ready to enter Phase 1 build:
- Strategy ✔
- Brand book ✔
- UX spec ✔
- Interactive prototype ✔
- Backend chart engine — *next*
- AI prompt scaffolds (per category) — *next*
- 90-day GTM plan from the memo — *next*

---

## Author

Sayandip Bagchi · Product strategy, brand, and UX

Built end-to-end as a CMO-grade case study for an AI-first consumer product pivot in India — covering strategic pivot, brand differentiation, pricing modelling, competitive financial triangulation, and a high-fidelity interactive prototype with hi-fi delight engineering aimed at Gen Z / AI-native audiences.

---

## License

MIT — feel free to study, fork, and learn from the architecture. Original brand assets (GeoAsk wordmark, mark, palette decisions) remain conceptual property of the original creators.
