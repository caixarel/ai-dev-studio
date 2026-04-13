# Bruno Godinho — AI Feature Studio
> Project notes & reference doc  
> Last updated: April 2026

---

## The Big Picture

You're a full-stack developer building a **productized service for agencies** as a new income stream alongside Lingo Practice. The job market for devs is shifting — this is your hedge.

**Core positioning:** You build AI features, automations, and web apps for digital agencies who don't have the dev skills to do it themselves. Fixed price, fully async, no meetings.

**Target customer:** Digital and marketing agencies who are being asked by their clients for AI-powered features but don't have the devs to build them.

**Your unfair advantage:** You've already shipped a full AI-powered app (Lingo Practice) solo — that's real proof of work most competitors don't have.

---

## The Services

| Service | Price | Timeline |
|---|---|---|
| AI Feature Dev | from €2,500 | 1–2 weeks |
| Automation Build | from €800 | 3–5 days |
| Client Portal | €1,800 setup + €300/mo | 2–3 weeks |
| SaaS MVP | from €4,500 | 3–4 weeks |

**Start with AI Feature Dev** — it's the highest demand, matches your skills best, and Lingo Practice is your proof of concept.

---

## How the Service Works (Client Journey)

```
Landing page → Intake form → You get email alert → You reply with scope
→ Client pays 50% via Stripe → You build → Deliver via Loom + GitHub → Client pays 50%
```

**Key principle:** Everything is async. No discovery calls, no status meetings, no scope creep. The intake form does the discovery work for you.

### Intake form questions
1. Which service? (multiple choice)
2. Agency name
3. Contact email
4. Describe what needs to be built
5. Who is the end user and what problem does it solve?
6. Existing systems to connect to (optional)
7. Desired timeline (ASAP / Flexible / Planning ahead)
8. Budget range (€800–2k / €2k–5k / €5k+)

---

## The Website

**Domain:** bgodinho.com (to be purchased)  
**Hosting:** Vercel (free plan, drag & drop deploy)  
**Files:**
- `landing-page.html` — main landing page
- `start.html` — multi-step intake form
- `checklist.html` — your personal setup checklist (not public)

**Form backend:** Formspree — `https://formspree.io/f/xrergydn`  
Submissions go straight to your email. No backend needed.

### Design direction
- Dark hacker aesthetic — near-black background `#080808`
- Neon green accent `#00ff88` + cyan `#00e5ff`
- Fonts: Bebas Neue (display) + Space Mono (mono) + DM Sans (body)
- Grid background on hero, noise texture overlay, crosshair cursor

---

## Tech Stack (Lingo Practice — proof of work)

- **Frontend:** Expo / React Native (TypeScript)
- **Backend:** Firebase + Cloud Functions
- **AI:** Claude API (Anthropic)
- **Payments:** Stripe

---

## Tools & Accounts to Set Up

### Must have before first client
| Tool | Purpose | Cost | Link |
|---|---|---|---|
| Vercel | Host the website | Free | vercel.com |
| Formspree | Receive form submissions | Free | formspree.io |
| Porkbun | Buy bgodinho.com | ~€10/yr | porkbun.com |
| Stripe | Accept payments, send invoices | Free + % fee | stripe.com |

### For async client work
| Tool | Purpose | Cost |
|---|---|---|
| Slack | Client communication (one channel per client) | Free |
| Loom | Video walkthroughs instead of calls | Free |
| Notion | Project tracking board, share with client | Free |
| GitHub | Code delivery + handover | Free |

### Stripe setup
- Create one **Payment Link** per service at the 50% deposit price:
  - AI Feature: €1,250
  - Automation: €400
  - Client Portal: €900
  - SaaS MVP: €2,250
- Use Stripe Invoices for the 50% balance on delivery
- Complete identity verification + add bank account for payouts

---

## Outreach Messages (LinkedIn)

### Option A — Lead with curiosity
```
Hey [Name],

I've been following [Agency] for a bit — really like the work you're putting out.

I'm a full-stack dev specialised in building AI features, and I've noticed a lot of 
agencies are being asked for AI stuff by their clients but don't have the devs to build it.

I work with agencies as a silent builder — fixed scope, fixed price, fully async. 
No retainers or long commitments, just one feature at a time.

Would that ever be useful for you? Happy to share a few examples of what I've built.
```

### Option B — Lead with the problem
```
Hey [Name],

Quick one — do you ever get clients asking for AI features and wish you had someone 
who could just build it?

I'm Bruno, a full-stack dev who builds AI-powered features for agencies on a 
fixed-price, fully async basis. You scope it with your client, pass it to me via 
a simple form, I ship it in 1–2 weeks.

No meetings, no retainers, no surprises.

Built an AI language learning app recently so I've got hands-on experience with 
the practical side of AI. Happy to share examples if it's relevant.
```

### Follow-up (send after 1 week, no reply)
```
Hey [Name], just bumping this in case it got buried!

No worries if the timing isn't right — just wanted to make sure it didn't get 
lost in the noise.

If it's ever relevant, I'm around.
```

**Rules:**
- Max 2 messages total — after the follow-up, stop
- Mention Lingo Practice by name when asked for examples
- Never pitch twice in the same message

---

## Legal Checklist

- [ ] Register as **eenmanszaak** (sole trader) in Belgium — check [economie.fgov.be](https://economie.fgov.be) or use Xerius
- [ ] Write a one-page **service agreement** covering:
  - Scope definition
  - Payment terms: 50% upfront, 50% on delivery
  - Max 2 revision rounds
  - IP ownership transfers to client on final payment
  - Kill fee if client cancels mid-project (keep 50% deposit)
- [ ] Set up a **business bank account** (or at minimum track business income separately)

---

## Pricing Logic

- Always quote **fixed price**, never hourly
- 50% deposit before starting, 50% on delivery — non-negotiable
- If a project grows in scope mid-way, pause and send a new quote for the extra work
- Never start work before receiving the deposit

---

## Lingo Practice (parallel project)

Language learning app — your main product, still in growth phase.

**Value props:** AI-powered tutoring, real conversation practice, adaptive lessons, progress tracking, short daily lessons, multi-language support.

**Current focus:** User acquisition — TikTok ads (testing Creatify + Higgsfield), X/Twitter presence for the language learning niche.

**Future monetization options:**
- Freemium → subscription (monthly / annual)
- Lifetime deal (AppSumo or direct)
- Teams / schools (per-seat B2B)
- White-label the AI engine to language schools
- Spin out the lesson engine as an AI course builder SaaS
- Sell the codebase as a SaaS boilerplate

---

## Revenue Map (all opportunities)

### Quick wins
- Micro-SaaS — small focused tools, one problem, recurring revenue
- AI wrappers — build on GPT/Claude, sell to a niche
- Templates / boilerplates — sell your stack on Gumroad

### Medium term
- **Productized service for agencies** ← current focus
- Browser extensions — freemium, Chrome store distribution
- AI dev studio — build MVPs for startups

### Bigger bets
- Niche B2B SaaS — vertical software for one industry
- Dev tools / APIs — sell to other developers
- Marketplace / platform — connect two sides, take a cut

---

## Notes & Reminders

- The async workflow is a **feature, not a limitation** — position it as more professional, not as "I don't like calls"
- Your introversion is an asset here — the whole model is designed to run without social interaction
- Don't build the Next.js version of the site until there's a real reason (CMS, auth, dynamic content) — the HTML files are live and working
- First milestone: **one paying client**. Everything else is secondary until then.
- Outreach goal: contact **5–10 agencies per week** on LinkedIn until first client lands

---

*Built with Claude — bgodinho.com*
