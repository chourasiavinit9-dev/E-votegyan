# 📡 Sanchar Sathi — India's AI-Powered Election Education Platform

[![Hack2Skill](https://img.shields.io/badge/Hack2Skill-PromptWars_2025-fe9832?style=for-the-badge)](https://hack2skill.com)
[![Google Services](https://img.shields.io/badge/Google-Maps_·_Translate_·_Calendar-4285F4?style=for-the-badge&logo=google)](https://google.com)
[![AI Powered](https://img.shields.io/badge/AI-Claude_·_Non--Partisan-8b5cf6?style=for-the-badge)](https://anthropic.com)
[![Static Site](https://img.shields.io/badge/Zero_Build-Pure_HTML_·_CSS_·_JS-22c55e?style=for-the-badge)](.)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **"Sanchar Sathi" (संचार साथी)** — *Communication Companion* in Hindi.  
> Democracy starts with **knowing** how it works.

An intelligent, multilingual, zero-install web platform to educate every Indian citizen about the election process, voter registration, rights, and democratic participation.

---

## 📌 Table of Contents

1. [Problem Statement](#-problem-statement)
2. [Solution Overview](#-solution-overview)
3. [Pages & Features](#-pages--features)
4. [AI Integration](#-ai-integration)
5. [Google Services](#-google-services)
6. [Architecture](#-architecture)
7. [Tech Stack](#-tech-stack)
8. [Running Locally](#-running-locally)
9. [Code Quality & Security](#-code-quality--security)
10. [Accessibility](#-accessibility-wcag-21-aa)
11. [Logical Decision Making](#-logical-decision-making)
12. [Team](#-team)

---

## 🎯 Problem Statement

**Challenge Vertical: Election Process Education**

> *Create an assistant that helps users understand the election process, timelines, and steps in an interactive and easy-to-follow way.*

**The Gap:** Millions of first-time Indian voters, rural citizens, and NRIs lack clear, unbiased information about how elections work — from MCC enforcement to EVM mechanics to constituency reservation systems.

**The Stakes:** With **96.8 crore registered voters** across 543 Lok Sabha constituencies, even a 1% improvement in civic literacy can shape the world's largest democracy.

---

## 💡 Solution Overview

Sanchar Sathi is a **multi-page, production-grade static web application** with zero build dependencies. It transforms civic education through:

| Feature | Description |
|---|---|
| 🤖 AI Election Guide | Claude-powered non-partisan Q&A in plain language |
| 📋 Interactive Timeline | 9-phase visual walkthrough of India's election process |
| 🗺️ Constituency Explorer | 18 states, 200+ Lok Sabha constituencies with Google Maps |
| 🔴 Live Election Watch | Real-time state election tracking with counting simulation |
| ✅ Voter Checklist | Document tracker with progress ring + registration guides |
| 🧠 Knowledge Quiz | 8-question assessment with instant AI explanations |
| 🌐 Multilingual | 12 Indian languages via Google Translate |
| 📅 Calendar Integration | One-click Google Calendar reminders for election milestones |
| ❓ FAQ & Myth-Busting | 8 FAQs + 8 myth-busting cards with ECI-verified facts |

---

## 🗂️ Pages & Features

### `index.html` — Main Application (Nirvachan Sathi Design)
The full-featured Tailwind CSS platform with all interactive modules:
- **Hero** with election stats (96.8Cr voters, 543 seats, 7 phases)
- **Stats band** with 4 key election facts
- **Election Timeline** — 9-phase process (announcement → government)
- **Constituency Explorer** — tabbed state selector + Google Maps
- **AI Chat Guide** — Gemini/Claude integration with API key input
- **Key Topics** — 8 civic concept cards (EVM, NOTA, MCC, FPTP, etc.)
- **Calendar & Maps** — Google Calendar + Maps booth locator
- **FAQ & Myths** — accordion FAQs + myth-busting grid
- **Quiz** — 8-question election knowledge test

### `app.html` — Alternative Design (Dark Glassmorphism)
The original single-file application with:
- Dark navy glassmorphism aesthetic with tricolor accents
- Parliament building hero background
- Live Elections section with real-time counting simulation
- All the same modules as index.html
- Built-in test runner module

### `checklist.html` — Voter Registration Checklist
A dedicated, focused page for voter registration preparation:

#### 🔵 Progress Tracker (SVG Ring)
- Animated circular progress ring tracking checked documents
- Auto-updates as user checks each item
- Turns green when all documents are ready
- Shows `n/TOTAL` count dynamically

#### 📦 Document Bento Grid
| Card | Documents |
|---|---|
| **Identity & Age Proof** (7-col) | Aadhaar Card · PAN Card · Passport · Birth Certificate |
| **Photograph** (5-col) | Passport-size 3.5×4.5cm, white background, recent |
| **Proof of Address** (full-width) | Utility Bills · Bank Passbook · Rent Agreement |

#### 📋 Steps Quick Guide — Tabbed UI
**🆕 New Voter tab (Form 6):**
1. Check Eligibility (18+, Indian citizen)
2. Gather Documents (Aadhaar, birth cert, address proof, photo)
3. Fill Form 6 on voters.eci.gov.in
4. Track on nvsp.in → receive EPIC in ~30 days

**✏️ Update/Correction tab:**
- **Form 8** → Fix wrong name, DOB, photo, gender, EPIC number
- **Form 8A** → Change address (same or different constituency)
- **Form 7** → Remove deceased/duplicate voter entries
- 3-step process: Login → Select form → Submit & Track (BLO verifies in 30 days)

### `voter-guide.html` — Extended Voter Guide
Additional civic education content and voter rights information.

---

## 🤖 AI Integration

```
User types question
       │
       ▼
Security.validateChatInput()   ← sanitize + length check (500 chars max)
       │
       ▼
Rate Limiter (2s cooldown)     ← prevent API abuse
       │
       ▼
Cache.get(hash(input))         ← LRU in-memory cache (50 entries)
       │         │
      HIT       MISS
       │         │
       │         ▼
       │    Claude / Gemini API call
       │    (non-partisan system prompt)
       │         │
       └────────►▼
            appendMsg('bot', reply)
            Cache.set(hash, reply)
```

**Non-Partisan System Prompt:** Strictly limits responses to Indian election facts. Refuses political opinions, candidate endorsements, and party comparisons. Encourages civic participation in a neutral tone.

---

## 🔧 Google Services Used

| Service | Implementation | Key Required? |
|---|---|---|
| **Google Maps Embed** | Constituency explorer + polling booth locator | ❌ Free |
| **Google Translate Widget** | 12 Indian languages in navbar | ❌ Free |
| **Google Calendar URL** | One-click election milestone reminders | ❌ Free |
| **Google Fonts CDN** | Public Sans (headings) · Inter (body) | ❌ Free |

> **Zero Google Cloud billing.** All integrations use free, keyless APIs.

---

## 🏗️ Architecture

```
sanchar-sathi/
├── index.html              ← Main app (Tailwind, Nirvachan Sathi design)
├── app.html                ← Alternative (dark glassmorphism design)
├── checklist.html          ← Voter registration checklist page
├── voter-guide.html        ← Extended voter guide
├── parliament.jpeg         ← Hero background image
├── evm-vvpat.jpeg          ← AI Guide section image
├── every-vote-matters.jpeg ← Stats section banner image
├── README.md
└── .gitignore
```

### JavaScript Module Architecture (IIFE Pattern)

```
<script> — All JS in single closure, zero global pollution
│
├── Security        sanitize(), validateChatInput(), validateApiKey()
├── Cache           LRU get/set (max 50 entries)
├── DOM             id(), qs(), setHTML(), append() helpers
│
├── DATA CONSTANTS
│   ├── TIMELINE_DATA   9 election phases with icons + descriptions
│   ├── STATE_DATA      18 states, 200+ Lok Sabha constituencies
│   ├── ELECTIONS_DATA  Live/upcoming/declared state elections
│   ├── TOPICS_DATA     8 civic concepts (EVM, NOTA, MCC…)
│   ├── CALENDAR_DATA   Election milestone events
│   ├── FAQ_DATA        8 frequently asked questions
│   ├── MYTH_DATA       8 common myths with fact corrections
│   └── QUIZ_DATA       8 questions with options + explanations
│
├── MODULES
│   ├── Elections   Live counting ticker + countdown timers
│   ├── Timeline    Step renderer with AI click-through
│   ├── Const       Constituency explorer (tabs, filter, maps)
│   ├── Topics      Topic card grid with AI popover
│   ├── Calendar    Google Calendar URL generator
│   ├── Chat        AI guide (rate limit + cache + history)
│   ├── Quiz        Quiz engine (score, feedback, retry)
│   ├── FAQ         Accordion + myth cards
│   ├── Nav         Mobile menu + focus trap
│   ├── Reveal      IntersectionObserver scroll animations
│   └── TestRunner  Built-in unit test suite
│
└── init()          Error-bounded bootstrap
```

---

## 🛠️ Tech Stack

```
Frontend
├── HTML5          Semantic, ARIA-compliant markup
├── Tailwind CSS   Utility-first (index.html + checklist.html)
├── Vanilla CSS    Custom design system with CSS variables (app.html)
└── Vanilla JS     ES6+ IIFE modules — no framework, no bundler

AI
├── Anthropic Claude API (app.html)
└── Google Gemini API    (index.html)

Deployment
└── Any static host — GitHub Pages, Netlify, Vercel, Firebase Hosting
```

---

## 🚀 Running Locally

**No installation, no npm, no build tools required.**

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/sanchar-sathi.git
cd sanchar-sathi

# Option 1: Python server (recommended — avoids CORS)
python3 -m http.server 3000
# Open: http://localhost:3000/index.html

# Option 2: npx serve
npx serve . -p 3000

# Option 3: VS Code Live Server
# Right-click index.html → "Open with Live Server"
```

**To activate AI Guide:**
1. `index.html`: Get a free key at [aistudio.google.com](https://aistudio.google.com) (Gemini)
2. `app.html`: Get a key at [console.anthropic.com](https://console.anthropic.com) (Claude)
3. Paste key in the **🔑 API Key** field → ask any election question

> Timeline, Constituency Explorer, Live Elections, Quiz, Checklist, and all other features work **without any API key**.

---

## 🔒 Code Quality & Security

### Security Measures

| Layer | Implementation |
|---|---|
| **Content Security Policy** | Strict `<meta http-equiv="Content-Security-Policy">` blocks XSS |
| **Input sanitization** | `Security.sanitize()` escapes all user-supplied HTML |
| **Input validation** | `Security.validateChatInput()` — length + content checks |
| **Rate limiting** | 2-second cooldown between API calls |
| **History integrity** | Failed API calls pop user message — no orphaned context |
| **Protocol security** | All external resources loaded over `https://` |

### Code Quality

| Practice | Detail |
|---|---|
| **IIFE modules** | Zero global scope pollution — all state encapsulated |
| **JSDoc comments** | Every module and public method documented |
| **Error boundaries** | `try/catch` in `init()` — graceful failure with user message |
| **Built-in test suite** | `TestRunner` module validates core logic on load |
| **Semantic HTML** | `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` throughout |
| **Zero dead code** | Each function serves exactly one purpose |

---

## ♿ Accessibility (WCAG 2.1 AA)

| Feature | Implementation |
|---|---|
| Skip link | "Skip to main content" visible on keyboard focus |
| ARIA roles | All interactive elements, live regions, tabs labelled |
| Focus trap | Mobile menu traps focus; `Escape` closes it |
| Screen reader | `role="log"`, `aria-live="polite"` on chat; `role="tabpanel"` on tabs |
| Reduced motion | `@media (prefers-reduced-motion: reduce)` disables animations |
| No-JS fallback | `<noscript>` banner with clear message |
| Keyboard nav | Full Tab / Enter / Escape / Space support |
| Color contrast | All text meets minimum 4.5:1 contrast ratio |

---

## 🧠 Logical Decision Making

```javascript
// ── 5-layer chat decision chain ──────────────────────────────
_doSend(rawText) {
  if (Date.now() - lastCall < 2000) → warn "Please wait", return   // 1. Rate limit
  if (!Security.validateChatInput(raw).valid) → return              // 2. Validate
  if (Cache.get(hash(raw))) → serve cached, return                  // 3. Cache hit
  if (!apiKey) → pop history, show "Add key first", return          // 4. Key check
  try { apiCall() } catch { pop history, show error }               // 5. API + recovery
}

// ── Checklist progress tracker ───────────────────────────────
updateProgress() {
  checked = querySelectorAll('.checklist-item:checked').length
  ring.strokeDashoffset = circumference * (1 - checked / TOTAL)
  ring.stroke = checked === TOTAL ? green : amber                   // Complete indicator
  banner.display = checked === TOTAL ? 'flex' : 'none'             // Success banner
}

// ── Elections rendering — status-based ───────────────────────
buildCard(election) {
  if status === 'live'     → show animated counting bars + ticker
  if status === 'upcoming' → show countdown timer, empty bars
  if status === 'declared' → show final seats + majority line
}

// ── Constituency explorer — reactive filtering ───────────────
switchCat(cat) {
  filter = cat === 'all' ? all : constituencies.filter(c => c.cat === cat)
  update ARIA pressed states on filter buttons
  re-render grid with transition
}
```

---

## 👤 Team

| Name | Role |
|---|---|
| **Vinit Chaurasia** | Full-Stack Developer · UI/UX Designer · AI Integration |

---

## 📁 File Reference

| File | Purpose | Size |
|---|---|---|
| `index.html` | Main Tailwind app (Nirvachan Sathi) | ~160KB |
| `app.html` | Dark glassmorphism alternate app | ~160KB |
| `checklist.html` | Voter registration checklist + guides | ~34KB |
| `voter-guide.html` | Extended voter rights guide | ~24KB |
| `parliament.jpeg` | Parliament building hero image | ~720KB |
| `evm-vvpat.jpeg` | EVM/VVPAT reference image | ~610KB |
| `every-vote-matters.jpeg` | Stats section banner | ~890KB |

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

---

## 🙏 Acknowledgements

- **Election Commission of India (ECI)** — public constituency and election data
- **Anthropic** — Claude AI API
- **Google** — Maps, Translate, Fonts, Calendar services
- **Hack2Skill** — for organizing PromptWars 2025

---

<div align="center">

**Built with ❤️ for Indian Democracy**

*Sanchar Sathi — Because every informed vote matters.*

🇮🇳 **Jai Hind** 🇮🇳

</div>
