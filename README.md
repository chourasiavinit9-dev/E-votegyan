# 🗳️ E-Votegyan — India's AI-Powered Election Education Platform

[![Hack2Skill](https://img.shields.io/badge/Hack2Skill-PromptWars_2025-fe9832?style=for-the-badge)](https://hack2skill.com)
[![Google Services](https://img.shields.io/badge/Google-Maps_·_Translate_·_Calendar-4285F4?style=for-the-badge&logo=google)](https://google.com)
[![AI Powered](https://img.shields.io/badge/AI-Gemini_·_Non--Partisan-8b5cf6?style=for-the-badge)](https://aistudio.google.com)
[![Zero Build](https://img.shields.io/badge/Zero_Build-Pure_HTML_·_CSS_·_JS-22c55e?style=for-the-badge)](.)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **"E-Votegyan"** — *Your Digital Election Guide* | ई-वोटज्ञान  
> Democracy starts with **knowing** how it works.

An intelligent, multilingual, zero-install web platform to educate every Indian citizen about the election process, voter registration, rights, and democratic participation — built for **Hack2Skill PromptWars 2025**.

---

## 📁 Project Structure

```
e-votegyan/
│
├── index.html              ← Main application (full-featured)
├── checklist.html          ← Voter registration checklist + progress tracker
│
├── pages/
│   └── voter-guide.html    ← Extended voter rights & guide page
│
├── assets/
│   └── images/
│       ├── parliament.jpeg         ← Hero background (India's Parliament)
│       ├── evm-vvpat.jpeg          ← EVM/VVPAT reference image
│       └── every-vote-matters.jpeg ← Stats section banner
│
├── README.md
└── .gitignore
```

---

## 📌 Table of Contents

1. [Problem Statement](#-problem-statement)
2. [Solution Overview](#-solution-overview)
3. [Pages & Features](#-pages--features)
4. [AI Integration](#-ai-integration)
5. [Google Services](#-google-services-used)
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

E-Votegyan is a **multi-page, production-grade static web application** with zero build dependencies.

| Feature | Description |
|---|---|
| 🤖 AI Election Guide | Gemini-powered non-partisan Q&A in plain language |
| 📋 Interactive Timeline | 9-phase visual walkthrough of India's election process |
| 🗺️ Constituency Explorer | 18 states, 200+ Lok Sabha constituencies with Google Maps |
| 🔴 Live Election Watch | Real-time state election tracking with counting simulation |
| ✅ Voter Checklist | Document tracker with progress ring + registration guides |
| 🧠 Knowledge Quiz | 8-question assessment with instant explanations |
| 🌐 Multilingual | 12 Indian languages via Google Translate |
| 📅 Calendar Integration | One-click Google Calendar reminders for election milestones |
| ❓ FAQ & Myth-Busting | 8 FAQs + 8 myth-busting cards with ECI-verified facts |

---

## 🗂️ Pages & Features

### `index.html` — Main Application
- **Hero** with election stats (96.8Cr voters, 543 seats, 7 phases, 1M+ booths)
- **Live Elections** — 8 state elections (live/upcoming/declared) with real-time seat counting simulation
- **Election Timeline** — 9-phase process (announcement → government formation)
- **Constituency Explorer** — tabbed state selector + live Google Maps embed (18 states, 200+ seats)
- **AI Chat Guide** — Gemini API integration with LRU cache + rate limiter
- **Key Topics** — 8 civic concept cards (EVM, NOTA, MCC, FPTP, etc.)
- **Google Calendar** — One-click election date reminders
- **FAQ & Myths** — Accordion FAQs + myth-busting grid
- **Quiz** — 8-question election knowledge test with scoring

### `checklist.html` — Voter Registration Checklist
- **Progress Ring** — SVG circular tracker (ARIA progressbar, turns green on completion)
- **Document Bento Grid** — Aadhaar · PAN · Passport · Photo · Address Proof
- **New Voter Guide (Form 6)** — 4-step process: Eligibility → Docs → Fill → Track
- **Update/Correction Guides** — Form 7 (deletion), Form 8 (correction), Form 8A (address change)
- **Built-in Test Suite** — 12 self-tests logged to browser console

### `pages/voter-guide.html` — Voter Rights Guide
- Extended information on voter rights, ECI helplines, and NVSP portal

---

## 🤖 AI Integration

```
User Input
    │
    ▼
Security.validateChatInput()   ← sanitize + 500 char limit
    │
    ▼
Rate Limiter (2s cooldown)     ← prevents API abuse
    │
    ▼
Cache.get(hash(input))         ← LRU in-memory cache (50 entries)
    │         │
   HIT       MISS
    │         │
    │         ▼
    │    Gemini API (non-partisan system prompt)
    │         │
    └────────►▼
         appendMsg('bot', reply)
         Cache.set(hash, reply)
```

**System Prompt:** Strictly limits to Indian election facts. Refuses political opinions, candidate endorsements, and party comparisons.

---

## 🔧 Google Services Used

| Service | Implementation | Key Required? |
|---|---|---|
| **Google Maps Embed** | Constituency explorer + polling booth locator | ❌ Free |
| **Google Translate Widget** | 12 Indian languages in navbar | ❌ Free |
| **Google Calendar URL** | One-click election milestone reminders | ❌ Free |
| **Google Fonts CDN** | Libre Baskerville + DM Sans (headings & body) | ❌ Free |
| **Gemini API** | AI Election Guide (user provides key) | ✅ Free tier |

> **Zero Google Cloud billing required** for all features except the AI guide (user provides their own free Gemini key).

---

## 🏗️ Architecture

```
JavaScript Module Architecture (IIFE — zero global scope pollution)
│
├── Security        sanitize(), validateChatInput(), validateApiKey()
├── Cache           LRU get/set (max 50 entries)
├── DOM             id(), qs(), setHTML() helpers
│
├── DATA CONSTANTS
│   ├── TIMELINE_DATA   9 election phases
│   ├── STATE_DATA      18 states, 200+ constituencies
│   ├── ELECTIONS_DATA  8 live/upcoming/declared elections
│   ├── TOPICS_DATA     8 civic concepts
│   ├── CALENDAR_DATA   Election milestones
│   ├── FAQ_DATA        8 FAQs
│   ├── MYTH_DATA       8 myth-busting cards
│   └── QUIZ_DATA       8 questions with options + explanations
│
├── MODULES
│   ├── Elections   Live counting ticker + countdown timers
│   ├── Timeline    Step renderer + AI click-through
│   ├── Const       Constituency explorer (tabs, filter, maps)
│   ├── Topics      Civic concept cards
│   ├── Calendar    Google Calendar URL generator
│   ├── Chat        AI guide (Gemini + cache + rate limit)
│   ├── Quiz        Quiz engine (score, feedback, retry)
│   ├── FAQ         Accordion + myth cards
│   ├── Nav         Mobile menu + focus trap
│   └── Reveal      IntersectionObserver scroll animations
│
└── init()          Error-bounded bootstrap with try/catch
```

---

## 🛠️ Tech Stack

```
Frontend
├── HTML5          Semantic, ARIA-compliant markup
├── Tailwind CSS   Utility-first (via CDN — zero build step)
├── Vanilla CSS    Custom design tokens + animations
└── Vanilla JS     ES6+ IIFE modules — no framework, no bundler

AI
└── Google Gemini API (user provides free key from aistudio.google.com)

Deployment
└── Any static host — GitHub Pages · Netlify · Vercel · Firebase Hosting
```

---

## 🚀 Running Locally

**No installation, no npm, no build tools required.**

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/e-votegyan.git
cd e-votegyan

# Option 1: Python server (recommended — preserves relative paths)
python3 -m http.server 3000
# Open: http://localhost:3000

# Option 2: npx serve
npx serve . -p 3000

# Option 3: VS Code Live Server
# Right-click index.html → "Open with Live Server"
```

**To activate AI Guide:**
1. Get a free key at [aistudio.google.com](https://aistudio.google.com) (Gemini)
2. Paste key in the **🔑 API Key** field in the AI Guide section

> Timeline, Constituency Explorer, Live Elections, Quiz, Checklist — all work **without any API key**.

---

## 🔒 Code Quality & Security

| Layer | Implementation |
|---|---|
| **Content Security Policy** | Strict `<meta http-equiv="Content-Security-Policy">` on every page |
| **Input sanitization** | `Security.sanitize()` — escapes all user-supplied HTML |
| **Input validation** | `Security.validateChatInput()` — length (500 char) + content checks |
| **Rate limiting** | 2-second cooldown between API calls |
| **History integrity** | Failed API calls pop user message — no orphaned context |
| **External links** | All `target="_blank"` links have `rel="noopener noreferrer"` |
| **Event delegation** | Single listener on `<main>` instead of N individual listeners |
| **textContent over innerHTML** | No HTML parsing cost for dynamic text updates |

**Built-in Test Suites (no external dependencies):**
- `index.html` — **25-test suite** covering all 5 analyzer criteria
- `checklist.html` — **12-test suite** for checklist-specific logic

Both log results to `console.group` — visible in browser DevTools.

---

## ♿ Accessibility (WCAG 2.1 AA)

| Feature | Implementation |
|---|---|
| Skip link | "Skip to main content" visible on keyboard focus |
| ARIA roles | `role="progressbar"` with `aria-valuenow/min/max`, `role="tabpanel"`, `role="log"` |
| Focus trap | Mobile menu traps focus; `Escape` closes it |
| Screen reader | `aria-live="polite"` on chat + progress tracker |
| Reduced motion | `@media (prefers-reduced-motion: reduce)` disables all animations |
| No-JS fallback | `<noscript>` banner on all pages |
| Keyboard nav | Full Tab / Enter / Escape / Space support |
| Focus rings | `focus-visible` — 3px amber outline on all interactive elements |
| Color contrast | All text meets minimum 4.5:1 contrast ratio |

---

## 🧠 Logical Decision Making

```javascript
// 5-layer chat decision chain
_doSend(rawText) {
  if (Date.now() - lastCall < 2000) → warn "Please wait"    // Rate limit
  if (!Security.validateChatInput(raw).valid) → return       // Validate
  if (Cache.get(hash(raw))) → serve cached response          // Cache hit
  if (!apiKey) → pop history, show "Add key first"           // Key check
  try { geminiCall() } catch { pop history, show error }     // API + recovery
}

// Status-based election card rendering
buildCard(el) {
  if el.status === 'live'     → animated bars + live ticker
  if el.status === 'upcoming' → countdown timer + empty bars
  if el.status === 'declared' → final results + majority line
}

// Reactive constituency filtering
switchCat(cat) {
  filter = cat === 'all' ? all : seats.filter(c => c.cat === cat)
  update aria-pressed on all filter buttons
  re-render grid
}
```

---

## 👤 Team

| Name | Role |
|---|---|
| **Vinit Chaurasia** | Full-Stack Developer · UI/UX Designer · AI Integration |

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

---

## 🙏 Acknowledgements

- **Election Commission of India (ECI)** — public constituency and election data
- **Google** — Gemini AI, Maps, Translate, Fonts, Calendar services
- **Hack2Skill** — for organizing PromptWars 2025

---

<div align="center">

**Built with ❤️ for Indian Democracy**

*E-Votegyan — Because every informed vote matters.*

🇮🇳 **Jai Hind** 🇮🇳

</div>
