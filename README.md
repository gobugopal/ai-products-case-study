# Two Production AI Products, One Platform Approach

**Astro Guru+ and PoojasGuru+ — Tamil–English AI advisory apps**

By **Gobu Gopal** · Product designer & builder · Bangalore, India
[LinkedIn](https://www.linkedin.com/in/gobugopal) · [Behance](https://www.behance.net/gobug) · [Astro Guru+ on Google Play](https://play.google.com/store/apps/details?id=com.astroguruplus.official)

> This repository documents the product thinking, architecture and AI design decisions behind two apps I designed and built using AI-assisted development and no-code/low-code tools. I own the product design, architecture decisions, prompts, guardrails, testing and release. The production source code is private.

---

## The problem

Guidance in astrology, temples and traditional remedies is personal, trust-heavy and usually delivered in English-first, generic apps. Human experts are costly and unevenly available. Generic chatbots invent facts and make promises they cannot keep, which is a real risk in a faith-sensitive domain.

## The approach

I built two domain-specific advisory apps on one repeatable architecture. Each AI service is configured separately for model, output cap, free-question limit and sampling, so a new module ships quickly and costs stay predictable.

```mermaid
flowchart LR
    A[Flutter app] --> B[Firebase Cloud Functions]
    B --> C[Claude API]
    B --> D[(Firestore)]
    B --> E[Google Play Billing verification]
    D --> F[Charts, conversations, wallet, bookings]
    C --> B
```

---

## Astro Guru+ — AI consultation platform

- **Agent, not chatbot.** A Claude tool-calling agent with a Firestore conversation state machine and streaming replies, grounded in the user's saved birth chart. Five AI services: astrology, numerology, tarot, gemology and vastu.
- **Deterministic + LLM hybrid.** Panchangam, compatibility matching and numerology are computed in code and checked against reference almanacs. The model explains the result instead of inventing it.
- **Two-sided marketplace.** AI answers instantly. Human experts take booked consultations through in-app chat, a role-based dashboard, reviews and payouts.

## PoojasGuru+ — devotional services app

- **Two service paths.** Self-guided remedies paid in credits, or a booked Panditji service with a 7-step booking flow and per-booking custom quotes. 21 life concerns are organised into 4 groups, with a free preview and a paid unlock.
- **Curated, verified content.** A 471-temple dataset with timings, visiting guides and map directions, under a rule of no invented temple facts.
- **Governed AI guide.** The Claude-based guide never teaches ritual procedures, never guarantees outcomes and never uses fear language. Locked content stays hidden from the model.

---

## Shared design principles

| Principle | How it shows up |
|---|---|
| **Cost as a design constraint** | Claude Haiku per service, capped output tokens, prompt caching, and per-question cost modelled against credit pricing |
| **Trust and safety** | Prompts hardened against misuse and social engineering, private-by-default birth data, secrets kept out of the client, role-based access, refund-abuse controls and account deletion |
| **Inclusive by design** | Tamil and English throughout; PoojasGuru+ built to WCAG 2.1 AA with 200% text scaling and screen-reader labels |

## What I learned

1. **Unit economics decide the product.** Model choice, output caps and caching mattered as much as the interface.
2. **In sensitive domains, AI behaviour must be designed.** Explicit rules on what the model will not say build more trust than extra features.
3. **Deterministic code plus an LLM is more trustworthy than an LLM alone.**

## What's next

A proactive agent layer for Astro Guru+ (daily insights, a router agent, expert suggestions), voice notes using separate speech-to-text and text-to-speech services alongside Claude, and completing the devotional redesign of PoojasGuru+.

---

## Tech stack

No-code/low-code platform · AI-assisted development · Flutter · Firebase (Cloud Functions, Firestore, Auth, Secret Manager) · Anthropic Claude API · Google Play Billing

## Contact

**Gobu Gopal** — AI product builder & designer
[LinkedIn](https://www.linkedin.com/in/gobugopal) · gobu@ymail.com
